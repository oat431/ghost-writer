# 👻 ghost-writer

A **writing assistant that interviews you first**. It asks, you answer, it writes a draft from your answers, and you edit until the piece is yours.

> 🚧 **Status: idea stage (December 2026).** There is nothing to install or run yet. This repo holds the [product brief](docs/business/B1-Product-Brief.md) while the method is tested by hand, starting with film, travel and food.

## Why

Having something to say is easy. Getting it out of your head and onto a blank page is the hard part.

The idea comes from a Baldur's Gate 3 campaign: after a game session, the players answered a few questions, and the answers became a long journal. This project asks whether the same method works for real writing.

## How it should work

```mermaid
flowchart LR
    I["🎤 Interview<br/>one question at a time"] --> D["✍️ Draft<br/>only from your answers"]
    D --> R["🔍 Review<br/>you read and change it"]
    R -->|"not mine yet"| D
    R -->|"this is mine"| F["📄 Final piece"]
```

| Step | Who does it | What it leaves |
|---|---|---|
| Interview | The assistant asks, and follows up on vague answers | Your answers, word for word |
| Draft | The assistant writes | A draft, with gaps marked |
| Review | You | Your notes and edits |
| Final | You decide when it is done | A piece you would sign |

## Rules for the ghost

1. **It never invents** a scene, a quote or an opinion. No answer means a marked gap or another question.
2. **It keeps your words** where they are good, even the odd ones.
3. **It looks up public facts**, such as cast, year and running time, and shows that it did.
4. **You have the last word.** Nothing is posted automatically.

## Roadmap

A milestone opens only when the one before it is closed.

- [x] **M0 · Game journal:** where the idea started
- [ ] **M1 · Three pieces by hand:** one film (Dune Part One), one trip, one meal, no new tool ← *now*
- [ ] **M2 · The skill:** the questions that worked, written down as one reusable agent skill
- [ ] **M3 · More kinds of writing:** games, gear, daily writing, books, essays
- [ ] **M4 · The plugin:** the skills packaged to install together
- [ ] **M5 · The harness:** the final goal, help with any kind of writing
- [ ] **M6 · Online fiction:** the long-term dream, with its own brief

## Not planned for now

An app, a website, voice input, or automatic posting.

## Similar projects

The interview → draft → review pattern isn't new. If you need something that works today, look at these (I have read about them, not tried them):

- [claude-writing-skills](https://github.com/nadiem99/claude-writing-skills): from interview to final edit, for essays
- [ghostwriter-agents-ai](https://github.com/estruyf/ghostwriter-agents-ai): interviewer, writer and reviewer agents
- [claude-ghost-writer](https://github.com/simonediroma/claude-ghost-writer): a Claude plugin for whole books. Not related to this repo, despite the name

What this project tries differently: Thai first, and starting with film, travel and food. The full comparison is in [§10 of the brief](docs/business/B1-Product-Brief.md#10-does-it-already-exist).

## Documents

| File | What it is |
|---|---|
| [B1 · Product Brief](docs/business/B1-Product-Brief.md) | Problem, success measure, when to stop, scope and open questions |

The document structure comes from [agents-driven-projects-template](https://github.com/oat431/agents-driven-projects-template), at Tier 1 (proof of concept).
