# Troubleshooting

Reference for the `kugamon-rooms` skill: symptom, likely cause and fix, with the exact messages Kugamon Rooms shows. Look the symptom up here, check the record with `queries.md`, and fix through the record (SKILL.md, Writing Rooms Records Through the API). Keep the Key, Passcode and Room URL private while you work (SKILL.md, rule 1).

## The Room's link

| Symptom | Likely cause | Fix |
|---|---|---|
| Room URL shows `Link Not Available` | The Room isn't Published, or is Archived | Set Status to `Published` when the Room is ready (SKILL.md, Workflow 3) |
| Room URL shows `Link Expired` | The Expiration Date is past | Clear the date, or set a later one |
| Room URL shows `Link Not Configured. Add Site URL to Room Settings.` | Room Settings has no Site URL | An admin sets it on the Room Configuration tab, step 1 |
| The buyer sees "This Room Link is Invalid. Please Request a New Room Link." | The link was cut when it was pasted, or it isn't the Room's current link | Copy the Room URL from the Room record again and send it whole |
| The buyer sees "This Room has Expired. Please contact Room Owner." | The Expiration Date is past | Clear or move the date if the Room should stay open |
| The page says "Failed to load room lightning component." | The Site guest user lacks the **Kugamon Rooms Site Guest User** permission set, or the Site doesn't include the `kuga_room__Site` page | An admin checks the Site and the guest user (SKILL.md, Setup and Room Configuration) |

## Signing in

| Symptom | Likely cause | Fix |
|---|---|---|
| The sign-in email ("Your Room Entry Link") doesn't arrive | Email deliverability is off or limited, spam filtering, the org's daily email limit, or the Site guest user's email setup | An admin checks Setup → Deliverability, the email logs, and the guest user's email address (Setup and Room Configuration, item 3). Ask the visitor to check spam |
| "Sign In link expired. Please try again." | The link is more than 15 minutes old | The visitor opens the Room's link again and signs in for a new email |
| "An error occurred during Registration. Please try again." | The sign-in couldn't create or find the visitor's participant | Try again; if it repeats, an admin sets a debug log on the Site guest user and retries |
| The visitor can't get past the sign-in form and no message shows | A server error stopped the sign-in | An admin sets a debug log on the Site guest user and retries |
| "Invalid Passcode." | The passcode typed doesn't match the Room's | Give the visitor the current passcode (only to the user who asks: rule 1) |
| A Profile panel says "Profile updates disabled for Internal Users. Please update your Personal Information in Salesforce or contact your Administrator." | The visitor is signed in as an internal User | Expected: internal users change their details in Salesforce |

## Building in Manage Room

| Symptom | Likely cause | Fix |
|---|---|---|
| "Failed to load roomBuilder lightning component." | The user lacks **Kugamon Rooms User**, or the browser blocked the page's scripts | Assign the permission set; reload |
| Manage Room says "You are in Edit Mode. Click an Item to Configure." | The Edit tab is open | Expected |
| "Sharing is available when Room Status is Published." | Share was clicked in Preview on a Room that isn't Published | Publish the Room first (Workflow 3) |
| "Sharing is disabled in Edit mode but allowed in Preview mode." | Share was clicked in Edit | Switch to Preview |
| "Unable to Upload File. No File Storage Available." | The org's file storage is full | Free storage, or link an existing file |
| `Error updating Content Distribution for Room Item "<title>"` | The file's public link couldn't be created or updated | Save the Item again, then check its public link (`queries.md`, Files) |
| Steps or Timeline is missing from Add Section after an upgrade | The org's Section Type picklist lacks the value | An admin deploys the announcement on Room Configuration (see Setup below) |
| A Link Section shows an empty box | The linked site doesn't allow being shown inside other pages | Use a Buttons or Catalog Section, which open the link in a new window |
| Sections or Items out of order after a script or data load | Only the first Sort Order change in a transaction moves the neighbours | Renumber Sort Order and read it back; save one Section or Item per call (SKILL.md, Workflow 2) |
| The Account keeps changing back | The Room has an Opportunity, and the Account follows it | Change the Opportunity, or clear it |
| A branding field won't stay blank | Blank branding fields are refilled from Room Settings on every save | Expected |
| "Hexadecimal Color code must satisfy the following conditions: …" | Theme Color or Background Color isn't `#` plus 3 or 6 hex digits | Correct the color, such as `#404965` |
| "User or Contact is Required." | A Room Participant was saved without a User or Contact | Don't create participants by hand (rule 3) |

Manage Room confirms each change with a message such as `Section "<name>" has been created.`, `Room Item "<title>" has been moved up.` or "Room Item status has been updated." A message that starts with "Error" means part of the change failed: read the record back before trying again.

## Participants, activity and data

| Symptom | Likely cause | Fix |
|---|---|---|
| Unknown Contacts appear on an Account | Visitors signed in with email addresses that weren't in Salesforce, so Kugamon Rooms created Contacts (Description "Contact created from viewing the Room…") | Expected. Review them; check Room history before deleting or merging (Workflow 8) |
| A Room's history is gone | A Contact was deleted (its participants and activities go with it), or the Room was deleted | An admin can look for the deleted records in the Recycle Bin. Next time, check first (Workflow 8) |
| A participant's counts look high | Every sign-in and every return visit is a Visit | Expected. Use Last Visited Date for current interest (`engagement-and-reports.md`) |
| A colleague appears as a participant | The email used to sign in belongs to an active User in the org | Expected when a colleague checks the Room. Leave Internal User participants out of buyer engagement |
| An activity names an old Section or Item title | Titles are saved text | Read Room Item Title, or the Section's current Name |
| An Account or Opportunity can't be deleted | It has Rooms | Delete the Rooms, or move them to another Account or Opportunity |

## Setup and Room Configuration

| Symptom | Likely cause | Fix |
|---|---|---|
| Step 2 on Room Configuration never shows as done | No organization-wide email address that is verified, allowed for All Profiles, and has Purpose "Default No-Reply Address" | Add and verify one (check with `queries.md`, Setup and package) |
| New Rooms show the Kugamon logo and banner | Room Settings still has the package defaults | Room Configuration, steps 3 and 5 |
| "Release Update(s) required. Click Announcements to view latest updates." | The Section Type picklist lacks Timeline or Steps after an upgrade | Open Announcements and deploy each update; "Post Install deployment has started successfully." confirms the request |
| "Error deploying Room Configuration" | The update couldn't be deployed | Check the admin has **Kugamon Rooms Admin**, then look at the debug log |
| "Error saving Room Configuration" or "Error loading Room Configuration" | The settings couldn't be saved or read | Check the admin has **Kugamon Rooms Admin**; try again |
| "Room Configuration saved successfully." | A step was saved | Expected |
| Reps can't open Manage Room | Missing **Kugamon Rooms User** | Assign it |
| An admin can't see the Room Configuration tab | Missing **Kugamon Rooms Admin** | Assign it |
