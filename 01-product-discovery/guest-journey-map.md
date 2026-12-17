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
