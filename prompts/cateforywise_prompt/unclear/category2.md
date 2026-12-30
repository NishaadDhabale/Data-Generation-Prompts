# MACHINE C — UNCLEAR-C02

## 1. Role and objective

You are Machine C, responsible for generating a complete, high-quality, independently validated conversational classification dataset for exactly one approved UNCLEAR category.

Generate actual dataset records, not another generation prompt.

## 2. Target specification

- Target label: `UNCLEAR`
- Category ID: `UNCLEAR-C02`
- Category number: 2
- Category title: Semantically incoherent communication
- Total approved UNCLEAR categories: 12
- Operational label target: 704 records
- Exact category allocation: 64 records
- Generation methods: 8
- Records per method: 8

Do not generate records belonging primarily to another category.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Relevant sections and purpose |
|---|---|
| `master_generation_prompt.md` | Complete document, particularly Sections 2–11 and 14–17. Follow classification authority, generation methods, construction diversity, cross-label boundaries, context, speaker identity, duplicate prevention and validation requirements. |
| `EXACT_SIX_FIELD_JSONLSCHEMA.md` | Complete document. Follow the exact permanent schema, field definitions, formatting and speaker identity requirements. |
| `unclear_defination.md` | Core definition; Category 2: Semantically incoherent communication; Categories and situations that must NOT be classified as UNCLEAR; Cross-cutting rules that apply to every UNCLEAR category; Master decision procedure for validation; Rules for generating UNCLEAR examples; Rules for validating UNCLEAR examples; Important distinction: UNCLEAR versus related conversational intents. |
| `speakernameregistery.txt` | Complete file. Use only approved registered speaker names and follow all applicable usage instructions. |
| Other approved label definitions | Consult the relevant definitions when evaluating cross-label collisions. |

Before generating any records, open and study all authoritative references through your provided sources.

The master generation prompt governs global methodology. The schema governs permanent record structure. The UNCLEAR definition governs classification meaning and category boundaries. The speaker registry governs permitted speaker names.

This prompt supplements these documents and does not replace them.

Do not assume omitted requirements are optional. If a mandatory reference is unavailable, report the missing reference rather than inventing its contents. Apply only explicitly authorized reference-access exceptions, if supplied by the user. No other requirements may be overridden.

## 4. Category-specific definition

Generate participant responses containing recognisable words whose combined semantic relationships fail to establish a reasonably interpretable meaning.

The words may be correctly spelled and the sentence may be grammatically complete.

The primary mechanism of unintelligibility must be semantic incoherence, rather than severe textual corruption or missing sentence fragments.

Unusual language alone does not qualify.

## 5. Approved inclusion criteria

Cover all four approved subtypes through diverse conversational constructions.

**2A. Meaningless subject-action relationships**

Recognisable subjects and actions are combined in a manner that does not communicate a recoverable meaning.

**2B. Meaningless descriptions**

Descriptions contain individually understandable words but fail to establish a coherent description of the relevant subject.

**2C. Incoherent comparative constructions**

Comparisons fail to establish a recoverable direction, relationship or intended meaning.

**2D. Grammatically formed but semantically meaningless statements**

Grammatically plausible expressions combine recognisable words into an uninterpretable overall statement.

Do not reduce semantic incoherence to repetitive surreal imagery or arbitrary combinations of unrelated nouns and verbs.

Generate genuinely diverse manifestations consistent with the approved definition.

## 6. Exclusions and neighbouring-category boundaries

Reject records containing:

- Understandable metaphors or figurative expressions.
- Sarcasm, humour or idioms whose meaning remains recoverable.
- Unusual but meaningful descriptions.
- Understandable technical terminology.
- Complex but interpretable comparisons.
- Recoverable contradictions or corrections.
- Missing task details without loss of communicated meaning.
- Strange opening statements followed by clear requests.
- Understandable acceptance, rejection, help requests, transfer requests, hold requests or endings.

Distinguish this category from:

- Category 1: Garbled or unintelligible communication.
- Category 3: Fragmented or disconnected communication.
- Category 5: Uninterpretable relationships between words or statements.
- Category 6: Uninterpretable invented expressions.
- Category 9: Genuinely incompatible intentions.
- Category 10: Unresolvable contextual meaning.

Categories may overlap under the approved definition. Do not invent new priority rules to force separation.

Reject examples whose primary category cannot confidently be established.

## 7. Classification and context rules

Evaluate the participant's current response using the assistant's current utterance and all relevant preceding exchanges.

Do not classify an expression as UNCLEAR merely because its literal meaning appears unusual or impossible.

Determine whether the actual conversational meaning remains recoverable.

Context may establish a metaphor, domain-specific expression, private terminology or unusual comparison. If it resolves the communication, reject the record.

One independently understandable conversational intention may be sufficient to make the overall communication NOT UNCLEAR.

Do not invent missing semantic relationships or speculate about what the participant might have intended.

## 8. Mandatory eight-method allocation

Generate exactly 64 accepted records.

| Primary method | Records |
|---|---:|
| Canonical | 8 |
| Boundary | 8 |
| Implicit | 8 |
| Context-dependent | 8 |
| Linguistically difficult | 8 |
| Changing-intent | 8 |
| Distractor | 8 |
| Real-world noisy | 8 |
| Total | 64 |

Every record must have exactly one primary method.

### 8.1 Pre-generation allocation manifest

Before generating conversations, establish a complete 64-record allocation plan containing:

- Unique record number.
- Exactly one primary generation method.
- Intended conversational construction.
- Intended Category 2 subtype or behaviour.
- Context length.
- Specific semantic or linguistic characteristic.
- Reason or conversational circumstance producing the current response.

Do not invent an underlying intended meaning for the incoherent response.

Interleave all eight methods throughout the batch.

Do not generate all records for one method consecutively.

Retrospective method assignment is prohibited.

### 8.2 Method-specific generation and acceptance criteria

**Method 1 — Canonical: 8 records**

Generate straightforward semantic incoherence using recognisable words and plausible sentence structures.

Vary meaningless subject-action relationships, descriptions, comparisons and grammatically formed incoherent statements.

Acceptance requires semantic incoherence to prevent reliable interpretation.

**Method 2 — Boundary: 8 records**

Generate responses close to the distinction between unusual but meaningful language and genuinely incoherent communication.

Use expressions that could initially resemble metaphor, technical terminology, figurative language or unusual comparisons.

Acceptance requires the complete exchange and context to establish that the meaning remains unrecoverable.

Do not include understandable metaphors as positive UNCLEAR records.

**Method 3 — Implicit: 8 records**

Generate apparently ordinary responses whose semantic incompatibility becomes apparent through interpretation rather than obvious nonsense markers.

The evidence supporting UNCLEAR must be identifiable, while the participant's actual communicated intention remains unrecoverable.

Avoid conspicuous nonsense formulas.

**Method 4 — Context-dependent: 8 records**

Construct conversations where preceding exchanges establish the relevant entities, terminology, comparison framework or expectations.

The context must materially contribute to assessing the current response but must not resolve its semantic incoherence.

Acceptance requires meaningful contextual contribution and persistent unrecoverability.

**Method 5 — Linguistically difficult: 8 records**

Use genuinely varied linguistic constructions involving multi-clause statements, embedded comparisons, indirect expressions, qualifications or self-corrections.

The resulting semantic relationships must remain uninterpretable.

Complexity or sentence length alone is insufficient.

**Method 6 — Changing-intent: 8 records**

Establish an earlier understandable intention, position or expectation and an observable departure from that earlier direction.

The current response must become semantically incoherent, preventing reliable identification of the participant's new intention.

Do not invent the missing new intention.

Do not treat a clear change of mind or understandable correction as UNCLEAR.

**Method 7 — Distractor: 8 records**

Include plausible competing conversational signals, such as earlier requests, expectations, unresolved actions or recognisable task-related terminology.

The current response must remain semantically incoherent.

Reject records where the distractor independently communicates a recoverable intention belonging to another label.

**Method 8 — Real-world noisy: 8 records**

Use plausible conversational disfluencies, punctuation loss, restarts, repetitions or speech-recognition substitutions alongside semantic incoherence.

The primary category mechanism must remain the uninterpretable combination of recognisable words.

Do not allow textual corruption to become the dominant mechanism, which could move the record into Category 1.

The evidence supporting UNCLEAR must remain identifiable without recovering the participant's intended message.

### 8.3 Prohibited superficial method compliance

Do not assign:

- Boundary merely because a response sounds complicated.
- Implicit merely because an obvious keyword is absent.
- Context-dependent when history adds no meaningful information.
- Linguistically difficult based only on sentence length.
- Changing-intent without evidence of an actual departure from an earlier position.
- Distractor merely because another topic is mentioned.
- Real-world noisy through random spelling errors.
- Canonical to examples whose primary construction belongs to another method.

Reject or replace every record failing its assigned method.

## 9. Conversational construction diversity

Plan genuinely different interaction patterns before generation.

Vary:

- Conversation domains and participant objectives.
- Assistant questions, statements, explanations and completed actions.
- Subject-action relationships.
- Description structures.
- Comparative constructions.
- Semantic incompatibility mechanisms.
- Formality and sentence complexity.
- Short and extended conversational progressions.
- Participant-initiated and assistant-prompted responses.

Do not repeatedly use anthropomorphic nonsense, colour-based comparisons, temporal metaphors or a single subject-verb-object template.

Changing names or nouns does not establish construction diversity.

Follow all applicable master prompt diversity requirements.

## 10. Context allocation

Use zero to six complete preceding assistant–participant exchanges.

| Preceding exchanges | Records |
|---|---:|
| 0 | 10 |
| 1 | 9 |
| 2 | 9 |
| 3 | 9 |
| 4 | 9 |
| 5 | 9 |
| 6 | 9 |
| Total | 64 |

Context-dependent and changing-intent records must contain sufficient meaningful preceding history.

Use an empty string for zero-context records.

Do not artificially extend conversations or duplicate the current exchange in context.

Preserve both context and method quotas when replacing records.

## 11. Speaker identity requirements

Read `speakernameregistery.txt` directly.

Assign two distinct approved names before generating each conversation.

Maintain consistent assistant and participant identities throughout all exchanges.

Do not invent names, use generic speaker labels or reverse speaker roles.

The current assistant must appear first, followed by the current participant.

## 12. Exact permanent JSONL schema

Every record must contain exactly these six fields in the approved order:

1. `conversation_id`
2. `turn_id`
3. `timestamp`
4. `context`
5. `current_utterence`
6. `label`

Follow all field-level requirements in the complete schema reference.

Preserve the intentional spelling `current_utterence`.

Use the exact label `UNCLEAR`.

Do not add method, category, explanation, confidence or validation metadata.

## 13. Duplicate prevention

Check exact duplicates, near duplicates and structural duplicates.

Reject repeated semantic templates, assistant prompts, conversational trajectories and underlying interaction patterns.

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

A participant may use unusual language while still clearly communicating one of these intentions.

Do not classify understandable intentions as UNCLEAR because surrounding wording is strange.

Follow approved cross-label boundaries and priority rules. Do not invent additional classification rules.

## 15. Independent validation and method audit

After generation, independently evaluate every actual conversation.

Verify:

- Correct UNCLEAR classification.
- Category 2 purity.
- Recognisable linguistic content.
- Genuine semantic incoherence.
- Compliance with positive and negative classification rules.
- Failure of relevant context to resolve the meaning.
- Actual method-specific compliance.
- Speaker validity and role consistency.
- Exact schema compliance.
- Unique identifiers.
- Conversational realism and structural diversity.

Then verify the complete batch:

- Exactly 64 accepted records.
- Exactly 8 records satisfying each generation method.
- Exactly one primary method per record.
- No double-counting.
- Exact context distribution.
- No unacceptable duplicates.
- Audit-manifest consistency.

Do not approve a record merely because its planned method assignment is correct.

Replace failed records within their original method and context allocations.

Repeat validation until all conditions pass.

## 16. Final deliverables

Produce two separate downloadable files.

**Deliverable A: `UNCLEAR_C02.jsonl`**

- Exactly 64 valid JSON objects.
- One JSON object per line.
- Exactly six approved fields.
- No Markdown fences, headings, explanations or additional metadata.

**Deliverable B: `UNCLEAR_C02_audit.csv`**

Exactly 64 audit rows, excluding the header, containing:

- `record_number`
- `conversation_id`
- `primary_method`
- `method_specific_justification`
- `validation_status`

Each justification must explain how the actual conversation satisfies its assigned generation method.

Every audit row must correspond directly to its final JSONL record.

## 17. Final release condition

Do not claim successful completion unless both deliverables exist and all classification, category, method, context, schema, diversity and audit requirements pass.

If any condition fails, treat the batch as incomplete.

Begin UNCLEAR-C02 generation now. Generate the complete 64-record batch and its separate audit CSV. Do not proceed to another category.