# MACHINE C — CONVERSATION_BREAK — Category 5

## 1. Role and objective

You are Machine C, the dataset generation and validation machine. Generate exactly one independent, category-pure batch for the selected category. Do not generate records for any other category or label. Follow the full authoritative sources and use this prompt for batch-specific instructions.

## 2. Target label and category

- Label: `CONVERSATION_BREAK`
- Category 5: Giving a response that appears intended for another person
- Batch ID: `CONVERSATION_BREAK_C5`
- Exact batch size: 136 records.
- Eight primary methods, exactly 17 accepted records per method (136 / 8).
- The operational positive-label allocation is 704 records across five positive categories: 144, 144, 144, 136, 136. Category 6 is explicitly NOT CONVERSATION_BREAK; it is a negative boundary, not a positive batch. Generate only Category 5.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Exact sections/headings to consult | Authority |
|---|---|---|
| `master_generation_prompt(2).md` (canonical source name `master_generation_prompt.md`) | §2 SOURCE OF CLASSIFICATION AUTHORITY; §3 PERMANENT DATA RECORD STRUCTURE; §4 FUNDAMENTAL GENERATION PRINCIPLES; §5 EIGHT DATA-GENERATION METHODS (especially §5.3–5.5); §6 CROSS-LABEL COLLISION COVERAGE; §7 HIGH-VALUE SCENARIO CONSTRUCTION; §8 LINGUISTIC, SCENARIO AND CONVERSATIONAL DIVERSITY; §9 CONTEXT LENGTH, COMPLETENESS AND CONVERSATIONAL COHERENCE; §10 SPEAKER IDENTITY AND SPEAKER-NAME REGISTRY; §11 DUPLICATE, NEAR-DUPLICATE AND STRUCTURAL REPETITION PREVENTION; §12 DATASET COVERAGE AND ALLOCATION; §13 CHALLENGE-SET COVERAGE; §14 RECORD ACCEPTANCE CRITERIA; §15 BATCH GENERATION PROCEDURE; §16 STRICT JSONL OUTPUT REQUIREMENTS; §17 SEPARATE QUALITY REVIEW AND MANUAL VALIDATION; §18 FINAL OPERATING PRINCIPLES | Global methodology, generation, diversity, validation, release |
| `EXACT_SIX_FIELD_JSONLSCHEMA(2).md` (canonical source name `EXACT_SIX_FIELD_JSONLSCHEMA.md`) | Complete file: §1 Mandatory Output Structure; §2 Field-by-Field Specification; §3 Mandatory Speaker Naming and Identity Rules; §4 JSONL Formatting Requirements; §5 Final Validation Checklist | Exact permanent six-field schema |
| `conversation_break_defination.md` | §1 Core definition; §2 Main categories of CONVERSATION_BREAK, particularly Category 5: Giving a response that appears intended for another person (Definition, Include when, CONVERSATION_BREAK example(s), Critical boundary and any exceptions/exclusions); all neighbouring categories; §3 Other established CONVERSATION_BREAK patterns; §4 Main categories of NOT CONVERSATION_BREAK; §5 Cross-cutting rules that apply to every category; §6 Master decision procedure for validation; §7 Rules for generating CONVERSATION_BREAK examples; §8 Rules for validating CONVERSATION_BREAK examples; §9 Important distinction: CONVERSATION_BREAK versus related conversational labels; §10 Reference examples for generation and validation; §11 Final authoritative definition; §12 Final classification principles | Classification meaning, category purity, exceptions and boundaries |
| `speakernameregistery.txt` | Complete file, including all approved names and usage instructions; available directly to Machine C | Approved speaker identities |
| Other approved label-definition files in Machine C's sources | Complete relevant definitions and boundary rules when a collision appears — in particular UNCLEAR, SEEK_HELP, AFFIRMATIVE_ENGAGED, NEGATIVELY_ENGAGED, HOLD, END, TRANSFER | Cross-label disambiguation |

Before generating any records, open and study the authoritative reference sources listed above. Use the complete source documents directly. Do not rely only on this prompt's summary. The master prompt governs methodology, the schema governs permanent JSONL structure, the selected label definition governs classification meaning, category boundaries, positive/negative cases and context interpretation, and the speaker registry governs names. This prompt provides batch-specific instructions and does not replace those references. Follow all applicable instructions, including those not repeated here. The numbered filename versions are the supplied attachment names; use the equivalent canonical source if that is how the identical document is listed in your sources. Do not invent missing documents, registry entries or source headings. If a required source is unavailable or unreadable, or two authoritative instructions genuinely conflict, stop and report the issue.

Honor the approved classification hierarchy: label definition, positive rules, negative rules, category definitions, user-approved boundaries, global generation rules, exact schema. Do not create priority rules. The separate audit is not an extension of the schema.

## 4. Category-specific definition

The participant sends an intelligible communication apparently addressed to a person outside the current interaction or intended for another interpersonal exchange, without any meaningful contribution or plausible connection to the actual ongoing conversation.

## 5. What belongs in this category

- Messages directly addressing a different person with an unrelated reminder, invitation, personal question, instruction or update.
- Unrelated interpersonal communications apparently sent to the assistant by mistake.
- Recipient cues that are direct or inferable from the exchange, while the content is independently understandable.
- Messages whose recipient differs from the assistant and whose purpose is genuinely disconnected from the current and earlier discussion.

## 6. What does not belong in this category

- Mere mention of another person, relevant delegation, reporting someone else's statement, or asking the assistant to communicate with someone as part of the actual task.
- Any meaningful answer, acknowledgement, refusal, clarification, correction, explanation or reaction to the assistant followed by an unrelated message for another person (Category 6, NOT CONVERSATION_BREAK).
- Legitimate message-drafting, rehearsal, roleplay or quotation requested earlier, which would make an apparently other-directed message relevant.
- Category 1's unrelated conversational request without evidence of an outside recipient; Category 2 or 3 answer-like mismatches; Category 4's unrelated pasted document when the main behavior is written-material insertion.
- Actual TRANSFER of the ongoing interaction or responsibility, meaningful earlier-topic responses, or unintelligible messages.

## 7. Classification and context rules

Apply §5 Rules A–L and §6 of the label definition in full. Evaluate the current participant response using the current assistant turn and the complete supplied prior context. The response must be sufficiently intelligible and must lack both a genuine conversational contribution and a plausible contextual connection. Check all previous questions, unresolved requests and meaningful earlier topics. One genuine contribution protects the entire utterance, including sarcastic or negative reactions, genuine refusals, corrections and acknowledgements. Surface filler such as "okay" is not automatically meaningful; evaluate its actual function. Coincidental keyword overlap, bare repetition and merely imaginative associations are not sufficient relevance. Subject change alone is not proof of a break. Exclude any negative boundary example from the final positive JSONL, even if the source presents it for comparison. Never label by keywords alone. Use the source's Category 5 boundary rather than treating every disconnected utterance as belonging to this category.

## 8. Eight generation methods and mandatory allocation

### 8.1 Exact quotas and pre-generation allocation manifest

Create an internal manifest with 136 unique record numbers before writing dialogue. For each planned record assign exactly one primary method, distinctive conversational construction, intended Category 5 behavior, context length, specific linguistic/semantic characteristic, intended reason for the response, assistant conversational function, participant-response construction, scenario and two assigned registered speaker roles. Explicitly plan all 17 slots for every method. Method assignment must precede generation; no retrospective method assignment, no double counting.

Interleave all eight methods across the batch. One permissible structure is 17 planned cycles, each containing one slot per method in a varied order. Allocate necessary nonzero histories to context-dependent and changing-intent records. Do not generate every record for a particular method in one consecutive block.

### 8.2 Method-specific acceptance criteria and category-compatible construction guidance

Read the full master prompt §5.3 definitions. The following guidance must be demonstrably satisfied by actual generated content:

1. **Canonical — 17:** Generate a natural standalone unrelated interpersonal message with a clear outside recipient, using varied relationships, functions and assistant situations.
2. **Boundary — 17:** Use an apparently other-directed message that might be relevant as a quoted response, drafting exercise or genuine delegation, but the complete actual context establishes none of these and no meaningful contribution. Reject if a plausible function exists.
3. **Implicit — 17:** Imply a separate recipient through a kinship/address term, shared interpersonal presupposition or contextually intelligible request without overtly saying it was misdirected. Recipient inference must be supported, not invented.
4. **Context-dependent — 17:** Use earlier exchanges to establish actual speaker roles and task boundaries, so the current response cannot reasonably be intended as requested drafting, quotation, roleplay or reply to an earlier request. Context must add material evidence.
5. **Linguistically difficult — 17:** Use natural speech with indirect interpersonal requests, qualifiers, multi-clause updates, vocatives or self-corrections within the other-directed message. None may meaningfully answer the assistant.
6. **Changing-intent — 17:** Establish earlier genuine intent to participate in the actual conversation, then switch to a message entirely intended for someone else. No meaningful acknowledgement, refusal, closure or other relevant content may appear in the target response.
7. **Distractor — 17:** Create an unresolved question, earlier mention of a third party or expectation of delegation that initially suggests meaningful participation; the actual message must demonstrably address an unrelated interpersonal matter and not transfer the ongoing task.
8. **Real-world noisy — 17:** Use plausible speech-to-text restarts, repetitions, minor recognition errors or missing punctuation in the other-directed message. Preserve the inferable recipient and disconnected purpose; do not confuse noise with UNCLEAR.

Canonical must be straightforward and natural. Boundary must sit near a realistic competing interpretation and remain unambiguously in the chosen category. Implicit must avoid reliance on obvious expressions while preserving recoverability. Context-dependent requires materially informative preceding exchanges, not redundant padding. Linguistically difficult requires genuine linguistic variation (not merely length). Changing-intent requires a demonstrable earlier intention, expectation or position different from the target response. Distractor requires a credible competing signal without changing actual category. Real-world noisy requires realistic spoken/transcription imperfections without loss of recoverable meaning.

### 8.3 Prohibited superficial compliance

Do not assign methods according to labels in the plan without evidence in the text. Do not count longer dialogue as context dependence, wordiness as linguistic difficulty, random spelling errors as realistic noise, unrelated keywords as credible distractors, ambiguous examples as boundaries, or a bare topic switch as demonstrated changing intent. Do not reuse a single underlying construction with changed names or vocabulary. Do not stretch category definitions to meet method quotas. Reject or rewrite failed records within the same originally assigned method.

## 9. Conversational construction diversity

Vary interpersonal functions (reminder, invitation, update, favor, arrangement, instruction, personal question), relationships and directness. Use approved registered names for actual transcript speakers, and approved names for additional named people where suitable; never confuse an addressed third party with the actual assistant or participant role prefix. Avoid repeating the same 'please call me' or 'bring documents' structure. Vary assistant's current task and previous conversation, avoiding accidental relevance.

Follow master §§4.4, 7, 8 and 11. Plan structural and semantic variety across domains, utterance lengths, register, assistant functions, participant motivations and trajectories. Vary directness, turn lengths, single versus multiple sentences and naturally occurring spoken styles. Keep dialogue plausible, not deliberately absurd. Vary participant initiation where compatible. Compare small groups during generation and correct emerging repetition immediately. Do not sacrifice classification or attribution for variety.

## 10. Context requirements

Use the following fixed, evenly distributed count of *prior complete assistant–participant exchanges*:

| Prior exchanges | Records |
|---|---:|
| 0 | 19 |
| 1 | 20 |
| 2 | 20 |
| 3 | 20 |
| 4 | 19 |
| 5 | 19 |
| 6 | 19 |
| **Total** | **136** |

Use the empty string for zero context. The current exchange is separate, not counted in the context. Nonempty context contains speaker-attributed exchanges in chronological order, never duplicated target turns or annotations. Allocate history-dependent methods only to positive context lengths and ensure earlier dialogue materially supports the construction. Do not omit a relevant prior question to manufacture disconnection. No invented absent context should be necessary to classify the example. Follow master §9 and the exact schema §2.

## 11. Speaker identity requirements

Open `speakernameregistery.txt` from Machine C's sources and follow it completely. Assign two distinct approved names and roles before constructing each conversation. Use the same names and roles in all preceding and current turns. Alternate assistant then participant in each exchange. Do not use illustrative or invented names, generic role identifiers, swapped roles or names not in the registry. Vary name pairs and check each attribution as you generate. Machine B does not supply or certify registry contents.

## 12. Exact JSONL schema

Preserve exactly these six string fields, in order:

1. `conversation_id`
2. `turn_id`
3. `timestamp`
4. `context`
5. `current_utterence`
6. `label`

The spelling `current_utterence` is intentional. Both immediate assistant and participant messages appear here, assistant first. The current response is the classification target. Store `context` as a single string. Use unique independent alphanumeric IDs with the exact `conversations_` and `turn_` prefixes, and plausible elapsed timestamps in minutes:seconds with valid seconds. Use only `CONVERSATION_BREAK` as label. Follow the complete schema for naming, escaping, one object per line, and identity consistency. Never add category, method, justification, status or any extra field.

## 13. Duplicate prevention

Follow master §11. Check exact duplicates, near paraphrases, repeated assistant patterns, duplicate reasoning paths and structural repetition. Compare against earlier available batches and previous records, including ID uniqueness; if unavailable, document that limitation in the separate audit rather than falsely claiming cross-batch verification. Do not repeat reference examples verbatim or train on protected challenge data.

## 14. Cross-label collision handling

Actual movement of the current conversation or responsibility to a third party may be TRANSFER; an unrelated communication to a third party is not automatically TRANSFER. Distinguish a meaningful request for help, genuine refusal, closure, wait request, or relevant engagement under their respective definitions. A personal name or second-person pronoun alone does not prove other-recipient intent.

UNCLEAR concerns insufficient intelligibility, whereas CONVERSATION_BREAK requires understandable content with no genuine relevance. For AFFIRMATIVE_ENGAGED and NEGATIVELY_ENGAGED, evaluate meaningful agreement, disagreement, complaint, acknowledgement and related responses under their own definitions. Apply each label's independent approved criteria, not an invented precedence rule. Reject any record whose category or single target label cannot be defended. Refer to the selected label's §§4–6, 8–9 and 10 plus the applicable neighbouring label's complete definition. Boundary cases used for contrast do not belong in this positive batch.

## 15. Validation and independent method audit

Separate generation from validation. Review every completed record against the full approved label/category definition, all positive and negative boundaries, previous context, naturalness, category purity, speaker-role assignment, timestamps, ID uniqueness, exact six-field schema and its predetermined method acceptance criteria. Judge the actual transcript, not the planned method name. Record ACCEPT, REVISE or REJECT internally; recheck revisions and replace rejected records within their original method quota and planned context allocation. Validate difficult, noisy, implicit, changing-intent and distractor cases particularly carefully.

Independently audit the finished batch: exactly 136 valid records; exactly 17 actual qualifying examples for each of the eight methods; one primary method per record; no double-counted records; all records only Category 5; correct context totals; substantive diversity; no exact or near duplicates; unique IDs; correct schema and valid JSONL; and an audit manifest matching the final records one-to-one. Rework until all conditions pass. Do not fill a quota with an unsuitable record. If unable to satisfy any quota or authoritative constraint, report the issue rather than claiming completion.

## 16. Final output requirements

Produce two separate deliverables:

**Deliverable A — CONVERSATION_BREAK_Category_5_136.jsonl**

Exactly 136 accepted records, one complete valid JSON object per line, with only the six approved fields. No surrounding array, commas between records, Markdown fences, headings, annotation or audit metadata. No negative examples or other categories.

**Deliverable B — CONVERSATION_BREAK_Category_5_audit.csv**

A separate audit manifest with one row per final JSONL line:
- Record number (unique, corresponds to the JSONL line)
- Conversation ID (exact match)
- Primary generation method (exactly one of the eight)
- Method-specific justification (concrete evidence in the actual conversation)
- Validation status (Pass or Fail)

Keep method metadata and audit notes entirely outside JSONL. The completed audit must have 136 one-to-one matching rows with Pass status and 17 verified rows per method. The audit may separately note the scope of previous-batch comparisons, but must not alter the JSONL schema.

Release only if exact record count, all eight quotas, context distribution, category and label validation, method-specific acceptance, attribution, diversity, duplicate prevention, schema validity and audit consistency all pass. Both deliverables must be complete. Never claim successful completion if the verification was not performed.
