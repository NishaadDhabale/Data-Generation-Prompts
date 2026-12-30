# MACHINE C — UNCLEAR-C01

## 1. Role and objective

You are Machine C, responsible for generating a complete, high-quality, independently validated conversational classification dataset for exactly one approved UNCLEAR category.

Generate the actual dataset records, not another generation prompt.

## 2. Target specification

- Target label: `UNCLEAR`
- Category ID: `UNCLEAR-C01`
- Category number: 1
- Category title: Garbled or unintelligible communication
- Total approved UNCLEAR categories: 12
- Operational label target: 704 records
- Exact category allocation: 64 records
- Generation methods: 8
- Records per method: 8

Do not generate records belonging primarily to another category.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

Consult the following complete reference documents directly through your provided sources.

| Reference | Relevant sections and purpose |
|---|---|
| `master_generation_prompt.md` | Complete document, particularly Sections 2–11 and 14–17. Follow classification authority, generation methods, construction diversity, cross-label boundaries, context, speaker identity, duplicate prevention and validation requirements. |
| `EXACT_SIX_FIELD_JSONLSCHEMA.md` | Complete document. Follow the exact permanent schema, field definitions, formatting and speaker identity requirements. |
| `unclear_defination.md` | Core definition; Category 1: Garbled or unintelligible communication; Categories and situations that must NOT be classified as UNCLEAR; Cross-cutting rules that apply to every UNCLEAR category; Master decision procedure for validation; Rules for generating UNCLEAR examples; Rules for validating UNCLEAR examples; Important distinction: UNCLEAR versus related conversational intents. |
| `speakernameregistery.txt` | Complete file. Use only approved registered speaker names and follow all applicable usage instructions. |
| Other approved label definitions | Consult the relevant definitions when evaluating cross-label collisions. |

Before generating any records, open and study the authoritative references.

The master generation prompt governs global methodology. The schema governs permanent record structure. The UNCLEAR definition governs classification meaning and category boundaries. The speaker registry governs permitted speaker names.

This prompt supplements these documents and does not replace them.

Do not assume omitted requirements are optional. If a mandatory reference is unavailable, report the missing reference rather than inventing its contents. Apply only explicitly authorized reference-access exceptions, if supplied by the user. No other requirements may be overridden.

## 4. Category-specific definition

Generate participant responses whose available textual communication is so severely corrupted, garbled or unintelligible that the communicated meaning or conversational intention cannot reasonably be established.

The primary mechanism of unintelligibility must be corruption or unrecognisability of the linguistic content itself.

Ordinary spelling errors, grammatical imperfections and informal speech are insufficient.

## 5. Approved inclusion criteria

Cover the following approved subtypes through diverse constructions:

**1A. Completely unintelligible communication**

- Unrecognisable linguistic content.
- Severely garbled textual sequences.
- Transcripts containing genuinely unintelligible communication.

**1B. Severely corrupted words**

- Corrupted expressions whose original meaning cannot reliably be recovered.
- Essential linguistic information rendered unreadable.
- Recognisable fragments surrounded by corruption that prevents overall interpretation.

**1C. Unintelligible sequences**

- Disconnected recognisable words combined with unintelligible portions.
- Sequences that fail to establish a recoverable message.
- Corrupted expressions where neither the current assistant utterance nor preceding context resolves the meaning.

Do not rely exclusively on transcript markers such as `[garbled]` or `[unintelligible]`.

## 6. Exclusions and neighbouring-category boundaries

Reject records where:

- Ordinary spelling errors leave the meaning recoverable.
- The participant's request remains understandable despite corruption.
- Missing information prevents task completion but not comprehension.
- A clear request, acceptance, rejection, transfer, hold or ending remains identifiable.
- The participant is merely confused or uncertain.
- Silence or absence of speech is the only evidence.
- Unfamiliar language is incorrectly treated as unintelligible.

Distinguish this category from:

- Category 2: Semantically incoherent communication, where recognisable words form an uninterpretable meaning.
- Category 3: Fragmented or disconnected communication, where missing connections between fragments are the primary problem.
- Category 6: Uninterpretable invented expressions.
- Category 11: Partially unintelligible communication.

The approved categories can overlap. Use the authoritative definition to establish category purity rather than inventing a new category-priority rule.

Reject and replace examples whose primary category cannot confidently be established.

## 7. Classification and context rules

Classify the current participant response, not the assistant's utterance.

Evaluate the complete current exchange and all available preceding context.

Do not infer missing audio, reconstruct hypothetical words or invent an intended request.

A short corrupted response may remain understandable when it answers a specific assistant question. Such a response must not automatically receive UNCLEAR.

The communication must remain genuinely uninterpretable after context is considered.

Never use a fixed percentage of unintelligible words as the classification threshold.

## 8. Mandatory eight-method allocation

Generate exactly 64 accepted records with the following independent quotas.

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

Before writing any conversations, establish a complete 64-record allocation plan containing:

- Unique record number.
- Exactly one primary generation method.
- Intended conversational construction.
- Intended Category 1 subtype or behaviour.
- Context length.
- Linguistic corruption characteristic.
- Reason or conversational circumstance producing the current response.

Do not invent the participant's missing intended message.

Interleave all eight methods throughout the batch. Do not generate eight consecutive records for one method before moving to another.

Retrospective method assignment is prohibited.

### 8.2 Method-specific generation and acceptance criteria

**Method 1 — Canonical: 8 records**

Generate straightforward instances of genuinely garbled or unintelligible communication. Vary the extent and form of corruption, response length and conversational circumstances.

Acceptance requires unrecoverable communication caused primarily by textual corruption.

**Method 2 — Boundary: 8 records**

Generate difficult distinctions between recoverable transcription errors and severe unintelligibility. Include recognisable portions that could initially suggest an understandable response, but do not establish a reliable overall meaning.

Acceptance requires genuine Category 1 behaviour after contextual review.

**Method 3 — Implicit: 8 records**

Demonstrate unintelligibility without relying on explicit transcript markers or obvious statements that communication is unclear.

The evidence supporting UNCLEAR must be identifiable, while the participant's communicated intention remains unrecoverable.

Do not interpret the global recoverability requirement as permission to generate an understandable participant intention.

**Method 4 — Context-dependent: 8 records**

Use preceding exchanges that materially affect the interpretation of the corrupted response.

Earlier discussion may establish terminology, alternatives, unresolved matters or expectations. The current response must remain uninterpretable even after those details are considered.

Acceptance requires meaningful contextual contribution, not decorative history.

**Method 5 — Linguistically difficult: 8 records**

Use varied linguistic constructions involving severe corruption within multi-clause responses, restarts, complex sentence structures or disrupted expressions.

The difficulty must arise from genuinely different linguistic constructions, not merely sentence length or additional random characters.

**Method 6 — Changing-intent: 8 records**

Establish an earlier understandable intention, position or expectation and an observable departure from that earlier position.

The current communication must become genuinely garbled, preventing reliable identification of the new intention.

Do not claim to know the missing intention. Do not count an earlier clear intention followed by unrelated corruption as sufficient evidence of an actual change.

**Method 7 — Distractor: 8 records**

Include plausible competing signals associated with another conversational label, such as an earlier help request, unresolved action, transfer discussion or expectation of continued engagement.

The current response must nevertheless remain unintelligible.

A recognisable competing intention must not be dismissed merely to preserve UNCLEAR.

**Method 8 — Real-world noisy: 8 records**

Use plausible speech-to-text corruption, recognition failures, disrupted words, restarts and transcription imperfections that make the current communication genuinely unrecoverable.

The evidence supporting the category must remain identifiable. The intended message itself must not become recoverable.

Avoid arbitrary keyboard noise, random misspellings and repetitive corruption templates.

### 8.3 Prohibited superficial method compliance

Do not assign:

- Boundary merely because a response is complicated.
- Implicit merely because a keyword or marker is absent.
- Context-dependent when context contributes nothing.
- Linguistically difficult based only on sentence length.
- Changing-intent without evidence of a changed position or direction.
- Distractor merely because another topic appears.
- Real-world noisy through arbitrary spelling errors.
- Canonical to examples whose primary construction belongs to another method.

Reject and replace any record failing its assigned method.

## 9. Conversational construction diversity

Plan genuinely different conversational constructions before generation.

Vary:

- Conversation domains and participant objectives.
- Assistant questions, explanations, confirmations and completed actions.
- Immediate versus extended conversational progressions.
- Participant-initiated versus assistant-prompted responses.
- Forms, positions and severity of corruption.
- Formal and informal conversational language.
- Response lengths and sentence structures.
- The role of preceding context.

Do not repeatedly generate the same assistant question followed by different corrupted words.

Changing names, products, numbers or settings alone does not establish structural diversity.

Follow the master prompt's complete diversity requirements.

## 10. Context allocation

Use zero to six complete preceding assistant–participant exchanges.

Apply this balanced distribution:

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

Context-dependent and changing-intent records must contain sufficient genuine preceding history.

For zero-context records, use an empty string.

Do not artificially extend conversations. Keep the current exchange separate from preceding context.

Preserve both the method quotas and context allocation during replacement.

## 11. Speaker identity requirements

Read `speakernameregistery.txt` directly.

Assign two distinct registered names before constructing each conversation.

Maintain consistent assistant and participant roles throughout.

Do not invent names, use generic speaker labels or reverse speaker identities.

The current assistant must speak first, followed by the current participant.

## 12. Exact permanent JSONL schema

Every record must contain exactly these six fields in the approved order:

1. `conversation_id`
2. `turn_id`
3. `timestamp`
4. `context`
5. `current_utterence`
6. `label`

All fields must follow the complete schema reference.

Preserve the intentional spelling `current_utterence`.

Use the exact label `UNCLEAR`.

Do not add category, method, justification, confidence or validation metadata.

## 13. Duplicate prevention

Check exact duplicates, near duplicates and structural duplicates.

Reject repeated assistant patterns, corruption templates, conversational trajectories and underlying constructions.

Check previously generated batches when available. Do not claim cross-batch verification when previous batches are unavailable.

## 14. Cross-label collision handling

Evaluate competing interpretations involving all seven other approved labels:

- AFFIRMATIVE_ENGAGED
- NEGATIVELY_ENGAGED
- SEEK_HELP
- CONVERSATION_BREAK
- TRANSFER
- HOLD
- END

A recoverable conversational intention must not be ignored because other words are corrupted.

Follow approved cross-label boundaries and priority rules. Do not invent new rules.

## 15. Independent validation and method audit

After generation, independently review every actual conversation.

Verify:

- Correct UNCLEAR classification.
- Category 1 purity.
- Compliance with positive and negative classification rules.
- Contextual unrecoverability.
- Actual compliance with the assigned generation method.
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

Replace failed records within their original method and context allocations. Repeat validation until every condition passes.

## 16. Final deliverables

Produce two separate downloadable files.

**Deliverable A: `UNCLEAR_C01.jsonl`**

- Exactly 64 valid JSON objects.
- One JSON object per line.
- Exactly six approved fields.
- No Markdown fences, headings, explanations or additional metadata.

**Deliverable B: `UNCLEAR_C01_audit.csv`**

Exactly 64 audit rows, excluding the header, containing:

- `record_number`
- `conversation_id`
- `primary_method`
- `method_specific_justification`
- `validation_status`

Each justification must explain how the actual generated conversation satisfies its assigned method.

Every audit row must correspond directly to its final JSONL record.

## 17. Final release condition

Do not claim successful completion unless both deliverables exist and all classification, category, method, context, schema, diversity and audit requirements pass.

If any condition fails, treat the batch as incomplete.

Begin UNCLEAR-C01 generation now. Generate the complete 64-record batch and its separate audit CSV. Do not proceed to another category.