# Driving School Lesson Management System

A software design and modeling project developed by **Batoul Atris** for the Lab Software Design course at Antonine University (Fall 2026). The system is designed to organize driving lesson scheduling, booking, and student progress tracking.

**Scope:** Requirements analysis, software architecture, UML modeling, and design patterns. This repository contains design artifacts, not a working web application.

## Proposed functionality

| Students | Instructors |
| --- | --- |
| Search and filter available lessons | Publish and manage lessons |
| Book lessons and manage bookings | View student bookings |
| View lesson history and feedback | Complete lessons and evaluate students |
| Track learning progress | Manage professional profile |

## System architecture

The proposed responsive web application has separate student and instructor interfaces connected to a shared backend and database. External integrations modeled in the design include social login, phone OTP, Google Maps for lesson locations, and email password-reset services.

![Proposed system architecture](docs/images/system-architecture.png)

## UML diagrams

Both editable draw.io files and exported diagram previews are included.

| Diagram | Editable source | Preview |
| --- | --- | --- |
| Use cases | [Draw.io file](diagrams/Use%20Case%20Diagram.drawio) | [Student](docs/images/student-use-cases.png) · [Instructor](docs/images/instructor-use-cases.png) |
| Class diagram | [Draw.io file](diagrams/Class%20Diagram.drawio) | [Class diagram](docs/images/class-diagram.png) |
| Sequence diagrams | [Draw.io file](diagrams/Sequence%20Diagram.drawio) | [Book lesson](docs/images/book-lesson-sequence.png) · [Publish lesson](docs/images/publish-lesson-sequence.png) |
| Singleton pattern | [Draw.io file](diagrams/Design%20Patterns.drawio) | [Singleton](docs/images/singleton-pattern.png) |

![Class diagram](docs/images/class-diagram.png)

## Design decisions

- Abstract `User` base class with specialized `Student` and `Instructor` classes.
- Aggregation for student bookings and instructor lessons, allowing records to be retained independently.
- Composition for a lesson's geographic location and a booking's evaluation.
- Singleton pattern applied to `LessonCatalog` for a shared collection of published lessons.
- Booking and publishing workflows model authentication, validation, schedule conflicts, and alternate paths.

See [Use case specifications](docs/use-case-specifications.md) for more detail.

## Open the models

Open the files under `diagrams/` in draw.io / diagrams.net to inspect or edit the UML models. No dependencies or application installation are required.

The repository preserves the original diagram files and the diagram previews from the course report; this README summarizes the design without including personal university identifiers from the submission template.
