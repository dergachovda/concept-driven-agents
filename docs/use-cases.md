# Use Cases

Concrete examples of the concept-driven agents pattern in practice.
Each example shows: the manifest (stable concept) and the kind of skill an agent derives from it.

---

## 1. LLM Wiki

**The concept** — maintain a personal knowledge base of notes and research findings.
The manifest is the single-page spec an agent needs to operate the full lifecycle: ingest raw notes, query content, lint consistency, update entries.

**Manifest sketch:**
```
Goal: maintain a structured, queryable knowledge base of LLM concepts.
Success: any raw note can be ingested; any topic can be queried; the index stays consistent.
Constraints: raw source files are never modified; every entry follows a consistent structure;
             changes are logged append-only.
Out of scope: specific directory names, file formats, tooling choices.
```

**Derived skill (example):** an `AGENTS.md` with `ingest / query / lint / update` workflows
tailored to the current repo's folder structure and available tools.

**Why it works as a manifest:** the goal (queryable KB) and constraints (never touch raw, consistent structure)
are stable across any repo, model, or toolset. The implementation — which folders, which markdown schema, which commands — is always local context.

> Reference: [Karpathy's llm-wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — the original inspiration for this pattern.

---

## 2. Git Clone with Identity

**The concept** — clone a repository and automatically configure the correct local git identity,
without touching the global git config.

**Manifest sketch:**
```
Goal: clone a repo and set the correct local git user identity for it.
Success: after cloning, `git config user.name` and `git config user.email` are set locally
         to the identity matching the repo's host; global config is untouched.
Constraints: never modify global git config; identity selection must be deterministic
             (host-based auto-select when unambiguous, otherwise prompt once).
Out of scope: SSH key management, credential storage, repository hosting configuration.
```

**Derived skill (example):** a PowerShell or Bash script that reads named identities from
`~/.git-toolkit/config`, matches by hostname, and runs `git config --local` after cloning.
On a different machine with different tooling, the same manifest produces a different script —
same outcome, different implementation.

**Why it works as a manifest:** the goal (right identity, local scope) and constraints
(never touch global) are universal. The config file format and script language are local details.

---

## 3. IPD Workflow

**The concept** — a lightweight, repo-local work-tracking workflow where every work item
follows a three-stage lifecycle: Idea → Plan → Decision (ADR), all sharing one atomic ID.

**Manifest sketch:**
```
Goal: track work items through Idea → Plan → Decision stages within the repository itself,
      with a shared atomic ID per work item.
Success: any work item can be traced from initial idea to architectural decision;
         the log stays consistent; IDs never collide or get reused.
Constraints: IDs are claimed atomically before use; raw ideas are never deleted;
             every commit referencing an item includes its NNNN ID.
Out of scope: external issue trackers, project management tools, team processes.
```

**Derived skill (example):** an `init-ipd` skill that scaffolds `docs/ideas/`, `docs/plans/`,
`docs/decisions/`, a `log.md` index, and an atomic counter — with file templates and
agent rules tailored to the current repo's conventions.

**Why it works as a manifest:** the lifecycle (Idea→Plan→Decision) and ID constraints
(atomic, never reused) are the stable concept. Whether the counter lives in a file, a lock script,
or is simulated by the agent — that's implementation.

---

## Pattern Summary

| Concept | Stable part (manifest) | Ephemeral part (derived skill) |
|---------|----------------------|-------------------------------|
| LLM Wiki | goal + consistency constraints | folder names, markdown schema, CLI commands |
| Git Identity | local-only + host-matching rule | config format, script language, tool calls |
| IPD Workflow | lifecycle stages + atomic ID rules | directory structure, templates, counter mechanism |

In every case: **the manifest travels; the skill stays local.**
