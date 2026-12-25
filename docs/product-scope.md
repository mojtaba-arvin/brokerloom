# Product scope

## Product boundary

BrokerLoom is intended to support real-estate brokerage lead operations by bringing together listing, social, and messaging inquiries; understanding buyer/renter intent; organizing qualification context; comparing prospect needs with the brokerage's current property inventory; and coordinating follow-up.

The product focus is the brokerage workflow around leads. It is not a complete MLS, listing marketplace, or replacement for the brokerage's CRM and property records.

## Inquiry and capability areas

| Area | Intended purpose | Documentation status |
|---|---|---|
| Listing inquiries | Capture relevant buyer/renter inquiries associated with advertised properties. | Part of the stated product concept; source channels and permissions remain open. |
| Social inquiries | Include prospect inquiries originating from social channels. | Part of the stated product concept; supported platforms and capture conditions remain open. |
| Messaging inquiries | Organize relevant business inquiries from messaging channels. | Part of the stated product concept; platform coverage and authorization remain open. |
| Buyer/renter intent | Understand whether an inquiry concerns buying or renting. | Part of the stated product concept; language and quality criteria remain open. |
| Persian-language context | Consider Persian-language intent as an important product requirement. | Product context only; no language-support or accuracy claim is established. |
| Lead qualification | Organize prospect needs and information for agent assessment. | Intended capability; qualification criteria and thresholds remain open. |
| Property matching | Compare prospect needs with current brokerage property inventory. | Intended capability; attributes, ranking, availability, and review remain open. |
| Follow-up coordination | Help agents manage next steps and preserve account context. | Intended capability; automation boundaries remain open and customer contact stays human-controlled. |

## Product-level expectations

Future outputs should be:
- grounded in the inquiry information actually available;
- clear about direct statements versus interpreted intent;
- explicit when buyer/renter intent or prospect needs are uncertain;
- traceable to the original inquiry where appropriate;
- suitable for agent review and correction; and
- kept separate from customer contact or transaction actions until an authorized person approves them.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Human decision boundary

Responsible brokerage staff retain control over:
- lead assignment and ownership;
- confirmation of prospect identity and intent;
- property-match assessment and confirmation;
- customer contact and follow-up messages;
- negotiations, offers, and pricing; and
- transaction and deal decisions.

BrokerLoom is not documented as an autonomous brokerage agent.

## Existing record boundary

The brokerage's current CRM and property inventory remain the relevant operational records. BrokerLoom is not intended to replace them or claim to be a complete MLS or brokerage system of record.

The exact scope of any future CRM enrichment or inventory integration remains open.

## Non-goals and boundaries

- **Not a full MLS.** The product concept does not establish a comprehensive listing database or marketplace.
- **Not a CRM replacement.** It supports brokerage lead operations around existing CRM records.
- **Not autonomous customer contact.** Messaging and follow-up remain under agent control.
- **Not autonomous negotiation or offers.** Pricing, offers, and transactions require responsible human action.
- **Not a guaranteed property recommendation.** Matching results require confirmation against current property information and prospect needs.
- **Not an unrestricted inquiry collector.** Technical availability of an interaction does not establish permission to process it.
- **Not a proven deployed product.** This documentation does not establish implementation, customer adoption, production operation, or conversion outcomes.

## Scope still to be resolved

Initial brokerage type and target users; supported channel platforms; supported languages and Persian variants; buyer/renter intent definitions; qualification criteria; property-match inputs and review expectations; CRM and inventory boundaries; privacy, consent, access, retention, deletion, and tenant isolation; evaluation fixtures and measurable criteria; and compatibility/support expectations remain open.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe ingestion services, channel adapters, transcription or language models, entity-resolution components, data schemas, APIs, matching algorithms, databases, or deployment topology.
