# apple-re

**Try the cloud in your browser: https://faarisaahmed.github.io/apple-re/**

Your own Apple data and devices, on any computer, without needing Apple's apps. One `apple` command, one folder per service.

The big one: **take everything out of an iPhone from Linux.**

```
$ idevicebackup2 backup --full ~/phone          # from libimobiledevice, phone plugged in by USB
$ apple export --backup ~/phone --out ~/my-stuff
Backup password:
Exporting backup of My iPhone to /home/me/my-stuff
  contacts: 212 contacts
  messages: 148 conversations, 91204 messages, 5120 attachments
  notes: 310 notes (2 locked, saved as placeholders)
  photos: 8123 photos and videos, 9470 files copied
  ...
```

(Numbers are an illustration.) You get web pages, Markdown, vCard, CSV, iCalendar and original photos: files that open anywhere.

## What it does

| Command | What you get |
|---|---|
| `apple export` | Everything below in one go, from a backup or from this Mac |
| `apple backup` | List, browse and decrypt iPhone and iPad backups (iOS 10.2 or newer) |
| `apple messages` | iMessage and SMS as web pages, text or JSON, with attachments, reactions, replies, edits. Also search |
| `apple notes` | Notes as Markdown: formatting, checklists, tables, images, folders |
| `apple photos export` | Originals, edits and Live Photo videos, with albums, captions, places and favorites in `.xmp` files |
| `apple photos shared LINK` | Downloads a public iCloud Shared Album. No Apple account needed |
| `apple contacts`, `calls`, `reminders`, `safari`, `voice-memos` | vCard, CSV, iCalendar and Markdown, bookmarks any browser imports, named recordings |
| `apple music` | Snapshot your library and see what changed: vanished songs, swapped audio, edited playlists |
| `apple nearby devices` | Apple TVs, HomePods and Macs on your network and what they support |
| `apple nearby airpods` | Battery levels of AirPods and Beats in range |
| `apple nearby trackers`, `find` | AirTags away from their owner, a warning when one follows you, and a signal meter to find it |
| `apple phone` | iPhone notifications and music control on a Linux desktop |
| `apple paircode` | Hides text in a glowing cloud like Apple's setup animation, and reads it back from a photo, video or camera |
| AirDrop | In its own repo: [airdrop-re](https://github.com/faarisaahmed/airdrop-re) |

Run an export again any time: it only copies what's new, keeps every file's name, and never puts one item in another's place. The folder's hidden `.apple-re.jsonl` file is how it remembers. Anything skipped or unreadable is counted in the summary.

## Setup

```
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -e '.[nearby,paircode,test]'      # add verify on a Mac
.venv/bin/apple --help
```

**On a Mac**, Messages, Notes, Safari, calls and backups are protected by macOS. Give your terminal Full Disk Access (System Settings > Privacy & Security) to read them.

**From an iPhone backup**, add `--backup DIR` to any command, or set `APPLE_BACKUP`. Use an *encrypted* backup: iPhones leave call history, Safari history and some other data out of unencrypted ones. The password is asked for, or read from `APPLE_BACKUP_PASSWORD`; it is never taken from the command line.

## How sure are we

| Part | Checked against |
|---|---|
| Pairing cloud | Our drawing matches Apple's cell for cell, and Apple's own reader reads our web page. Camera pictures were simulated; no real camera, iPhone or Apple Watch yet |
| Music | Every field of a real library, compared with Apple's framework |
| Photos on a Mac | A real library; exports byte-identical. No edited or Live Photos in it, so those paths are only tested with made-up data |
| Notes text and tables | Samples written by Apple's own Notes code, including a table with moved and deleted rows |
| Messages rich text | Samples written by Apple's own archiver. `apple messages verify` checks it on your messages |
| Database layouts | Apple's data models inside macOS, except iPhone contacts, voice memos and newer Messages columns, which follow published notes |
| Backup decryption | Backups we encrypt ourselves following the published scheme. **Not yet a real iPhone backup** |
| Shared albums | Apple's live redirect. A full download is only tested against a simulated server |
| Nearby devices, trackers | Live. The AirPods decoder has not met real AirPods yet |
| iPhone link | Simulated phone and Bluetooth system only. **Not yet real hardware** |

Tests use only invented data and run without a Mac.

## Privacy

Everything runs on your computer. The only command that contacts a server is `photos shared`. Originals are opened read-only. Decrypted working copies live in a private temporary folder that is removed on exit (or by the next run, if the program was killed outright). Photos and attachments are decrypted straight to your export folder. Exports are readable only by you, but they are *not* encrypted: treat the folder like the phone itself.

## Ground rules

- Only your own account and devices.
- No DRM removal, and no cloning of Apple's FairPlay request signing.
- No bypassing Activation Lock, passcodes, backup passwords or two-factor sign-in.
- Nearby scanning only listens.
- Docs say how each finding was checked.

More: [ideas, ranked](ROADMAP.md) · formats: [backup](docs/backup/FORMAT.md), [messages](docs/messages/FORMAT.md), [notes](docs/notes/FORMAT.md), [photos](docs/photos/FORMAT.md), [music](docs/music/FORMAT.md), [music sync](docs/music/SYNC.md), [Bluetooth](docs/nearby/FORMAT.md) · [iPhone link setup](docs/phone/SETUP.md)

Not affiliated with or endorsed by Apple Inc.
