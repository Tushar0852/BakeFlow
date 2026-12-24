# BakeFlow — Implementation Plan

> Describes how the approved product specification will be delivered. It does not replace `spec.md` or act as a detailed task backlog.

## 1. Metadata

| Field | Value |
|---|---|
| Project | BakeFlow |
| Version | 1.0 |
| Status | Draft |
| Related requirements | `requirements.md` |
| Governing specification | `spec.md` |
| Governing constitution | `constitution.md` |
| Development approach | Spec-driven development with GitHub Copilot |

## 2. Delivery strategy

Build BakeFlow as a modular monolith using Angular, ASP.NET Core Web API, SQL Server and EF Core. Deliver vertical slices that can be demonstrated and tested independently. Prioritize the core order lifecycle before optional business features.

The owner is the only admin in the MVP. Avoid microservices, inventory, accounting, multi-admin, marketing automation and other explicitly excluded features.

## 3. Proposed solution structure

Adapt this structure to the existing repository rather than replacing working files blindly:

```text
BakeFlow/
├── requirements.md
├── constitution.md
├── spec.md
├── plan.md
├── tasks.md
├── README.md
├── backend/
│   ├── BakeFlow.Api/
│   ├── BakeFlow.Application/
│   ├── BakeFlow.Domain/
│   ├── BakeFlow.Infrastructure/
│   └── BakeFlow.Tests/
├── frontend/
│   └── bakeflow-web/
└── docs/
    ├── api/
    ├── decisions/
    └── operations/
```

The exact project names and folder arrangement should follow the current Visual Studio/Angular solution if it already exists.

## 4. Backend module boundaries

| Module | Responsibilities |
|---|---|
| Identity & Customers | Owner/customer authentication, profile, verification, customer order access |
| Catalogue | Products, categories, images, availability, featured products |
| Customization & Pricing | Dynamic option definitions, conditional rules, price calculation |
| Cart & Checkout | Guest/account carts, cart validation, checkout and idempotency |
| Orders & Scheduling | Order lifecycle, channels, capacity calendar, pickup scheduling |
| Custom Cake Quotes | Requests, reference media, quote revision/expiry/acceptance |
| Payments & Refunds | Manual payment records, verification, receipts, full refunds, reconciliation |
| Discounts | Coupon/automatic discount rules, redemption limits and reports |
| Notifications | Consent, outbox, WhatsApp/SMS/email adapters, retries and delivery records |
| Reviews | Submission, moderation, owner replies and display |
| Dashboard & Reporting | Daily summary, business analytics and report exports |
| Business Settings | Bakery details, pickup location, payment instructions and intake toggles |
| Audit & Operations | Critical audit events, health checks and operational logging |

Keep modules in one deployable backend. Share contracts deliberately; avoid a generic repository abstraction that hides useful EF Core behavior.

## 5. Frontend application areas

### Public/customer experience
- Home and featured products.
- Catalogue/category/search/sort.
- Product details and dynamic customization.
- Cart and checkout.
- Guest order confirmation.
- Login, registration, verification and password reset.
- Customer profile and order history.
- Custom cake request and quote response.
- Review submission and public reviews.
- Contact/WhatsApp details.

### Owner dashboard
- Daily operational overview.
- Orders list, filters and order detail.
- Manual order entry.
- Approval/rejection and order status management.
- Pickup calendar and date capacity settings.
- Product/category/customization management.
- Custom cake request and quotation management.
- Payment verification, receipts, refunds and reconciliation.
- Discount/coupon management and reports.
- Review moderation and replies.
- Business settings.
- Critical audit log.

## 6. Data design approach

Design relational entities around business records and explicit relationships. Proposed core aggregates/entities:

- `Customer`, `CustomerContactVerification`, identity records.
- `Product`, `Category`, `ProductCategory`, `ProductImage`.
- `CustomizationGroup`, `CustomizationOption`, `CustomizationRule`, `ProductCustomization`.
- `Cart`, `CartItem`, selected cart options.
- `Order`, `OrderItem`, `OrderItemOption`, `OrderStatusHistory`.
- `CustomCakeRequest`, `CustomCakeReferenceImage`, `Quote`, `QuoteAudit`.
- `Payment`, `PaymentReceipt`, `Refund`.
- `Discount`, `Coupon`, `DiscountEligibility`, `DiscountRedemption`.
- `NotificationConsent`, `NotificationOutbox`, `NotificationDelivery`.
- `Review`, `ReviewPhoto`, `ReviewReply`.
- `BusinessSettings`, `DateCapacity`, `BlockedDate`, `PickupSchedule`.
- `AuditLog`.

These are design candidates, not a mandate to create one table per name. Normalize where appropriate and keep immutable snapshots on order-related records.

### Data integrity priorities
- Decimal precision for money.
- Foreign keys and uniqueness constraints for coupons, receipts and external references where applicable.
- Transactional order creation and redemption reservation.
- Idempotency key for order submission.
- Concurrency handling for coupon redemption and order capacity information.
- Soft deletion only where required.
- Index common lookups: order number, customer, status, pickup date, created date, product/category and payment status.
- Store persisted timestamps consistently and display in `Asia/Kolkata`.

## 7. API design approach

Use REST endpoints grouped by module and DTOs for all external contracts. Exact endpoint names should be finalized with the API contract before frontend integration.

Illustrative endpoint groups:
- `/api/auth`, `/api/customers`
- `/api/products`, `/api/categories`
- `/api/carts`, `/api/checkout`
- `/api/orders`, `/api/orders/{id}/approve`, `/api/orders/{id}/pickup`
- `/api/custom-cake-requests`, `/api/quotes`
- `/api/payments`, `/api/refunds`, `/api/receipts`
- `/api/discounts`, `/api/coupons`
- `/api/reviews`
- `/api/dashboard`, `/api/reports`
- `/api/business-settings`, `/api/audit`

Use pagination for lists, consistent validation errors and server-side authorization. Do not expose internal entity models.

## 8. Implementation phases and milestones

### Milestone 0 — Repository and specification baseline
- Inspect existing repository and attached reference documents.
- Preserve useful solution structure and established conventions.
- Add/replace the four project documents only after reviewing existing content.
- Create a task backlog mapped to requirement IDs.
- Confirm Angular/.NET versions, SQL Server configuration and local development setup.

**Exit criteria:** Build runs locally; docs are in repository; development workflow and environment setup are reproducible.

### Milestone 1 — Foundation, identity and shared contracts
- Establish backend layers/modules, frontend shell and API error conventions.
- Configure SQL Server, EF Core migrations and test projects.
- Implement owner bootstrap securely.
- Implement customer email/password and mobile OTP authentication.
- Add verification, password reset, rate limits and server-side authorization.
- Establish file storage abstraction and configuration/secrets pattern.

**Exit criteria:** Owner can securely access admin; customer auth flows pass tests; database migrations and shared API contracts are stable.

### Milestone 2 — Catalogue and dynamic pricing
- Implement categories, products, images, availability and featured catalogue.
- Implement configurable customization groups/options/rules.
- Implement deterministic server-side price calculation.
- Add catalogue browsing, search, sort and product detail UI.
- Add price/availability validation tests.

**Exit criteria:** Owner can publish a configured product; customer sees valid options and authoritative pricing.

### Milestone 3 — Cart, checkout and core order lifecycle
- Implement persistent guest/account carts.
- Implement cart revalidation for changed prices/options/availability.
- Implement idempotent checkout and order snapshots.
- Implement website `PendingApproval` flow.
- Implement owner-entered orders and manual order channel tracking.
- Implement website intake toggle and daily capacity advisory/calendar.
- Implement order status history and validated transitions.
- Implement customer confirmation page, printable order summary and order history.

**Exit criteria:** Complete website order and manual order journeys work end-to-end with price integrity.

### Milestone 4 — Custom cake quotation workflow
- Implement custom cake request and image validation/storage.
- Implement owner quote creation, revision, validity and expiry.
- Implement secure quote accept/reject response.
- Implement pickup-date negotiation state and accepted price lock.
- Implement conversion to order after pickup date agreement.

**Exit criteria:** Guest and registered custom cake requests can proceed through quote, acceptance, date confirmation and order creation.

### Milestone 5 — Payments, refunds and receipts
- Implement manual UPI/bank/cash records.
- Implement owner verification and correction audit.
- Implement one-full-payment rule.
- Implement full refund lifecycle.
- Implement receipt generation and print/download.
- Implement payment reconciliation and CSV/Excel exports.

**Exit criteria:** Payment and refund records are traceable and order completion enforces full verified payment.

### Milestone 6 — Discounts, reviews and owner reporting
- Implement discount/coupon configuration, eligibility and redemption accounting.
- Implement cancellation restoration rules for redemption counts.
- Implement review submission/moderation/replies.
- Implement daily dashboard and basic analytics.
- Implement discount reports and exports.

**Exit criteria:** Discount rules are enforced server-side; reviews remain private until approved; dashboard figures reconcile to source records.

### Milestone 7 — Notifications and operational automation
- Implement channel-specific consent.
- Implement durable outbox and background dispatcher.
- Integrate selected email/SMS/WhatsApp providers after provider and coexistence verification.
- Implement owner new-order alerts and customer transactional messages.
- Implement 24-hour pickup reminders with reschedule handling and deduplication.
- Add retry, failure visibility and delivery logs.

**Exit criteria:** Notification failures do not block core transactions; consent and delivery status are respected.

### Milestone 8 — Hardening, backup, deployment and launch
- Complete authorization, privacy, upload and abuse-prevention review.
- Complete unit, integration and end-to-end critical-path tests.
- Configure production secrets, HTTPS, logging and health checks.
- Configure daily encrypted backups with 30-day retention and media backup.
- Perform and document restore test.
- Define data retention, incident response, performance and recovery targets.
- Deploy to staging, conduct owner acceptance testing, then production.

**Exit criteria:** All critical acceptance criteria pass; backup restore succeeds; owner can operate the bakery's main workflows in production.

## 9. Testing strategy

### Unit tests
- Dynamic option visibility and selection constraints.
- Pricing calculations and rounding.
- Cart revalidation.
- Discount eligibility, caps and usage limits.
- Order status transitions.
- Quote validity, revision and price lock.
- Payment/refund invariants.
- Capacity warning calculations.
- Notification consent and deduplication decisions.

### Integration tests
- Identity verification and protected endpoints.
- EF Core persistence and migrations.
- Transactional checkout and idempotency.
- Coupon redemption concurrency.
- Payment verification and refund state.
- Notification outbox retry behavior.
- File upload validation and storage.
- Audit event creation.

### End-to-end tests
1. Guest predefined-product order → owner approval → payment verification → ready → completed.
2. Registered customer order → order history.
3. Owner-entered phone/WhatsApp/walk-in order.
4. Website intake disabled while manual order remains possible.
5. Custom cake request → quote → revision → acceptance → pickup-date agreement.
6. Paid cancellation → full refund.
7. Coupon eligibility and one-use limit.
8. Review submission → owner approval → public display.
9. Pickup reminder creation, rescheduling and duplicate prevention.
10. Unauthorized customer access to another customer's records is denied.

## 10. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Dynamic customization becomes too generic/complex | High | Start with a constrained option/rule model and test real bakery examples |
| Pricing differs between cart and checkout | High | Single server-side pricing service; require acknowledgement for changed totals |
| Coupon race conditions | High | Transactional redemption checks and concurrency handling |
| WhatsApp provider lacks app/API coexistence | High | Verify capability before provider selection; keep provider adapter replaceable |
| Notification outage blocks order workflow | High | Durable outbox, retries and decoupled dispatch |
| Duplicate order submission | High | Idempotency key and unique request handling |
| Capacity is mistaken for automatic enforcement | Medium | Clearly label capacity as advisory and keep owner decision explicit |
| Quote accepted but pickup date unresolved | High | Separate `AcceptedPendingPickupDate` state from confirmed order |
| Backup exists but cannot restore | High | Scheduled restore tests and documented recovery procedure |
| Scope grows beyond single-owner MVP | High | Enforce explicit out-of-scope list and defer future features |

## 11. GitHub Copilot spec-driven workflow

For each feature:
1. Select one or more requirement IDs from `spec.md`.
2. Create/update a focused task in `tasks.md`.
3. Ask Copilot to inspect the existing implementation and relevant docs before proposing changes.
4. Ask for a plan before code for cross-cutting or high-risk changes.
5. Implement in small steps; do not ask Copilot to build the entire system in one prompt.
6. Review code and tests manually.
7. Run focused tests, then broader regression tests.
8. Update specification and plan when an approved requirement changes.
9. Commit only after tests and review pass.

Suggested Copilot instruction:
> Implement only the task described below. Follow `constitution.md` and `spec.md`. Do not invent requirements or change existing business rules. First inspect relevant code and identify affected modules, contracts, migrations and tests. Propose a concise implementation plan before editing. Add tests for normal, boundary and failure cases. Report changed files, commands run, test results and any unresolved decisions.

## 12. Release gates

A release cannot proceed unless:
- All critical customer and owner journeys pass.
- No known critical/high security issue remains unresolved.
- Price, discount, payment and refund invariants pass tests.
- Authorization and customer data isolation are verified.
- Notification consent and failure behavior are verified.
- Database and media backup/restore are tested.
- Production secrets/configuration are externalized.
- Owner acceptance testing is completed.
- Operational support and recovery instructions are available.
