---
name: cite-claims
description: "Load this skill BEFORE writing any note, report or document that states facts about the outside world (versions, release dates, prices, limits, API behaviour, vendor or product claims, statistics), even a short one, even one you could write from memory, and whether or not the user mentions sources or names the skill. That includes research notes, write-ups, reports, comparisons, surveys, due-diligence findings, decision records, design notes, Linear documents and published artifacts. Also load it when briefing research subagents, so they collect sources while they read. Trigger for prompts like 'write a short note on whether X supports Y', 'research X and write it up', 'compare A and B', 'draft a report on X', 'summarise what we found', 'make an artifact about X', or `/cite-claims`. It sets how claims are cited: superscript markers that link to a numbered Sources list, each source with a labelled link, the claims it supports and search phrases or a labelled characterisation, unsourced claims softened or marked `?`, estimates labelled, and repo evidence pinned to a commit. Do NOT trigger for chat replies, commit messages, code changes, or process comments that make no claim about the outside world (plans, step completions, status updates)."
api_description: "Cite every factual claim in research output: superscript markers linking to a numbered Sources list with search phrases or labelled characterisations, unsourced claims marked, estimates labelled, repo evidence pinned to a commit."
---

# cite-claims

Make research output checkable. A reader should be able to go from any claim to the evidence behind it in one click, and find the supporting passage on that page without rereading it.

> **Sync note:** Short copies of this pattern live in `decision` (Phase 5 and the "Citing claims" section of Phase 6) and `pair` (Phase 1, "Citing claims"). Skills are self-contained, so each carries its own copy. When the pattern changes here, update those copies too.

## When it applies

**Full pattern, for documents.** Research notes, reports, comparisons, surveys, decision records, design notes, Linear documents and published artifacts. Anything a reader will come back to, share or act on.

**Light form, for short comments.** A Linear or GitHub comment of a few lines, such as a spike finding, may link sources inline instead of using a Sources list. The rules marked *always* below still apply.

**Not at all, for process.** Chat replies, plans, step completions, status updates, commit messages. They make no claim about the outside world. A link that points inward to navigate our own work (a commit, a file, a ticket) is not a citation.

## The pattern

### 1. Mark every factual claim where it is made

Put a superscript marker right after the claim. It links to the matching numbered entry in the Sources section near the end of the document.

```markdown
The vendor's free tier allows 60 calls a minute.<sup>[3](#s3)</sup>
```

One claim may cite several sources (`<sup>[3](#s3),[5](#s5)</sup>`). Several claims may share one source. Cite the sentence that makes the claim, not the paragraph around it.

Where the output format can't link within the page (plain text, some renderers), use `[3]` and keep the numbering.

### 2. Make each source entry checkable

Each entry in the Sources section carries:

- **A labelled link.** The label says what the page is (`Finnhub API docs, rate limits`), not just its URL.
- **The claims it supports**, briefly, so a reader can see what rests on it.
- **Either the exact phrases to search for** on the page, quoted only from text that was actually read, **or a short summary labelled `characterisation, not a quote`** when there is no single quotable passage.

```markdown
## Sources

1. <a id="s1"></a>[Example vendor API docs, rate limits](https://example.com/docs/rate-limits)
   Supports: free-tier call limit.
   Search for: "60 requests per minute"
2. <a id="s2"></a>[Example vendor pricing page](https://example.com/pricing)
   Supports: bulk history needs the paid tier.
   Characterisation, not a quote: the plan table lists bulk history only on the highest tier.

(Illustrative entries with placeholder pages. In real output, every phrase is copied from the page as read.)
```

**Always: never invent a quote.** A phrase in "Search for" must appear verbatim on the page as read. If you didn't read the passage, you can't quote it; summarise and label the summary instead.

### 3. Handle what you can't source

**Always.** A claim with no source is either:

- **softened** into what is actually known ("appears to", "the docs don't say", "we inferred"), or
- **marked `?`** where it is made, and listed under an **Unsourced claims** heading after Sources, so a reader can see what still needs checking.

A conclusion you reasoned to is not a sourced fact. Say that it is an inference.

**Memory is not a source.** A fact you recall but didn't read in this session is unsourced until you check it. Either fetch the page and cite what you read, or mark the claim `?`. Listing a URL you didn't open as a source is citing a page you haven't read.

### 4. Label estimates

**Always.** A number you estimated, extrapolated or computed is labelled as an estimate, with the inputs it came from. It is never presented as a sourced figure.

### 5. Pin repo evidence to a commit

**Always.** Link code and files in a repo at a fixed commit, not a branch: `https://github.com/<org>/<repo>/blob/<sha>/<path>#L<n>`. A branch link drifts as the branch moves; a commit link keeps pointing at what you read.

Material from a closed-source or private repo that appears in an output others can see is summarised, not quoted. Don't link it where readers can't open it.

## While researching

Collect citations as you read, not afterwards. A citation pass that needs a second round of fetches is where invented quotes come from.

When you brief research subagents (or research in parallel), tell each one to return, for every factual claim:

- the URL it came from,
- a short verbatim quote from the page that supports the claim, or a characterisation labelled as one,
- the commit SHA for any repo evidence.

Findings that come back without a source are re-sourced or dropped, not stated bare. Load-bearing claims (numbers, dates, attributions that drive a recommendation) should appear in two sources before they are stated as fact.

## Before you hand it over

Check the document once, top to bottom:

- [ ] Every factual claim has a marker, or is softened, or is marked `?`.
- [ ] Every marker resolves to a Sources entry, and every entry is cited at least once.
- [ ] Every "Search for" phrase was read on the page.
- [ ] Estimates are labelled as estimates.
- [ ] Repo links are pinned to a commit.
- [ ] Unsourced claims are listed.

## Anti-patterns

- **Bare claims.** "Vendor X is too expensive" with no source makes the reader redo the research.
- **Invented quotes.** A "Search for" phrase that isn't on the page is worse than no quote. It sends the reader looking for something that isn't there.
- **Link dumps.** A Sources list that nothing in the text cites. The reader can't tell which claim rests on which source.
- **Bare URLs.** A link with no label tells the reader nothing until they open it.
- **Branch links to code.** `blob/main/...` stops pointing at what you read once main moves.
- **Citing chat.** Plans, status updates and commit messages don't need a Sources list. Ceremony there trains readers to skip it where it matters.
