---
title: "B1 Product Brief"
document_type: Product Brief
kit_chapter: B1
from_tier: 1
owner_persona: product-manager
reviewer_persona: [project-manager]
reads: []
project_name: "Ghost Writer"
tier: "1"
context: "product"
version: "0.1"
status: "Draft"
created: 2026-12-28
last_updated: 2026-12-28
tags: [b1, product-brief, ghost-writer]
---

# B1 · Product Brief: Ghost Writer

> **In one line:** it interviews me, writes a draft from my answers, and I review and change it until I would sign it.
>
> **How to read this draft:** `[?]` is an open question. *(proposed)* is a suggestion Panomete has not agreed to yet.

## 0. The idea in the original words

> "you give us a set of question and then we answer them and you create the long journal for us […] this is a potential for further writing assistant, move up from the bg3 after session to the real writing piece"
>
> "to go to the harness we need to keep it simple, like a skill for interview, then writing, then review, then final writing piece"
>
> "you write the story for me by interviewing me, I am review your writing, refine little bit and then claim to my own"
>
> Panomete, 2026-12-28 (spelling lightly corrected)

## 1. Problem and who has it

- **Problem:** I have things to say about what I watch, play and live through, but few of them become a finished piece. `[?]` This is our reading of the idea, to be confirmed.
- **Who has it:** Panomete. One user. Nobody else has been asked, so nobody else is claimed.
- **Today's workaround:** write alone from a blank page, or don't write.
- **Why now:** the interview way already worked once, on a private game journal. No deadline. Curiosity and learning are valid reasons here.
- **If we do nothing:** the existing `artificium` writing skills still work. Little is lost, which is why the first step has to be small.

### Evidence

| What we know | Kind |
|---|---|
| Two long game-session chronicles exist, built from the players' short raw notes (August 2026) | Strong: it happened |
| They were made by interview | Panomete's account. The original chat was not found |
| The writing vault holds 34 how-to files (about 26,000 words) and one new finished piece since the examples were added on 23 and 24 August 2026 | Strong for that vault. Pieces published elsewhere are not counted `[?]` |
| An audit of an earlier film review praised the voice. It missed a weakness, specific scenes and a reason for the score | Strong, but one review only |
| Interviewing will work as well for a review as it did for a game journal | **Assumption. This is the one that would sink the idea** |

**What this suggests:** knowledge about writing is not what is missing. The missing part is getting the material out, and three of the audit's findings are things an interviewer can simply ask for.

## 2. Hypothesis, success metric, kill criteria

| Item | Value |
|---|---|
| We believe that | being interviewed first, then editing a draft, instead of starting from a blank page |
| Will result in | more finished pieces that Panomete is willing to sign |
| Success metric | Finished, signed reviews: **0 today** with this method → **3 by 2027-02-28** *(proposed)* |
| Guardrail | No fact, scene or opinion in the final text that Panomete did not say or approve |
| Kill criteria | After 3 interviews, fewer than 2 pieces are signed, **or** editing the draft feels like more work than writing it alone *(proposed)* |
| Result (fill at the end) | |

If it stops, nothing is wasted: the good questions move into the existing `creative-writing` skill.

## 3. Kit tailoring

| Field | Value |
|---|---|
| Tier | **1**. One user, and we are still testing whether it works |
| Context | product (personal) |
| Chapters used | B1 only. `AGENTS.md` follows when there is something to build |
| Sections added above the tier | §5 Scope and §7 Roadmap, because the idea came with milestones. §10 Landscape, because Panomete asked whether it already exists |
| Skipped | Everything else in the kit |
| Standards profile | none |
| Move to T2 when | the success metric is met and we decide to build more than one skill |

## 5. Scope

**The flow:** interview → draft → review → final piece.

| Step | Who | Leaves behind |
|---|---|---|
| 1. Interview | It asks one question at a time and follows up on vague answers | The answers, saved word for word |
| 2. Draft | It writes, using only the answers. Gaps stay marked | A draft |
| 3. Review | Panomete reads and changes it | Notes and edits |
| 4. Final | Panomete says "this is mine" | The signed piece |

| In scope (now) | Out of scope | Later |
|---|---|---|
| One skill that covers the four steps | An app, a website, a database, voice input | A harness |
| One kind of piece: the film review | Every kind of writing at once | Games, gear, books, essays |
| The review guide and template that already exist | A new writing guide | Learning the voice from Panomete's own edits |
| Panomete's own pieces | Posting anywhere automatically | Other users |

**Rules for the ghost**

1. It never invents a scene, a quote or an opinion. No answer means a gap or another question.
2. It keeps Panomete's own words where they are good, even the odd ones.
3. Public facts (cast, year, running time) are looked up and shown as looked up.
4. The game journal stays private. No names, jokes or text from it go into this public repository.

## 7. Roadmap

A milestone opens only when the one before it is closed.

| | Milestone | Done when |
|---|---|---|
| Before | **M0 · Game journal** | Done. It lives on as the `campaign-journal` skill |
| **Now** | **M1 · One film review by hand** | One interview about one film, no new tool, ends in a piece Panomete signs, or we know why not |
| Next | **M2 · The skill** | The questions that worked are written down as one skill, and it reaches 3 signed reviews |
| Later | **M3 · Other kinds** | A second kind works by changing only the questions |
| Later | **M4 · The harness** | Built only if a trigger below is met |

**Triggers for the harness** *(proposed)*: the skill is in regular use, **and** at least one of these hurts: pieces get lost between steps, the same manual step is repeated every time, or the steps need different models or agents.

## 10. Does it already exist?

**Yes.** Interview → draft → review is a known pattern, both as products and as open-source skills. Checked on 2026-12-28 on the makers' own pages and repositories. None of them was installed or tried.

| Alternative | What it does | What is missing for us |
|---|---|---|
| [nadiem99/claude-writing-skills](https://github.com/nadiem99/claude-writing-skills) (MIT, 5★) | **The closest.** Interview, outline, draft, coach, edit, source check. Works on an Obsidian vault and keeps voice notes | Made for argued essays. Its files don't mention film or Thai |
| [estruyf/ghostwriter-agents-ai](https://github.com/estruyf/ghostwriter-agents-ai) (MIT, 18★) | Interviewer, writer, reviewer and voice agents. The interviewer has a "Review/Analysis" type | That type is about tests and metrics, which suits products more than films |
| [simonediroma/claude-ghost-writer](https://github.com/simonediroma/claude-ghost-writer) (MIT, 2★) | A Claude plugin for whole books, with hostile critique. The language can be set | Has six genres, and review isn't one. **Uses our name:** its commands start with `/ghost-writer:` |
| [mblode/agent-skills](https://github.com/mblode/agent-skills), `ghostwriter` (MIT, 276★ for the whole set) | Drafts and critiques in a stored personal voice | No interview step |
| [LaRédac](https://laredac.ai/en) (paid plans from $15 a month) | Interviews, follows up, writes three versions | LinkedIn posts only |
| [Memoir](https://memoir.bot/), [Autobiographer](https://www.ever-journal.com/blog/best-life-story-apps) and similar | AI interviews a person and writes their life story | Life stories only |
| Panomete's own `artificium` skills | `campaign-journal`, `creative-writing` and `writing-practice-audit` cover most of the flow | A deep interview for reviews, saved answers, and one flow from start to end |

**Our angle:** not a new idea, a better fit. Thai first, Panomete's own review guide, and questions aimed at what the audit found missing. We found no interview tool for film reviews in Thai, but the search was short, so read that as "not found", not "doesn't exist".

**Borrow, don't rebuild:** one question at a time, pushing back on vague answers, and voice notes that grow from good paragraphs. If text is copied from an MIT project, its licence notice comes along.

## 11. Open questions

| # | Question | Who | Blocks |
|---|---|---|---|
| Q1 | What matters more: finished pieces, or becoming a better writer? | Panomete | §1, §2, and how much the ghost may write |
| Q2 | Who reads the reviews, and where are they published? | Panomete | M1, tone and language |
| Q3 | Are the target (3 by 2027-02-28) and the kill criteria right? | Panomete | §2 |
| Q4 | Which film goes first? | Panomete | M1 |
| Q5 | When a piece is public, do we say that AI helped? | Panomete | Before the first publication |
| Q6 | Where does the skill live: this repository, `artificium`, or here with `artificium` loading it? | Panomete, with `main` | M2 |
| Q7 | Keep the name, if this is ever published as a plugin? | Panomete | Only publishing |

## Document history

| Version | Date | Status | Author | Change |
|---|---|---|---|---|
| 0.1 | 2026-12-28 | Draft | product-manager (Manager) | First draft from the idea, with a check of what exists |
