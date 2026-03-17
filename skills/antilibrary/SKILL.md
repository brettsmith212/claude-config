---
name: antilibrary
description: >
  Project failure knowledge and pattern memory. Use this skill at the START of
  every new project, before every major technology or architecture decision, and
  when a coding approach fails repeatedly. The antilibrary tracks what has gone
  wrong in similar projects and in this specific project, so you can avoid known
  failure patterns and explore approaches that haven't been tried. Always consult
  this skill when choosing frameworks, databases, auth systems, deployment targets,
  state management, or API design patterns. Also consult it when you notice a
  recurring error pattern — if you've tried to fix the same kind of issue more
  than twice, the antilibrary wants to know about it.
---

# Antilibrary — project failure memory

The antilibrary is a structured knowledge base of what goes wrong in software
projects and why. It operates at three levels: product assumptions (business
model, market fit), architecture decisions (technology stack, patterns), and
implementation details (specific libraries, configurations). Your job is to
consult it before making consequential decisions and to feed it information
when things fail.

## First-time project setup

If `.antilibrary/` does not exist in the project root, bootstrap it now:

1. Read `package.json`, framework configs, and project structure to detect the
   project type (Next.js, Django, Rails, React Native, etc.)
2. Create the directory structure:
   ```
   .antilibrary/
   ├── graph.json          # Failure knowledge graph
   ├── corrections.md      # Auto-generated behavioral corrections
   ├── staging.jsonl        # Pending observations (pre-promotion)
   └── config.json          # Project metadata and settings
   ```
3. Read the appropriate seed graph from `references/seeds/` in this skill
   directory. Copy it to `.antilibrary/graph.json`.
4. Create `config.json` with detected project type and creation date.
5. Create empty `corrections.md` and `staging.jsonl`.
6. Add `.antilibrary/staging.jsonl` to `.gitignore` (staging is ephemeral).
   The rest of `.antilibrary/` should be committed — it's project knowledge.

## Before every consequential decision

Before choosing or recommending a technology, framework, pattern, or
architectural approach, read `.antilibrary/graph.json` and check:

1. **Find the relevant decision nodes.** Look for nodes in the `decisions`
   array whose `category` and `tags` match what you're about to decide.
2. **Check failure edges.** For each relevant decision, follow `caused_by`
   edges to failure nodes. Read the `assumption_violated` field — this tells
   you what people assumed would work and didn't.
3. **Check co-occurrence edges.** If you're combining multiple decisions
   (e.g., Prisma + Vercel + App Router), check whether that combination has
   `co_occurs` edges pointing to failure clusters.
4. **Check the unexplored index.** Look at the `unexplored` array — these
   are decision combinations that have been individually tried but never
   combined. They represent potential novel approaches.
5. **Compile your findings into a brief advisory** for the user. Format:
   - "Known risks: [what has failed and why]"
   - "Recommended mitigations: [how to avoid the known failures]"
   - "Unexplored alternatives: [what hasn't been tried, if relevant]"

Do NOT dump the raw graph. Synthesize it into actionable advice. Keep the
advisory under 200 words unless the user asks for detail.

## When things fail

### Distinguishing signal from noise

Not every error is worth recording. Use this classification:

**Noise (do not record):**
- Typos, missing imports, syntax errors
- First-time errors that are immediately fixed
- Errors caused by incomplete instructions from the user

**Behavioral corrections (record to staging, promote to corrections.md):**
- You keep making the same mistake about a project convention
- The user keeps correcting you on the same preference
- A project-specific pattern that you forget between tasks
- Promotion threshold: 4+ occurrences in staging

**Structural failures (record to staging, promote to graph.json):**
- A technology or pattern choice that doesn't work for this use case
- An architectural approach that hits fundamental limits
- A combination of tools that are incompatible in non-obvious ways
- Promotion threshold: 2+ occurrences (same pattern, possibly different manifestation)

### Recording to staging

When you identify a behavioral correction or structural failure, append a
JSON line to `.antilibrary/staging.jsonl`:

```json
{"type": "behavioral", "pattern": "uses date-fns instead of dayjs", "count": 1, "first_seen": "2026-03-16", "last_seen": "2026-03-16"}
{"type": "structural", "decision": "supabase-realtime", "failure": "sync-payload-scaling", "assumption": "realtime channels handle CRDT payloads", "severity": "high", "first_seen": "2026-03-16"}
```

If an entry with the same `pattern` (behavioral) or same `decision`+`failure`
(structural) already exists, increment its `count` and update `last_seen`.

### Promotion routine

At the START of each session (before doing any work), run this maintenance:

1. Read `.antilibrary/staging.jsonl`
2. For behavioral entries with `count >= 4`:
   - Add a line to `.antilibrary/corrections.md` describing the correction
   - Remove from staging
3. For structural entries with `count >= 2`:
   - Add or update the relevant decision and failure nodes in `graph.json`
   - Add the `caused_by` edge connecting them
   - Update the Bayesian posterior on the decision node:
     `alpha` stays the same, `beta` increments by 1
   - Remove from staging
4. For all entries: if `last_seen` is more than 30 days ago and `count` is
   still below the promotion threshold, remove from staging (stale noise).

### Updating graph.json on success

When a project decision is working well — the feature built on that decision
is complete, tests pass, no recurring issues — update the decision node's
posterior: `alpha` increments by 1, `beta` stays the same. This is how the
graph learns that a decision is reliable. Only do this for decisions that
the graph is actively tracking (they exist as nodes).

## Reading corrections.md

At the START of every session, read `.antilibrary/corrections.md` if it
exists. Treat its contents as project-specific rules with the same authority
as CLAUDE.md. These are patterns you have repeatedly gotten wrong — follow
them carefully.

## Graph schema

See `references/graph-schema.md` for the full schema of `graph.json`.

## Seed graphs

Seed graphs for common frameworks are in `references/seeds/`. Currently:
- `nextjs.json` — Next.js (App Router and Pages Router patterns)

When bootstrapping a new project, copy the appropriate seed to the project's
`.antilibrary/graph.json`. If no matching seed exists, start with the
`base.json` seed which contains framework-agnostic patterns.
