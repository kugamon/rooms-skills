# Object Model

Reference for the `kugamon-rooms` skill. Package versions are listed only in SKILL.md (Package Detection → Package versions). All API names carry the `kuga_room__` prefix.

## Objects

| Object (API name) | Label | Record name | Sharing | Description (from the package) |
|---|---|---|---|---|
| `kuga_room__Room__c` | Room | Auto-number `RM-{0000000}` ("Room Number") | Own sharing settings; has an owner | "Kugamon - Main object for Room details. Contains key data points such as Room Name, Link, and Status." |
| `kuga_room__RoomSection__c` | Room Section | Text ("Section Name", 80) | Controlled by the Room | "Kugamon - Related object to Room to store the main structure of the Room Layout. Contains Background Color and Navigation Menu Inclusion." |
| `kuga_room__RoomItem__c` | Room Item | Auto-number `RI-{0000000}` ("Room Item Number") | Controlled by the Room | "Kugamon - Related object to Room Section to store the individual components of the Room Layout." |
| `kuga_room__RoomParticipant__c` | Room Participant | Text ("Room Participant Name", 80) | Controlled by the Room | "Kugamon - Related object to Room to capture Internal User and Contact visitors to the Room" |
| `kuga_room__RoomActivity__c` | Room Activity | Auto-number `RA-{0000000000}` ("Room Activity Number") | Controlled by the Room | "Kugamon - Related object to Room to capture Room visits, downloads, and other behaviors from External Visitors" |
| `kuga_room__RoomMessage__c` (from the next package version) | Room Message | Auto-number `{000000000}` ("Room Message Sequence") | Controlled by the Room | "Kugamon - Related object to Room Participant to capture the messages the participant writes in the Room's chat" |

**Submitted File** (`kuga_room__RoomSubmittedFile__c`, from the next package version): auto-number `{000000000}` ("Submitted File Sequence"), controlled by the Room, "Kugamon - Related object to Room Participant to capture the files the participant submits for review and what the team decided".

**Settings.** `kuga_room__RoomSetting__c` (Room Settings) is a protected hierarchy custom setting holding the org's defaults: Site URL, Organization Logo URL, Organization Website URL, Banner Image URL, Theme Color (default `#404965`; `#D9373A` in a new org from the next package version), Background Color (default `#F4F6F9`) and Privacy Policy URL. Only the org-wide values are used. In a customer org it is changed only on the Room Configuration tab, not through the API.

**On Account.** One field: Account Logo URL (`kuga_room__AccountLogoURL__c`), "Default Account Logo to support Room functionality." A new Room on the Account takes it as the Room's Account Logo URL.

**Section types** are the global value set `RoomSectionCategory`: `Buttons`, `Catalog`, `Single`, `Steps`, `Table`, `Text`, `Timeline`, `Welcome`.

## How they relate

```
Account ◄────────┐                    ┌────────► Opportunity
   (lookup, delete restricted)    (lookup, delete restricted)
                 └──── Room (RM-) ────┘
                          │
       ┌──────────────────┼───────────────────────────┐
       ▼ master-detail    ▼ master-detail             ▼ master-detail
  Room Section       Room Participant ──master-detail──► Room Activity (RA-)
       │                  ├─► Contact (lookup)            │ lookups to Room Section
       ▼ master-detail    └─► User (lookup)               │ and Room Item
  Room Item (RI-)
```

| Child | Field to the parent | Kind | Relationship name (for subqueries from the parent) |
|---|---|---|---|
| Room → Account | `kuga_room__Account__c` | Lookup, delete restricted | `kuga_room__Rooms__r` (from Account) |
| Room → Opportunity | `kuga_room__Opportunity__c` | Lookup, delete restricted | `kuga_room__Rooms__r` (from Opportunity) |
| Room Section → Room | `kuga_room__Room__c` | Master-detail, reparentable | `kuga_room__Room_Sections__r` |
| Room Item → Room Section | `kuga_room__RoomSection__c` | Master-detail, not reparentable | `kuga_room__Room_Items__r` |
| Room Participant → Room | `kuga_room__Room__c` | Master-detail | `kuga_room__Room_Participants__r` |
| Room Participant → Contact | `kuga_room__Contact__c` | Lookup | `kuga_room__Room_Participants__r` (from Contact) |
| Room Participant → User | `kuga_room__User__c` | Lookup | `kuga_room__Room_Participants__r` (from User) |
| Room Activity → Room | `kuga_room__Room__c` | Master-detail (primary) | `kuga_room__RoomActivities__r` |
| Room Activity → Room Participant | `kuga_room__RoomParticipant__c` | Master-detail (secondary) | `kuga_room__RoomActivities__r` |
| Room Activity → Room Section | `kuga_room__RoomSection__c` | Lookup, cleared on delete | `kuga_room__Room_Activities__r` |
| Room Activity → Room Item | `kuga_room__RoomItem__c` | Lookup, cleared on delete | `kuga_room__Room_Activities__r` |
| Room Message → Room Participant (from the next package version) | `kuga_room__RoomParticipant__c` | Master-detail | `kuga_room__RoomMessages__r` |
| Room Participant → Room Message, Last Read Message (from the next package version) | `kuga_room__LastReadMessage__c` | Lookup, cleared on delete | `kuga_room__RoomParticipants__r` |
| Submitted File → Room Participant (from the next package version) | `kuga_room__RoomParticipant__c` | Master-detail, not reparentable | `kuga_room__RoomSubmittedFiles__r` |
| Submitted File → Room Item, Room Section (from the next package version) | `kuga_room__RoomItem__c`, `kuga_room__RoomSection__c` | Lookups, cleared on delete | `kuga_room__RoomSubmittedFiles__r` |
| Submitted File → User, Reviewed By (from the next package version) | `kuga_room__ReviewedBy__c` | Lookup, cleared on delete | `kuga_room__ReviewedRoomSubmittedFiles__r` (from User) |

A file Item's public link is a standard `ContentDistribution` whose `RelatedRecordId` is the Room Item.

## What deleting a record does

| You delete | What happens |
|---|---|
| A Room | Its Sections, Items, Participants and Activities (and Room Messages and Submitted Files) are deleted with it. Submitted files themselves stay in Salesforce Files |
| A Room Section | Its Items are deleted with it. Activities that pointed at it or its Items stay on the Room, with that link cleared. Later Sections move up by one |
| A Room Item | Its file's public link (Content Delivery) is deleted with it. Activities that pointed at it stay, with that link cleared. Later Items in the Section move up by one |
| A Room Participant | Its Activities are deleted with it, and from the next package version its Room Messages and Submitted Files. Submitted files themselves stay in Salesforce Files |
| A Contact | Kugamon Rooms deletes the Contact's Room Participants first, and with them their Activities, in every Room |
| An Account or Opportunity | Refused while Rooms point to it. Delete the Rooms or move them to another record first |
| A User | Users are deactivated rather than deleted, so their participants stay |
