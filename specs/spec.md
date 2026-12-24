# BakeFlow — Product Specification

> Defines the product behavior and verifiable requirements. `constitution.md` governs engineering rules; `plan.md` describes implementation sequencing.

## 1. Metadata

| Field | Value |
|---|---|
| Project | BakeFlow |
| Version | 1.1 |
| Status | Draft for owner review |
| Governing constitution | `constitution.md` |
| Business requirements | `requirements.md` |

## 2. Product overview

BakeFlow is a customer-facing bakery ordering website with an owner-only administration dashboard. It supports predefined products, configurable customizations, custom cake quotations, centralized order management, manual payments, pickup scheduling, reviews and discounts.

The MVP supports cakes, cupcakes, donuts, pastries and jar cakes. Customers can place orders through the website, while the owner can enter orders received through WhatsApp, phone or walk-in channels.

The system centralizes all orders and related operational activities in one administration dashboard.

## 3. Actors

- **Guest customer:** Browses, maintains a device-local cart, checks out and submits custom cake requests.
- **Registered customer:** All guest capabilities plus account profile, cross-device cart and order history.
- **Owner/Admin:** Sole administrator in MVP; manages the complete bakery workflow.
- **External providers:** WhatsApp Business Platform/provider, SMS and email delivery services. Provider choice is pending verification.

## 4. Functional requirements

### 4.1 Catalogue and product administration

| ID | Requirement |
|---|---|
| CAT-001 | Public users can browse available products and categories. |
| CAT-002 | Owner can create, edit, deactivate and manage products. |
| CAT-003 | Owner can create, rename, reorder, deactivate and delete categories subject to product associations. |
| CAT-004 | A product can belong to multiple categories. |
| CAT-005 | Owner can manually set product availability. Unavailable products cannot be ordered. |
| CAT-006 | Existing orders remain manageable if a product is later unavailable. |
| CAT-007 | Product publishing requires exactly one valid catalogue image, maximum 5 MB, JPG/JPEG/PNG/WEBP. |
| CAT-008 | Owner can replace/remove product image; uploaded catalogue images are optimized for web delivery. |
| CAT-009 | Product search supports name and category. |
| CAT-010 | Sorting supports price ascending, price descending and newest; owner controls default order. |
| CAT-011 | Owner can mark products featured; featured items are ordered by latest addition. |
| CAT-012 | Product types include cakes, cupcakes, donuts, pastries and jar cakes with the option sets in `requirements.md`. |

### 4.2 Customization and pricing

| ID | Requirement |
|---|---|
| PRC-001 | Owner can configure product options and values without category-specific code changes. |
| PRC-002 | Multiple options may be combined and conditional visibility rules may control which options appear. |
| PRC-003 | Owner configures mandatory/optional fields and min/max selection constraints. |
| PRC-004 | Owner configures fixed, percentage and quantity-based option charges. |
| PRC-005 | Owner configures per-product quantity minimum, maximum and increment. |
| PRC-006 | Configurable quantity distribution rules are supported, such as flavour quantities summing to box quantity. |
| PRC-007 | Optional item-level special instructions are supported. |
| PRC-008 | Server recalculates all prices and discounts; client totals are not trusted. |
| PRC-009 | Order items preserve product, option, quantity and price snapshots. |
| PRC-010 | Cart price changes are shown to the customer and acknowledged before checkout. |
| PRC-011 | Unavailable cart items remain visible with warning and block checkout until removed. |

### 4.3 Cart, account and checkout

| ID | Requirement |
|---|---|
| ACC-001 | Guest checkout and optional customer registration are supported. |
| ACC-002 | Guest cart persists on the same device/browser; registered cart is account-based and cross-device. |
| ACC-003 | Carts do not automatically expire. |
| ACC-004 | A customer may have multiple active orders; separate orders are not merged. |
| ACC-005 | Registration collects full name, email and mobile number; residential address is not required. |
| ACC-006 | Authentication supports email/password and mobile OTP, linkable after verification. |
| ACC-007 | Guest orders can be linked to an account after mobile verification. |
| ACC-008 | Customer can view own order history and detailed order/payment information. |
| ACC-009 | Customer cannot edit an approved order directly; changes are coordinated through owner/WhatsApp. |
| ACC-010 | Checkout displays products, customizations, quantities, discount and final amount. |
| ACC-011 | Customer does not choose pickup time at checkout. |
| ACC-012 | Registered customer can start a new cart from a previous order. Current product availability, options, quantities, prices, discounts and preparation lead time must be revalidated. |

**Repeat-ordering rules:**

1. Reordering creates a new cart and a new order; it does not duplicate or modify the historical order.
2. Historical order details and price snapshots remain unchanged.
3. Current product availability and configuration are checked against the current catalogue.
4. Current prices and applicable discounts are recalculated by the server.
5. If a product or option is no longer available, the customer must remove or reconfigure the affected item before checkout.
6. If the price changes, the customer must acknowledge the updated price before checkout.
7. Current preparation lead-time rules apply to the new order.

### 4.4 Authentication and account protection

| ID | Requirement |
|---|---|
| AUTH-001 | Email/password and mobile OTP authentication are supported. |
| AUTH-002 | Email/password registration requires email verification; link valid 24 hours. |
| AUTH-003 | Password minimum is 8 characters with uppercase, lowercase, number and special character. |
| AUTH-004 | Five consecutive incorrect password attempts cause a 5-minute lockout. |
| AUTH-005 | OTP is valid 5 minutes; maximum 5 incorrect attempts. |
| AUTH-006 | OTP resend cooldown is 30 seconds; maximum 3 resends per verification session. |
| AUTH-007 | Same OTP is sent by SMS and WhatsApp simultaneously where both are available. |
| AUTH-008 | Password reset uses a single-use email link valid 1 hour; reset invalidates old password and sends confirmation. |
| AUTH-009 | New email/mobile must be verified before replacing the existing verified contact. |
| AUTH-010 | Protected APIs enforce authorization server-side. |
| AUTH-011 | No in-app account deletion in MVP. |

### 4.5 Orders and owner operations

| ID | Requirement |
|---|---|
| ORD-001 | Website orders enter `PendingApproval` and require owner approval. |
| ORD-002 | Owner can create orders from WhatsApp, phone and walk-in channels. |
| ORD-003 | Owner-entered orders start `Confirmed`. |
| ORD-004 | Owner can temporarily disable website order intake; backend rejects new website orders while disabled. |
| ORD-005 | Manual owner-entered orders remain allowed while website intake is disabled. |
| ORD-006 | Website predefined orders require at least 24 hours' preparation lead time. |
| ORD-007 | Owner can use a documented short-notice exception for manual orders, recording a reason. |
| ORD-008 | Owner can approve/reject website orders and record rejection reason. |
| ORD-009 | Owner can update order status and assign pickup date/time. |
| ORD-010 | Date scheduling supports daily maximum, date-specific overrides, blocked dates and calendar view. |
| ORD-011 | Capacity is advisory; system displays capacity information but does not automatically block/close bookings. Owner decides and may exceed it. |
| ORD-012 | No pickup time-slot capacity enforcement or preparation workload estimation. |
| ORD-013 | Owner can soft-delete accidental/duplicate orders except completed orders and restore soft-deleted orders. |
| ORD-014 | Soft deletion does not erase payment/refund records. |
| ORD-015 | Customer cancellation requests are recorded by owner and decided at owner discretion. |
| ORD-016 | Owner may cancel before completion with mandatory reason and audit record. |
| ORD-017 | Completion requires full verified payment. |
| ORD-018 | Cash-on-pickup can remain pending at ReadyForPickup; UPI/bank transfer normally verified first, with owner override reason. |
| ORD-019 | Owner can change pickup details; changes are audited and customer notified. |

### 4.6 Custom cake quotation

| ID | Requirement |
|---|---|
| QUO-001 | Guest and registered customers can submit a custom cake request. |
| QUO-002 | Request captures weight, flavour, design/theme, message, required date, instructions and one reference image. |
| QUO-003 | Reference image accepts JPG/JPEG/PNG/WEBP, maximum 5 MB. |
| QUO-004 | Each request has a unique ID. |
| QUO-005 | Owner enters quoted price and description; quote is sent through WhatsApp. |
| QUO-006 | Customer can accept/reject through WhatsApp (owner records) or secure website link. |
| QUO-007 | Quote is valid for 3 days and expires if not accepted. |
| QUO-008 | Revised quote replaces customer-facing quote, restarts 3-day validity and retains audit history. |
| QUO-009 | Before acceptance, customer contacts owner for changes; owner updates request and revises quote. |
| QUO-010 | Customer can withdraw request before quote acceptance. |
| QUO-011 | After expiry, customer submits a new request; expired request is retained. |
| QUO-012 | Accepted quote price is locked. |
| QUO-013 | After acceptance, owner reconfirms pickup date; order is confirmed only after mutual agreement. |
| QUO-014 | Short-notice requested dates may be submitted; owner decides feasibility and records override reason if accepted. |
| QUO-015 | No advance payment is required to submit or accept a quote. |

### 4.7 Payments and refunds

| ID | Requirement |
|---|---|
| PAY-001 | Supported methods are manual UPI, bank transfer and cash on pickup. |
| PAY-002 | No payment gateway in MVP. |
| PAY-003 | Customer-provided reference does not constitute payment verification. |
| PAY-004 | Owner verifies transfers and records cash collection. |
| PAY-005 | One full payment transaction per order; no partial/split payment. |
| PAY-006 | Payment may be made any time before pickup; no automatic payment expiry. |
| PAY-007 | Owner can send manual payment reminders and see delivery status. |
| PAY-008 | Owner can correct verified payment data with audit history. |
| PAY-009 | Verified payment generates a unique downloadable/printable receipt. |
| PAY-010 | Full refunds only; no partial refunds. |
| PAY-011 | Refund states are Pending, Initiated, Completed and Failed. |
| PAY-012 | Payment becomes Refunded only after full refund completion. |
| PAY-013 | Paid cancellation requires full refund. |
| PAY-014 | Basic reconciliation reports cover receipts, methods, pending verification, refunds and outstanding balances. |
| PAY-015 | Payment reconciliation reports export CSV and Excel. |

### 4.8 Discounts and coupons

| ID | Requirement |
|---|---|
| DSC-001 | Owner can configure fixed and percentage discounts. |
| DSC-002 | Discount configuration includes eligible products, minimum order value, validity dates, active state and optional percentage cap. |
| DSC-003 | Automatic discounts and coupon codes are supported. |
| DSC-004 | Only one discount may apply to an order. |
| DSC-005 | Customer chooses among multiple eligible discounts at checkout. |
| DSC-006 | Coupon codes are case-sensitive. |
| DSC-007 | One redemption per verified mobile number per coupon; global redemption limit is configurable or unlimited. |
| DSC-008 | Discounts may apply to predefined and custom cake orders. |
| DSC-009 | Inclusion of already-reduced catalogue prices is configurable per discount. |
| DSC-010 | Owner can pause/reactivate/edit/deactivate; existing approved order snapshots remain unchanged. |
| DSC-011 | Predefined website order usage is counted on approval; custom cake usage on quote acceptance plus pickup-date agreement. |
| DSC-012 | Cancellation restores eligible coupon/global usage with audit record. |
| DSC-013 | Basic discount reports show redemptions, total discount and associated orders; export CSV and Excel. |
| DSC-014 | Discounts are shown at checkout; no offers page. |

### 4.9 Notifications and consent

| ID | Requirement |
|---|---|
| MSG-001 | WhatsApp, SMS and email transactional consent are separate, optional and not preselected. |
| MSG-002 | Consent state and timestamp are recorded per channel. |
| MSG-003 | Notifications cover acknowledgement, approval/rejection, quote, pickup, payment, cancellation and refund events. |
| MSG-004 | Owner receives dashboard and WhatsApp new-order alerts. |
| MSG-005 | Notification failures do not block order/payment operations. |
| MSG-006 | Outbound notifications support retries, deduplication and delivery logs. |
| MSG-007 | WhatsApp templates are used outside the 24-hour service window where required. |
| MSG-008 | Provider must be verified for official API use and WhatsApp Business App coexistence. |
| MSG-009 | Owner can be contacted through a website WhatsApp link. |
| MSG-010 | Promotional marketing and abandoned-cart reminders are out of MVP. |
| MSG-011 | Automatic pickup reminder is sent 24 hours before pickup through eligible opted-in channels; rescheduling updates the reminder and duplicates are prevented. |

### 4.10 Reviews

| ID | Requirement |
|---|---|
| REV-001 | Any visitor may submit product-level or bakery-level review. |
| REV-002 | Display name and star rating are required; email/mobile optional. |
| REV-003 | One optional image, maximum 5 MB, JPG/JPEG/PNG/WEBP. |
| REV-004 | Reviews require owner approval before public display. |
| REV-005 | Rejected reviews remain hidden; customer cannot edit/delete submitted reviews. |
| REV-006 | Owner can reply publicly, hide or soft-delete; audit history is retained. |
| REV-007 | Best-effort duplicate/spam detection; strict identity uniqueness is not guaranteed. |
| REV-008 | Show individual approved ratings only; no average rating. |
| REV-009 | Filter by star rating and sort newest first; no pinning/photo filter/customer reports. |

### 4.11 Dashboard, reporting and settings

| ID | Requirement |
|---|---|
| DASH-001 | Daily dashboard shows today's orders, approval queue, preparing, ready for pickup, verified revenue received, pending verification and upcoming pickups. |
| DASH-002 | Basic analytics show order trends, revenue trends and best-selling products. |
| DASH-003 | Analytics filters include 7 days, 30 days and custom date range. |
| DASH-004 | Analytics dashboard has no export. |
| DASH-005 | No customer purchase-behaviour analytics. |
| SET-001 | Owner can edit bakery name/logo, pickup address, contact/WhatsApp number, UPI ID/QR, bank instructions and business open/closed state. |
| SET-002 | Website intake toggle is separate from business open/closed toggle. |
| SET-003 | One bakery location and one pickup address are supported. |
| SET-004 | Business timezone is Asia/Kolkata. |
| SET-005 | No GST/tax functionality in MVP. |

### 4.12 Security, reliability and operations

| ID | Requirement |
|---|---|
| NFR-001 | Sensitive customer and business data is protected in transit and at rest where supported by the hosting platform. |
| NFR-002 | All protected actions enforce server-side authorization. |
| NFR-003 | Public endpoints have appropriate rate limiting and abuse prevention. |
| NFR-004 | Duplicate order submissions are prevented through idempotency protection. |
| NFR-005 | Uploads are validated by size, extension, content type and file signature. |
| NFR-006 | Critical operations are audited with actor, timestamp, action and relevant before/after values. |
| NFR-007 | Structured logs and centralized exception handling are implemented without leaking secrets or sensitive data. |
| NFR-008 | Daily automated database backups, 30-day retention, separate encrypted storage and periodic restore tests are required. |
| NFR-009 | Uploaded media is included in backup/restore procedures. |
| NFR-010 | Deployment, configuration, backup and recovery procedures are documented. |
| NFR-011 | Data retention policy is defined before production. |
| NFR-012 | Measurable performance/availability targets are agreed before production; none are assumed in this draft. |

## 5. Core state models

### 5.1 Order statuses

| Status | Meaning |
|---|---|
| `PendingApproval` | Website predefined order awaiting owner decision |
| `PendingPickupDateConfirmation` | Custom quote accepted; pickup date not mutually agreed |
| `Confirmed` | Order accepted and scheduled/ready for preparation |
| `Preparing` | Owner is preparing the order |
| `ReadyForPickup` | Order is ready for customer collection |
| `Completed` | Customer collected; full verified payment required |
| `Rejected` | Owner rejected a website order |
| `Cancelled` | Order cancelled by owner after decision |

Only valid transitions are permitted. The implementation must define and test the transition matrix before order workflow coding. `PendingPickupDateConfirmation` is not an order confirmation and must not be treated as a confirmed production booking.

### 5.2 Payment statuses

`Pending`, `VerificationPending`, `Verified`, `Failed`, `RefundPending`, `Refunded`.

Order status and payment status must remain independent.

### 5.3 Refund statuses

`Pending`, `Initiated`, `Completed`, `Failed`.

### 5.4 Quote statuses

Recommended statuses: `Submitted`, `Quoted`, `Revised`, `AcceptedPendingPickupDate`, `Accepted`, `Rejected`, `Expired`, `Withdrawn`.

## 6. Key acceptance criteria

| ID | Acceptance criterion |
|---|---|
| AC-001 | A guest can add multiple products and configurations to a cart and submit a valid website order. |
| AC-002 | Invalid/unavailable products, invalid option combinations and stale prices are rejected or require acknowledgement. |
| AC-003 | A website order enters PendingApproval and cannot become Confirmed without owner action. |
| AC-004 | Owner can enter WhatsApp/phone/walk-in orders that begin Confirmed. |
| AC-005 | Closing website intake blocks website submission but does not block owner-entered orders. |
| AC-006 | Owner can create and revise a custom cake quote; only the latest quote can be accepted within its validity. |
| AC-007 | Custom cake order remains pending until pickup date is mutually agreed; accepted price remains locked. |
| AC-008 | Payment reference alone cannot mark payment verified; owner verification is required. |
| AC-009 | Completion is rejected unless full payment is verified. |
| AC-010 | Paid cancellation requires a full refund and the refund state is traceable. |
| AC-011 | Notification provider failure does not roll back order/payment changes; retry and delivery status are recorded. |
| AC-012 | Consent preferences are independent across WhatsApp, SMS and email. |
| AC-013 | Coupon stacking is prevented and eligibility/usage limits are enforced server-side. |
| AC-014 | Review content is not public until owner approval. |
| AC-015 | Owner dashboard shows operational metrics and date-filtered basic analytics. |
| AC-016 | Critical changes appear in the audit log with actor and timestamp. |
| AC-017 | Backup can be restored in a tested non-production recovery exercise. |
| AC-018 | Customer cannot access another customer's order or profile by changing an identifier. |
| AC-019 | A registered customer can initiate a reorder from a previous order, creating a new cart rather than duplicating the historical order. |
| AC-020 | Reorder validates current availability and option configurations; unavailable items must be removed or reconfigured before checkout. |
| AC-021 | Reorder uses current server-calculated prices and discounts. Price changes require customer acknowledgement before checkout. |
| AC-022 | Reorder applies current preparation lead-time rules; historical order details and prices remain unchanged. |

## 7. Dependencies and decisions pending implementation design

- Confirm current Angular and .NET versions against repository setup and supported release status.
- Select hosting, media storage and secrets-management services.
- Select WhatsApp provider only after confirming official API and Business App coexistence support.
- Select SMS and email providers.
- Define the complete order transition matrix and precise capacity warning behavior.
- Define data retention periods and customer privacy request handling.
- Agree measurable performance, availability, recovery-point and recovery-time targets before production.
- Confirm the production backup schedule and media backup implementation.

## 8. User stories

This section expresses the functional requirements from the perspective of the actors using BakeFlow. Requirement IDs are included for traceability.

**Priority definitions:**
- **Must:** Required for the agreed MVP.
- **Should:** Valuable functionality included in the agreed scope but not a blocker for the core ordering workflow.

### 8.1 Customer discovery and catalogue

#### US-CAT-001 — Browse product catalogue

- **Actor:** Guest customer / Registered customer
- **Priority:** Must
- **Related requirements:** CAT-001, CAT-003, CAT-004, CAT-005

**Story**

As a customer, I want to browse available bakery products and categories so that I can discover products I may want to order.

**Acceptance criteria**

1. The customer can view active product categories.
2. The customer can view available products.
3. A product associated with multiple categories can appear in each relevant category.
4. Unavailable products cannot be added to an order.
5. Product availability changes are reflected in the customer-facing catalogue.

#### US-CAT-002 — Search and sort products

- **Actor:** Guest customer / Registered customer
- **Priority:** Should
- **Related requirements:** CAT-009, CAT-010

**Story**

As a customer, I want to search and sort products so that I can find relevant products easily.

**Acceptance criteria**

1. Search supports product name and category.
2. Products can be sorted by price ascending, price descending and newest.
3. The default ordering follows the order configured by the owner.
4. Search and sorting do not expose inactive or unavailable products as orderable items.

#### US-CAT-003 — View product details and featured products

- **Actor:** Guest customer / Registered customer
- **Priority:** Must
- **Related requirements:** CAT-007, CAT-008, CAT-011, CAT-012

**Story**

As a customer, I want to view product images, details and featured products so that I can make an informed selection.

**Acceptance criteria**

1. Published products display their catalogue image.
2. Each published product has exactly one valid catalogue image.
3. Featured products are displayed according to the configured featured ordering rule.
4. Product types and their supported options are presented according to the catalogue configuration.

### 8.2 Product customization and cart

#### US-PRC-001 — Configure a product

- **Actor:** Guest customer / Registered customer
- **Priority:** Must
- **Related requirements:** PRC-001, PRC-002, PRC-003, PRC-006, PRC-007

**Story**

As a customer, I want to configure product options and quantities so that my order matches my preferences.

**Acceptance criteria**

1. The customer sees the options configured for the selected product.
2. Mandatory options must be selected before adding the product to the cart.
3. Optional options may be left unselected.
4. Conditional options appear only when their configured conditions are met.
5. Quantity and distribution constraints are enforced.
6. Optional special instructions can be provided where supported.
7. Invalid combinations are rejected by the server.

#### US-PRC-002 — See calculated product price

- **Actor:** Guest customer / Registered customer
- **Priority:** Must
- **Related requirements:** PRC-004, PRC-008, PRC-009, PRC-010

**Story**

As a customer, I want to see the calculated price of my configured product so that I understand the amount before checkout.

**Acceptance criteria**

1. Option charges are included in the calculated price.
2. The server recalculates the price and does not trust client-submitted totals.
3. The cart displays the applicable price and total.
4. A price change is communicated to the customer.
5. Checkout requires acknowledgement of an updated price.
6. The resulting order preserves the product, option, quantity and price snapshots.

#### US-CART-001 — Maintain shopping cart

- **Actor:** Guest customer / Registered customer
- **Priority:** Must
- **Related requirements:** ACC-002, ACC-003, ACC-010, PRC-011

**Story**

As a customer, I want to maintain a shopping cart so that I can review my selected products before placing an order.

**Acceptance criteria**

1. Guest cart persists on the same browser/device.
2. Registered customer cart is account-based and available across devices.
3. Cart does not automatically expire.
4. Customer can review products, options, quantities, discounts and final amount.
5. Unavailable items remain visible with a warning.
6. Checkout is blocked while unavailable items remain in the cart.
7. Customer can remove unavailable items and continue.

#### US-CART-002 — Reorder from order history

- **Actor:** Registered customer
- **Priority:** Should
- **Related requirements:** ACC-008, ACC-012, CAT-005, PRC-008, PRC-009

**Story**

As a registered customer, I want to reorder products from a previous order so that I do not need to configure the same products again.

**Acceptance criteria**

1. Customer can initiate a reorder from an eligible historical order.
2. The system creates a new cart; it does not duplicate or modify the previous order.
3. Current product availability is checked.
4. Current option configurations and quantity constraints are checked.
5. Unavailable products or options are flagged and require removal or reconfiguration.
6. Current prices and discounts are recalculated by the server.
7. Updated prices require customer acknowledgement.
8. Current preparation lead-time rules are applied.
9. The historical order retains its original product, option and price snapshots.

### 8.3 Customer identity and checkout

#### US-AUTH-001 — Register an account

- **Actor:** Guest customer
- **Priority:** Should
- **Related requirements:** ACC-001, ACC-005, AUTH-001, AUTH-002

**Story**

As a guest customer, I want to register an account so that I can access my order history and account-based cart.

**Acceptance criteria**

1. Registration collects full name, email and mobile number.
2. Residential address is not required.
3. Email verification is required for email/password registration.
4. Registration follows the password requirements.
5. Verified email and mobile details can be linked to the same customer account.

#### US-AUTH-002 — Sign in securely

- **Actor:** Registered customer
- **Priority:** Must
- **Related requirements:** AUTH-001, AUTH-003, AUTH-004, AUTH-005, AUTH-006, AUTH-007, AUTH-008, AUTH-009, AUTH-010

**Story**

As a registered customer, I want to authenticate securely so that only I can access my account and orders.

**Acceptance criteria**

1. Customer can authenticate using supported email/password or mobile OTP methods.
2. Password policy is enforced.
3. Five consecutive incorrect password attempts cause the configured lockout.
4. OTP validity, attempt limit and resend limits are enforced.
5. Password reset links are single-use and expire after one hour.
6. New email/mobile details are verified before replacing existing verified contact details.
7. Protected APIs enforce authorization on the server.

#### US-CHK-001 — Place an order

- **Actor:** Guest customer / Registered customer
- **Priority:** Must
- **Related requirements:** ACC-001, ACC-004, ACC-010, ACC-011, ORD-001, ORD-006

**Story**

As a customer, I want to place an order through the website so that I can request bakery products for pickup.

**Acceptance criteria**

1. Guest and registered customers can place orders.
2. Checkout displays products, configurations, quantities, discount and final amount.
3. Customer does not choose a pickup time at checkout.
4. Website predefined orders follow the minimum 24-hour preparation lead time.
5. The server validates product availability, options, pricing and discounts.
6. Successful website order submission creates an order in `PendingApproval`.
7. Duplicate submissions are prevented.
8. A customer can have multiple active orders without merging them.

### 8.4 Order management and pickup

#### US-ORD-001 — Review website orders

- **Actor:** Owner/Admin
- **Priority:** Must
- **Related requirements:** ORD-001, ORD-008, ORD-016

**Story**

As the owner, I want to review website orders so that I can approve or reject each order before preparation.

**Acceptance criteria**

1. New website predefined orders appear in the approval queue.
2. The owner can inspect order details and configurations.
3. The owner can approve or reject an order.
4. Rejection requires a reason.
5. An approved order can proceed to the confirmed workflow.
6. A rejected order cannot proceed into preparation.
7. The decision is audited and the customer is notified.

#### US-ORD-002 — Record orders received outside the website

- **Actor:** Owner/Admin
- **Priority:** Must
- **Related requirements:** ORD-002, ORD-003, ORD-005, ORD-007

**Story**

As the owner, I want to enter orders received through WhatsApp, phone or walk-in channels so that all orders are managed in one system.

**Acceptance criteria**

1. Owner can identify the order source.
2. Owner can enter customer and product details.
3. Owner-entered orders start in `Confirmed`.
4. Manual orders remain possible while website intake is disabled.
5. Short-notice manual orders require a documented exception reason.

#### US-ORD-003 — Pause website order intake

- **Actor:** Owner/Admin
- **Priority:** Must
- **Related requirements:** ORD-004, ORD-005, SET-002

**Story**

As the owner, I want to temporarily pause website order intake so that I can stop receiving new online orders when necessary.

**Acceptance criteria**

1. Owner can enable or disable website order intake.
2. Customers are informed when website ordering is unavailable.
3. Backend rejects new website order submissions while intake is disabled.
4. Existing orders remain manageable.
5. Owner-entered orders remain allowed.
6. Website intake state is independent of the business open/closed state.

#### US-ORD-004 — Schedule and manage pickup

- **Actor:** Owner/Admin
- **Priority:** Must
- **Related requirements:** ORD-009, ORD-010, ORD-011, ORD-012, ORD-019

**Story**

As the owner, I want to schedule and update pickup details so that I can organize customer collections.

**Acceptance criteria**

1. Owner can assign a pickup date and time.
2. Owner can update pickup date and time.
3. Scheduling supports daily maximums, date-specific overrides and blocked dates.
4. Calendar view displays scheduled pickups.
5. Capacity information is advisory and does not automatically reject bookings.
6. Pickup changes are audited.
7. Customer receives a notification about pickup changes.

#### US-ORD-005 — Track order progress and cancellation

- **Actor:** Owner/Admin
- **Priority:** Must
- **Related requirements:** ORD-013, ORD-014, ORD-015, ORD-016, ORD-017, ORD-018

**Story**

As the owner, I want to track order progress and handle cancellations so that I can maintain accurate operational records.

**Acceptance criteria**

1. Owner can update an order through valid status transitions.
2. Customer cancellation requests are recorded for owner decision.
3. Owner cancellation requires a reason and audit record.
4. Completed orders cannot be soft-deleted.
5. Accidental/duplicate orders can be soft-deleted and restored.
6. Payment and refund records are retained after soft deletion.
7. Order completion requires full verified payment.
8. Payment override rules for ReadyForPickup are enforced.

#### US-ORD-006 — View order history and details

- **Actor:** Registered customer
- **Priority:** Must
- **Related requirements:** ACC-008, ACC-009

**Story**

As a registered customer, I want to view my previous orders and their details so that I can track my purchases and reorder when needed.

**Acceptance criteria**

1. Customer can view their own order history.
2. Customer can view order and payment details.
3. Customer cannot access another customer's order by changing an identifier.
4. Approved orders cannot be edited directly by customers.
5. Customer can coordinate requested changes with the owner.

### 8.5 Custom cake quotations

#### US-QUO-001 — Submit custom cake request

- **Actor:** Guest customer / Registered customer
- **Priority:** Must
- **Related requirements:** QUO-001, QUO-002, QUO-003, QUO-004

**Story**

As a customer, I want to submit a custom cake request so that I can ask the owner for a cake matching my requirements.

**Acceptance criteria**

1. Guest and registered customers can submit a request.
2. Request captures weight, flavour, design/theme, message, required date and instructions.
3. Customer can upload one supported reference image within the size limit.
4. Every request receives a unique ID.
5. Submitting a request does not require advance payment.

#### US-QUO-002 — Prepare and send a custom cake quote

- **Actor:** Owner/Admin
- **Priority:** Must
- **Related requirements:** QUO-005, QUO-007, QUO-008, QUO-015

**Story**

As the owner, I want to prepare and send a custom cake quotation so that customers receive a price based on their requested design.

**Acceptance criteria**

1. Owner can review submitted request details.
2. Owner can enter quoted price and description.
3. Quote is sent through WhatsApp.
4. Quote has a three-day validity period.
5. Revised quotes replace the customer-facing quote.
6. Previous quote versions remain available in audit history.
7. Revised quotes restart the three-day validity period.

#### US-QUO-003 — Respond to a custom cake quote

- **Actor:** Guest customer / Registered customer
- **Priority:** Must
- **Related requirements:** QUO-006, QUO-009, QUO-010, QUO-011, QUO-012, QUO-013, QUO-014

**Story**

As a customer, I want to accept or reject a custom cake quotation so that I can proceed with or decline the proposed order.

**Acceptance criteria**

1. Customer can accept or reject through WhatsApp with the owner recording the response, or through a secure website link.
2. Only the latest valid quote can be accepted.
3. Expired quotes cannot be accepted.
4. Customer can withdraw the request before quote acceptance.
5. Accepted quote price is locked.
6. After acceptance, pickup date must be reconfirmed with the owner.
7. The order is confirmed only after pickup-date agreement.
8. Short-notice requests are subject to owner feasibility approval.

### 8.6 Payments, refunds and discounts

#### US-PAY-001 — View payment instructions and submit payment reference

- **Actor:** Customer
- **Priority:** Must
- **Related requirements:** PAY-001, PAY-002, PAY-003, PAY-005, PAY-006, PAY-007

**Story**

As a customer, I want to view payment instructions and submit my payment reference so that the owner can verify my payment.

**Acceptance criteria**

1. Supported methods are manual UPI, bank transfer and cash on pickup.
2. No payment gateway is required.
3. Customer can submit a payment reference where applicable.
4. Submitting a reference does not mark payment as verified.
5. Only one full payment transaction is supported.
6. Payment can be made any time before pickup.
7. Owner can send manual payment reminders.

#### US-PAY-002 — Verify payments and issue receipts

- **Actor:** Owner/Admin
- **Priority:** Must
- **Related requirements:** PAY-003, PAY-004, PAY-008, PAY-009, PAY-014, PAY-015

**Story**

As the owner, I want to verify received payments and issue receipts so that payment records remain accurate.

**Acceptance criteria**

1. Owner can inspect submitted payment references.
2. Owner can verify transfers or record cash collection.
3. Customer-provided references alone cannot mark payment verified.
4. Corrections to verified payment information are audited.
5. Verified payment generates a unique downloadable/printable receipt.
6. Reconciliation reports include the required payment information.
7. Payment reconciliation reports can be exported to CSV and Excel.

#### US-PAY-003 — Process and track refunds

- **Actor:** Owner/Admin
- **Priority:** Must
- **Related requirements:** PAY-010, PAY-011, PAY-012, PAY-013

**Story**

As the owner, I want to record and track full refunds so that cancelled paid orders are financially reconciled.

**Acceptance criteria**

1. Only full refunds are supported.
2. Refund state follows Pending, Initiated, Completed or Failed.
3. Payment becomes Refunded only after full refund completion.
4. Paid cancellation requires a full refund.
5. Refund status and history remain traceable.

#### US-DSC-001 — Configure discounts and coupons

- **Actor:** Owner/Admin
- **Priority:** Should
- **Related requirements:** DSC-001, DSC-002, DSC-003, DSC-006, DSC-007, DSC-009, DSC-010, DSC-011, DSC-012, DSC-013

**Story**

As the owner, I want to configure discounts and coupons so that I can manage promotional pricing.

**Acceptance criteria**

1. Owner can configure fixed and percentage discounts.
2. Owner can configure eligible products, minimum order value, dates and active state.
3. Owner can configure optional percentage caps.
4. Coupon codes are case-sensitive.
5. Redemption limits are enforced.
6. Discount usage is counted at the specified order/quote milestone.
7. Eligible cancellation restores usage with an audit record.
8. Owner can view and export discount reports.

#### US-DSC-002 — Apply eligible discount at checkout

- **Actor:** Customer
- **Priority:** Should
- **Related requirements:** DSC-003, DSC-004, DSC-005, DSC-006, DSC-007, DSC-008, DSC-009, DSC-014

**Story**

As a customer, I want to view and select eligible discounts so that I can receive the applicable promotional price.

**Acceptance criteria**

1. Eligible automatic discounts and coupon codes are supported.
2. Customer can choose among multiple eligible discounts.
3. Only one discount can be applied to an order.
4. Coupon codes are case-sensitive.
5. Redemption limits and eligibility are validated server-side.
6. Discount application is reflected in checkout totals.
7. No separate offers page is required.

### 8.7 Notifications and reviews

#### US-MSG-001 — Choose notification preferences

- **Actor:** Customer
- **Priority:** Must
- **Related requirements:** MSG-001, MSG-002

**Story**

As a customer, I want to choose my transactional notification channels so that I control how the bakery contacts me.

**Acceptance criteria**

1. WhatsApp, SMS and email consent are independent.
2. Consent is optional and not preselected.
3. Consent state and timestamp are recorded per channel.
4. Notification delivery respects the customer's recorded consent.

#### US-MSG-002 — Receive order and payment updates

- **Actor:** Customer
- **Priority:** Must
- **Related requirements:** MSG-003, MSG-007, MSG-010, MSG-011

**Story**

As a customer, I want to receive relevant transactional updates so that I remain informed about my order and payment.

**Acceptance criteria**

1. Notifications cover acknowledgement, approval/rejection, quotation, pickup, payment, cancellation and refund events.
2. WhatsApp templates are used outside the service window where required.
3. Automatic pickup reminders are sent 24 hours before pickup through eligible opted-in channels.
4. Rescheduling updates the pickup reminder.
5. Duplicate pickup reminders are prevented.
6. Promotional marketing and abandoned-cart reminders are not sent in MVP.

#### US-MSG-003 — Monitor notification delivery

- **Actor:** Owner/Admin
- **Priority:** Must
- **Related requirements:** MSG-004, MSG-005, MSG-006, MSG-008, NFR-007

**Story**

As the owner, I want to monitor notification delivery so that I can identify communication failures.

**Acceptance criteria**

1. Owner receives new-order alerts through dashboard and WhatsApp.
2. Outbound notifications support retries and deduplication.
3. Delivery attempts and outcomes are logged.
4. Notification provider failure does not block order/payment operations.
5. Provider configuration is based on verified official API support.

#### US-REV-001 — Submit a product or bakery review

- **Actor:** Guest customer / Registered customer
- **Priority:** Should
- **Related requirements:** REV-001, REV-002, REV-003, REV-007

**Story**

As a visitor, I want to submit a product or bakery review so that I can share my experience.

**Acceptance criteria**

1. Any visitor can submit a product-level or bakery-level review.
2. Display name and star rating are required.
3. Email and mobile number are optional.
4. One optional supported image can be uploaded within the size limit.
5. Duplicate/spam detection is best-effort.
6. Review submission does not require an account or verified order.

#### US-REV-002 — Moderate and publish reviews

- **Actor:** Owner/Admin
- **Priority:** Should
- **Related requirements:** REV-004, REV-005, REV-006, REV-008, REV-009

**Story**

As the owner, I want to moderate submitted reviews so that only approved reviews are publicly visible.

**Acceptance criteria**

1. New reviews require owner approval.
2. Rejected reviews remain hidden.
3. Owner can reply publicly, hide or soft-delete reviews.
4. Audit history is retained.
5. Customers cannot edit or delete submitted reviews.
6. Only individual approved ratings are displayed; no average rating is calculated.
7. Reviews can be filtered by star rating and sorted newest first.

### 8.8 Owner administration and visibility

#### US-ADM-001 — Manage product catalogue

- **Actor:** Owner/Admin
- **Priority:** Must
- **Related requirements:** CAT-002, CAT-003, CAT-004, CAT-005, CAT-006, CAT-007, CAT-008, CAT-011, PRC-001, PRC-002, PRC-003, PRC-004, PRC-005, PRC-006, PRC-007

**Story**

As the owner, I want to manage products, categories, availability, images and configurable options so that I can maintain the bakery catalogue without code changes.

**Acceptance criteria**

1. Owner can create, edit, deactivate and manage products.
2. Owner can manage categories and their product associations.
3. Owner can set product availability.
4. Owner can manage product images according to the image requirements.
5. Owner can configure product options, conditions, quantity rules and charges.
6. Existing orders remain manageable when a product becomes unavailable.
7. Product configuration changes do not silently modify historical order snapshots.

#### US-ADM-002 — View operational dashboard

- **Actor:** Owner/Admin
- **Priority:** Must
- **Related requirements:** DASH-001

**Story**

As the owner, I want to view an operational dashboard so that I can understand the bakery's current workload.

**Acceptance criteria**

1. Dashboard displays today's orders.
2. Dashboard displays pending approval orders.
3. Dashboard displays preparing and ready-for-pickup orders.
4. Dashboard displays verified revenue received today.
5. Dashboard displays pending payment verification.
6. Dashboard displays upcoming pickups.

#### US-ADM-003 — Review business trends

- **Actor:** Owner/Admin
- **Priority:** Should
- **Related requirements:** DASH-002, DASH-003, DASH-004, DASH-005

**Story**

As the owner, I want to review basic business trends so that I can understand order and revenue patterns.

**Acceptance criteria**

1. Analytics show order trends, revenue trends and best-selling products.
2. Analytics support 7-day, 30-day and custom date ranges.
3. Analytics do not provide customer purchase-behaviour insights.
4. Analytics dashboard does not provide export functionality.

#### US-ADM-004 — Manage bakery settings

- **Actor:** Owner/Admin
- **Priority:** Must
- **Related requirements:** SET-001, SET-002, SET-003, SET-004, SET-005

**Story**

As the owner, I want to manage bakery settings so that customers see correct business and pickup information.

**Acceptance criteria**

1. Owner can update bakery name and logo.
2. Owner can update pickup address and contact/WhatsApp number.
3. Owner can update UPI ID/QR and bank instructions.
4. Owner can independently change business open/closed and website intake states.
5. Only one bakery location and pickup address are supported.
6. Business timezone is Asia/Kolkata.
7. GST/tax functionality is not included.

#### US-ADM-005 — Review audit history

- **Actor:** Owner/Admin
- **Priority:** Must
- **Related requirements:** NFR-006, ORD-013, ORD-016, PAY-008, QUO-008, DSC-010

**Story**

As the owner, I want critical business operations to be recorded in an audit history so that changes can be traced.

**Acceptance criteria**

1. Critical operations record the acting user and timestamp.
2. Audit entries record the action and relevant before/after values.
3. Order cancellations and restorations are auditable.
4. Payment corrections are auditable.
5. Quote revisions are auditable.
6. Discount changes are auditable.
7. Audit history is retained according to the defined data retention policy.

### 8.9 Platform reliability and security

#### US-PLAT-001 — Protect customer and business data

- **Actor:** System / Owner / Customer
- **Priority:** Must
- **Related requirements:** AUTH-010, NFR-001, NFR-002, NFR-003, NFR-004, NFR-005, NFR-006, NFR-007

**Story**

As a system operator, I want customer and business data to be protected so that unauthorized access, abuse and accidental data exposure are prevented.

**Acceptance criteria**

1. Sensitive data is protected in transit and at rest where supported by hosting.
2. Protected operations enforce server-side authorization.
3. Public endpoints have appropriate rate limiting and abuse prevention.
4. Duplicate order submissions are prevented.
5. Uploaded files are validated by size, extension, content type and file signature.
6. Critical operations are audited.
7. Logs do not expose secrets or sensitive customer data.
8. Centralized exception handling is implemented.

#### US-PLAT-002 — Back up and recover the system

- **Actor:** System operator
- **Priority:** Must
- **Related requirements:** NFR-008, NFR-009, NFR-010, NFR-011, NFR-012

**Story**

As a system operator, I want reliable backup and recovery procedures so that business data can be restored after a failure.

**Acceptance criteria**

1. Database backups run daily.
2. Backups are retained for 30 days.
3. Backup storage is separate and encrypted.
4. Uploaded media is included in backup/recovery procedures.
5. Restore procedures are documented.
6. Periodic restore tests are performed.
7. Data retention and measurable recovery/performance targets are defined before production.

## 9. User-story traceability and coverage

### 9.1 Requirement traceability

1. Every user story must reference the relevant functional or non-functional requirement IDs.
2. Every implementation task derived from a user story must reference its story ID.
3. Requirement changes must be reflected in the affected user stories and their acceptance criteria.
4. No implementation task should introduce behavior that is not supported by an approved requirement or an explicitly approved change.

### 9.2 Acceptance criteria and testing

1. Every Must-priority story must have corresponding implementation tasks and test coverage before MVP release.
2. Acceptance criteria must be converted into observable and testable scenarios.
3. Both successful and unsuccessful scenarios must be considered.
4. Server-side validation must be tested independently of frontend validation.
5. Security-sensitive behavior must include authorization and abuse-prevention tests.
6. A user story is not complete merely because its UI has been implemented; its acceptance criteria must be satisfied.

### 9.3 Repeat-ordering coverage

Repeat ordering is included in the agreed scope through ACC-012 and US-CART-002.

Its implementation and testing must verify:

- New cart creation rather than historical order duplication.
- Current product and option availability.
- Current price and discount recalculation.
- Customer acknowledgement of price changes.
- Current quantity and configuration validation.
- Current preparation lead-time validation.
- Preservation of historical order snapshots.

### 9.4 Scope boundaries

1. User stories describe functionality already included in the agreed MVP scope.
2. A user story does not automatically authorize functionality explicitly excluded elsewhere in this specification.
3. Capacity remains advisory; automatic booking rejection based on capacity is not included.
4. Customer purchase-behaviour analytics remain excluded.
5. Payment gateway integration, partial payments and partial refunds remain excluded.
6. Features explicitly deferred from MVP must not be implemented solely because they appear related to an existing story.

### 9.5 Change management

When a requirement changes:

1. Update the relevant functional requirement.
2. Update all affected user stories.
3. Update acceptance criteria and test scenarios.
4. Update implementation task references.
5. Review any impact on order, payment, quote or other state transitions.
6. Update the specification version and change history.

