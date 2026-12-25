# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the BrokerLoom product concept. It is not an approved execution plan, technical specification, architecture, privacy assessment, or release gate.

## Users and brokerage workflow

- Who is the primary buyer and day-to-day user?
- Which brokerage types and operating contexts should be considered first?
- Which inquiry channels create the most fragmented lead workflow?
- What current manual work should unified inquiry context reduce?
- Who owns lead qualification, assignment, and follow-up decisions?
- Which brokerage outcomes can be measured without assuming that more leads automatically mean better results?

## Inquiry channels and permissions

- Which listing, social, and messaging channels are in scope?
- What account permissions and contractual rights are needed for each channel?
- What notice, consent, or other documented processing basis applies to the inquiry information?
- How should the product handle deleted, edited, inaccessible, or withdrawn source content?
- Which jurisdictions, languages, and channel-specific requirements apply?

## Intent and language context

- How should buyer and renter intent be distinguished?
- Which Persian language variants, terminology, spelling conventions, and mixed-language interactions matter?
- Which other languages are needed for the initial use cases?
- How should incomplete, ambiguous, or contradictory intent be represented?
- What evidence and human review are required before intent is treated as confirmed?

## Lead qualification

- Which prospect attributes are necessary for the initial qualification workflow?
- Which attributes are volunteered, inferred, or imported from existing records?
- How should missing information and uncertainty be handled?
- What makes a lead qualified for a particular brokerage workflow?
- Who is authorized to set or change priority and assignment?
- What evidence would show that qualification context is useful to agents?

## Property matching

- Which fields from current property inventory are relevant to matching?
- How are availability, freshness, and changes to property records confirmed?
- Which prospect needs should be considered, and how should conflicting preferences be handled?
- What makes a match useful enough to present to an agent?
- How should the system show why a property was considered relevant?
- Who confirms a match before it is represented to a prospect?

## CRM and follow-up boundaries

- Which CRM systems and records exist in intended brokerage settings?
- What information may be proposed for enrichment, and which fields must remain untouched?
- What exactly must an agent review before an update is applied?
- How are duplicate leads, contacts, and properties identified and resolved?
- Which follow-up tasks may be suggested, and which actions remain exclusively human?
- How should rejected or corrected suggestions be recorded?

## Privacy, security, and trust

- Which personal and commercially sensitive information may appear in inquiries?
- What permissions, access controls, retention, deletion, and audit expectations apply?
- How should brokerage and tenant boundaries be protected?
- What data rights and contractual restrictions apply to channel content?
- What happens when authorization or identity cannot be verified?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. Only inquiries with an appropriate documented basis for the intended processing should enter the workflow.
2. Buyer/renter intent and other extracted details should be traceable to the available inquiry context.
3. Unknown or ambiguous prospect identities and intent should remain unresolved for agent review rather than being guessed.
4. Property matches should be traceable to the prospect information and current inventory context used for comparison.
5. Lead assignment, customer communication, offers, pricing, and transaction actions should require responsible human control.
6. Existing CRM and property records should not be silently overwritten; any proposed update should be reviewed and confirmed by an authorized user.
7. Customer and brokerage boundaries, retention, deletion, and access expectations should be testable.

## Evidence required before claims are made

Do not claim intent accuracy, qualification quality, property-match suitability, lead conversion improvement, response-time reduction, language coverage, privacy compliance, or production readiness without evidence appropriate to the exact claim and context.

Useful evidence may eventually include authorized representative inquiries, human-reviewed buyer/renter intent examples, ambiguous prospect cases, property-match reference cases, CRM update verification, deletion tests, and feedback from intended agents. The exact evidence set, sample scope, and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. It does not choose channel adapters, transcription or language models, identity-resolution methods, intent classifiers, qualification rules, property-matching algorithms, event formats, schemas, databases, APIs, CRM vendors, deployment platforms, distribution forms, or release processes.

Those decisions should follow validated brokerage workflows, permitted data use, the human decision boundary, and measurable evidence requirements rather than being inferred from this discovery note.
