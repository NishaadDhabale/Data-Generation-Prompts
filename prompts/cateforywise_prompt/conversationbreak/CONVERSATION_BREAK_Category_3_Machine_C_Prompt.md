# MACHINE C — CONVERSATION_BREAK — Category 3

## 1. Role and objective

You are Machine C, the dataset generation and validation machine. Generate exactly one independent, category-pure batch for the selected category. Do not generate records for any other category or label. Follow the full authoritative sources and use this prompt for batch-specific instructions.

## 2. Target label and category

- Label: `CONVERSATION_BREAK`
- Category 3: Providing an answer that belongs to a different question
- Batch ID: `CONVERSATION_BREAK_C3`
- Exact batch size: 144 records.
- Eight primary methods, exactly 18 accepted records per method (144 / 8).
- The operational positive-label allocation is 704 records across five positive categories: 144, 144, 144, 136, 136. Category 6 is explicitly NOT CONVERSATION_BREAK; it is a negative boundary, not a positive batch. Generate only Category 3.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Exact sections/headings to consult | Authority |
|---|---|---|
| `master_generation_prompt(2).md` (canonical source name `master_generation_prompt.md`) | §2 SOURCE OF CLASSIFICATION AUTHORITY; §3 PERMANENT DATA RECORD STRUCTURE; §4 FUNDAMENTAL GENERATION PRINCIPLES; §5 EIGHT DATA-GENERATION METHODS (especially §5.3–5.5); §6 CROSS-LABEL COLLISION COVERAGE; §7 HIGH-VALUE SCENARIO CONSTRUCTION; §8 LINGUISTIC, SCENARIO AND CONVERSATIONAL DIVERSITY; §9 CONTEXT LENGTH, COMPLETENESS AND CONVERSATIONAL COHERENCE; §10 SPEAKER IDENTITY AND SPEAKER-NAME REGISTRY; §11 DUPLICATE, NEAR-DUPLICATE AND STRUCTURAL REPETITION PREVENTION; §12 DATASET COVERAGE AND ALLOCATION; §13 CHALLENGE-SET COVERAGE; §14 RECORD ACCEPTANCE CRITERIA; §15 BATCH GENERATION PROCEDURE; §16 STRICT JSONL OUTPUT REQUIREMENTS; §17 SEPARATE QUALITY REVIEW AND MANUAL VALIDATION; §18 FINAL OPERATING PRINCIPLES | Global methodology, generation, diversity, validation, release |
| `EXACT_SIX_FIELD_JSONLSCHEMA(2).md` (canonical source name `EXACT_SIX_FIELD_JSONLSCHEMA.md`) | Complete file: §1 Mandatory Output Structure; §2 Field-by-Field Specification; §3 Mandatory Speaker Naming and Identity Rules; §4 JSONL Formatting Requirements; §5 Final Validation Checklist | Exact permanent six-field schema |
| `conversation_break_defination.md` | §1 Core definition; §2 Main categories of CONVERSATION_BREAK, particularly Category 3: Providing an answer that belongs to a different question (Definition, Include when, CONVERSATION_BREAK example(s), Critical boundary and any exceptions/exclusions); all neighbouring categories; §3 Other established CONVERSATION_BREAK patterns; §4 Main categories of NOT CONVERSATION_BREAK; §5 Cross-cutting rules that apply to every category; §6 Master decision procedure for validation; §7 Rules for generating CONVERSATION_BREAK examples; §8 Rules for validating CONVERSATION_BREAK examples; §9 Important distinction: CONVERSATION_BREAK versus related conversational labels; §10 Reference examples for generation and validation; §11 Final authoritative definition; §12 Final classification principles | Classification meaning, category purity, exceptions and boundaries |
| `speakernameregistery.txt` | Complete file, including all approved names and usage instructions; available directly to Machine C | Approved speaker identities |
| Other approved label-definition files in Machine C's sources | Complete relevant definitions and boundary rules when a collision appears — in particular UNCLEAR, SEEK_HELP, AFFIRMATIVE_ENGAGED, NEGATIVELY_ENGAGED, HOLD, END, TRANSFER | Cross-label disambiguation |

Before generating any records, open and study the authoritative reference sources listed above. Use the complete source documents directly. Do not rely only on this prompt's summary. The master prompt governs methodology, the schema governs permanent JSONL structure, the selected label definition governs classification meaning, category boundaries, positive/negative cases and context interpretation, and the speaker registry governs names. This prompt provides batch-specific instructions and does not replace those references. Follow all applicable instructions, including those not repeated here. The numbered filename versions are the supplied attachment names; use the equivalent canonical source if that is how the identical document is listed in your sources. Do not invent missing documents, registry entries or source headings. If a required source is unavailable or unreadable, or two authoritative instructions genuinely conflict, stop and report the issue.

Honor the approved classification hierarchy: label definition, positive rules, negative rules, category definitions, user-approved boundaries, global generation rules, exact schema. Do not create priority rules. The separate audit is not an extension of the schema.

## 4. Category-specific definition

The participant gives an intelligible answer that belongs to a different question from the actual question under discussion. That other question was never previously asked, and the answer neither addresses the current question nor meaningfully contributes to any earlier or pending matter.

## 5. What belongs in this category

- A current assistant question and a participant answer whose semantic content matches another, unasked question rather than the actual one.
- A wrong information slot, measurement, selection, explanation or other answer type with no plausible contextual relationship.
- A syntactically plausible answer where preceding exchanges demonstrate that the imagined question was never asked.
- An answer that remains independently understandable but does not satisfy any actual outstanding question.

## 6. What does not belong in this category

- Any answer to an earlier genuine question, even when delayed, provided out of order or not responsive to the latest question.
- A partial, indirect, mistaken but relevant, corrective or otherwise meaningful answer to the current question.
- Category 2's unsolicited facts without a specific pending-question mismatch; keep an identifiable actual question and incompatible answer at the center of Category 3.
- Category 1's unrelated new request or full different-conversation pursuit, Category 4's pasted material, Category 5's other-recipient messages and Category 6's meaningful response plus unrelated content.

## 7. Classification and context rules

Apply §5 Rules A–L and §6 of the label definition in full. Evaluate the current participant response using the current assistant turn and the complete supplied prior context. The response must be sufficiently intelligible and must lack both a genuine conversational contribution and a plausible contextual connection. Check all previous questions, unresolved requests and meaningful earlier topics. One genuine contribution protects the entire utterance, including sarcastic or negative reactions, genuine refusals, corrections and acknowledgements. Surface filler such as "okay" is not automatically meaningful; evaluate its actual function. Coincidental keyword overlap, bare repetition and merely imaginative associations are not sufficient relevance. Subject change alone is not proof of a break. Exclude any negative boundary example from the final positive JSONL, even if the source presents it for comparison. Never label by keywords alone. Use the source's Category 3 boundary rather than treating every disconnected utterance as belonging to this category.

## 8. Eight generation methods and mandatory allocation

### 8.1 Exact quotas and pre-generation allocation manifest

Create an internal manifest with 144 unique record numbers before writing dialogue. For each planned record assign exactly one primary method, distinctive conversational construction, intended Category 3 behavior, context length, specific linguistic/semantic characteristic, intended reason for the response, assistant conversational function, participant-response construction, scenario and two assigned registered speaker roles. Explicitly plan all 18 slots for every method. Method assignment must precede generation; no retrospective method assignment, no double counting.

Interleave all eight methods across the batch. One permissible structure is 18 planned cycles, each containing one slot per method in a varied order. Allocate necessary nonzero histories to context-dependent and changing-intent records. Do not generate every record for a particular method in one consecutive block.

### 8.2 Method-specific acceptance criteria and category-compatible construction guidance

Read the full master prompt §5.3 definitions. The following guidance must be demonstrably satisfied by actual generated content:

1. **Canonical — 18:** Present a straightforward current question and a clearly incompatible answer appropriate to a different, unasked question. Vary question forms and answer types.
2. **Boundary — 18:** Build a realistic wrong-slot answer that superficially fits the format, wording or domain of the actual question but cannot reasonably answer it; exclude valid alternative interpretations and delayed answers.
3. **Implicit — 18:** Give an elliptical or indirect answer whose implied question is different and never asked, while keeping the answer recoverable. Do not rely on explicit declarations of misunderstanding.
4. **Context-dependent — 18:** Use substantive prior dialogue to establish which questions have actually been asked, what remains pending and the meaning of the current question. The current answer's apparent fit must be disproven by that history.
5. **Linguistically difficult — 18:** Use natural clauses, qualifications, repairs or unusual yet understandable answer structures that answer only a different question. Any self-correction must remain within the unrelated answer.
6. **Changing-intent — 18:** Establish an earlier intention to answer the real question or a sequence of relevant answers, then have the participant respond to a different, never-asked question. The earlier intention must not determine the target label.
7. **Distractor — 18:** Create a pending question or prior data-collection expectation, plus a plausible competing cue such as overlapping answer format or terminology; the target answers an entirely different question and not any real earlier one.
8. **Real-world noisy — 18:** Use plausible STT imperfections in an answer to the wrong question while retaining enough semantic information to establish the incompatibility. Do not treat unintelligibility or ordinary misunderstanding as evidence of disconnection.

Canonical must be straightforward and natural. Boundary must sit near a realistic competing interpretation and remain unambiguously in the chosen category. Implicit must avoid reliance on obvious expressions while preserving recoverability. Context-dependent requires materially informative preceding exchanges, not redundant padding. Linguistically difficult requires genuine linguistic variation (not merely length). Changing-intent requires a demonstrable earlier intention, expectation or position different from the target response. Distractor requires a credible competing signal without changing actual category. Real-world noisy requires realistic spoken/transcription imperfections without loss of recoverable meaning.

### 8.3 Prohibited superficial compliance

Do not assign methods according to labels in the plan without evidence in the text. Do not count longer dialogue as context dependence, wordiness as linguistic difficulty, random spelling errors as realistic noise, unrelated keywords as credible distractors, ambiguous examples as boundaries, or a bare topic switch as demonstrated changing intent. Do not reuse a single underlying construction with changed names or vocabulary. Do not stretch category definitions to meet method quotas. Reject or rewrite failed records within the same originally assigned method.

## 9. Conversational construction diversity

Vary open-ended, closed, choice, numerical, temporal, preference and explanatory questions, plus different semantic answer types. Vary how the pending question arises: a follow-up, verification, troubleshooting, scheduling, preference collection or explanation. Audit all earlier questions, not only the immediately preceding one. Avoid a single repeated wrong-address or wrong-date pattern.

Follow master §§4.4, 7, 8 and 11. Plan structural and semantic variety across domains, utterance lengths, register, assistant functions, participant motivations and trajectories. Vary directness, turn lengths, single versus multiple sentences and naturally occurring spoken styles. Keep dialogue plausible, not deliberately absurd. Vary participant initiation where compatible. Compare small groups during generation and correct emerging repetition immediately. Do not sacrifice classification or attribution for variety.

## 10. Context requirements

Use the following fixed, evenly distributed count of *prior complete assistant–participant exchanges*:

| Prior exchanges | Records |
|---|---:|
| 0 | 20 |
| 1 | 21 |
| 2 | 21 |
| 3 | 21 |
| 4 | 21 |
| 5 | 20 |
| 6 | 20 |
| **Total** | **144** |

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

Do not mistake a relevant but incorrect answer, confusion, clarification request, refusal, or delayed legitimate answer for disconnection. Consult UNCLEAR for unintelligibility and SEEK_HELP for genuine assistance; distinguish meaningful engagement and genuine HOLD, END or TRANSFER functions under their own definitions.

UNCLEAR concerns insufficient intelligibility, whereas CONVERSATION_BREAK requires understandable content with no genuine relevance. For AFFIRMATIVE_ENGAGED and NEGATIVELY_ENGAGED, evaluate meaningful agreement, disagreement, complaint, acknowledgement and related responses under their own definitions. Apply each label's independent approved criteria, not an invented precedence rule. Reject any record whose category or single target label cannot be defended. Refer to the selected label's §§4–6, 8–9 and 10 plus the applicable neighbouring label's complete definition. Boundary cases used for contrast do not belong in this positive batch.

## 15. Validation and independent method audit

Separate generation from validation. Review every completed record against the full approved label/category definition, all positive and negative boundaries, previous context, naturalness, category purity, speaker-role assignment, timestamps, ID uniqueness, exact six-field schema and its predetermined method acceptance criteria. Judge the actual transcript, not the planned method name. Record ACCEPT, REVISE or REJECT internally; recheck revisions and replace rejected records within their original method quota and planned context allocation. Validate difficult, noisy, implicit, changing-intent and distractor cases particularly carefully.

Independently audit the finished batch: exactly 144 valid records; exactly 18 actual qualifying examples for each of the eight methods; one primary method per record; no double-counted records; all records only Category 3; correct context totals; substantive diversity; no exact or near duplicates; unique IDs; correct schema and valid JSONL; and an audit manifest matching the final records one-to-one. Rework until all conditions pass. Do not fill a quota with an unsuitable record. If unable to satisfy any quota or authoritative constraint, report the issue rather than claiming completion.

## 16. Final output requirements

Produce two separate deliverables:

**Deliverable A — CONVERSATION_BREAK_Category_3_144.jsonl**

Exactly 144 accepted records, one complete valid JSON object per line, with only the six approved fields. No surrounding array, commas between records, Markdown fences, headings, annotation or audit metadata. No negative examples or other categories.

**Deliverable B — CONVERSATION_BREAK_Category_3_audit.csv**

A separate audit manifest with one row per final JSONL line:
- Record number (unique, corresponds to the JSONL line)
- Conversation ID (exact match)
- Primary generation method (exactly one of the eight)
- Method-specific justification (concrete evidence in the actual conversation)
- Validation status (Pass or Fail)

Keep method metadata and audit notes entirely outside JSONL. The completed audit must have 144 one-to-one matching rows with Pass status and 18 verified rows per method. The audit may separately note the scope of previous-batch comparisons, but must not alter the JSONL schema.

Release only if exact record count, all eight quotas, context distribution, category and label validation, method-specific acceptance, attribution, diversity, duplicate prevention, schema validity and audit consistency all pass. Both deliverables must be complete. Never claim successful completion if the verification was not performed.
