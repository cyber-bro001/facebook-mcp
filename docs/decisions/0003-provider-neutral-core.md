# ADR 0003: Meta-first delivery with a deliberate extension seam

- **Status:** Superseded by ADR 0004 for release sequencing and abstraction scope
- **Date:** 2026-12-05

## Context

The product may support multiple social platforms over time, but the first release is intended to support Meta/Facebook Pages only. Designing and implementing a generalized multi-provider platform before a second provider is selected would add complexity without validated requirements.

## Historical direction

The original proposal established a provider-neutral core and independent adapters. The long-term intent remains useful, but its broad implementation scope is deferred.

See ADR 0004 for the current decision: build for one provider first without locking the product to one provider.
