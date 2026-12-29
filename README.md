# ClinicPro — Clinic Management System

**Academic team project · ITA301 · FPT University**

This repository documents the analysis and design of a proposed clinic management system. It presents selected work for my Business Analyst internship portfolio, alongside the team's original requirements and design specifications.

## Business context and scope

ClinicPro is designed to connect clinical and administrative workflows: patient registration and appointment scheduling, reception and check-in, clinical examination, electronic medical records (EMR), laboratory services, prescription and pharmacy operations, billing, and system administration. The documentation describes a proposed system, not a verified production deployment.

## My contribution

**Nguyễn Thị Ngọc Anh — Team member, business and system analysis**

My individual contribution consists of 23 diagrams created for the team project: one context diagram, five use case diagrams, fifteen sequence diagrams, and two business process diagrams. The SRS and SDS are collaborative deliverables and are shared as project context, not as claims of sole authorship.

| Area | Evidence |
| --- | --- |
| System scope and context | Context diagram |
| Functional requirements modeling | Five system overview and detailed use case diagrams |
| Business process modeling | Two clinical and billing workflows |
| System interaction modeling | Fifteen sequence diagrams covering registration, login and UC04–UC09 |
| Collaborative documentation | Team SRS and SDS |

## Featured artifacts

### System overview use case diagram

[![System overview use case diagram](my-contributions/use-case-diagrams/01-system-overview.png)](my-contributions/use-case-diagrams/01-system-overview.png)

The overview shows system-level functional areas and their associated actors.

### Billing, payment and e-invoice issuance

[![Billing and payment workflow](my-contributions/business-process-diagrams/billing-payment-and-e-invoice-issuance.png)](my-contributions/business-process-diagrams/billing-payment-and-e-invoice-issuance.png)

The workflow illustrates handoffs and decisions across patient, cashier, and supporting services.

### Patient appointment scheduling

[Open the full-size sequence diagram](my-contributions/sequence-diagrams/sd-uc04-a-patient-schedule-appointment.png) to examine the interaction and alternative flows for appointment scheduling.

## Individual contribution gallery

### Context diagram
- [ClinicPro context diagram](my-contributions/context-diagram/clinicpro-context-diagram.png)

### Use case diagrams
- [System overview](my-contributions/use-case-diagrams/01-system-overview.png)
- [User and appointment management](my-contributions/use-case-diagrams/02-user-and-appointment-management.png)
- [Patient reception and clinical examination](my-contributions/use-case-diagrams/03-patient-reception-and-clinical-examination.png)
- [Laboratory, prescription and pharmacy management](my-contributions/use-case-diagrams/04-laboratory-prescription-and-pharmacy-management.png)
- [Billing and system administration](my-contributions/use-case-diagrams/05-billing-and-system-administration.png)

**Editable source:** [All five use case diagrams (.drawio)](my-contributions/use-case-diagrams/clinicpro-use-case-diagrams.drawio).

### Business process diagrams
- [Billing, payment and e-invoice issuance](my-contributions/business-process-diagrams/billing-payment-and-e-invoice-issuance.png)
- [Patient examination and EMR diagnosis](my-contributions/business-process-diagrams/patient-examination-and-emr-diagnosis.png)

### Sequence diagrams
- [SD01 — Patient registration](my-contributions/sequence-diagrams/sd01-patient-registration.png)
- [SD02 — Patient login](my-contributions/sequence-diagrams/sd02-patient-login.png)
- [SD03 — Staff login](my-contributions/sequence-diagrams/sd03-staff-login.png)
- [UC04-A — Patient schedule appointment](my-contributions/sequence-diagrams/sd-uc04-a-patient-schedule-appointment.png)
- [UC04-B — Receptionist schedule appointment](my-contributions/sequence-diagrams/sd-uc04-b-receptionist-schedule-appointment.png)
- [UC05-A — Cancel appointment](my-contributions/sequence-diagrams/sd-uc05-a-cancel-appointment.png)
- [UC05-B — Reschedule appointment](my-contributions/sequence-diagrams/sd-uc05-b-reschedule-appointment.png)
- [UC06-A — View EMR and lab history list](my-contributions/sequence-diagrams/sd-uc06-a-view-emr-and-lab-history.png)
- [UC06-B — View EMR and lab record details](my-contributions/sequence-diagrams/sd-uc06-b-view-emr-and-lab-record-details.png)
- [UC07-A — Identify patient and register visit](my-contributions/sequence-diagrams/sd-uc07-a-identify-patient-and-register-visit.png)
- [UC07-B — Complete check-in and assign examination queue](my-contributions/sequence-diagrams/sd-uc07-b-complete-checkin-and-assign-examination-queue.png)
- [UC08-A — View doctor schedule and validate proposed changes](my-contributions/sequence-diagrams/sd-uc08-a-view-schedule-and-validate-changes.png)
- [UC08-B — Resolve appointment conflicts and save schedule](my-contributions/sequence-diagrams/sd-uc08-b-resolve-conflicts-and-save-schedule.png)
- [UC09-A — Select patient encounter and review clinical information](my-contributions/sequence-diagrams/sd-uc09-a-select-encounter-and-review-clinical-information.png)
- [UC09-B — Conduct examination and save clinical notes](my-contributions/sequence-diagrams/sd-uc09-b-conduct-examination-and-save-notes.png)

## Team documentation

The following are the latest academic team documents supplied for this portfolio. Their PDF content is preserved without changes.

| Deliverable | View |
| --- | --- |
| Software Requirements Specification (SRS) | [PDF](team-documentation/SRS.pdf) |
| Software Design Specification (SDS) | [PDF](team-documentation/SDS.pdf) |

## Artifact inventory

[Artifact inventory](ARTIFACT-INVENTORY.md) indexes all 23 individual diagrams and their original source sections, along with image resolutions. The team documents are kept separately from individual contributions.

## Skills demonstrated

- Requirements analysis and functional decomposition
- Business process and workflow modeling
- UML use case and sequence diagram modeling
- Analysis of system interactions and alternative scenarios
- Requirements and design documentation (SRS and SDS)
- Draw.io / diagrams.net and Microsoft Word

## Project limitations

This is an academic analysis and design project. The original artifacts are preserved without technical or business-logic revisions. The original editable Draw.io source for the five use case diagrams is included. Their PNG previews were rendered from the recovered XML; visual details such as text wrapping and connector routing may differ slightly from the original Draw.io display. Other diagrams remain image-based because their editable sources were not supplied. Existing inconsistencies and draft placeholders in the shared documents have not been corrected.

**Sharing:** This package is intended for private review first. The team documents and diagrams may contain information that should not be public. Obtain permission from the relevant contributors and review the documents and images for personal or confidential data before changing repository visibility to public. No open-source license or permission to redistribute team material is asserted.
