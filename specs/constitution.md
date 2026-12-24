# BakeFlow — Project Constitution

| Field | Value |
|---|---|
| Project | BakeFlow |
| Version | 1.0 |
| Date | 2026-12-24 |
| Status | Draft |
| Governs | `requirements.md`, `spec.md`, `plan.md`, tasks and implementation |

> This constitution defines the mandatory engineering principles and development rules for BakeFlow. If a lower-level artifact conflicts with this document, this constitution takes precedence until formally amended.

## 1. Purpose and product principles

BakeFlow is a single-location bakery ordering and management application. The product must prioritize operational reliability, correct prices and payments, clear customer communication, privacy and ease of maintenance.

The MVP is for one owner. Do not add enterprise complexity or unapproved features merely because they may be useful someday.

## 2. Technology standards

- **Frontend:** Angular with TypeScript. Use the version already established by the repository unless a deliberate, documented upgrade is approved.
- **Backend:** ASP.NET Core Web API using C# and the repository's selected supported .NET version.
- **Database:** Microsoft SQL Server.
- **Data access:** Entity Framework Core and reviewed migrations.
- **Authentication:** ASP.NET Core Identity or an equivalent secure, maintained identity implementation. Customer email/password and mobile OTP flows are required. Owner and customer authorization boundaries must be explicit.
- **API documentation:** OpenAPI/Swagger in development and controlled non-production environments.
- **Testing:** Backend unit/integration tests and frontend unit/component tests; end-to-end tests for critical business journeys.
- **Version control:** Git and GitHub. GitHub Copilot may assist development but does not replace review, testing or requirement compliance.
- **Hosting:** Select a supported production host and secrets-management solution during deployment planning. Do not hardcode provider assumptions.
- Major technology substitutions require a documented rationale and constitution amendment.

## 3. Architecture principles

1. Use a **modular monolith** for the MVP. Microservices are prohibited unless a future, evidence-based need is approved.
2. Organize the backend by business capability, with clear boundaries between catalogue, customization/pricing, cart/checkout, orders, quotations, payments/refunds, customers/authentication, notifications, reviews, discounts, reporting and settings.
3. Keep controllers thin. Business rules belong in application/domain services, not controllers or Angular components.
4. Dependencies flow toward abstractions and domain/application logic. Avoid circular dependencies.
5. Expose DTOs/contracts from APIs; never serialize EF Core entities directly.
6. The frontend must not be trusted to calculate authoritative prices, permissions, payment status, discount eligibility or order transitions.
7. Use background processing for notifications and scheduled backup/maintenance work where appropriate. Core database transactions must not depend on a notification provider being available.
8. Use explicit interfaces for external messaging providers so provider selection can change without rewriting order workflows.
9. Keep file storage behind an abstraction. Validate uploads and avoid storing large binary payloads directly in transactional tables unless a documented reason exists.
10. Build future extensibility only where it protects a current boundary; do not implement future features.

## 4. Domain and data integrity rules

- SQL Server is the source of truth for transactional records.
- Use decimal types with explicit precision for money; never use floating-point types for currency.
- Store timestamps consistently (UTC in persistence where practical) and convert to/from the business timezone `Asia/Kolkata` at application boundaries.
- Persist order-item, customization, discount, quote and payment snapshots needed to preserve historical truth.
- Use database constraints and transactions for critical invariants.
- Use concurrency controls where simultaneous updates could oversell capacity, double-redeem a coupon or duplicate a payment record.
- Use soft deletion only where the requirements explicitly call for recoverability; do not soft-delete financial evidence in a way that obscures it.
- All schema changes must be delivered through reviewed, reversible migrations where feasible.
- Never trust client-submitted prices, discounts, payment confirmations, role claims or ownership identifiers.

## 5. Security and privacy

- Enforce authorization server-side on every protected endpoint. Angular route guards are for user experience, not security.
- Hash passwords using a maintained password-hashing implementation. Plaintext or reversible password storage is prohibited.
- OTPs must be short-lived, attempt-limited, resend-limited and never logged.
- Protect session/token lifecycle, use HTTPS in production and choose secure token storage appropriate to the deployed client architecture.
- Apply least privilege. The MVP has one owner/admin, but customer data must remain isolated by account/ownership.
- Validate all inputs on the server, including query parameters, state transitions, uploads and external callbacks.
- Store secrets in environment-specific secret storage/configuration; never commit API keys, connection strings, signing keys or credentials.
- Avoid logging personal data and never log passwords, OTPs, tokens, bank credentials or full payment secrets.
- Apply rate limits and abuse prevention to login, OTP, public reviews, quotation requests and order submission.
- Use secure upload validation: extension allowlist, content-type checks, file-signature checks, size limits, safe filenames and non-executable storage.
- Record customer notification consent independently for WhatsApp, SMS and email.
- Define retention and deletion policy before production launch.

## 6. Pricing, order and payment invariants

- The backend is the sole authority for price calculation.
- Every order stores immutable-enough snapshots of product description, selected options, quantities, unit price, discount and final amount.
- Cart price changes require customer acknowledgement before checkout.
- Website orders must enter owner approval; manual owner-created orders begin confirmed.
- Custom cake quote price is locked after acceptance.
- A custom cake order is not confirmed until pickup date is mutually agreed.
- Payment status and order status are separate state machines.
- A completed order must have full verified payment.
- Partial payments, split payments and partial refunds are not supported in the MVP.
- A paid cancellation requires a full refund.
- Payment verification/refund corrections must be audited.
- Notification failure must never invalidate a successful order/payment transaction.

## 7. API and frontend standards

- Use consistent request/response DTOs and a consistent error format.
- Validate request models and return safe, actionable validation errors.
- Use appropriate HTTP methods/status codes and avoid exposing internal exception details.
- Paginate potentially large lists such as orders, products, reviews and audit records.
- Provide filtering/sorting only where defined in requirements.
- Frontend forms must show validation and submission states; prevent accidental double submission.
- Do not duplicate business rules in Angular. Frontend validation is convenience; backend validation is authoritative.
- Keep accessibility, responsive layout and understandable empty/error states in scope.
- API contracts must be documented and kept aligned with the frontend.

## 8. Notifications and background jobs

- Use an outbox or equivalent durable dispatch pattern for important transactional notifications.
- Notification dispatch must support retries, idempotency/deduplication, provider failure handling and delivery logs.
- A notification's consent eligibility must be checked at dispatch time.
- WhatsApp messages outside the permitted service window must use approved templates via the official platform/provider.
- Verify provider support for WhatsApp Business App/API coexistence before selecting the provider.
- Background jobs must be observable, retry-safe and safe to execute more than once.
- Do not implement promotional or abandoned-cart messaging in the MVP.

## 9. File and media handling

- Catalogue product image: exactly one required to publish, maximum 5 MB, JPG/JPEG/PNG/WEBP.
- Custom cake request reference image: exactly one, maximum 5 MB, JPG/JPEG/PNG/WEBP.
- Review photo: zero or one, maximum 5 MB, JPG/JPEG/PNG/WEBP.
- Optimize catalogue images for web delivery.
- Store media using generated identifiers, not user-provided filenames.
- Enforce access rules for private reference images and serve public catalogue/review images intentionally.
- Back up uploaded media alongside database records.

## 10. Testing and quality gates

Every feature must include tests proportionate to risk.

Mandatory coverage:
- Unit tests for pricing, customization validation, discount eligibility, order transitions, quote expiry and payment/refund rules.
- Integration tests for persistence, authentication, authorization, transactions and notification outbox behavior.
- End-to-end tests for guest order, registered order, owner approval, manual order, custom cake quote, payment verification, pickup completion and cancellation/refund.
- Negative tests for invalid prices, unavailable products, expired quotes, duplicate submissions, unauthorized record access, invalid uploads and consent opt-out.
- Migration tests and backup restoration verification before production release.
- No feature is complete with failing tests, unresolved high-severity security findings or undocumented behavior.

## 11. Observability and operations

- Use structured logs with correlation identifiers for order/quote/payment workflows.
- Record critical audit events: order approve/reject/cancel/delete/restore; payment verification/correction/refund; product price/availability changes; quote create/revise; pickup changes; discount changes/restoration.
- Audit entries include actor, timestamp, target record, action and previous/new values where applicable.
- Do not expose secrets or unnecessary personal data in logs.
- Provide health checks for the API, database connectivity and background processing.
- Daily database backups with 30-day retention, separate encrypted storage and tested restore procedure are required.
- Document deployment, configuration, backup, restore and incident response steps.

## 12. Git and GitHub Copilot workflow

1. Read the relevant requirement and specification before implementation.
2. Work in small feature branches with focused commits.
3. Ask Copilot to implement only the scoped task and reference the relevant requirement IDs.
4. Review all generated code for correctness, security, maintainability and consistency.
5. Run relevant tests and inspect migrations before committing.
6. Keep secrets and local environment files out of Git.
7. Update `spec.md`, `plan.md` or task artifacts when approved behavior changes.
8. Do not allow Copilot to invent requirements or silently alter business rules.

## 13. Definition of Done

A change is done only when:
- It satisfies an approved requirement and acceptance criteria.
- Server-side validation and authorization are implemented.
- Relevant tests pass.
- API and data contracts are documented.
- Error handling and logs are safe.
- UI states are usable and responsive where applicable.
- No secrets or sensitive data are exposed.
- Migrations and operational impacts are reviewed.
- The change is committed through the agreed Git workflow.

## 14. Governance and amendments

- This constitution applies to the owner, developers, reviewers, testers and AI coding assistants.
- Requirements and plans may refine implementation details but cannot override this constitution.
- Any exception requires a written rationale and owner approval.
- Amendments must increment the version and record date, change and approval.

### Amendment history

| Version | Date | Change | Approved by |
|---|---|---|---|
| 1.0 | 2026-12-24 | Initial BakeFlow engineering constitution | Product owner — draft |
