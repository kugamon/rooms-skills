# Troubleshooting

Reference for the `kugamon-rooms` skill: symptom, likely cause and fix, with the exact messages Kugamon Rooms shows. Look the symptom up here, check the record with `queries.md`, and fix through the record (SKILL.md, Writing Rooms Records Through the API). Keep the Key, Passcode and Room URL private while you work (SKILL.md, rule 1).

Rows describe the current package version. Where a message or place reads differently in an earlier package version (SKILL.md, Package versions), the row gives the earlier one too.

## The Room's link

| Symptom | Likely cause | Fix |
|---|---|---|
| Room URL shows `Link Not Available` | The Room isn't Published, or is Archived | Set Status to `Published` when the Room is ready (SKILL.md, Workflow 3) |
| Room URL shows `Link Expired` | The Expiration Date is past | Clear the date, or set a later one |
| Room URL shows `Link Not Configured. Add Site URL to Room Settings.` | Room Settings has no Site URL | An admin sets it on the Room Configuration tab, step 1 |
| The Contact Participant sees "This Room link is invalid. Please request a new Room link." (earlier package versions: "This Room Link is Invalid. Please Request a New Room Link.") | The link was cut when it was pasted, or it isn't the Room's current link | Copy the Room URL from the Room record again and send it whole |
| The Contact Participant sees "This Room has expired. Please contact the Room owner." (earlier package versions: "This Room has Expired. Please contact Room Owner.") | The Expiration Date is past | Clear or move the date if the Room should stay open |
| The Contact Participant sees "This Room is not available. Please contact the Room owner." | The Room isn't Published: it is a Draft or Archived | Publish it in Manage Room, or set Status to `Published` (SKILL.md, Workflow 3) |
| The page says "Failed to load … lightning component." | The Site guest user lacks the **Kugamon Rooms Site Guest User** permission set, or the Site doesn't include the `kuga_room__Site` page | An admin checks the Site and the guest user (SKILL.md, Setup and Room Configuration) |

## Signing in

| Symptom | Likely cause | Fix |
|---|---|---|
| The sign-in email ("Your sign-in link for" and the Room's name; earlier package versions: "Your Room Entry Link") doesn't arrive | Email deliverability is off or limited, spam filtering, the org's daily email limit, or the Site guest user's email setup | An admin checks Setup → Deliverability, the email logs, and the guest user's email address (Setup and Room Configuration, item 3). Ask the visitor to check spam |
| A Room invitation or profile email shows the organization's name or no-reply address as the sender | These emails come from the org's no-reply address, like the sign-in email | Expected. The sharer's name is in the subject and the heading, and replies go to the sharer (profile emails: to the Room's owner) |
| "Sign In link expired. Please try again." (earlier package versions) | The link is more than 15 minutes old | The visitor opens the Room's link again and signs in for a new email |
| "This sign-in link has expired or has already been used. Please sign in again." | The emailed link is more than 15 minutes old, or was used already: it works once | The visitor signs in again for a new link |
| The Room says "Welcome back" and waits | The visitor opened the emailed link; it signs them in only when they click **Continue** | Click Continue. They then stay signed in on that browser for 10 days |
| "Your sign-in has ended. Please sign in to the Room again." | The visitor's sign-in on this browser is no longer valid, for example after 10 days | Sign in again |
| "An error occurred during Registration. Please try again." (earlier package versions) | The sign-in couldn't create or find the visitor's participant | Try again; if it repeats, an admin sets a debug log on the Site guest user and retries |
| The visitor can't get past the sign-in form and no message shows | A server error stopped the sign-in | An admin sets a debug log on the Site guest user and retries |
| "Invalid Passcode." | The passcode typed doesn't match the Room's. It shows under the Passcode field, and no sign-in email is sent until the passcode is right | Give the visitor the current passcode (only to the user who asks: rule 1) |
| "Please try again in 15 minutes. Too many wrong Passcodes were entered for this Room." (two newest package versions) | Too many wrong Passcodes were entered for the Room in a short time. Its owner got a notification | Wait 15 minutes, or save a new Passcode on the Room and send it to the Contact Participants |
| "Remove some emails and share again. A Room can be shared with up to 10 people at a time." (two newest package versions) | A Contact Participant entered more than 10 emails | Share with 10 people, then share again |
| "Please try again in an hour. Too many changes were made in a short time." (two newest package versions) | A Contact Participant shared the Room or saved their profile many times within an hour (in the newest package version, also changed many steps) | Wait an hour |
| A Contact Participant sees a small dot or check, not a round check box, on a step (newest package version) | The step's Owned By is Our Team or blank | Set Owned By to Contact Participant or Both on the step |
| `Please check the status and try again. "<title>" was changed after you opened the Room.` (newest package version) | Someone else changed the step while the Contact Participant had the Room open. The page now shows the current status | Look at the status, then click again if it still needs to change |
| "Please reload the Room to see the latest plan. This Step can't be changed here any more." (newest package version) | The step was hidden, deleted or given to the rep's team while the Contact Participant had the Room open | Reload the Room |
| "Please contact Room Owner. The change to this Step could not be saved." (newest package version) | One of the org's own validation rules or automations refused the change | An admin checks the rules on Room Item and Room Activity |
| A Profile panel says "Signed in as a Salesforce user? Profile is read-only; update your details in Salesforce." (earlier package versions: "Profile updates disabled for Internal Users. Please update your Personal Information in Salesforce or contact your Administrator.") | The visitor is signed in as an internal User | Expected: internal users change their details in Salesforce |
| "Sharing is disabled for this Room." | The Room has Disable Sharing checked (the page normally hides Share then; the Room changed while it was open) | Expected. Uncheck Disable Sharing if Contact Participants should share |
| "Please sign in to the Room before sharing it." | The visitor isn't signed in on this browser | Sign in again, then share |
| "This file is not available right now." | The Room couldn't open the file's preview | Reload the Room; if it repeats, check the Item's file and its public link (`queries.md`, Files) |

## Building in Manage Room

| Symptom | Likely cause | Fix |
|---|---|---|
| Manage Room says "Failed to load … lightning component." | The user lacks **Kugamon Rooms User**, or the browser blocked the page's scripts | Assign the permission set; reload |
| Manage Room says "You are in Edit Mode. Click an Item to Configure." (earlier package versions) | The Edit tab is open | Expected |
| "Sharing is available when Room Status is Published." | Share was clicked in Preview on a Room that isn't Published | Publish the Room first (Workflow 3) |
| "Sharing is disabled in Edit mode but allowed in Preview mode." (earlier package versions; now Share, Profile and Sign out are simply off in Edit) | Share was clicked in Edit | Switch to Preview |
| "Unable to upload the file. No file storage is available." (earlier package versions: "Unable to Upload File. No File Storage Available.") | The org's file storage is full | Free storage, or link an existing file |
| `The file's public link was not tied to Item "<title>".` (earlier package versions: `Error updating Content Distribution for Room Item "<title>"`) | The file's public link couldn't be created or updated | Save the Item again, then check its public link (`queries.md`, Files) |
| "Set Status to Draft: a template must stay a Draft because Contact Participants never open it. To Publish this Room, clear Template first." | The Room has Template checked, and its Status was set to `Published` or `Archived` | Keep the template a Draft and start a new Room from it (SKILL.md, Workflow 5); to Publish this Room itself, clear Template first |
| "Check the status, then click it again if it still needs to change. This Step was changed after you opened the page." (newest package version) | A Contact Participant or a colleague changed the step while Manage Room was open. The page now shows the current status | Click the status again only if it's still wrong |
| Publish isn't in Manage Room's bar | The Room is already Published, or it is a template | Expected. A Published Room's changes show to Contact Participants once saved; a template stays a Draft |
| "Days After Publish must be from 0 to 365." | Days After Publish on a step or milestone is out of range | Enter 0 to 365, or clear it and pick a Date |
| A step or milestone has no date | It has Days After Publish, and the Room hasn't been Published yet | Expected: the Date is set on the first Publish. Clear Days After Publish to pick a date yourself |
| A tag such as {Account} shows on the Room page as typed | It's misspelled, or only part of it is bold or otherwise formatted | Delete it and add it again with **Insert field**. In Manage Room, {Contact Participant first name} always shows as typed |
| A tag such as {Account} is blank for Contact Participants | The Room has no Account, or the Contact Participant signed in without a first name | Set the Room's Opportunity or Account; a missing first name is left out on purpose |
| A Section's color looks lighter on the Room page | The color is too dark for the text, so the page shows a lighter shade | Expected; the saved color doesn't change |
| A YouTube video doesn't play, or a Catalog video card shows a dark box | The video is private or removed, the address isn't a video's (a channel's, for example), the owner doesn't allow it on other sites, or the viewer's network blocks YouTube | Open the address on YouTube to check it; if its owner doesn't allow it, put the link in a Buttons Section |
| Steps or Timeline is missing from Add Section after an upgrade | The org's Section Type picklist lacks the value | An admin deploys the announcement on Room Configuration (see Setup below) |
| A Link Section shows a "refused to connect" message, with **Open in new tab** beside it (earlier package versions: an empty box) | The linked site doesn't allow being shown inside other pages | Use a Buttons or Catalog Section, which open the link in a new window |
| Sections or Items out of order after a script or data load | Only the first Sort Order change in a transaction moves the neighbours | Renumber Sort Order and read it back; save one Section or Item per call (SKILL.md, Workflow 2) |
| The Account keeps changing back | The Room has an Opportunity, and the Account follows it | Change the Opportunity, or clear it |
| A branding field won't stay blank | Blank branding fields are refilled from Room Settings on every save | Expected |
| "Hexadecimal Color code must satisfy the following conditions: …", or in Manage Room "Enter a color such as #0E7C66." | Theme Color or Background Color isn't `#` plus 3 or 6 hex digits | Correct the color, such as `#404965` |
| "User or Contact is Required." | A Room Participant was saved without a User or Contact | Don't create participants by hand (rule 3) |

Manage Room confirms each change with a message such as `Section "<name>" added.`, `Item "<title>" moved up.` or "Status updated.", and a failure says "The change was not saved.", "It was not deleted." or "It was not cloned." with the reason. In earlier package versions the confirmations read like `Section "<name>" has been created.`, `Room Item "<title>" has been moved up.` or "Room Item status has been updated.", and a message that starts with "Error" means part of the change failed: read the record back before trying again. With changes not saved in its settings panel, Manage Room asks **Discard Changes** (Keep editing or Discard) before it opens something else or closes.

## Chat

In the newest package version (SKILL.md, Chat).

| Symptom | Likely cause | Fix |
|---|---|---|
| The Contact Participant has no **Chat** in the Room | Disable Chat is checked on the Room, or Chat is off in Room Settings | Uncheck Disable Chat, or an admin turns Chat on in Room Settings |
| "Chat is turned off in Preview." | Chat was clicked in Manage Room's Preview | Expected. Read and answer in Room Chat on the Room's record page |
| **Room Chat** isn't on the Room's record | The org uses its own Room record page, or the user is in Salesforce Classic | An admin adds Room Chat to the page in Lightning App Builder. In Classic, read the Room Messages related list on each Room Participant |
| **Chat Not Enabled**, "Please contact your Administrator to enable Room Chat." | Chat is off for the org, or the Site URL is blank | An admin turns it on in Room Settings › Chat, or fills in Room Settings › Site. Earlier messages show again then |
| **Chat Not Available**, "Chat not available for Rooms with Disable Chat checked.", or the badge **Off** | Disable Chat is checked on the Room | Uncheck it |
| **Chat Not Available**, "Chat not available for Rooms with Archived status.", or the badge **Archived** ("This Room is closed. Chat is read-only.") | The Room is Archived | Publish it again to write; messages already there can be read |
| **Chat Not Available**, "Chat not available for Expired Rooms.", or the badge **Expired** ("This Room has expired. Chat is read-only.") | The Expiration Date is past | Clear or move the date |
| **Chat Not Available**, "Chat not available for Room Templates." | The Room is a template | Expected. Each Room made from it has its own chat |
| **Unable to Initialize Chat**, "Page Link not Configured. Click [Edit] & [Save] to Configure." | The Room has no Key, so it has no link | Edit the Room and save it: Kugamon Rooms makes the Key |
| A pop-up "Unable to load chat", "Unable to refresh chat information" or "Unable to send message" | The sentence under it says why; the usual ones are below | As that sentence says. A message that wasn't sent stays, with **Try again** |
| Someone's messages are gone | Their Room Participant, or its Contact, was deleted: messages go with it | Restore it from the Recycle Bin (kept for 15 days) |
| "Reload the page to see how this Room stands. Nobody can write in its chat now." | The Room was closed, or its chat turned off, while the page was open | Reload the page |
| "Ask the Room's owner or your Salesforce admin for access to this Room: you can't open its chat without it." | The Room isn't shared with the user | Share the Room with them |
| "Please contact Room Owner. Chat is turned off for this Room." | The chat was turned off while the Contact Participant had it open | Expected; turn it on if Contact Participants should write |
| "You have sent a lot of messages in the last hour. Wait a little, then send this one again. Your text is kept." | The Contact Participant sent 60 messages within an hour | Wait, then send again |
| "Shorten the message to 4,000 characters or fewer: that is the most one message holds." | The message is too long | Send it in parts |
| "Please try again. The message could not be saved." | One of the org's own validation rules or automations refused the message | An admin checks the rules on Room Message and Room Participant |
| "Please check your connection and try again. The chat could not be opened." (Contact Participant), "Please check your connection and try again. The chat could not be loaded." (rep) | The browser couldn't reach Salesforce | Try again |
| A Contact Participant got no email about a reply | They read it within two minutes; they were emailed before and haven't been back since; they have never signed in to the Room; their Contact has Email Opt Out; or the org's daily email limit was reached | Expected in the first four; Chat Email Sent on the participant shows the last one |

## Submitted Files

In the newest package version (SKILL.md, Submitted Files).

| Symptom | Likely cause | Fix |
|---|---|---|
| A Contact Participant has no **Submit a File** button | The switch is off; the step's Owned By is Our Team or blank; the step is already Completed; or the Section or step is hidden | Turn on Ask for a File on the step, or Let Contact Participants Submit Files on the Table Section; check Owned By and Status |
| "Submitting a file is turned off in Preview." | Submit a File was clicked in Manage Room's Preview | Expected |
| **Room Submissions** isn't on the Room's record | Nothing in the Room asks for a file yet and nobody has submitted one; the org uses its own Room record page; or the user is in Salesforce Classic | Turn on a switch in Manage Room. An admin adds the component in Lightning App Builder. In Classic, use the Submitted Files related list on each Room Participant |
| A step stays In Progress after a file came in | It is Completed when the rep's team accepts the file | Accept the file on the Room's record page |
| A user sees the files but no **Accept** or **Ask Again** | They can read the Room but not edit it | Give them edit access to the Room |
| "Please choose a PDF, Word, Excel or PowerPoint file, or a picture. This Room takes only those kinds of files." | Another kind of file, or its content isn't the kind its name says | Save it as one of those and submit it again |
| "Please choose a smaller file. This one is 24 MB, and a file can be up to 10 MB." (with the file's own size) | The file is over 10 MB | Make it smaller, or send it another way |
| "Please choose another file. This one is empty." | The file has no content | Choose another file |
| "Please save the file as .docx and submit it again. This Room takes only the newer kind of Word file." (or .xlsx, .pptx) | An older .doc, .xls or .ppt file | Save it as the newer kind |
| "Please save the file without macros and submit it again. This Room doesn't take files with macros." | A file with macros | Save it without macros |
| "Please check that the file opens and has no password, then submit it again. It could not be read as a Word file." (or Excel, PowerPoint) | A password, or a damaged file | Remove the password or save the file again |
| "Please submit one file at a time. More than one was dropped here." | Several files were dropped together | Submit them one by one |
| "Please try again in an hour. You have submitted 10 files, the most a person can submit in an hour." | 10 files within an hour, removed ones included | Wait |
| "Please try again. The connection was lost, so the file was not submitted." | No connection | Try again; the chosen file is kept |
| "Please reload the Room to see whether the file arrived. The connection was lost while it was being saved." | The connection dropped at the end | Reload the Room before submitting again |
| "Please reload the Room to see what is asked for now. A file can't be submitted here any more." | The switch was turned off, or the step or Section was hidden or completed, while the Room was open | Reload the Room |
| "Please contact Room Owner. The file could not be saved." | One of the org's own validation rules or automations refused it, or the org has no file storage left | An admin checks the rules on Submitted File, Room Item and files, and the org's file storage |
| "Reload the page to see how this file stands. It was reviewed or removed after you opened the page." | Someone else reviewed it, or the person removed it | Reload the page |
| "Publish the Room and check its Expiration Date, then ask again. \<first name> can't open the Room to submit another file now." | Ask Again in a Room that isn't Published or has expired | Publish it, or move the Expiration Date |
| "In Manage Room, let Contact Participants submit a file here, then ask again. \<first name> has no place to submit another file now." | Ask Again where nothing asks for a file any more | Turn the switch on again, then ask |
| The person got no email about another file | Their Contact has Email Opt Out checked, or the org's daily email limit was reached | Tell them; the note also shows in the Room |

## Creating Rooms and using templates

| Symptom | Likely cause | Fix |
|---|---|---|
| New opens Salesforce's own New Room form, not the Create Room window | The user is on a phone | Expected; use a computer, or fill in the form (only Status is required) |
| A template isn't in Create Room's list or the Use Template window | Template isn't checked on it, the user can't see that Room, or it changed after the window opened (before the newest package version, the browser can also show an old list for a short while); in the two newest package versions, also the window showing **My Templates**, which lists only templates the user owns | Check Template on the Room, ask its owner to share it, close the window and open it again (or reload the page), or pick **All Templates** |
| **Copy as Template** isn't on a Room's record | The org's package version is older than the two newest, or its Room page layout doesn't have the button: an upgrade doesn't change page layouts | After the upgrade, an admin adds the Copy as Template button to the Room page layout in Setup |
| **Copy as Template** isn't on the Room's record (two newest package versions) | The org upgraded from an older version, and an upgrade doesn't change page layouts | An admin adds the Copy as Template button to the Room page layout in Setup |
| Completed steps or submitted files show in Room Activities with the Type Navigate (newest package version) | The org upgraded, and an upgrade doesn't add new values to a list. The title is right | An admin adds the values **Step Update** and **File Submission**, exactly as written, to the Type field of Room Activity in Setup |
| Owned By shows Seller and Buyer in reports or on a record page, but Our Team and Contact Participant in Manage Room (newest package version) | The org upgraded, and an upgrade keeps a list's labels | An admin changes the two labels on the Owned By field of Room Item in Setup, never the API names |
| **My Templates** in the Use Template window is greyed out (two newest package versions) | The user owns no template | Expected; use **All Templates**, or make the user the template's Owner |
| "Ask your Salesforce admin for permission to create Room Participants: a Contact is added to the Room as its first participant." | The Room Source is a Contact, and the user can't create Room Participants | An admin gives create access to Room Participants, or create the Room from the Contact's Account |
| "Start from another template: that one is no longer a template or you can no longer see it." (in the newest package version; before it "That template is no longer available. Close this window and try again.") | Template was cleared on that Room, or it's no longer shared with the user | Start from another template, or ask its owner to check Template again or share it |
| "Ask your Salesforce admin for permission to create Rooms: your user can't create them now." (Generate New Room says this in the newest package version; before it "You need permission to create Rooms. Ask your Salesforce admin.") | The user has no create access to Rooms | An admin gives it |
| "Choose a Contact that has an Account: the Room is made for the customer's Account." | The Contact has no Account | Choose another Contact, or give this one an Account |
| "Choose another Opportunity, or ask your Salesforce admin for access: you can't see this one." (or Account, or Contact) | The record was deleted, or it's no longer shared with the user | Choose another record, or ask for access |
| "Choose an active user as the Room Owner: only an active user can open the Room and get its alerts." | The Room Owner chosen isn't an active user | Choose an active user |
| Manage Room doesn't show the Room Template card | The Room has a Section, even a hidden one, or there is no other template | Expected; add Sections one by one, or make a new Room from a template |
| "Add Sections one by one, or make a new Room from the template: this Room already has Sections, and a template fills only an empty Room." | A Section was added to the Room, perhaps by someone else, after Manage Room opened | As the message says |
| `Template "<name>" used: <n> Sections added.` | Use Template filled the empty Room | Expected. Check the copied Sections, then Publish when ready |

## Participants, activity and data

| Symptom | Likely cause | Fix |
|---|---|---|
| Unknown Contacts appear on an Account | Visitors signed in with email addresses that weren't in Salesforce, so Kugamon Rooms created Contacts (Description "Contact created from viewing the Room…") | Expected. Review them; check Room history before deleting or merging (Workflow 8) |
| A Room's history is gone | A Contact was deleted (its participants and activities go with it), or the Room was deleted | An admin can look for the deleted records in the Recycle Bin. Next time, check first (Workflow 8) |
| The Room's owner got no "has signed in" notification | The visitor had signed in to this Room before, or Room Activity Notification is turned off in Setup › Notification Delivery Settings | Expected for a returning visitor; otherwise check the delivery settings (`engagement-and-reports.md`, Notifications) |
| The Room's owner got no Contact Participant alert | "Came back": the Contact Participant visited in the 12 hours before. "Opened": the Contact Participant had opened that Item before. The visitor is the Room's owner. Or Contact Participant alerts is off in Room Settings | Expected; the Room Activities still record every visit, view, download and share. An admin can turn Contact Participant alerts on in Room Settings |
| A participant's counts look high | Every sign-in and every return visit is a Visit | Expected. Use Last Visited Date for current interest (`engagement-and-reports.md`) |
| A colleague appears as a participant | The email used to sign in belongs to an active User in the org | Expected when a colleague checks the Room. Leave Internal User participants out of buyer engagement |
| An activity names an old Section or Item title | Titles are saved text | Read Room Item Title, or the Section's current Name |
| An Account or Opportunity can't be deleted | It has Rooms | Delete the Rooms, or move them to another Account or Opportunity |

## Setup and Room Configuration

| Symptom | Likely cause | Fix |
|---|---|---|
| Room Settings › Email address never shows Done (earlier package versions: step 2 on Room Configuration never shows as done) | No organization-wide email address that is verified, allowed for All Profiles, and has Purpose "Default No-Reply Address" | Add and verify one (check with `queries.md`, Setup and package) |
| New Rooms show the Kugamon logo and banner | Room Settings still has the package defaults | Room Settings › Logo and website and Banner (earlier package versions: Room Configuration, steps 3 and 5) |
| "Release Update(s) required. Click Updates to view latest updates." (earlier package versions: "… Click Announcements …") | The Section Type picklist lacks Timeline or Steps after an upgrade | Open Room Settings › Updates (earlier package versions: Announcements) and deploy each update; "Post Install deployment has started successfully." confirms the request |
| "Error deploying Room Configuration" | The update couldn't be deployed | Check the admin has **Kugamon Rooms Admin**, then look at the debug log |
| "Error saving Room Configuration" or "Error loading Room Configuration" | The settings couldn't be saved or read | Check the admin has **Kugamon Rooms Admin**; try again |
| "Room Configuration saved successfully." | A step was saved | Expected |
| Reps can't open Manage Room | Missing **Kugamon Rooms User** | Assign it |
| An admin can't see the Room Configuration tab | Missing **Kugamon Rooms Admin** | Assign it |
| Room Configuration shows only the Room Guide | The person doesn't have **Kugamon Rooms Admin**, which Room Settings needs | Assign it to admins |
