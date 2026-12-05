---
name: decision
description: "Use this skill when the user asks you to start, extend, or record a decision record — ideation around a design problem, architectural choice, trade-off analysis, open question, or a decision that needs long-term awareness. Trigger for prompts like 'take a note on X', 'design note for X', 'let's think through X', 'capture the options for X', 'document this decision', 'explore trade-offs for X', 'start a dnote for X', 'write up the problem of X', 'we should think about X and park it', 'note the constraints around X', 'ideate on X'. Also trigger when the user invokes `/decision`. The skill reads existing records, related Linear tickets, and the repo's TODO.md, researches open questions in parallel via subagents, and writes (or extends) a decision record in `docs/decisions/` — OR, for strategy/process/team-facing content, a Linear document. It batches clarifying questions into ONE up-front round so the user can walk away and return to a finished artifact. Do NOT trigger for quick factual questions (use qsearch or answer directly), for code changes (just do the work), for small one-liners that belong in TODO.md (add the line directly without invoking the skill), for operational status updates on existing Linear tickets, or for creating Linear issues from an existing record's action items (that's the issue skill)."
api_description: "Draft or extend a decision record documenting a problem, options considered, trade-offs, and chosen approach. Writes to docs/decisions/ or a Linear document depending on scope. Researches open questions in parallel and batches clarifying questions into one up-front round."
allowed-tools: Task WebSearch WebFetch AskUserQuestion Glob Grep Read Write Edit mcp__claude_ai_Linear__list_issues mcp__claude_ai_Linear__get_issue mcp__claude_ai_Linear__list_comments mcp__claude_ai_Linear__list_documents mcp__claude_ai_Linear__get_document mcp__claude_ai_Linear__save_document mcp__claude_ai_Linear__list_projects mcp__claude_ai_Linear__get_project mcp__claude_ai_Linear__list_teams mcp__claude_ai_Linear__get_team mcp__claude_ai_Linear__search_documentation
---

# decision

Draft or extend a **decision record** — a living, evolving document that records a problem, the options considered, the reasoning, the chosen approach, and any open questions that may be revisited. Decision records are the canonical surface for long-lived architectural thinking in this workflow. Records start in `status: exploring` and graduate to `status: decided` when the decision is made.

The defining design principles of this skill are:

> **Batch every clarifying question into one up-front round, then run to completion uninterrupted.**
>
> **Persist findings to the decision record as the single source of truth. No parallel work-plan files. No duplicate task representations.**
>
> **Prefer extending an existing record to creating a new one. Duplication erodes the knowledge base.**

The user should be able to kick this off, answer a small batch of up-front questions, walk away, and return to a decision record they can review, edit, and then hand off to the `issue` skill for execution.

## How this fits the broader workflow

```
prompt
  │
  ▼
decision skill  →  decision record (with action items in canonical sections)   ← you are here
  │
  ▼
[HITL gate: human reviews, edits, greenlights the record]
  │
  ▼
issue       →  proposes tickets in chat → confirms with the user → creates tickets
  │
  ▼
Linear: LIN-NNN annotations written back into the record
```

This skill produces the artifact that `issue` consumes. The two skills share no runtime state — the decision record file is the only interface between them. After `decision` finishes, the human reviews and edits the record. Only then does `issue` read it.

## Context on the artifact

A decision record is a markdown file in `docs/decisions/` following the MADR-style convention:

- **Filename:** `nnnn-kebab-slug.md` where `nnnn` is the next serial number in the directory. Check `ls docs/decisions/ | sort -n | tail -1` before creating. New records start with the next available number.
- **Front matter:** YAML block with `title`, `tags` (lowercase, kebab-case where multi-word), `status` (`exploring | decided | superseded | deprecated`), `decision` (one-line TL;DR, filled when status becomes `decided`), `review_date` (YYYY-MM-DD), `related_to` (list of serial numbers), `supersedes` (serial number or empty).
- **Status Log:** table tracking lifecycle transitions with `Status | Date | Author | Related Tickets | Notes`.
- **Template sections:** `## Context`, `## Exploration`, `## Decision`, `## Consequences`, `## Confirmation`. Records may add custom sections like `## Open Questions`, `## Trigger Points`, `## Action items`, `## Upstream References`, `## Related Design Notes`.

New records start in `status: exploring` with the Decision, Consequences, and Confirmation sections empty or carrying `_No decision yet._`. When the decision is made (HITL), the status transitions to `decided` and those sections are populated.

### Slug generation protocol

The filename slug must be:
- **Clearly scoped** — captures the core concern, not a vague umbrella term
- **Reproducible** — different wordings of the same problem should converge on the same slug
- **General enough to survive reframing** — if the solution pivots, the slug should still apply
- **Stable** — once created, never renamed (the serial number is the stable reference anyway)

Heuristic: extract the 2–4 most distinguishing nouns/noun-phrases from the problem statement. Drop verbs, articles, and generic qualifiers. Join with hyphens. Examples:
- "Should we consolidate decisions/ and design-notes/?" → `decisions-dir-consolidation`
- "Which APM tool should we use?" → `select-apm`
- "How should we handle .envrc in repos?" → `envrc-template-pattern`

## Tools declared in allowed-tools

- Parallel subagents — investigate independent web research questions concurrently
- Web search and page fetching — direct research from the main agent when needed
- User clarification — the one-shot batched-clarification mechanism
- File search and reading — scope discovery across `docs/decisions/**`, `docs/TODO.md`, `CLAUDE.md`
- File writing and editing — creating new records and extending existing ones
- Linear MCP read tools — discovering related tickets and existing Linear docs
- Linear document saving (e.g. `save_document`) — for the strategy/process routing path

The `allowed-tools` declaration pre-approves tool *categories*. For scoped file writes, the user should configure Claude Code settings to pre-approve paths (see **Required grants** at the bottom).

## Phase 0 — Preflight

### Verify repo convention

- `docs/decisions/` exists and is writable. If not, stop and ask: "This repo doesn't have `docs/decisions/`. Bootstrap it from the kb convention, or bail?" Do not silently create the directory.
- Read the repo's `CLAUDE.md` / `AGENTS.md` at the root for project-specific HITL policies (especially around git and external dependencies).
- Note whether `docs/TODO.md` exists (it may not — the skill degrades gracefully).

### Permission preflight

Read the Claude Code settings files that may exist (in override order):

1. `~/.claude/settings.json`
2. `.claude/settings.json` (workspace)
3. `.claude/settings.local.json` (local override)

Check `permissions.allow` for entries matching `Write(docs/decisions/**)` and `Edit(docs/decisions/**)`. If either grant is missing, warn the user:

> The following permissions are not pre-approved in your Claude Code settings:
> - `Write(docs/decisions/**)` (needed to create new records)
> - `Edit(docs/decisions/**)` (needed to extend existing records)
>
> Each write will trigger a permission prompt, breaking the walk-away UX.
>
> To fix, add to your settings:
> ```jsonc
> { "permissions": { "allow": ["Write(docs/decisions/**)", "Edit(docs/decisions/**)"] } }
> ```

Offer two options to the user: **Proceed with prompts** / **Bail — I'll configure first**. If the grants are present, skip this entirely.

### Tool availability

If web search, page fetching, parallel subagents, or the Linear MCP tools are unavailable for policy or environment reasons, degrade gracefully: produce a note based on existing context only, and flag in the Status Log that web/Linear/subagent research was skipped.

## Phase 1 — Interpret and route

Restate the prompt in one or two sentences. Be explicit about the kind of design question it is.

Then apply the **routing test** from the asabina kb framework:

- **Code-adjacent** — architecture, implementation, tech stack, APIs, deployment, testing, tooling, developer experience, data model, security patterns → **repo** (`docs/decisions/`)
- **Strategy / process / team** — business strategy, positioning, marketing/GTM, team process, product prioritization rationale, cross-project org decisions → **Linear document** (saved via Linear's document API, e.g. `save_document`)
- **Ambiguous** → flag explicitly; ask in Phase 2 rather than silently defaulting

The kb's key test: *"Does this decision affect how code is written, deployed, or maintained?"* → repo. *"Is this about what to build or how to operate as a team?"* → Linear.

Write out the routing decision explicitly in your Phase 4 "locked decisions" commitment so the user can see and override.

### Rename the session

After interpreting the prompt, rename the session so the user can identify it at a glance (e.g. in a terminal tab). A good name is a 2–4 word summary of the design topic — e.g. "card layout abstraction (decision)" or "VID-123 auth token storage (decision)" if a ticket is related.

If a tool or command is available to rename the session programmatically, use it. Otherwise, suggest the user rename it — but don't block on this. Move on to scope discovery either way.

## Phase 2 — Scope discovery (parallel, read-only)

Fan out read-only queries to discover what already exists. These can run in parallel:

1. **Tag-based note match.** Grep front matter `tags:` lines across `docs/decisions/**/*.md`. Derive candidate tags from the prompt's semantic core. Find notes whose tags overlap. Respect the **too-general guard** (below).
2. **Content match.** Grep note titles and bodies for load-bearing keywords from the prompt.
3. **Linear tickets.** Search for related Linear issues (e.g. `list_issues`) filtered by keyword(s). Capture ticket IDs, titles, state, and project.
4. **Linear documents** (only if Phase 1 leaned Linear-routed). Search for related Linear documents (e.g. `list_documents`) filtered by keyword(s).
5. **TODO.md stubs.** Read `docs/TODO.md` and grep for related lines (look for existing stubs that link to design notes).
6. **Related notes cross-graph.** For each candidate match, check its `## Related Design Notes` section for transitive matches.

### Tag vocabulary handling

- Collect *all* existing tags from front matter across `docs/decisions/**`.
- Compute frequency per tag.
- **Too-general guard:** Any tag appearing on more than ~30% of notes is disqualified as a *sole* match. It can still be used, but only when paired with a narrower sibling tag. This keeps discovery actually discoverable.
- Prefer 2–4 specific tags over 1 general one.
- Only mint a new tag when no existing tag fits. If minted, log the reason in the Status Log `Notes` column.

## Phase 3 — Batched clarification

Walk the rubric and identify interpretive choices the prompt left open:

- **Match or create** — which existing note (if any) to extend
- **Routing** — only if Phase 1 was ambiguous
- **Research depth** — quick (no subagents, current-context only) / medium (2–4 parallel subagent queries) / deep (5+ queries)
- **Focus** — specific angles to prioritize, or free range
- **Deliverable shape** — new note from scratch, new section in existing note, extend existing sections, or just a TODO.md line

For each choice: **ask** or **assume**?

- **Ask** only when (a) the answer would materially change the research or output, AND (b) a reasonable default has a real chance of being wrong.
- **Assume** everything else.

Issue **all questions in a single clarification round**. Prefer 0–3 questions; **4 is the hard cap**.

If you have zero questions, skip the clarification and write `**No clarification needed — proceeding directly.**` This is the walk-away contract: one interruption max.

### Typical Phase 2 question shapes

- "Which note should I extend (or create new)?" with concrete candidates
- "Route this to repo or Linear?" with the kb framework's default pre-selected
- "How deep should the research go?" with quick / medium / deep options

## Phase 4 — Commit to locked decisions

Write out the locked decisions explicitly. Format:

> - **D1 (match):** Extend `0007-card-layout-abstraction-layer.md` — *you chose*
> - **D2 (routing):** Repo design note — *assumed (code-adjacent)*
> - **D3 (depth):** Medium — 3 parallel research queries — *assumed*
> - **D4 (tags):** `layouts`, `abstraction`, `flutter` — *reused from vocabulary*
> - **D5 (shape):** Add new `## Proposed Solutions` subsections; extend `## Open Questions` — *assumed*

Aim for 4–8 decisions total. **After Phase 4 closes, no more questions for the rest of the run.** Anything that surfaces mid-research goes into the note's `## Open Questions` section, not into a new clarification round.

## Phase 5 — Research execution

If depth is `quick`, skip to Phase 6.

Otherwise, decompose the research into N independent questions. Spawn N subagents via `Task` with `subagent_type: general-purpose` (or `Explore` for codebase-facing questions). Each subagent receives:

- The locked decisions
- The relevant Linear/note context the main agent has already gathered, passed as prompt input
- **One specific research question**
- Explicit instruction: *return structured findings as a string. For every factual claim, include the source URL it came from and a short verbatim quote from that page supporting it, or a summary labelled "characterisation, not a quote" when no single passage fits. Pin any repo evidence to a commit SHA. Do not write to the filesystem. Do not read or modify any design notes.*

Main agent waits for all subagents, then integrates findings. **Subagents never hold the write lock — the main agent serializes all writes to the note.**

Guidelines:

- **Don't give subagents Linear read tools by default.** Main agent pulls Linear context once and passes it in as prompt input. This avoids each subagent re-querying the same data.
- **Carry sources forward — never discard them.** Subagent results contain the URL and supporting quote behind each finding. Capture them as you integrate, so Phase 6 can cite every claim without a second round of fetches. Findings that arrive without a source must be re-sourced or dropped, not stated bare.
- **Cross-check load-bearing claims.** Any number, date, attribution, or architectural claim that would drive a recommendation should appear in at least two sources before being stated as fact.
- **Respect stopping criteria.** Don't over-research. Match depth to Phase 4.

## Phase 6 — Write

Two modes: **create new** or **extend existing**.

### Citing claims (research output)

> **Sync note:** Short copy of the `cite-claims` skill (`skills/cite-claims/SKILL.md`), which carries the full pattern; `pair` carries another copy. Skills are self-contained, so each keeps its own. When the pattern changes, update all three.

A decision record is a document, so it gets the full pattern. **Every factual claim in `## Exploration` (or any research-derived section) is cited**, so a reader can check it in one click instead of redoing the research.

- **Mark the claim where it is made** with a superscript linking to a numbered entry in a `## Sources` section near the end of the record: `…pricing us out.<sup>[2](#s2)</sup>`.
- **Each source entry** has a labelled link, the claims it supports, and either the exact phrases to search for on the page (quoted only from what was actually read, never invented) or a short summary labelled `characterisation, not a quote`.
- **Unsourced claims** are softened, or marked `?` and listed under `### Unsourced claims`. A conclusion you reasoned to is stated as an inference.
- **Estimates** are labelled as estimates, with their inputs.
- **Repo evidence** links to a fixed commit (`blob/<sha>/path#L<n>`), never a branch.

```markdown
- **Vendor A**: the cheapest plan with bulk history costs $1,000/mo, which
  prices us out.<sup>[1](#s1)</sup>
- **Vendor B**: the free tier covers 60 calls/min, enough for the nightly
  batch.<sup>[2](#s2)</sup> Retention past two years is unclear. `?`

## Sources

1. <a id="s1"></a>[Vendor A pricing page](https://example.com/a/pricing)
   Supports: bulk-history price. Search for: "Bulk history" … "$1,000"
2. <a id="s2"></a>[Vendor B API docs, rate limits](https://example.com/b/docs/rate-limits)
   Supports: free-tier call limit.
   Characterisation, not a quote: the limits table lists the free tier at 60 per minute.

### Unsourced claims
- Vendor B data retention past two years.
```

(Placeholder pages. In a real record, every search phrase is copied from the page as read.)

### Create new record

1. **Serial number:** Check `ls docs/decisions/ | sort -n | tail -1` to find the highest existing number. Use the next one. Pad to 4 digits (e.g. `0003`).
2. **Slug:** Apply the slug generation protocol (see above). The filename is `{nnnn}-{slug}.md`.
3. **Template structure:**

   ```markdown
   ---
   title: "Human-Readable Title"
   tags: [tag1, tag2, tag3]
   status: exploring
   decision: ""
   review_date: YYYY-MM-DD
   related_to: []
   supersedes: ""
   ---

   # Human-Readable Title

   > *Authored by Claude Code.*

   ## Status Log

   | Status | Date       | Author | Related Tickets | Notes                         |
   | :----- | :--------- | :----- | :-------------- | :---------------------------- |
   | TODO   | YYYY-MM-DD | claude | [LIN-NNN](...)  | Initial creation via decision |

   ## Context

   _What is the business or technical context? Why is this worth exploring? What is the scope?_

   ## Exploration

   _What alternatives were considered? What are the trade-offs (pros/cons) of each?_

   ## Decision

   _No decision yet._

   ## Consequences

   _No decision yet._

   ## Confirmation

   _No decision yet._
   ```

4. **Populate** with findings from the research phase. Add custom sections as needed: `## Open Questions`, `## Trigger Points`, `## Upstream References`, `## Related Design Notes`. Match the richer style of existing records in the repo if they follow one.
5. **Action items.** If the research surfaces concrete follow-up work, add a `## Action items` section with checklist items. These are the hooks the `issue` skill will find later. When structuring action items, be aware of the decomposition-vs-dependency distinction: items that represent parts of one goal (same person, same work stream) can be grouped under a parent item, but items that represent different goals gating each other (different person, different work) should be flat peers with explicit "blocked by" / "depends on" language — not nested sub-items. The `issue` skill uses this structure to decide between sub-issues and blocking relations. Getting it wrong here creates misleading progress counters and merge chain hell downstream.
6. **Set `review_date`** to 3 months from today by default. Adjust if the topic is time-sensitive (shorter) or foundational (longer).

### Extend existing record

1. **Read the entire existing record** before touching it.
2. **Preserve all existing sections verbatim.** Do not rewrite. Do not normalize. Do not reformat.
3. **Append rather than replace.** New options go into `## Exploration` as new subsections. New questions go into `## Open Questions`. New action items go into `## Action items`. New references go into `## Upstream References`. If a section doesn't exist, add it at the natural location.
4. **Status Log row.** Append a new row: today's date, `claude` as author, any Linear ticket IDs discovered during research, and a concise note describing the nature of the extension (e.g., "Added Option 4 with performance analysis; raised 2 new open questions").
5. **Never transition the frontmatter status.** `exploring → decided` and similar are HITL operations. The skill only writes records in `status: exploring`.
6. **Never rename files.** The serial number is the stable reference. Filenames are permanent.

### Linear doc mode (routing test sent this to Linear)

1. Save the document to Linear (e.g. `save_document`) to create or update a Linear document in the workspace.
2. Content structure mirrors the repo template adapted for Linear's markdown:
   - `# Title`
   - Inline metadata block (tags, date, author) — Linear docs don't support front matter
   - `## Status Log` table (Linear renders markdown tables)
   - `## Context` / `## Exploration` / `## Decision` / `## Consequences` / `## Confirmation`
3. If an existing Linear doc matches (from Phase 2 discovery), update it rather than creating a new one.
4. Do not write a corresponding file to the repo. This note lives in Linear.

## Phase 7 — Wrap up

Print a concise summary:

- **What was written:** path (or Linear doc URL) and the sections touched
- **Tags used:** with reuse-or-mint justification for each
- **Related discovered:** Linear tickets, related notes, TODO.md stubs that informed the work
- **Open questions captured:** count and pointer to the section
- **Graduation readiness:** whether the record looks ready to graduate to `decided`, or which checks it fails (see **Graduation gate** below)
- **Suggested next step:** e.g., "Review the note, edit as needed, then run `/issue` on this path to file tickets from the action items."
- **Suggested commit message** following the repo's convention (if the repo's `CLAUDE.md` documents one). Include an `[ai:claude]` tag if that's the repo convention. **Do not commit** — git is HITL.

If any research step failed or was skipped (e.g., web unavailable, Linear MCP absent), flag it clearly in both the wrap-up and the note's Status Log.

### Graduation gate (advisory)

> **ADVISORY. The skill never graduates a record itself** — `exploring → decided` is HITL (see Anti-patterns). But at wrap-up, assess whether the record is _ready to graduate_ and tell the human, so a decision isn't locked prematurely. This is the `/decision` member of the readiness family — the same premature-commitment / Last-Responsible-Moment judgment `/issue` applies at ticket creation and `/pair` at pickup, adapted for **decidedness** rather than implementability. It advises; it never blocks.

Run these four checks against the record before recommending graduation:

1. **Open questions resolved or deferred?** — Every item in `## Open Questions` is either answered or explicitly parked with a rationale. A record graduating with live, load-bearing open questions is premature.
2. **Pull, not push** — is a concrete decision actually needed _now_ (something is blocked waiting on it), or are we locking "to have a decision"? The second is the smell — leave it `exploring`.
3. **Evidence sufficient** — is the chosen option grounded in evidence that exists today (sourced findings in `## Exploration`), not speculation about the future?
4. **Blast radius / Last Responsible Moment** — high re-litigation cost + thin evidence today → defer. Decide at the last responsible moment, not the first convenient one.

**When the gate fires** (any check trips), say so in the wrap-up and recommend the record stay `exploring`, naming what's missing — rather than nudging the human to lock it. If all four pass, note that the record looks ready to graduate (the human still makes the call and performs the transition).

> **Sync note:** This is the decision-adapted member of the shared **premature-commitment** gate, mirrored as the `/issue` scope gate (`skills/issue/SKILL.md`, ticket creation) and the `/pair` readiness gate (`skills/pair/SKILL.md`, ticket pickup). Those apply the Definition of Ready to _tickets_ (implementability); this applies the same _spirit_ to _decision records_ (decidedness), so the checks differ deliberately — keep the shared Last-Responsible-Moment / pull-not-push principle at parity, not the literal wording. Skills are self-contained (see CLAUDE.md "Skill Architecture Constraints").

## Anti-patterns

- **Don't transition frontmatter status.** The `status: exploring → decided` transition is HITL. The skill only creates records in `status: exploring` or extends existing ones.
- **Don't nudge premature graduation.** The graduation gate is advisory — if the record fails a check (live open questions, push-not-pull, thin evidence, high blast radius), recommend it stay `exploring` and say why. Never pressure the human to lock a decision that isn't ready.
- **Don't rename files.** Serial-numbered filenames are permanent. The skill only creates new files or edits existing ones in place.
- **Don't commit or stage.** All git operations are HITL per the repo's `CLAUDE.md`.
- **Don't skip scope discovery.** Prefer extending an existing note. Duplication erodes the knowledge base and fragments context.
- **Don't write from subagents.** Subagents return findings as strings. The main agent holds the write lock on the design note and serializes all writes.
- **Don't strip citations from research findings.** Subagent results carry the URL and quote behind each claim. Carry them forward and cite them (see Phase 6, "Citing claims"). A bare factual claim in `## Exploration` that forces the reader to re-google is a defect, not a finished note. So is a search phrase that isn't on the page.
- **Don't silently mint new tags.** Prefer reuse from the existing vocabulary. Disqualify the too-general tags. If a new tag is necessary, log the reason in the Status Log `Notes` column.
- **Don't overwrite custom sections when extending.** Preserve exactly what's there. Only append.
- **Don't write to `ARCHIVE/` directories.** They are historical. Read-only from the skill's perspective.
- **Don't ask more than one round of clarification.** Phase 3 is the only interruption. Anything that surfaces mid-research goes into the note's `## Open Questions` section and the run continues.
- **Don't silently fall back to training data.** If web research fails and the prompt requires fresh info, flag it in the Status Log notes column and in the wrap-up.
- **Don't assume repo conventions.** If `docs/decisions/` doesn't exist, ask the user whether to bootstrap or bail. Don't create the directory silently.
- **Don't replicate action items elsewhere.** The design note is the single source of truth. No parallel work-plan files, no task list extractions, no duplicate representations. The `issue` skill will consume the note directly.
- **Don't pre-mint ticket IDs.** The note carries action items in plain markdown. Linear IDs are written back by `issue` after tickets exist, not before.
- **Don't interpret "create a design note" as license to create churn.** If an existing note covers the scope, extend it. If a TODO.md one-liner would suffice, just add the line. The warrants-a-note test is: (a) involves a choice with trade-offs, (b) has open questions worth parking, or (c) couples to other architectural concerns. If fewer than one applies, it's probably a TODO.md line.

## Required grants

The skill's `allowed-tools` declaration pre-approves the tool categories it needs. For file writes to be scoped to the decisions directory and TODO.md, configure Claude Code settings (user or workspace) to pre-approve the paths:

```jsonc
{
  "permissions": {
    "allow": [
      "Write(docs/decisions/**)",
      "Write(docs/TODO.md)",
      "Edit(docs/decisions/**)",
      "Edit(docs/TODO.md)"
    ]
  }
}
```

Linear MCP tools are declared in `allowed-tools` and should not require per-call approval. The strategy-routing path saves documents to Linear which needs Linear write access — same grant.

If these paths aren't pre-approved, the skill will still work but will prompt on each write, breaking the walk-away UX. Configure them before running the skill for the first time.
