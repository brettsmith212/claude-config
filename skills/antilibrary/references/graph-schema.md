# Graph schema — graph.json

The failure graph is a JSON file with four top-level arrays: `decisions`,
`failures`, `edges`, and `unexplored`.

## Decision nodes

```json
{
  "id": "prisma-orm",
  "category": "database",
  "tags": ["orm", "typescript", "postgresql", "mysql", "sqlite"],
  "description": "Prisma ORM for database access",
  "alternatives": ["drizzle-orm", "typeorm", "kysely", "raw-sql"],
  "alpha": 84,
  "beta": 40,
  "notes": "Success rate ~0.68. Strong in rapid prototyping. Known issues at scale and in serverless."
}
```

Fields:
- `id`: Unique string identifier, kebab-case
- `category`: One of: `framework`, `database`, `auth`, `deployment`,
  `state-management`, `css`, `api-design`, `realtime`, `payments`,
  `storage`, `testing`, `ci-cd`, `monitoring`, `other`
- `tags`: Array of lowercase keywords for search
- `description`: One-line human-readable description
- `alternatives`: Array of decision IDs that serve the same function
- `alpha`: Bayesian success count (higher = more observed successes)
- `beta`: Bayesian failure count (higher = more observed failures)
- `notes`: Free-text summary of what the graph knows about this decision

The expected success rate is `alpha / (alpha + beta)`. Confidence grows
with `alpha + beta`. A node with alpha=5, beta=2 has less certainty than
one with alpha=84, beta=40, even if the rates are similar.

## Failure nodes

```json
{
  "id": "prisma-connection-pool-serverless",
  "category": "scaling",
  "tags": ["prisma", "serverless", "connection-pooling", "database"],
  "description": "Prisma exhausts database connections in serverless environments",
  "assumption_violated": "Prisma's built-in connection pooling is sufficient for serverless function concurrency",
  "resolution": "Use PgBouncer, Prisma Accelerate, or Neon's connection pooler as an intermediary",
  "severity": "high",
  "frequency": 34
}
```

Fields:
- `id`: Unique string identifier
- `category`: One of: `crash`, `scaling`, `security`, `performance`,
  `compatibility`, `data-loss`, `deployment`, `dx` (developer experience),
  `business-model`, `cold-start`, `other`
- `tags`: Array of lowercase keywords
- `description`: What goes wrong
- `assumption_violated`: The belief that turned out to be false. This is
  the most important field — it's what makes the failure transferable to
  other contexts.
- `resolution`: What fixed it (if known). Can be null.
- `severity`: `high`, `medium`, or `low`
- `frequency`: How many times this failure has been observed

## Edges

```json
{
  "from": "prisma-orm",
  "to": "prisma-connection-pool-serverless",
  "type": "caused_by",
  "confidence": 0.85,
  "context": "Occurs specifically when Prisma is deployed to serverless (Vercel, AWS Lambda)"
}
```

Edge types:
- `caused_by`: A decision caused (or contributed to) a failure
- `co_occurs`: Two failures tend to appear together
- `incompatible`: Two decisions conflict when combined
- `mitigates`: A decision reduces the likelihood of a failure
- `requires`: A decision needs another decision to work properly

Fields:
- `from`: Source node ID (decision or failure)
- `to`: Target node ID (decision or failure)
- `type`: One of the edge types above
- `confidence`: Float 0-1, how certain we are about this relationship
- `context`: When/where this relationship holds (can be null)

## Unexplored combinations

```json
{
  "decisions": ["drizzle-orm", "app-router", "cloudflare-workers"],
  "reason": "Each pair has been tried but all three together have no failure data",
  "potential": "Drizzle's lightweight driver model may avoid the connection pooling issues that Prisma hits on edge runtimes"
}
```

The unexplored array is regenerated whenever the graph is updated. It
identifies combinations of decisions where:
- Each individual decision has been observed (exists as a node)
- The specific combination has never been observed together in a project
- The combination is plausibly useful (the decisions serve different functions)

This is the generative function of the antilibrary — it tells you where
the untested territory is.

## Example: querying the graph

When a user wants to build a Next.js app with real-time features:

1. Find decision nodes: `app-router`, `nextjs`, relevant realtime options
2. Follow `caused_by` edges from each decision to failure nodes
3. Check for `co_occurs` edges between the failures you found
4. Check `incompatible` edges between the decisions being combined
5. Check the `unexplored` array for combinations involving these decisions
6. Synthesize into advice:
   - "App Router + Supabase Realtime has 3 failure records around sync..."
   - "Consider: App Router + Liveblocks (fewer failure records but limits customization)"
   - "Unexplored: App Router + PartyKit (no failure data, potentially interesting)"
