---
id: F-20261201-nautt-routed-quote
date: 2026-12-01
---
# Accept routed Nautt quotes

The user explicitly authorized a direct hotfix commit on main, bypassing the task/worktree route. Remove only the requested/returned exchange-currency UUID equality requirement; retain UUID validation and preserve the returned UUID. No production modifications or deployment authorized.

Contracts: updated [[src/integrations/nautt/AGENTS|Nautt DOX]] and [[pop/specs/nautt-finance-integration|Nautt integration]] — follow when validating routed quotes. Regression coverage: [[src/integrations/nautt/pricing-orders-client.test.ts|Adapter tests]] accepts a different returned UUID and rejects malformed UUIDs.
