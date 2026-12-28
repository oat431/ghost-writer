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
version: "1.0"
status: "Approved"
created: 2026-12-28
last_updated: 2026-12-29
tags: [b1, product-brief, ghost-writer]
---

# B1 · Product Brief: Ghost Writer

> **In one line:** it interviews me, writes a draft from my answers, and I review and change it until I would sign it.
>
> **Approved by Panomete on 2026-12-29.** Later changes go in the document history.

## 0. The idea in the original words

> "you give us a set of question and then we answer them and you create the long journal for us […] this is a potential for further writing assistant, move up from the bg3 after session to the real writing piece"
>
> "to go to the harness we need to keep it simple, like a skill for interview, then writing, then review, then final writing piece"
>
> "you write the story for me by interviewing me, I am review your writing, refine little bit and then claim to my own"
>
> Panomete, 2026-12-28 (spelling lightly corrected)

## 1. Problem and who has it

- **Problem:** I experience a lot and want to write about it, but so much is in my head at once that I don't know what to write first. So I mostly keep it to myself, and by the next day it is forgotten. (Panomete, 2026-12-28, reworded. Films are one example, and the topic he talks about most.)
- **Who has it:** Panomete. One user. Nobody else has been asked, so nobody else is claimed.
- **Today's workaround:** for films, write the review alone in about 30 minutes and post it in a Discord thread. For most other things, nothing: it gets forgotten.
- **What is not a problem:** time. It may take longer than writing alone.
- **What matters most:** finished pieces. Becoming a better writer is a welcome by-product.
- **Why now:** the interview way already worked once, on a private game journal. No deadline. Curiosity and learning are valid reasons here.
- **If we do nothing:** the existing `artificium` writing skills still work. Little is lost, which is why the first step has to be small.

### Evidence

| What we know | Kind |
|---|---|
| Two long game-session chronicles exist, built from the players' short raw notes (August 2026) | Strong: it happened |
| They were made by interview | Panomete's account. The original chat was not found |
| The writing vault holds 34 how-to files (about 26,000 words). It is not where the reviews were written, so it says little about how many get finished | Strong for the guides |
| Five complete film reviews by Panomete, collected in the writing vault, with more to come | Strong: they were written without this method |
| Most experiences are never written down and are forgotten the day after | Medium: Panomete's description of his own habit |
| An audit of the oldest of the five praised the voice. It missed a weakness, specific scenes and a reason for the score. Of the four later reviews, two name a clear weakness | Strong, but a small sample |
| Interviewing will work as well for a review as it did for a game journal | **Assumption. This is the one that would sink the idea** |

**What this suggests:** the hard part is before the writing: remembering, and choosing where to start. That is what the interview is for. Films are the easy case, because Panomete already finishes those alone, so a good film review proves the flow and the voice, but not yet that the real problem is solved. A draft that loses his voice is worse than no draft.

## 2. Hypothesis, success metric, kill criteria

| Item | Value |
|---|---|
| We believe that | being asked questions soon after an experience, and answering in plain words |
| Will result in | experiences that become finished pieces Panomete is willing to sign, instead of being forgotten |
| Success metric | Finished, signed pieces: **0 today** with this method → **3**: one film, one travel, one food. Checkpoint 2027-02-28 |
| Guardrail | No fact, scene or opinion in the final text that Panomete did not say or approve |
| Kill criteria | Agreed for version 1, checked once after the 3 pieces: fewer than 2 are signed, **or** the questions didn't help Panomete find what he wants to say |
| Result (fill at the end) | |

These criteria judge **version 1 of the method**, not a single interview or draft. Ghost Writer itself is a lifelong project with no end date: if version 1 fails, the method changes or pauses.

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
| Three kinds of piece: film, travel, food | Every kind of writing at once | Games, gear, daily writing, books, essays |
| The review guide and templates that already exist | A new writing guide | Learning the voice from Panomete's own edits |
| Panomete's own pieces | Posting anywhere automatically | Other users |
| Short posts: Facebook first, then a shorter cut for Letterboxd | Long pieces | Blog posts, then online fiction (the long-term goal) |

**Rules for the ghost**

1. It never invents a scene, a quote or an opinion. No answer means a gap or another question.
2. It keeps Panomete's own words where they are good, even the odd ones.
3. Public facts (cast, year, running time) are looked up and shown as looked up.
4. No AI label on the post. If someone asks, the honest answer is yes, AI is used as a writing assistant.
5. Interview answers are personal, so they are never saved in this public repository. They live in the private `panomete_write` vault. Only a signed piece may be published.
6. The game journal stays private. No names, jokes or text from it go into this public repository.

## 7. Roadmap

A milestone opens only when the one before it is closed.

| | Milestone | Done when |
|---|---|---|
| Before | **M0 · Game journal** | Done. It lives on as the `campaign-journal` skill |
| **Now** | **M1 · Three pieces by hand** | One interview each for a film (Dune Part One), a trip and a meal. At least two end in a piece Panomete signs, or we know why not |
| Next | **M2 · The skill** | The questions that worked are written down as one skill in `skills/`, with a pack each for film, travel and food. Dune Part Two and Part Three are written with it and signed |
| Later | **M3 · More kinds** | A fourth kind works by changing only the pack: questions, template and checklist |
| Later | **M4 · The plugin** | The skills install together as one package |
| Later | **M5 · The harness** | The final goal: help with any kind of writing. Starts when a trigger below is met |
| Later | **M6 · Online fiction** | Gets its own brief first, see §13 |

**The knowledge base:** Panomete will create a separate repository for writing knowledge and keep it growing. It covers every kind of writing, and the film pack comes first. Because it is never finished, each M1 piece waits only for its own pack. There is no fixed order: whichever pack and experience are ready first goes first.

| Where | What lives there |
|---|---|
| Knowledge repository (to be created) | What to know: guides, questions, templates and checklists, one pack for each kind of writing |
| This repository, `skills/` | What to do: the flow, which loads a pack |

The film, travel and food packs exist as first drafts (2026-12-29), for now in the private `panomete_write` vault under `packs/`. They move to the knowledge repository when it exists. No raw answers move with them.

**Triggers for the harness:** the skill is in regular use, **and** at least one of these hurts: pieces get lost between steps, the same manual step is repeated every time, or the steps need different models or agents.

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

None right now.

### Answered on 2026-12-28

| # | Decision |
|---|---|
| Q1 | Finished pieces matter more. Better writing is a by-product |
| Q2 | Facebook first, because it is closest to the Discord threads used today. Letterboxd gets a shorter version |
| Q3 | Kill criteria agreed for version 1. The project is lifelong, and its final goal is a writing harness |
| Q4 | The Dune trilogy, after the writing knowledge is ready |
| Q5 | No AI label on posts. An honest answer to anyone who asks |
| Q6 | Skills live in this repository under `skills/`, with a backup in `hermes_config_backup` and a row in the skill routing table. This repository is the original, the backup is a copy |
| Q7 | The name stays. Growth path: skill, then plugin, then harness. At the plugin step, check the clash with the existing `/ghost-writer:` commands (§10) |
| Q8 | A pass/fail checklist, one for each kind of writing |
| Q9 | There are many reviews. Five are collected, and Panomete will gather more during the long holiday. They serve as voice samples |
| Q10 | No limit to film: the knowledge base covers all writing and keeps growing. The film pack comes first |
| Q11 | In order: Dune Part One, Part Two, Part Three |
| Q12 | The revised flow in §13 is agreed as flow version 1 |
| Q13 | The writing guides and templates move from the writing vault to the new knowledge repository. The vault was only a temporary place |
| Q14 | No, that is only one example. The real problem is in §1: many experiences, no idea where to start, then forgotten |
| Q15 | About 30 minutes for a film review. Taking longer with this tool is fine |
| Q16 | Yes. The second kill criterion is now "the questions didn't help me find what I want to say" |
| Q17 | Two more kinds instead of one small piece: travel and food. They join M1 |
| Q18 | In the `panomete_write` Obsidian vault, for now. It is local and has no git remote. It must stay private |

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

### Flow version 1 (agreed 2026-12-28)

| # | Step | Who | In M1? |
|---|---|---|---|
| 1 | Say what happened and where it will be posted | Panomete | Yes |
| 2 | Load the **pack** for that kind of writing, and look up the facts | Ghost | Facts only |
| 3 | Interview: template questions first, then questions inspired by other people's reviews. Stops when the "must cover" list is full | Both | Yes |
| 4 | Draft, from the answers only | Ghost | Yes |
| 5 | Check against the list, improve the wording, then fix typos. Two rounds at most | Ghost, checking apart from writing | Yes, by hand |
| 6 | Choose a picture, if the post needs one | Ghost suggests, Panomete picks | No |
| 7 | Decide | Panomete | Yes |

**A pack** holds what changes between kinds of writing: questions, template and checklist (the "must cover" list). The flow stays the same, so a new kind means a new pack, not a new tool.

**How step 1 works:** Panomete doesn't need to know what to write about.

1. Tell it everything in any order, in plain words, the same day if possible.
2. The ghost sorts it into two or three possible stories, using only what was said.
3. Panomete picks one. The rest is kept for another day.

**Step 7 has four ways out:** sign it · fix the wording (step 5) · something is missing, answer one or two more questions (step 3) · wrong angle, start again (step 1).

**No limit on drafts.** Panomete decides when to stop a piece, for example because it isn't working or isn't his style. The answers are kept. (A limit of three drafts was suggested and declined.)

### What changed from the first version, and why

| Change | Reason |
|---|---|
| Other people's reviews are read only after the first answers | Their opinions would leak into ours. They may inspire a question, never a sentence |
| A pass/fail checklist that quotes the text, instead of a score, one per kind of writing | An AI score is unreliable, and chasing it can polish the voice away |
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
| 0.3 | 2026-12-28 | Draft | product-manager (Manager) | Q1 to Q8 answered. Dune trilogy, kill criteria for version 1, plugin milestone, film pack. New: Q9 to Q12 |
| 0.4 | 2026-12-28 | Draft | product-manager (Manager) | Q9 to Q12 answered. Problem and evidence corrected after reading five finished reviews. Flow version 1 agreed. Separate knowledge repository. New: Q13 to Q15 |
| 0.5 | 2026-12-28 | Draft | product-manager (Manager) | Q13 to Q15 answered. The problem is now in Panomete's own terms: not knowing where to start, then forgetting. Interview answers stay private. New: Q16 to Q18 |
| 0.6 | 2026-12-28 | Draft | product-manager (Manager) | Q17 and Q18 answered. M1 is now three pieces: film, travel and food. Raw answers live in a private vault. Q16 is still open |
| 0.7 | 2026-12-28 | Draft | product-manager (Manager) | Q16 answered: second kill criterion replaced. No limit on drafts, Panomete decides when to stop |
| 1.0 | 2026-12-29 | Approved | Panomete | Approved, including the points that were marked as proposed. First drafts of the three packs written |
