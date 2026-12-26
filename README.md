# rooms-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A Claude Desktop / Cowork **plugin marketplace** that ships a single plugin (`kugamon-rooms`) for agentic **deal rooms** in Salesforce orgs running **Kugamon Rooms**, Kugamon's deal room (digital sales room) app built natively in Salesforce.

This repo **does not install an MCP server**. It assumes you already have a Salesforce MCP server connected to an org with Kugamon Rooms. The plugin's job is to teach Claude the Kugamon Rooms object model, the Section types, the rules that keep a customer's Room safe, and how to read buyer engagement, so it can build and run Rooms end to end.

The plugin is in **beta** (version 0.8.2).

## Why this plugin

Out of the box, Claude can query and update Salesforce records, but it doesn't know:

- **The Kugamon Rooms object model**: how Rooms, Room Sections, Room Items, Room Participants, Room Activities, Room Messages and Submitted Files relate, and what deleting each one does
- **The Section types** (Welcome, Text, Single for a video, web page, booking page or file, Catalog, Buttons, Table, Steps for mutual action plans, and Timeline) and which Item fields each one reads
- **What Kugamon Rooms does on save**: the Account following the Opportunity, branding defaults, passcodes, Sort Order, and the public links for files
- **The rules for a live Room**: which fields to keep private, why to confirm before changing a Published Room, and why Room Participants, Room Activities, Room Messages and Submitted Files are never written by hand
- **How to read engagement**: visits, views, downloads and shares per person, Section and Item, the notifications the Room's owner gets, and the Kugamon Rooms reports

The plugin encodes this as a Cowork skill. It **checks first** that Kugamon Rooms is installed (by describing `kuga_room__Room__c`) and reads which Section types the org has before building anything.

## The Room lifecycle

| Stage | Who | What happens |
|------|------|------|
| **Setup** | Admin | A Salesforce Site for Contact Participants, permission sets, and the Room Configuration tab (once per org) |
| **Create** | Rep | A Room on an Account or Opportunity |
| **Build** | Rep | Sections and their Items, in Manage Room or through the API |
| **Publish** | Rep | Status Published; the Room URL becomes the Contact Participant's link |
| **Sign in and browse** | Contact Participant | Opens the link, signs in, views, downloads and shares |
| **Engagement** | Rep, manager | Participant counts, record-page charts and the Kugamon Rooms Reports |

## Prerequisites

1. **A Salesforce MCP server** connected to the target org, e.g. [salesforce-mcp-auto-auth-chrome](https://github.com/kugamon/salesforce-mcp-auto-auth-chrome). The skill assumes the agent can describe objects, run SOQL (and Tooling API queries) and create, update and delete records in the org.
2. **[salesforce-core-skills](https://github.com/kugamon/salesforce-core-skills)**: install this marketplace first. It provides the general Salesforce skills (sf-data for SOQL/DML, sf-metadata, …) that this plugin builds on for org-level work, while the `kugamon-rooms` plugin adds the Kugamon Rooms knowledge on top.
3. **A Salesforce org with Kugamon Rooms installed** (namespace: `kuga_room`) and set up on its Room Configuration tab. Kugamon Rooms doesn't need Kugamon Quote to Cash.

## Repo layout

```
rooms-skills/                            # repo root = a marketplace
├── .claude-plugin/
│   └── marketplace.json                 # marketplace manifest (lists 1 plugin)
├── README.md                            # you are here
├── CHANGELOG.md
├── LICENSE                              # MIT
└── plugins/
    └── kugamon-rooms/                   # the plugin itself
        ├── .claude-plugin/
        │   └── plugin.json              # plugin manifest
        └── skills/
            └── kugamon-rooms/
                ├── SKILL.md             # the Kugamon Rooms skill: rules and workflows
                └── references/          # read on demand: objects, fields, section types,
                                         # queries, engagement and reports, troubleshooting
```

The marketplace pattern means more plugins can be added under `plugins/<name>/` and registered in `marketplace.json`; the install URL stays the same.

## Install

### Option 1: Cowork "Add marketplace" (recommended)

1. Open Claude Desktop → **Customize** → **Marketplace**.
2. Click **+ Add marketplace** (sometimes labeled **Sync from URL**).
3. URL: `kugamon/rooms-skills`, or the full URL `https://github.com/kugamon/rooms-skills`.
4. Click **Sync**. You'll see one plugin: `kugamon-rooms`.
5. Click **Install**.
6. Restart Claude (Cmd+Q and reopen on macOS) so the skill loads.

### Option 2: Local folder

1. Clone the repo or download the source.
2. In Claude Desktop → **Customize** → **Personal plugins** → **+** → **Local folder**.
3. Pick `plugins/kugamon-rooms/` (the directory that contains `.claude-plugin/plugin.json`).
4. Toggle it on. Restart Claude.

### Option 3: Manually pin to settings.json

```json
{
  "extraKnownMarketplaces": [
    { "url": "https://github.com/kugamon/rooms-skills" }
  ],
  "enabledPlugins": ["kugamon-rooms"]
}
```

## Verify

After installing and restarting, test the skill:

> "Is Kugamon Rooms installed in my sandbox, and which Section types can I use?"

Claude should describe `kuga_room__Room__c`, then read the Section Type picklist on `kuga_room__RoomSection__c` and list the types (eight in a current org).

## Sample prompts

- "Create a Room for the Acme renewal opportunity with a welcome message, our proposal PDF and a mutual action plan."
- "Copy the Room on the Globex opportunity as a template for the Initech implementation."
- "Which steps in the Acme Room's mutual action plan are past due?"
- "Who has visited the Acme Room this week, and what did they open?"
- "Which of my Rooms have a chat message from a Contact Participant that nobody has answered?" (from the next package version)
- "Which files from Contact Participants are waiting for my review?" (from the next package version)
- "Which open opportunities have a Room nobody has visited in 14 days?"
- "The Acme project is finished. End access to its Room but keep the history."

The skill handles package detection, Section types, Sort Order and the private fields automatically, and confirms with you before it changes a Published Room.

## Troubleshooting

**"This repository isn't a marketplace — no manifest found at .claude-plugin/marketplace.json".** Make sure you're on `main`; the manifest lives at the repo root.

**Plugin loads but the skill doesn't trigger.** Restart Claude Desktop fully (Cmd+Q on macOS). Skills are loaded at session start.

**Claude says Kugamon Rooms isn't installed.** The connected org has no `kuga_room__Room__c` object. Check that the MCP server is connected to the org where Kugamon Rooms is installed, and that your Salesforce user has the Kugamon Rooms User permission set.

**Steps or Timeline is missing.** The org's Section Type picklist doesn't have the value yet. After an upgrade, an admin opens the Room Configuration tab and deploys the update shown under Announcements.

**The Room URL says `Link Not Configured`.** The org's Site URL isn't set. An admin sets it on the Room Configuration tab, step 1.

## Contributing

This skill is maintained by Kugamon. Outside pull requests aren't accepted, but issues are welcome: if the skill disagrees with how Kugamon Rooms behaves, open an [issue](https://github.com/kugamon/rooms-skills/issues) with the package version and what you saw, or email [support@kugamon.com](mailto:support@kugamon.com).

The MIT license lets you fork and adapt the skill for your own use.

## License

[MIT](./LICENSE) — © 2026 Kugamon LLC. You are free to use, modify, and redistribute the skills in this repository, including commercially, provided the license and copyright notice are preserved.

The MIT license covers this repository only. Kugamon Rooms is a commercial product of Kugamon LLC; use of the package is subject to its own terms.

## Support

Questions or issues? Contact [support@kugamon.com](mailto:support@kugamon.com).
