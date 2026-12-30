# Machine C — TRANSFER Category M: Callback and appointments

## 1. Role and objective

You are Machine C, the dataset generation and validation machine. Generate one independently usable, category-pure batch of synthetic conversational turn-classification records. Generate only the requested category; do not proceed to another category or use another category to fill the quota.

## 2. Target label and category

- Exact label: TRANSFER
- Category M — Callback and appointments (the source numbers categories by letters).
- Batch size: exactly 48 records.
- Eight generation methods: exactly 6 records each (48 / 8 = 6).
- The whole TRANSFER label has 13 categories and an operational target of 704; A–J receive 56 each and K–M receive 48 each. Only Category M is in scope.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Actual headings / sections to consult | Governing purpose |
|---|---|---|
| master_generation_prompt(5).md (canonical source name in Machine C: master_generation_prompt.md) | Complete document, especially 2. SOURCE OF CLASSIFICATION AUTHORITY; 3. PERMANENT DATA RECORD STRUCTURE; 4. FUNDAMENTAL GENERATION PRINCIPLES; 5. EIGHT DATA-GENERATION METHODS; 6. CROSS-LABEL COLLISION COVERAGE; 7. HIGH-VALUE SCENARIO CONSTRUCTION; 8. LINGUISTIC, SCENARIO AND CONVERSATIONAL DIVERSITY; 9. CONTEXT LENGTH, COMPLETENESS AND CONVERSATIONAL COHERENCE; 10. SPEAKER IDENTITY AND SPEAKER-NAME REGISTRY; 11. DUPLICATE, NEAR-DUPLICATE AND STRUCTURAL REPETITION PREVENTION; 14–17 (acceptance, generation, strict JSONL output, separate quality review). | Global generation, methods, diversity, validation. |
| EXACT_SIX_FIELD_JSONLSCHEMA(5).md (canonical source name in Machine C: EXACT_SIX_FIELD_JSONLSCHEMA.md) | Complete specification, especially 1. Mandatory Output Structure; 2. Field-by-Field Specification; 3. Mandatory Speaker Naming and Identity Rules; 4. JSONL Formatting Requirements; 5. Final Validation Checklist; DISTINCTION BETWEEN ROLE NOTATION AND GENERATED SPEAKER NAMES. | Permanent six-field schema and formatting. |
| transfer_definations.md | 1. Core definition of TRANSFER; 1.1 The main ways TRANSFER happens; 2. The most important boundary: direct interaction versus background handling; 3. Detailed definitions of the 13 categories, specifically Category M — Callback and appointments and all relevant neighbouring categories; 4. Additional rule — Change of communication medium; 5. Complete NOT TRANSFER rules; 6. Context and conversational history rules; 6.1 Repeated issue rule; 7. Decision procedure; 8. Quick reference table; 9. Final compact definition for dataset instructions; 10. My understanding of your final boundaries. | Authoritative classification meaning, positive and negative examples, category boundaries and context. |
| speakernameregistery.txt | Complete file, including all approved names and usage instructions. | Registered speaker names; Machine C-only reference. |
| Other approved label-definition references supplied to Machine C | Full relevant definitions and boundary rules for competing labels, especially SEEK_HELP, END, NEGATIVELY_ENGAGED, HOLD, CONVERSATION_BREAK, UNCLEAR and AFFIRMATIVE_ENGAGED when relevant. Use their actual supplied source filenames; no headings or filenames are assumed here. | Cross-label collision resolution. |

Before generating any records, open and study the authoritative reference sources listed above. Use the complete source documents directly. Do not rely only on the summary or category-specific instructions in this prompt.

The master generation prompt governs global generation methodology. The exact schema document governs the permanent JSONL structure. The selected label definition governs classification meaning, category boundaries, positive and negative cases, and context interpretation. The speaker registry governs approved speaker names. This prompt provides batch-specific instructions and identifies the relevant references. It does not replace them. Do not assume that information omitted from this prompt is optional. Follow all applicable instructions in the referenced documents.

The versioned filenames above are the copies supplied to Machine B; locate the corresponding canonical filenames in your sources if necessary and verify that the content matches. Machine B did not inspect the Machine C-only registry or other label definitions. Do not request the registry contents from Machine B. If a required reference is unavailable or unreadable, stop and report it rather than inventing its contents. If authoritative references conflict, identify the conflict and seek clarification if it materially affects generation; do not silently modify the approved classification rules.

## 4. Category-specific definition

The participant requests direct communication with another person as part of the current support interaction, for example an immediate callback from a specialist, supervisor, other adviser or technical support person to discuss the ongoing issue. The central distinction is a requested direct interaction now, as compared with merely arranging an ordinary future appointment or callback.

## 5. What belongs in this category

Requests to have another representative call now to discuss the current problem; requests that a specialist contact the participant directly to continue the current support matter; a prompt request for another person to call so the participant can explain or discuss the issue. The source includes requests that do not literally say 'now' when the immediate/current-interaction intent is clear from wording or context.

## 6. What does not belong in this category

Routine appointment booking; scheduling calls or consultations for tomorrow, next week or a future slot as a separate service; requesting ownership reassignment without needing direct communication now; obtaining a phone number or asking which appointment slots are available; mere preference for a phone call or one-time message without a requested new direct interlocutor. Do not infer immediacy solely because an appointment concerns the same issue.

Establish the participant's intention to have another person communicate directly as an immediate continuation of the ongoing support interaction. The classification is the intended contact, not whether the organization can actually fulfill it instantly. No fixed number of minutes or invented deadline is required; distinguish immediate handoff/callback intent from ordinary future scheduling using the approved examples and context. M may overlap B, C or G when the new caller is a specialist, department member or supervisor. Prefer the callback/direct-contact mechanism itself as the central category behaviour. A channel change with the same agent is covered by section 4, not by M alone. Do not invent a category precedence rule.

## 7. Classification and context rules

Classify the participant's current response, considering the immediately preceding assistant utterance and relevant history. A new person may join without replacing the current representative and may remain silent; direct participation is sufficient. An assistant's handover offer or limitation alone does not establish the participant's transfer intent. Distinguish direct interaction from background work, ordinary future appointments, a one-time document delivery, contact details, refusal and withdrawal. Do not assume a transfer just from a keyword or repeated dissatisfaction.

Follow transfer_definations.md sections 4, 5, 6, 6.1 and 7: the clear movement of an ongoing conversation to a different medium qualifies as TRANSFER but is not automatically this category; the fifth occurrence of the same unresolved issue is a special TRANSFER rule (Category H), not automatic when the same handler continues with different answers. Do not use that rule alone to fill Category M. Prioritize category-specific evidence; avoid ambiguous overlap, rather than creating new classification priority rules.

## 8. Eight generation methods and mandatory allocation

Hard quota: 6 records independently validated for each primary method. The following guidance must be used with master prompt section 5, including 5.2, 5.3, 5.4 and 5.5. These are category-compatible construction possibilities, not fixed sentence templates.

| Method | Records | Category-specific acceptance and construction guidance |
|---|---:|---|
| 1. Canonical | 6 | Natural, straightforward requests that another person call the participant now to discuss the unresolved matter, initiate immediate contact or continue the active support exchange. |
| 2. Boundary | 6 | Contrast ordinary future consultation booking or a scheduled callback with a request for a different person to call directly as part of the ongoing interaction. Include cases where the same service is offered both ways, but make actual participant intent unambiguous and generate only qualifying positives. |
| 3. Implicit | 6 | Use nonformulaic or elliptical requests for a different person to get in touch directly and continue the current issue, with immediacy recoverable from the wording or exchange. Do not rely on ambiguous callback requests or a mere desire for eventual contact. |
| 4. Context-dependent | 6 | Earlier exchanges establish the current communication options, who can call, the issue being discussed, whether someone is available now or the meaning of the participant's short reference. The target response selects direct contact as current support continuation, not an ordinary booked appointment. |
| 5. Linguistically difficult | 6 | Use self-repair, embedded questions, conditional clauses or contrastive phrasing about the desired caller and timing, such that direct current-interaction contact remains clear. Do not count longer wording alone as linguistic difficulty. |
| 6. Changing-intent | 6 | Establish an earlier intention to schedule a future appointment, wait for an update or continue in the current exchange; a meaningful development leads to the participant seeking direct contact from a different person now to discuss the active issue. |
| 7. Distractor | 6 | Include a relevant competing signal such as an available appointment slot, an offer to send a message, a pending investigation or a proposed later update. The decisive participant request is for a new person to contact them directly in the ongoing support interaction. |
| 8. Real-world noisy | 6 | Use plausible disfluencies, repeated starts, punctuation loss, omitted function words or minor recognition substitutions around the request for an immediate call or other direct contact. Make sure the different interlocutor and continuation intent remain recoverable; do not turn unclear timing into a positive by assumption. |
| Total | 48 | All eight methods must pass independently. |

Method-specific universal acceptance:
- Canonical: straightforward, realistic central category behaviour; not a misassigned complex method.
- Boundary: genuine neighbouring-category or label collision, with unambiguous target-category evidence. Complexity alone is insufficient.
- Implicit: meaning conveyed without obvious formulaic wording; reliably recoverable. Missing a keyword alone is insufficient.
- Context-dependent: prior dialogue materially establishes or changes interpretation; it must not simply restate the target turn.
- Linguistically difficult: genuinely varied syntactic or pragmatic construction such as self-correction, hesitation, multi-clause or unusual understandable phrasing; length alone is insufficient.
- Changing-intent: an actual earlier intention, position or expectation differs from the current one, and the current response meets the target category.
- Distractor: a plausible competing conversational signal materially suggests another interpretation, yet the current intention clearly satisfies the category; another topic alone is insufficient.
- Real-world noisy: realistic conversational or speech-to-text imperfections; no random spelling corruption, empty responses, artificial noise markers or unintelligible fragments. Intent must remain recoverable.

### Pre-generation allocation manifest — compulsory

Before writing any dialogue, plan all 48 records and assign each a unique record number, exactly one primary method, intended conversational construction, target-category behaviour, context length, linguistic/semantic characteristic, reason for the participant response, scenario/domain and fixed assistant/participant speaker identities. Map the method quotas and context distribution together before generation. Context-dependent records require meaningful prior exchanges; changing-intent records must establish the earlier position, with meaningful context where appropriate. Do not retrospectively assign methods to make counts fit.

Interleave the methods throughout the batch. For example, pre-plan six rounds of eight method slots with a varied order within each round, each round containing all eight methods once. Balance context length separately so the method/context pairing is not mechanically repeated. Do not generate method blocks consecutively. A record may exhibit secondary characteristics but must count toward exactly one primary method. If the intended construction fails the assigned method, rewrite or replace it within that same method; do not shift it to another quota.

## 9. Conversational construction diversity

Plan distinct trajectories across domains such as: Technical support, retail disputes, subscription help, account assistance, service reservations, travel issues, utility support, administrative assistance and warranty cases. Vary the active issue, why a direct callback is desirable, the current channel, available support options, and participant initiation. Do not use different domains merely to paraphrase the same callback script.

Vary the assistant's conversational functions (explanation, factual result, acknowledgement, confirmation, correction, question, limitation, unexpected update, response to a concern) and the participant's length, formality, emotional tone, initiative, syntax, politeness and decision process. Include participant-initiated handovers that do not depend on the assistant offering one. Avoid a batch dominated by assistant offers, generic closing questions, repeated openings, repeated outcomes, fixed dialogue blueprints or changes limited to names/industry/synonyms. Follow master prompt sections 4.4, 7, 8 and 11. Do not sacrifice category purity for variation.

## 10. Context requirements

Use the following pre-planned distribution: 6 records with zero preceding exchanges and 7 records at each of 1, 2, 3, 4, 5 and 6 preceding complete exchanges (48 total). This is the most even feasible distribution; give the slightly lower quota to zero-context records. Zero-context examples must establish the current-interaction contact intent from the immediate exchange alone; do not infer a requested immediate callback from an ambiguous future appointment request. Each exchange consists of an assistant message followed by a participant response. The immediate current exchange is not included in the context count. Empty context is exactly an empty string; otherwise use chronological speaker-labelled dialogue in a single string. Maintain coherent histories, plausible elapsed timestamps and genuine reasons for the target response. Do not pad, duplicate the current exchange in context, or invent irrelevant history. Reference master section 9 and schema section 2, fields 4–5.

## 11. Speaker identity requirements

Open speakernameregistery.txt directly. Before each conversation, assign two distinct approved registered names to assistant and participant, record the fixed roles in the internal plan, and use those exact identities consistently in every context and current turn. Current exchange always begins with the assistant and ends with the participant. Never reverse speakers, invent unregistered names, or use generic role labels (Assistant, Participant, Agent, Customer, User, Speaker 1/2) in dialogue. Broadly vary valid name pairings. Validate every utterance attribution against its assigned role. Machine B need not provide the registry.

## 12. Exact JSONL schema

Consult the entire schema source. Every line must be a valid JSON object with exactly these six keys, in order:

1. conversation_id
2. turn_id
3. timestamp
4. context
5. current_utterence
6. label

The spelling current_utterence is mandatory. All six values are strings. Use conversations_ and turn_ plus unique alphanumeric identifiers, not sequential IDs. Independent conversations have distinct conversation IDs; if a genuinely continuous conversation yields multiple target turns retain its conversation ID with unique turn IDs and chronological times. Use plausible elapsed minutes:seconds with valid seconds. The context and current_utterence fields contain speaker-labelled dialogue as specified by the schema. Every label must be TRANSFER. Do not add method, category, justification, status or any other metadata to the JSONL records.

## 13. Duplicate prevention

Check both exact and near duplicates and structural repetition within the batch. Compare actual scenario trajectories, assistant functions, participant motives, linguistic structures, openings, endings and reasons for switching, not just wording. Replace repetitive clusters with genuinely different constructions. If previous batches are available, check new conversation and turn IDs and underlying constructions against them; otherwise report that cross-batch verification was unavailable. Follow master section 11; do not claim a check that was not performed.

## 14. Cross-label collision handling

SEEK_HELP may ask for another action, contact details or ordinary appointment scheduling without transfer intent; AFFIRMATIVE_ENGAGED may acknowledge appointment arrangements without changing ongoing support; HOLD may request waiting or a temporary pause with the current handler; CONVERSATION_BREAK may interrupt communication; END ends without the requested new interaction; NEGATIVELY_ENGAGED may reject a proposed time or channel without seeking direct alternative participation; UNCLEAR applies if the immediacy or desired interlocutor cannot be established. Compare B/C/G for destination-based transfers and section 4 for movement to another communication medium. Ordinary future scheduling is NOT TRANSFER under Category M; do not invent a precise time cutoff or use future booking examples as positive records.

AFFIRMATIVE_ENGAGED acceptance of ordinary assistance is not automatically TRANSFER; acceptance of a genuine direct handover can qualify when the context and approved definitions establish the transfer intent. Refer to the complete competing label definitions and the approved TRANSFER decision procedure. Treat exclusions as review contrasts, never as negative-labelled records in this single-category batch. Do not create a new priority rule or use a competing category to fulfill a difficult method quota.

## 15. Validation and independent method audit

After generation, perform a separate record-level and batch-level review; do not accept the planned method assignment as evidence. For each record verify the actual participant intent and context against the selected category, positive and negative rules, competing categories/labels, assigned method and its acceptance criteria, conversational realism, genuine context function and count, correct speaker registry membership and attribution, timestamp plausibility, unique identifiers, exact field order and types, escaping and JSON parse validity. Explicitly review difficult boundary, implicit, context-dependent, changing-intent, distractor and noisy examples. Reject or revise any weak, ambiguous, misattributed or off-category record.

Independently verify that the final dataset contains exactly 48 records, all labelled TRANSFER and all Category M; exactly 6 actual records satisfy each method, each record counts once, and context distribution is exactly 6 at length 0 and 7 at each length 1–6. Check meaningful diversity, no exact/near duplicates, no dominant structural template, and consistency between final records and audit. If a record fails, replace or rewrite within its originally assigned method and context quota, then repeat the checks. Never fill a quota with an unsuitable record.

Create a separate final audit manifest with one row per final JSONL record:
- Record number (1–48, in output order).
- Conversation ID (exactly matching the record).
- Primary method (one of the eight methods).
- Method-specific justification (specific evidence from the actual final conversation, not the planned construction).
- Validation status (Pass or Fail; released records must all be Pass).

Track rejected/revised candidates separately if needed; do not retain failures in the released dataset. No audit fields may be inserted into the JSONL.

## 16. Final output requirements and release gate

Deliverable A: TRANSFER_Category_M_48.jsonl — exactly 48 raw JSONL lines, one valid object per line, no Markdown code fences, headings, surrounding array, inter-record commas, explanatory text or additional fields.

Deliverable B: TRANSFER_Category_M_audit.csv (or a separate readable audit manifest) — exactly 48 corresponding audit rows with the five required audit fields. Keep it completely separate from the JSONL file; do not mix audit commentary with dataset lines. If returning in chat, provide the dataset as raw JSONL and the audit as a separate artifact, not appended inside the dataset.

Do not approve or release the batch until all eight actual method quotas, category and label purity, context distribution, six-field schema, JSONL formatting, unique IDs, speaker checks, audit mapping and total count pass. If any condition fails, treat the batch as incomplete, replace or revise failed records in the original allocation and repeat validation. If a required source or unresolved classification boundary prevents completion, stop and report the blocker. Do not claim successful completion until both deliverables are complete and validated. Generate only this category.
