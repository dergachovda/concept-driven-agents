# Concept-Driven Agents

> A pattern for working with AI agents without creating hard dependencies on skill implementations.

---

## The Problem

When you store agent skills as files in a repository, you're creating a tight coupling:

- The skill assumes a specific model, tool set, and repo structure.
- When the model changes, the skill may break silently.
- When you move to a new repo, skills don't transfer cleanly.
- Maintaining a library of skills becomes its own engineering burden.

This is the same problem software engineers solved decades ago with **Inversion of Control (IoC)** and **Dependency Injection (DI)** — but we keep re-making it with AI agents.

---

## The Insight

In IoC, you don't hardcode a dependency — you describe a **contract**, and the runtime resolves the implementation.

The same principle applies to agent skills:

> Don't store the *skill*. Store the *concept*. Let the agent derive the skill.

A **concept manifest** is a short, stable document that describes:
- **What** you want an agent to do
- **Why** it matters
- **The shape** of the outcome — not the steps to get there

The agent reads the manifest and generates a skill implementation suited to the current context: current model, current repo, current tooling.

---

## How It Works

```
concept manifest (stable, human-written)
        ↓
   agent reads it
        ↓
skill implementation (ephemeral, agent-generated, context-specific)
```

1. Write a one-page manifest describing your concept (see `CONCEPT.md`).
2. Drop it somewhere the agent can read it (this repo, your wiki, AGENTS.md — anywhere).
3. Ask the agent: *"Read the manifest and create a skill for this repo."*
4. The agent generates a context-appropriate implementation.
5. If the context changes, regenerate. The manifest stays the same.

---

## What This Is Not

- **Not a prompt library** — prompts are also hard dependencies.
- **Not a skill template** — templates still encode implementation assumptions.
- **Not a framework** — there's nothing to install or configure.

It's just a document. The agent does the work.

---

## Inspiration

Andrej Karpathy's [llm-wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — a one-page manifest that defines a knowledge base pattern. From that single document, any agent can scaffold the full workflow: ingest, query, lint, update. The manifest is the stable artifact; the implementation is derived.

---

## This Repository

`CONCEPT.md` is the one-page manifest for this pattern itself.

Read it, share it, point agents at it.
