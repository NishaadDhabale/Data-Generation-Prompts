# MACHINE C — UNCLEAR-C06

## 1. Role and objective

You are Machine C, responsible for generating a complete, high-quality, independently validated conversational classification dataset for exactly one approved UNCLEAR category.

Generate actual dataset records, not another generation prompt.

## 2. Target specification

- Target label: `UNCLEAR`
- Category ID: `UNCLEAR-C06`
- Category number: 6
- Category title: Uninterpretable invented expressions
- Total approved UNCLEAR categories: 12
- Operational label target: 704 records
- Exact category allocation: 56 records
- Generation methods: 8
- Records per method: 7

Do not generate records belonging primarily to another category.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Relevant sections and purpose |
|---|---|
| `master_generation_prompt.md` | Complete document, particularly Sections 2–11 and 14–17. Follow classification authority, eight generation methods, construction diversity, cross-label collision coverage, context requirements, speaker identity, duplicate prevention and independent validation. |
| `EXACT_SIX_FIELD_JSONLSCHEMA.md` | Complete document. Follow the exact permanent schema, field definitions, formatting and speaker identity requirements. |
| `unclear_defination.md` | Core definition; Category 6: Uninterpretable invented expressions; Categories and situations that must NOT be classified as UNCLEAR; Cross-cutting rules that apply to every UNCLEAR category; Master decision procedure for validation; Rules for generating UNCLEAR examples; Rules for validating UNCLEAR examples; Important distinction: UNCLEAR versus related conversational intents. |
| `speakernameregistery.txt` | Complete file. Use only approved registered speaker names and follow all applicable usage instructions. |
| Other approved label definitions | Consult relevant definitions when evaluating cross-label collisions, subject to any explicitly authorized reference-access exception. |

Before generating any records, open and study the authoritative reference sources.

Use the complete documents directly. Do not rely only on the summaries included in this prompt.

The master generation prompt governs global methodology. The exact schema governs permanent record structure. The UNCLEAR definition governs classification meaning and category boundaries. The speaker registry governs approved speaker names.

This prompt supplements the references and does not replace them.

If a mandatory reference is unavailable, report the missing reference rather than inventing its contents.

Apply only explicitly authorized reference-access exceptions supplied by the user. Such authorization must not override any unrelated generation, allocation, classification, schema or validation requirement.

## 4. Category-specific definition

Generate participant responses containing invented, fabricated or apparently meaningless expressions that prevent the overall communication from being understood.

The invented expressions must not have an established meaning in the available conversation.

The participant's intended communication must depend on expressions whose meaning cannot reasonably be recovered.

The presence of an invented word alone is insufficient.

The invented expression must materially prevent reliable interpretation of the participant's message.

## 5. Approved inclusion criteria

Generate diverse manifestations of the approved Category 6 definition.

Possible constructions include:

- Invented verbs representing actions that cannot be interpreted.
- Invented expressions representing essential states or conditions.
- Fabricated terms whose meaning is necessary to understand the overall statement.
- Invented words embedded within otherwise grammatically plausible sentences.
- Multiple invented expressions whose combined meaning cannot be established.

These are construction dimensions, not newly approved subcategories.

The invented expressions must be linguistically meaningful-looking where appropriate, rather than merely random keyboard characters.

Do not repeatedly reuse the invented words appearing in the reference examples.

Do not secretly assign definitions to invented expressions and then classify records using those hidden definitions.

## 6. Exclusions and neighbouring-category boundaries

Reject records involving:

- Invented expressions followed by an independently understandable request.
- Established slang or informal vocabulary.
- Understandable neologisms.
- Technical terminology whose conversational function remains understandable.
- Product names, organisation names or personal names that are unfamiliar but do not prevent understanding.
- Unfamiliar languages incorrectly treated as invented expressions.
- Ordinary spelling or transcription errors.
- Invented expressions whose meaning is established in preceding context.
- Unknown identifiers that do not prevent understanding the participant's request.
- Requests that are understandable but lack execution details.

For example, an invented description followed by a clear instruction to update an account must not automatically receive UNCLEAR.

Distinguish Category 6 from:

- Category 1: Garbled or unintelligible communication, where severe corruption is the primary mechanism.
- Category 2: Semantically incoherent communication, where recognisable words combine incoherently.
- Category 5: Uninterpretable relationships between words or statements.
- Category 7: Unresolvable mixed expressions.
- Category 8: Unresolvable private or unexplained codes.
- Category 10: Unresolvable contextual meaning.
- Category 11: Partially unintelligible communication.

The approved categories can overlap.

Do not invent new category-priority rules.

Reject and replace examples whose primary category cannot confidently be established.

## 7. Classification and context rules

Classify the current participant response, not the assistant's utterance.

Evaluate all relevant preceding exchanges and the current assistant utterance.

Determine whether the invented expression is essential to understanding the participant's communication.

If the expression can be interpreted from context, reject the record.

If the participant's overall request remains understandable despite the invented expression, reject the record.

Do not assume an unfamiliar expression is meaningless merely because it is not recognised.

Do not invent definitions for fabricated words or rely on hypothetical meanings unavailable in the transcript.

Do not confuse understanding a request with possessing sufficient information to execute it.

The invented expression must genuinely prevent reliable interpretation.

## 8. Mandatory eight-method allocation

Generate exactly 56 accepted records.

| Primary method | Records |
|---|---:|
| Canonical | 7 |
| Boundary | 7 |
| Implicit | 7 |
| Context-dependent | 7 |
| Linguistically difficult | 7 |
| Changing-intent | 7 |
| Distractor | 7 |
| Real-world noisy | 7 |
| Total | 56 |

Every record must have exactly one primary generation method.

### 8.1 Mandatory pre-generation allocation manifest

Before generating conversations, establish a complete 56-record allocation plan containing:

- Unique record number.
- Exactly one primary generation method.
- Intended conversational construction.
- Intended Category 6 behaviour.
- Context length.
- Specific invented-expression or linguistic characteristic.
- Conversational circumstance producing the current response.

Do not invent a hidden definition or missing participant intention.

Interleave all eight methods throughout the batch.

Do not generate all seven records for one method consecutively.

Retrospective method assignment is prohibited.

### 8.2 Method-specific generation and acceptance criteria

**Method 1 — Canonical: 7 records**

Generate straightforward examples where invented expressions are essential to the participant's message and cannot be interpreted.

Vary the grammatical functions and positions of the invented expressions.

Acceptance requires the invented expression to prevent recovery of the overall communication.

**Method 2 — Boundary: 7 records**

Generate difficult distinctions between uninterpretable invented expressions and understandable unfamiliar terminology.

Include expressions that initially resemble technical vocabulary, informal coinages, specialised actions or unfamiliar descriptions.

The invented expression must remain unresolved and essential to understanding the communication.

Reject examples containing a clear request despite the unfamiliar expression.

**Method 3 — Implicit: 7 records**

Generate invented expressions embedded naturally within apparently ordinary conversational language.

Do not rely on explicit statements that a word is invented or meaningless.

The inability to interpret the communication must become evident through examination of the expression's role in the sentence.

The evidence supporting UNCLEAR must be identifiable while the intended communication remains unrecoverable.

**Method 4 — Context-dependent: 7 records**

Construct preceding exchanges establishing relevant terminology, actions, entities or expectations.

The history must materially contribute to evaluating the current invented expression.

Despite the available context, the expression must remain unresolved and essential to the participant's message.

Do not provide an earlier definition that makes the current communication understandable.

Do not count decorative history as context dependence.

**Method 5 — Linguistically difficult: 7 records**

Use genuinely different linguistic constructions involving invented verbs, inflected expressions, embedded clauses, derived words, qualifications and multi-clause statements.

The invented expressions must prevent reliable interpretation.

Do not use sentence length or the number of fabricated words as the sole measure of linguistic difficulty.

**Method 6 — Changing-intent: 7 records**

Establish an earlier understandable intention, expectation or position and an observable departure from that direction.

The current response must depend on invented expressions that prevent reliable identification of the changed intention.

Do not invent the missing intention or assign hidden meanings to fabricated expressions.

Do not classify an understandable change of mind as UNCLEAR.

An earlier clear intention followed by unrelated invented vocabulary is insufficient.

**Method 7 — Distractor: 7 records**

Include plausible competing signals involving earlier requests, unresolved actions, offers of assistance, expectations or established conversational objectives.

The current participant response must nevertheless depend on uninterpretable invented expressions.

Reject records where a competing signal independently establishes a recoverable conversational intention.

**Method 8 — Real-world noisy: 7 records**

Use plausible conversational imperfections involving restarts, hesitation, missing punctuation, repeated fragments or limited speech-recognition errors.

The primary mechanism must remain dependence on uninterpretable invented expressions.

Do not substitute ordinary transcription corruption for invented-expression behaviour.

Do not allow severe textual corruption or fragmentation to become the dominant mechanism.

The evidence supporting UNCLEAR must remain identifiable without recovering the participant's intended message.

### 8.3 Prohibited superficial method compliance

Do not assign:

- Boundary merely because an example sounds complicated.
- Implicit merely because an obvious keyword is absent.
- Context-dependent when context adds no meaningful information.
- Changing-intent without evidence of an actual change in direction.
- Distractor merely because another topic is mentioned.
- Linguistically difficult based only on sentence length.
- Real-world noisy through randomly inserted spelling mistakes.
- Canonical to an example that actually demonstrates another primary construction.

Reject or rewrite every record failing its assigned method.

## 9. Conversational construction diversity

Plan genuinely different interaction patterns before generation.

Vary:

- Conversation domains and participant objectives.
- Assistant questions, explanations, confirmations and completed actions.
- Grammatical functions of invented expressions.
- Invented verbs, descriptions and other essential linguistic elements.
- Positions of invented expressions within responses.
- Morphological and phonetic characteristics.
- Short and extended conversational progressions.
- Participant-initiated and assistant-prompted responses.
- Formal and informal language.

Do not repeatedly use a construction consisting of an invented verb followed by an ordinary noun.

Do not repeatedly use the same fabricated vocabulary with minor spelling changes.

Do not generate all invented expressions using the same suffix or phonetic structure.

Changing speaker names, objects or vocabulary alone does not establish structural diversity.

Follow all applicable master prompt diversity requirements.

## 10. Context allocation

Use zero to six complete preceding assistant–participant exchanges.

| Preceding exchanges | Records |
|---|---:|
| 0 | 8 |
| 1 | 8 |
| 2 | 8 |
| 3 | 8 |
| 4 | 8 |
| 5 | 8 |
| 6 | 8 |
| Total | 56 |

Context-dependent and changing-intent records must contain sufficient meaningful preceding history.

Use an empty string for zero-context records.

Do not artificially extend conversations.

Keep the current exchange separate from preceding context.

Preserve both method and context allocations during replacement.

## 11. Speaker identity requirements

Read `speakernameregistery.txt` directly.

Assign two distinct registered names before constructing each conversation.

Maintain consistent assistant and participant identities throughout.

Do not invent speaker names, use generic speaker labels or reverse speaker identities.

The permission to generate invented expressions applies only to appropriate conversational content, not speaker names.

The current assistant must speak first, followed by the current participant.

Machine C is responsible for accessing the registry through its own sources.

## 12. Exact permanent JSONL schema

Every record must contain exactly these six fields in the approved order:

1. `conversation_id`
2. `turn_id`
3. `timestamp`
4. `context`
5. `current_utterence`
6. `label`

Follow every field-level requirement in the complete schema document.

Preserve the intentional spelling `current_utterence`.

Use the exact label `UNCLEAR`.

Do not add category, generation method, justification, confidence or validation metadata.

## 13. Duplicate prevention

Check exact duplicates, near duplicates and structural duplicates.

Reject repeated invented-word templates, repeated fabricated vocabulary patterns, assistant patterns, conversational trajectories and underlying constructions.

Check previously generated batches when available.

Do not claim cross-batch verification when previous batches are unavailable.

## 14. Cross-label collision handling

Evaluate competing interpretations involving:

- AFFIRMATIVE_ENGAGED
- NEGATIVELY_ENGAGED
- SEEK_HELP
- CONVERSATION_BREAK
- TRANSFER
- HOLD
- END

A participant may use invented vocabulary while still clearly communicating an approved conversational intention.

Do not ignore an understandable request merely because another part of the response contains an invented expression.

Follow approved cross-label boundaries and priority rules.

Do not invent additional classification rules.

## 15. Independent validation and method audit

After generation, independently review every actual conversation.

Verify:

- Correct UNCLEAR classification.
- Category 6 purity.
- Presence of genuinely uninterpretable invented expressions.
- Essential dependence of the message on those expressions.
- Failure of relevant context to resolve their meaning.
- Compliance with positive and negative classification rules.
- Actual compliance with the assigned generation method.
- Speaker validity and role consistency.
- Exact schema compliance.
- Unique identifiers.
- Conversational realism and structural diversity.

Then independently verify:

- Exactly 56 accepted records.
- Exactly 7 records satisfying each generation method.
- Exactly one primary method per record.
- No double-counting.
- Exact context distribution.
- No unacceptable duplicates.
- Audit-manifest consistency.

Do not approve records merely because their planned method assignments are correct.

Replace failed records within their original method and context allocations.

Repeat validation until every requirement passes.

## 16. Final deliverables

Produce two separate downloadable files.

### Deliverable A: `UNCLEAR_C06.jsonl`

- Exactly 56 valid JSON objects.
- One JSON object per line.
- Exactly six approved fields.
- No Markdown fences, headings, explanations or additional metadata.

### Deliverable B: `UNCLEAR_C06_audit.csv`

Exactly 56 audit rows, excluding the header, containing:

- `record_number`
- `conversation_id`
- `primary_method`
- `method_specific_justification`
- `validation_status`

Every justification must explain how the actual conversation satisfies its assigned method.

Every audit row must correspond directly to its final JSONL record.

## 17. Final release condition

Do not claim successful completion unless both deliverables exist and all classification, category, method, context, schema, diversity and audit requirements pass.

If any condition fails, treat the batch as incomplete.

Begin UNCLEAR-C06 generation now.

Generate the complete 56-record JSONL dataset and its separate audit CSV.

Do not proceed to another category.