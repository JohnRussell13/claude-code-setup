# How I build with agents

I'm Aleksandar Grahovac, a data and AI engineer. In 2025–2026 at Spiio (IoT soil sensors), I wrote almost all the code in the repos I own through Claude Code sessions: about 95% of my commits there carry a Claude co-author trailer. The services run in production: a soil forecasting service, a Claude API service that writes a daily brief for every customer, and an MCP server that gives the whole company read-only access to its data.

The company code is private. This repo shows the setup around it: what the agent is told, how its work gets checked, and how I add a rule when it gets something wrong. The excerpts below come from my own CLAUDE.md files and Claude Code memory, with internal names removed.

## The loop

1. **Issue first.** Every change starts as a GitHub issue. The agent works on a branch and opens a PR. It never commits to `main`.
2. **Context lives in the repo.** Each repo has a CLAUDE.md with the commands, the testing approach, the deploy rules and the data gotchas the agent can't guess.
3. **Review by risk:**
   - small, low-risk changes: the CI gate only (typecheck, lint, format, tests)
   - bigger changes: plus a Claude review in a fresh session that didn't write the code
   - anything touching production data, infrastructure or security: plus I read the diff myself
4. **Deploys are gated on green.** Cloud Build runs the same checks again, and a deploy happens only if they pass. The agent never deploys on its own. My global Claude Code settings soft-deny deploy and project commands against the production GCP project.
5. **Failures become rules.** When an agent gets something wrong, I write the fix down: in CLAUDE.md if it's about the repo, in Claude Code memory if it's about how I work.

I often run several sessions in parallel, each on a separate issue, so they don't touch the same code.

## Example 1: a read-only MCP server

The server connects Claude to more than a dozen company data sources: time-series databases, the app database, BigQuery, billing, support and weather APIs. It's used by developers, sales and customer success. Its CLAUDE.md makes safety a hard rule, not a convention (excerpt):

```markdown
### Read-only is a hard invariant
Every tool is read-only; there is no path that mutates a data source.
Enforce it with whatever mechanism fits the source, defense-in-depth where possible.

- Credentials are read from `process.env` at module load; callers never pass keys
  and keys are never returned in tool output.
- Reject oversized requests (huge window × fine cadence, unbounded scans) before
  they run, with an actionable error that tells the model how to narrow the
  query. Never silently clamp.
- Per-source usage (endpoints, schema, field names, gotchas) goes into the tool
  description, so the model gets it inline.
- Vendored catalogs are synced by CI. Never hand-edit them.
```

The same file has a 10-step checklist for adding a new data source, so a new integration looks like the others whichever session writes it. CI runs typecheck, lint, format and tests on every PR. A daily `npm audit` and a weekly sync job keep the server healthy without anyone remembering to check.

One rule came straight from watching agents use it: they kept probing the database with `SELECT DISTINCT field` to discover which readings exist. So I added a reading catalog to the server and told agents to look readings up there.

## Example 2: deploy rules written after incidents

From the CLAUDE.md of the daily-brief service. Each rule has an incident behind it:

```markdown
Never run `gcloud run deploy`, `gcloud run services update` or
`gcloud builds submit` yourself.

Merge one PR at a time and wait for its deploy to finish before merging the next.
Concurrent builds race on `gcloud run services update`: one aborts with a version
conflict, and whichever finishes last wins traffic, even if it is the older commit.

Memory is 1Gi; do not go back down. A 503 with no `brief.failed` line is an
OOM kill: look for `brief.interrupted`.
```

- **Merge one at a time:** an agent merged three PRs at once, the builds raced, and production ended up on an older commit.
- **The OOM rule:** a headless Chromium leak caused OOM kills that left no error in the logs. I added logging of what a SIGTERM interrupted, capped Chromium at one renderer, raised the memory and wrote down how to recognise it next time.
- The CLAUDE.md once claimed resources that didn't match what was deployed. Now it states what is deployed, because an agent trusts the doc over reality.

## Example 3: rules added after a mistake

Claude Code memory is my log of "the agent did X, so now the rule is Y". A selection:

| What went wrong | Rule now |
|---|---|
| The agent committed straight to `main` | Issue first, then a branch, then a PR |
| A stacked PR merged into a dead branch | No stacked PRs |
| It built a feature that had already been done in parallel | Check the issue isn't already done before starting |
| A write silently overwrote an existing file and test coverage was lost | Check the file doesn't exist before writing |
| A live check left test clients in production | Verify deploys through read or reject paths only |
| It started changing production infrastructure | Advise; I apply infrastructure changes myself |
| It made a product decision inside a code PR | Fix the code, don't make product calls |
| It proposed a "fix" because a forecast scored worse than a flat baseline | Score dry-down forecasts on the right metric first |
| It listed colleagues' PRs as my to-do, and once blamed me for a colleague's commits | Check authorship; know who merges what |
| Session links ended up in PRs and issues | No session links in anything others read |

Each rule loads into every session from then on.

## Example 4: making LLM output trustworthy

The daily brief is generated by the Claude API with forced tool calls and schema-validated output. Schema validation wasn't enough: some briefs passed it but contradicted their own input, like "no rain forecast" when wet days were coming. The fix:

- **Facts come from code, not the model.** Rain totals and threshold status are computed before the call and passed in as data.
- **Contradiction checks.** A brief that contradicts its input is rejected and retried.
- **The brief reports, never instructs.** That's a rule, after it started telling customers what to do.
- **Eval before changing the call.** Variants of the model call are compared on fidelity checks before one ships.

## What I don't have yet

- No hooks of my own; checks run in CI and Cloud Build instead.
- The fresh-context AI review happens in a session, not in CI. Moving it into CI is next.

Contact: aleksandar.g1999@gmail.com · [LinkedIn](https://www.linkedin.com/in/aleksandar-grahovac/)
