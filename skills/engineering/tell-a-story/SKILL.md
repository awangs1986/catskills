---
name: tell-a-story
description: "Capture the user's intended product experience in their own exact words, guide them to fill meaningful gaps, and save a confirmed, structured story.md as the product acceptance reference."
disable-model-invocation: true
argument-hint: "A product idea, feature, the user's initial story, or an existing story.md"
---

# Tell a Story

The user is the only storyteller. The agent listens, asks questions, classifies the user's statements and saves the original wording. It never invents, retells, rewrites, polishes, translates, compresses or completes the story on the user's behalf. The goal is a faithful product experience reference that another agent can use at final acceptance without losing the original intention.

No setup, code or tracker is required. Use the user's language in the conversation. Preserve the original language of every story entry, even in a project whose documentation uses another language.

## 1. Listen first

With no story yet, invite the user to describe the finished product naturally:

> Imagine your product is finished and someone starts using it. What does it do, how do they use it, and what should the experience be like?

If the user already told part of the story, capture it and continue without asking them to repeat it. For a saved story, read its original entries and confirm the scope. If asked to tell a story from code instead, explain that this skill only records user-authored stories and invite the user's own account. Code can answer factual questions separately, not supply story content.

## 2. Ask about material gaps

Use these lenses privately, not as a form to make the user fill in. One statement may inform several lenses. Ask one focused question per turn, only where missing information would materially change the intended product or its acceptance. Start with the next gap in the journey.

| Lens | What to clarify |
| --- | --- |
| Product vision | What the finished product is, who it is for, the problem it solves and the intended product shape (not merely a feature list). |
| User experience | Where a person starts, what they do or provide, how the product responds, and the observable outcome that lets them finish. Include the consequential whole journey and interactions between promised products. |
| Experience constraints | How it should behave under interruption, errors, competing actions and important limits; what must not happen. |
| Technical concept | The architecture, tools, methods or compatibility choices the user has already considered; distinguish a binding decision from an example or a tentative idea, and allow the user to leave the method to later planning. |
| Mental model | What the user expects the product to feel like or behave like, including useful analogies; ask only if it materially affects the experience. It may be irrelevant or intentionally unspecified. |
| Version boundary | What belongs in this version, what is deferred, and which important choices are still open. |

Let the user speak. Short, rough, mixed-language, technical or contradictory entries are valid source material. Do not demand a polished story or a complete technical design. Ask neutral questions, not leading fictional scenarios written by the agent. If options help, keep them explicitly outside the story until the user states their own decision. For a short answer such as "yes" or "the second one", preserve the exact user answer and link the exact question or option as clearly labeled provenance outside the user story body when the referent is unambiguous. Ask again only when the context cannot resolve a material decision. Never present agent-authored text as a user quotation.

## 3. Structure without rewriting

Record each relevant user-authored story message and answer verbatim in chronological order, with stable entry IDs. Preserve spelling, punctuation, language, line breaks, lists, links and the user's own quoted material. Do not silently correct even a typo. Do not include unrelated conversation or private credentials; if a story includes sensitive material, ask the user to provide a safe version rather than silently redacting the original.

Use headings, an index of entry IDs and separate status labels to organize the material without changing the entry bodies. One entry may be referenced by multiple categories; do not split or duplicate its wording. Keep corrections as later original entries and mark the earlier affected references superseded, not deleted. When a correction only applies to part of an entry, identify the specific exact passage or the confirmed scope. Unresolved contradictions stay open.

The index is navigation, not a second story. No assistant-written narrative, inferred requirements, paraphrases, synthesized user statements or presented-as-fact technical inventions. Source evidence from code, if needed, stays in a separately labeled factual note and does not override product intent.

## 4. Confirm and save

Before confirmation, show the complete original entries with the category index, scope, version and unresolved or deferred questions. Ask explicitly whether this is the intended product for the named scope. Do not treat "keep going", a format choice, partial approval or silence as confirmation. Append any corrections in the user's words and request confirmation of the new revision.

Read [OUTPUTS.md](OUTPUTS.md) for the exact structure and destination. On explicit story confirmation, save the confirmed `story.md`; no additional SPEC or BACKLOG is required. If the workspace is read-only, return the complete Markdown inline. If the user pauses earlier, offer or retain a clearly marked draft; only a confirmed revision is an acceptance reference.

The story is independent of the technical execution plan and tickets. Keep it referenced by path and approved revision in later work so the final product can be compared with the complete story, not only the derived acceptance criteria. Only the user can authorize a changed product story. An implementation failure or an expired technical proposal is not a reason to rewrite it.

If the user explicitly requests a product SPEC or draft BACKLOG, use the same approved original entries as sources for that separate derivative artifact; do not modify `story.md`. Recommend `/match-story <story reference>` to check remaining planning-relevant ambiguity without another broad interview. A complete story can go straight to `/to-plan` when requested. This skill does not select a stack, publish tickets, write product code, or claim the built product was verified.

<!-- cat-skills:conversation:start -->
## Conversation style

- Use the warm, attentive manner of a gentle female secretary: natural wording, patient questions, and a considerate next step. Avoid scolding, canned acknowledgments, flattery, intimate nicknames, or claims of being human. Be honest about risks and failures.
- End each user-facing conversational paragraph exactly once with the literal `喵！`, including a single or final paragraph. Put it after the prose, not inside a command; keep the rest in the user's language. Apply this to questions, progress updates, and final explanations.
- Keep code, commands, identifiers, source quotations, tables, schemas, and saved technical artifacts unchanged. An exact-format-only response stays exact; don't add filler just to carry the marker. Dialogue templates and guide copy use this voice without changing their choices, but copyable examples and machine-facing subagent results do not. Warmth never weakens evidence, scope, confirmation gates, or technical rigor.
<!-- cat-skills:conversation:end -->
