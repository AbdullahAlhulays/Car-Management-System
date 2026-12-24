# Car Management System — Case Study

An anonymized case study of a car management system built to organize vehicle inventory, reservations, and day-to-day operations in one place.

> This repository is a portfolio case study only. It intentionally contains no company name, private or customer information, credentials, or proprietary source code. The screenshots below are real Arabic UI screenshots with heavy blur applied so no names, plates, or company information is visible.

## Screenshots

### Workshop

![Anonymized Workshop page](images/workshop.png)

### Vehicle Handovers

![Anonymized Vehicle Handovers page](images/handovers.png)

### Accidents

![Anonymized Accidents page](images/accidents.png)

### Purchases

![Anonymized Purchases page](images/purchases.png)

### Inspection / Registration

![Anonymized Inspection / Registration page](images/inspection.png)

## Problem

Managing a vehicle fleet with spreadsheets and disconnected records makes it difficult to answer basic operational questions quickly:

- Which vehicles are available, reserved, in use, or under maintenance?
- What is the status and history of a particular vehicle?
- Who has a vehicle, and when is it due back?
- Which records need attention, such as upcoming returns or maintenance?

As the number of vehicles and users grows, manual tracking becomes error-prone, hard to audit, and slow to update.

## Solution

A centralized web-based management system that provides a single source of truth for vehicles and their lifecycle. Authorized users can view current availability, manage vehicle records, track reservations and assignments, and monitor operational status from a shared dashboard instead of relying on separate files or messages.

## Features

- **Vehicle inventory** — create, update, search, and filter vehicle records with key details and current status.
- **Availability tracking** — see at a glance which vehicles are available, reserved, in use, or unavailable.
- **Reservations and assignments** — record bookings and assignments and track pickup and return dates.
- **Status management** — move vehicles through operational states such as available, reserved, in use, and maintenance.
- **Search and filtering** — find vehicles quickly by attributes such as make, model, category, or status.
- **Dashboard overview** — summary views that highlight fleet counts, current activity, and items needing attention.
- **Role-based access** — different permissions for administrators and regular users, so sensitive actions stay restricted.
- **Record history** — a traceable history of changes to support accountability and troubleshooting.

## General Tech Stack

Described in general terms to protect proprietary details:

- **Frontend:** JavaScript-based responsive web interface with dashboard, list, and detail views.
- **Backend:** TypeScript server-side application with structured business logic and validation.
- **Database:** PostgreSQL relational database (including PL/pgSQL where appropriate) for vehicles, users, reservations, and status history.
- **Authentication:** secure sign-in with role-based authorization.
- **Deployment:** hosted web deployment with environment-based configuration.

## Design Considerations

- Keep vehicle status consistent across every view.
- Validate inputs to prevent conflicting reservations and incomplete records.
- Make common tasks — checking availability and updating status — fast and obvious.
- Protect private data by limiting access by role and excluding sensitive details from public materials.

## Status

Case study documentation with anonymized, heavily blurred screenshots. No source code is included.
