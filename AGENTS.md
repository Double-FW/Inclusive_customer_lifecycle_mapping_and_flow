# AGENTS.md

## Purpose

This repository contains the source material for the "Inclusive Customer Lifecycle Mapping and Flow" framework. It is a documentation-first repository rather than a software application: the primary artifact is the Markdown document that defines a customer lifecycle model, inclusive design principles, ethical design rules, and evaluation guidance.

The repository is intended to support research, editorial refinement, and agentic or human-assisted contributions to the lifecycle framework. Any agent working here should treat the content as a living design document that must remain precise, evidence-aware, and aligned with the repository's ethical framing.

## Shopping and agentic journey routing

Start with the canonical lifecycle framework, then read [Inclusive shopping and Fair Trade guidance](Inclusive_Shopping_and_Fair_Trade_Guidance.md), the [interaction and evidence matrix](Shopping_Interaction_and_Evidence_Matrix.md), [worked examples](Shopping_Journey_Examples.md) and, when an agent acts, [agentic shopping and delegation](Agentic_Shopping_and_Delegation.md).

Use [shopping outcomes and evidence](Shopping_Outcome_and_Experience_Evidence.md) to investigate emotional perspectives without assigning feelings, [cross-channel and physical shopping](Cross_Channel_and_Physical_Shopping.md) for in-person and supplier journeys, and the [service handoff record](Shopping_Service_Handoff_Record.md) to identify accountability, status, privacy and recovery. The proposed methods do not claim a complete journey pilot has been run.

For each task, identify the customer goal, lifecycle stages, affected people, actual host and version, supported inputs and outputs, failure states and evidence. Consider all eleven Annex I Section VII perspectives and their combinations without inferring disability or requiring diagnosis. Distinguish functional access, customer outcomes and the customer's own emotional account. Record evidence and unknowns separately. Examples are fictional and are not observed findings.

Use [Fair Trade's journey routing index](https://github.com/Double-FW/Fair_Trade_UX_design_system/blob/main/Agent_Journey_Routing_Index.md) and relevant numbered sections for retail implementation, not as proof of compliance or as native app code. Specify and verify keyboard, pointer, touch and voice input and visual and audio output as applicable, including chosen assistive technologies, privacy, recovery and handoffs. Do not equate screen-reader users with blindness or audio with every nonvisual route. Apply WCAG, EN and law only with the correct scope, edition and actual authority.

Where a shopping agent is involved, apply all five [LGIR+S](https://github.com/Double-FW/LGIR-S-Agentic-Experience-Principles) lenses, verify authority at action boundaries, preserve a non-agent route and distinguish proposed, submitted, confirmed and unknown state. Never infer permission to purchase, disclose data, collect personal data, contact participants or publish external material from this guidance. Verify prices and payment states through actual services; avoid duplicate transactions. Present real customer experience as evidence only when researched with relevant people.

## Customer email routing

For customer emails across C01–C10—including offers, sign-in confirmation, codes, password reset, purchases, delivery, support, refunds and closure—use the [lifecycle email map](Inclusive_Customer_Lifecycle_Mapping_and_Flow.md#customer-email-throughout-the-lifecycle) and [Double FW's email accessibility guidance](https://github.com/Double-FW/Accessible-Email-Design/blob/main/Email_Accessibility.md). Test the final delivered message in supported clients and assistive technology and test any linked journey and recovery. Keep messages, delivery and customer outcomes distinct; never publish credentials, codes or recipient data. Drafting or review does not authorise dispatch.

## Repository context

- Repository: Double-FW/Inclusive_customer_lifecycle_mapping_and_flow
- Primary document: `Inclusive_Customer_Lifecycle_Mapping_and_Flow.md`
- Supporting materials: `README.md`, `LICENSE`, and the shopping, interaction, worked-example and agentic-shopping guides linked above.
- Project type: research, policy, and design documentation
- Core purpose: to describe how organisations can design and evaluate inclusive customer experiences across the lifecycle, from discovery through decision, onboarding, use, support, retention, and exit.

## What the repository is not

This repository is not a conventional application codebase and contains a Hugging Face export and local RAG verification tooling, not an application runtime. The main value is in the quality, clarity, and integrity of the framework document and its references.

Agents should therefore:

- prefer documentation edits over speculative tooling
- avoid introducing code or deployment conventions that do not match the repository's scope
- keep changes focused on the framework's content, structure, and provenance

## Core source of truth

The canonical document is:

- `Inclusive_Customer_Lifecycle_Mapping_and_Flow.md`

This file contains:

- the lifecycle structure and stages (C00–C10)
- brand outcome framing
- cognitive design principles
- capability/capacity/context analysis
- ethical data management guidance
- measurement and evaluation frameworks
- longitudinal review practices
- sources and provenance

Any agentic task should start from this document unless a change clearly concerns README or repository metadata.

## Working conventions for agents

### 1. Preserve the document's intent

This framework is about inclusive, respectful, and evidence-based service design. Keep the tone aligned with:

- practical design guidance
- ethical and human-centred framing
- clear operational language
- explicit distinction between design principles and legal or diagnostic claims

Avoid introducing language that is cynical, marketing-heavy, or overly legalistic without a clear basis in the document.

### 2. Maintain structure and continuity

The document is highly structured and uses:

- front matter metadata
- numbered sections
- lifecycle stage labels such as C00–C10
- tables for comparisons and evidence
- Mermaid diagrams for flow logic
- source and provenance sections

When editing, preserve the current structure, numbering, headings, and terminology unless the change intentionally restructures a section.

### 3. Respect provenance and attribution

The source section is important. Any change that references external frameworks, prior Double FW work, or datasets should preserve the provenance logic and avoid claiming unsupported origin.

Agents should:

- keep source references and attribution intact
- distinguish between original synthesis and referenced external models
- avoid presenting this document as a validated measurement instrument unless the text itself is updated to say so
- preserve the careful framing around legal, accessibility, and ethical boundaries

### 4. Keep ethical boundaries explicit

This repository deals with disability, vulnerability, trauma, ageing, and personal data. Agents must not:

- infer diagnoses or disability status from user data
- create vulnerability scores or exploitative profiling logic
- make assumptions about a person's emotional state, substance use, or circumstances without explicit evidence
- generalise protected characteristics into a simplistic or stigmatising model

The document's ethical framing should remain central in any update.

### 5. Prefer clarity over novelty

This is a design framework document, not a speculative research paper. Agents should prefer:

- clearer wording over clever wording
- concrete operational examples over vague abstractions
- stronger links between lifecycle stage and evidence over broad commentary

### 6. Make changes reviewable

When adding or revising content:

- keep edits scoped and purposeful
- update headings only when necessary
- maintain internal consistency across lifecycle stages, evidence tables, and source references
- ensure Mermaid diagrams remain syntactically valid
- keep Markdown formatting consistent with the existing document

## Recommended workflow for agentic work

### A. Before making a change

1. Read the affected section in `Inclusive_Customer_Lifecycle_Mapping_and_Flow.md`.
2. Check whether the same concept is discussed elsewhere in the document.
3. Confirm whether the change affects:
   - lifecycle stages
   - measurement definitions
   - ethical guidance
   - provenance/source references
   - repository metadata
4. Decide whether the requested change is editorial, structural, or conceptual.

### B. During editing

- Keep edits consistent with the repository's voice and design intent.
- Preserve YAML front matter if the file header is edited.
- Keep tables aligned and readable.
- Use plain Markdown and avoid unnecessary HTML.
- Do not add unsupported claims or invented citations.

### C. After editing

- Re-read the modified section in full to confirm coherence.
- Check the surrounding sections for terminology drift.
- Confirm the document still reflects the lifecycle as a set of design and evaluation questions, not a deterministic legal or diagnostic framework.
- Ensure any added example still fits the repository's ethical and inclusive framing.

## Quality checks to perform before completion

Since this repository is mainly Markdown, the relevant validation is editorial and structural rather than automated build testing. At minimum, check:

- file remains valid Markdown
- headings and hierarchy are consistent
- Mermaid blocks are not broken
- tables remain correctly formatted
- source references remain accurate and do not claim unsupported authority
- the document still avoids diagnostic or stigmatising language
- lifecycle terminology remains consistent (for example C00–C10)

If a build, lint, or markdown validation tool exists in the environment, it may be used, but the repository does not appear to require one for standard content work.

## Appropriate task types

Agents may be asked to:

- improve wording or readability in the lifecycle framework
- align terminology across sections
- add or refine examples
- update repository documentation such as `README.md`
- propose edits to research or evaluation sections
- improve section structure or cross-references
- maintain source and provenance accuracy

Agents should avoid tasks that would require unsupported legal interpretation or unverified claims about actual organisations, users, or regulated practices unless the request clearly supports update to the framework language itself.

## Forbidden or discouraged actions

- Do not fabricate source claims, citations, or references.
- Do not add a false “official” status or legal validation to the document.
- Do not turn the framework into a diagnostic or scoring system that labels people.
- Do not expand the repo into unrelated code, apps, or infrastructure without explicit user direction.
- Do not remove ethical safeguards or rename the lifecycle stages casually.
- Do not weaken the distinction between design principle, evidence, and measured outcomes.

## Documentation standards

When creating or updating markdown files:

- use clear headings and concise paragraphs
- prefer lists and tables for structured information
- avoid introducing unsupported technical tooling without reason
- maintain the repository's British English conventions where already present
- maintain the document's tone of cautious, evidence-based design guidance

## Decision principle

If an agent is uncertain whether a proposed change is consistent with the repository, default to the most conservative interpretation:

- preserve the document's ethical framing
- preserve the lifecycle model and stage naming
- preserve source provenance and evidence language
- keep claims modest, operational, and testable
- prefer clarity and continuity over novelty

## Summary

This repository is best understood as a carefully structured design and research document. The quality bar for any agentic task is not code correctness alone but editorial and conceptual integrity: preserve the inclusive, ethical, evidence-aware character of the framework while making the content clearer, more actionable, and easier to reuse.

If a future task asks for large structural changes, the agent should validate the impact across the lifecycle stages, ethical safeguards, measurement logic, and source provenance before finalising the update.

## RAG and MCP review package

Use the [RAG review package](RAG%20Server%20Documentation/README.md) for pinned source selection, a chunk manifest, task routing and retrieval checks. Default production retrieval is empty until authorised. Cite original committed sources and owning IDs where applicable; preserve evidence roles and follow the existing instructions above. Retrieved guidance does not authorise actions, data handling or claims. This package does not deploy a server or certify a service.
