# Guest Journey Mapping

## Objective

Map the end-to-end resort guest journey to identify friction points, digital product opportunities, operational stakeholders and system integration requirements.

## Customer Journey

| Stage | Guest Goal | Pain Point | Digital Opportunity |
|---|---|---|---|
| Discovery and Booking | Find and reserve accommodation | Fragmented information | Unified booking experience |
| Pre-arrival | Prepare for the upcoming stay | Limited service visibility | Personalised stay dashboard |
| Arrival | Check in efficiently | Long queues and manual processes | Digital check-in |
| During Stay | Access resort facilities and services | Disconnected reservations and service requests | Dining, spa and guest service management |
| Departure | Settle charges and check out | Manual billing and waiting times | Express digital checkout |
| Post-stay | Share feedback and access benefits | Limited guest engagement | Feedback and loyalty features |

## Stakeholders and System Dependencies

| Product Capability | Business Stakeholder | System Dependency |
|---|---|---|
| Stay Dashboard | Reservations and Marketing | CRM and Reservation System |
| Digital Check-in | Front Desk and Hotel Operations | Property Management System and Identity Verification |
| Dining Reservation | Food and Beverage | Restaurant Reservation Platform |
| Spa Reservation | Wellness Operations | Spa Scheduling Platform |
| Guest Service Requests | Housekeeping and Concierge | Service Management Platform |
| Digital Checkout | Finance and Front Desk | PMS, POS and Payment Gateway |

## Primary MVP User Flow

1. Guest signs in or retrieves an existing reservation.
2. Guest views the stay dashboard.
3. Guest submits a digital check-in request.
4. System validates reservation details and eligibility.
5. Guest receives check-in confirmation or instructions for completing verification.
6. Guest browses dining and spa availability.
7. Guest submits a reservation request.
8. Guest receives booking confirmation.
9. Guest raises and tracks service requests.

## Exception Scenarios

- Reservation cannot be located.
- Room is not ready for check-in.
- Identity verification requires manual intervention.
- Requested dining or spa slot is unavailable.
- Service request cannot be assigned.
- Third-party system is temporarily unavailable.

## MVP Scope

- Guest dashboard.
- Digital check-in.
- Dining and spa reservations.
- Guest service requests and status tracking.

## Validation

The proposed journey and system dependencies are conceptual and require validation through guest interviews, operational workshops and technical discovery with relevant technology providers.

## Payment and Refund Journey

### Payment Capabilities
- Display service pricing, taxes and applicable charges.
- Support secure online card payments.
- Support eligible room charges through PMS integration.
- Generate transaction references and payment receipts.
- Display payment status and booking confirmation.
- Support payment reconciliation with finance systems.

### Refund Capabilities
- Allow guests to cancel eligible reservations.
- Evaluate refund eligibility against cancellation policies.
- Support full and partial refunds.
- Initiate refunds through the original payment provider.
- Provide refund status tracking and notifications.
- Support manual escalation for exceptional refund requests.

### Stakeholders and Dependencies

| Capability | Stakeholder | System Dependency |
|---|---|---|
| Payment Processing | Finance and IT | Payment Gateway |
| Room Charging | Hotel Operations and Finance | PMS and POS |
| Refund Processing | Finance and Guest Services | Payment Gateway and Booking System |
| Cancellation | Dining, Spa and Guest Services | Reservation Platform |
| Reconciliation | Finance | Payment Gateway and ERP |
| Transaction Security | IT Security | Authentication and Secure Payment Services |

### Exception Scenarios

- Payment declined or timed out.
- Payment successful but booking confirmation failed.
- Duplicate payment attempted.
- Booking cancelled after payment.
- Partial refund required.
- Refund unsuccessful or pending.
- Payment gateway temporarily unavailable.
- Transaction discrepancy between booking and finance systems.

### Security Requirements

- Use secure, PCI DSS-compliant payment processing.
- Avoid storing raw card details within the guest application.
- Implement role-based access for refund approvals.
- Maintain transaction and refund audit logs.
- Prevent duplicate transactions through idempotency controls.
