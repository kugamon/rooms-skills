# Query Library

Reference for the `kugamon-rooms` skill. Replace the `<…>` placeholders. Package versions are listed only in SKILL.md (Package Detection → Package versions). These queries never select the Key, the Passcode or a public link's address, and the one query that reads the Room URL does so only to check its state: keep it that way (SKILL.md, Rules for Every Room).

## Setup and package

```sql
-- Tooling API: installed packages. Keep the row whose SubscriberPackage.NamespacePrefix is 'kuga_room'
SELECT SubscriberPackage.NamespacePrefix, SubscriberPackage.Name,
       SubscriberPackageVersion.MajorVersion, SubscriberPackageVersion.MinorVersion,
       SubscriberPackageVersion.PatchVersion
FROM InstalledSubscriberPackage
```

```sql
-- Who has the Kugamon Rooms permission sets (Admin, User, Site Guest User)
SELECT Assignee.Name, Assignee.IsActive, PermissionSet.Label
FROM PermissionSetAssignment
WHERE PermissionSet.NamespacePrefix = 'kuga_room'
ORDER BY PermissionSet.Label, Assignee.Name
```

```sql
-- Organization-wide addresses that can complete Room Configuration step 2
-- (Purpose Default No-Reply, allowed for All Profiles, and verified in Setup)
SELECT Address, DisplayName, Purpose, IsAllowAllProfiles, IsVerified
FROM OrgWideEmailAddress
```

Room Settings is a protected custom setting: it can't be queried in a customer org. The Section Type values come from a describe of `kuga_room__RoomSection__c` (`kuga_room__Type__c`), not from a query.

## Rooms

```sql
-- Rooms on an Opportunity (use kuga_room__Account__c = '<Account Id>' for an Account)
SELECT Id, Name, kuga_room__RoomName__c, kuga_room__Status__c, kuga_room__ExpirationDate__c,
       kuga_room__RequirePasscode__c, kuga_room__DisableSharing__c, kuga_room__RoomSectionCount__c,
       Owner.Name, CreatedDate, LastModifiedDate
FROM kuga_room__Room__c
WHERE kuga_room__Opportunity__c = '<Opportunity Id>'
ORDER BY CreatedDate DESC
```

```sql
-- Rooms by Status, for one owner
SELECT kuga_room__Status__c, COUNT(Id) rooms
FROM kuga_room__Room__c
WHERE OwnerId = '<User Id>'
GROUP BY kuga_room__Status__c
```

```sql
-- Published Rooms whose link expires in the next 30 days
SELECT Id, Name, kuga_room__RoomName__c, kuga_room__ExpirationDate__c, Owner.Name,
       kuga_room__Opportunity__r.Name, kuga_room__Account__r.Name
FROM kuga_room__Room__c
WHERE kuga_room__Status__c = 'Published' AND kuga_room__ExpirationDate__c = NEXT_N_DAYS:30
ORDER BY kuga_room__ExpirationDate__c
```

```sql
-- Published Rooms on closed Opportunities (candidates to end access: Workflow 7)
SELECT Id, Name, kuga_room__RoomName__c, kuga_room__ExpirationDate__c,
       kuga_room__Opportunity__r.Name, kuga_room__Opportunity__r.StageName, kuga_room__Opportunity__r.CloseDate
FROM kuga_room__Room__c
WHERE kuga_room__Status__c = 'Published' AND kuga_room__Opportunity__r.IsClosed = true
ORDER BY kuga_room__Opportunity__r.CloseDate
```

```sql
-- Room templates (Template and Published Date don't exist in an org on an earlier package version)
SELECT Id, Name, kuga_room__RoomName__c, kuga_room__Status__c, kuga_room__RoomSectionCount__c,
       Owner.Name, LastModifiedDate
FROM kuga_room__Room__c
WHERE kuga_room__IsTemplate__c = true
ORDER BY kuga_room__RoomName__c
```

```sql
-- Rooms first Published in the last 30 days (a Room Published before the org upgraded gets its
-- Published Date, as the day it is next saved, so it can show up here too)
SELECT Id, Name, kuga_room__RoomName__c, kuga_room__PublishedDate__c, Owner.Name,
       kuga_room__Account__r.Name
FROM kuga_room__Room__c
WHERE kuga_room__PublishedDate__c = LAST_N_DAYS:30
ORDER BY kuga_room__PublishedDate__c DESC
```

```sql
-- Is a Room's link ready? (read the Room URL text: SKILL.md, The Room; don't pass the link on unless asked)
SELECT Name, kuga_room__Status__c, kuga_room__ExpirationDate__c, kuga_room__RoomURL__c
FROM kuga_room__Room__c
WHERE Id = '<Room Id>'
```

## Building

```sql
-- A Room's Sections and Items, in order
SELECT Id, Name, kuga_room__Type__c, kuga_room__SortOrder__c, kuga_room__Hide__c,
       kuga_room__AddtoNavigationMenu__c, kuga_room__NamePosition__c, kuga_room__BackgroundColor__c,
       (SELECT Id, Name, kuga_room__Title__c, kuga_room__SortOrder__c, kuga_room__ItemURL__c,
               kuga_room__ItemURLType__c, kuga_room__ContentDocumentID__c, kuga_room__Downloadable__c,
               kuga_room__Hide__c, kuga_room__Date__c, kuga_room__Status__c
        FROM kuga_room__Room_Items__r ORDER BY kuga_room__SortOrder__c)
FROM kuga_room__RoomSection__c
WHERE kuga_room__Room__c = '<Room Id>'
ORDER BY kuga_room__SortOrder__c
```

```sql
-- The Items' text (Description is rich text; read it when copying a Room or editing text)
SELECT Id, kuga_room__RoomSection__c, kuga_room__SortOrder__c, kuga_room__Title__c, kuga_room__Description__c
FROM kuga_room__RoomItem__c
WHERE kuga_room__RoomSection__r.kuga_room__Room__c = '<Room Id>'
ORDER BY kuga_room__RoomSection__r.kuga_room__SortOrder__c, kuga_room__SortOrder__c
```

```sql
-- A Room's Sections in Sort Order: look for repeated or missing numbers
-- (Sort Order is a number field, so SOQL can't GROUP BY it)
SELECT Id, Name, kuga_room__SortOrder__c, CreatedDate
FROM kuga_room__RoomSection__c
WHERE kuga_room__Room__c = '<Room Id>'
ORDER BY kuga_room__SortOrder__c, CreatedDate
```

```sql
-- The highest Section Sort Order in a Room (add one to place a new Section last)
SELECT MAX(kuga_room__SortOrder__c) lastPosition
FROM kuga_room__RoomSection__c
WHERE kuga_room__Room__c = '<Room Id>'
```

## Steps and Timeline

```sql
-- Past-due steps and milestones in a Room
SELECT Id, kuga_room__Title__c, kuga_room__Date__c, kuga_room__Status__c,
       kuga_room__RoomSection__r.Name, kuga_room__RoomSection__r.kuga_room__Type__c
FROM kuga_room__RoomItem__c
WHERE kuga_room__RoomSection__r.kuga_room__Room__c = '<Room Id>'
  AND kuga_room__RoomSection__r.kuga_room__Type__c IN ('Steps', 'Timeline')
  AND kuga_room__Date__c < TODAY
  AND kuga_room__Status__c != 'Completed'
ORDER BY kuga_room__Date__c
```

```sql
-- Open steps due in the next 14 days across Published Rooms
SELECT kuga_room__RoomSection__r.kuga_room__Room__r.Name, kuga_room__RoomSection__r.kuga_room__Room__r.kuga_room__RoomName__c,
       kuga_room__Title__c, kuga_room__Date__c, kuga_room__Status__c
FROM kuga_room__RoomItem__c
WHERE kuga_room__RoomSection__r.kuga_room__Type__c = 'Steps'
  AND kuga_room__RoomSection__r.kuga_room__Room__r.kuga_room__Status__c = 'Published'
  AND kuga_room__Status__c != 'Completed'
  AND kuga_room__Date__c = NEXT_N_DAYS:14
ORDER BY kuga_room__Date__c
```

Add `kuga_room__Stage__c`, `kuga_room__OwnedBy__c` and `kuga_room__DaysAfterPublish__c` to read a step's stage, owner and days after Publish. In an org on an earlier package version, a query that names them fails.

## Files

```sql
-- A Room's file Items with their public link's download setting (one row per link)
SELECT Name, RelatedRecordId, ContentDocumentId, PreferencesAllowOriginalDownload,
       PreferencesLinkLatestVersion, CreatedDate
FROM ContentDistribution
WHERE RelatedRecordId IN (SELECT Id FROM kuga_room__RoomItem__c
                          WHERE kuga_room__RoomSection__r.kuga_room__Room__c = '<Room Id>'
                            AND kuga_room__ContentDocumentID__c != null)
```

```sql
-- File Items in a Room (compare with the query above: each should have a link)
SELECT Id, Name, kuga_room__Title__c, kuga_room__ContentDocumentID__c, kuga_room__Downloadable__c,
       kuga_room__RoomSection__r.Name
FROM kuga_room__RoomItem__c
WHERE kuga_room__RoomSection__r.kuga_room__Room__c = '<Room Id>'
  AND kuga_room__ContentDocumentID__c != null
```

```sql
-- Which Rooms use a file
SELECT kuga_room__RoomSection__r.kuga_room__Room__r.Name, kuga_room__RoomSection__r.kuga_room__Room__r.kuga_room__RoomName__c,
       kuga_room__RoomSection__r.kuga_room__Room__r.kuga_room__Status__c, kuga_room__Title__c
FROM kuga_room__RoomItem__c
WHERE kuga_room__ContentDocumentID__c = '<ContentDocument Id>'
```

## Engagement

```sql
-- Who engaged with a Room
SELECT Id, kuga_room__ParticipantName__c, kuga_room__Email__c, kuga_room__Type__c,
       kuga_room__Contact__c, kuga_room__User__c,
       kuga_room__VisitCount__c, kuga_room__ViewCount__c, kuga_room__DownloadCount__c,
       kuga_room__FirstVisitedDate__c, kuga_room__LastVisitedDate__c
FROM kuga_room__RoomParticipant__c
WHERE kuga_room__Room__c = '<Room Id>'
ORDER BY kuga_room__LastVisitedDate__c DESC NULLS LAST
```

```sql
-- A Room's activity, newest first
SELECT Name, CreatedDate, kuga_room__Type__c, kuga_room__Title__c, kuga_room__ParticipantName__c,
       kuga_room__RoomSection__r.Name, kuga_room__RoomItem__r.kuga_room__Title__c
FROM kuga_room__RoomActivity__c
WHERE kuga_room__Room__c = '<Room Id>'
ORDER BY CreatedDate DESC
LIMIT 200
```

```sql
-- Activity in a Room by type
SELECT kuga_room__Type__c, COUNT(Id) activities
FROM kuga_room__RoomActivity__c
WHERE kuga_room__Room__c = '<Room Id>'
GROUP BY kuga_room__Type__c
```

```sql
-- Most viewed and downloaded Items in a Room
SELECT kuga_room__RoomItem__c, kuga_room__Type__c, COUNT(Id) activities
FROM kuga_room__RoomActivity__c
WHERE kuga_room__Room__c = '<Room Id>'
  AND kuga_room__Type__c IN ('View', 'Download')
  AND kuga_room__RoomItem__c != null
GROUP BY kuga_room__RoomItem__c, kuga_room__Type__c
ORDER BY COUNT(Id) DESC
```

```sql
-- Most visited Sections in a Room (Navigate activities)
SELECT kuga_room__RoomSection__c, COUNT(Id) visits
FROM kuga_room__RoomActivity__c
WHERE kuga_room__Room__c = '<Room Id>'
  AND kuga_room__Type__c = 'Navigate'
  AND kuga_room__RoomSection__c != null
GROUP BY kuga_room__RoomSection__c
ORDER BY COUNT(Id) DESC
```

The two grouped queries return Ids. Read the Items' Titles and Sections' Names with the Building queries.

```sql
-- Who shared a Room, and when (the Title names the person who shared it)
SELECT CreatedDate, kuga_room__ParticipantName__c, kuga_room__Title__c
FROM kuga_room__RoomActivity__c
WHERE kuga_room__Room__c = '<Room Id>' AND kuga_room__Type__c = 'Share'
ORDER BY CreatedDate DESC
```

```sql
-- Rooms with the most activity in the last 7 days
SELECT kuga_room__Room__c, COUNT(Id) activities
FROM kuga_room__RoomActivity__c
WHERE CreatedDate = LAST_N_DAYS:7
GROUP BY kuga_room__Room__c
ORDER BY COUNT(Id) DESC
LIMIT 20
```

```sql
-- Open Opportunities' Rooms and their latest Contact Participant visit
SELECT kuga_room__Room__r.kuga_room__Opportunity__c, kuga_room__Room__c,
       MAX(kuga_room__LastVisitedDate__c) lastVisit, SUM(kuga_room__VisitCount__c) visits
FROM kuga_room__RoomParticipant__c
WHERE kuga_room__Room__r.kuga_room__Opportunity__c != null
  AND kuga_room__Room__r.kuga_room__Opportunity__r.IsClosed = false
  AND kuga_room__Type__c = 'Contact'
GROUP BY kuga_room__Room__r.kuga_room__Opportunity__c, kuga_room__Room__c
```

## Chat

From the next package version. A message belongs to a Room Participant, so its Room is `kuga_room__RoomParticipant__r.kuga_room__Room__c`. `kuga_room__Message__c` is rich text (HTML) and can't be used in WHERE; `kuga_room__MessagePreview__c` can.

```sql
-- A Room's chat, oldest first
-- Type `Internal User` is the rep's team; the others are Contact Participants
SELECT Name, CreatedDate, kuga_room__ParticipantName__c, kuga_room__RoomParticipant__r.kuga_room__Type__c, kuga_room__Message__c
FROM kuga_room__RoomMessage__c
WHERE kuga_room__RoomParticipant__r.kuga_room__Room__c = '<Room Id>'
ORDER BY CreatedDate, Name
```

```sql
-- Open Rooms waiting for an answer: keep the first row of each Room (its
-- latest message); a Type other than `Internal User` means a Contact Participant wrote last.
-- Type can't be used in GROUP BY
SELECT kuga_room__RoomParticipant__r.kuga_room__Room__c, kuga_room__RoomParticipant__r.kuga_room__Room__r.Name,
       kuga_room__ParticipantName__c, kuga_room__RoomParticipant__r.kuga_room__Type__c, CreatedDate, kuga_room__MessagePreview__c
FROM kuga_room__RoomMessage__c
WHERE kuga_room__RoomParticipant__r.kuga_room__Room__r.kuga_room__Status__c = 'Published'
  AND CreatedDate = LAST_N_DAYS:30
ORDER BY CreatedDate DESC
LIMIT 2000
```

```sql
-- How far each person has read a Room's chat
SELECT kuga_room__ParticipantName__c, kuga_room__Type__c, kuga_room__ChatLastRead__c, kuga_room__LastReadMessage__r.Name, kuga_room__ChatEmailSent__c
FROM kuga_room__RoomParticipant__c
WHERE kuga_room__Room__c = '<Room Id>'
```

## Submitted Files

From the next package version. A submitted file belongs to a Room Participant, so its Room is `kuga_room__RoomParticipant__r.kuga_room__Room__c`. `kuga_room__ReviewNote__c` can't be used in WHERE.

```sql
-- Files waiting for review in the Rooms a user owns, oldest first
SELECT Name, CreatedDate, kuga_room__FileName__c, kuga_room__SubmittedFor__c, kuga_room__ParticipantName__c,
       kuga_room__RoomParticipant__r.kuga_room__Room__r.Name
FROM kuga_room__RoomSubmittedFile__c
WHERE kuga_room__Status__c = 'Submitted'
  AND kuga_room__RoomParticipant__r.kuga_room__Room__r.OwnerId = '<User Id>'
ORDER BY CreatedDate
```

```sql
-- Every file submitted in a Room, newest first, with what the team decided
SELECT Name, CreatedDate, kuga_room__FileName__c, kuga_room__FileSize__c, kuga_room__SubmittedFor__c, kuga_room__ParticipantName__c,
       kuga_room__Status__c, kuga_room__ReviewNote__c, kuga_room__ReviewedBy__r.Name, kuga_room__ReviewedDate__c
FROM kuga_room__RoomSubmittedFile__c
WHERE kuga_room__RoomParticipant__r.kuga_room__Room__c = '<Room Id>'
ORDER BY CreatedDate DESC
```

```sql
-- The steps in a Room that ask for a file and aren't done yet
SELECT Name, kuga_room__Title__c, kuga_room__OwnedBy__c, kuga_room__Status__c, kuga_room__Date__c
FROM kuga_room__RoomItem__c
WHERE kuga_room__RoomSection__r.kuga_room__Room__c = '<Room Id>'
  AND kuga_room__AskForFile__c = TRUE AND kuga_room__Status__c != 'Completed'
ORDER BY kuga_room__RoomSection__r.kuga_room__SortOrder__c, kuga_room__SortOrder__c
```

## Participants and Contacts

```sql
-- Room history of Contacts you plan to delete or merge (Workflow 8)
SELECT kuga_room__Contact__c, kuga_room__Contact__r.Name, kuga_room__Room__r.Name, kuga_room__Room__r.kuga_room__RoomName__c,
       kuga_room__VisitCount__c, kuga_room__ViewCount__c, kuga_room__DownloadCount__c, kuga_room__LastVisitedDate__c
FROM kuga_room__RoomParticipant__c
WHERE kuga_room__Contact__c IN ('<Contact Id>', '<Contact Id>')
```

```sql
-- A Contact's profile changes made from Rooms
SELECT CreatedDate, kuga_room__Room__r.Name, kuga_room__Title__c, kuga_room__Description__c
FROM kuga_room__RoomActivity__c
WHERE kuga_room__Type__c = 'Profile Update'
  AND kuga_room__RoomParticipant__r.kuga_room__Contact__c = '<Contact Id>'
ORDER BY CreatedDate DESC
```

```sql
-- Contacts created when a new visitor signed in to a Room
-- (created by the Site's guest user, and a Room participant)
SELECT Id, Name, Email, Account.Name, Owner.Name, CreatedDate
FROM Contact
WHERE CreatedBy.UserType = 'Guest'
  AND Id IN (SELECT kuga_room__Contact__c FROM kuga_room__RoomParticipant__c)
ORDER BY CreatedDate DESC
```

## Reports

```sql
-- The Kugamon Rooms Reports folder's reports
SELECT Id, Name, DeveloperName
FROM Report
WHERE FolderName = 'Kugamon Rooms Reports'
ORDER BY Name
```
