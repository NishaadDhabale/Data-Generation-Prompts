# MACHINE C — UNCLEAR-C04

## 1. Role and objective

You are Machine C, responsible for generating a complete, high-quality, independently validated conversational classification dataset for exactly one approved UNCLEAR category.

Generate actual dataset records, not another generation prompt.

## 2. Target specification

- Target label: `UNCLEAR`
- Category ID: `UNCLEAR-C04`
- Category number: 4
- Category title: Repetitive or disorganised communication
- Total approved UNCLEAR categories: 12
- Operational label target: 704 records
- Exact category allocation: 64 records
- Generation methods: 8
- Records per method: 8

Do not generate records belonging primarily to another category.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Relevant sections and purpose |
|---|---|
| `master_generation_prompt.md` | Complete document, particularly Sections 2–11 and 14–17. Follow classification authority, eight generation methods, construction diversity, cross-label collision coverage, context requirements, speaker identity, duplicate prevention and independent validation. |
| `EXACT_SIX_FIELD_JSONLSCHEMA.md` | Complete document. Follow the exact permanent schema, field definitions, formatting and speaker identity requirements. |
| `unclear_defination.md` | Core definition; Category 4: Repetitive or disorganised communication; Categories and situations that must NOT be classified as UNCLEAR; Cross-cutting rules that apply to every UNCLEAR category; Master decision procedure for validation; Rules for generating UNCLEAR examples; Rules for validating UNCLEAR examples; Important distinction: UNCLEAR versus related conversational intents. |
| `speakernameregistery.txt` | Complete file. Use only approved registered speaker names and follow all applicable usage instructions. |
| Other approved label definitions | Consult relevant definitions when evaluating cross-label collisions, subject to any explicitly authorized reference-access exception. |

Before generating any records, open and study the authoritative reference sources.

Use the complete documents directly. Do not rely only on the summaries included in this prompt.

The master generation prompt governs global methodology. The exact schema governs permanent record structure. The UNCLEAR definition governs classification meaning and category boundaries. The speaker registry governs approved speaker names.

This prompt supplements the references and does not replace them.

If a mandatory reference is unavailable, report the missing reference rather than inventing its contents.

Apply only explicitly authorized reference-access exceptions supplied by the user. Such authorization must not override any unrelated generation, allocation, classification, schema or validation requirement.

## 4. Category-specific definition

Generate participant responses in which words, phrases or fragments are repeated in such a disorganised or disconnected manner that the intended communication cannot reliably be established.

Repetition itself does not qualify as UNCLEAR.

The repetition must combine with disorganisation, fragmentation or semantic incoherence in a manner that prevents reliable interpretation.

Repetitive disorganisation must be the primary mechanism supporting Category 4.

## 5. Approved inclusion criteria

Cover all three approved subtypes.

### 4A. Excessive repetition without recoverable meaning

- Repeated words or phrases that fail to establish an understandable message.
- Repeated linguistic elements whose arrangement prevents reliable interpretation.
- Repetition combined with disconnected references or unintelligible portions.

### 4B. Repetition combined with fragmented speech

- Repeated restarts and abandoned expressions.
- Repeated phrases interrupted by disconnected fragments.
- Disorganised repetition where the intended relationships between expressions cannot be recovered.

### 4C. Repetitive and disconnected instructions

- Repeated instruction-like expressions that fail to establish an identifiable action.
- Repeated and abandoned directions that do not communicate a recoverable intention.
- Disorganised sequences involving repeated actions, references or qualifications.

Do not rely exclusively on repeated individual words, ellipses or transcript markers.

## 6. Exclusions and neighbouring-category boundaries

Reject records involving:

- Understandable repetition for emphasis.
- Repeated requests for assistance.
- Repeated acceptance or rejection.
- Understandable repeated instructions.
- Stuttering or hesitation that does not prevent comprehension.
- Repetition caused by urgency or insistence when the message remains clear.
- Understandable corrections.
- Clear instructions with missing execution details.
- Understandable emotional expressions.
- Silence or absence of speech.

Approved negative boundary examples include:

- "Help, help, help!"
- "No, no, no, I don't want that."
- "Change it, change it, change it."
- "Send it tomorrow. Tomorrow, not today."

These are validation contrasts, not positive UNCLEAR records.

Distinguish Category 4 from:

- Category 1: Severe textual corruption is the primary mechanism.
- Category 2: Semantic incoherence is the primary mechanism.
- Category 3: Fragmentation or disconnected communication is the primary mechanism.
- Category 5: Uninterpretable relationships are the primary mechanism.
- Category 9: Genuinely incompatible intentions.
- Category 11: Partially unintelligible communication.

Approved categories may overlap. Do not invent new priority rules.

Reject and replace examples whose primary category cannot confidently be established.

## 7. Classification and context rules

Classify the current participant response, not the assistant's utterance.

Evaluate the complete current exchange and relevant preceding context.

A repetitive response may be fully understandable when it directly answers an assistant question or refers to an established action.

Do not classify recoverable repetition as UNCLEAR.

Do not assume missing words, invent a hidden intention or diagnose the reason for the participant's disorganisation.

Do not apply a fixed repetition count or intelligibility percentage.

The defining requirement is that repetitive disorganisation prevents reliable understanding.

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

### 8.1 Mandatory pre-generation allocation manifest

Before generating any conversations, establish a complete 64-record allocation plan containing:

- Unique record number.
- Exactly one primary generation method.
- Intended conversational construction.
- Intended Category 4 subtype or behaviour.
- Context length.
- Specific repetition or disorganisation characteristic.
- Conversational circumstance producing the current response.

Do not invent the participant's missing intended message.

Interleave all eight methods throughout the batch.

Do not generate all eight records for one method consecutively.

Retrospective method assignment is prohibited.

### 8.2 Method-specific generation and acceptance criteria

**Method 1 — Canonical: 8 records**

Generate straightforward examples of repetition combined with disorganisation that destroys recoverable meaning.

Vary repeated words, phrases, abandoned instructions and disconnected sequences.

Acceptance requires repetitive disorganisation to be the primary mechanism preventing comprehension.

**Method 2 — Boundary: 8 records**

Generate difficult distinctions between understandable repetition and genuinely uninterpretable repetitive communication.

Include expressions that initially resemble emphasis, insistence, correction, hesitation or repeated requests.

The complete response must nevertheless fail to communicate an identifiable intention.

Reject examples where repetition merely strengthens a clear message.

**Method 3 — Implicit: 8 records**

Demonstrate repetitive disorganisation without relying on obvious consecutive word duplication or explicit unintelligibility markers.

Use recurring expressions, returning fragments or repeated clause structures whose combined meaning cannot be recovered.

The evidence supporting UNCLEAR must be identifiable while the participant's communicated intention remains unrecoverable.

**Method 4 — Context-dependent: 8 records**

Construct preceding exchanges establishing relevant entities, decisions, alternatives, instructions or expectations.

The history must materially contribute to interpreting the repetitive response.

Despite that history, the repeated and disorganised expressions must remain uninterpretable.

Context must contribute meaningful information rather than merely repeat the current response.

**Method 5 — Linguistically difficult: 8 records**

Use genuinely different linguistic constructions involving repeated subordinate clauses, abandoned comparisons, recurring references, interrupted qualifications and disorganised self-corrections.

The repetition must prevent recovery of the intended communication.

Longer sentences or higher repetition counts alone do not qualify.

**Method 6 — Changing-intent: 8 records**

Establish an earlier understandable intention, expectation or position and an observable departure from that direction.

The current response must demonstrate repetitive disorganisation that prevents reliable identification of the changed intention.

Do not invent the missing intention.

Do not classify understandable reversals or corrections as UNCLEAR.

An earlier clear intention followed by unrelated repetition is insufficient.

**Method 7 — Distractor: 8 records**

Include plausible competing conversational signals, such as an earlier help request, an unresolved task, an offer of assistance, a previous rejection or an expectation of continued engagement.

The current participant response must nevertheless remain uninterpretable because of repetitive disorganisation.

Reject records containing an independently understandable competing intention.

**Method 8 — Real-world noisy: 8 records**

Use plausible conversational or speech-to-text imperfections involving repeated restarts, recurring phrases, missing punctuation, limited recognition errors and natural disfluencies.

The combined repetition and disorganisation must prevent reliable understanding.

Avoid arbitrary keyboard noise, random spelling mistakes and artificial repetition templates.

The evidence supporting the category must remain identifiable without recovering the participant's intended message.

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
- Repeated words, phrases, clauses and instruction fragments.
- Consecutive and non-consecutive repetition.
- Positions of repetition within the response.
- Types of disorganisation.
- Short and extended conversational progressions.
- Participant-initiated and assistant-prompted responses.
- Formal and informal language.

Do not repeatedly generate the same assistant question followed by three repeated nouns.

Changing names, products, vocabulary or numerical values alone does not establish structural diversity.

Follow the complete master prompt diversity requirements.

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

Do not artificially extend conversations.

Keep the current exchange separate from preceding context.

Preserve both method and context allocations during replacement.

## 11. Speaker identity requirements

Read `speakernameregistery.txt` directly.

Assign two distinct registered names before constructing each conversation.

Maintain consistent assistant and participant identities throughout.

Do not invent names, use generic speaker labels or reverse speaker identities.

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

Reject repeated assistant patterns, repetition templates, conversational trajectories and underlying constructions.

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

Repetition must not obscure an otherwise understandable conversational intention during classification.

Follow approved cross-label boundaries and priority rules.

Do not invent additional classification rules.

## 15. Independent validation and method audit

After generation, independently review every actual conversation.

Verify:

- Correct UNCLEAR classification.
- Category 4 purity.
- Genuine repetitive disorganisation.
- Failure of relevant context to resolve the meaning.
- Compliance with positive and negative classification rules.
- Actual compliance with the assigned generation method.
- Speaker validity and role consistency.
- Exact schema compliance.
- Unique identifiers.
- Conversational realism and structural diversity.

Then independently verify:

- Exactly 64 accepted records.
- Exactly 8 records satisfying each generation method.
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

### Deliverable A: `UNCLEAR_C04.jsonl`

- Exactly 64 valid JSON objects.
- One JSON object per line.
- Exactly six approved fields.
- No Markdown fences, headings, explanations or additional metadata.

### Deliverable B: `UNCLEAR_C04_audit.csv`

Exactly 64 audit rows, excluding the header, containing:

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

Begin UNCLEAR-C04 generation now.

Generate the complete 64-record JSONL dataset and its separate audit CSV.

Do not proceed to another category.