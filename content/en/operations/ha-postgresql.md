---
title: "High availability (PostgreSQL, RPO 0)"
weight: 150
---

# PostgreSQL high availability and RPO 0 {#postgresql-ha-rpo0}

[`weft-ha-postgresql`](https://github.com/openweft/weft-ha-postgresql) is a
per-node agent that runs next to each PostgreSQL micro-VM. It elects a leader
through etcd, drives synchronous replication, and performs fenced failover so a
whole datacenter can be lost without losing a committed transaction (RPO 0). This
page describes what the contract covers and what an operator must configure. The
README of the repository is the reference for the details.

## What RPO 0 covers {#what-rpo-0-covers}

- Only transactions that commit at `synchronous_commit` `on` or `remote_apply`.
  The leader sets the server-wide value to `on`, and records a position or
  shrinks the synchronous set only once it is in force. This is a policy check: it proves the server-wide setting, not
  that a given commit waited for a standby. A client that lowers it per session
  or transaction is outside the contract; role and database defaults below `on`
  are logged at ERROR and exported as the gauge
  `weft_ha_postgresql_sync_commit_overrides`.
- Commits wait for the synchronous set, normally standbys in other datacenters.
  After a takeover the previous members are kept, and they may be in the new
  leader's own datacenter. With no standby to wait on the agent is strict by
  default: commits block rather than silently becoming asynchronous.
  `--allow-async-fallback` opts out, and RPO 0 is then not guaranteed.

## How a failover decides {#how-a-failover-decides}

1. The old primary is fenced first and alone (the micro-VM is hard-stopped
   through the weft API; a fence that cannot be confirmed blocks promotion).
2. Only a node in the durable synchronous set (an etcd key per cluster) may
   promote, and only when every other member is live and none holds more WAL.
3. Every member must announce its position twice after the fence, within three
   times the reconcile interval; the candidate then re-reads its own position
   and re-runs the rule.
4. Positions are compared as (timeline, LSN). A member on another timeline, or
   whose timeline is unknown, refuses the promotion.

Losing the primary and a synchronous member together blocks automatic failover
until that member returns. This is by design.

## Timing {#timing}

The agent refuses to start when `--etcd-session-ttl` (seconds) is not strictly
greater than three times `--reconcile-interval`. The default interval is 5 s.
Raise the TTL with the interval. Version v0.6.0 shipped a default TTL of 15 s,
which its own check refuses: set `--etcd-session-ttl` explicitly there (20 or
more with the default interval). Later releases default to 20 s.
