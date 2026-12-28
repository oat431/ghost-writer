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
version: "0.2"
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
| Sections added above the tier | §5 Scope and §7 Roadmap, because the idea came with milestones. §10 Landscape, because Panomete asked whether it already exists. §13 Concept of operations, because the workflow needed a home |
| Skipped | Everything else in the kit |
| Standards profile | none |
| Move to T2 when | the success metric is met and we decide to build more than one skill |

## 5. Scope

**The flow in short:** interview → draft → review → final piece. The full version is in §13.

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
| Short posts: Facebook, Letterboxd | Long pieces | Blog posts, then online fiction (the long-term goal) |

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
| Later | **M5 · Online fiction** *(place in the order proposed)* | Gets its own brief first, see §13 |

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
| Q2 | Partly answered: short posts on Facebook or Letterboxd. Which one for the first review? *(proposed: Facebook)* | Panomete | M1, tone and length |
| Q3 | Are the target (3 by 2027-02-28) and the kill criteria right? | Panomete | §2 |
| Q4 | Which film goes first? | Panomete | M1 |
| Q5 | When a piece is public, do we say that AI helped? | Panomete | Before the first publication |
| Q6 | Where does the skill live: this repository, `artificium`, or here with `artificium` loading it? | Panomete, with `main` | M2 |
| Q7 | Keep the name, if this is ever published as a plugin? | Panomete | Only publishing |
| Q8 | Check the draft with a score, or with a pass/fail checklist? *(proposed: checklist)* | Panomete | M1, step 5 of §13 |

## 13. Concept of operations

How a piece gets made. This is the full picture; M1 tests only part of it.

### Panomete's workflow, first version (2026-12-28)

1. I say what I experienced: a trip, a film I just watched, a feeling I want to write about.
2. Depending on that, it loads a writing skill: travel blogger, movie reviewer, daily writing and so on.
3. Each skill has its own templates and questions. Before the interview it sweeps the internet for the topic, such as reviews and the film's background, and makes extra questions from what it finds.
4. I answer, and I may ask "what else do you need to ask me?" The extra questions come after the template questions.
5. A post normally needs a picture, so it finds images for the piece. Perhaps another skill.
6. It writes a draft from my answers. Then come typos, better wording and fewer repeats. A scorer gives a score, and other skills help to raise it.
7. When the piece meets its criteria (a film review needs an opinion on story, production and so on) and the score is good enough, I decide. Minor problem: back to step 6. Critical problem: back to step 1.

### Revised flow *(proposed)*

| # | Step | Who | In M1? |
|---|---|---|---|
| 1 | Say what happened and where it will be posted | Panomete | Yes |
| 2 | Load the **pack** for that kind of writing, and look up the facts | Ghost | Facts only |
| 3 | Interview: template questions first, then questions inspired by other people's reviews. Stops when the "must cover" list is full | Both | Yes |
| 4 | Draft, from the answers only | Ghost | Yes |
| 5 | Check against the list, improve the wording, then fix typos. Two rounds at most | Ghost, checking apart from writing | Yes, by hand |
| 6 | Choose a picture, if the post needs one | Ghost suggests, Panomete picks | No |
| 7 | Decide | Panomete | Yes |

**A pack** holds what changes between kinds of writing: questions, template and "must cover" list. The flow stays the same, so a new kind means a new pack, not a new tool.

**Step 7 has four ways out:** sign it · fix the wording (step 5) · something is missing, answer one or two more questions (step 3) · wrong angle, start again (step 1).

### What changed, and why *(proposed)*

| Change | Reason |
|---|---|
| Other people's reviews are read only after the first answers | Their opinions would leak into ours. They may inspire a question, never a sentence |
| A pass/fail checklist that quotes the text, instead of a score | An AI score is unreliable, and chasing it can polish the voice away |
| "Must cover" is set before the interview, not at the end | The same list drives the questions and checks the draft |
| Wording first, typos last | Rewording creates new typos |
| The picture comes after the draft | It should fit the text. Own photos for travel; for films, official material with credit, after checking that it may be used |
| A third way back, "answer more" | Expected to be the most common case |

### Long-term goal: online fiction

It shares the interview, but it is a different product. A review must never invent, and fiction has to. It also needs memory of characters and plot across chapters, which is where a harness would earn its place. It doesn't shape the first version.

## Document history

| Version | Date | Status | Author | Change |
|---|---|---|---|---|
| 0.1 | 2026-12-28 | Draft | product-manager (Manager) | First draft from the idea, with a check of what exists |
| 0.2 | 2026-12-28 | Draft | product-manager (Manager) | Added the workflow (§13), short posts first, online fiction as the long-term goal, Q8 |
