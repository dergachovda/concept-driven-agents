# Concept-Driven Agents — Manifest

> Version: 1.0 | Date: 2026-05-04

---

## What

A **concept manifest** is a short, stable document that describes the *intent* and *shape* of an agent workflow — without encoding any implementation details.

An agent reads the manifest and derives a concrete skill suited to its current context (model, repo, tooling, constraints).

---

## Why

Skill files are implementation artifacts. They encode assumptions:
- Which tools are available
- How the repo is structured
- What the model can do

These assumptions expire. Models improve. Repos change. Skill files rot.

A concept manifest encodes none of this. It describes **what outcome you want** and **why it matters**. The implementation is always freshly derived.

This is IoC applied to agent workflows:
> *Don't inject a skill. Inject a concept. Let the agent resolve the implementation.*

---

## Shape of a Good Manifest

A manifest is not a prompt. It is not a checklist. It is a **contract**.

It should answer:
1. **What is the goal?** — one sentence, unambiguous
2. **What does success look like?** — observable outcome, not steps
3. **What are the constraints?** — things that must always be true
4. **What is out of scope?** — prevents implementation drift

It should NOT contain:
- Tool names or CLI commands
- File paths or repo-specific references
- Step-by-step instructions
- Anything that would be wrong in a different context

---

## How an Agent Uses a Manifest

1. Read the manifest.
2. Inspect the current context (repo structure, available tools, model capabilities).
3. Generate a skill implementation that satisfies the manifest contract.
4. The implementation is context-specific and disposable — regenerate when context changes.

---

## Lifecycle

```
write manifest (once, stable)
      ↓
agent derives skill (per context, on demand)
      ↓
context changes → agent re-derives skill
      ↓
manifest never changes (unless the concept changes)
```

The manifest is the source of truth. The skill is a cache.

---

## Example

**Manifest** (stable):
> Goal: maintain a personal knowledge base of LLM concepts.
> Success: any note can be ingested, any concept can be queried, the index stays consistent.
> Constraints: raw sources are never modified; all entries follow a consistent structure.
> Out of scope: specific file formats, directory names, tooling choices.

**Derived skill** (context-specific, ephemeral):
> A concrete AGENTS.md with ingest/query/lint/update workflows, tailored to the current repo structure and tooling.

---

## Constraints for This Pattern

- A manifest must be readable by a human in under 2 minutes.
- A manifest must be readable by an agent without additional context.
- Implementation details belong in the derived skill, never in the manifest.
- When a manifest changes, all derived skills should be considered stale.
