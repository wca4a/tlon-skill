# Tlon Skill

A [Moltbot](https://github.com/moltbot/moltbot) skill for interacting with Tlon/Urbit beyond the channel plugin.

## Features

- **Groups**: Create groups, invite members, manage membership
- **Activity**: View mentions, replies, and unread notifications
- **Contacts**: List, get, and update contact profiles
- **Channels**: List channels and groups you have access to
- **Notes**: Read and write `%notes` notebooks via v0 flag-based API or legacy numeric API

## Installation

```bash
# Clone to your skills directory
git clone https://github.com/tloncorp/tlon-skill.git ~/clawd/skills/tlon

# Install dependencies
cd ~/clawd/skills/tlon
npm install
```

## Configuration

Set environment variables or configure in your Moltbot setup:

```bash
export URBIT_URL="https://your-ship.tlon.network"
export URBIT_SHIP="~your-ship"
export URBIT_CODE="sampel-ticlyt-migfun-falmel"  # Your +code
```

## Usage

### Groups

```bash
# List all your groups
npx ts-node scripts/groups.ts list

# Create a new group
npx ts-node scripts/groups.ts create "My Group" --description "A cool group"

# Get group info (members, channels, pending invites)
npx ts-node scripts/groups.ts info ~your-ship/group-slug

# Invite members to a group
npx ts-node scripts/groups.ts invite ~your-ship/group-slug ~friend1 ~friend2

# Leave a group
npx ts-node scripts/groups.ts leave ~host-ship/group-slug
```

### Activity / Notifications

```bash
# Get recent mentions (where you were @mentioned)
npx ts-node scripts/activity.ts mentions --limit 10

# Get recent replies to your posts
npx ts-node scripts/activity.ts replies --limit 10

# Get all recent activity
npx ts-node scripts/activity.ts all --limit 10

# Get unread counts by channel/group
npx ts-node scripts/activity.ts unreads
```

### Contacts

```bash
# List all contacts
npx ts-node scripts/contacts.ts list

# Get a specific contact's profile
npx ts-node scripts/contacts.ts get ~sampel-palnet

# Update your profile
npx ts-node scripts/contacts.ts update-profile --nickname "My Name" --bio "About me"

# Update your avatar
npx ts-node scripts/contacts.ts update-profile --avatar "https://example.com/avatar.png"
```


### Notes

The notes client is dry-run-first for write operations. It supports current `arthyn/notes` v0 flag-based notebooks and legacy numeric `%notes` notebooks.

```bash
# List notebooks
node scripts/notes-client.js list-notebooks

# List folders/notes for a notebook by flag, title, or id
node scripts/notes-client.js list-folders '~your-ship/wiki-5'
node scripts/notes-client.js list-notes '~your-ship/wiki-5'

# Dry-run a note create; add --apply to write live %notes
node scripts/notes-client.js create-note '~your-ship/wiki-5' 6 "Title" ./body.md
node scripts/notes-client.js create-note '~your-ship/wiki-5' 6 "Title" ./body.md --apply

# Move/update existing notes while preserving IDs
node scripts/notes-client.js move-note '~your-ship/wiki-5' 14 158 --apply
node scripts/notes-client.js update-note '~your-ship/wiki-5' 14 0 ./body.md --apply
```

### Channels

```bash
# List DMs
npx ts-node scripts/channels.ts dms

# List group DMs
npx ts-node scripts/channels.ts group-dms

# List subscribed groups
npx ts-node scripts/channels.ts groups
```

## Complements the Tlon Plugin

This skill handles read operations, notifications, and group management. For messaging, use the [Tlon channel plugin](https://github.com/tloncorp/moltbot-tlon).

## API Reference

See [references/urbit-api.md](references/urbit-api.md) for Urbit HTTP API details. `%notes` actions use authenticated scries and `%notes-action` Eyre pokes; run `node scripts/notes-client.js --help` for the exact action shapes.

## License

MIT
