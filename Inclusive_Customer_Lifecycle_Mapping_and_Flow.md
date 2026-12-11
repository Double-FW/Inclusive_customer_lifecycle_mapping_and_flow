---
title: "Inclusive Customer Lifecycle Mapping and Flow"
version: "1.0.0"
author: "Double FW Ltd"
date: "2026-11-01"
language: "en-GB"
artifact_type: "customer_lifecycle_framework"
use_case:
  - "marketing_and_customer_experience_planning"
  - "inclusive_product_and_service_design"
  - "longitudinal_customer_experience_evaluation"
  - "ai_assisted_lifecycle_management"
status: "First edition for review and contextual validation"
repository: null
licence_status: "To be confirmed by Double FW Ltd before publication"
primary_outcomes:
  - "equivalent_opportunity_and_service_value"
  - "informed_choice_and_autonomy"
  - "reasonable_effort_and_recovery"
  - "confidence_dignity_trust_and_satisfaction"
---

# Inclusive customer lifecycle mapping and flow

## 1 Purpose and scope

A customer lifecycle should demonstrate that the organisation continues to deliver the experience its brand promises, as customers discover, choose, receive, use, change and leave its products or services. Success means comparable opportunity, understanding, autonomy, service value and satisfaction across different needs, preferences and circumstances. A sale, a completed task or a retained account does not establish that success.

This framework extends Double FW's existing **Accessibility Across the E-Commerce Customer Lifecycle** into a model for commercial, public, essential and emergency services, including physical products, subscriptions and assisted channels. It connects marketing planning with product experience and service operations. In services where people have little choice of provider, participation and respectful treatment matter even when acquisition and retention are not meaningful goals.

The model is a proposed Double FW synthesis, not a validated measurement instrument or an official extension of the marketing models used as references. Its stages and operating rules require testing in the adopting organisation. It is designed around outcomes rather than compliance totals; applicable duties remain a baseline and are not displaced by satisfaction findings.

**Core proposition:** the relationship between a person's capabilities, available capacity, context, preferences and the demands of a service changes throughout the lifecycle. The organisation must examine that relationship repeatedly, rather than assume the customer who joined remains unchanged.

## 2 Marketing models and the lifecycle structure

Use Smart Insights' **RACE** framework to connect planning with marketing activities: Plan, Reach, Act, Convert and Engage. Use the **McKinsey consumer decision journey** to recognise consideration, evaluation, purchase and post-purchase feedback, including return to evaluation and a loyalty loop. These are reference structures; the customer stages and protections below are this framework's own design. [M1–M2]

| Marketing planning lens | Lifecycle mapping in this framework | Inclusive interpretation |
| --- | --- | --- |
| Plan | C00 Organisational planning, across every stage | Define the brand promise, customer goals, evidence, channels and responsibilities before campaigns or features. |
| Reach | C01 Awareness and first contact | People can encounter and understand the relevant promise through different formats and channels. |
| Act | C02 Exploration and evaluation | People can investigate relevance, consequences and alternatives without undue effort or pressure. |
| Convert | C03 Decision and commitment | The person makes an informed, voluntary choice; declining or deferring can be a successful outcome. |
| Engage | C04–C09 Setup, fulfilment, use, support, renewal and advocacy | The delivered experience remains valuable as circumstances change. Continued engagement is chosen. |
| Explicit extension | C10 Pause, leave, switch or close | A dignified departure is a customer outcome, not automatically a failure to be reversed. |

The lifecycle is not a mandatory sequence. A person can enter at support, skip account creation, return to research, use several channels, act through an authorised representative, or leave without purchasing. Emergency and essential services may begin with urgent help and complete administration later where feasible.

### Lifecycle flow

```mermaid
flowchart TD
  subgraph Choice["Discover and choose"]
    C01["C01 Awareness"] --> C02["C02 Explore and evaluate"]
    C02 --> C03["C03 Decide and commit"]
    C03 -->|"Reconsider"| C02
  end
  subgraph Experience["Receive and experience"]
    C04["C04 Setup and onboarding"] --> C05["C05 Receive and activate"]
    C05 --> C06["C06 Use and realise value"]
    C06 --> C07["C07 Support and recovery"]
    C07 -->|"Resolved"| C06
  end
  subgraph Relationship["Choose the future relationship"]
    C08["C08 Review and renew"] --> C09["C09 Share and advocate"]
    C08 --> C10["C10 Pause leave or switch"]
  end
  C03 --> C04
  C06 --> C08
  C08 -->|"Choose to continue"| C06
  C08 -->|"Reassess suitability"| C02
  C09 -->|"Voluntary recommendation"| C01
  C10 -->|"Customer chooses to return"| C02
  C03 -->|"Decline or defer"| C10
```

**Text equivalent:** awareness leads to exploration and an informed decision. A commitment can lead through setup, receipt and use. Support returns people to use when the issue is resolved. Periodic review can lead to continued use, renewed evaluation, voluntary advocacy or departure. Declining and later returning are legitimate choices. Support and departure remain available from every applicable stage; their connections are omitted from the diagram to keep it readable. C00 planning and the contextual review in section 6 apply throughout.

## 3 Brand experience as the organising promise

Double FW reframes POUR through four emotional outcomes: **feeling seen, capable, confident and safe**. The additional **feeling valued** outcome connects dignity, identity and satisfaction across all four. These are brand experience lenses, not replacements for technical definitions or a promise that every person will feel an identical emotion. [D2–D3]

| Brand outcome | Customer question | Observable delivery evidence |
| --- | --- | --- |
| Seen | Is the meaning of this experience intended for me too? | Campaign meaning, humour, identity, options and important distinctions survive changes of sensory channel, format and language. Representation is respectful rather than tokenistic. |
| Capable | Can I act in the way that works for me? | People can explore, decide, operate, correct, seek help and leave using supported choices without avoidable dependence. |
| Confident | Do I understand where I am and what will happen? | Costs, consequences, status, next steps and recovery are understandable. Choices remain reviewable and errors do not create shame. |
| Safe | Can I rely on this relationship when something changes? | Privacy, dependable operation, appropriate safeguards, accessible recovery and continuity of support are maintained across channels and changing needs. |
| Valued | Are my time, choices and dignity respected? | Customers receive comparable value and care, can decline personalisation and marketing, and can report problems without losing access or being treated as troublesome. |

Translate each campaign promise into delivery evidence. For example, “control your account your way” requires meaningful control over communication, access settings, help, renewal and exit. A visually accessible advertisement whose nonvisual version loses its meaning has not preserved the intended brand experience.

Do not use a single brand score to cancel a severe access problem. Ask people how the experience felt and examine the behaviour that produced that judgement.

### Applying functional and emotional outcomes to shopping

The five emotional perspectives in this section work alongside **Perceivable, Operable, Understandable and Robust** and Double FW's proposed overarching **Satisfactory** experience outcome. They are questions for customers, not feelings that can be assumed or a fifth WCAG principle. A positive rating cannot erase an accessibility failure or coercion.

Use [Inclusive shopping and Fair Trade guidance](Inclusive_Shopping_and_Fair_Trade_Guidance.md) to connect C00–C10 intentions, brand experience, detailed retail patterns and evidence; use the [interaction matrix](Shopping_Interaction_and_Evidence_Matrix.md) for Annex I functional perspectives, supported modes and checks. Explore [worked shopping journeys](Shopping_Journey_Examples.md) and use [agentic shopping](Agentic_Shopping_and_Delegation.md) when a system interprets goals or acts for someone. For investigation of emotional experience and comparable outcomes, use [shopping outcomes and evidence](Shopping_Outcome_and_Experience_Evidence.md); for in-person, supplier and channel transitions, use [cross-channel shopping](Cross_Channel_and_Physical_Shopping.md) and the [handoff record](Shopping_Service_Handoff_Record.md). These are draft applications for validation; they do not replace the canonical lifecycle or establish legal conformity.

## 4 Lifecycle mapping

### C00 Organisational planning and continuous learning

**Customer outcome:** the organisation has designed a complete, coherent experience before asking people to participate.

The lifecycle owner establishes the intended customer goals, full distribution chain, brand promises, essential information, likely contexts and foreseeable harms. Marketing, product, service operations, research and data teams agree ownership and review triggers. Include people who cannot reach the current service, not only existing customers.

Create a journey map, service blueprint and evidence plan. The blueprint records customer activity, visible staff and system responses, backstage processes, suppliers and channel handoffs. Treat an outsourced failure as part of the customer journey. Plan research and co-design with disabled people from discovery, and validate realistic tasks throughout development.

### C01 Awareness and first contact

**Customer outcome:** I can discover what is offered, understand its relevance and decide whether to investigate.

Map paid, owned and earned communications: advertising, search, social media, affiliates, influencers, email, SMS, print, packaging, events, shops and recommendations. Preserve the campaign's meaning, tone, essential qualifications and call to action across formats. Use recognisable wording between advertisements and destination pages.

Check whether exclusions occur before analytics begin: unreadable posters, unexplained QR codes, inaccessible advertisements or claims contradicted by the landing journey. Provide useful alternatives to scanning, watching or listening. Avoid urgency, imagery or personalisation that exploits distress or reduced opportunity to reflect.

### C02 Exploration and evaluation

**Customer outcome:** I can compare relevant options, understand limitations and decide whether the offer suits my circumstances.

Map search, comparison, reviews, demonstrations, consultations, price information, availability and product suitability. Explain specialist terms in context without deleting information needed for informed decisions. Provide layered detail, examples, consistent units and accessible summaries alongside full terms.

Consider the cost of uncertainty: can someone discover whether delivery, packaging, setup, support and cancellation will work before committing? A customer should not need to buy the product to discover its access limitations. Show uncertainty honestly and provide a human route when a decision cannot be resolved from available information.

### C03 Decision and commitment

**Customer outcome:** I understand what I am choosing, can review consequences and can accept, refuse or defer without manipulation.

Map quotations, booking, applications, checkout, consent, contracts and payment. Distinguish necessary information from optional disclosure and marketing permission. Keep price, renewal, restrictions and cancellation terms understandable at the decision point.

Provide review, correction and an explicit confirmation of material commitments. For consequential decisions, offer proportionate reflection and support; do not add blanket delays to urgent help. Evaluate unwanted acceptance and comprehension as well as conversion. A decision not to purchase an unsuitable product is a positive customer outcome.

### C04 Setup and onboarding

**Customer outcome:** I can begin successfully, with the settings, information and assistance I choose.

Map account creation where needed, identity checks, instructions, preference selection, orientation and first meaningful action. Support recognition and continuity rather than requiring people to remember details across messages or channels. Explain why information is needed and how to change preferences later.

Offer useful defaults and discoverable alternatives without requiring a disability profile or a special mode to make the basic service usable. Customer-controlled preferences may persist with an appropriate basis; current readiness should not be frozen into a permanent label.

### C05 Receipt, fulfilment and activation

**Customer outcome:** I receive the promised product or service and can make it usable in my actual environment.

Map deliveries, appointments, collection, installation, packaging, activation, travel and physical service access. Provide understandable status, arrival information, changes and alternatives. Examine whether packaging, connectors, authentication, queues or venue arrangements undo a successful purchase journey.

Confirm delivery and activation separately. A delivered box or completed appointment booking does not demonstrate access to the underlying value. Include recovery when a supplier, device, delivery route or appointment arrangement fails.

### C06 Use and value over time

**Customer outcome:** I can obtain the intended benefit with reasonable effort, control and relevant enjoyment as my situation changes.

Map recurring tasks, content consumption, notifications, maintenance, updates, payments and interactions with other people. Include novice and expert use, interrupted tasks, low-energy sessions and changes of access method. Explain updates and preserve learned behaviour where possible.

Assess whether the product itself, its consumption or the service situation changes the demands of later tasks. Examples include an emergency context, complex professional tools, high-stakes decisions, or use after consuming alcohol or other substances. Respond through clearer controls, recoverability and appropriate human support rather than moral judgement or unverified inference about the person.

### C07 Support, complaint and recovery

**Customer outcome:** I can get an effective resolution through an appropriate channel without unnecessary repetition, disclosure or humiliation.

Map help content, phone, text, chat, in-person service, complaints, returns, refunds and escalation. Preserve essential context across handoffs with permission and access controls. Allow a person to correct a support record and distinguish assistance they chose from assistance required by a barrier.

Use plain explanations, realistic timescales and visible next steps. Provide a route beyond failed automation. In sensitive circumstances, minimise retelling and offer an appropriately trained person. Do not count deflected contact, a closed ticket or silence as proof that the issue was resolved.

### C08 Review, renewal and retention

**Customer outcome:** I can assess whether the relationship still works for me and choose to continue, adapt, pause or leave.

Map renewals, usage reviews, changed terms, pricing, product changes, inactivity, ageing and changes of circumstance. Check whether the same value remains accessible rather than equating tenure with suitability. Explain alternatives without withholding the current service or making an upsell the only route to access.

Distinguish satisfied retention, chosen low engagement, unresolved dependence and trapped retention. Do not target customers when they appear tired, distressed or less able to compare options. Renewal communications should support deliberation at a suitable time chosen by the customer.

### C09 Reviews, advocacy and community

**Customer outcome:** I can share my experience, participate or recommend the service freely, including expressing dissatisfaction.

Map review invitations, surveys, referrals, loyalty communities and public case studies. Invite a balanced sample that includes failures and departures. Offer private feedback and non-participation. Do not require public disability or trauma disclosure to explain a poor experience.

Measure whether customers felt heard and whether feedback changed the service. Advocacy is optional; lack of a recommendation is not evidence of exclusion or dissatisfaction. Explain incentives and avoid selective solicitation that makes the public brand story more positive than the underlying evidence.

### C10 Pause, leave, switch or close

**Customer outcome:** I can stop or change the relationship, retrieve relevant information and settle obligations with dignity.

Map cancellation, switching, refunds, data preferences, account closure, bereavement and authorised representation. Make consequences, remaining obligations and available choices clear. Prevent repeated retention pitches after an unambiguous decision to leave.

Preserve essential continuity during a transition and explain what cannot be reversed. Offer feedback without making it compulsory. Re-entry should be customer initiated or based on a valid communication preference, not automatic win-back campaigns following sensitive events.

### Customer email throughout the lifecycle

When email is used, apply [Double FW's email accessibility guidance](https://github.com/Double-FW/Accessible-Email-Design/blob/main/Email_Accessibility.md) to the whole message and the linked customer journey. The lifecycle owner should plan and verify:

| Stage | Examples of email to consider |
| --- | --- |
| C01–C02 awareness and evaluation | Offers, newsletters, product information and qualifications. |
| C03 decision and commitment | Purchase or booking confirmation, payment status and receipts. |
| C04 onboarding and account access | Sign-in confirmation, verification, one-time codes, password reset and account recovery. |
| C05–C06 receipt and use | Delivery or collection, activation, updates and important service information. |
| C07 support and recovery | Complaints, case updates, returns, refunds and support handoffs. |
| C08–C10 renewal, advocacy and exit | Renewal and changed terms, voluntary feedback, cancellation and closure confirmation. |

Make the purpose, essential information, relevant deadlines, costs and next action usable in the delivered HTML and any supplied plain-text version. Respect chosen communication preferences and privacy; do not use personal or disability information unnecessarily. Test actual messages in supported clients and assistive technology and test their destinations, expiry and recovery separately. A draft, sent message, delivered message and resolved customer outcome are distinct evidence. Where email is unusable, offer an appropriate supported alternative rather than assuming it is available.

### Shared lifecycle evidence map

| Stage | Typical accountable role | Evidence beyond business activity |
| --- | --- | --- |
| C00 Plan | Customer lifecycle owner | Journey coverage, missing perspectives, owned handoffs and research participation. |
| C01 Awareness | Marketing lead | Comprehension and brand meaning across formats; exclusions before landing. |
| C02 Evaluate | Proposition or product lead | Accurate comparisons, understanding of limits and decision confidence. |
| C03 Commit | Transaction or service owner | Informed choice, unwanted acceptance, correction and ability to decline. |
| C04 Onboard | Onboarding lead | First useful outcome, effort, preference control and successful recovery. |
| C05 Receive | Operations lead | Usable receipt and activation, not delivery status alone. |
| C06 Use | Product or service owner | Sustained value, independent action, chosen assistance and reasonable effort. |
| C07 Recover | Support lead | Confirmed resolution, repeated contact, retelling burden and trust recovery. |
| C08 Renew | Retention lead | Current suitability, voluntary continuation and reasons for staying. |
| C09 Advocate | Community or insight lead | Voluntary participation, representative feedback and response to criticism. |
| C10 Leave | Account or service owner | Successful exit, clarity, settlement and continuity where needed. |

These roles are starting points. Assign one named accountable owner per stage locally, supported by research, content, design, engineering, privacy, procurement and relevant specialist teams.

## 5 Cognitive design at every stage

Apply the ten principles from Double FW's **Cognitive Design Principles** throughout the lifecycle. The applications below are design proposals to test, not claims that one interface works for every neurotype. Necessary specialist complexity may remain; avoidable cognitive effort should not. [D4–D5]

| Principle | Lifecycle application and evaluation question |
| --- | --- |
| Standard Elements | Keep common actions familiar across campaign, service and support. Does a familiar label retain its function after a handoff? |
| Affordances and Signifiers | Make the available action and its consequence recognisable in visual and nonvisual forms. Can someone predict what a control will do? |
| Simplicity | Remove unnecessary demands; layer information while preserving important distinctions. Can the person find what matters without losing required detail? |
| Clear Communication | Make information noticeable, distinguishable and interpretable. Can someone explain a material choice in their own words? |
| Redundancies | Offer complementary ways to receive information and act. Do alternatives reduce exclusion without forcing repeated consumption? |
| Patterns | Group information and controls around customer purposes. Does the organisation's internal structure create unnecessary learning? |
| Recognition Rather than Recall | Keep context, choices and progress retrievable. Can someone resume after interruption without remembering earlier codes or instructions? |
| Variable Stimuli and the Pop-Out Effect | Make a meaningful change or warning distinguishable without alarm fatigue or sensory overload. Can people control motion and interruption? |
| Feedback and Notification | Confirm actions, status and next steps promptly in appropriate modes. Can someone tell what happened without repeated submission? |
| User Control and Choice | Support appropriate input, output, pacing, help and recovery choices. Can someone change approach without losing work or value? |

Provide modes according to need and preference rather than simultaneously forcing every notification through sound, vibration and visuals. A salient warning must not become an attention-capture or sales-pressure technique. Clarity includes honesty about limitations, not simply shorter wording.

## 6 Capability, capacity and context over time

**Capability** means the person's functional abilities, knowledge, skills and available tools for this task. **Available capacity** means the attention, energy, time, working-memory bandwidth and other resources available now. The latter is an operational design term here, not a legal or clinical determination of decision-making capacity.

Use the following relationship as a review lens, not a numerical diagnostic score:

> A barrier can arise when task demands and service conditions exceed the person's available resources or conflict with their chosen access approach.

Reduce unnecessary demands, improve the environment and supply alternatives before concluding that the customer needs to change. Identify missing evidence when it is unclear whether a difficulty arose from the interface, service, product, environment or a combination.

| Context or change | Foreseeable mismatch | Design response to evaluate |
| --- | --- | --- |
| Time of day, shift work or fatigue | A task requiring sustained attention is offered only within narrow operating hours. | Save and resume, accessible asynchronous routes, customer-selected contact times and reliable access to urgent support. |
| Pain, fluctuating energy or temporary injury | Fine movement, long forms or repeated authentication become disproportionately demanding. | Alternative controls, shorter sessions, preserved work and proportionate authentication recovery. |
| Ageing over years | Previously workable text, sound, reach or learned patterns cease to work well. | Easy access to settings, compatible tools, stable patterns, broader communication options and support for transitions. |
| Noise, glare, crowds or movement | The default sensory channel or control cannot be used effectively. | Complementary text, speech and tactile routes, controllable presentation and safe resumption. |
| Shared device, coercive household or lack of privacy | Helpful messages, sound or stored preferences expose sensitive information. | Customer-controlled destinations, message previews and storage, with clear explanations of privacy limits. |
| Low connectivity, older hardware or limited resources | Rich media, updates or repeated travel prevent effective participation. | Lightweight routes, recoverable transactions, realistic alternatives and transparent costs. |
| Language complexity or unfamiliar domain | Material consequences are technically present but poorly understood. | Definitions, examples, comparison support and layered explanations without removing necessary precision. |
| Emergency or acute distress | Ordinary navigation, identity checks or promotional content delays help. | Direct access to appropriate help, minimal essential questions and approved specialist escalation; separate later administration. |
| Life-changing or emotionally charged decisions | Pressure and uncertainty undermine reflection or understanding. | Calm explanations, review and correction, optional independent support and time to reflect when safe. |
| Alcohol, prescription or recreational drug use | In some circumstances attention, perception or judgement may differ from the design's assumptions. | Clear status and consequences, reduced accidental commitments, recovery and proportionate support under an approved service policy. Do not infer an individual's condition or substance use. |
| Chosen preferences or activities | Muting sound, using one hand, travelling or declining personalisation conflicts with a default route. | Preserve alternatives and explain unavoidable constraints; do not blame the person for exercising a choice. |

### Continuous adaptation flow

```mermaid
flowchart TD
  A["Enter or resume any stage"] --> B["Understand task and available choices"]
  B --> C{"Immediate safety concern?"}
  C -->|"Yes"| D["Approved urgent support route"]
  C -->|"No"| E["Offer suitable format pace channel and help"]
  E --> F{"Outcome achieved on acceptable terms?"}
  F -->|"Yes"| G["Confirm outcome and optional feedback"]
  F -->|"No or uncertain"| H["Preserve work and investigate barrier"]
  H --> I["Agree alternative or human support"]
  I --> E
  G --> J["Review on relevant change or customer request"]
  J --> B
  D --> K["Continue through relevant service protocol"]
```

**Text equivalent:** at entry or resumption, establish the task and choices. Route immediate safety concerns through the approved urgent pathway. Otherwise offer suitable ways to proceed. Confirm whether the desired outcome was achieved on acceptable terms. If not, preserve work, investigate the barrier and agree an alternative or human support. Review again after relevant changes or at the customer's request. Urgent care is never gated by a survey, profile or marketing step.

The default should work without disclosure. Ask short, relevant questions such as “Would another format or more time help?” rather than demanding a diagnosis. Review is triggered by a real change, explicit request or proportionate evaluation programme; it does not require continuous personal surveillance.

## 7 Recognising vulnerability and responding without labelling people

Identify **situations where the person may face greater risk of harm**, the service demand causing that risk and the support that would help. Do not treat disabled, older, traumatised or low-income customers as inherently incapable.

For planning, the FCA's financial-services framework offers four useful prompts: health, life events, resilience and capability. Their use here is a cross-sector design adaptation, not a claim that FCA duties apply to every service. [V1] Add product risks, environment, institutional power, social isolation and the customer's access to alternatives where relevant.

Use three routes to recognise support needs:

1. **Proactive design:** anticipate demanding circumstances without identifying individual customers, for example a bereavement or emergency journey.
2. **Voluntary disclosure:** enable people to describe a support need in the words and channel they choose.
3. **Interaction evidence:** repeated difficulty or a request for clarification can prompt an offer of help, not a diagnosis, fraud assumption or persistent vulnerability label.

Agree the response with the customer where possible. A support record should say “prefers written confirmation” or “requests time to review” rather than contain unnecessary medical or traumatic detail. Explain what will be recorded and who can access it. A person can decline optional assistance and still receive an accessible service.

Keep safeguarding and decision authority explicit. Where genuine safety or decision-making concerns require specialist assessment, use trained people and the applicable service protocol. An agent, marketing model or general UX team must not decide that someone lacks legal capacity, infer intoxication from typing, or impose blanket restrictions based on age or disability.

## 8 Trauma-informed design in relevant circumstances

Apply trauma-informed considerations where the journey may involve bereavement, abuse, serious illness, debt, injury, loss of housing, discrimination, complaints or other distressing experiences. The working principles of safety, trust, choice, collaboration, empowerment and cultural consideration provide a useful foundation. This is service design support, not trauma treatment. [T1]

The following are proposed lifecycle applications, to be evaluated with affected people and relevant specialists:

| Principle | Practical application |
| --- | --- |
| Safety | Avoid unnecessary exposure to distressing detail; provide clear exits and appropriate human help. |
| Trust | Explain what happens next, information use and the limits of confidentiality; keep commitments realistic. |
| Choice | Offer appropriate channel, pacing, accompaniment and pause options without making disclosure a condition of access. |
| Collaboration | Agree the immediate goal and how to proceed instead of forcing a preset narrative. |
| Empowerment | Preserve agency, correction and review; do not replace the person's decision simply because the situation is emotional. |
| Cultural consideration | Check language, representation and assumptions with the people affected; avoid one universal account of distress. |

Use “What would make this easier or safer for you?” rather than requests for a trauma history. Reduce retelling across authorised handoffs. Check that apparently helpful automatic messages do not expose sensitive circumstances to others.

Do not claim that a quick-exit control erases browsing history or guarantees privacy. Do not trigger bereavement, crisis or substance-related marketing from support data. Avoid probing emotional questions during urgent service delivery; offer optional follow-up later when appropriate.

## 9 Functional segmentation and changing needs

EAA Annex I Section VII provides a set of functional performance criteria. In this framework, they inform a **research coverage lens**, not a diagnosis scheme or a statutory satisfaction survey. The following references are paraphrased; use the official text for exact legal interpretation. [E1]

| Annex I Section VII reference | Functional coverage lens |
| --- | --- |
| a | Use without vision. |
| b | Use with limited vision. |
| c | Use without colour perception. |
| d | Use without hearing. |
| e | Use with limited hearing. |
| f | Use without vocal input. |
| g | Use with limited manipulation or strength. |
| h | Use with limited reach. |
| i | Avoidance of photosensitive seizure triggers. |
| j | Use with limited cognition. |
| k | Privacy when accessibility features are used. |

The research design derived from these criteria is this framework's methodological choice. Not every criterion is a participant segment: privacy and seizure-trigger avoidance can also be evaluated as properties of the design. Add language, confidence, temporary limitations, environment, time, service stakes and preferences as separate dimensions; do not rename them as additional legal criteria.

Use voluntary, overlapping needs and access approaches, with “prefer not to say” and “none of these describe my needs”. Someone may need captions in one setting and use audio in another. Do not equate a screen reader, caption choice, enlarged text or age band with a diagnosis. Participation or service quality must not depend on joining a segment.

Evaluate transitions as well as groups. For example, compare whether a person can change communication method, return after a long absence or use newly selected tools without losing independence. Cohort differences and within-person changes answer different questions and must remain distinct.

## 10 Ethical data management

Separate three data purposes and their permissions:

| Data purpose | Appropriate use | Boundary |
| --- | --- | --- |
| Service preferences and support | Deliver a requested format, contact time, channel or agreed support. | Use the minimum necessary information; allow review and correction. Do not turn a temporary need into an indefinite profile. |
| Consented research and evaluation | Understand patterns, barriers and outcomes, including longitudinal change. | Use accessible recruitment and withdrawal processes, restricted access and proportionate retention. Separate identifiers from analysis. |
| Marketing and commercial analytics | Evaluate campaigns and customer relationships within the approved purpose. | Do not transfer disability, trauma, substance-use or vulnerability information into targeting, bidding, pricing, lead scoring or sales-pressure systems. |

Functional needs can reveal sensitive information even when diagnoses are absent. Obtain privacy review for collection, linkage, retention and sharing. Consent to a survey is not blanket permission for other processing; establish the appropriate basis and safeguards for each purpose. An external analytics supplier does not automatically make collection anonymous or ethical. [D7]

Report aggregates with sample sizes, limitations and a disclosure-risk review. Avoid publishing small intersections that identify people. Pseudonymised records remain potentially identifying. Keep personal histories out of public repository examples, agent prompts and logs. If longitudinal linkage is justified, make its purpose, duration, controls and withdrawal arrangements explicit.

Agents can maintain de-identified evidence links and draft improvement proposals. They must not infer diagnoses, emotional states or substance use, produce vulnerability scores for exploitation, or expand permissions. Sensitive support, safeguarding and consequential decisions require the appropriate authorised people.

## 11 Measurement based on equivalence and satisfaction

### Define the comparison before collecting scores

Equivalence means comparable opportunity, meaning, choice, service value and reasonable effort, with dignity and appropriate safety. It does not require identical interfaces, identical elapsed time for every person or identical feelings. A chosen supported route can be a good outcome; a forced, slower or more expensive route must not be assumed equivalent.

For each task define the material outcomes, reference experience, acceptable limits and reasons for those limits. Agree them with affected customers and service owners, informed by consequences. Do not choose a margin after seeing results to make a disparity disappear. Any unavoidable constraint should be explained, its effects recorded and alternatives evaluated.

### Use a balanced evidence set

| Measure | Operational definition | What to examine by stage and segment |
| --- | --- | --- |
| Desired outcome achieved | Completed, accurate customer goal on acceptable terms, including a deliberate decision to decline. | Failures, unwanted commitments and success conditional on forced assistance. |
| Understanding | Customer can explain the relevant options and material consequences in their own words. | Differences between technical information availability and usable understanding. |
| Time and effort | Active work, waiting, retries and recovery, reported separately. | Excessive effort or repeated journeys; distinguish chosen pacing from system-imposed delay. |
| Assistance | Assistance chosen, requested, unavailable or forced by a barrier. | Whether support preserved agency or merely concealed an inaccessible route. |
| Customer satisfaction | Example local CSAT: favourable responses, defined in advance, divided by valid responses, multiplied by 100. Report scale, question and sample. | Distributions and dissatisfied minorities, not only the mean or top-box percentage. |
| Customer effort | A consistently worded rating of how easy or difficult the relevant task felt. | Rating direction, context and reasons; do not compare incompatible scales. |
| Brand experience | Separate questions about being seen, capable, confident, safe and valued. | Which promise failed and the specific interaction behind the judgement. |
| Trust and recovery | Reported confidence after an issue plus confirmation of actual resolution. | A closed ticket or low complaint count does not establish trust. |
| Retention and suitability | Continuing customers among an explicitly eligible cohort over a defined period, with reasons and current value evidence. | Chosen loyalty, inactivity, dependency and inability to leave. |
| Departure quality | Successful intended cancellation or switching, time, clarity and subsequent unwanted contact. | Whether exit was as usable and respectful as entry. |

Define scale direction and wording consistently. For optional NPS, report promoters minus detractors using the chosen standard question and categories; use it as a relationship signal, not proof of inclusive experience. Conversion, reach, churn and lifetime value remain useful business measures, but they cannot override exclusion, unwanted choices or harm.

### Example research questions

- What were you trying to achieve, and did you achieve it on terms you were comfortable with?
- How easy or difficult was it to do this in your situation today?
- Did you understand your choices and what would happen next?
- Could you use the format, channel, tools or support you preferred?
- Did you feel seen, capable, confident, safe and valued? Ask separately, allow uncertainty and invite explanation.
- Was anything harder because your needs, energy, situation or preferences had changed?
- Was help a choice or necessary because something prevented you from continuing?
- What would improve the experience? Allow a person to decline follow-up.

Use accessible invitations and response modes. Include abandoners, people refused service, people who did not buy, non-digital customers, people who left and people who cannot reach the survey. Do not survey only successful transactions or make a survey a condition of help.

### Analyse without hiding exclusion

Report task, stage, access approach, relevant context, release and time period with sample size, missingness and uncertainty. Compare within appropriate contexts; investigate alternative explanations rather than declaring causation from a satisfaction gap. Small samples can reveal serious reproducible barriers even when population estimates are uncertain.

Do not interpret a non-significant difference as equivalence. A low mean for one group must not be excused by a good overall score. A high satisfaction score cannot erase an observed lack of informed choice or access. A favourable trend may reflect dissatisfied customers leaving; investigate attrition and response bias.

The satisfaction measures proposed here are starting questions, not a newly validated psychometric scale. Pilot wording and interpretation with relevant customers before comparing groups or claiming change.

## 12 Longitudinal review and ageing

An accessible acquisition journey can become disabling years later. Review the relationship at three timescales:

| Timescale | Review focus | Evidence method |
| --- | --- | --- |
| Within a session or day | Interruption, fatigue, pain, shifting environment or changed contact preference. | Optional task-context questions, usability sessions at participant-selected times and resumption checks. |
| Across events and releases | New device or access tool, product update, changed terms, complaint, life event or service disruption. | Triggered journey reviews, regression evaluation, customer-initiated preference updates and follow-up. |
| Across months and years | Changing sensory, motor, cognitive, language or support needs; changing product suitability. | Voluntary panels, repeated cross-sectional studies and periodic service reviews. Distinguish ageing from product change and cohort effects. |

Make settings and support easy to rediscover without an account-age threshold or medical proof. Test transitions from familiar to new versions, loss of a preferred channel, longer absences and the introduction of new authentication. Avoid treating older customers as one homogeneous group or assuming inevitable individual decline.

Double FW's age-related planning document contains indicative estimates and explicitly describes interpolation and limitations. This framework does not reuse those figures as measured forecasts. If demographic modelling is required, verify the underlying population sources for the specific market and date. [D8]

A practical initial operating rhythm is to examine serious barriers as they arise, review segmented journey evidence monthly where volumes support it, and review the full lifecycle at a frequency justified by service change and risk. These are configurable starting practices, not universal research intervals. Use purposeful sampling rather than repeated unsolicited questionnaires.

## 13 Worked applications

These are illustrative design scenarios, not observed findings or claims about particular organisations.

| Scenario | Lifecycle risk | Proposed response and evidence |
| --- | --- | --- |
| A long-term customer now struggles with voice-only support | C06–C08: a relationship that once worked now creates dependence. | Offer equivalent written or other suitable support without punitive delay. Evaluate resolution, autonomy and satisfaction, not merely channel uptake. |
| A shift worker reviews a renewal after an exhausting day | C02, C03, C08: a time-limited sales window conflicts with available attention. | Provide persistent comparison, saved decisions and customer-selected follow-up. Assess understanding and voluntary renewal; do not infer tiredness or select a pressure window from telemetry. |
| A bereaved customer closes a service | C07, C10: repeated explanations and retention scripts add distress. | Provide a clear route, minimum necessary information and an agreed handoff. Evaluate retelling, completion and control; request optional feedback later. |
| Someone seeks emergency assistance in noise and distress | Direct entry to C07: a marketing or account-creation journey delays the actual goal. | Route to approved urgent help through supported communication modes. Evaluate time to effective help and communication continuity. Defer non-essential feedback. |
| A customer has used alcohol or a substance and makes an unintended purchase | C03, C06: ordinary presentation may not prevent accidental commitment in the foreseeable context. | Use clear review, non-pressured choices and an appropriate correction/support route. Follow approved product-specific safeguards; do not diagnose intoxication or optimise sales around suspected impairment. |
| A person faces a life-changing financial or treatment choice | C02–C03: emotional stakes and specialist language may overwhelm the decision process. | Use layered explanations, voluntary support and appropriate specialist advice routes. Evaluate comprehension and control; a general lifecycle agent does not make the decision or assess legal capacity. |
| A customer deliberately avoids audio and personalisation | C01–C06: the preferred route loses campaign meaning or essential information. | Preserve meaning and useful service without forcing sound or profiling. Compare understanding and outcome quality; the customer's choice is not a defect. |
| A professional service requires genuinely complex work | C02, C04, C06: indiscriminate simplification removes essential expert functionality. | Support progressive learning, stable expert controls and recoverable work. Compare appropriate novice and expert tasks rather than promising that every task becomes simple. |

## 14 Delivery record and management flow

Maintain a connected record from promise to verified experience:

> Brand promise → customer goal → lifecycle stage and context → design response → evidence → barrier or unmet preference → accountable action → retest → longitudinal review.

Use the canonical Inclusive Digital Service Outcome Dataset to retain existing outcome references. Useful relationships include understanding (IDSO-05), task accuracy (IDSO-09), effort (IDSO-10), recovery (IDSO-11), autonomy (IDSO-12), privacy (IDSO-13), equivalent outcome (IDSO-14), continuity (IDSO-15), confidence (IDSO-16), dignity (IDSO-17) and satisfaction (IDSO-18). These are traceability aids; a mapping does not establish that an outcome has been achieved. [D6]

### Reusable journey record

```yaml
schema_version: "1.0.0"
journey_id: "LOCAL-JOURNEY-001"
stage_ids: ["C02", "C03", "C08"]
customer_goal: "Understand renewal options and make a voluntary decision"
brand_promise: "Customer control and dependable support"
brand_outcomes: ["confident", "safe", "valued"]
source_outcome_ids: ["IDSO-05", "IDSO-12", "IDSO-14", "IDSO-18"]
context_questions:
  - "Can the person pause and resume?"
  - "Are the terms understandable through the chosen access approach?"
functional_coverage: ["EAA-Annex-I-VII-a", "EAA-Annex-I-VII-j"]
functional_coverage_status: "Research lenses rather than legal conclusions"
preferences_considered: ["written comparison", "more time", "human support"]
service_constraints: []
design_response: "Persistent comparison, review step and suitable support"
evidence_status: "not_assessed"
evidence_references: []
limitations: ["No participant results recorded in this illustrative template"]
accountable_owner: null
next_action: "Assign an owner and agree the evaluation protocol"
review_trigger: "Material terms change or an unresolved barrier is reported"
participant_data: "Excluded from this public record"
```

For a real record, add relevant channel, product version, environments, method, sample and exclusions, observed results, uncertainty, alternative explanations, decision, action owner and retest. Record residual disadvantage explicitly. Do not fill missing evidence with generated participant accounts.

The lifecycle owner reviews cross-stage failures with the relevant teams. A product owner cannot close a delivery barrier merely because the website works; marketing cannot close a broken promise by changing survey wording. Prioritise lost essential access, harmful or unwanted commitments and unsafe disclosure, alongside severity, reach, frequency and cumulative burden. Do not delay a necessary improvement until statistical significance is achieved.

## 15 Repository use and evaluation of this framework

This document can serve as the core of a proposed `Inclusive-Customer-Lifecycle` repository. Keep the lifecycle, cognitive principles, context review, measurement definitions and ethical rules connected. Supplement it with context-specific journey records and researched examples, rather than copying personal case histories into public files.

Before adopting it, run a complete journey through the model with customers and the teams who deliver it. Check whether the map reveals previously unowned handoffs, overlooked contexts and differences concealed by aggregate satisfaction. Test the flow for direct entry to urgent support and for an uncomplicated departure. Record changes to definitions, research instruments and source versions.

Success for the framework is demonstrated by improved customer outcomes after an identified change, with remaining differences and limitations visible. The existence of a lifecycle diagram, a large repository or a positive average score is not sufficient evidence.

## 16 Sources and provenance

Reviewed 1 November 2026. The lifecycle structure, applications, metrics, operating flows and examples are a new synthesis for this document. Source principles retain their original scope and limitations. No customer research or clinical evaluation was performed to create this edition.

### Double FW sources

- **D1 — Existing lifecycle foundation:** [Accessibility Across the E-Commerce Customer Lifecycle](https://github.com/Double-FW/Inclusive_and_Effective_Design/blob/main/E-Commerce%20Customer%20Lifecycle.md). Retrieved file SHA `b4a020c2afc6e05a3f993f2262ea56ceeae618e8`. Extended here beyond e-commerce and its nine-stage structure.
- **D2 — Brand reframing:** [The WCAG POUR principles reframed through emotional outcomes for branding systems](https://github.com/Double-FW/POUR-for-Branding-Systems-and-CX/blob/main/The%20WCAG%20POUR%20principles%20reframed%20through%20emotional%20outcomes%20for%20branding%20systems.md). File SHA `79181b0748799d134ef1aed79f2ff97c828d6a39`. Brand outcomes are retained; rhetorical claims about technical proof are not used as evidence that an experience is equivalent.
- **D3 — Nonvisual brand perspective:** [POUR Brand Experience Outcomes Nonvisual Perspective](https://github.com/Double-FW/Inclusive-Product-Design-Principles/blob/main/POUR_Brand_Experience_Outcomes_Nonvisual_Perspective.md). File SHA `428b0656dc51239098da97331389277f265b1992`. One first-person perspective, not representative research with all blind people.
- **D4 — Cognitive foundation:** [10 Cognitive Design Principles](https://github.com/Double-FW/Cognitive-UX-Design/blob/main/Cognitive%20Design%20Principles.md). File SHA `f7fc0c941eee8d28741b009db9d8082e07f092e1`. The ten principle names are preserved; their lifecycle applications are synthesis.
- **D5 — Form and decision journeys:** [Understanding Forms as Cognitive Journeys](https://github.com/Double-FW/Inclusive_and_Effective_Design/blob/main/Understanding%20Forms%20as%20Cognitive%20Journeys.md). File SHA `b5cb5a85d259c4640040943a2c1d3f82bee9549d`.
- **D6 — Canonical outcomes:** [Inclusive Digital Service Outcome Dataset](https://github.com/Double-FW/Inclusive_and_Effective_Design/blob/main/Inclusive_Digital_Service_Outcome_Dataset.md). File SHA `99515c2231ebf60ee6cde33b4a7b627c7be3e7fe`. Existing IDSO references are retained; this document does not redefine them.
- **D7 — Ethical information use:** [Ethical and Inclusive Use of Data Relating to Disabled People](https://github.com/Double-FW/Data_Ethics_and_Disability/blob/main/Ethical%20and%20Inclusive%20Use%20of%20Data%20Relating%20to%20Disabled%20People.md). File SHA `352bf43a2d34fe620be8c2852fe6d1f128df0be7`. Data separation and the particular lifecycle controls here are synthesis.
- **D8 — Ageing source and limitations:** [Age Related Inclusion Data](https://github.com/Double-FW/Inclusive_and_Effective_Design/blob/main/Age_Related_Inclusion_Data.md). File SHA `b67368d00401e7eff1eeb5e56ab324fbc50e8635`. Indicative estimates are not reproduced as verified statistics.

The SHAs above identify retrieved files, not repository commits. Check current versions before implementation and preserve source-level attribution and rights when publishing adaptations.

### External reference models

- **M1 — Marketing planning:** Dave Chaffey and Smart Insights, [The RACE Framework](https://www.smartinsights.com/digital-marketing-strategy/race-a-practical-framework-to-improve-your-digital-marketing/). Used for high-level marketing activity alignment, not for the proposed customer protections or measures.
- **M2 — Nonlinear decision journey:** David Court, Dave Elzinga, Susan Mulder and Ole Jørgen Vetvik, [The Consumer Decision Journey](https://www.mckinsey.com/capabilities/growth-marketing-and-sales/our-insights/the-consumer-decision-journey), 2009. Used for consideration, evaluation, purchase and post-purchase loops. The flow in this document is original synthesis rather than a reproduction of its diagram.
- **V1 — Vulnerability planning reference:** FCA, [FG21/1 Guidance for firms on the fair treatment of vulnerable customers](https://www.fca.org.uk/publication/finalised-guidance/fg21-1.pdf), particularly sections 2.4–2.6. Its four drivers are used as contextual prompts; financial-services rules are not asserted to apply across sectors.
- **T1 — Trauma-informed foundation:** Office for Health Improvement and Disparities, [Working definition of trauma-informed practice](https://www.gov.uk/government/publications/working-definition-of-trauma-informed-practice/working-definition-of-trauma-informed-practice), 2022. Cross-sector applications here require contextual evaluation; this is not a clinical intervention.
- **E1 — Functional coverage reference:** [Directive EU 2019/882](https://eur-lex.europa.eu/eli/dir/2019/882/oj), Annex I Section VII. Text checked against the [Official Journal copy hosted by the Luxembourg government](https://accessibilite-produits-services.public.lu/dam-assets/lgislation/celex-32019l0882-en-txt-1.pdf), printed pages L151/105–106. The research lens above is a separate methodological adaptation.

## 17 Version history

| Version | Date | Change |
| --- | --- | --- |
| 1.0.0 | 1 November 2026 | First customer lifecycle synthesis connecting marketing models, Double FW brand and cognitive principles, changing context, ethical data and equivalent experience. |
