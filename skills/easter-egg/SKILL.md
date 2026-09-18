---
name: easter-egg
description: Subtly weave a pop-culture reference (TV, film, game, book, music) into a document, email, Slack message, or out-of-office reply so that fans smile and everyone else just sees normal professional writing. Use this skill whenever the user asks to add an easter egg, hidden reference, nod, wink, or "sneak in" a show/movie/game reference, asks to make a work message more fun or playful with a reference, or names a media property alongside a document they want edited (e.g. "add some Star Wars to this follow-up", "slip a Ted Lasso line into my OOO"), even if they never say the words "easter egg".
---

# Easter Egg

Take the user's document and add a subtle reference to a media source, then return the edited document plus a short "reveal" note.

The whole point is the double read: someone who knows the source grins, someone who doesn't sees an ordinary sentence. If a non-fan would stop and think "that's a weird thing to say", the reference is too loud.

## Workflow

### 1. Get the document
Work from pasted text or an uploaded file. If there is no document yet, ask for it (or offer to draft one, then add the reference).

**Scan for existing eggs first.** Users often paste back a document that already went through this skill, or wrote a reference in themselves. Before adding anything, read for references already present. If you find any, list them (source, line, level) and ask what the user wants: add another, swap one for a different source, or re-level one. Never silently stack a new egg on top of ones you haven't acknowledged.

### 2. Settle the media source
- **User named a source** → use it. Any source is fair game, however obscure.
- **No source named** → offer exactly 3 candidates that fit this document's topic, tone, and likely audience, each with a one-line reason. Then stop and wait for the user to choose one. Use a tappable-options tool if one is available.

- **"Surprise me" / "you pick" / "dealer's choice" / "quick"** → skip the offer. Choose the best-fitting source yourself, do the edit in one pass, and name two alternates at the end of the reveal (`- Alternates: <source>, <source>`) so swapping is one message away. Use this path too when the user is clearly in a hurry with a short, casual message such as a Slack post.

Pick candidates that suit the situation rather than the same three famous shows every time. A finance recap, a bug postmortem, and a Friday kickoff all suggest different sources. Mix eras and genres so at least one option is likely to land with the user.

### 3. Settle the count
Default to **one** reference. If the user asks for more, do that number.

**One reference = one phrase.** Two echoes of the same film are two references, even in the same paragraph. This keeps the count easy for the user to reason about.

**Density.** Aim for at most about one egg per three paragraphs, and keep eggs in separate paragraphs. When a request would go past that, still do it if the user wants, but say so first in one sentence: past that density a document starts to read as a bit, and the double read is lost. Prefer different sources for each egg, and keep later eggs at Stealth unless told otherwise.

### 4. Settle the subtlety level
Three levels. The user can request one by name ("make it a Wink", "louder", "subtler"); otherwise choose from the document's audience and say which you chose in the reveal.

| Level | Meter | What it means | Default for |
|---|---|---|---|
| Stealth | 🥚⚪⚪ | Only a real fan catches it. Reads as plain business language; nothing borrowed word-for-word beyond two or three words. | Customer-facing, executive, formal, or technical documents |
| Wink | 🥚🥚⚪ | A recognizable phrase shape. Casual viewers notice; non-fans still see a normal sentence. | Internal team messages, peers, OOO replies |
| Obvious | 🥚🥚🥚 | A famous line nearly intact. Most readers get it, and it is clearly a joke. Still never name the source. | Only when the user asks for it |

"Louder" and "subtler" move one level from the current version. When unsure between two levels, choose the quieter one: a missed reference costs nothing, an awkward one costs the sender.

### 5. Find the spot
Read the document and look for a sentence where a reference can ride along with something the document already needs to say. Good spots by document type:

| Situation | Where a reference sits well |
|---|---|
| Follow-up / reminder | The nudge sentence itself |
| Owning a mistake | The "here's what went wrong, it's fixed" line (softens the blow) |
| Motivation / kickoff / Friday note | Opening or sign-off |
| Out-of-office | The "who to contact" line (most room to play) |
| Report or long doc | A transition, a section intro, or a closing line; never a data point or a requirement |

### 6. Write the reference
- Prefer an **allusion** (a recognizable phrase shape, a name, a situation) over a long verbatim quote. A few borrowed words are plenty; rebuild the rest around the document's real content.
- The sentence must still do its job. Remove the reference mentally: if the sentence is now empty, it was decoration. Rewrite so the reference carries actual information.
- Match the document's register. A formal memo gets a lighter touch than a team Slack post.
- **Precision guard.** Never replace the operative word in a command, step, ask, deadline, or config value. "Restart the service" is an instruction someone may copy into a ticket; "turn it off and on again" is looser. Put the egg beside the instruction (a lead-in, a parenthetical, the sentence after) and leave the exact action wording intact.
- Do not name the source in the document unless the user asks for an overt reference.
- Change as little else as possible. This is a one-sentence edit, not a rewrite. Keep facts, names, dates, numbers, and asks exactly as they were.

### 7. Safety check before returning
Skip or relocate the reference, and tell the user why, when:
- The document delivers serious bad news (layoffs, legal, safety, health, condolences). Humor there costs the sender trust.
- The quote's original context is dark, violent, or crude in a way that would embarrass the sender if a reader looked it up.
- The reference could be read literally and change the meaning of an instruction, deadline, or commitment.

## Output format

Return the full edited document first, ready to copy, in the same format it arrived in (edit uploaded files in place in their own format). Then add the reveal:

```
---
🥚 Reveal
- Source: <title>
- Added: "<the sentence or phrase as it now appears>"
- Where: <paragraph / line it lives in>
- The nod: <one line on what it references and why it fits here>
- Subtlety: <meter> <Stealth | Wink | Obvious> (<requested | chosen because ...>)
```

One reveal block per reference. With two or more eggs in the document (new or pre-existing), finish the reveal with an egg map so the user can see spacing at a glance:

```
Egg map
  ¶ <where>   🥚⚪⚪ <source>   "<short phrase>"
  ¶ <where>   🥚🥚⚪ <source>   "<short phrase>"
```
 Keep the reveal outside the document so it never gets sent by accident. Close by offering one tweak: dial it subtler, dial it louder, or swap the source. When going louder or subtler, keep the same source and spot if possible so the user can compare levels directly.

## Examples

Grouped by level, because examples pull harder than instructions: calibrate to the level you are writing at, not to the loudest one. Write fresh lines that fit the actual document rather than reusing these.

**🥚⚪⚪ Stealth** (situation-level nods and deep cuts; no famous line survives intact)
- Jurassic Park, follow-up: "The team was so focused on whether we could add the extra renditions that the question of whether we should got a bit lost."
- Star Wars, root-cause email: "One small flaw in a single line is enough to take down the whole sync."
- Office Space, reminder: "Flagging this now so it doesn't turn into a cover-sheet situation later."

The most quotable lines in any source cannot be Stealth, because everyone knows them. For Stealth, reach for the shape of a scene, a minor character's phrasing, or a plot situation that mirrors the document's own.

**🥚🥚⚪ Wink** (a recognizable phrase shape, rebuilt around real content)
- The Office, follow-up: "No need to declare bankruptcy over it, but a quick update would be great."
- The Matrix, mistake: "It seems we took the wrong pill on the initial data export. Here is the correct spreadsheet."
- Jaws, capacity warning: "We're going to need a bigger boat for this one, as the full sync could take days."

**🥚🥚🥚 Obvious** (famous line nearly intact; only on request)
- Lord of the Rings, kickoff: "One does not simply walk into a Q4 planning meeting without a solid deck."
- Gladiator, OOO: "I am out of the office until Monday. Are you not entertained? If not, please contact [Colleague]."
- Scooby-Doo, mistake: "We would have gotten away with it too, if it weren't for that meddling typo in row 4."

**Too loud at any level (avoid):** "As Michael Scott from The Office would say..." This names the source and stops the message to tell a joke, so the double read is gone.

When labeling the reveal, grade honestly. If a line you meant as Stealth uses a famous phrase, label it Wink and say why.
