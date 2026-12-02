# 🥚 easter-egg

An Agent Skill that hides a pop-culture reference inside professional writing.

People who know the source smile. Everyone else reads a normal email.

```
"Just following up. No need to declare bankruptcy over it,
 but a quick update would be great."
                                    ↑ The Office, 🥚🥚⚪ Wink
```

## What it does

Give it a document — an email, a Slack post, an out-of-office reply, a proposal — and it weaves in a single reference that still does the sentence's original job. It returns the edited document plus a **reveal note** listing exactly what was added and where, so nothing ships that you haven't seen.

## The subtlety dial

| Level | Meter | What it means | Default for |
|---|---|---|---|
| Stealth | 🥚⚪⚪ | Only a real fan catches it | Customer-facing, exec, formal, technical |
| Wink | 🥚🥚⚪ | A recognizable phrase shape | Internal team, peers, OOO |
| Obvious | 🥚🥚🥚 | A famous line nearly intact | Only on request |

Say **"louder"** or **"subtler"** to move one notch. The source and placement stay the same so you can compare versions directly.

## Install

```bash
/plugin marketplace add DaveEuson/Easter-egg-skill
/plugin install easter-egg@euson-agent-skills
```

## Use

No slash command needed — it triggers from plain language.

```
"Sneak a Severance nod into this OOO: [paste]"
"Add some Star Wars to this follow-up: [paste]"
"Make this a bit more fun, surprise me: [paste]"
```

- **Name a source** and it uses that one.
- **Name nothing** and it offers three that fit your document, then waits for you to pick.
- **Say "surprise me"** and it skips the offer, picks one, and lists two alternates in the reveal.

## What comes back

```
---
🥚 Reveal
- Source: Jaws
- Added: "We're going to need a bigger boat for this one,
  as the full sync could take days."
- Where: last sentence of the test-results paragraph
- The nod: Brody's line on first seeing the shark — which
  is your moment: you just got visibility on the file sizes.
- Subtlety: 🥚🥚⚪ Wink (requested: louder)
```

The reveal lives outside the document, so it never gets sent by accident.

## Guardrails

- **Precision guard** — never replaces the operative word in a command, step, deadline, or config value. The egg sits *beside* instructions, never inside them.
- **Existing-egg scan** — checks for references already in the document before adding more.
- **Density limit** — roughly one egg per three paragraphs; warns before going past it.
- **Safety skip** — no jokes in layoffs, legal, safety, health, or condolence messages, and no quotes whose original context would embarrass the sender.
- **Facts untouched** — names, dates, numbers, and asks come back exactly as they went in.

## Contributing

Issues and PRs welcome, especially better calibration examples at the Stealth level. Famous lines are easy; genuinely subtle ones are the hard part.

## License

MIT
