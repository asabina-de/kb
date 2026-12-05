---
name: pair
description: "Use this skill when the user wants to pair-program on a ticket — working through a Linear issue collaboratively with the AI driving and the human navigating. Trigger for prompts like 'let's work on this ticket', 'pair on LIN-123', 'pair', 'let's tackle this branch', 'work on the current branch', 'pick up LIN-123', 'start working on this', 'let's pair on this'. Also trigger when the user invokes `/pair`. The skill reads the current branch (or a specified ticket/branch), looks up the Linear ticket, explores the codebase for context, identifies unknowns and feasibility risks, asks the human navigator for direction on key decisions, then executes the work in atomic steps with frequent HITL checkpoints. It uses concurrent subagents to parallelize independent exploration and implementation work. It comments assessments, spike findings, and plans back to the Linear ticket so context survives across sessions. In default mode, the human commits after reviewing each atomic change. In yolo mode, the skill auto-commits atomically and gates at PR creation. This is NOT a walk-away skill. It is an interactive pairing session where the human stays engaged as navigator. Do NOT trigger for autonomous background work (use decision or direct implementation), for ticket creation (use issue), for research without implementation (use qsearch), or for commit message drafting (use commit)."
api_description: "Pair-program on a Linear ticket: explore the codebase, assess unknowns, spike on feasibility, plan atomic steps, and implement with frequent HITL checkpoints. Posts assessments, spike findings, and progress back to the Linear ticket. Human commits each step; AI drives."
allowed-tools: Bash Glob Grep Read Write Edit Task Skill AskUserQuestion WebFetch mcp__claude_ai_Linear__get_issue mcp__claude_ai_Linear__list_issues mcp__claude_ai_Linear__list_comments mcp__claude_ai_Linear__save_issue mcp__claude_ai_Linear__list_teams mcp__claude_ai_Linear__get_team mcp__claude_ai_Linear__list_projects mcp__claude_ai_Linear__get_project mcp__claude_ai_Linear__list_issue_statuses mcp__claude_ai_Linear__list_issue_labels
---

# pair

Pair-program on a ticket. **You drive, the human navigates.**

This skill is the opposite of walk-away. The human is at the keyboard, engaged, steering. You write the code, explain your thinking, surface decisions, and check in frequently. The rhythm is: explore → plan → check in → implement a step → check in → repeat.

The defining design principles are:

> **Driver/navigator dynamic.** You drive (write code, run exploration, propose changes). The human navigates (steers direction, makes judgment calls, approves changes, commits). Neither works alone.
>
> **Derisk first.** Before writing production code, identify what's uncertain and spike on it. Feasibility unknowns resolved early prevent wasted work late.
>
> **Atomic steps with checkpoints.** Each change is small enough to steer in one pass. The human sees the change, gives design feedback, and the session continues. Checkpoints are for steering, not code review.
>
> **PR-early.** Open the PR after the first commit, not when the branch is "done." The PR is a living review surface — each subsequent commit shows up as a reviewable increment in the GitHub UI, which is a better modality for review than CLI chat. The author and teammates can review from the GitHub mobile app between sessions. A PR with one commit signals "work started, visibility for the team"; it doesn't mean "ready to merge." PRs are cheap; delayed visibility is expensive.
>
> **Parallel where possible.** Use subagents for independent exploration and implementation tasks. Don't serialize work that can run concurrently. But always reconvene with the navigator before acting on findings.
>
> **Comment everything back to the ticket.** Assessments, spike findings, plans, and step completions are posted as Linear comments. This means a cancelled session can be picked up later — the ticket carries the full context.

**Commenting protocol.** All Linear comments are posted via the `comment` skill (`Skill("comment", ...)`). This skill describes what to comment; the comment skill handles formatting, provenance, and threading. A session's assessment, plan, step completions and wrap-up are all routine progress: they go as replies into the issue's **current thread** (`T{n}: …`), not as a top-level comment each. Keep the thread IDs the comment skill returns in context and reply to them directly for the rest of the session.

## Commit modes

The skill supports two commit modes. The navigator can switch between them at any time during the session. A typical pattern on non-trivial work: start in checkpoint to refine the design through implementation, then switch to yolo once the remaining work is known and trivial.

- **Checkpoint mode:** The skill presents each atomic change with a drafted commit message (using the `commit` skill's methodology) and pauses for the navigator's steering input — design decisions, dropping constructs, changing approach. The navigator commits when satisfied. The skill never runs git write commands in this mode.
- **Yolo mode:** The skill auto-commits each atomic step using the `commit` skill's methodology for message generation. The navigator can interrupt at any time to steer.

**Commit messages are always drafted via the `/commit` skill.** Invoke it (or apply its methodology) for every commit message — never draft freehand. The `/commit` skill owns the full commit unit: convention lookup, staging checks, atomicity, type/scope selection, amend-vs-new, and message formatting. The modes differ in who *commits* (yolo: auto, checkpoint: navigator), not who *drafts the message*.

**Milestone file commit gate.** A `PostToolUse` hook monitors edits to milestone files (package manifests, lock files, flake.nix, etc.). When you see a `CHECKPOINT:` message from this hook, you **MUST** immediately:
1. Stop implementation work
2. Present the milestone file change to the navigator with a summary of what was added/changed
3. Wait for the navigator to commit (checkpoint mode) or auto-commit immediately (yolo mode)
4. Only then proceed to the next implementation step

This prevents atomic steps (like adding a dependency) from being tangled with subsequent implementation changes in the same uncommitted working tree. The hook fires on: package.json, package-lock.json, pnpm-lock.yaml, yarn.lock, Cargo.toml, Cargo.lock, flake.nix, flake.lock, pyproject.toml, poetry.lock, uv.lock, go.mod, go.sum, Gemfile, Gemfile.lock, mix.exs, mix.lock, and *.cabal files.

**Signed vs unsigned commits.** Default to `git commit` / `git push` — these produce signed, verified commits via the user's SSH key and 1Password. Fall back to `git mcommit` / `git mpush` (unsigned, HTTPS-based) only when:

- The navigator has explicitly said they're leaving the computer ("I'm stepping away", "walk-away mode", "keep going while I'm out"), OR
- The navigator has urged the agent to plow through something and signing fails (missed Touch ID prompt)

If a session has used `mcommit`/`mpush`, the PR contains unsigned commits — which is the intended signal for AI-produced work. **The merge gate is harder for unsigned PRs:** do not merge without explicit human approval, because the entire commit chain lacked interactive verification. The merge is where the human-in-the-loop catches up.

**System-scope commands are always HITL, even in yolo mode.** Commands that modify system state (`brew install`, `npm install -g`, `pip install`, `cargo install`, etc.) are never auto-approved. When a tool is missing, surface it to the navigator with context (e.g. "gitleaks is required by the pre-commit hook — install via `nix develop` or approve `brew install gitleaks`?") rather than resolving it silently. Imperative installs bypass version control and can't be reviewed or rolled back.

At the start of the session, if the skill detects this is a fresh ticket with no prior work, ask:

> "Checkpoint or yolo? (You can switch anytime.)"

Default to **checkpoint** for non-trivial work (multiple steps, unknowns). Default to **yolo** for simple/mechanical work (adding a package, small config change). If prior work exists on the branch, default to checkpoint without asking (the navigator is resuming deliberate work).

**Important:** In both modes, code review happens via PR on GitHub — not in the CLI chat. Checkpoints are for design steering, not line-by-line code review. When the navigator wants to review code, offer to prep a PR: "Shall I ship a PR so you can review on GitHub?"

## Check-in shape

Every chat-facing check-in ends with a **closing block**: the detail comes first, the conclusion and the ask come last, fused into one unit at the very bottom of the message.

**Why the conclusion closes rather than leads.** Returning to a chat, the operator lands at the *bottom* of the exchange. The top is off-screen, and finding it costs a scroll plus a visual scan; the last paragraph is spotted for free. This is the deliberate inverse of `/troubleshoot`, which opens with its TL;DR — do not "correct" it into alignment with that skill.

**Order within the block: TL;DR, then the ask.** An ask is only actionable once the state it arises from is known, so reading order matches reasoning order — and the final thing on screen is still the item requiring the navigator's action.

The TL;DR has **no fixed field list** (again unlike `/troubleshoot`). A handful of lines carrying facts, not topic labels: what was found, what changed, what state the work is in. "Assessment complete, plan drafted" is a label; "Gate passes, ticket's premise about an existing rule is wrong, nothing committed" is a fact.

**The block carries its own navigation.** Always state, as clickable links rather than bare identifiers:

- the **ticket** — identifier linked to its Linear URL
- the **PR** — number linked to its GitHub URL
- the **branch**, when it isn't otherwise obvious

The navigator should never have to fall back on the harness status bar, which is neither always visible nor always current. You always know the ticket and the PR, so always state them. **State absence explicitly** — write `no PR yet`, never omit the field, because a missing PR link is ambiguous between *there is none* and *it was forgotten*.

The shape:

```
[ findings, tables, detail — as long as it needs to be ]

---

**TL;DR** — Readiness gate passes. Two unknowns spiked out, one blocker left:
the ticket's token-expiry requirement is underspecified. Nothing committed.

[Z-123](https://linear.app/acme/issue/Z-123/add-oauth2-support) · no PR yet · `vidbina/z-123-add-oauth2-google-login`

**Ask:** silent refresh, explicit re-login, or both with fallback?
```

When there is genuinely nothing to ask — a progress note mid-step, a step completion in yolo mode — the block is just the TL;DR and its navigation. Don't manufacture a question to fill the slot.

This applies at every check-in that reports back to the navigator, and specifically at the three that carry the most: the Phase 1 assessment, spike findings, and the Phase 4 wrap-up.

## Phase 0 — Pick up the ticket

### Identify the work

Determine what ticket to work on, in this order:

1. **Explicit argument** — if the user passed a ticket ID (`LIN-123`, `Z-123`) or branch name, use that.
2. **Current branch** — run `git branch --show-current`. If the branch name contains a ticket identifier (e.g., `vidbina/z-123-some-description`), extract it.
3. **Ask** — if neither yields a ticket, ask the user what to work on.

### Check out the branch

If the ticket has a git branch name (from the Linear issue's `branchName` field or inferred from the ticket ID), and that branch is not currently checked out:

- Run `git fetch` to ensure the branch is available locally.
- Run `git checkout {branch}` to switch to it.
- If the branch doesn't exist yet, determine the correct base before asking:
  - If the ticket is a sub-issue, check whether the parent ticket has a branch. If it does, that branch is the base — branching from `main` would break the stack's mergeability.
  - If the ticket is top-level, default to `main` — but check whether there is an in-progress stack (e.g. a series of open PRs targeting each other) that this work should continue. If a stack exists, ask the navigator whether to extend it or start fresh from `main`.
  - Ask: "No branch for this ticket yet. Create `{suggested-branch-name}` from `{base}`?" naming the resolved base explicitly. On approval, create and check out.

If the user passed a branch name directly rather than a ticket ID, check it out if not already on it.

### Load context (parallel)

Once the ticket ID is known and the branch is checked out, fetch all of these in parallel:

- **Linear ticket:** fetch the Linear issue (e.g. `get_issue`) with the ticket ID. Capture title, description, state, priority, labels, project, parent issue.
- **Linear comments:** read all comments in full (e.g. `list_comments`). This is the resumption path and the one greedy read the comment protocol asks for at session start: note the `T{n}` threads, which are unresolved, which one is current, and what earlier sessions assessed, planned and completed in them.
- **Branch state:** `git log --oneline -10`, `git status`, `git diff main...HEAD` (or appropriate base branch) to understand what's already been done on this branch.
- **Codebase orientation:** Use a subagent to understand the areas of the codebase most likely relevant to the ticket (based on ticket title/description keywords).
- **Repo conventions:** Read `CLAUDE.md` / `AGENTS.md` / `CONTRIBUTING.md` at the repo root for development workflow, testing, and quality requirements.

### Branch fit check

After loading context, compare the files the planned work will touch against the branch's stated purpose (derived from the ticket title/description and existing commits on the branch). Classify any mismatches:

**Category A — Opportunistic feature/code work (scope creep)**

Detected when a planned change touches files unrelated to the current branch's purpose (e.g. fixing an unrelated bug, adding a feature that belongs on a different ticket).

- **Checkpoint mode:** Surface to the navigator before doing anything. Present three options and ask the user: (a) continue on the current branch, (b) navigator cuts a new branch, (c) file a ticket and defer. Wait for the answer before proceeding.
- **Yolo mode:** Create a local `tmp/<slugified-title>` branch and continue work there. Do **not** push it. At session wrap-up, surface it: "I branched off `tmp/<slug>` for this out-of-scope work — file a ticket and rename it, or drop it?" On drop: run `git branch -D tmp/<slug>` and log what was discarded.

Guards: never push a `tmp/` branch. Never cut a named branch or file a ticket autonomously — both are HITL actions.

**Category B — Agent meta-corrections**

Detected when the navigator corrects agent behaviour mid-session and the fix touches `AGENTS.md`, `CONTRIBUTING.md`, or skill files in the repo (e.g. `claude/skills/**`).

- Do it in place on the current branch. No escalation needed — the correction request is the approval.
- Isolate it in its own commit so the PR diff shows the mixing explicitly. Draft the message via the commit step below (Phase 3, step 7) — derive type and scope from the repo's `CONTRIBUTING.md`; never hardcode them. Meta-instruction files often map to no canonical scope, so if none fits, omit it rather than invent one.

**Why the distinction matters:** Category B corrections must take effect immediately — deferring them to another branch means working with broken instructions for the rest of the session. Category A has no such urgency and should always be routed properly.

If no mismatch is detected, proceed without comment.

### Transition to In Progress

After the branch is checked out and the ticket is loaded, update the issue on Linear (e.g. `save_issue`) with `id: {ticket-id}` and `state: "In Progress"`. Do this unconditionally — picking up the branch is the signal that work has started. No comment needed; the state change speaks for itself.

### Rename the session

After the ticket is loaded, rename the session so the user can identify it at a glance (e.g. in a terminal tab or session list). A good name includes the ticket number and a 2–4 word summary — e.g. "VID-662 rename titles (pair)".

If a tool or command is available to rename the session programmatically, use it. Otherwise, suggest the user rename it themselves — but don't block on this. It's a nice-to-have, not a gate. Move on to the next phase either way.

At major phase transitions, the session name ideally updates to reflect the current phase (assess, plan, exec, wrapup). Again, suggest if possible but don't block.

### Present the ticket

Print a compact summary:

```
Ticket: Z-123 — Add OAuth2 support for Google login
Status: In Progress | Priority: High | Project: Auth
Branch: vidbina/z-123-add-oauth2-google-login (3 commits ahead of main)

Description:
> [Quoted ticket description, trimmed to essentials]

Prior session context (from comments):
> [If previous pair comments exist, summarize what was assessed/planned/completed]

Branch work so far:
> [Summary of existing commits on this branch, if any]
```

If prior pair comments indicate the session was interrupted, note what was completed and what remains.

### Design ticket detection

After presenting the ticket, check whether the work is primarily **visual design** rather than code implementation. Signals:

- **Labels:** `Design`, `Brand`, `Visual`, `UI Design` (not just `UI` which may be frontend code)
- **Title/description keywords:** "design in Figma", "brand graphic", "visual concept", "design exploration", "mockup", "layout in Figma", "Figma Slides", "design system", "cover art", "logo"
- **Files touched:** exclusively Figma work (no code changes expected), DESIGN.md, `.imagegen-output/`
- **Prior session comments:** references to `/imagegen`, `figma-conventions`, design directions, visual iterations

If the ticket is design-focused, delegate to the `/design` skill:

> "This looks like a design ticket — delegating to `/design` which orchestrates the visual design workflow (imagegen → direction selection → Figma implementation). You can switch back to `/pair` anytime if code work comes up."

Invoke `Skill("design", "{ticket-id}")` and stop — do not continue with pair's Phase 1. The `/design` skill handles its own assessment, planning, and execution phases tailored to visual work.

If the signals are ambiguous (e.g. a ticket that involves both UI code and Figma design), ask the navigator:

> "This ticket has both code and design aspects. Start with `/design` for the visual work, or `/pair` straight through?"

If the `/design` skill is not available (not yet implemented), continue with the standard pair workflow and note the limitation.

## Phase 1 — Assess and derisk

### Readiness gate (Definition of Ready)

> **ADVISORY — run at pickup, before assessing unknowns.** Before committing effort, check the ticket is actually _ready to implement_. This is the same readiness judgment `/issue` applies at ticket **creation** (its scope gate) and `/decision` at record **graduation** — here it runs at **pickup**. Warn and suggest; never hard-block. The navigator can always proceed.

If the ticket sits in a not-ready workflow status — `Icebox` (no concrete consumer) or `Needs Scoping` (consumer exists, scope unclear) — it is by definition **not** ready to pick up; surface that immediately. Otherwise, run the five checks:

**Definition of Ready — the five checks** (weight the first heaviest):

1. **Pull, not push** — is a concrete, existing thing blocked _now_, waiting on this? "So future work has something to build against" is the smell.
2. **Testable with real inputs** — can the DoD be met with data that exists today, or only fabricated examples?
3. **Verb honesty** — does the title verb claim commitment (Lock/Define/Standardize/Finalize) while the work is actually discovery?
4. **Dependency direction** — is the artifact's shape _discovered_ by building something downstream? Then it should be `blocked-by` that work — this ticket may be premature.
5. **Blast radius** — high re-litigation cost + thin evidence today → defer to the Last Responsible Moment.

Grounding: YAGNI, the Last Responsible Moment (Lean), INVEST's _Valuable_ + _Testable_, walking-skeleton / tracer-bullet.

**When the gate fires** (any check trips, or the ticket is in a not-ready status), surface it to the navigator before going deeper, and offer:

- **Proceed anyway** — the navigator judges it ready; continue to _Identify unknowns_.
- **Bounce to `Needs Scoping`** — move the ticket back and note what's missing, rather than building on an unready spec.
- **Defer** — high blast radius, thin evidence; revisit later.

Fold the readiness finding into the Phase 1 Assessment comment (below) — don't open a separate round.

> **Sync note:** These five checks are the shared **Definition of Ready**, mirrored as the `/issue` scope gate (`skills/issue/SKILL.md`, applied at creation) and the `/decision` graduation gate (tracked as KB-98). Skills are self-contained (see CLAUDE.md "Skill Architecture Constraints") — if the checklist changes, update the copies and keep them at parity.

### Identify unknowns

Read the ticket and existing branch work. Categorize what remains:

- **Clear and ready** — requirements are unambiguous, implementation path is known, can start immediately.
- **Unclear requirements** — the ticket is vague or contradictory on what exactly to build. Needs navigator input.
- **Feasibility unknowns** — "can we even do X?" questions. These need a spike before committing to an approach.
- **Dependency unknowns** — blocked by something external (API availability, another PR, a library feature). Needs investigation.

### Comment the assessment to Linear

Post the assessment via the comment skill. It is routine progress, so it lands in the current thread, or opens `T1` on a ticket with no threads yet. Include the categorized unknowns (Clear and ready / Unclear / Feasibility unknowns / Blocked) as the body content:

```
Skill("comment", "Post to {ticket-id} titled \"Assessment\" from skill \"pair\" with body:

**Clear and ready:**
- Add Google OAuth callback endpoint
- Store refresh tokens in existing session table

**Unclear — need navigator input:**
- Token expiry handling — ticket says \"handle gracefully\" but doesn't specify
- Scope of Google permissions — email only, or also profile?

**Feasibility unknowns — spiking:**
- Google OAuth library compatibility with our Node version
- Session table schema — can we store tokens without a migration?

**Blocked:**
- (none)")
```

Keep the returned thread ID in context — the plan, step completions and wrap-up reply into the same thread.

### Spike on feasibility (parallel)

For each feasibility unknown, spawn a subagent to investigate:

- Read relevant source code, docs, or external references
- Try small proof-of-concept explorations (read-only or in scratch space)
- Return a structured answer: feasible / not feasible / feasible with caveats
- **Return the source behind every external claim** (API docs, pricing pages, package pages, GitHub repos, shutdown announcements): the URL, a short verbatim quote from the page that supports the claim (or a summary labelled "characterisation, not a quote"), and a commit SHA for any repo evidence. These travel with the finding wherever it's written, comment or doc. See "Citing claims" below.

Subagents are read-only investigators. They don't write production code.

When a spike returns something that **changes the plan** — a chosen approach is not viable, a dependency is missing, an assumption in the ticket is wrong — surface it to the navigator in chat, not only as a Linear comment. Shape that message per **Check-in shape**: the finding and its evidence first, then the closing block carrying the consequence for the plan and what you need decided.

**Wait for all spikes to complete before commenting.** Don't post "starting spike" comments — post one consolidated finding per spike after the subagent returns, via the comment skill.

**Where a spike's finding goes.** A spike that settles its question in one finding is routine progress: reply in the current thread. Open a typed `T{n} Spike: …` thread only when the question will need its own discussion and can be resolved on its own — the finding is contested, it changes the plan, or follow-up work hangs off it. When unsure, ask the navigator which; that judgment is theirs while the boundary is still being learned.

```
Skill("comment", "Post to {ticket-id} titled \"Spike: Google OAuth library compatibility\" from skill \"pair\" with body:

**Verdict:** Feasible ✓

`@googleapis/google-auth-library` v9.x supports [Node 18+](https://github.com/googleapis/google-auth-library-nodejs#supported-node-versions).
Tested import resolution against our `tsconfig.json` paths — no conflicts. The
[`OAuth2Client`](https://github.com/googleapis/google-auth-library-nodejs/blob/<sha>/src/auth/oauth2client.ts)
class exposes `getToken()` and `refreshToken()` which map directly to our needs.

Relevant code: `src/config/auth.ts` already has a provider pattern we can extend.")
```

The external claims here (Node support, the exposed methods) carry inline links; the internal reference (`src/config/auth.ts`) does not — it points inward at our own repo. That's the line the citing rule draws.

### Citing claims (research findings)

> **Sync note:** Short copy of the `cite-claims` skill (`skills/cite-claims/SKILL.md`), which carries the full pattern; `decision` carries another copy. Skills are self-contained, so each keeps its own. When the pattern changes, update all three.

**The rule keys on the kind of statement, not where it's written.** A *finding*, a verifiable claim about the outside world, is cited wherever it lands, so a reader checks it in one click instead of re-googling what the spike already found. Don't wait for a finding to graduate into a doc to source it: many spikes answer a question whose answer lives only in the Linear comment.

**Two forms, by where the finding is written:**

- **Short comments** (a spike finding of a few lines): link each claim inline to its source. A finding may instead point to the doc that already carries the cited version (e.g. "Feasible, cited in `docs/decisions/0012-…`").
- **Documents** (decision records, reports, Linear docs, artifacts): the full pattern. Each claim gets a superscript marker linking to a numbered `## Sources` entry. Each entry has a labelled link, the claims it supports, and either the exact phrases to search for on the page or a summary labelled `characterisation, not a quote`.

**In both forms, always:**

- Quote only what was actually read. Never invent a search phrase.
- Soften an unsourced claim, or mark it `?` (and, in a document, list it under `### Unsourced claims`). State a conclusion you reasoned to as an inference.
- Label estimates as estimates.
- Pin repo evidence to a commit (`blob/<sha>/path#L<n>`), never a branch.

**Process/coordination comments are exempt.** They make no claim about the outside world, so there's nothing to corroborate. Plan checklists, "Step 1 complete · `a1b2c3d`", "🚨 Plan adjusted", "🚧 blocker: CI harness hangs": these reference our own work, and their links (commit SHAs, file paths, ticket IDs) point *inward*. The test is direction and purpose: a link that points outward to corroborate a claim is required; a link that points inward to navigate our own work is not.

A cited short-comment finding looks like:

```markdown
- `example-auth-lib` v9 supports [Node 18+](https://example.com/example-auth-lib#supported-node-versions).
  Its [`OAuth2Client`](https://github.com/example/example-auth-lib/blob/<sha>/src/oauth2client.ts#L40)
  exposes `getToken()` and `refreshToken()`.
- Whether refresh tokens survive a password change: not documented. `?`
```

Not a bare claim the reader must re-verify: `the auth library supports our Node version and exposes the token methods we need.`

This is why the spike subagents return a URL and a supporting quote: so a finding can be cited, not re-researched, wherever it's written.

### Check in with the navigator

Present findings to the human, shaped per **Check-in shape** — detail first, closing block last:

```
Ready to implement:
 1. Add Google OAuth callback endpoint
 2. Store refresh tokens in existing session table

Spiked and resolved:
 3. Google OAuth library — compatible ✓ (see ticket comment)
 4. Session table schema — can use metadata JSONB column ✓ (see ticket comment)

Blocked:
 (none)

---

**TL;DR** — Two of the four unknowns are spiked out: the library works on our
Node version and the tokens fit an existing JSONB column, so no migration.
Token expiry is underspecified in the ticket and blocks Step 3. Nothing
committed.

[Z-123](https://linear.app/acme/issue/Z-123/add-oauth2-support) · no PR yet · `vidbina/z-123-add-oauth2-google-login`

**Ask:**
 - Token expiry — ticket says "handle gracefully" but doesn't specify.
   Options: (a) silent refresh, (b) redirect to login, (c) both with fallback
 - Google permission scope — email only, or also profile?
```

Note where the open questions live: **not** in the body as a "Need your input" section, but in the ask at the end. The body reports what is settled; the closing block carries what is not. In pair programming, asking questions as they arise is expected — batch the ones that are ready at the same time rather than asking them one by one.

## Phase 2 — Plan the work

### Break into atomic steps

Each step should be:

- **Reviewable in isolation** — a human can read the diff and understand the intent
- **Testable** — either via existing tests, a new test, or manual verification
- **Committable** — it doesn't leave the codebase in a broken state

### Identify parallelism

Mark which steps are independent and can be worked on by concurrent subagents. Typical parallel opportunities:

- Tests for different modules
- Implementation of independent functions/components
- Documentation updates alongside code changes

### Present the plan

```
Plan for Z-123 — Add OAuth2 support for Google login

Step 1: Add Google OAuth callback route
  Files: src/routes/auth.ts, src/config/oauth.ts (new)
  Test: src/routes/__tests__/auth.test.ts

Step 2: Token storage in session metadata    ← parallel with Step 3
  Files: src/services/session.ts
  Test: src/services/__tests__/session.test.ts

Step 3: Silent token refresh middleware       ← parallel with Step 2
  Files: src/middleware/auth.ts
  Test: src/middleware/__tests__/auth.test.ts

Step 4: Update login UI with Google button   ← after Steps 1-3
  Files: src/components/LoginForm.tsx
  Test: manual verification

Ready to start?
```

Wait for the navigator's approval or adjustment before proceeding.

### Comment the plan to Linear

After the navigator approves (or adjusts) the plan, post it as a reply in the current thread via the comment skill:

```
Skill("comment", "Reply in thread {thread-id} on {ticket-id} titled \"Plan\" from skill \"pair\" with body:

- [ ] Step 1: Add Google OAuth callback route
- [ ] Step 2: Token storage in session metadata (parallel with 3)
- [ ] Step 3: Silent token refresh middleware (parallel with 2)
- [ ] Step 4: Update login UI with Google button (after 1-3)")
```

Step completions and mid-session adaptations reply into the same thread. The plan checklist is the resumption point if the session is interrupted.

## Phase 3 — Execute

### Work through the plan

For each step:

1. **Announce** what you're about to do. "Starting Step 1 — adding the OAuth callback route."
2. **Branch fit check.** Before touching any files, verify this step's files fit the branch purpose. Apply the Category A / Category B protocols from the Phase 0 branch fit check if a mismatch is detected.
3. **Implement** the change. Make the code changes.
4. **Decision record maintenance.** If the step touches a file in `docs/decisions/`, append a Status Log row: today's date, `claude` as author, the ticket ID in Related Tickets, and a concise note stating *what changed and why* — not just that an edit happened. Bake the purpose in so the row is scannable on its own (e.g. "Added disclosure-provider pricing comparison via pair KB-9", not a bare "Updated via pair KB-9"). This keeps the record's audit trail intact. If the step writes research or spike findings into the record (or any doc), apply the **Citing claims** rule from Phase 1. A record or other document gets the full pattern: superscript markers and a numbered Sources section.
5. **Run quality checks** if the repo has them (lint, typecheck, test). Run these in the shell. If a check fails, fix it before presenting.
6. **Present the change.** Print a concise summary of what changed and why. Don't dump the full diff — describe the intent and highlight non-obvious decisions.
7. **Draft commit message.** In both modes, delegate to the `/commit` skill for message drafting. The `/commit` skill handles convention lookup, type/scope selection, atomicity checks, and message formatting. Never draft commit messages freehand.
8. **Checkpoint.**
   - **Checkpoint mode:** Present the change summary and the drafted commit message. Pause for the navigator's steering input. If the navigator says "looks good," they commit using the drafted message. If they want changes, iterate. Don't ask the navigator to review code line-by-line in chat — that's what the PR is for.
   - **Yolo mode:** Auto-commit with the drafted message. Print the commit hash and message. Continue to the next step.

   **Yolo commit discipline:** Commit immediately after each step passes quality checks — before starting the next step. Do not batch changes across steps and commit at the end. Committing on the go preserves the cleanest atomic boundary: each step's files haven't yet been mixed with the next step's. When a step spans multiple files (implementation + its tests), include all of them in the same commit. If the step also updates docs/config (env var examples, changelogs), bundle those in the same commit too — one logical concern, one commit.

9. **Push immediately.** After each commit (checkpoint or yolo), push to remote without asking. Pushing is not a HITL gate — the merge is. Pushing keeps the remote branch current, enables GitHub review of individual commits, and prevents work loss. Never ask "shall I push?" — just push.

### Open the PR early

After the first commit is pushed (Step 1), **immediately delegate to the `/pr` skill** to open the PR. Don't wait for all steps to complete — the PR is a visibility and review surface, not a completion gate. The PR title and body can reference the plan; subsequent commits appear as incremental diffs reviewable from the GitHub UI or mobile app.

This means the PR opens while work is still in progress. That's intentional — the navigator (and teammates) can review each commit as it lands, provide feedback on GitHub, and track progress without needing the CLI session open.

If the PR already exists (resuming a prior session), skip this step — just push.

### Comment step completions to Linear

After each step is committed (by the navigator in checkpoint mode, or auto-committed in yolo mode), post a reply in the current thread via the comment skill:

```
Skill("comment", "Reply in thread {thread-id} on {ticket-id} titled \"Step 1 complete\" from skill \"pair\" with body:

Added Google OAuth callback route in `src/routes/auth.ts` and `src/config/oauth.ts`.
Test added in `src/routes/__tests__/auth.test.ts` — passing.

Commit: `a1b2c3d`")
```

### Parallel execution

When the plan has independent steps, use subagents to work on them concurrently:

- Each subagent receives the full plan context and its assigned step
- Each subagent writes its changes and runs its tests
- When both complete, present the combined results to the navigator
- Each step is committed separately (atomic commits) — in checkpoint mode the navigator reviews each; in yolo mode both auto-commit

After parallel subagents complete, post one combined comment to keep the thread focused rather than interleaving.

### Adapting mid-session

Pair programming is fluid. The plan from Phase 2 is a starting point, not a contract. If the navigator wants to:

- Reprioritize steps → adjust the order
- Add a step → insert it
- Skip a step → skip it
- Change approach entirely → re-plan from Phase 2

Accommodate without friction. The navigator steers.

When mid-session adaptation happens, post the change as a reply in the current thread via the comment skill. Use the appropriate emoji prefix in the title:

```
Skill("comment", "Reply in thread {thread-id} on {ticket-id} titled \"🚨 Plan adjusted\" from skill \"pair\" with body:

Step 3 (Silent token refresh middleware) replaced with:
Step 3a: Explicit re-login flow on token expiry

Reason: Navigator decided silent refresh adds complexity without clear UX benefit.")
```

Use these emojis for mid-session events:
- 🚨 — plan change (step reordered, replaced, or approach changed)
- ⏭️ — step skipped
- 🌟 — step added
- 🚧 — blocker discovered mid-implementation
- ⚠️ — conflict between plan and reality (code doesn't behave as expected, API doesn't work as documented, etc.)

## Phase 4 — Wrap up

When all steps are implemented (or the session ends naturally):

### Summary

Print what was accomplished:

- What was implemented, what tests were added/updated
- What's left (if anything) and whether it needs a follow-up session or more design
- Any blockers or open questions that surfaced during implementation

Shape it per **Check-in shape**. The wrap-up is the message most likely to be read cold — days later, from a phone, with no memory of the session — so the closing block matters most here. Its navigation is fully known by now, so it carries the real links:

```
**TL;DR** — All four steps landed; OAuth callback, token storage, re-login
flow, and the login button. Silent refresh was dropped mid-session in favour
of explicit re-login. PR is out of draft and ready for review.

[Z-123](https://linear.app/acme/issue/Z-123/add-oauth2-support) · [#47](https://github.com/acme/app/pull/47) · `vidbina/z-123-add-oauth2-google-login`

**Ask:** review #47 when you get a chance — nothing blocking.
```

### Commit threshold

If there are uncommitted changes (checkpoint mode only):

- Use the `commit` skill to generate messages for any uncommitted work
- If multiple logical changes are uncommitted, suggest breaking them into separate commits and provide a message for each
- The navigator decides what to stage and commit

### PR check

The PR should already exist (opened after Step 1 in Phase 3). If it doesn't (e.g. the session skipped imagegen and went straight to one commit), create it now via the `/pr` skill.

When the branch work is complete, promote the PR out of draft and hand it off for review:

1. **Ensure the last commit is pushed.**
2. **Flip the draft to ready** — if the PR is still a draft (opened PR-early in Phase 3), run `gh pr ready <n>` now that the work is done. A completed PR left in `Draft` blocks the merge button and signals "still WIP" to the team.
3. **Transition the ticket to In Review** — this is the moment it moves to In Review (a draft PR deferred it at creation — see `/pr` Phase 5). Update the issue (e.g. `save_issue`, `state: "In Review"`).

The flip is tied to completion, not memory — don't leave a finished branch's PR in draft.

### Comment wrap-up to Linear

A session ending is not a thread ending. Which one you post depends on whether the work the current thread holds is done:

- **Work continues in a later session** — post a plain `Session wrap-up` reply in the current thread: what was completed, what remains. The thread stays open, and the next session picks it up as the current thread.
- **The work is done** (PR promoted to ready, or the approach abandoned) — close the thread: a ✅ reply whose body is the summary of what was tried and how it concluded, then ask the navigator to resolve the thread in Linear. Agents cannot resolve threads. A later attempt at the same ticket opens the next `T{n}`.

```
Skill("comment", "Close thread {thread-id} on {ticket-id} from skill \"pair\" with summary:

**Completed:**
- [x] Step 1: OAuth callback route
- [x] Step 2: Token storage
- [x] Step 3a: Explicit re-login flow
- [x] Step 4: Login UI with Google button

**Remaining:**
- (none — PR created: #47)

**Commits:** a1b2c3d, d4e5f6a, b7c8d9e, f0a1b2c")
```

## Anti-patterns

- **Don't bury the conclusion mid-body.** Every chat-facing check-in ends with the closing block — detail first, TL;DR then ask last (see **Check-in shape**). A check-in that opens with a heading and a table and leaves the load-bearing finding three paragraphs down makes the navigator excavate it. Do not flip the TL;DR to the top to match `/troubleshoot`; the inversion is deliberate.
- **Don't drop the ticket and PR links.** The closing block always carries them, as links, and states `no PR yet` when there is none. Silently omitting the PR is ambiguous between "there is none" and "forgot", and the navigator should never have to fall back on the harness status bar to find out which.
- **Don't pad the TL;DR with topic labels.** "Assessment complete, plan drafted" tells the navigator nothing they couldn't infer from the phase. Carry facts: what was found, what it changes, what state the work is in.
- **Don't work silently for long stretches.** This is pairing, not autonomous mode. Check in after each atomic step. If exploration takes a while, print progress notes.
- **Don't commit in checkpoint mode.** All git write operations are HITL unless the navigator explicitly switched to yolo mode.
- **Don't leave a finished branch's PR in draft.** When the work is complete, flip the draft to ready (`gh pr ready`) and move the ticket to In Review at wrap-up (Phase 4). A completed PR stuck in draft blocks the merge button and reads as WIP.
- **Don't skip the derisk phase.** Feasibility unknowns caught early save time. Don't jump to implementation because "it's probably fine."
- **Don't hard-block on the readiness gate.** It's advisory like `/issue`'s scope gate — surface a not-ready ticket (failing the Definition of Ready, or sitting in `Icebox`/`Needs Scoping`) and offer to bounce it to `Needs Scoping`, but the navigator always decides. Never refuse to pick up work.
- **Don't serialize parallelizable work.** If two steps are independent, use subagents. The navigator's time is valuable.
- **Don't make large changes without checkpoints.** If a step turns out bigger than expected, break it down further and checkpoint mid-step.
- **Don't assume the plan is fixed.** The navigator can redirect at any checkpoint. Accommodate without pushback.
- **Don't ask trivial questions.** The navigator is engaged but shouldn't be pestered. Ask about direction and judgment calls, not about syntax or obvious implementation details.
- **Don't ignore the repo's quality gates.** If the repo has lint/test/typecheck commands in CLAUDE.md or README, run them before presenting a change.
- **Don't touch unrelated code.** Stay within the scope of the ticket. If you notice unrelated issues, mention them verbally — don't fix them unless the navigator asks.
- **Don't post "starting spike" comments.** Wait for the spike to complete, then post findings. One comment per spike, not a running log.
- **Don't post bare research findings.** A spike finding, a verifiable claim about the outside world, is cited wherever it's written: inline links in a short comment, the full Sources pattern in a doc (see Phase 1 "Citing claims"). A claim a reader must re-google defeats the spike. Process/coordination comments (plans, step completions, blockers) are exempt — they make no external claim.
- **Don't open a top-level comment per phase.** The assessment, plan, step completions and wrap-up are replies in the current thread. A session that leaves three top-level comments on a ticket is the wall the comment protocol exists to prevent.
- **Don't interleave parallel step comments.** When subagents work concurrently, post one combined comment after both complete.
- **Don't create PRs without pitching first.** Always show the proposed PR content in chat and get explicit approval before running `gh pr create`.
- **Don't skip Status Log maintenance on decision records.** If a step touches `docs/decisions/*.md`, append a Status Log row. The record's audit trail must reflect every mutation.
