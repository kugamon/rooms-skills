# Section Types

Reference for the `kugamon-rooms` skill (SKILL.md, Sections and Items; Workflows 2, 4 and 5). Package versions are listed only in SKILL.md (Package Detection → Package versions): an org may lack the `Timeline` or `Steps` value.

A Section's Type (`kuga_room__Type__c`) decides how it is drawn and which Items it holds. Manage Room's Add Section menu offers Welcome, Timeline, Steps, YouTube, Link, File, Catalog, Buttons, Table and Text; YouTube, Link and File are all saved as type `Single`.

## Rules for every type

- **Section**: `kuga_room__Room__c`, `Name` (the heading, up to 80 characters), `kuga_room__Type__c` and `kuga_room__SortOrder__c` are required. Optional: `kuga_room__NamePosition__c` (`Left` by default), `kuga_room__BackgroundColor__c`, `kuga_room__AddtoNavigationMenu__c` (checked by default), `kuga_room__Hide__c`.
- **Item**: `kuga_room__RoomSection__c` and `kuga_room__SortOrder__c` are required. An Item can't be moved to another Section after it is saved.
- **Welcome, Text and Single hold one Item.** Give that Item the Section's Name as its Title, as Manage Room does when no title is entered: activity titles use it.
- **Sort Order** numbers from 1 within the Room (Sections) and within the Section (Items).
- **What Manage Room refuses to save,** don't save through the API either: a Welcome or Text Section without text, a File without a file, a Link or YouTube without a URL.
- After saving, read the Room's Sections and Items back (`queries.md`, Building) and ask the user to check the Preview tab in Manage Room.
- **Background Color**: a color too dark for the text shows on the Room page as a lighter shade of it; the saved value doesn't change.

## Welcome

The Room's greeting: the welcome text beside a card for the Room's owner (name, title, phone and email, from the owner's User record).

| Record | Fields |
|---|---|
| Section | Type `Welcome` |
| One Item | Description (rich text, up to 5,000 characters); Title = the Section's Name |

To change the contact details on the card, change the owner's User record or the Room's owner.

**Merge fields** (Welcome and Text). Tags in the Description are filled in on the Room page:

| Tag | The Contact Participant sees |
|---|---|
| `{Contact Participant first name}` | The first name the Contact Participant signed in with. Without one the tag is left out, so "Hi {Contact Participant first name}," reads "Hi," `{Buyer first name}`, the tag before the newest package version, keeps working |
| `{Account}` | The Room's Account name (blank without an Account) |
| `{Room name}` | The Room's name |
| `{Room owner}` | The Room owner's full name |

Capitals don't matter, but keep a tag in one piece: a tag split by formatting (part of it bold, for example) shows as written. Manage Room shows `{Contact Participant first name}` as written and fills in the others. In an org on an earlier package version, tags show as typed.

```json
{ "kuga_room__Room__c": "<Room Id>", "Name": "Welcome", "kuga_room__Type__c": "Welcome", "kuga_room__SortOrder__c": 1 }
{ "kuga_room__RoomSection__c": "<Section Id>", "kuga_room__SortOrder__c": 1, "kuga_room__Title__c": "Welcome",
  "kuga_room__Description__c": "<p>Thank you for meeting with us. Everything for your evaluation is in this Room.</p>" }
```

## Text

Free rich text.

| Record | Fields |
|---|---|
| Section | Type `Text` |
| One Item | Description (rich text, up to 5,000 characters); Title = the Section's Name |

## Single: YouTube, Link and File

One video, web page, booking page or document, full width.

| Builder menu name | The one Item has | The Contact Participant sees |
|---|---|---|
| YouTube | Item URL containing "yout" (for example a `youtube.com` or `youtu.be` link; a `youtube.com/watch`, Shorts or `youtu.be` link plays with or without a start time or playlist after it) | An embedded YouTube player |
| Link | Item URL (a Calendly URL shows the booking page) | The page inside a frame. A site that doesn't allow framing shows an empty box: use Buttons or Catalog for it |
| File | Content Document ID, and no Item URL; Downloadable as wanted | A preview of the file (under 25 MB, common document and image types), with Download when Downloadable |

The Section's Type is `Single` in all three; the Item's URL decides what is shown (Item URL Type: `YouTube`, `Calendly` or `Link`; no URL means a file). Title = the Section's Name.

```json
{ "kuga_room__Room__c": "<Room Id>", "Name": "Proposal", "kuga_room__Type__c": "Single", "kuga_room__SortOrder__c": 2 }
{ "kuga_room__RoomSection__c": "<Section Id>", "kuga_room__SortOrder__c": 1, "kuga_room__Title__c": "Proposal",
  "kuga_room__ContentDocumentID__c": "<ContentDocument Id>", "kuga_room__Downloadable__c": false }
```

## Catalog

Several resources as tiles.

| Record | Fields |
|---|---|
| Section | Type `Catalog` |
| Items | Each: Title, and either an Item URL (YouTube or web link) or a Content Document ID (a file); Downloadable for files; Hide |

Links open in a new window. Files open in a preview, with Download when Downloadable.

## Buttons

A row of buttons, each opening a link in a new window. Good for meeting links and sites that can't be framed.

| Record | Fields |
|---|---|
| Section | Type `Buttons` |
| Items | Each: Title (the button's label) and Item URL; Hide |

```json
{ "kuga_room__RoomSection__c": "<Section Id>", "kuga_room__SortOrder__c": 1,
  "kuga_room__Title__c": "Book a meeting", "kuga_room__ItemURL__c": "https://calendly.com/<your-link>" }
```

## Table

A list of files with their type, preview, and Download for Downloadable Items.

| Record | Fields |
|---|---|
| Section | Type `Table` |
| Items | Each: Title and Content Document ID; Downloadable; Hide |

In the newest package version **Let Contact Participants Submit Files** on the Section puts a **Submit a File** button under the list (SKILL.md, Submitted Files). A submitted file isn't added to the list.

## Steps (mutual action plan)

The steps both sides agree to, each with its status and date.

| Record | Fields |
|---|---|
| Section | Type `Steps` |
| Items | One per step: Title, Description, Date (date and time), Status (`Not Started`, `In Progress`, `Completed`); optionally a Content Document ID (with Downloadable) or an Item URL for that step; Hide. Also Stage (text, 80) and Owned By (`Seller`, `Buyer`, `Both`) |

A step whose Date has passed and isn't Completed is marked past due. Contact Participants see the status but can't change it, except that in the newest package version they can tick off some steps (below).

With the rebuilt Room page (SKILL.md, Package versions):

- **Stage** groups the steps under a heading for each stage; a heading shows above a step whose Stage differs from the step before it, so keep a stage's steps together in Sort Order. **Owned By** shows on the step as a company name: the organization's name for `Seller`, the Room's Account (or "Your team") for `Buyer`, "Both teams" for `Both`.
- Contact Participants see the status as Not started, In progress or Done; a past-due step shows "late" after its date.
- **Contact Participants tick off their own steps** (newest package version). A step whose Owned By is `Buyer` or `Both` has a round check box beside its title. Anyone signed in to the Room can tick it: the step becomes Completed, and the plan's progress and next step follow. A second click puts it back to Not Started, or to In Progress if that is what the Contact Participant saw before ticking. A step marked `Seller`, or with no Owned By, has no check box: a small dot shows there instead, blue while the step is In Progress, and a green check once it is Completed. In Manage Room's Preview the boxes show but don't save.
- **A step that needs a file from them** (newest package version). Check **Ask for a File** on a step whose Owned By is `Buyer` or `Both`: a **Submit a File** button takes the place of the check box, a submitted file moves the step to In Progress, and it is Completed when the rep's team accepts the file (SKILL.md, Submitted Files).
- The Section's heading shows the plan's progress as a percentage and a bar: a Completed step counts as one, In Progress as half. The first Steps Section Contact Participants can see also gives the top of the Room the plan's progress and the next step.
- In Manage Room, a new step starts Not Started, and the first step in a Section starts In Progress. Through the API, set Status yourself.
- **Days After Publish** (0 to 365) sets the Date for you: the Room's Published Date plus that many days. Until the Room is first Published the Date is blank. Use it in templates (SKILL.md, Workflow 5).
- Leave out Stage, Owned By, Days After Publish and Ask for a File in an org on an earlier package version: the fields don't exist there and the save fails.

```json
{ "kuga_room__RoomSection__c": "<Section Id>", "kuga_room__SortOrder__c": 3,
  "kuga_room__Title__c": "Security review", "kuga_room__Description__c": "<p>Your IT team reviews our security pack.</p>",
  "kuga_room__Date__c": "2027-01-15T17:00:00.000Z", "kuga_room__Status__c": "Not Started" }
```

A template's step, dated 10 days after the Room's first Publish:

```json
{ "kuga_room__RoomSection__c": "<Section Id>", "kuga_room__SortOrder__c": 4,
  "kuga_room__Title__c": "Kickoff call", "kuga_room__DaysAfterPublish__c": 10, "kuga_room__Status__c": "Not Started" }
```

## Timeline

A sale's or project's milestones on a dated timeline.

| Record | Fields |
|---|---|
| Section | Type `Timeline` |
| Items | One per milestone: Title, Description, Date (date and time), Status; Hide |

Keep the statuses in the pattern Manage Room uses: milestones before the current one `Completed`, the current one `In Progress`, later ones `Not Started`. A milestone whose Date has passed and isn't Completed is marked past due. Contact Participants see each milestone as Done, Current or Not started, and in Manage Room a milestone's settings have **Make this the current milestone** (and **Mark complete** once the last one is current). Days After Publish works on milestones as on steps.

## Copying a Section

Manage Room's **Clone** on a Section creates "\<name> Clone" (cut to 80 characters) at the same position, with copies of its Items. Through the API, insert the new Section and copy each Item's fields yourself (SKILL.md, Workflow 5).
