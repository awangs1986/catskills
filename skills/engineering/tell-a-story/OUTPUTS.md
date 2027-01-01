# Save the user's story

Read this for the required story artifact, and for a SPEC or BACKLOG only when the user explicitly requests that separate derivative. The original story remains the source of product intent.

## Destination

Use the project's established product-story location, otherwise `.scratch/<feature>/story.md`. Show the path before writing. Read existing files first; preserve unrelated work. On a revisit, preview new entries, affected references and the proposed revision. Append only after explicit confirmation. Keep earlier approval records tied to their original revisions. Never overwrite an approved source entry. If a different product occupies the path, choose a separate location with the user. Without a writable workspace, provide the full Markdown inline.

A confirmed story is a product experience reference, not a published issue or permission to implement. Optional derivative documents live beside it as `spec.md`, `backlog.md` and `backlog/<NN>-<slug>.md`. Keep draft backlog files out of the tracker's `issues/` directory; no issue publication or triage changes.

## Story structure

Use headings and labels in the project's documentation language or the user's language; the original entries always keep their original language and formatting. Assign each user message a stable ID. Keep all substantive story messages in their actual chronological order, including corrections and user-supplied answers. Put the exact body between structural delimiters chosen so they cannot conflict with the message. The delimiting syntax is not part of the entry. Preserve even a user-authored code block or literal quote. Do not insert quote markers into, remove leading/trailing whitespace from, or otherwise edit the original body. No agent narrative or rewritten version appears in the entry section.

Use this structure. Repeat the entry block for each original message.

```markdown
# Product story: <scope>
Revision: <revision>
Status: <draft or confirmed>
Confirmation: <exact user confirmation or pending>

## Original user story entries

### <entry ID>
<exact original user message>

## Category index
- Product vision: <IDs>
- User experience: <IDs>
- Experience constraints: <IDs>
- Technical concept: <IDs and status as binding, suggested or left to planning>
- Mental model: <IDs and passage references, if applicable>
- Version boundary: <IDs>

## Context provenance (optional, not user story)
<entry ID → exact original question or option, labeled agent context, only as needed to interpret an unambiguous user answer>

## Corrections and scope
<later entry ID supersedes earlier entry ID or its exact passage; explicit scope>

## Not this version
<source IDs, or none agreed>

## Open
<missing or conflicting decision, related IDs, whether it blocks the scope>

## Factual baseline (optional, not user story)
<source evidence and uncertainty; distinguish code inspection from runtime proof>

## Acceptance reference
<approved revision and path; compare the complete intended experience with real product behavior>
```

For each heading, cite IDs rather than paraphrasing the content. Metadata and factual notes never introduce requirements. If the original question or option resolves the meaning of a short answer, keep the user answer verbatim and cite that context outside the entry body. Ask for clarification only if a material decision remains ambiguous. A technical suggestion is not automatically a product constraint. The user can explicitly leave a field undecided or not applicable. In a draft, label missing decisions instead of inventing them.

Before saving, check each entry body against its source, including exact wording, punctuation, mixed languages, whitespace and multi-line formatting. Compare the ordered entries with the original conversation, not with any assistant summary. Confirm that the index covers all accepted outcomes and important constraints and that supersession links have an explicit basis. A source message that cannot be recovered exactly is a gap to disclose, not a passage to reconstruct. Do not claim confirmation for an inaccessible or incomplete source.

## SPEC: what experience are we agreeing to build?

Use this product-level frame only when requested. It can inform `to-plan` alongside the original discussion. Technical decisions and test boundaries may still be open.

```markdown
# Product spec: <name>

Status: draft (product alignment, not implementation-ready)
Story: <link to story.md, approved revision>

## Problem Statement
<person, situation, goal, and the pain in today's experience>

## Solution
<the intended experience and its observable outcome, from the person's side>

## User Stories
<numbered, agreed behaviors; each cites its source entry IDs>

## Acceptance Criteria
<each criterion ID cites an entry and user story, with a concrete condition,
action, and externally visible result, including agreed wrong paths>

## First Version
<what is needed for the smallest useful complete journey>

## Implementation Decisions
<only decisions actually made; otherwise "Not decided" and an Open Questions pointer>

## Testing Decisions
<agreed observable checks, and any actual testing decisions; unchosen seams
or tooling stay open rather than being invented>

## Out of Scope
<explicit exclusions and deferred scenes, with the user's reason>

## Open Questions
<question, why it matters, whether it blocks implementation, who can answer>

## Further Notes
<known current limitations and a reference to the factual baseline>
```

Trace each requirement to a confirmed entry or explicit decision. Preserve the bounds of the user's comparison. Describe acceptance through observable results and leave unsupported assumptions out. An unresolved essential blocks only the affected work.

## BACKLOG: what work would deliver that experience?

Propose vertical slices. Each delivers a small outcome a person can demonstrate. Order the first useful journey before refinements. Distinguish the user's scope and agreed priorities from proposed sequencing.

Compare against the factual baseline when available.

- **Already supported and unchanged:** baseline, not a new build item.
- **Agreed new or changed behavior:** proposed work, with its story source.
- **Uncertain existing behavior:** an explicit investigation or blocking question, not an assertion that a feature is missing.
- **No desired changes:** say there is no new implementation backlog. An empty index with the baseline explanation is a valid result.

`backlog.md` is an index: story revision, spec link if one was requested, proposed order, links to the individual draft items, real blocking edges, and unresolved questions. The detail lives once, in each item's file:

```markdown
# <NN>: <user-visible outcome>

Status: draft (not a published issue)
Story: <link and entry IDs>
Spec: <link and criterion IDs, if a SPEC exists; otherwise omit>
Scope: <first version or later, as agreed>

## What changes
<current baseline versus intended outcome; what the user gains>

## Acceptance Criteria
- [ ] <observable result linked to its entry>
- [ ] <agreed wrong path, where applicable>

## Blocked by
<other draft items by title and link, or None; never invented issue IDs>

## Open Questions
<unresolved decisions; explicitly mark blocking ones>
```

A dependency must explain why the outcome cannot be delivered first; mere preferred order is not blocking. Keep each slice small enough to demonstrate on its own. If technical uncertainty prevents a credible slice, mark it blocked by that decision rather than guessing the architecture. `to-tickets` later handles implementation sizing, issue publication, and tracker-native blocking links; these drafts are inputs to that work, not a second issue tracker.

## Check separately requested derivatives

Only for a requested SPEC or BACKLOG. For the story alone, return to the optional matching offer in the main instructions.

- Every in-scope behavior in the agreed story is covered by the chosen output's criteria or explicitly marked open. Deferred entries remain deferred.
- Every criterion and work item traces back to a confirmed entry or decision. Remove invented scope.
- If both outputs exist, every proposed slice references the relevant spec criteria, and every requested change is covered by a slice or named blocker. Existing supported behavior does not need fake implementation work.
- Current behavior, desired changes, and uncertainty are distinguishable without reading code. Keep source pointers in the factual baseline and describe the observable result in each task.
- A revision invalidating an earlier draft is called out. Propose updates to all affected outputs and get permission, rather than leaving conflicting versions or silently overwriting approved work.

Return a short summary and ask whether the translation still matches the story. A correction returns to the user-led story loop; update downstream drafts only from the newly confirmed version. Stop before coding or publication.
