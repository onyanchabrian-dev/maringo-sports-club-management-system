# Database Architecture

## Purpose

The Maringo Sports Club Management System is presented as a Microsoft Access relational database portfolio project. Its purpose is to organize club administration and operational records into related information areas.

## Entity areas described

The project overview identifies the following entity areas:

- Members and group membership
- Membership fees
- Equipment and equipment loans
- Sporting items and purchase or sales records
- Games and events
- Game captains and patrons
- External-team facilitation
- Teams and groups

These are documented as conceptual entity areas. Exact table names, primary keys, foreign keys, field types, validation rules and cardinalities must be confirmed against the actual Access database before being treated as a definitive schema.

## Relationship design considerations

A relational implementation of this scope should define stable primary keys for each core entity and use foreign keys to connect dependent records. Typical relationships to validate include:

- A member's membership and fee records
- Equipment items and their loan transactions
- Games, schedules, teams and assigned captains
- Purchase records and the sporting items they reference

Do not infer a one-to-many or many-to-many relationship solely from the feature description. Confirm the relationship diagram in the published screenshot or the Access Relationships view.

## Evidence

See [the relationship-model screenshot](../screenshots/02_RELATIONSHIP_MODEL_PREMIUM.jpg).

## Verification status

This document summarizes the published project description. The .accdb database file is not currently included in the repository listing, so the exact schema has not been independently inspected as part of this documentation update.
