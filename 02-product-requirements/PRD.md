# Product Requirements Document (PRD)

## Resort Guest Experience Platform

**Version:** 1.0  
**Product Owner:** Sakshi Yadav  
**Status:** Draft  
**Project Type:** Independent Product Management Case Study

## 1. Product Overview

The Resort Guest Experience Platform is a proposed mobile-first digital solution that enables guests to manage their resort stay through a unified interface, including digital check-in, dining and spa reservations, guest service requests, payments and refunds.

## 2. Problem Statement

Guests at integrated resorts may encounter fragmented service experiences, manual check-in processes, disconnected reservations and limited visibility of service requests. These challenges can negatively impact guest satisfaction, operational efficiency and revenue opportunities.

## 3. Product Vision

Deliver a seamless, personalised and convenient digital resort experience that connects guests with resort services throughout their stay.

## 4. Business Objectives

- Improve guest satisfaction and digital adoption.
- Reduce manual check-in and service coordination effort.
- Increase engagement with dining, spa and resort services.
- Improve operational visibility across departments.
- Enable secure payments and efficient refund processing.

## 5. Target Users

### Primary Users
- Leisure travellers.
- Business travellers.
- Guests staying at integrated resorts.

### Secondary Users
- Front desk executives.
- Guest services teams.
- Dining and wellness teams.
- Resort operations managers.
- Finance teams.

## 6. Product Scope

### MVP — In Scope

- Guest authentication and reservation retrieval.
- Unified guest dashboard.
- Digital check-in.
- Dining and spa reservations.
- Guest service requests and status tracking.
- Service booking payments.
- Booking cancellation and eligible refunds.
- Transaction confirmations and notifications.
- Basic operational request-management interface.

### Out of Scope

- New hotel room reservations.
- NFC or Bluetooth digital room keys.
- AI-powered personalised recommendations.
- Loyalty programme integration.
- Full digital checkout and hotel bill settlement.
- Advanced operational analytics dashboards.

## 7. Functional Requirements

### Module 1: Authentication and Guest Dashboard

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | Guests shall be able to authenticate securely. | Must Have |
| FR-002 | Guests shall be able to retrieve existing resort reservations. | Must Have |
| FR-003 | The dashboard shall display stay details, check-in status and upcoming bookings. | Must Have |
| FR-004 | Guests shall be able to navigate to dining, spa and guest services. | Must Have |

### Module 2: Digital Check-in

| ID | Requirement | Priority |
|---|---|---|
| FR-005 | Guests shall be able to initiate digital check-in for eligible reservations. | Must Have |
| FR-006 | The system shall validate reservation details and check-in eligibility against the PMS. | Must Have |
| FR-007 | Guests shall be able to submit required verification details securely. | Must Have |
| FR-008 | Guests shall receive check-in confirmation or instructions for manual verification. | Must Have |

### Module 3: Dining and Spa Reservations

| ID | Requirement | Priority |
|---|---|---|
| FR-009 | Guests shall be able to browse dining and spa services. | Must Have |
| FR-010 | The platform shall display available reservation slots. | Must Have |
| FR-011 | Guests shall be able to select a service, date and time. | Must Have |
| FR-012 | The platform shall confirm reservations following successful validation and payment, where applicable. | Must Have |
| FR-013 | Guests shall be able to view and cancel eligible reservations. | Must Have |

### Module 4: Guest Service Requests

| ID | Requirement | Priority |
|---|---|---|
| FR-014 | Guests shall be able to submit housekeeping, maintenance and concierge requests. | Must Have |
| FR-015 | Each request shall be assigned a unique reference number. | Must Have |
| FR-016 | Requests shall be routed to the relevant operational team. | Must Have |
| FR-017 | Guests shall be able to track request status. | Must Have |
| FR-018 | Operational teams shall be able to update request status. | Must Have |
| FR-019 | Guests shall receive notifications when requests are updated or completed. | Should Have |

### Module 5: Payments

| ID | Requirement | Priority |
|---|---|---|
| FR-020 | The platform shall display service pricing, taxes and total payable amount. | Must Have |
| FR-021 | Guests shall be able to pay using an integrated payment gateway. | Must Have |
| FR-022 | The platform shall prevent duplicate payments through idempotency controls. | Must Have |
| FR-023 | Guests shall receive payment confirmation and a transaction reference. | Must Have |
| FR-024 | Failed or pending payments shall be clearly communicated to guests. | Must Have |
| FR-025 | Eligible guests shall be able to charge services to their room account. | Should Have |

### Module 6: Cancellations and Refunds

| ID | Requirement | Priority |
|---|---|---|
| FR-026 | Guests shall be able to review cancellation and refund policies before payment. | Must Have |
| FR-027 | The platform shall evaluate cancellation eligibility against applicable policies. | Must Have |
| FR-028 | The platform shall calculate eligible full or partial refund amounts. | Must Have |
| FR-029 | Eligible refunds shall be initiated through the original payment provider. | Must Have |
| FR-030 | Guests shall be able to track refund status. | Must Have |
| FR-031 | Exceptional refund requests shall be escalated to authorised finance or guest services personnel. | Must Have |
| FR-032 | Payment and refund transactions shall be recorded for reconciliation and audit purposes. | Must Have |

## 8. Non-functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-001 | Performance | Target dashboard response time of 2 seconds or less at the 95th percentile under agreed load. |
| NFR-002 | Availability | Target monthly platform availability of 99.9%. |
| NFR-003 | Security | Encrypt sensitive data in transit and at rest. |
| NFR-004 | Payment Security | Use PCI DSS-compliant payment processing and avoid storing raw card details. |
| NFR-005 | Access Management |
