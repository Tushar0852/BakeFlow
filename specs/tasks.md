# BakeFlow — Implementation Task Breakdown

> This document decomposes the approved BakeFlow specification and implementation plan into small, independently traceable development tasks. The project is implemented by one developer, who owns the backend, frontend, database, integration and testing activities.

## 1. Document Metadata

| Item | Value |
|---|---|
| Document Name | BakeFlow Task Breakdown |
| Related Plan | `plan.md` |
| Related Specification | `spec.md` |
| Governing Constitution | `constitution.md` |
| Version | 1.0 |
| Date | 2026-12-24 |
| Status | Draft |
| Owner | Sole Developer |
| Technology | Angular, ASP.NET Core Web API, SQL Server, EF Core |
| Development Approach | Sequential, specification-driven implementation |

## 2. Task Rules

1. Each task must have one clearly defined outcome.
2. Every task must reference relevant specification requirement IDs and acceptance criteria.
3. Tasks must be executed in dependency order unless a dependency is explicitly documented as mocked or deferred.
4. Backend business rules are authoritative; frontend validation is not a substitute for server-side validation.
5. Database schema changes must be version-controlled and reviewed before application.
6. Every business workflow must include positive and negative test scenarios.
7. A task must not introduce functionality outside the approved specification.
8. Only the files necessary for the current task should be modified.
9. AI-generated code must comply with `constitution.md`.
10. A task is not complete merely because its code compiles. Its acceptance criteria and test evidence must be satisfied.
11. Unresolved design decisions must be recorded rather than silently assumed.
12. The developer must update this document as tasks progress.

## 3. Status Definitions

| Status | Meaning |
|---|---|
| Not Started | Work has not begun |
| In Progress | Work is underway |
| Ready for Review | Implementation and initial testing are complete |
| Completed | Acceptance criteria are verified and the task is approved |
| Blocked | A dependency or unresolved decision prevents progress |

## 4. Task Priority Definitions

| Priority | Meaning |
|---|---|
| High | Required foundation or essential MVP workflow |
| Medium | Required functionality that can follow the foundational ordering workflow |
| Low | Lower-priority functionality within the agreed scope |

## 5. Detailed Task Breakdown

### Phase 1 — Project Foundation and Architecture

#### T-001 — Review and finalize project artifacts

- **Description:** Review `constitution.md`, `requirements.md`, `spec.md` and `plan.md`. Confirm that implementation tasks follow the approved requirements and architecture.
- **Priority:** High
- **Owner:** Sole Developer
- **Reviewer:** Self-review
- **Related Requirements:** NFR-001 to NFR-012
- **Related Acceptance Criteria:** AC-016, AC-017
- **Dependencies:** None
- **Expected Output:** Reviewed and consistent project documentation.
- **Test Evidence:** Requirement-to-task traceability review.
- **Status:** Not Started

**Definition of Done**

- [ ] All governing documents reviewed.
- [ ] Technology and architecture decisions are consistent.
- [ ] Unresolved decisions are recorded.
- [ ] Task dependencies are reviewed.
- [ ] Scope boundaries are understood.

#### T-002 — Establish solution and repository structure

- **Description:** Create the ASP.NET Core Web API solution and Angular application with a maintainable project structure.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** NFR-010
- **Related Acceptance Criteria:** AC-016
- **Dependencies:** T-001
- **Expected Output:** Initial backend and frontend solutions.
- **Test Evidence:** Both applications start successfully.
- **Status:** Not Started

**Definition of Done**

- [ ] Backend solution builds.
- [ ] Angular application runs.
- [ ] Project structure follows the constitution.
- [ ] Environment-specific configuration is separated.
- [ ] No secrets are committed.

#### T-003 — Configure development and environment settings

- **Description:** Configure development settings, database connection configuration, CORS, logging and environment-specific variables.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** NFR-001, NFR-007, NFR-010
- **Related Acceptance Criteria:** AC-016
- **Dependencies:** T-002
- **Expected Output:** Working application configuration.
- **Test Evidence:** Application starts with valid configuration and handles missing/invalid configuration safely.
- **Status:** Not Started

**Definition of Done**

- [ ] Development configuration is separated.
- [ ] Connection strings are externalized.
- [ ] CORS is configured for the development frontend.
- [ ] Logging is configured.
- [ ] No credentials or secrets are hardcoded.

#### T-004 — Design database architecture and ER model

- **Description:** Identify entities, relationships, keys, constraints and important indexes required by the specification.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** CAT-001 to SET-005, NFR-006
- **Related Acceptance Criteria:** AC-001 to AC-018
- **Dependencies:** T-001
- **Expected Output:** Reviewed database ER diagram and entity relationship documentation.
- **Test Evidence:** Entity and relationship coverage review against specification.
- **Status:** Not Started

**Definition of Done**

- [ ] Core entities identified.
- [ ] Entity relationships documented.
- [ ] Primary and foreign keys identified.
- [ ] Unique constraints and indexes identified where required.
- [ ] Historical order and price snapshots accounted for.
- [ ] Audit and payment/refund data retention considered.

#### T-005 — Create SQL Server database and schema scripts

- **Description:** Create the SQL Server database and version-controlled SQL scripts for the approved schema, constraints, indexes and required reference data.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** NFR-004, NFR-006, NFR-008
- **Related Acceptance Criteria:** AC-016, AC-017
- **Dependencies:** T-004
- **Expected Output:** SQL Server database and reproducible schema scripts.
- **Test Evidence:** Database creation and constraint validation.
- **Status:** Not Started

**Definition of Done**

- [ ] Database can be created from scripts.
- [ ] Tables and relationships match the approved model.
- [ ] Constraints and indexes are applied.
- [ ] Required reference data is seeded.
- [ ] Schema changes are version-controlled.

#### T-006 — Scaffold EF Core models and DbContext

- **Description:** Generate EF Core entities and DbContext using the approved Database First approach.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** NFR-004, NFR-006
- **Related Acceptance Criteria:** AC-016
- **Dependencies:** T-005
- **Expected Output:** EF Core entities and database context.
- **Test Evidence:** Successful database connectivity and basic entity query.
- **Status:** Not Started

**Definition of Done**

- [ ] EF Core models reflect the SQL schema.
- [ ] DbContext is configured.
- [ ] Relationships and constraints are represented correctly.
- [ ] Database connectivity works.
- [ ] Generated entities are not exposed directly through API responses.

#### T-007 — Establish common backend infrastructure

- **Description:** Configure dependency injection, service registration, shared DTO conventions, validation, centralized exception handling and API response behavior.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** NFR-002, NFR-007, NFR-010
- **Related Acceptance Criteria:** AC-016, AC-018
- **Dependencies:** T-002, T-006
- **Expected Output:** Reusable backend infrastructure.
- **Test Evidence:** API error handling and validation tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Dependency injection works.
- [ ] Centralized exception handling is configured.
- [ ] Validation errors return consistent responses.
- [ ] Internal exceptions do not leak sensitive details.
- [ ] Swagger/OpenAPI is enabled for development.

#### T-008 — Establish Angular application foundation

- **Description:** Configure Angular routing, shared components, API communication structure, application layout and reusable UI conventions.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** NFR-010
- **Related Acceptance Criteria:** AC-001, AC-015
- **Dependencies:** T-002
- **Expected Output:** Angular application shell.
- **Test Evidence:** Application navigation and component initialization tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Application routing works.
- [ ] Shared layout is established.
- [ ] Reusable components structure is created.
- [ ] API service conventions are established.
- [ ] Customer and admin areas have appropriate route boundaries.

### Phase 2 — Authentication and Security Foundation

#### T-009 — Implement customer and owner identity model

- **Description:** Implement the identity model required for customer accounts and the single owner/admin account. Define verified contact information and account status.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** ACC-005, ACC-006, AUTH-001, AUTH-009, AUTH-010
- **Related Acceptance Criteria:** AC-018
- **Dependencies:** T-006, T-007
- **Expected Output:** Identity entities and persistence operations.
- **Test Evidence:** Identity creation and account uniqueness tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Customer and owner identity are represented.
- [ ] Email and mobile verification states are represented.
- [ ] Unique identity constraints are enforced.
- [ ] Sensitive credentials are not stored in plaintext.
- [ ] Account status is represented.

#### T-010 — Implement secure password authentication

- **Description:** Implement password hashing, credential verification, password policy and failed-attempt lockout.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** AUTH-001, AUTH-003, AUTH-004
- **Related Acceptance Criteria:** AC-018
- **Dependencies:** T-009
- **Expected Output:** Password authentication service.
- **Test Evidence:** Valid credentials, invalid credentials, password policy and lockout tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Passwords are securely hashed.
- [ ] Minimum password requirements are enforced.
- [ ] Five consecutive failed attempts trigger the five-minute lockout.
- [ ] Valid credentials authenticate successfully.
- [ ] Plaintext passwords are never stored.

#### T-011 — Implement OTP verification service

- **Description:** Implement OTP generation, secure storage/verification, expiry, attempt limits and resend restrictions.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** AUTH-001, AUTH-005, AUTH-006, AUTH-007
- **Related Acceptance Criteria:** AC-018
- **Dependencies:** T-009
- **Expected Output:** OTP verification service.
- **Test Evidence:** Valid OTP, expired OTP, invalid attempts, resend cooldown and resend-limit tests.
- **Status:** Not Started

**Definition of Done**

- [ ] OTP expires after five minutes.
- [ ] Maximum five incorrect attempts are enforced.
- [ ] Resend cooldown is 30 seconds.
- [ ] Maximum three resends per verification session are enforced.
- [ ] OTP verification is protected against replay.
- [ ] Delivery provider integration remains isolated behind a service contract.

#### T-012 — Implement email verification and password reset

- **Description:** Implement email verification and single-use password reset workflows.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** AUTH-002, AUTH-008, AUTH-009
- **Related Acceptance Criteria:** AC-018
- **Dependencies:** T-009, T-010, T-003
- **Expected Output:** Email verification and password reset services.
- **Test Evidence:** Valid, expired, reused and invalid token tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Email verification links expire after 24 hours.
- [ ] Password reset links expire after one hour.
- [ ] Reset links are single-use.
- [ ] Successful reset invalidates the old password.
- [ ] New email/mobile cannot replace a verified contact before verification.

#### T-013 — Implement authentication APIs and authorization

- **Description:** Expose authentication APIs and enforce server-side authorization for protected customer and owner operations.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** AUTH-001 to AUTH-011, NFR-002
- **Related Acceptance Criteria:** AC-018
- **Dependencies:** T-010, T-011, T-012
- **Expected Output:** Authentication and authorization API endpoints.
- **Test Evidence:** Login, registration, unauthorized request and forbidden access tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Authentication endpoints work.
- [ ] Protected endpoints reject unauthenticated requests.
- [ ] Owner-only APIs reject customer access.
- [ ] Customer APIs enforce ownership.
- [ ] Swagger reflects protected endpoints.

#### T-014 — Implement Angular authentication experience

- **Description:** Implement customer registration/login, owner login, route protection and authenticated API communication.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** ACC-001, AUTH-001, AUTH-010
- **Related Acceptance Criteria:** AC-018
- **Dependencies:** T-008, T-013
- **Expected Output:** Angular authentication pages and protected navigation.
- **Test Evidence:** Login, registration, logout and protected-route tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Login UI works.
- [ ] Registration UI works where applicable.
- [ ] Protected routes are guarded.
- [ ] Authenticated API calls use the approved token strategy.
- [ ] Customer and owner navigation are separated.
- [ ] Authentication errors are presented safely.

### Phase 3 — Catalogue and Product Configuration

#### T-015 — Implement category management APIs

- **Description:** Implement category creation, update, ordering, deactivation and deletion subject to product associations.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** CAT-003, CAT-004
- **Related Acceptance Criteria:** AC-001
- **Dependencies:** T-006, T-007
- **Expected Output:** Category management APIs.
- **Test Evidence:** Category CRUD and product association tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Categories can be created and updated.
- [ ] Categories can be reordered.
- [ ] Products can belong to multiple categories.
- [ ] Invalid deletion of associated categories is handled according to defined rules.
- [ ] Owner-only access is enforced.

#### T-016 — Implement product management APIs

- **Description:** Implement product creation, editing, deactivation, availability and featured status.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** CAT-002, CAT-005, CAT-006, CAT-011, CAT-012
- **Related Acceptance Criteria:** AC-001, AC-002
- **Dependencies:** T-015
- **Expected Output:** Product management APIs.
- **Test Evidence:** Product CRUD, availability and historical order preservation tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Owner can manage products.
- [ ] Product availability is controlled by owner.
- [ ] Featured status and ordering work.
- [ ] Existing orders remain readable after product deactivation.
- [ ] Public users cannot access owner-only operations.

#### T-017 — Implement product image upload and validation

- **Description:** Implement secure product image upload, replacement and deletion with image size, format and content validation.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** CAT-007, CAT-008, NFR-005
- **Related Acceptance Criteria:** AC-002
- **Dependencies:** T-016
- **Expected Output:** Product image upload workflow.
- **Test Evidence:** Valid image, invalid extension, invalid content, oversized image and replacement tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Exactly one image is required for publishing a product.
- [ ] Maximum file size is five MB.
- [ ] JPG/JPEG/PNG/WEBP formats are supported.
- [ ] File signature/content is validated.
- [ ] Images are optimized for web delivery.
- [ ] Replacement and removal work correctly.

#### T-018 — Implement configurable product options

- **Description:** Implement database-driven product options, option values, mandatory/optional fields and conditional visibility.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** PRC-001, PRC-002, PRC-003
- **Related Acceptance Criteria:** AC-001, AC-002
- **Dependencies:** T-016
- **Expected Output:** Configurable product option model and APIs.
- **Test Evidence:** Multiple option combinations, conditional visibility and mandatory-field validation tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Options are configurable from admin.
- [ ] Option values are configurable.
- [ ] Mandatory and optional fields work.
- [ ] Conditional visibility works.
- [ ] Min/max selection constraints are enforced.
- [ ] No category-specific hardcoding is introduced.

#### T-019 — Implement option pricing and quantity rules

- **Description:** Implement fixed, percentage and quantity-based charges, quantity limits and configurable quantity distribution rules.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** PRC-004, PRC-005, PRC-006
- **Related Acceptance Criteria:** AC-001, AC-002
- **Dependencies:** T-018
- **Expected Output:** Product pricing and quantity validation services.
- **Test Evidence:** Pricing calculations, boundary values and quantity distribution tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Fixed charges calculate correctly.
- [ ] Percentage charges calculate correctly.
- [ ] Quantity-based charges calculate correctly.
- [ ] Quantity minimum, maximum and increments are enforced.
- [ ] Distribution constraints are enforced.
- [ ] Server-side calculations are authoritative.

#### T-020 — Implement public catalogue APIs

- **Description:** Implement public product/category listing, search, sorting and featured product retrieval.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** CAT-001, CAT-004, CAT-005, CAT-009, CAT-010, CAT-011
- **Related Acceptance Criteria:** AC-001
- **Dependencies:** T-015, T-016, T-018, T-019
- **Expected Output:** Public catalogue APIs.
- **Test Evidence:** Search, sorting, category filtering and unavailable product tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Public catalogue returns active products.
- [ ] Search supports product name and category.
- [ ] Supported sorting options work.
- [ ] Default ordering follows owner configuration.
- [ ] Featured products follow configured ordering.
- [ ] Unavailable products are not orderable.

#### T-021 — Implement customer catalogue UI

- **Description:** Build customer-facing catalogue, category navigation, product detail and product configuration screens.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** CAT-001, CAT-007, CAT-009, CAT-010, CAT-011, CAT-012, PRC-001 to PRC-007
- **Related Acceptance Criteria:** AC-001, AC-002
- **Dependencies:** T-008, T-020
- **Expected Output:** Functional customer catalogue.
- **Test Evidence:** Component tests and end-to-end product browsing/configuration scenarios.
- **Status:** Not Started

**Definition of Done**

- [ ] Customer can browse categories and products.
- [ ] Product details are displayed.
- [ ] Configurable options are rendered dynamically.
- [ ] Mandatory options are validated.
- [ ] Quantity constraints are reflected in the UI.
- [ ] Search and sorting work.

#### T-022 — Implement admin catalogue UI

- **Description:** Build owner-facing product/category management screens, availability controls, image management and configurable option administration.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** CAT-002 to CAT-008, CAT-011, PRC-001 to PRC-007
- **Related Acceptance Criteria:** AC-001, AC-002
- **Dependencies:** T-015 to T-019
- **Expected Output:** Admin catalogue management UI.
- **Test Evidence:** Admin CRUD and authorization scenarios.
- **Status:** Not Started

**Definition of Done**

- [ ] Owner can manage categories.
- [ ] Owner can manage products.
- [ ] Owner can control availability.
- [ ] Owner can upload/replace product images.
- [ ] Owner can configure options and charges.
- [ ] Unauthorized users cannot access admin screens.

### Phase 4 — Cart, Pricing and Checkout

#### T-023 — Implement cart persistence

- **Description:** Implement guest device-local cart persistence and registered account-based cart persistence.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** ACC-002, ACC-003, ACC-004
- **Related Acceptance Criteria:** AC-001
- **Dependencies:** T-018, T-019
- **Expected Output:** Cart persistence service and APIs.
- **Test Evidence:** Guest persistence, account persistence, cross-device retrieval and multiple active order tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Guest cart persists on the same browser/device.
- [ ] Registered cart is account-based.
- [ ] Registered cart can be retrieved across devices.
- [ ] Cart does not automatically expire.
- [ ] Separate orders are not merged.

#### T-024 — Implement server-side cart pricing and validation

- **Description:** Recalculate cart item prices, validate current options and availability, and detect stale prices.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** PRC-008, PRC-009, PRC-010, PRC-011
- **Related Acceptance Criteria:** AC-002
- **Dependencies:** T-019, T-023
- **Expected Output:** Cart validation and pricing service.
- **Test Evidence:** Stale price, unavailable item, invalid option and tampered client total tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Server calculates all item prices.
- [ ] Client totals are never trusted.
- [ ] Price changes are returned to the customer.
- [ ] Customer acknowledgement is required for changed prices.
- [ ] Unavailable items remain visible.
- [ ] Checkout is blocked while unavailable items remain.
- [ ] Order item snapshot data is prepared correctly.

#### T-025 — Implement repeat ordering

- **Description:** Allow registered customers to initiate a new cart using items from a previous order, with full current-catalogue validation.
- **Priority:** Medium
- **Owner:** Sole Developer
- **Related Requirements:** ACC-008, ACC-012, CAT-005, PRC-008, PRC-009
- **Related Acceptance Criteria:** AC-019, AC-020, AC-021, AC-022
- **Dependencies:** T-023, T-024, T-030
- **Expected Output:** Reorder workflow.
- **Test Evidence:** Reorder with unchanged products, changed prices, unavailable products, changed options and lead-time validation.
- **Status:** Not Started

**Definition of Done**

- [ ] Customer can initiate reorder from history.
- [ ] A new cart is created.
- [ ] Historical order is unchanged.
- [ ] Current product availability is validated.
- [ ] Current option configurations are validated.
- [ ] Current prices and discounts are recalculated.
- [ ] Price changes require acknowledgement.
- [ ] Current preparation lead-time rules apply.

#### T-026 — Implement checkout validation

- **Description:** Implement checkout validation for customer identity/contact, cart contents, current pricing, availability, discounts and preparation lead time.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** ACC-001, ACC-005, ACC-010, ACC-011, ORD-006
- **Related Acceptance Criteria:** AC-001, AC-002
- **Dependencies:** T-024
- **Expected Output:** Checkout validation service.
- **Test Evidence:** Valid checkout, invalid contact details, stale price, unavailable item and insufficient lead-time tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Guest and registered checkout are supported.
- [ ] Required contact details are validated.
- [ ] Current price is recalculated.
- [ ] Unavailable items block checkout.
- [ ] Minimum 24-hour lead time is enforced for website predefined orders.
- [ ] Customer does not select pickup time at checkout.

#### T-027 — Implement order creation and idempotency

- **Description:** Create website orders transactionally from validated checkout data and prevent duplicate submissions.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** ACC-004, PRC-009, ORD-001, NFR-004
- **Related Acceptance Criteria:** AC-001, AC-003
- **Dependencies:** T-026
- **Expected Output:** Order creation API and persistence workflow.
- **Test Evidence:** Successful order creation, duplicate request and transaction failure tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Valid checkout creates an order.
- [ ] Website order starts in `PendingApproval`.
- [ ] Order item snapshots are persisted.
- [ ] Duplicate submissions do not create duplicate orders.
- [ ] Database transaction protects order creation.
- [ ] Order identifier is unique.

#### T-028 — Implement customer cart and checkout UI

- **Description:** Build cart review, quantity updates, item removal, price-change acknowledgement and checkout pages.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** ACC-001, ACC-002, ACC-010, ACC-011, PRC-010, PRC-011
- **Related Acceptance Criteria:** AC-001, AC-002
- **Dependencies:** T-023, T-024, T-026
- **Expected Output:** Customer cart and checkout experience.
- **Test Evidence:** End-to-end cart and checkout tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Cart displays all selected products and configurations.
- [ ] Customer can update quantities and remove items.
- [ ] Price changes are clearly displayed.
- [ ] Updated prices require acknowledgement.
- [ ] Unavailable items block checkout.
- [ ] Checkout summary shows the final amount.

### Phase 5 — Order Management and Pickup

#### T-029 — Implement order state transition rules

- **Description:** Implement and validate the order status transition matrix for all specified order states.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** ORD-001, ORD-008, ORD-009, ORD-013, ORD-015, ORD-016, ORD-017
- **Related Acceptance Criteria:** AC-003, AC-009
- **Dependencies:** T-027
- **Expected Output:** Order workflow/state transition service.
- **Test Evidence:** Valid and invalid state transition tests.
- **Status:** Not Started

**Definition of Done**

- [ ] All specified order states are represented.
- [ ] Valid transitions are documented.
- [ ] Invalid transitions are rejected.
- [ ] Custom cake pending pickup-date agreement is handled.
- [ ] Completion requires verified full payment.
- [ ] State changes are auditable.

#### T-030 — Implement order history and details APIs

- **Description:** Implement customer order history, order details and ownership validation.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** ACC-008, ACC-009
- **Related Acceptance Criteria:** AC-018, AC-019
- **Dependencies:** T-027
- **Expected Output:** Customer order history APIs.
- **Test Evidence:** Own-order access, other-customer access rejection and order snapshot tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Registered customer can view order history.
- [ ] Customer can view order details.
- [ ] Customer cannot access another customer's orders.
- [ ] Historical product and price snapshots remain unchanged.
- [ ] Approved order cannot be directly edited by customer.

#### T-031 — Implement owner order management APIs

- **Description:** Implement owner order listing, filtering, approval, rejection, status updates and cancellation.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** ORD-001, ORD-008, ORD-009, ORD-015, ORD-016
- **Related Acceptance Criteria:** AC-003, AC-004, AC-009, AC-016
- **Dependencies:** T-029
- **Expected Output:** Owner order management APIs.
- **Test Evidence:** Approval, rejection, cancellation and invalid state transition tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Owner can view and filter orders.
- [ ] Website orders can be approved/rejected.
- [ ] Rejection reason is mandatory.
- [ ] Owner can update order status.
- [ ] Owner cancellation requires reason.
- [ ] Audit records are created.

#### T-032 — Implement manual order entry

- **Description:** Allow owner to enter orders received through WhatsApp, phone or walk-in channels.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** ORD-002, ORD-003, ORD-005, ORD-007
- **Related Acceptance Criteria:** AC-004, AC-005
- **Dependencies:** T-027, T-031
- **Expected Output:** Manual order creation workflow.
- **Test Evidence:** Manual order source, initial status and short-notice override tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Owner can create manual orders.
- [ ] Order source is recorded.
- [ ] Manual orders start `Confirmed`.
- [ ] Manual orders can be entered while website intake is disabled.
- [ ] Short-notice exception requires a reason.

#### T-033 — Implement website intake and business availability controls

- **Description:** Implement separate business open/closed and website intake controls.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** ORD-004, ORD-005, SET-001, SET-002
- **Related Acceptance Criteria:** AC-005
- **Dependencies:** T-031
- **Expected Output:** Order intake and business availability controls.
- **Test Evidence:** Website order rejection when paused and manual order acceptance while paused.
- **Status:** Not Started

**Definition of Done**

- [ ] Owner can pause/resume website intake.
- [ ] Backend blocks website orders while paused.
- [ ] Manual orders remain possible.
- [ ] Business open/closed state is separate.
- [ ] Customer-facing status reflects intake state.

#### T-034 — Implement pickup scheduling and capacity advisory

- **Description:** Implement pickup date/time assignment, calendar data, blocked dates, daily maximum and date-specific overrides.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** ORD-009, ORD-010, ORD-011, ORD-012, ORD-019
- **Related Acceptance Criteria:** AC-003, AC-015
- **Dependencies:** T-031
- **Expected Output:** Pickup scheduling service and APIs.
- **Test Evidence:** Pickup assignment, date override, blocked date and advisory capacity tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Owner can assign pickup date/time.
- [ ] Owner can update pickup date/time.
- [ ] Blocked dates are supported.
- [ ] Daily maximum and date overrides are supported.
- [ ] Capacity remains advisory only.
- [ ] No automatic capacity rejection is introduced.
- [ ] Pickup changes are audited.

#### T-035 — Implement order management UI

- **Description:** Build owner order queue, order details, approval/rejection actions, manual order entry and status management screens.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** ORD-001 to ORD-019
- **Related Acceptance Criteria:** AC-003, AC-004, AC-005, AC-009, AC-016
- **Dependencies:** T-031, T-032, T-033, T-034
- **Expected Output:** Admin order management interface.
- **Test Evidence:** End-to-end owner order management scenarios.
- **Status:** Not Started

**Definition of Done**

- [ ] Owner can view order queue.
- [ ] Owner can inspect order details.
- [ ] Owner can approve/reject website orders.
- [ ] Owner can create manual orders.
- [ ] Owner can update order statuses.
- [ ] Owner can assign/update pickup details.
- [ ] Owner can pause website intake.

#### T-036 — Implement order soft deletion and restoration

- **Description:** Implement soft deletion and restoration of eligible accidental/duplicate orders while preserving payment and refund records.
- **Priority:** Medium
- **Owner:** Sole Developer
- **Related Requirements:** ORD-013, ORD-014
- **Related Acceptance Criteria:** AC-016
- **Dependencies:** T-031
- **Expected Output:** Order deletion/restoration workflow.
- **Test Evidence:** Soft-delete, restore, completed-order restriction and payment record preservation tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Eligible orders can be soft-deleted.
- [ ] Completed orders cannot be deleted.
- [ ] Deleted orders can be restored.
- [ ] Payment/refund records are retained.
- [ ] Actions are audited.

### Phase 6 — Custom Cake Quotation

#### T-037 — Implement custom cake request APIs

- **Description:** Implement custom cake request creation, customer details, requested specifications and reference image validation.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** QUO-001, QUO-002, QUO-003, QUO-004
- **Related Acceptance Criteria:** AC-006
- **Dependencies:** T-017, T-007
- **Expected Output:** Custom cake request APIs.
- **Test Evidence:** Valid request, invalid request, image validation and unique request ID tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Guest and registered customers can submit requests.
- [ ] Required cake details are captured.
- [ ] One reference image is supported.
- [ ] Image size and format are validated.
- [ ] Unique request ID is generated.

#### T-038 — Implement quotation creation and revision

- **Description:** Implement owner quote creation, price/description updates, three-day validity and quote version history.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** QUO-005, QUO-007, QUO-008
- **Related Acceptance Criteria:** AC-006
- **Dependencies:** T-037
- **Expected Output:** Quotation management service.
- **Test Evidence:** Quote creation, expiry, revision and version-history tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Owner can create a quotation.
- [ ] Quote price and description are stored.
- [ ] Quote validity is three days.
- [ ] Revised quote replaces the customer-facing version.
- [ ] Previous versions remain auditable.
- [ ] Revised quote validity restarts.

#### T-039 — Implement quotation acceptance and pickup agreement

- **Description:** Implement customer acceptance/rejection, withdrawal, expiry validation, price locking and pickup-date agreement.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** QUO-006, QUO-009, QUO-010, QUO-011, QUO-012, QUO-013, QUO-014, QUO-015
- **Related Acceptance Criteria:** AC-007
- **Dependencies:** T-038, T-034
- **Expected Output:** Custom cake quote response and order conversion workflow.
- **Test Evidence:** Acceptance, rejection, expired quote, revised quote, withdrawal and pickup agreement tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Customer can accept/reject through supported workflow.
- [ ] Only latest valid quote can be accepted.
- [ ] Expired quote cannot be accepted.
- [ ] Accepted price is locked.
- [ ] Pickup date is reconfirmed after acceptance.
- [ ] Order is confirmed only after mutual pickup-date agreement.
- [ ] No advance payment is required.

#### T-040 — Implement custom cake quotation UI

- **Description:** Build customer request form, owner quotation management screen and customer quote response experience.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** QUO-001 to QUO-015
- **Related Acceptance Criteria:** AC-006, AC-007
- **Dependencies:** T-037, T-038, T-039
- **Expected Output:** Complete custom cake quotation UI.
- **Test Evidence:** End-to-end custom cake quotation workflow.
- **Status:** Not Started

**Definition of Done**

- [ ] Customer can submit request.
- [ ] Owner can view and quote requests.
- [ ] Owner can revise quotations.
- [ ] Customer can respond.
- [ ] Pickup agreement is represented.
- [ ] Quote history is available to owner.

### Phase 7 — Payments and Refunds

#### T-041 — Implement payment model and instructions

- **Description:** Implement payment records, supported methods, payment references and pending/verification states.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** PAY-001, PAY-002, PAY-005, PAY-006
- **Related Acceptance Criteria:** AC-008
- **Dependencies:** T-027, T-031
- **Expected Output:** Payment data model and APIs.
- **Test Evidence:** Payment method, duplicate payment and single full-payment constraint tests.
- **Status:** Not Started

**Definition of Done**

- [ ] UPI, bank transfer and cash pickup are represented.
- [ ] No payment gateway is introduced.
- [ ] One full payment per order is enforced.
- [ ] Payment due date behavior follows the specification.
- [ ] Payment status is separate from order status.

#### T-042 — Implement payment submission and owner verification

- **Description:** Implement customer payment reference submission and owner-side payment verification/recording.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** PAY-003, PAY-004, PAY-008
- **Related Acceptance Criteria:** AC-008, AC-009
- **Dependencies:** T-041
- **Expected Output:** Payment verification workflow.
- **Test Evidence:** Unverified reference, verified transfer, cash collection and payment correction tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Customer can submit payment reference.
- [ ] Reference does not mark payment verified.
- [ ] Owner can verify transfer.
- [ ] Owner can record cash collection.
- [ ] Corrections are audited.
- [ ] Completion remains blocked without full verified payment.

#### T-043 — Implement receipts

- **Description:** Generate unique downloadable/printable receipts for verified payments.
- **Priority:** Medium
- **Owner:** Sole Developer
- **Related Requirements:** PAY-009
- **Related Acceptance Criteria:** AC-008
- **Dependencies:** T-042
- **Expected Output:** Receipt generation service and UI.
- **Test Evidence:** Unique receipt generation and access authorization tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Receipt generated only for verified payment.
- [ ] Receipt has a unique identifier.
- [ ] Receipt includes correct order/payment details.
- [ ] Customer can access only authorized receipts.
- [ ] Receipt can be downloaded/printed.

#### T-044 — Implement refunds

- **Description:** Implement full refund records and status transitions, including cancellation-related refund handling.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** PAY-010, PAY-011, PAY-012, PAY-013
- **Related Acceptance Criteria:** AC-010
- **Dependencies:** T-031, T-042
- **Expected Output:** Refund workflow.
- **Test Evidence:** Full refund, failed refund, completed refund and payment status consistency tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Only full refunds are supported.
- [ ] Refund states are enforced.
- [ ] Payment becomes Refunded only after refund completion.
- [ ] Paid cancellation requires full refund.
- [ ] Refund history is retained and auditable.

#### T-045 — Implement payment reconciliation

- **Description:** Implement basic payment reconciliation reports and CSV/Excel exports.
- **Priority:** Medium
- **Owner:** Sole Developer
- **Related Requirements:** PAY-014, PAY-015
- **Related Acceptance Criteria:** AC-008, AC-010
- **Dependencies:** T-042, T-044
- **Expected Output:** Payment reconciliation reports.
- **Test Evidence:** Report totals and exported data consistency tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Receipts are included.
- [ ] Payment methods are included.
- [ ] Pending verification is included.
- [ ] Refunds and outstanding balances are included.
- [ ] CSV export works.
- [ ] Excel export works.

#### T-046 — Implement payment UI

- **Description:** Build customer payment instructions/reference submission and owner payment verification/refund management screens.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** PAY-001 to PAY-013
- **Related Acceptance Criteria:** AC-008, AC-009, AC-010
- **Dependencies:** T-041 to T-044
- **Expected Output:** Customer and owner payment interfaces.
- **Test Evidence:** End-to-end payment verification and refund scenarios.
- **Status:** Not Started

**Definition of Done**

- [ ] Customer sees configured payment instructions.
- [ ] Customer can submit payment reference.
- [ ] Owner can verify payment.
- [ ] Owner can manage refund status.
- [ ] Receipt is accessible after verification.
- [ ] UI reflects payment status accurately.

### Phase 8 — Discounts and Coupons

#### T-047 — Implement discount configuration

- **Description:** Implement fixed and percentage discounts, eligibility, validity, caps, product selection and active state.
- **Priority:** Medium
- **Owner:** Sole Developer
- **Related Requirements:** DSC-001, DSC-002, DSC-009, DSC-010
- **Related Acceptance Criteria:** AC-013
- **Dependencies:** T-024
- **Expected Output:** Discount management APIs.
- **Test Evidence:** Discount configuration and eligibility tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Fixed discounts work.
- [ ] Percentage discounts work.
- [ ] Minimum order value is enforced.
- [ ] Eligible product selection works.
- [ ] Validity dates are enforced.
- [ ] Optional percentage cap works.
- [ ] Owner can activate/deactivate discounts.

#### T-048 — Implement coupon validation and redemption

- **Description:** Implement coupon codes, case-sensitive validation, redemption limits, one-discount rule and redemption restoration.
- **Priority:** Medium
- **Owner:** Sole Developer
- **Related Requirements:** DSC-003, DSC-004, DSC-005, DSC-006, DSC-007, DSC-008, DSC-011, DSC-012
- **Related Acceptance Criteria:** AC-013
- **Dependencies:** T-047, T-027, T-039
- **Expected Output:** Coupon validation and redemption service.
- **Test Evidence:** Invalid code, case sensitivity, stacking prevention, per-mobile limit and cancellation restoration tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Coupon codes are case-sensitive.
- [ ] One discount per order is enforced.
- [ ] Customer can choose one eligible discount.
- [ ] Per-verified-mobile redemption limit works.
- [ ] Global redemption limit works.
- [ ] Redemption is counted at the specified milestone.
- [ ] Eligible cancellation restores usage with audit record.

#### T-049 — Implement discount reporting and UI

- **Description:** Build discount administration, checkout discount selection and discount usage reports.
- **Priority:** Medium
- **Owner:** Sole Developer
- **Related Requirements:** DSC-013, DSC-014
- **Related Acceptance Criteria:** AC-013
- **Dependencies:** T-047, T-048
- **Expected Output:** Discount UI and reporting.
- **Test Evidence:** Checkout discount selection and report/export tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Owner can manage discounts.
- [ ] Customer can select an eligible discount.
- [ ] Checkout shows discount amount.
- [ ] Usage reports show redemptions and total discount.
- [ ] Associated orders are included.
- [ ] CSV and Excel export work.
- [ ] No offers page is introduced.

### Phase 9 — Notifications and Communication

#### T-050 — Define notification provider contracts

- **Description:** Evaluate and document WhatsApp Business Platform, SMS and email provider integration requirements. Verify official API use and WhatsApp Business App coexistence before selecting a provider.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** MSG-001, MSG-007, MSG-008
- **Related Acceptance Criteria:** AC-011, AC-012
- **Dependencies:** T-001
- **Expected Output:** Approved provider decision and integration contracts.
- **Test Evidence:** Provider capability and configuration verification.
- **Status:** Not Started

**Definition of Done**

- [ ] WhatsApp provider capability is verified.
- [ ] Business App coexistence is verified.
- [ ] SMS provider requirements are documented.
- [ ] Email provider requirements are documented.
- [ ] Provider secrets/configuration are externalized.
- [ ] Unresolved provider decisions are recorded.

#### T-051 — Implement notification consent

- **Description:** Implement independent WhatsApp, SMS and email transactional consent capture and timestamp storage.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** MSG-001, MSG-002
- **Related Acceptance Criteria:** AC-012
- **Dependencies:** T-009
- **Expected Output:** Notification preference model and APIs.
- **Test Evidence:** Independent consent and non-preselected preference tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Each channel has independent consent.
- [ ] Consent is optional.
- [ ] No channel is preselected.
- [ ] Consent timestamps are recorded.
- [ ] Notification dispatch respects consent.

#### T-052 — Implement notification outbox and delivery worker

- **Description:** Implement durable outbound notification records, background processing, retry, deduplication and delivery logs.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** MSG-005, MSG-006, NFR-007
- **Related Acceptance Criteria:** AC-011
- **Dependencies:** T-007, T-050
- **Expected Output:** Notification outbox and background worker.
- **Test Evidence:** Retry, duplicate prevention, provider failure and delivery status tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Notifications are persisted before delivery.
- [ ] Worker processes pending notifications.
- [ ] Retry policy is implemented.
- [ ] Duplicate notifications are prevented.
- [ ] Delivery attempts are logged.
- [ ] Notification failure does not roll back order/payment operations.

#### T-053 — Implement transactional notifications

- **Description:** Integrate notifications with order, quote, pickup, payment, cancellation and refund events.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** MSG-003, MSG-007, MSG-009
- **Related Acceptance Criteria:** AC-011
- **Dependencies:** T-052, T-031, T-039, T-042, T-044
- **Expected Output:** Event-driven transactional notifications.
- **Test Evidence:** Notification generation for each specified business event.
- **Status:** Not Started

**Definition of Done**

- [ ] Order acknowledgement notification works.
- [ ] Approval/rejection notification works.
- [ ] Quote notification works.
- [ ] Pickup notification works.
- [ ] Payment/refund/cancellation notifications work.
- [ ] WhatsApp template requirements are respected.
- [ ] Customer WhatsApp contact link is available.

#### T-054 — Implement pickup reminders and owner alerts

- **Description:** Implement 24-hour pickup reminders, rescheduling behavior and owner new-order alerts.
- **Priority:** Medium
- **Owner:** Sole Developer
- **Related Requirements:** MSG-004, MSG-011
- **Related Acceptance Criteria:** AC-011
- **Dependencies:** T-034, T-052
- **Expected Output:** Scheduled pickup reminder and owner alert workflows.
- **Test Evidence:** Reminder timing, reschedule and duplicate prevention tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Reminder is scheduled 24 hours before pickup.
- [ ] Eligible consent channels are respected.
- [ ] Rescheduling updates reminder.
- [ ] Duplicate reminders are prevented.
- [ ] Owner receives dashboard and WhatsApp new-order alerts.

#### T-055 — Implement notification preference and status UI

- **Description:** Build customer notification preferences and owner delivery monitoring screens.
- **Priority:** Medium
- **Owner:** Sole Developer
- **Related Requirements:** MSG-001, MSG-002, MSG-004, MSG-006
- **Related Acceptance Criteria:** AC-011, AC-012
- **Dependencies:** T-051, T-052
- **Expected Output:** Notification management UI.
- **Test Evidence:** Consent UI and delivery log access tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Customer can manage notification preferences.
- [ ] Consent is not preselected.
- [ ] Owner can view delivery logs.
- [ ] Failed notifications are identifiable.
- [ ] Protected access is enforced.

### Phase 10 — Reviews and Administration

#### T-056 — Implement review submission and moderation APIs

- **Description:** Implement public review submission, optional image, moderation, owner replies and review filtering.
- **Priority:** Medium
- **Owner:** Sole Developer
- **Related Requirements:** REV-001 to REV-009
- **Related Acceptance Criteria:** AC-014
- **Dependencies:** T-017, T-007
- **Expected Output:** Review management APIs.
- **Test Evidence:** Submission, moderation, hidden review and filtering tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Guest and registered visitors can submit reviews.
- [ ] Display name and rating are required.
- [ ] Optional image is validated.
- [ ] Reviews require approval before publication.
- [ ] Owner can reply, hide and soft-delete.
- [ ] Individual ratings are displayed without average calculation.
- [ ] Filtering and sorting work.

#### T-057 — Implement customer review UI

- **Description:** Build product/bakery review submission and approved review display.
- **Priority:** Medium
- **Owner:** Sole Developer
- **Related Requirements:** REV-001, REV-002, REV-003, REV-008, REV-009
- **Related Acceptance Criteria:** AC-014
- **Dependencies:** T-056
- **Expected Output:** Customer review experience.
- **Test Evidence:** Review submission and public visibility tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Customer can submit review.
- [ ] Customer can upload optional image.
- [ ] Only approved reviews are displayed.
- [ ] Individual rating display works.
- [ ] Filter and newest-first sorting work.

#### T-058 — Implement admin dashboard

- **Description:** Implement operational dashboard metrics and upcoming pickup visibility.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** DASH-001
- **Related Acceptance Criteria:** AC-015
- **Dependencies:** T-031, T-034, T-042
- **Expected Output:** Admin dashboard APIs and UI.
- **Test Evidence:** Metric calculation and dashboard data consistency tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Today's orders are displayed.
- [ ] Approval queue is displayed.
- [ ] Preparing and ready-for-pickup counts are displayed.
- [ ] Verified revenue received today is displayed.
- [ ] Pending verification is displayed.
- [ ] Upcoming pickups are displayed.

#### T-059 — Implement basic business analytics

- **Description:** Implement order/revenue trends, best-selling products and date filters.
- **Priority:** Medium
- **Owner:** Sole Developer
- **Related Requirements:** DASH-002, DASH-003, DASH-004, DASH-005
- **Related Acceptance Criteria:** AC-015
- **Dependencies:** T-058
- **Expected Output:** Basic analytics APIs and UI.
- **Test Evidence:** Date-range calculations and aggregate consistency tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Seven-day filter works.
- [ ] Thirty-day filter works.
- [ ] Custom date range works.
- [ ] Order trends are displayed.
- [ ] Revenue trends are displayed.
- [ ] Best-selling products are displayed.
- [ ] No customer purchase-behaviour analytics or analytics export is introduced.

#### T-060 — Implement bakery settings management

- **Description:** Implement owner-editable bakery identity, contact, pickup, payment instructions and availability settings.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** SET-001, SET-002, SET-003, SET-004, SET-005
- **Related Acceptance Criteria:** AC-005, AC-015
- **Dependencies:** T-007, T-033
- **Expected Output:** Bakery settings APIs and UI.
- **Test Evidence:** Settings persistence and public display tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Bakery name and logo are editable.
- [ ] Pickup address is editable.
- [ ] Contact/WhatsApp number is editable.
- [ ] UPI ID/QR and bank instructions are editable.
- [ ] Business open/closed state is editable.
- [ ] Website intake state remains independent.
- [ ] Asia/Kolkata timezone is applied.
- [ ] One bakery location is supported.

### Phase 11 — Audit, Reliability and Security Hardening

#### T-061 — Implement audit logging

- **Description:** Implement audit records for critical business actions, including actor, timestamp, action and before/after values.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** NFR-006, ORD-013, ORD-016, PAY-008, QUO-008, DSC-010
- **Related Acceptance Criteria:** AC-016
- **Dependencies:** T-007
- **Expected Output:** Reusable audit logging service.
- **Test Evidence:** Audit entry creation and immutability/access tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Critical actions are audited.
- [ ] Actor and timestamp are captured.
- [ ] Relevant before/after values are recorded.
- [ ] Audit records cannot be casually modified through application APIs.
- [ ] Sensitive information is not unnecessarily logged.

#### T-062 — Implement API security and abuse prevention

- **Description:** Review and implement rate limiting, input validation, authorization checks, upload security and duplicate request protection.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** AUTH-010, NFR-001, NFR-002, NFR-003, NFR-004, NFR-005
- **Related Acceptance Criteria:** AC-002, AC-016, AC-018
- **Dependencies:** T-013, T-017, T-027
- **Expected Output:** Hardened API security configuration.
- **Test Evidence:** Unauthorized access, invalid input, rate-limit and malicious upload tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Authorization is enforced server-side.
- [ ] Public endpoints have rate limits.
- [ ] Input validation is applied.
- [ ] File uploads are securely validated.
- [ ] Duplicate order submissions are prevented.
- [ ] Secrets are not exposed.

#### T-063 — Implement structured logging and exception monitoring

- **Description:** Finalize structured application logging, global exception handling and operational error visibility.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** NFR-007
- **Related Acceptance Criteria:** AC-011, AC-016
- **Dependencies:** T-007
- **Expected Output:** Operational logging and exception handling.
- **Test Evidence:** Exception scenarios and log inspection.
- **Status:** Not Started

**Definition of Done**

- [ ] Structured logs are available.
- [ ] Unhandled exceptions are handled centrally.
- [ ] Sensitive data is excluded from logs.
- [ ] Errors are traceable.
- [ ] Notification failures are distinguishable from business-operation failures.

#### T-064 — Implement backup and recovery

- **Description:** Configure daily encrypted database backups, separate storage, 30-day retention and media backup/recovery procedures.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** NFR-008, NFR-009, NFR-010, NFR-011
- **Related Acceptance Criteria:** AC-017
- **Dependencies:** T-005, T-017
- **Expected Output:** Backup and recovery configuration/documentation.
- **Test Evidence:** Successful non-production restore test.
- **Status:** Not Started

**Definition of Done**

- [ ] Daily database backup is configured.
- [ ] Thirty-day retention is configured.
- [ ] Backup storage is separate and encrypted.
- [ ] Media backup is included.
- [ ] Restore procedure is documented.
- [ ] Restore test is completed and recorded.

### Phase 12 — Integration and Final Verification

#### T-065 — Backend unit test completion

- **Description:** Complete unit tests for services, validation, pricing, order transitions, quotation, payments, discounts and other business rules.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** All implemented functional requirements
- **Related Acceptance Criteria:** AC-001 to AC-018, AC-019 to AC-022
- **Dependencies:** T-015 to T-064
- **Expected Output:** Backend unit test suite.
- **Test Evidence:** Passing automated unit tests and recorded coverage results.
- **Status:** Not Started

**Definition of Done**

- [ ] Pricing calculations are tested.
- [ ] Order transitions are tested.
- [ ] Quote validity and acceptance are tested.
- [ ] Payment/refund rules are tested.
- [ ] Discount rules are tested.
- [ ] Authorization and validation behavior are tested.
- [ ] Tests pass.

#### T-066 — Backend API integration tests

- **Description:** Test API/database interactions and complete business workflows across backend modules.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** All implemented functional requirements
- **Related Acceptance Criteria:** AC-001 to AC-018, AC-019 to AC-022
- **Dependencies:** T-065
- **Expected Output:** Backend integration test suite.
- **Test Evidence:** Passing integration tests using an isolated test environment.
- **Status:** Not Started

**Definition of Done**

- [ ] Catalogue APIs are tested.
- [ ] Checkout/order APIs are tested.
- [ ] Custom quote APIs are tested.
- [ ] Payment/refund APIs are tested.
- [ ] Notification failure scenarios are tested.
- [ ] Data integrity is verified.
- [ ] Tests pass.

#### T-067 — Angular component and service tests

- **Description:** Complete frontend tests for important components, services, forms, navigation and user interactions.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** All customer and admin UI requirements
- **Related Acceptance Criteria:** AC-001 to AC-018, AC-019 to AC-022
- **Dependencies:** T-065
- **Expected Output:** Angular automated test suite.
- **Test Evidence:** Passing frontend tests.
- **Status:** Not Started

**Definition of Done**

- [ ] Authentication UI is tested.
- [ ] Catalogue and configuration UI is tested.
- [ ] Cart and checkout UI is tested.
- [ ] Admin workflows are tested.
- [ ] Important form validation is tested.
- [ ] Tests pass.

#### T-068 — End-to-end business workflow testing

- **Description:** Validate complete customer and owner workflows from catalogue discovery through order completion, payment and refund where applicable.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** All applicable functional requirements
- **Related Acceptance Criteria:** AC-001 to AC-018, AC-019 to AC-022
- **Dependencies:** T-066, T-067
- **Expected Output:** End-to-end test evidence.
- **Test Evidence:** Documented end-to-end scenarios and results.
- **Status:** Not Started

**Definition of Done**

- [ ] Guest predefined order workflow passes.
- [ ] Registered customer order workflow passes.
- [ ] Owner manual order workflow passes.
- [ ] Custom cake quotation workflow passes.
- [ ] Payment verification and refund workflow passes.
- [ ] Repeat-ordering workflow passes.
- [ ] Notification failure does not break order workflow.
- [ ] Customer data isolation is verified.

#### T-069 — Constitution and specification compliance review

- **Description:** Review the completed implementation against the governing constitution, approved specification and task acceptance criteria.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** NFR-001 to NFR-012
- **Related Acceptance Criteria:** AC-001 to AC-022
- **Dependencies:** T-068
- **Expected Output:** Compliance review record.
- **Test Evidence:** Completed compliance checklist and traceability matrix.
- **Status:** Not Started

**Definition of Done**

- [ ] Technology choices match the constitution.
- [ ] Architecture boundaries are respected.
- [ ] No unapproved scope is introduced.
- [ ] Security requirements are reviewed.
- [ ] All acceptance criteria have evidence.
- [ ] Deviations are documented.

#### T-070 — Prepare deployment and handover documentation

- **Description:** Prepare production configuration, deployment instructions, environment setup, operational documentation and final project handover.
- **Priority:** High
- **Owner:** Sole Developer
- **Related Requirements:** NFR-008, NFR-009, NFR-010, NFR-011, NFR-012
- **Related Acceptance Criteria:** AC-017
- **Dependencies:** T-064, T-069
- **Expected Output:** Deployment and operational documentation.
- **Test Evidence:** Deployment rehearsal and documented setup verification.
- **Status:** Not Started

**Definition of Done**

- [ ] Deployment instructions are complete.
- [ ] Environment variables and secrets are documented safely.
- [ ] Database setup is documented.
- [ ] Backup and restore instructions are available.
- [ ] Data retention decisions are recorded.
- [ ] Performance and recovery targets are recorded or explicitly marked pending.
- [ ] Final handover checklist is complete.

## 6. Task Breakdown Matrix

| Task ID | Task | Priority | Dependencies | Status |
|---|---|---|---|---|
| T-001 | Review and finalize project artifacts | High | None | Not Started |
| T-002–T-008 | Foundation and architecture | High | T-001 and preceding foundation tasks | Not Started |
| T-009–T-014 | Authentication and security foundation | High | T-006–T-013 | Not Started |
| T-015–T-022 | Catalogue and product configuration | High | T-006–T-019 | Not Started |
| T-023–T-028 | Cart, pricing and checkout | High | Catalogue and pricing tasks | Not Started |
| T-029–T-036 | Order management and pickup | High | Checkout and order creation | Not Started |
| T-037–T-040 | Custom cake quotation | High | Upload and order foundations | Not Started |
| T-041–T-046 | Payments and refunds | High | Order management | Not Started |
| T-047–T-049 | Discounts and coupons | Medium | Pricing and order milestones | Not Started |
| T-050–T-055 | Notifications and communication | High/Medium | Provider decision and business events | Not Started |
| T-056–T-057 | Reviews | Medium | Upload and API foundation | Not Started |
| T-058–T-060 | Dashboard, analytics and settings | High/Medium | Order and payment data | Not Started |
| T-061–T-064 | Audit, reliability and security | High | Relevant foundational modules | Not Started |
| T-065–T-070 | Testing, compliance and handover | High | Implementation tasks | Not Started |

## 7. Requirement Coverage

| Requirement Group | Implementation Tasks |
|---|---|
| CAT-001 to CAT-012 | T-015 to T-022 |
| PRC-001 to PRC-011 | T-018, T-019, T-024, T-025, T-026 |
| ACC-001 to ACC-012 | T-014, T-023, T-025, T-026, T-028, T-030 |
| AUTH-001 to AUTH-011 | T-009 to T-014, T-062 |
| ORD-001 to ORD-019 | T-027, T-029 to T-036 |
| QUO-001 to QUO-015 | T-037 to T-040 |
| PAY-001 to PAY-015 | T-041 to T-046 |
| DSC-001 to DSC-014 | T-047 to T-049 |
| MSG-001 to MSG-011 | T-050 to T-055 |
| REV-001 to REV-009 | T-056, T-057 |
| DASH-001 to DASH-005 | T-058, T-059 |
| SET-001 to SET-005 | T-033, T-060 |
| NFR-001 to NFR-012 | T-003, T-005 to T-007, T-009 to T-014, T-052, T-061 to T-070 |

## 8. Acceptance Criteria Coverage

| Acceptance Criteria | Implementation Tasks | Verification Tasks |
|---|---|---|
| AC-001 | T-015 to T-028 | T-065, T-066, T-068 |
| AC-002 | T-017 to T-026 | T-065, T-066, T-068 |
| AC-003 | T-027, T-029, T-031, T-034 | T-065, T-066, T-068 |
| AC-004 | T-032, T-035 | T-066, T-068 |
| AC-005 | T-033, T-060 | T-066, T-068 |
| AC-006 | T-037, T-038, T-039, T-040 | T-065, T-066, T-068 |
| AC-007 | T-039, T-040 | T-065, T-066, T-068 |
| AC-008 | T-041, T-042, T-043, T-045, T-046 | T-065, T-066, T-068 |
| AC-009 | T-029, T-042 | T-065, T-066, T-068 |
| AC-010 | T-044, T-045, T-046 | T-065, T-066, T-068 |
| AC-011 | T-050, T-052, T-053, T-054, T-055 | T-065, T-066, T-068 |
| AC-012 | T-051, T-055 | T-065, T-067, T-068 |
| AC-013 | T-047, T-048, T-049 | T-065, T-066, T-068 |
| AC-014 | T-056, T-057 | T-065, T-066, T-067 |
| AC-015 | T-058, T-059, T-060 | T-065, T-066, T-067 |
| AC-016 | T-061, T-062, T-063 | T-065, T-066, T-069 |
| AC-017 | T-064, T-070 | T-066, T-069 |
| AC-018 | T-009 to T-014, T-030, T-062 | T-065, T-066, T-068 |
| AC-019 | T-025, T-030 | T-065, T-066, T-068 |
| AC-020 | T-024, T-025 | T-065, T-066, T-068 |
| AC-021 | T-024, T-025 | T-065, T-066, T-068 |
| AC-022 | T-025, T-026 | T-065, T-066, T-068 |

## 9. Single-Developer Ownership

| Responsibility | Owner | Review Method |
|---|---|---|
| Requirements and specification maintenance | Sole Developer | Traceability review |
| Architecture and database design | Sole Developer | Schema and architecture review |
| ASP.NET Core backend | Sole Developer | Unit and integration tests |
| SQL Server and EF Core | Sole Developer | Schema and data integrity tests |
| Angular frontend | Sole Developer | Component and end-to-end tests |
| Authentication and authorization | Sole Developer | Security and negative-path tests |
| External provider integration | Sole Developer | Provider contract and integration tests |
| Testing and integration | Sole Developer | Automated test suite |
| Deployment and documentation | Sole Developer | Deployment rehearsal and checklist |

**Review policy:** Since this is a single-developer project, an independent human reviewer is not assumed. High-impact changes should receive explicit self-review, automated verification and a review of the relevant specification and constitution requirements.

## 10. Implementation Milestones

Milestones are dependency-based rather than fixed calendar commitments. Work should proceed sequentially, and a milestone is complete only when its exit criteria are verified.

### Milestone 1 — Foundation Ready

**Tasks:** T-001 to T-008

- Review governing documents.
- Establish repository and solution structure.
- Configure environments.
- Design database schema.
- Create SQL scripts and database.
- Scaffold EF Core.
- Establish backend and frontend foundations.

**Exit Criteria**

- Backend and Angular applications start.
- Database schema is created reproducibly.
- EF Core connectivity works.
- Architecture and project structure are reviewed.

### Milestone 2 — Secure Application Baseline

**Tasks:** T-009 to T-014

- Implement identity model.
- Implement password authentication.
- Implement OTP and email verification.
- Implement authorization.
- Integrate Angular authentication.

**Exit Criteria**

- Customer and owner authentication work.
- Protected APIs enforce authorization.
- Account verification and lockout rules are tested.
- Customer and owner access boundaries are enforced.

### Milestone 3 — Catalogue and Ordering Foundation

**Tasks:** T-015 to T-036

- Implement catalogue and product configuration.
- Implement cart and server-side pricing.
- Implement checkout and order creation.
- Implement order history and repeat ordering.
- Implement owner order operations and pickup scheduling.

**Exit Criteria**

- Customer can browse and configure products.
- Cart and checkout enforce server-side rules.
- Website orders enter `PendingApproval`.
- Owner can manage website and manually entered orders.
- Pickup scheduling works.
- Repeat ordering creates a new cart and preserves historical order data.

### Milestone 4 — Custom Cake and Payment Workflows

**Tasks:** T-037 to T-046

- Implement custom cake requests and quotations.
- Implement quote acceptance and pickup agreement.
- Implement payment verification.
- Implement receipts and refunds.
- Implement reconciliation exports.

**Exit Criteria**

- Custom cake quote lifecycle works.
- Accepted price is locked.
- Pickup agreement is required before order confirmation.
- Payment verification is owner-controlled.
- Full refund workflow works.

### Milestone 5 — Supporting Business Features

**Tasks:** T-047 to T-060

- Implement discounts and coupons.
- Implement notification consent and delivery.
- Implement pickup reminders.
- Implement reviews and moderation.
- Implement dashboard, analytics and settings.

**Exit Criteria**

- Discount eligibility and redemption rules work.
- Transactional notifications are reliable and consent-aware.
- Reviews require moderation.
- Dashboard metrics and settings are accurate.

### Milestone 6 — Reliability and Release Readiness

**Tasks:** T-061 to T-070

- Implement audit logging.
- Harden APIs and application security.
- Configure backups and recovery.
- Complete backend/frontend tests.
- Run end-to-end workflows.
- Review specification and constitution compliance.
- Prepare deployment documentation.

**Exit Criteria**

- Required tests pass.
- Critical workflows have evidence.
- Backup restoration has been tested.
- Security and authorization checks pass.
- Traceability is complete.
- Deployment documentation is available.

## 11. Blockers and Decisions

| ID | Type | Description | Owner | Status |
|---|---|---|---|---|
| D-001 | Decision | Confirm exact Angular and .NET versions against the repository and supported releases. | Sole Developer | Pending |
| D-002 | Decision | Select hosting and media storage provider. | Sole Developer | Pending |
| D-003 | Decision | Verify WhatsApp Business Platform provider and Business App coexistence support. | Sole Developer | Pending |
| D-004 | Decision | Select SMS and email providers. | Sole Developer | Pending |
| D-005 | Decision | Finalize order status transition matrix. | Sole Developer | Pending |
| D-006 | Decision | Define data retention policy. | Sole Developer | Pending |
| D-007 | Decision | Define performance, availability, RPO and RTO targets. | Sole Developer | Pending |
| D-008 | Decision | Finalize backup and media recovery implementation. | Sole Developer | Pending |

A task depending on an unresolved decision must not silently invent a business rule or infrastructure choice. Where possible, independent work can continue using an explicitly documented interface or mock.

## 12. Completion Checklist

### Project foundation

- [ ] Solution structure follows the constitution.
- [ ] Database schema and scripts are version-controlled.
- [ ] EF Core models and DbContext are verified.
- [ ] Backend and frontend configurations are separated.

### Functional implementation

- [ ] Catalogue and configurable products work.
- [ ] Pricing and quantity validation work.
- [ ] Guest and registered cart behavior works.
- [ ] Checkout and order creation work.
- [ ] Repeat ordering works.
- [ ] Owner order management and manual order entry work.
- [ ] Pickup scheduling works.
- [ ] Custom cake quotation workflow works.
- [ ] Payment verification and refunds work.
- [ ] Discounts and coupons work.
- [ ] Notifications and consent work.
- [ ] Reviews and moderation work.
- [ ] Dashboard, analytics and settings work.

### Security and reliability

- [ ] Authentication and authorization tests pass.
- [ ] Customer data isolation is verified.
- [ ] File upload validation is tested.
- [ ] Audit logging is implemented.
- [ ] Structured logging and exception handling are verified.
- [ ] Backup and restore test is completed.
- [ ] No secrets are committed.

### Testing and release

- [ ] Backend unit tests pass.
- [ ] Backend integration tests pass.
- [ ] Angular tests pass.
- [ ] End-to-end workflows pass.
- [ ] All acceptance criteria map to test evidence.
- [ ] All implementation tasks map to requirement IDs.
- [ ] Constitution compliance is verified.
- [ ] Swagger and technical documentation are updated.
- [ ] Deployment instructions are complete.
- [ ] Remaining blockers are resolved or explicitly documented.

## 13. Task Execution and Change Management

1. Execute one task at a time wherever practical.
2. Before implementation, review the task's dependencies and related specification sections.
3. Ask GitHub Copilot to implement only the current approved task.
4. Review generated code before accepting it.
5. Run the relevant tests and record actual results.
6. Update task status only after its Definition of Done is satisfied.
7. If implementation reveals a missing requirement, record it as a decision/blocker instead of adding an unapproved behavior.
8. When an approved requirement changes, update `spec.md`, affected tasks, acceptance criteria and tests.
9. Do not mark a task completed based only on code generation or compilation.
10. Keep this task document synchronized with actual project progress.

