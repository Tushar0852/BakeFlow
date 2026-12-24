# BakeFlow — Business Requirements Document

| Field | Value |
|---|---|
| Project | BakeFlow — Bakery Ordering & Management System |
| Version | 1.0 |
| Status | Draft for owner review |
| Product owner | Bakery owner |
| Governing documents | `constitution.md`, `spec.md`, `plan.md` |

## 1. Executive summary

BakeFlow is a web-based ordering and operations system for a single-location homemade bakery selling cakes, cupcakes, donuts, pastries and jar cakes. Customers can browse products, configure supported options, place orders or request custom cake quotations. The owner manages the catalogue, orders, quotations, payments, pickups, reviews, discounts and business settings from an administration dashboard.

The MVP is deliberately focused on reliable order processing and day-to-day bakery operations. It does not attempt to become a full inventory, accounting, marketing automation or multi-branch platform.

## 2. Business problem

The bakery currently handles product information, customizations, customer conversations, order approvals, payment verification and pickup coordination manually across channels. This creates avoidable effort and increases the risk of missed details, inconsistent prices, overbooking and incomplete payment records.

BakeFlow will centralize website orders and owner-entered orders from WhatsApp, phone and walk-ins while preserving the owner's control over approval, scheduling and exceptions.

## 3. Business objectives

1. Provide customers with a clear self-service product catalogue and ordering experience.
2. Centralize website and manually received orders in one owner dashboard.
3. Support flexible, owner-configurable product options and pricing without category-specific hardcoding.
4. Handle custom cake requests through a quotation-and-acceptance workflow.
5. Keep order, payment and refund states independently traceable.
6. Reduce missed communications through reliable transactional notifications.
7. Give the owner practical visibility into orders, pickups, revenue received and payment reconciliation.
8. Preserve historical order and pricing details when catalogue settings change.
9. Protect customer data and maintain recoverable business records.
10. Keep the first release achievable for a single owner and a small bakery.

## 4. Users and operating model

### 4.1 Customer
- Browses the public catalogue.
- Uses guest checkout or optionally registers.
- Can register/sign in with email and password or mobile OTP.
- Places predefined-product orders or submits custom cake requests.
- Views own order history and details when registered.
- Can request cancellation through WhatsApp; the owner records and decides the request.
- Can submit product and bakery reviews.

### 4.2 Owner / Admin
- The only administrative account in the MVP.
- Manages products, categories, customizations, prices, availability, discounts and business settings.
- Reviews, approves, rejects, schedules, updates and cancels orders.
- Enters orders received outside the website.
- Creates and revises custom cake quotations.
- Verifies payments, records cash collection and manages refunds.
- Moderates reviews and sends manual payment reminders.
- Views operational dashboards and reports.

### 4.3 Order channels
- Website self-service.
- Owner-entered WhatsApp orders.
- Owner-entered phone orders.
- Owner-entered walk-in orders.

All channels feed the same central order-management workflow. Owner-entered orders begin as `Confirmed` and may use documented owner exceptions, including immediate pickup when ready.

## 5. Scope

### 5.1 In scope for MVP
- Public bakery website and product catalogue.
- Owner administration dashboard.
- Product/category management and dynamic product customizations.
- Cart, guest checkout and optional customer accounts.
- Predefined-product order approval.
- Custom cake request and quotation workflow.
- Pickup-only fulfillment and date-based scheduling/capacity visibility.
- Manual UPI, bank transfer and cash-on-pickup payment recording.
- Full refunds and refund status tracking.
- WhatsApp, SMS and email transactional notification support subject to channel consent and provider configuration.
- Customer and bakery reviews with owner moderation.
- Coupons and automatic discounts under defined eligibility rules.
- Basic business dashboard, payment reconciliation and selected CSV/Excel report exports.
- Daily automated database backups with 30-day retention and restore testing.
- Security, audit logging, error handling, automated tests and deployment readiness.

### 5.2 Explicitly out of scope for MVP
- Delivery, shipping, multiple branches or multiple pickup locations.
- Multiple admin accounts or employee role management.
- Ingredient, raw-material or finished-goods inventory and stock counts.
- Low-stock alerts or automatic stock deduction.
- Preparation-time estimation or production workload calculation.
- Pickup time-slot capacity enforcement.
- Automatic closure of booking dates when capacity is reached.
- Customer waitlists for unavailable dates.
- Referral codes and referral rewards.
- Abandoned-cart reminders.
- GST/tax calculation and tax invoice generation.
- Expense tracking, accounting and product-level profit-margin calculations.
- Customer purchase-behaviour analytics or customer scoring.
- General customer/order data export. Existing payment and discount report exports remain in scope.
- Product bundles/combo offers, seasonal availability scheduling, gift packaging and gift messages.
- Promotional campaigns and marketing automation.
- Payment gateway integration or automated bank reconciliation.
- Partial payments, split payments or partial refunds.
- Customer-facing live order tracking.

### 5.3 Future-ready, not MVP
The design should avoid unnecessary barriers to later additions such as multi-admin access, abandoned-cart reminders, referrals, expenses, inventory, product costing, tax support and marketing features. This does not authorize implementing those features now.

## 6. Product catalogue and customization requirements

### 6.1 Product types and supported configuration
| Product | Customer selections |
|---|---|
| Cakes | Weight, flavour, predefined design, message |
| Cupcakes | Flavour, configured box size/quantity, optional custom message |
| Donuts | Flavour, configured box size/quantity |
| Pastries | Flavour, quantity per piece |
| Jar cakes | Flavour, quantity per jar |

Custom cake designs that are not part of the predefined catalogue must use the custom quotation process.

### 6.2 Catalogue management
- Owner can create, edit, deactivate and manage products.
- Owner can create, rename, reorder, deactivate and delete categories subject to product-association integrity.
- A category with associated products cannot be physically deleted until products are reassigned; deactivation is available.
- A product may belong to multiple categories.
- Owner controls product availability manually.
- No stock quantity or inventory ledger is maintained.
- Unavailable products cannot be added to new orders. Existing orders remain manageable.
- Owner can mark products as featured. Featured products are displayed in latest-addition order; no manual drag-and-drop ordering.
- Product search supports product name and category.
- Catalogue sorting supports price low-to-high, price high-to-low and newest arrivals. Owner controls default display order.
- Exactly one catalogue image is required before a product can be published/available. JPG, JPEG, PNG and WEBP are accepted, maximum 5 MB. Owner can replace/remove the image. The system optimizes uploaded images for web delivery. Customer image zoom is not required.

### 6.3 Dynamic customization engine
- Product options are database-driven and configurable by the owner.
- Multiple independent options can be combined.
- Owner configures option values, required/optional status, additional charges and conditional visibility rules.
- Pricing can depend on individual selections or combinations.
- Supported additional-charge methods: fixed amount, percentage-based and quantity-based.
- Owner configures minimum/maximum quantity and quantity increments per product.
- Owner can configure minimum/maximum selections and distribution rules (for example, selected flavour quantities must add up to the box quantity).
- Optional item-level special instructions are supported.
- Normal catalogue customizations do not accept customer reference-image uploads.
- Custom cake quotation requests accept one reference image, JPG/JPEG/PNG/WEBP, maximum 5 MB.

### 6.4 Price integrity
- The server calculates all prices. Client-supplied totals are never trusted.
- Order items preserve snapshots of product name, selected options, quantity, unit price, discounts and line totals.
- If a price changes while an item is in a cart, the cart uses the latest price and clearly informs the customer. Customer acknowledgement is required before checkout.
- If a product becomes unavailable while in the cart, it remains visible with an unavailable warning and checkout is blocked until it is removed.
- Historical orders retain their original price and customization snapshots after catalogue changes.

## 7. Cart, checkout and customer accounts

- Customers can place orders as guests or register optionally.
- Guest carts persist in the same browser/device; registered carts are saved to the account and accessible across devices.
- Carts do not automatically expire.
- A customer may have multiple active orders. Separate orders are not merged.
- Coupon/discount selection happens at checkout only.
- A customer must review and confirm the final cart before submitting an order.
- Checkout displays a detailed order summary, discount and final amount.
- Customer does not select a pickup time at checkout; the owner assigns pickup date/time after approval.
- Registration collects full name, email and mobile number. Residential address is not required.
- Authentication supports email/password and mobile OTP. Both methods can be linked to the same account only after successful verification.
- Guest orders associated with a mobile number can be linked to an account after that mobile number is verified.
- Mobile OTP is sent by SMS and WhatsApp simultaneously using the same OTP where both channels are available; validity 5 minutes, maximum 5 incorrect attempts, 30-second resend cooldown and maximum 3 resends per verification session.
- Email verification is mandatory for email/password registration. Verification link validity is 24 hours.
- Password minimum: 8 characters with uppercase, lowercase, number and special character. Five consecutive incorrect attempts cause a 5-minute lockout.
- Password reset uses a single-use email link valid for 1 hour. Successful reset invalidates the old password and triggers a confirmation notification.
- Updating email/mobile requires verification of the new contact before it replaces the existing verified contact.
- No in-app account deletion feature in MVP.

## 8. Order management and fulfillment

### 8.1 Website predefined-product orders
- Every website order requires owner approval.
- New website orders enter `PendingApproval`.
- Approval changes the order to `Confirmed`; rejection records the decision and reason.
- Product availability and current capacity information are checked before approval.
- Capacity is advisory/manual: the system displays configured daily capacity and existing bookings, but does not automatically close bookings or prevent the owner from approving an additional order. Owner decides and can override.
- Website ordering can be temporarily disabled using a separate intake toggle. Customers see an explanatory message and the backend rejects new website orders while disabled.
- Manual owner-entered orders remain possible while website ordering is disabled.
- Minimum preparation lead time is 24 hours from order placement.

### 8.2 Owner-entered orders
- Owner can enter orders received through WhatsApp, phone or walk-in.
- Manual orders start `Confirmed` and do not go through customer approval.
- Owner can record immediate cash/payment and pickup if the order is ready.
- Owner may override the normal 24-hour lead time when operationally feasible; an override reason is recorded.
- Manual orders are included in the same order, payment, pickup and reporting records.

### 8.3 Custom cake quotations
- Guest and registered customers can submit a custom cake request.
- Required request information: weight, preferred flavour, design/theme description, cake message, one reference image, required pickup date and additional instructions.
- Each request has a unique identifier.
- Owner reviews the request and enters a quoted price and quote description.
- Quote is sent through WhatsApp. Customer can accept/reject through WhatsApp (owner records the response) or a secure website link.
- No advance payment is required to submit or accept a quote.
- A quote is valid for 3 days from sending and expires automatically if not accepted.
- Only the latest revised quote can be accepted. Revisions overwrite the customer-facing quote, restart the 3-day validity and retain an audit history.
- Before quote acceptance, customers cannot edit the request directly; they contact the owner, who updates the request and revises the quote.
- Customer may withdraw the request any time before quote acceptance.
- After quote expiry, a new request is required; old request and quote remain in history.
- Once accepted, the quoted price is locked and cannot be increased.
- After quote acceptance, owner reconfirms the requested pickup date. If it is no longer feasible under lead-time/capacity constraints, owner proposes an alternative. The order becomes confirmed only after the pickup date is mutually agreed. If the customer rejects the proposed date, the request remains pending discussion and the owner updates the proposed date.
- A requested date less than 24 hours away may be submitted; owner decides feasibility. Any short-notice approval requires a recorded override reason.

### 8.4 Pickup and scheduling
- Pickup only; one bakery location and one pickup address.
- Minimum lead time for predefined website orders: 24 hours from placement.
- Minimum lead time for custom cake orders: 24 hours from quotation acceptance, subject to pickup-date reconfirmation.
- Owner assigns pickup date and time after approval/confirmation and sends details to the customer.
- Date-based scheduling includes maximum orders per day, date-specific capacity overrides, blocked dates and a calendar view of pending/confirmed orders.
- Capacity information is a decision aid, not automatic enforcement. The owner makes the final decision and can exceed capacity.
- No pickup time-slot capacity limits.
- No preparation workload/time estimates.
- Owner can change pickup details; changes are audited and customer is notified through opted-in channels.
- Business timezone is India Standard Time (`Asia/Kolkata`).

### 8.5 Order status and cancellation
Recommended order statuses:
`PendingApproval`, `PendingPickupDateConfirmation`, `Confirmed`, `Preparing`, `ReadyForPickup`, `Completed`, `Rejected`, `Cancelled`.

- Status transitions must be validated server-side and audited for critical actions.
- Customer cannot directly edit an approved order. They contact the owner through WhatsApp; owner updates it in the dashboard.
- Customer may request cancellation through WhatsApp at any stage before completion. Owner records a separate cancellation request and decides at their discretion.
- Rejected cancellation requests leave the order unchanged.
- Owner may directly cancel an order before completion with mandatory reason, owner identity and timestamp.
- If a paid order is cancelled, a full refund is required.
- Owner can soft-delete accidental/duplicate orders; completed orders cannot be deleted. Payment/refund records are never erased. Owner can restore a soft-deleted order, retaining original records and adding an audit entry.
- Completion requires full verified payment. Cash-on-pickup orders may become `ReadyForPickup` while payment is pending. UPI/bank transfer normally must be verified before `ReadyForPickup`; owner may override with recorded reason.
- A completed order must always be fully paid.

## 9. Payments and refunds

### 9.1 Supported methods
- UPI (Google Pay, PhonePe, Paytm) through manual transfer.
- Bank transfer.
- Cash on pickup.

No payment gateway is included in the MVP.

### 9.2 Payment workflow
- Predefined website orders receive payment instructions after owner approval.
- Custom cake orders receive payment instructions after quote acceptance and pickup-date confirmation, according to owner arrangements.
- Owner provides UPI ID/QR or bank details through configured business settings/WhatsApp.
- Customer may share a transaction reference, but entering a reference does not mark an order paid.
- Owner verifies UPI/bank transfers and records cash when collected.
- One full payment transaction per order. No partial payments or splitting across methods.
- Payment can be made any time before pickup; no automatic payment deadline or payment-based order expiry.
- Owner can send manual payment reminders through opted-in channels; reminders and delivery outcomes are logged.
- Owner can correct a verified payment record; old/new values, owner and timestamp are audited.
- Payment status is separate from order status. Suggested statuses: `Pending`, `VerificationPending`, `Verified`, `Failed`, `RefundPending`, `Refunded`.
- Payment confirmation triggers a receipt and notifications through opted-in channels. Notification failure does not block payment verification.

### 9.3 Receipts and refunds
- Generate a unique receipt for each verified payment, containing order ID, amount, method, date, reference where applicable and balance.
- Provide downloadable and printable order confirmation and payment receipt.
- Refunds are full-only; no partial refunds.
- Refund states: `Pending`, `Initiated`, `Completed`, `Failed`.
- Owner records the actual refund. Payment status becomes `Refunded` only after full refund completion.
- Paid cancellation requires a full refund equal to the amount paid.
- Customer refund communication may state an expected 1–2 days, without presenting it as a guarantee.

### 9.4 Payment reconciliation
Basic reports:
- Total received for a date range.
- Payment-method breakdown.
- Payments pending verification.
- Completed and pending refunds.
- Outstanding balances.

Payment reports export to CSV and Excel.

## 10. Discounts and coupons

- Support fixed-amount and percentage discounts.
- Owner configures minimum order value, eligible products/catalogue items, start/end dates, active/inactive state and optional percentage cap.
- Support automatic discounts and coupon codes.
- No stacking: only one discount per order.
- If multiple discounts are eligible, customer chooses one at checkout.
- Backend validates eligibility and recalculates totals.
- Coupon codes are case-sensitive.
- One use per verified mobile number per coupon; guest and registered orders share the same limit when mobile numbers match.
- Owner can configure global redemption limit or unlimited use.
- Discounts may apply to custom cake orders and predefined products.
- Discount application to already-reduced catalogue prices is configurable per discount.
- Minimum order value is evaluated after product-level price reductions and before the selected checkout discount.
- Discount is calculated on the eligible final order amount including applicable customization charges, before discount. Per-discount eligible products determine which order lines are discounted.
- Percentage discount cap is configurable or unlimited.
- Owner can pause/reactivate or edit/deactivate discounts. Existing approved orders retain their price/discount snapshots; changes affect future redemptions.
- Usage is counted when a predefined website order is approved. For custom cakes, usage is counted when the quote is accepted and pickup date mutually confirmed.
- If an approved order is later cancelled, coupon usage is restored, including global count, with an audit entry.
- Basic reports show redemption count, total discount amount and associated orders. Discount reports export CSV and Excel.
- Offers are displayed at checkout; no dedicated offers page.
- Discounts are not automatically activated/deactivated by scheduler; owner controls active state while validity dates are enforced.

## 11. Customer communications and consent

- Separate, optional, non-preselected consent for WhatsApp, SMS and email transactional notifications.
- A customer may decline one channel without declining others.
- WhatsApp consent and timestamp are recorded.
- If WhatsApp is declined, SMS/email are used only where separately consented.
- Transactional notifications include order acknowledgement, approval/rejection, quote creation/revision, pickup details/changes, payment instructions/confirmation, cancellation and refund updates.
- Owner receives new-order alerts in dashboard and WhatsApp, including order ID, customer, amount and a reference/link. Alert failure must not block order creation.
- WhatsApp messages outside the 24-hour customer service window use approved templates through the official WhatsApp Business Platform/provider.
- Provider selection and WhatsApp Business App/API coexistence must be verified before integration; do not assume a provider supports coexistence.
- Owner's contact and WhatsApp numbers are stored in editable business settings, not hardcoded.
- Website provides a direct WhatsApp contact link.
- Use an outbox/background worker pattern with retries, deduplication/idempotency and delivery logs. Notification failure must not block order approval, payment verification or other core transactions.
- Promotional campaigns and marketing automation are excluded from MVP.

## 12. Reviews and moderation

- Anyone may submit a product-level or bakery-level review; account/order verification is not required.
- Required display name; email/mobile optional.
- Review requires star rating and text; one optional photo (JPG/JPEG/PNG/WEBP, max 5 MB).
- Reviews are `PendingApproval` until owner approves. Review and photo are moderated together.
- Rejected reviews remain stored but hidden.
- Customers cannot edit/delete submitted reviews; they contact the owner for correction.
- Owner can publicly reply to approved reviews. Customers cannot reply to the owner response.
- Owner can hide or soft-delete published reviews; audit history is retained.
- Best-effort duplicate/spam detection only. Strict one-review-per-person enforcement is not promised for anonymous submissions.
- Display individual approved reviews; do not calculate or display average ratings.
- Filter by star rating 1–5; sort newest first. No photo filter and no pinned reviews.
- Customers cannot report reviews; owner handles moderation.

## 13. Owner dashboard and reports

### 13.1 Daily operational summary
Display:
- Orders received today.
- Orders awaiting approval.
- Orders being prepared.
- Orders ready for pickup.
- Revenue collected today (verified payments, not order value).
- Payments pending verification.
- Upcoming pickups.

### 13.2 Business analytics
- Basic order trends, revenue trends and best-selling products.
- Date filters: 7 days, 30 days and custom start/end date.
- Analytics are dashboard-only; no analytics export.
- No customer purchase-behaviour analytics.

### 13.3 Business settings
Owner can edit:
- Bakery name and logo.
- Pickup address.
- Contact number and WhatsApp number.
- UPI ID/QR.
- Bank details and payment instructions.
- Business open/closed toggle.
- Separate website order intake toggle.

Business open/closed and website order intake are separate settings. No weekly opening-hour schedule is required. Manual orders remain allowed when website intake is disabled.

## 14. Security, privacy and reliability requirements

- Secure owner authentication and customer authentication.
- Customer password policy and OTP controls as specified above.
- Server-side authorization for every protected operation.
- Server-side validation of price, availability, discounts, capacity warnings, order transitions and uploaded files.
- Secrets and connection strings must not be committed to source control.
- Use HTTPS in production; encrypt backups and restrict access.
- Do not log passwords, OTPs, access tokens, payment credentials or unnecessary personal data.
- Apply rate limiting and CAPTCHA or equivalent abuse protection to public submission/authentication endpoints where appropriate.
- Use idempotency protection for order creation and other retryable customer submissions to prevent duplicates.
- Validate uploaded file size, extension, content type and actual file signature; store safely and serve securely.
- Centralized exception handling and structured operational logging.
- Daily automated database backups, 30-day retention, separate storage, documented restoration and periodic restore tests. Uploaded media must also be backed up.
- Define and test recovery procedures before production release.
- Data retention/deletion periods must be documented before production. Legal retention obligations and customer privacy requests must be considered; do not silently delete financial/order audit history.
- No numeric uptime/performance SLA is committed in this draft; establish measurable targets before production launch.

## 15. Business rules and critical edge cases

1. A website order cannot bypass owner approval.
2. A manual owner-entered order begins confirmed.
3. Website intake can be closed independently of business open/closed status; manual orders remain possible.
4. Daily capacity is visible and advisory. The owner, not an automatic rule, decides whether to accept more orders.
5. No time-slot capacity or preparation workload calculation exists.
6. The owner assigns pickup date/time; customers do not select a slot during checkout.
7. Prices and options are recalculated server-side at checkout.
8. Historical orders preserve snapshots.
9. A custom cake price is locked after quote acceptance.
10. A custom cake order is not confirmed until pickup date is mutually agreed.
11. A completed order must be fully paid.
12. Partial payment and partial refund are not supported.
13. Notification delivery failure must not roll back a successfully created order or verified payment.
14. Cancellation and refund are separate tracked operations.
15. Soft deletion never erases payment/refund history.
16. Discounts cannot be stacked.
17. Customer consent is channel-specific and optional.
18. No tax is calculated in MVP; displayed totals are based on configured prices and discounts.

## 16. Key acceptance outcomes

The MVP is acceptable when:
- Customers can browse, configure, cart and submit valid orders.
- Owner can enter external orders and manage all orders centrally.
- Predefined website orders require owner approval.
- Custom cake quotations follow the three-day validity, revision, acceptance and pickup-date confirmation rules.
- Price snapshots remain stable in historical records.
- Owner can manage payment verification, receipts, full refunds and reconciliation.
- Customer communication consent is respected and failures are retried/logged.
- Owner can manage product availability, discounts, reviews, pickup calendar and business settings.
- Daily operational dashboard and basic business analytics work.
- Security, backup/restore, validation and critical audit tests pass.
