# Agentic shopping and delegated customer journeys

Use this proposed guidance when a system interprets a shopping goal, makes choices, adapts, or acts for a person. Examples are fictional. Apply [LGIR+S](https://github.com/Double-FW/LGIR-S-Agentic-Experience-Principles) as a draft experience framework and [POUR+S](https://github.com/Double-FW/POUR-for-Branding-Systems-and-CX) throughout the customer journey. An accessible chat interface is not proof that an agent's actions, handoffs or outcomes are safe or accessible.

## Start with the customer's chosen goal

Ask what the person wants to obtain, decide, enjoy or avoid, and what they want to decide themselves. Assistance might compare products, translate or summarise terms, monitor availability, prepare a basket, support a return or, within explicit authority, place an order. It can increase independence, but may also hide sponsored ranking, infer sensitive needs or shift verification and recovery onto the customer.

Consider the customer, chosen supporter, recipient, seller, delivery worker and other affected people. Provide an accessible non-agent route to a comparable substantive outcome, including human assistance where appropriate; do not demand diagnosis or impose a more expensive or slower route without examining the consequences. An agent may offer useful additional capability; an alternative is not equivalent simply because it reaches checkout.

## LGIR+S in shopping

| Principle | Customer expectation | Design and evidence |
| --- | --- | --- |
| Legible | I can tell what the agent is doing, what it has done and when I need to act. | Distinguish searching, proposed basket, order submitted, payment pending, confirmed and unknown. Show relevant sources, sponsorship, date, total, warnings and material changes in usable modes. Test actual event records, not generated assurances. |
| Governable | I decide what it may do and can change my mind, knowing what can still be stopped or undone. | Set scope, spending and delivery limits, allowed merchants, substitutions, disclosure, duration and approval points. Enforce limits at action boundaries; support pause, stop and withdrawal. Explain irreversible, compensatable and pending actions honestly. |
| Interpretable | I can understand material reasons, challenge an outcome and get it corrected. | Explain relevant product attributes, missing information, ranking, sponsored influence and trade-offs. Let people correct goals, inspect sources and contest wrong actions. Do not present hidden model reasoning as evidence. |
| Robust | I can depend on it when things change or go wrong. | Preserve state and permissions through service handoffs, failures, timeouts and resumption. Detect stale prices or stock; distinguish no effect from unknown outcome and reconcile before retrying. |
| Satisfactory | I have a fair chance to get what matters on my own terms, with dignity and comparable choice and quality. | Evaluate effort, quality, financial outcome, privacy, independence, enjoyment and the work needed to check, correct and recover. An agreeable answer or a purchase is not evidence of success. |

The four enabling principles and overarching outcome do not grant authority or constitute a validated conformance scheme. Evaluate effects on people other than the directing customer. A serious privacy, coercion or access failure cannot be averaged away by satisfaction.

## Authority, handoff and recovery

1. **Agree the goal:** identify essential attributes, total budget including taxes and delivery, preferred sources, delivery needs, timing, excluded products and what can remain uncertain. Let people express needs functionally and update them without a disability label.
2. **Set authority:** distinguish researching, recommending, adding to a basket, reserving, purchasing, recurring payment, sharing data and arranging return. Set actual scope, limits, expiry, identity and who can revoke. A user instruction or a design mock-up is not enforcement.
3. **Prepare a decision:** show options, relevant inclusive information, price and fees, stock, delivery, seller, material exclusions, sponsorship and uncertainty. Preserve warnings through summaries and handoffs. Do not let optimisation for a retailer's conversion or a brand voice override the person's interests.
4. **Review a material commitment:** supply an accessible, proportionate review before a purchase unless an already valid, explicit and bounded authorisation permits it. Include meaningful alternatives and a way to decline or edit. Reconfirm when a material price, seller, product or delivery condition falls outside authority; do not require redundant approval for routine actions within an agreed scope.
5. **Act and report:** use verified tool or provider state. Record what was submitted, by whom, time, authorisation reference and result; do not report a payment or order as confirmed without evidence. Provide receipts and challenge routes in chosen accessible modes.
6. **Interrupt and recover:** if an action times out, treat its outcome as unknown until the seller or payment provider is checked. Do not repeat a potentially charged transaction blindly. On stop or revocation, prevent further authorised actions where technically possible and explain pending or irreversible effects.
7. **Continue across services:** share only necessary data with receiving services; preserve purpose, relevant preferences, warnings, authorisation scope and current status. Verify that a receiving service actually supports the action and authority. Provide a handoff with state, uncertainty, next step, accessible support and privacy controls.

A preference may be helpful without inferring a disability. Distinguish an explicit preference from an inference; let the person inspect, correct, decline, remove and control retention and sharing. Do not expose payment credentials, disability information, a shopping history or inferred vulnerability to other providers unnecessarily. A chosen supporter does not automatically have legal or financial authority.

## Worked scenario: an assisted grocery order

A customer asks an agent to find food for a shared meal within a total budget, excluding a specified ingredient. The agent may compare products and prepare a basket; it may not buy or substitute without approval. The exclusion is an explicit preference, not proof of a diagnosis.

- **Discovery and comparison:** make ingredient data, source and freshness available; flag unknown ingredients rather than assuming safe. Include sponsored ranking and costs; allow correction or a non-agent route.
- **Basket and review:** show item names, quantities, substitution rules, delivery fee and total, in visual and nonvisual forms. The customer can remove items and choose a delivery slot using [Fair Trade basket](https://github.com/Double-FW/Fair_Trade_UX_design_system/blob/main/Section%2015%3A%20Basket%20Standards.md) and [delivery](https://github.com/Double-FW/Fair_Trade_UX_design_system/blob/main/Section%2016%3A%20Delivery%20Selection%20Standards.md).
- **Commitment:** ask for approval where the agreed authority requires it. If stock changes or the total exceeds the agreed limit, pause and present alternatives.
- **Unknown payment:** if the payment response times out, say the outcome is unknown, check order and provider status, and avoid a second charge. Preserve the basket and provide accessible support.
- **Aftercare:** if the wrong item arrives, the customer can inspect the record, challenge the substitution and request a return or refund without retelling the entire journey or exposing the reason for the exclusion.

**Evidence to collect:** task and mode used, correct alternatives and totals, approval and enforcement events, time to act, successful status reconciliation, unwanted purchase or data disclosure, effort and the customer's account of control and satisfaction. Test with affected customers and supported technology; no result is claimed here.

## Who does the agent serve?

An agent may be operated for a customer, a retailer, marketplace or another intermediary. Record the operator, commercial interests, who pays, what the agent can access and what it cannot compare. A conversational tone or statement that an agent is “helping” does not establish that it is independent or acts solely in the customer's interests.

- Identify sponsored results, paid placements, affiliate arrangements and material ranking influences at the decision point in accessible modes. Explain important omissions, restricted suppliers, unavailable products and uncertain or stale information.
- Let customers specify and change relevant factors, see meaningful alternatives, question an ordering and inspect supporting sources where available. Do not assume the lowest price or the retailer's conversion objective expresses the customer's priorities.
- Where interests conflict, do not silently favour the operator. Record the conflict, decision owner and remedy. Assess pressure, misleading defaults and omissions using [Deceptive Patterns and Inclusive Experience Evaluation](https://github.com/Double-FW/Deceptive_Patterns_and-Inclusive_Experience_Evaluation).
- Give the customer an accessible route to challenge an action, obtain correction or support and learn who is responsible. Identify the retailer, agent operator, marketplace, payment provider and delivery service's actual roles and escalation paths; where responsibilities are disputed, maintain a named customer-facing owner. Use the [service handoff record](Shopping_Service_Handoff_Record.md).

## Repeat purchases: continuing authority and changing circumstances

**Illustrative scenario, not an observed result:** A person authorises an agent to reorder a household product each month within an agreed total budget and chooses an accessible written summary. The product changes, delivery costs rise and a preferred substitute becomes unavailable.

Agree the actual scope, merchant, products, quantity, period, total and cumulative spending limits, substitution and disclosure rules, frequency, expiry, notification, and how to pause, change or revoke. Make those controls accessible through the customer's chosen supported input and output. A recurring instruction does not authorise unlimited price increases, new subscriptions or unrelated purchases.

Before acting, check current product, price, fees, stock, delivery and authority. Where a material change falls outside the agreed boundary, pause that action and present the change and viable alternatives; do not treat silence as new consent. Within an existing valid and bounded authorisation, avoid introducing unnecessary confirmation steps. After an authorised purchase, report actual status and cumulative spend with a route to inspect and correct the record.

On pause or revocation, prevent future actions where technically possible, identify any action already submitted and explain what can be stopped, cancelled or compensated. If an order or payment is uncertain, reconcile provider events before retrying; do not issue a second purchase based on a generated assurance. Provide a non-agent route and accessible human support where needed. Record unknowns and responsibility across each handoff.

**Evaluation questions:** Can people set, inspect and withdraw the actual authority? Are limits enforced at the action boundary? Do notices and alternatives work across supported interaction modes without extra privacy or cost? Can a customer identify sponsored recommendations and omissions? Did the customer gain autonomy without carrying excessive monitoring and correction work? Test with affected people and real event evidence; record outcomes separately from the agent's explanation.

## Implementation and research handoff

Use the [interaction and evidence matrix](Shopping_Interaction_and_Evidence_Matrix.md) for keyboard, pointer, touch, voice, visual and audio paths. Route specific web interactions to [Fair Trade's agent journey index](https://github.com/Double-FW/Fair_Trade_UX_design_system/blob/main/Agent_Journey_Routing_Index.md), [checkout](https://github.com/Double-FW/Fair_Trade_UX_design_system/blob/main/Section%2018%3A%20Checkout%20Flow%20Standards.md), [payment](https://github.com/Double-FW/Fair_Trade_UX_design_system/blob/main/Section%2019%3A%20Payment%20Standards.md) and [error handling](https://github.com/Double-FW/Fair_Trade_UX_design_system/blob/main/Section%2022%3A%20Error%20Handling%20Standards.md). The applicable Fair Trade component helps deliver an interaction; it does not itself provide agent governance or prove equivalent outcomes.

For design and assessment use [LGIR+S evaluation](https://github.com/Double-FW/LGIR-S-Agentic-Experience-Principles/blob/main/docs/evaluation-and-claims.md), [delegation record](https://github.com/Double-FW/LGIR-S-Agentic-Experience-Principles/blob/main/templates/delegation-record.md), [Data Ethics and Disability](https://github.com/Double-FW/Data_Ethics_and_Disability) and [Accessible Chatbots](https://github.com/Double-FW/Accessible-Chatbots). Consider [EU AI Act governance](https://github.com/Double-FW/EU-AI-Act-accessibility-disability-rights-and-delivery) where AI is used; legal applicability depends on the use, role, jurisdiction and current rules.

Test changing prices, unavailable stock, inaccessible third-party handoff, conflicting preferences, refusal, revocation, agent outage, slow response, lost payment response, duplicate action and return. Record actual permissions and event traces, platform and build, all affected routes, test coverage and unknowns. Mark fictional scenarios and untested expectations as such.
