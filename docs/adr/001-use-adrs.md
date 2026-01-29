# ADR-001: Use ADRs to record architectural decisions

## Status

Accepted

## Context

As Shelfie grows, we need a lightweight way to document significant architectural decisions so that current and future contributors can understand why the system is built the way it is.

## Decision

We will use Architecture Decision Records (ADRs) as described by Michael Nygard. Each ADR will be a short markdown file in `docs/adr/`.

## Consequences

- Decisions are documented and discoverable by all contributors.
- New contributors can understand the reasoning behind past choices.
- We accept the small overhead of writing a short document for each significant decision.
