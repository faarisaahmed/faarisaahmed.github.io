# Three small-business kits

Each kit is a small service one person can sell locally. It has the steps, messages, printable papers, a tracker and the tools for the work. Pick one and open its `START.md`.

All three depend on asking people, in person or by message. The kits do much of the computer work, but they don't find customers for you.

| | What you sell | Price | Likely result over six months | Pick it if |
|---|---|---|---|---|
| **[1. Websites](1-websites/START.md)** | A finished one-page website for a local business, shown as a sample before they pay | $149 for the first two, then $249 plus $49 a month, or $349 once | About $840, and the monthly part can grow | You want money that repeats |
| **[2. Game Night](2-game-night/START.md)** | A two-hour party where up to six kids each make a video game | $90 the first time, then $175 | About $765 | You know about 15 families with kids aged 9 to 13 |
| **[3. Cash-Out Visits](3-cash-out/START.md)** | You photograph people's unused things and write the listings. They sell them and keep the money | $40 for the first two, then $75 a visit | About $380 | You want to be paid the same day |

## Read this before you rely on it

- The results are careful guesses, not records of real sales. Nobody has tested the prices. Any of these could make $0.
- The agreements and forms are drafts, not legal advice. Read them, change what isn't right, and ask a lawyer if you are unsure.
- The kits were written for the United States. Licensing, insurance and tax rules differ by place, so each kit has a `before-you-start` page with questions to ask first. In two of them, the wrong answer means you stop.
- Fees and prices from other companies were checked in December 2026. Look again before you sign up for anything.
- Everything was tested in Chromium on a Mac. No real iPad, Chromebook or Windows computer has been tested.
- The businesses in `1-websites/examples` are made up, and their photos are drawings.

## What you need

- [Node](https://nodejs.org) 24
- A Mac is the easiest choice. Some steps use AirDrop, and the websites kit uses the `zip` command to pack a customer's files.
- [Claude Code](https://claude.com/claude-code) is optional. Each kit has a `CLAUDE.md` that tells it how to help, and the `START.md` steps are written for it. Without it, read `CLAUDE.md` yourself: it lists the commands to run and the files to edit.

Set up once, from the folder you cloned:

```
npm install
npx playwright install chromium
```

The trackers and other `.html` tools need no setup. Open them in a browser. They keep what you type in that browser only, so save a backup now and then.

## Add your details

```
cp me.json me.local.json
```

Put your name, phone, email and town in `me.local.json`, then run `npm run pdfs`. It overrides `me.json`, and git ignores it. Leave `me.json` blank, so your real phone number is never committed.

- `pdf/` and `messages.md` in each kit are the blank copies. They are committed.
- `mine/` in each kit has the same papers and messages with your details filled in. Git ignores it. Use these.

Git also ignores `clients/` and `private/`. Keep customers' details there and nowhere else.

## Rebuild and test

```
npm run pdfs
npm test
```

`npm run pdfs` remakes every paper from `print/*.html` and `messages.template.md`, and prints the page counts. Edit those files, not the PDFs. `npm run pdfs 2` does only kit 2. `npm test` takes a minute or two.

## What is in the folder

| Path | What it is |
|---|---|
| `1-websites/` | `site.mjs` builds, checks and packs the pages. `intake.html` collects the facts. `examples/` has two finished samples. |
| `2-game-night/` | `game-maker.html` is what the children use. Also a sample game, a device check and certificates. |
| `3-cash-out/` | `photo-check.html` works out what is worth selling. `listing-maker.html` writes the listings. |
| `*/START.md` | The steps, in order. |
| `*/CLAUDE.md` | Rules, prices and commands, for Claude Code or for you. |
| `*/tracker.html` | People, dates, money, and what to do today. |
| `*/print/`, `*/messages.template.md` | The sources for the papers and messages. |
| `*/pdf/`, `*/messages.md` | The blank copies made from them. |
| `lib/` | The PDF maker, the shared print style, and the code that reads your details. |

## When to stop

Start with one kit. Each has a stopping point, so you don't spend months on something that isn't working. Don't pitch the same person two different things.

- **Websites:** 5 people you know and 15 shop owners asked, and nobody has paid.
- **Game Night:** 15 families asked, and nobody has booked.
- **Cash-Out Visits:** 10 people asked, and no paid visit.

## Money and tax

Each kit has its own tracker, but the tax line is for all of them added together. In the United States, if you make $400 or more in a year after costs, you generally need to file a tax return.

## License

MIT. See [LICENSE](LICENSE).
