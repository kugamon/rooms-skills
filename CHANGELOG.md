# Changelog

All notable changes to this repository are documented here. This project loosely follows [Keep a Changelog](https://keepachangelog.com/) and [Semantic Versioning](https://semver.org/).

## [Released]

## [0.1.1] — 2026-12-18

### Fixed

- `SKILL.md`, Participants and Contacts: the participant's own Name is set when the participant is created and isn't updated afterwards; Participant Name and Email are the formulas that follow the Contact or User.
- `SKILL.md`, Files, and `references/object-model.md`: deleting a Room Item also deletes its file's public link.
- `references/engagement-and-reports.md`: Room Activities by Room Section by Time groups a Section's activities under the day the Section was created.

## [0.1.0] — 2026-12-16

### Added

First edition of the `kugamon-rooms` plugin (beta), with one skill, `kugamon-rooms`, for Salesforce orgs running Kugamon Rooms (namespace `kuga_room`).

- `SKILL.md`: package detection and the package versions table; six rules for every Room; writing Rooms records through the API; the Room, Sections and Items, files, participants and Contacts, activity and reports, emails, setup and Room Configuration; eight workflows (create, build, publish and send, mutual action plans and timelines, copy a Room as a template, read engagement, end access, before deleting or merging Contacts); common issues.
- `references/object-model.md`: the five objects and the setting, relationships and subquery names, and what deleting each record does.
- `references/fields.md`: every field the skill uses, with API names, types, picklist values and help text, and the validation rules.
- `references/section-types.md`: each Section type, the Items it takes and the fields each reads, with record examples.
- `references/queries.md`: SOQL for setup, Rooms, building, steps and timelines, files, engagement, participants and Contacts, and reports.
- `references/engagement-and-reports.md`: activity types and titles, participant counts and dates, reading engagement, the Kugamon Rooms Reports folder, report types and record-page charts.
- `references/troubleshooting.md`: symptoms, causes and fixes, with the exact messages users see.

### Notes

- Written from the Kugamon Rooms source (package version 0.6) and checked against a Kugamon development org on 16 December 2026: object and field describes, and every query in `references/queries.md` run read-only.
