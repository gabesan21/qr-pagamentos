---
id: F-20261203-provider-method-gate
date: 2026-12-03
---
# Remove provider method-name gate

User authorized removing payment_method eligibility: provider naming does not establish PIX validity; the checkout renders only the normalized QR payload. The shared policy now checks enabled currency and nonempty global enabled sets, not provider method identity. This applies to checkout dispatch and pair selection without aliases or production changes.

Evidence: [[src/auth/payment-settings|Shared policy]] and [[src/auth/payment-settings.test|Regression tests]] — follow when evaluating provider method names. Verification: 89 tests passed across settings, pair verification, payment policy, standalone and public checkout. Existing QR-payload availability checks remain unchanged. No deployment authorized in this request.
