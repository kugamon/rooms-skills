# Changelog

All notable changes to this repository are documented here. This project loosely follows [Keep a Changelog](https://keepachangelog.com/) and [Semantic Versioning](https://semver.org/).

## [Released]

## [0.9.0] — 2026-12-26

### Changed

Kugamon Rooms package version 0.9 is released. Everything the skill marked "from the next package version" is in it.

- `SKILL.md`, Package versions: the "Next version (not released yet)" row is now the `kuga_room` 0.9+ row. "Newest package version" now marks what only 0.9 has, and "two newest package versions" what came with 0.8.
- Every file: the words on screen are those of 0.9: Contact Participant alerts, Hide from Contact Participants, Our Team, {Contact Participant first name}. `SKILL.md`, Words, gives the earlier ones.

### Added

- `SKILL.md`, `references/troubleshooting.md`, `references/fields.md`: what an upgrade leaves for an admin to do once: two values of Room Activity's Type, two labels of Owned By, and the app's logo.

## [0.8.2] — 2026-12-26

### Changed

- "Sale", "project", "opportunity" or "customer" in place of "deal" where a Room's purpose is described, because Rooms also serve implementations and support: `README.md`, `SKILL.md`, `references/section-types.md`, `references/engagement-and-reports.md`. "Deal room" stays as the name of the product category.
- "Contact Participant engagement" in place of "buyer engagement" in the plugin's and marketplace's descriptions.

## [0.8.1] — 2026-12-26

### Changed

- `SKILL.md`, `references/troubleshooting.md`: the component on the Room's record page is called **Room Submissions**, not Files From Contact Participants (from the next package version, not released yet).

## [0.8.0] — 2026-12-26

### Added

From the next package version (not released yet).

- `SKILL.md`: **Submitted Files**, the files Contact Participants submit for review: where a Room asks for one, which files it takes, how the rep's team accepts one or asks for another, who is told, and the rule never to write these records by hand.
- `references/object-model.md`, `references/fields.md`: the Submitted File object, Ask for a File on Room Item and Let Contact Participants Submit Files on Room Section.
- `references/queries.md`: three queries for submitted files.
- `references/engagement-and-reports.md`: the `File Submission` activity and the Contact Participant alert.
- `references/troubleshooting.md`: Submitted Files, with every message.
- `references/section-types.md`: files on Steps and Table Sections.

### Fixed

- `references/object-model.md`: deleting a Room Participant also deletes its Room Messages.

## [0.7.3] — 2026-12-26

### Changed

- "Contact Participant" in place of "buyer", because Rooms also serve implementations and support: `README.md`, `SKILL.md` and every reference file.
- `SKILL.md`, Words: from the next package version (not released yet) the app shows Contact Participant and Our Team in place of Buyer and Seller. The saved values and API names stay the same.

## [0.7.2] — 2026-12-25

### Changed

- Room Message Sequence is a plain nine-digit number, without a prefix (from the next package version, not released yet): `SKILL.md`, `references/object-model.md`, `references/fields.md`.

## [0.7.1] — 2026-12-25

### Changed

From the next package version (not released yet).

- A Room Message belongs to the Room Participant who wrote it, not to the Room: `SKILL.md`, `references/object-model.md`, `references/fields.md`. Messages are rich text, with a plain Message Preview; Sender Name and From Seller are gone; Room Participant has Last Read Message.
- The chat is open beside the Room when a buyer arrives, except on a phone or a small tablet, and doesn't count as read until they use it.
- `references/queries.md`: the chat queries go through the participant.
- `references/troubleshooting.md`: what Room Chat says when nobody can write, and why.

## [0.7.0] — 2026-12-25

### Added

From the next package version (not released yet).

- `SKILL.md`: **Chat**, one conversation per Room shared by its buyers and the seller's team: who can write, who is emailed or notified, how to turn it off, and the rule never to write Room Messages by hand.
- `references/object-model.md`, `references/fields.md`: the Room Message object, Disable Chat on Room, and Chat Last Read and Chat Email Sent on Room Participant.
- `references/queries.md`: three chat queries.
- `references/engagement-and-reports.md`: the buyer alert when a buyer writes.
- `references/troubleshooting.md`: the messages buyers and reps can see in the chat.

## [0.6.4] — 2026-12-25

### Changed

From the next package version (not released yet).

- `SKILL.md`, `references/section-types.md`, `references/troubleshooting.md`: how steps look in the Room. The buyer's own steps have a round check box; every other step has a small dot, or a check once it is Completed.

## [0.6.3] — 2026-12-24

### Changed

From the next package version (not released yet).

- `SKILL.md`, `references/section-types.md`, `references/fields.md`: buyers tick off their own steps, those whose Owned By is Buyer or Both.
- `SKILL.md`, `references/engagement-and-reports.md`: the `Step Update` activity, and the buyer alert when a buyer completes or reopens a step.
- `references/troubleshooting.md`: why a step has no check box, and the messages buyers and reps can see.

## [0.6.2] — 2026-12-23

### Changed

From the next package version (not released yet).

- `SKILL.md`, Package versions: the app's own screens and logo are red instead of blue, and the logo moves in Room Configuration, Create Room and Copy as Template. Saved colors don't change.
- `references/fields.md`, `references/object-model.md`: the default Theme Color of a new org becomes `#D9373A` (`#404965` until then).

## [0.6.1] — 2026-12-23

### Changed

From the next package version (not released yet), unless noted.

- `SKILL.md`, Package versions: a "Next version (not released yet)" row: template lists loaded again each time they open, and clearer messages when a Room can't be made from a template.
- `references/troubleshooting.md`: two rows for those messages, with today's wording beside the new one, and what to do when a template isn't in the list.
- `references/troubleshooting.md`: the **Copy as Template** row no longer says the button is still to come (it is in the newest package version).

## [0.6.0] — 2026-12-22

### Changed

Kugamon Rooms package version 0.8 is released. Everything the skill marked "from the next package version" is in it.

- `SKILL.md`, Package versions: the "Next version (not released yet)" row is now the `kuga_room` 0.8+ row. What only that version has is marked "newest package version", so an org on 0.7 isn't told it has it.
- Every file: the "from the next package version" notes are gone.

### Added

- `SKILL.md`, `references/troubleshooting.md`: an upgrade doesn't change page layouts, so after one an admin adds the **Copy as Template** button to the Room page layout.

## [0.5.8] — 2026-12-22

### Added

From the next package version (not released yet).

- `SKILL.md`: a 15-minute pause after too many wrong Passcodes, with a notification to the Room's owner, and up to 10 people in one share by a buyer: in the Next version row, Passcode and Disable Sharing.
- `references/troubleshooting.md`: three rows for the new messages.
- `references/fields.md`: three fields Kugamon Rooms sets for the pause.
- `references/engagement-and-reports.md`: the pause notification.

## [0.5.7] — 2026-12-22

### Added

From the next package version (not released yet).

- `SKILL.md`: **Banner Height** in the Room Style (Short 140 px, Standard 200 px, Tall 300 px; smaller on a phone), with an org default in Room Settings: in the Next version row, Branding and the restricted picklists.
- `references/fields.md`: the Banner Height field on Room.

## [0.5.6] — 2026-12-22

### Added

From the next package version (not released yet).

- `SKILL.md`: **Heading Font** and **Body Font** in the Room Style (System, Inter, Montserrat, Source Serif 4 or Open Sans), with org defaults in Room Settings: in the Next version row, Branding and the restricted picklists.
- `references/fields.md`: the two font fields on Room.

## [0.5.5] — 2026-12-22

### Added

From the next package version (not released yet).

- `SKILL.md`: **Room Style** (Card Style, Corners, Spacing, Page Width) on each Room, with org defaults in Room Settings, and **Brand Colors** in Room Settings shown as swatches beside Manage Room's color fields: in the Next version row, Branding, the restricted picklists and the Room Settings parts.
- `references/fields.md`: the four Room Style fields on Room.

## [0.5.4] — 2026-12-22

### Added

From the next package version (not released yet).

- `SKILL.md`: a rep can drag a Section to another place in Manage Room's outline, in the Next version row and in the description of Manage Room.

## [0.5.3] — 2026-12-22

### Added

From the next package version (not released yet).

- `SKILL.md`: the **Copy as Template** button on a Room, in the Next version row and Workflow 5: what the template gets, what is left out of it, what to check afterwards, and how to do the same through the API.
- `references/troubleshooting.md`: a row for the button missing from a Room's record.

## [0.5.2] — 2026-12-22

### Added

From the next package version (not released yet).

- `SKILL.md`: a "Next version (not released yet)" row in Package versions, and Workflow 5's Use Template: the window's **All Templates** and **My Templates** views (My Templates lists only templates the rep owns, and is greyed out when the rep owns none).
- `references/troubleshooting.md`: a template missing from the Use Template window may be hidden by My Templates; a row for My Templates greyed out.

## [0.5.1] — 2026-12-22

### Added

Both were in package 0.7 but left out of the skill until they were seen working.

- `references/engagement-and-reports.md`, Notifications to the Room's owner: the "came back" buyer alert (a buyer returns with no visit in the 12 hours before) and the Room Settings switch **Buyer alerts**, which turns the buyer alerts off but keeps the first-sign-in notification.
- `SKILL.md`: the same in the 0.7+ row, Activity and Reports, Setup and Room Configuration (the Buyer alerts part of Room Settings) and Common Issues.
- `references/troubleshooting.md`: the no-alert row covers every buyer alert.

## [0.5.0] — 2026-12-21

Kugamon Rooms package version 0.7 is released. Everything the skill marked "from the next package version" is in it.

### Changed
- `SKILL.md`, Package versions: the "Next version (not released yet)" row is now the `kuga_room` 0.7+ row. Its Help Text entry now says an upgrade keeps the Help Text the fields already had (each field's Description is updated): a new install has the new Help Text.
- Every file: the "from the next package version" notes are gone, and the text describes 0.7 and later. Where a message, label or place reads differently in an org on 0.6 or before, the text gives it as "earlier package versions", defined in Package versions.
- `references/troubleshooting.md`: rows lead with the current wording; the Room Settings rows (Email address, Logo and website, Banner, Updates) lead, with the older Room Configuration steps beside them.
- `SKILL.md`, Setup and Room Configuration: item 4 leads with Room Settings; upgrades are under Room Settings › Updates.

## [0.4.0] — 2026-12-21

### Added

- `references/engagement-and-reports.md`: a Notifications to the Room's owner section: the first-sign-in notification, which every package version sends, and, from the next package version, the buyer alerts when a buyer first opens or downloads an Item and when a buyer shares the Room, with titles and how often each comes.
- `SKILL.md`: a short paragraph in Activity and Reports, a Notifications line in Setup and Room Configuration (Room Activity Notification, Notification Delivery Settings), a Common Issues entry, buyer alerts in the Package versions table's Next version row, and the owner's alerts in the description.
- `references/troubleshooting.md`: two rows for an owner who got no notification.
- `README.md`: the owner's notifications under How to read engagement.

## [0.3.2] — 2026-12-21

### Changed

Coming in the next Kugamon Rooms package version, marked "from the next package version" and added to the "Next version (not released yet)" row in SKILL.md's Package versions table.

- `SKILL.md`, Emails: the Room invitation shows the Room's logo and name, the sharer's note, an Open the Room button in the Room's Theme Color and, on a passcode Room, the Passcode; the profile update email lists the changes in a Field, Before and Now table. Both carry a plain-text version and come from the org's no-reply address. Subjects are unchanged; replies go to the sharer and to the Room's owner, as before.
- `references/troubleshooting.md`: a row for invitees who see the organization's name as the sender.

## [0.3.1] — 2026-12-21

### Changed

Coming in the next Kugamon Rooms package version, marked "from the next package version" and added to the "Next version (not released yet)" row in SKILL.md's Package versions table.

- `SKILL.md`, Emails: the sign-in email's subject becomes "Your sign-in link for" and the Room's name; it shows the Room's logo, name and a Sign in button in the Room's Theme Color, carries a plain-text version, and comes from the org's no-reply address. Replies go to the Room's owner, as before.
- `references/troubleshooting.md`: the sign-in email row names the new subject.

## [0.3.0] — 2026-12-21

### Added

More behavior coming in the next Kugamon Rooms package version, marked "from the next package version" and added to the "Next version (not released yet)" row in SKILL.md's Package versions table.

- `SKILL.md`, `references/fields.md`, `references/section-types.md`, `references/queries.md`: **Room templates**: the **Template** checkbox (a template stays a Draft), the **Published Date** set on the first Publish, **Days After Publish** on Steps and Timeline Items (their Date follows the Published Date), the **Room Templates** list view, and the three ways a rep starts from a template (Generate New Room from this Template, the Create Room window's Room Template step, Use Template in an empty Room). Workflow 5 covers templates, and a query lists them.
- `SKILL.md`: the **Create Room** window that New opens on a computer (Room Source, General Information, Room Template); merge fields ({Buyer first name}, {Account}, {Room name}, {Room owner}) in Welcome and Text Sections; a Section color too dark for the text shown as a lighter shade; Discard Changes before unsaved changes are lost in Manage Room.
- `references/troubleshooting.md`: the new messages and symptoms for templates, Days After Publish, merge fields, the Create Room window, Use Template and YouTube videos.

### Changed

- `SKILL.md`, Writing Rooms Records Through the API: what saving a Room or an Item does to the Published Date and to Days After Publish dates, and the two new validation rules.
- `SKILL.md`: Room Look, Publish Room and the other plain labels Manage Room uses from the next package version.

## [0.2.0] — 2026-12-19

### Added

Behavior coming in the next Kugamon Rooms package version, marked "from the next package version" (SKILL.md, Package versions: a new "Next version (not released yet)" row).

- `SKILL.md` and `references/fields.md`, `references/section-types.md`, `references/queries.md`: **Stage** and **Owned By** on Steps Items, how buyers see them, and the plan's progress at the top of the Room.
- `SKILL.md`: the rebuilt buyer's page (sign-in by an emailed link and Continue, 10 days signed in, the Room's Status checked when the link opens, the Section menu, the Updated date, Share and Profile) and the rebuilt Manage Room (outline and settings panel, Room look, Publish, Desktop and Phone Preview); Room Settings and the Room Guide on the Room Configuration tab; the participant's Name set again on each save.
- `references/troubleshooting.md`: the new and reworded messages, each beside the one it replaces.

### Changed

- `references/fields.md`, `SKILL.md`: notes say what each field does instead of quoting help text, because every field gets new Help Text in the next package version.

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
