# 🚨 UnityCare — Emergency Volunteer Coordination System

A system design project for coordinating emergency incident response through civilians, volunteers, and volunteer agencies.

> This repository contains the full system design documentation — UML diagrams, database normalization, use case descriptions, and design artifacts. For the backend implementation, see the [UnityCare Backend Repository](https://github.com/nainglynnag/unity-care-backend).

---

## 📋 Table of Contents

- [Overview](#overview)
- [System Roles](#system-roles)
- [Features by Role](#features-by-role)
- [System Design Artifacts](#system-design-artifacts)

---

## Overview

UnityCare is an emergency volunteer coordination platform that connects civilians in distress with volunteer agencies and trained volunteers. When an incident is reported, the system routes it through a structured verification and mission lifecycle — from SOS trigger to mission confirmation — with real-time GPS tracking and notification support.

---

## System Roles

| Role                 | Description                                                                |
| -------------------- | -------------------------------------------------------------------------- |
| **Civilian**         | Reports incidents via SOS, tracks incident status                          |
| **Volunteer**        | Verifies incidents on the ground, executes assigned missions               |
| **Volunteer Agency** | Command center — reviews applications, manages missions, generates reports |

---

## Features by Role

### Civilian

- Trigger SOS (self or third-party emergency)
- Auto-attach emergency profile for self-emergencies
- View live incident status and receive notifications

### Volunteer

- Apply to join a volunteer agency
- Set availability (Online / Offline)
- Receive and verify incident assignments
- Accept or reject mission assignments
- Execute missions with GPS tracking
- Submit completion or failure reports

### Volunteer Agency (Command Center)

- Review and approve/reject volunteer applications
- Receive incident reports and assign verifiers
- Create and assign missions based on verified incidents
- Monitor live mission execution with GPS tracking
- Confirm or reject mission completion
- Generate operational reports and statistics

---

## System Design Artifacts

All design artifacts are located in the [`/docs`](./docs) folder.

| Artifact                                                        | Description                                                                     |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| [`use_case_diagram.pdf`](./docs/use_case_diagram.pdf)           | Use case diagram for all three roles                                            |
| [`use_case_description.pdf`](./docs/use_case_description.pdf)   | Detailed descriptions for all 15 use cases (UC-P-01 to UC-A-08)                 |
| [`class_diagram.pdf`](./docs/class_diagram.pdf)                 | Class diagrams for User Management, Incident Management, and Mission Management |
| [`sequence_diagram.pdf`](./docs/sequence_diagram.pdf)           | 17 sequence diagrams covering every major flow                                  |
| [`state_machine_diagram.pdf`](./docs/state_machine_diagram.pdf) | State machines for Incident, Volunteer Application, and Mission lifecycles      |
| [`deployment_diagram.pdf`](./docs/deployment_diagram.pdf)       | Deployment topology across client, app, and DB servers                          |
| [`erd_unity_care.png`](./docs/erd_unity_care.png)               | Entity Relationship Diagram — full DB schema                                    |
