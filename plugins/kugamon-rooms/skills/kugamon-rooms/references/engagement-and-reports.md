# Engagement and Reports

Reference for the `kugamon-rooms` skill. Kugamon Rooms records what visitors do in a Room as **Room Activities** and totals them on each **Room Participant**. This file says what is recorded, how to read it, and which reports come with the package. Queries: `queries.md`, Engagement and Participants and Contacts.

## What is recorded

One Room Activity per visitor action, numbered `RA-0000000000`, on the Room and the participant, and on the Section and Item when the action concerned one.

| Type | Saved when | Title, as saved | Description |
|---|---|---|---|
| `Visit` | The visitor signs in (by email link or passcode) | `<name> (<email>) has signed in the Room` | The visitor's browser (User-Agent) |
| `Visit` | The visitor comes back to a Room they are already signed in to | `<name> (<email>) has visited the Room` | The visitor's browser (User-Agent) |
| `Navigate` | The visitor picks a Section in the Room's menu | `<name> (<email>) has navigated to Room Section "<section>"` | |
| `View` | The visitor opens a file preview, a link or button, or a step's or milestone's content | `<name> (<email>) has viewed "<title>"` | |
| `Download` | The visitor clicks a Download button | `<name> (<email>) has downloaded "<title>"` | |
| `Share` | The visitor, or the rep from Manage Room's Preview, shares the Room by email | `<name> (<email>) has shared the Room` | The invitees and the invitation text, including the Room's link: private (SKILL.md, rule 1) |
| `Profile Update` | The visitor saves their profile | `<first> <last> (<email>) has made Profile changes` | "The following change(s) were made:", then each Previous and New value |
| `Sign Out` | The visitor clicks Sign Out | `<name> (<email>) has signed out of the Room` | |
| `Step Update` (from the next package version) | The visitor ticks off a step whose Owned By is Buyer or Both, or puts it back | `<name> (<email>) has completed "<title>"` / `<name> (<email>) has reopened "<title>"` | |
| `File Submission` (from the next package version) | The visitor submits a file for review, or removes one they submitted | `<name> (<email>) has submitted "<file name>" for review` / `<name> (<email>) has removed "<file name>"` | |

- **Nothing is recorded in Manage Room.** Edit and Preview don't save activities, so a rep checking their Room leaves no trace, except a Share from Preview.
- **Chat messages aren't activities** (from the next package version). They are Room Messages, and add nothing to the counts below (SKILL.md, Chat).
- **Titles are saved text.** A Section or Item renamed later keeps its old name in the titles already saved. **Room Item Title** (`kuga_room__RoomItemTitle__c`) is a formula that reads the Item's current title.
- **Deleting a Section or Item keeps its activities.** Their Room Section and Room Item lookups are cleared; the activities stay on the Room and the participant.
- **Activities go only when their Room or participant is deleted.** Deleting a Contact deletes its participants, and with them their activities (SKILL.md, Workflow 8). Expiring or archiving a Room keeps everything.

## Who the participants are

A participant's **Type** tells you who it is:

| Type | Who |
|---|---|
| `Contact` | A Contact Participant, matched to a Contact or created as a new Contact on the Room's Account |
| `Portal / Community User` | A User with a Contact, such as a partner or customer community user |
| `Internal User` | Someone whose email matched an active User in the org: usually the rep or a colleague opening the Room's link to test it, or the rep after sharing from Preview |

For buyer engagement, filter on `kuga_room__Type__c = 'Contact'` (add `Portal / Community User` when the org invites community users). Leave Internal User participants out of engagement summaries unless the user asks for them.

## Counts and dates on each participant

| Field | Is | Read it as |
|---|---|---|
| Visit Count | Count of `Visit` activities | Sign-ins plus return visits. A high count can be one person coming back often |
| View Count | Count of `View` activities | Files, links, buttons, steps and milestones opened |
| Download Count | Count of `Download` activities | Download button clicks only |
| First Visited Date | Earliest Visit's Created Date | When the person first came in |
| Last Visited Date | Latest Visit's Created Date | The best single sign of current interest |

These are roll-up summaries: read-only, and always in step with the activities. The Room carries **Room Section Count**.

## Reading engagement

| Question | Start with | Then |
|---|---|---|
| Is the Contact Participant looking at the Room? | Participants of Type `Contact`, by Last Visited Date | Visit Count and View Count for depth |
| What did they look at? | `View` and `Download` activities by Item | Room Item Title for current names |
| Which Sections draw attention? | `Navigate` activities by Section | Compare with the Room's Section order |
| Who else has the link? | `Share` activities and new participants | Participants created since the last Share |
| Which open opportunities have gone quiet? | Latest Last Visited Date per Room on open Opportunities | The Room's owner and Opportunity stage |
| Is the Contact Participant doing their steps? (from the next package version) | `Step Update` activities by Item | The step's Status now: a rep may have changed it since |
| Is a Contact Participant waiting for an answer? (from the next package version) | The Room's latest Room Message (`queries.md`, Chat) | A participant Type other than `Internal User` means a Contact Participant wrote last |
| Is a submitted file waiting for the team? (from the next package version) | Submitted Files with Status `Submitted` (`queries.md`, Submitted Files) | Who sent it, for which step or Section, and since when |
| Did a Contact Participant update their details? | `Profile Update` activities | The Description lists the changes |

When summarizing for a user:

- Group by person, then by Section or Item, newest first. Give counts and dates, not raw activity lists, unless asked.
- Name people from the participant, not from the activity title: titles keep the name and email as they were when saved.
- Leave out Keys, Passcodes, Room URLs and Share descriptions (SKILL.md, rule 1). Treat visitors' names, emails, IP addresses and browsers as personal data: use them for the user's question, don't copy them into notes or documents the user didn't ask for.
- Say when engagement includes Internal User participants, or leave them out.

## Notifications to the Room's owner

Kugamon Rooms tells the Room's owner about Contact Participants through the custom notification type **Room Activity Notification** (the bell on desktop, and the Salesforce mobile app). Clicking one opens the Room. Notifications aren't records: they can't be read with SOQL, and the Room Activities above are what to count. A notification goes only to the Room's current owner. A Contact Participant alert is never sent about the owner's own actions, and a failure to send one never stops the Contact Participant's action.

| When | Title | How often |
|---|---|---|
| A visitor signs in to the Room for the first time | `<name> has signed in Room Number <Room Number>` | Once per participant. This includes a Contact added in Create Room who signs in for the first time |
| A Contact Participant comes back: signs in again, or opens the Room while still signed in on that browser | `<name> came back to Room <Room Number>` | Only when that participant has no other Visit in the 12 hours before it |
| A Contact Participant opens or downloads an Item: a file, a link or a video | `<name> opened "<Item title>" in Room <Room Number>` | The first View or Download of that Item by that participant |
| A Contact Participant shares the Room | `<name> shared Room <Room Number>` | Every share; the body says with how many people |
| A Contact Participant completes or reopens a step (from the next package version) | `<name> completed "<Step title>" in Room <Room Number>` / `<name> reopened "<Step title>" in Room <Room Number>` | Every time |
| A Contact Participant writes in the chat (from the next package version) | `<name> wrote in Room <Room Number>` | Once per Contact Participant in 30 minutes, until the owner has read the chat |
| A Contact Participant submits a file (from the next package version) | `<name> submitted a file for review in Room <Room Number>` | Every file. The owner also gets an email (SKILL.md, Emails) |

In the newest package version the owner is also notified when a Room stops accepting Passcodes for 15 minutes after too many wrong ones: `Passcode paused for 15 minutes on Room <Room Number>`.

The body of each adds the visitor's email and, when the Room has an Account, ` for <Account>`. A first sign-in is always "has signed in", never "came back".

**Turning them off.** **Buyer alerts** in Room Settings (Room Configuration tab, on by default, for the whole org) turns off the Contact Participant alerts; the first-sign-in notification and the Passcode pause notification stay, and so does the email about a submitted file.

**Where they appear.** Where notifications appear, for everyone, is set in Setup › Notification Delivery Settings for Room Activity Notification.

## Reports

The package installs the report folder **Kugamon Rooms Reports**, shared with all internal users, with 11 reports:

| Report | Groups |
|---|---|
| Last Visited Date by Room Participants | Participants by the day of their last visit |
| Room Activities Count by Participant | Activities by day and participant |
| Room Activities Count by Room Item | Activities by Room and Item |
| Room Activities by Room Section by Time | A Section's activities by type, under the day the Section was created (not the day of each activity) |
| Room Activity Types by Participant (donut) | Activities by type and participant |
| Room Activity Types by Participant (stacked) | Activities by participant and type |
| Room Activity Types by Time | Activities by day and type |
| Room Items by Room Activity Type | Item activities by Item, type and participant |
| Room Items by Room Participants | Item activities by Item and participant |
| Room Participants by Room Items | An Item's activities by participant |
| Room Sections by Room Participants | A Section's activities by participant and type |

Two of them share the label "Room Activity Types by Participant"; their API names end in `_Donut` and `_Stacked`.

Six custom report types come with them for building your own: Room Items with Room Activities; Room Sections with Room Activities; Room Sections with Room Items and Room Activities; Rooms with Room Items and Room Activities; Rooms with Room Participants and Room Activities; Rooms with Room Sections and Room Items.

## Charts on record pages

| Record page | Charts |
|---|---|
| Room | Room Activity Types by Time; Room Activity Types by Participant (stacked); Room Activities Count by Room Item; Room Activities Count by Participant; Last Visited Date by Room Participants |
| Room Section | Room Activities by Room Section by Time; Room Sections by Room Participants |
| Room Item | Room Items by Room Activity Type; Room Participants by Room Items |
| Room Participant | Room Activity Types by Participant (donut); Room Activity Types by Time |

Point users to these charts for a quick look, and to the reports when they want to filter, export or schedule.
