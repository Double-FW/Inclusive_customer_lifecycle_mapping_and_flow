# Shopping interactions and evidence: a practical matrix

Use this with [the lifecycle-to-Fair-Trade bridge](Inclusive_Shopping_and_Fair_Trade_Guidance.md). These are design and test proposals, not claims of a tested product. Choose actual platforms, access technologies, combinations, scope and reference journeys; record gaps.

## Annex I Section VII: functional perspectives

The [European Accessibility Act Annex I, Section VII](https://eur-lex.europa.eu/eli/dir/2019/882/oj) provides eleven starting perspectives. This is an inclusive design lens for the entire customer journey, not a claim that the Act applies to every example or that the list covers every person or situation. Its criteria have specific legal conditions and are not a general substitute for applicable requirements.

| Criterion | Shopping design question |
| --- | --- |
| (a) Without vision | Can someone find, compare, purchase, track and return without needing sight, using supported audio, tactile or other nonvisual routes? |
| (b) Limited vision | Can content, price, controls, state and errors be enlarged and adjusted without loss of meaning or action? |
| (c) Without perception of colour | Are stock, selected options, errors and prices distinguishable without colour alone? |
| (d) Without hearing | Can someone follow notifications, support, media and agent handoffs without sound? |
| (e) Limited hearing | Are speech intelligibility, amplification, connection and audio controls supported; can the person choose alternatives? |
| (f) Without vocal capability | Can every essential voice-driven action and support route be completed without vocal input? |
| (g) Limited manipulation or strength | Can actions be performed without fine manipulation, strong force or simultaneous controls, using suitable alternatives? |
| (h) Limited reach | Can people reach and use physical controls, counters, delivery lockers, packaging and available alternatives? |
| (i) Photosensitive seizure risk | Prevent hazardous flashing; avoid exposure before a person can control it and provide safer routes. |
| (j) Limited cognition | Can someone understand choices, retain context, take needed time and recover without excessive memory or processing demand? |
| (k) Privacy when using accessibility features | Can access tools and chosen support be used without unnecessary disclosure of personal, financial or disability-related information? |

Needs overlap, fluctuate and change with location, environment, device and available support. Include deafblind people, language, literacy and mental health where relevant, without treating any individual as a stereotype. Voice control is an input; spoken output and screen reader speech are outputs. Visual output can include text, images and icons; audio-only does not mean that all nonvisual users hear. Offer braille and tactile routes where appropriate.

## Interaction matrix: same customer opportunity

For each state, specify actual control name, value, role, status, focus, recovery and host-specific behaviour. Ensure visible content is also available programmatically where needed. Outcomes must include the information, options, timing, privacy and effort available; ending at the same screen is not sufficient.

| Shopping moment | Keyboard | Point and click | Touch screen | Voice control | Visual-only output | Audio-only output |
| --- | --- | --- | --- | --- | --- | --- |
| Search and filters | Reach search, filters, results and active choices in logical order; operate and clear without traps. | Clear targets; select and undo filters without precision demands beyond supported capability. | Reachable labelled controls; support reflow and taps, with an alternative to drag or complex gesture. | Visible label matches accessible name; say or choose an unambiguous control and correct recognition. | Display active filters, result count and no-results message in text, not colour alone. | Announce useful result updates without interrupting; discover and remove active filters, resume at results. |
| Compare products | Reach each named product and compare, open details and return with position retained. | Inspect comparison and choices without relying on hover alone. | Present comparison at usable zoom and orientation, with an alternative to horizontal drag. | Unique product and action labels allow direct selection, including repeated controls. | Show price, units, variants, stock, delivery and sponsored status with text and sufficient visual distinction. | Expose meaningful product names, attributes, structured comparison, price and sponsored status in sensible order without an exhausting forced monologue. |
| Basket and delivery | Change quantity, remove or restore, select delivery and reach a review without losing context. | Avoid misclicks through clear labels and recoverable actions. | Support tap, large enough targets where applicable, zoom and an alternative to dragging. | Controls for specific items have distinct names; confirmation is clear before a consequential action. | Show selection, quantity, total, fees and delivery changes without colour or sound alone. | Announce changes and total, identify item and available delivery choices, preserve appropriate focus and allow review on demand. |
| Payment and confirmation | Review and edit all material choices; reach and use authentication and payment securely. | Clear actionable targets; avoid hidden extra fees or misleading default options. | Forms, authentication and third-party flows work at supported zoom, orientation and keyboard conditions. | Label-based control of fields and confirmation; do not require speaking secrets aloud. | Display status and receipt clearly, including pending or uncertain state. | Announce relevant transaction state and receipt without exposing sensitive details to bystanders; allow private replay. |
| Return, support and exit | Navigate return, correction and cancellation without a trap or forced phone call. | Provide clear, equally prominent proceed and decline choices. | Allow usable, reachable steps and return-label alternatives. | Give distinct labels for return, pause, support and cancellation; allow correction. | Show request state, deadlines where applicable and available options without relying on audio. | Deliver the same return choices, fees, status and support information privately and on demand. |

Visual-only and audio-only are **test conditions**, not assumptions that all customers using a screen reader are blind or that all Deaf customers use vision alone. Add braille, switch access, magnification, combined modalities, alternative keyboards, physical assistance and real platform support where relevant. User-controlled alternatives must not demand an account, disability disclosure, extra fee or delay without a justified and tested reason.

## From interaction to acceptance

For every critical step record:

- **Goal and moment:** what the person is trying to do, the consequence and relevant C00–C10 stage.
- **Context:** actual web/native/physical host and version, device, assistive technology, input/output combinations, connectivity and supplier.
- **Expected behaviour:** information and order; control names and operations; visible and nonvisual changes; focus; timing; error prevention; saved state; stop, support and recovery.
- **Comparable outcome:** available options, total cost, privacy, accuracy, opportunity to act in time, completion, quality, effort and independently agreed minimum.
- **Evidence:** technical checks, manual interaction, assistive technology and supported platform testing, participant observation and optional reported emotion; source and version.
- **Result:** met, not met, inconclusive or not evaluated for the stated scope; observed facts separately from hypotheses; owner, impact, correction and retest.

### Worked acceptance: applying a price filter

**Intention:** independently find products under a chosen amount without losing the ability to compare. **Interaction:** a labelled filter with an editable price and an apply or clear control; updated results report the active filter and result count and retain a route to remove it. **Across modes:** keyboard can reach and operate every control; pointer and touch can select and clear it; voice commands can distinguish the field and buttons; the visual and audio journeys expose the same amount, active state and results. **Failure:** validation explains an invalid value in the supported mode; the previous results and entered value remain available. **Research:** ask participants whether comparison, effort and confidence were comparable to an adequate reference. Test dynamic updates, no results, slow connections and back navigation. Actual success requires a real implementation and customer evidence.

## Standards and verification

Use [WCAG 2.2](https://www.w3.org/TR/WCAG22/) where applicable and identify each criterion, level, page, component and exception before claiming conformance. Relevant starting points include 1.3.1 relationships, 1.4.1 colour, 2.1.1 keyboard, 2.5.3 label in name, 2.5.7 dragging movements, 2.5.8 target size minimum, 3.3.2 labels or instructions, 3.3.4 error prevention for specified transactions, 3.3.7 redundant entry and 3.3.8 accessible authentication minimum. These summaries do not replace the normative wording, conditions or exceptions.

[EN 301 549 v3.2.1](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf) covers ICT beyond websites; clause applicability and referenced WCAG version differ by technology. Check the edition and relevant jurisdiction or procurement requirement; do not imply that v3.2.1 automatically incorporates all WCAG 2.2 criteria. The EAA, WCAG and EN have different scopes. Obtain appropriate legal and technical assessment.

Use [Fair Trade outcome-led QA](https://github.com/Double-FW/Fair_Trade_UX_design_system/blob/main/Fair_Trade_Outcome_Led_QA_Matrix.md), [platform testing](https://github.com/Double-FW/Fair_Trade_UX_design_system/blob/main/Platform_Testing.md), [screen reader flows](https://github.com/Double-FW/Fair_Trade_UX_design_system/blob/main/Screen_Reader_Interaction_Flows.md) and [inclusive research](https://github.com/Double-FW/Fair_Trade_UX_design_system/blob/main/Section%2035%3A%20Inclusive%20Research%20and%20Customer%20Validation.md). Combine automated, manual and assistive technology checks with compensated, accessible research involving people with relevant lived experience. Do not treat a screen-reader simulation, automated pass or a small sample as proof of universal access.
