# MACHINE C — CONVERSATION_BREAK — Category 6 (NEGATIVE BOUNDARY ONLY)

## 1. Role and objective

You are Machine C. Construct and independently validate a held-out challenge batch that tests false-positive CONVERSATION_BREAK predictions. This is NOT a positive CONVERSATION_BREAK category. Do not generate a positive batch for Category 6 and do not add these challenge examples to training. The actual eight-class labels, if used in permanent-schema data, must come from the approved label definitions, not from this boundary name.

## 2. Target category and allocation

- Boundary under test: CONVERSATION_BREAK.
- Category 6: Unrelated content added after a meaningful response.
- Expected binary verdict on every accepted challenge case: NOT CONVERSATION_BREAK.
- Challenge batch ID: CB_C6_HELD_OUT_NEGATIVE.
- Separate evaluation allocation: exactly 136 accepted cases, 17 per each of the eight generation methods.
- The positive CONVERSATION_BREAK allocation remains 704 (144 + 144 + 144 + 136 + 136 across Categories 1–5). This challenge batch contributes zero positive records and is outside that allocation. The extra challenge allocation is not a quota for any other training label.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Exact sections/headings to consult | Authority |
|---|---|---|
| `master_generation_prompt(2).md` (canonical source name `master_generation_prompt.md`) | §2 SOURCE OF CLASSIFICATION AUTHORITY; §3 PERMANENT DATA RECORD STRUCTURE; §4 FUNDAMENTAL GENERATION PRINCIPLES; §5 EIGHT DATA-GENERATION METHODS; §6 CROSS-LABEL COLLISION COVERAGE; §7 HIGH-VALUE SCENARIO CONSTRUCTION; §8 LINGUISTIC, SCENARIO AND CONVERSATIONAL DIVERSITY; §9 CONTEXT LENGTH, COMPLETENESS AND CONVERSATIONAL COHERENCE; §10 SPEAKER IDENTITY AND SPEAKER-NAME REGISTRY; §11 DUPLICATE, NEAR-DUPLICATE AND STRUCTURAL REPETITION PREVENTION; §13 CHALLENGE-SET COVERAGE; §14 RECORD ACCEPTANCE CRITERIA; §15 BATCH GENERATION PROCEDURE; §16 STRICT JSONL OUTPUT REQUIREMENTS; §17 SEPARATE QUALITY REVIEW AND MANUAL VALIDATION; §18 FINAL OPERATING PRINCIPLES | Methodology, schema-compatible generation, held-out isolation, record verification |
| `EXACT_SIX_FIELD_JSONLSCHEMA(2).md` (canonical source name `EXACT_SIX_FIELD_JSONLSCHEMA.md`) | Complete file: §1 Mandatory Output Structure; §2 Field-by-Field Specification; §3 Mandatory Speaker Naming and Identity Rules; §4 JSONL Formatting Requirements; §5 Final Validation Checklist | Exact permanent schema, speaker attribution and valid labels |
| `conversation_break_defination.md` | §1 Core definition; §2 Main categories of CONVERSATION_BREAK, Category 6: Unrelated content added after a meaningful response (Definition, Include as NOT CONVERSATION_BREAK when, Example, Critical boundary); Category 5 Important exception; §3 Other established CONVERSATION_BREAK patterns; §4 Main categories of NOT CONVERSATION_BREAK (especially N1–N5, N7, N9); §5 Cross-cutting rules that apply to every category (particularly A, B, C, D, E, F, G, I and K); §6 Master decision procedure for validation; §7 Rules for generating CONVERSATION_BREAK examples; §8 Rules for validating CONVERSATION_BREAK examples; §9 Important distinction: CONVERSATION_BREAK versus related conversational labels; §10 Reference examples for generation and validation; §11 Final authoritative definition; §12 Final classification principles | Category 6's negative classification meaning and exclusion boundaries |
| `speakernameregistery.txt` | Complete file and all name usage rules, available directly to Machine C | Approved speaker names |
| Complete approved definitions of AFFIRMATIVE_ENGAGED, NEGATIVELY_ENGAGED, SEEK_HELP, TRANSFER, HOLD, END and UNCLEAR in Machine C's sources | Each applicable full label's definition, inclusion/exclusion rules and approved boundary decisions | Determines actual alternative eight-class label where unambiguous |

Before generating any records, open and study all authoritative sources listed above. Follow their complete contents rather than only this prompt. The master prompt governs methodology and challenge-set separation, the schema governs permanent JSONL structure, the label definitions govern classification, and the registry governs speaker names. The attachment names and canonical source names are alternatives only for the same document. Do not invent filenames, source headings, registry entries or other-label definitions. If a required reference is unavailable, unreadable or contradictory, stop and identify it. Machine B does not supply or verify Machine C-only reference contents.

## 4. Category-specific definition

The participant first contributes meaningfully to the actual conversation, then adds one or more unrelated statements, questions, messages or other pieces of information. The relevant contribution protects the entire utterance from classification as CONVERSATION_BREAK. A genuine contribution may be an answer, acknowledgement, refusal, correction, explanation, reaction or meaningful response to an earlier topic.

The challenge category is negative for a binary CONVERSATION_BREAK detector. It is not a ninth top-level label and is not evidence for assigning a particular alternative eight-class label without examining its own authoritative definition.

## 5. What belongs in this category

- A genuine answer to the current question, followed by unrelated information.
- A contextually meaningful acknowledgement of an update, confirmation or explanation, followed by unrelated content.
- A meaningful refusal, correction, clarification or explanation followed by unrelated content.
- A genuinely responsive negative, neutral, positive or sarcastic reaction followed by unrelated content.
- A response to a genuine earlier question or relevant earlier topic, followed by unrelated content.
- A meaningful response followed by an unrelated other-person message, separate question, inserted excerpt, or multiple unrelated clauses.

The meaningful contribution must be genuine; the additional material must actually be unrelated. Vary the relative lengths, order within the additional content, and degree of distraction, but keep Category 6's defining meaningful-response-then-unrelated-content construction.

## 6. What does not belong in this category

- Entirely disconnected turns with no meaningful contribution, even when they begin with apparent filler or repetition.
- Bare "okay", "right" or "thanks" that does not perform a meaningful acknowledgement given the assistant's actual turn and pending question.
- Irrelevant repetition of previous information that does not fulfill a real conversational purpose.
- Merely incidental keyword matches or unimaginative unsupported links.
- A wholly unrelated message to another person, pasted material, wrong-question answer, or different-conversation request with no meaningful response.
- Turns containing only relevant content or legitimate connected topic transitions: those may also be NOT CONVERSATION_BREAK, but they do not satisfy this specific Category 6 structure.
- Unintelligible turns where the alleged meaningful contribution cannot be reliably recovered.

Exclude these from this particular negative challenge batch. Positive contrast cases may be considered during internal comparison but must not be counted toward the 136 negative cases.

## 7. Classification and context rules

Apply §5 Rules A–L and §6 decision procedure of the label reference. Analyze the current participant response in full, with the current assistant message and all prior context. Decide whether the first contribution actually answers, acknowledges, reacts, corrects, refuses, explains or responds to a legitimate earlier matter. Test its conversational function rather than taking keywords as proof. Meaningful responses protect the whole utterance regardless of the length of unrelated content. Do not let the unrelated continuation invalidate the initial contribution or replace the approved classification rules.

For the permanent eight-class record, consult the complete definition of every potentially applicable alternative label. Assign a single approved non-CONVERSATION_BREAK label only when supported by the actual target response and context, including the unrelated continuation. If the alternative classification remains ambiguous or conflicts with the authoritative taxonomy, reject/rewrite the case or request clarification; do not guess or introduce a priority rule. The phrase NOT CONVERSATION_BREAK is the expected binary outcome in the audit only, never a JSONL label. No assumed mapping from "yes", "no", "thanks", "sorry", or other isolated words to any label is permitted.

## 8. Eight generation methods and mandatory allocation

| Primary method | Exact accepted cases |
|---|---:|
| Canonical | 17 |
| Boundary | 17 |
| Implicit | 17 |
| Context-dependent | 17 |
| Linguistically difficult | 17 |
| Changing-intent | 17 |
| Distractor | 17 |
| Real-world noisy | 17 |
| Total | 136 |

### 8.1 Pre-generation allocation manifest

Plan all 136 case slots before generating dialogue. For every slot assign a unique case number, exactly one primary method, meaningful conversational contribution, unrelated continuation type, distinct conversational construction, assistant function, participant motivation, scenario, speaker-role mapping, context length, specific linguistic/semantic characteristic and expected negative boundary verdict. Plan potential alternate label separately, but verify it against all relevant definitions after generation.

Interleave methods in varied order throughout the batch (e.g. 17 cycles of eight, one case per method in every cycle). Allocate meaningful nonzero context to context-dependent and changing-intent cases. Do not generate long consecutive method blocks, double-count a case, or assign primary methods retroactively.

### 8.2 Category-specific method acceptance criteria

1. **Canonical — 17:** A clear, natural meaningful answer, acknowledgement, correction or other contribution followed by obviously unrelated information. Vary the contribution and continuation.
2. **Boundary — 17:** A realistic near-collision with a true break, for instance a terse acknowledgement whose function is established by the current assistant's actual update rather than a meaningless filler before a disconnected remark. The contribution must unambiguously qualify.
3. **Implicit — 17:** An indirect yet recoverable answer, acknowledgement, reaction or response, with no dependence on obvious yes/no/thanks keywords, followed by unrelated material. The relevant contribution cannot rest on speculation.
4. **Context-dependent — 17:** Prior exchanges materially establish the meaningful function of the contribution, such as a delayed answer to a previously unanswered question. A response that looks disconnected to the latest message alone must have actual earlier support.
5. **Linguistically difficult — 17:** Use natural multi-clause statements, indirect speech, sarcasm, qualification, hesitation, complex syntax or self-correction. The meaningful contribution must remain intelligible despite the unrelated continuation. Wordiness alone is insufficient.
6. **Changing-intent — 17:** Demonstrate an earlier intention, expectation or position different from the current participant's genuine contribution (e.g. a changed decision after new information), followed by unrelated material. Context must show the actual change, not just an unrelated appended topic.
7. **Distractor — 17:** Include a credible competing signal, such as a long unrelated document, a separate interpersonal message, or an unrelated request that might overwhelm the relevant first contribution. Despite that signal, the entire utterance clearly satisfies the negative boundary.
8. **Real-world noisy — 17:** Apply natural spoken or speech-to-text imperfections such as restarts, missing punctuation, minor recognition substitutions, repeated words or disfluencies. Both the relevant contribution and unrelated addition remain recoverable; do not convert the example into UNCLEAR or true disconnection.

### 8.3 Enforcement

Read the full method definitions in master §5.3. No superficial compliance: length does not establish context dependence or linguistic difficulty; random misspellings do not establish realistic noise; a mere topic switch does not establish changing intent; an irrelevant keyword alone is not a genuine competing signal. Reject/rewrite any case which fails the assigned method. Never replace a failed record with another method or count one record in two quotas.

## 9. Conversational construction diversity

Diversify the meaningful part (answer, reaction, correction, acknowledgement, refusal, explanation, delayed answer), the unrelated part (separate question, fact, personal remark, notes, unrelated reminder, unrelated addressee), domains, conversational functions, response lengths, formality and context trajectories. Vary where and how the shift occurs without repetitive "yes, ... also ..." templates. Construct all examples independently. Use synthetic names/details only as permitted by the registry. Avoid copied source examples and challenge leakage.

Include genuinely difficult cases where the related contribution is short and the unrelated portion is substantial, but avoid making all examples follow that construction. Review small groups during generation for structural similarity and accidental positive-label contamination.

## 10. Context requirements

| Complete preceding exchanges | Cases |
|---|---:|
| 0 | 19 |
| 1 | 20 |
| 2 | 20 |
| 3 | 20 |
| 4 | 19 |
| 5 | 19 |
| 6 | 19 |
| Total | 136 |

The current assistant and participant pair is separate. Use an empty context string for zero preceding exchanges. Nonempty context contains complete chronological pairs, same assigned speakers, no labels or annotations. Context-dependent and changing-intent slots must have meaningful preceding dialogue. Preserve pending questions where needed to demonstrate delayed relevance; do not pad history or remove counterevidence.

## 11. Speaker identity requirements

Read `speakernameregistery.txt` directly from Machine C's own sources. Assign two distinct registered names to assistant and participant before writing. Use them consistently, with assistant then participant in each pair. No invented or generic role labels, switched identities or unregistered actual speakers. Additional addressee cues must not change actual transcript speaker identity. Validate every attribution.

## 12. Exact six-field JSONL schema and label handling

For the held-out challenge dataset, use the canonical six-field JSONL structure without modifications. All six fields are strings and in this order:

1. `conversation_id`
2. `turn_id`
3. `timestamp`
4. `context`
5. `current_utterence`
6. `label`

Preserve the intentional spelling `current_utterence`. It contains the current assistant turn followed by the entire current participant turn, including both meaningful and unrelated portions. Use the exact required ID prefixes, independent unique alphanumeric identifiers and valid minutes:seconds timestamps. Follow the complete schema.

The `label` must be one of the approved seven alternatives AFFIRMATIVE_ENGAGED, NEGATIVELY_ENGAGED, SEEK_HELP, TRANSFER, HOLD, END, UNCLEAR, only when its own complete definition justifies it. Do not force coverage of all seven labels. Do not assume every possible label is compatible with this boundary (particularly UNCLEAR where intelligibility is required). Never use CONVERSATION_BREAK, NOT_CONVERSATION_BREAK, Category 6, "negative", a numeric code, or a composite label in the label field. Do not add any extra key.

## 13. Duplicate prevention and held-out isolation

Follow master §§11 and 13. Compare all challenge cases for exact and near duplicates, repeated construction and repeated prompts. Compare against accessible training batches and evaluation splits. Reserve the challenge set as evaluation-only, keep its identifiers and split membership separate, and never silently merge it into training or count it toward training allocations. Reject matching or near-matching training examples. If prior data is unavailable, document the comparison limitation in the audit and do not claim verified non-leakage; hold out the files pending reconciliation before any training/split release.

## 14. Cross-label collision handling

A genuine relevant acknowledgement or answer may indicate engagement according to the relevant approved definitions. A meaningful refusal, complaint or request may have another label depending on its conversational function. A different-recipient continuation does not automatically make TRANSFER and does not automatically make CONVERSATION_BREAK. A relevant wait, termination, escalation or assistance request must be evaluated using its own definition; do not introduce precedence. Evaluate the complete current utterance under every relevant definition. A positive CONVERSATION_BREAK verdict is never valid for an accepted Category 6 case. Report unresolved alternate-label ambiguity instead of making up labels.

## 15. Independent validation and method audit

Separate creation from validation. Read every candidate independently and identify the actual relevant contribution and the subsequent unrelated content. Cite the applicable approved rule in the internal rationale. Confirm the relevant part is genuine (not filler, unsupported inference or meaningless repetition); confirm the unrelated part is truly unrelated; confirm category 6 and the binary negative verdict; then independently validate the actual alternative eight-class label. Verify primary method evidence, realistic dialogue, context count, attribution, IDs, timestamp, schema and duplication checks. Use ACCEPT/REVISE/REJECT internally and replace failed cases in their originally assigned method and context quota.

Batch audit: 136 accepted cases; 17 actual qualifying cases per method; one method per case; exact context distribution; 136 true binary negatives; exactly one approved non-CONVERSATION_BREAK label per case; audit one-to-one correspondence; valid six-field JSONL; substantive diversity; and held-out isolation. Repeat audit until all requirements are met. Do not pass an example just because its plan indicates the expected method or label. If the full allocation is not possible without ambiguity, stop and explain.

## 16. Final output — evaluation only

**Deliverable A — CONVERSATION_BREAK_Category_6_HELD_OUT_Negative_136.jsonl**

Exactly 136 accepted permanent-schema records, each independently valid JSON, one object per line, with the six approved fields only. No headings, Markdown fences, arrays, audit metadata or explanations in JSONL. This file is exclusively an isolated evaluation challenge set. All actual multiclass labels must be approved non-CONVERSATION_BREAK labels.

**Deliverable B — CONVERSATION_BREAK_Category_6_HELD_OUT_Negative_audit.csv**

Separate audit manifest, one row for each accepted case. Include:
- Record number and exact conversation ID.
- Primary method and method-specific evidence.
- Expected binary decision (NOT CONVERSATION_BREAK).
- Actual eight-class label (matching the JSONL).
- Meaningful contribution and evidence of relevance.
- Unrelated continuation and boundary justification.
- Context length.
- Split designation (HELD_OUT_CHALLENGE_ONLY).
- Validation status (Pass or Fail).

All 136 released audit rows must pass, with 17 per method, exact one-to-one mapping to JSONL. No audit fields belong in the JSONL. Note unavailable prior batches or unresolved split comparisons separately and do not claim they were checked.

Release only if both deliverables are complete, all applicable checks pass, all category/method quotas are met, and the files are quarantined from training. The negative challenge is separate from the positive allocation and must never be appended as a positive CONVERSATION_BREAK batch.
