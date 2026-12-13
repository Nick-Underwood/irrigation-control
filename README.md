# Irrigation Control

A public reference design for coordinating irrigation in Home Assistant. Weather-driven demand calculation, schedule execution, and garden planning have separate responsibilities. This repository documents the design; it is not a deployable configuration or a live controller.

- [Architecture](docs/architecture.md): information flow, ownership boundaries, and operating safeguards.
- [Synthetic zone inventory](docs/zones.md): examples for designing a zone inventory without sharing site details.

All zones, schedules, and identifiers in this publication are illustrative. Use your own explicit mappings and verify the behavior without actuating hardware before trying a live installation.
