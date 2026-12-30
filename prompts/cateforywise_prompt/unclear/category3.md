# MACHINE C — UNCLEAR-C03

## 1. Role and objective

You are Machine C, responsible for generating a complete, high-quality, independently validated conversational classification dataset for exactly one approved UNCLEAR category.

Generate actual dataset records, not another generation prompt.

## 2. Target specification

- Target label: `UNCLEAR`
- Category ID: `UNCLEAR-C03`
- Category number: 3
- Category title: Fragmented or disconnected communication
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
| `unclear_defination.md` | Core definition; Category 3: Fragmented or disconnected communication; Categories and situations that must NOT be classified as UNCLEAR; Cross-cutting rules that apply to every UNCLEAR category; Master decision procedure for validation; Rules for generating UNCLEAR examples; Rules for validating UNCLEAR examples; Important distinction: UNCLEAR versus related conversational intents. |
| `speakernameregistery.txt` | Complete file. Use only approved registered speaker names and follow all applicable usage instructions. |
| Other approved label definitions | Consult the relevant definitions when evaluating cross-label collisions. |

Before generating any records, open and study all authoritative references through your provided sources.

The master generation prompt governs global methodology. The schema governs permanent record structure. The UNCLEAR definition governs classification meaning and category boundaries. The speaker registry governs permitted speaker names.

This prompt supplements these documents and does not replace them.

Do not assume omitted requirements are optional. If a mandatory reference is unavailable, report the missing reference rather than inventing its contents. Apply only explicitly authorized reference-access exceptions, if supplied by the user. No other requirements may be overridden.

## 4. Category-specific definition

Generate participant responses consisting of fragments, disconnected phrases, incomplete expressions or interrupted sequences that collectively fail to establish a reasonably understandable message.

Fragmentation alone is insufficient.

The primary mechanism of unintelligibility must be missing or unrecoverable connections between fragments of communication.

The intended communication must remain unrecoverable after considering the complete available context.

## 5. Approved inclusion criteria

Cover all three approved subtypes through diverse constructions.

**3A. Disconnected word fragments**

- Recognisable words or short phrases without recoverable connections.
- Fragmented sequences that do not establish an identifiable message.
- Disconnected references that collectively fail to communicate a reliable intention.

**3B. Interrupted and unrecoverable expressions**

- Abandoned expressions and interrupted sequences whose intended communication cannot be recovered.
- Incomplete constructions with essential missing connections.
- Fragmentation combined with limited unintelligible portions where fragmentation remains the primary mechanism.

**3C. Multiple disconnected statements**

- Several incomplete statements that fail to establish a coherent overall message.
- Disconnected clauses whose relationship cannot be recovered.
- Sequences of abandoned expressions that do not collectively communicate an understandable intention.

Do not rely exclusively on ellipses, transcript markers or identical interruption patterns.

## 6. Exclusions and neighbouring-category boundaries

Reject records where:

- An unfinished sentence still communicates an identifiable intention.
- A request is understandable but lacks a recipient, date, amount or other task detail.
- Hesitation or self-correction leaves the overall message recoverable.
- A short answer is meaningful in the context of the assistant's question.
- The participant clearly requests clarification, assistance, transfer or waiting.
- The participant clearly accepts, rejects or ends the conversation.
- Silence or absence of speech is the only evidence.
- Repetition is present but the intended communication remains understandable.

Distinguish this category from:

- Category 1: Garbled or unintelligible communication.
- Category 2: Semantically incoherent communication.
- Category 4: Repetitive or disorganised communication.
- Category 5: Uninterpretable relationships between words or statements.
- Category 10: Unresolvable contextual meaning.
- Category 11: Partially unintelligible communication.
- Category 12: Unrecoverable unfinished conditional communication.

The approved categories can overlap. Use the authoritative definitions without inventing new priority rules.

Reject and replace examples whose primary category cannot confidently be established.

Understandable incomplete expressions must be used as validation contrasts, not inserted into the positive UNCLEAR JSONL dataset.

## 7. Classification and context rules

Classify the current participant response, not the assistant's utterance.

Evaluate all available preceding exchanges and the current assistant utterance.

Fragments that appear unclear in isolation may become understandable when they directly answer a question or refer to an established topic.

Do not classify such recoverable fragments as UNCLEAR.

Do not assume missing words or complete an abandoned sentence on the participant's behalf.

Do not infer that a participant wants to pause, end or transfer a conversation merely because their response is interrupted.

The current communication must remain genuinely unrecoverable.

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

Every record must have exactly one primary generation method.

### 8.1 Pre-generation allocation manifest

Before generating conversations, establish a complete 64-record allocation plan containing:

- Unique record number.
- Exactly one primary generation method.
- Intended conversational construction.
- Intended Category 3 subtype or behaviour.
- Context length.
- Specific fragmentation or linguistic characteristic.
- Reason or conversational circumstance producing the current response.

Do not invent the missing communicated intention.

Interleave all eight methods throughout the batch.

Do not generate all records for one method consecutively.

Retrospective method assignment is prohibited.

### 8.2 Method-specific generation and acceptance criteria

**Method 1 — Canonical: 8 records**

Generate straightforward examples of disconnected word fragments, unrecoverable interruptions and incomplete statements that fail to communicate an identifiable intention.

Vary the number, length, arrangement and type of fragments.

Acceptance requires fragmentation to be the primary reason meaning cannot be recovered.

**Method 2 — Boundary: 8 records**

Generate difficult distinctions between understandable incomplete communication and genuinely unrecoverable fragmentation.

Include fragments that initially resemble incomplete requests, corrections or short answers but do not establish a reliable conversational intention.

Reject records where only task details are missing.

Acceptance requires genuine unrecoverability after contextual review.

**Method 3 — Implicit: 8 records**

Demonstrate disconnected communication without relying on obvious interruption markers, repeated ellipses or explicit statements of unintelligibility.

Use naturally incomplete or disconnected clauses whose intended relationship cannot be established.

The evidence supporting UNCLEAR must remain identifiable, while the participant's communicated intention remains unrecoverable.

**Method 4 — Context-dependent: 8 records**

Construct preceding exchanges that establish relevant topics, entities, alternatives, earlier decisions or expectations.

The context must materially contribute to assessing the fragmented response but must not resolve its meaning.

Acceptance requires genuine contextual contribution and persistent unrecoverability.

Do not count decorative preceding history as context dependence.

**Method 5 — Linguistically difficult: 8 records**

Use varied linguistic constructions involving abandoned clauses, interrupted comparisons, self-corrections, embedded phrases or disconnected multi-clause expressions.

The intended connections must remain unrecoverable.

Do not use complex but understandable grammar as evidence of UNCLEAR.

Longer sentences alone do not qualify.

**Method 6 — Changing-intent: 8 records**

Establish an earlier understandable intention, position or expectation and an observable departure from that earlier direction.

The participant's current response must become fragmented while expressing the changed direction, leaving the new intention unrecoverable.

Do not invent the missing intention.

Do not classify a clear correction or understandable change of mind as UNCLEAR.

Do not count fragmentation following an earlier clear intention as sufficient evidence of a changed position.

**Method 7 — Distractor: 8 records**

Include plausible competing conversational signals, such as earlier requests for assistance, unresolved decisions, transfer discussions, expectations of continued engagement or an assistant's offer of help.

The participant's current fragments must nevertheless fail to establish a reliable conversational intention.

Reject records where the competing signal independently communicates a recoverable intention.

**Method 8 — Real-world noisy: 8 records**

Generate plausible conversational or transcription imperfections involving restarts, interruptions, abandoned phrases, punctuation loss and limited recognition failures.

The primary mechanism must remain disconnected or incomplete communication.

Do not allow severe word corruption to become the dominant mechanism.

Do not allow repetition alone to become the dominant mechanism.

The evidence supporting UNCLEAR must remain identifiable without recovering the participant's intended message.

### 8.3 Prohibited superficial method compliance

Do not assign:

- Boundary merely because a response is incomplete.
- Implicit merely because ellipses or obvious markers are absent.
- Context-dependent when preceding history contributes nothing.
- Linguistically difficult based only on sentence length.
- Changing-intent without evidence of an actual departure from an earlier position.
- Distractor merely because another topic appears.
- Real-world noisy through random spelling errors or punctuation insertion.
- Canonical to examples whose primary construction belongs to another method.

Reject or replace every record failing its assigned method.

## 9. Conversational construction diversity

Plan genuinely different interaction patterns before generation.

Vary:

- Conversation domains and participant objectives.
- Assistant questions, statements, explanations and completed actions.
- Fragment types and positions.
- Abandoned clauses and disconnected statements.
- Short and extended conversational progressions.
- Participant-initiated and assistant-prompted responses.
- The influence of earlier discussion.
- Formal and informal conversational language.
- Response lengths and linguistic structures.

Do not repeatedly use a template consisting of an assistant question followed by three disconnected nouns and ellipses.

Changing names, topics or vocabulary alone does not establish structural diversity.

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

Do not artificially extend conversations or duplicate the current exchange inside context.

Preserve both context and method quotas when replacing rejected records.

## 11. Speaker identity requirements

Read `speakernameregistery.txt` directly.

Assign two distinct approved names before generating each conversation.

Maintain consistent assistant and participant roles throughout.

Do not invent names, use generic speaker labels or reverse identities.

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

Do not add method, category, justification, confidence or validation metadata.

## 13. Duplicate prevention

Check exact duplicates, near duplicates and structural duplicates.

Reject repeated fragmentation templates, assistant prompts, conversational trajectories and underlying constructions.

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

An incomplete response may still clearly express acceptance, rejection, assistance, a temporary pause, transfer or conversation termination.

Do not ignore an identifiable intention because the response contains unfinished fragments.

Follow approved cross-label boundaries and priority rules. Do not invent additional classification rules.

## 15. Independent validation and method audit

After generation, independently evaluate every actual conversation.

Verify:

- Correct UNCLEAR classification.
- Category 3 purity.
- Genuine fragmentation or disconnected communication.
- Compliance with positive and negative classification rules.
- Failure of relevant context to resolve the communication.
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

Repeat validation until every condition passes.

## 16. Final deliverables

Produce two separate downloadable files.

**Deliverable A: `UNCLEAR_C03.jsonl`**

- Exactly 64 valid JSON objects.
- One JSON object per line.
- Exactly six approved fields.
- No Markdown fences, headings, explanations or additional metadata.

**Deliverable B: `UNCLEAR_C03_audit.csv`**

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

Begin UNCLEAR-C03 generation now. Generate the complete 64-record batch and its separate audit CSV. Do not proceed to another category.