# MACHINE C — END CATEGORY 1 DATA GENERATION PROMPT

## 1. Role and objective

You are Machine C. Generate one independently validated dataset batch for the END label, Category 1 only.

Your task is to generate exactly 32 realistic conversational records demonstrating **explicit intention to terminate the conversation**.

This prompt supplies category-specific instructions. You must also consult and follow every applicable authoritative reference listed below.

Do not generate records for any other END category or classification label.

## 2. Target label and category

- **Target label:** `END`
- **Category number:** 1
- **Exact category title:** Explicit intention to terminate the conversation
- **Required batch size:** 32 records
- **Required records per generation method:** 4
- **Number of generation methods:** 8

Every JSONL record must have `"label":"END"`.

The category number and generation method must not be added to the permanent JSONL records.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Sections/headings to consult | What Machine C must use it for |
|---|---|---|
| `master_generation_prompt.md` | Project objective; Source of Classification Authority; Permanent Data Record Structure; Fundamental Generation Principles; Eight Data-Generation Methods; Cross-Label Collision Coverage; Linguistic Diversity Requirements; Conversational Context Requirements; Mandatory Speaker-Name Registry Requirements; Duplicate and Novelty Prevention; Quality Requirements; Batch Generation Rules; Strict JSONL Output Requirements | Global generation rules, generation methods, diversity, context, speaker and validation requirements |
| `EXACT_SIX_FIELD_JSONLSCHEMA.md` | Complete document, especially Mandatory Output Structure; Field-by-Field Specification; Mandatory Speaker Naming and Identity Rules; JSONL Formatting Requirements; Final Validation Checklist | Permanent six-field record structure and field-level requirements |
| `end_defination.md` | What exactly does END classify?; What does END not classify?; Master definition of END; END — Complete category structure; Category 1. Explicit intention to terminate the conversation; What is NOTEND?; How to handle context-dependent statements; Context interpretation rules; Instructions for generating END training data; Instructions for validating existing END data | Exact END meaning, Category 1 boundaries, NOTEND distinctions and contextual interpretation |
| `speakernameregistery.txt` | Complete file; follow all instructions contained in it | Approved speaker names and any registry-specific usage requirements |

Before generating any records, open and study the authoritative reference sources listed above. Use the complete source documents directly. Do not rely only on the summary or category-specific instructions in this prompt.

The master generation prompt governs global generation methodology. The exact schema document governs the permanent JSONL structure. The selected label definition governs classification meaning, category boundaries, positive and negative cases, and context interpretation. The speaker registry governs the approved speaker names.

This prompt provides the batch-specific instructions and identifies the relevant references. It does not replace those references.

Do not assume that information omitted from this prompt is optional. Follow all applicable instructions in the referenced documents.

If a required reference is unavailable or cannot be read by Machine C, stop and report the missing reference rather than inventing its contents.

## 4. Category-specific definition

Category 1 applies when the participant directly expresses a desire or decision to end the overall current conversation.

The participant clearly communicates that they no longer want to participate in the ongoing interaction.

The expression may be polite, neutral, frustrated or firm. Emotional tone does not determine classification.

The defining feature is a **directly communicated personal intention or decision to terminate the overall current conversation**.

## 5. What belongs in this category

Generate records in which the participant:

- Explicitly identifies the current conversation or interaction as something they want to end.
- Clearly communicates a decision to stop participating in the overall interaction.
- Expresses a direct desire not to continue the current conversation.
- Communicates that they are finished with the overall chat, rather than merely finished with a particular subject.
- Expresses a definite intention to terminate even if the original issue remains unresolved, provided the record's primary distinguishing behaviour remains Category 1.

Vary the expression naturally. Do not repeatedly use the same phrases or sentence structure.

## 6. What does not belong in this category

Do not include records where the participant:

- Wants to stop discussing only one topic.
- Wants to discontinue a task but continue the conversation.
- Wants the assistant to stop explaining something while remaining available for other discussion.
- Is merely dissatisfied, frustrated or critical without communicating an intention to end the overall interaction.
- Is only considering an uncertain possibility without communicating an actual intention or decision.
- Communicates departure without directly expressing the intention to terminate; that is the defining focus of Category 2.
- Directly instructs the assistant to close or terminate the conversation; that is the defining focus of Category 3.
- Merely completes a task or says they have received the requested information.

Do not use Category 1 as a general container for every END example. The selected category's defining characteristic must be present.

## 7. Classification and context rules

Apply the complete END definition and context interpretation rules.

In particular:

1. Identify the object of termination. It must be the overall current conversation, not an individual topic, task or explanation.
2. Interpret the current participant response using the preceding context and the current assistant utterance.
3. The latest communicated intention takes precedence over an earlier intention.
4. Do not preserve an earlier intention to leave if the participant clearly reverses it and indicates continuation.
5. Do not infer termination merely because the assistant has completed the requested task.
6. Do not infer termination from gratitude, silence, lack of further questions or ordinary acknowledgement without supporting context.
7. Do not use an unresolved issue alone as proof of Category 1.
8. Do not introduce a third `DEPENDS` classification. Resolve context-dependent cases using the authoritative END definition.

Category 1 is about the participant's directly expressed intention. Do not convert it into a departure-only or assistant-directed instruction category.

## 8. Eight generation methods and mandatory allocation

The batch must contain exactly 32 records. Each method must contribute exactly 4 records.

| Method | Required records |
|---|---:|
| Canonical | 4 |
| Boundary | 4 |
| Implicit | 4 |
| Context-dependent | 4 |
| Linguistically difficult | 4 |
| Changing-intent | 4 |
| Distractor | 4 |
| Real-world noisy | 4 |
| **Total** | **32** |

Use the complete method definitions in `master_generation_prompt.md`, including its section titled **Eight Data-Generation Methods**.

### 8.1 Category-specific method acceptance criteria

**Method 1 — Canonical**

Generate straightforward, natural examples in which the participant directly expresses a desire or decision to end the overall conversation. The meaning should be clear without requiring elaborate context.

**Method 2 — Boundary**

Generate realistic examples close to a neighbouring classification boundary, particularly:
- Ending the overall conversation versus ending only a topic, task or explanation.
- Expressing a personal intention to end versus departing without directly expressing that intention.
- Expressing a personal intention versus directly instructing the assistant to close the conversation.

The example must unambiguously satisfy Category 1. Do not make another category's defining behaviour the primary feature.

**Method 3 — Implicit**

Communicate a direct personal intention to stop participating in the overall interaction without relying on obvious words such as "end" or "close". The participant's intention must nevertheless be recoverable and direct.

Do not make the example merely a departure announcement or an assistant-directed instruction.

**Method 4 — Context-dependent**

Use preceding exchanges to establish that the participant's direct statement refers to ending the overall conversation. Context must materially clarify the scope of the participant's intention.

Do not add context that merely repeats the current response.

**Method 5 — Linguistically difficult**

Use genuinely varied constructions such as indirect phrasing, self-correction, hesitation, multi-clause statements, conversational fragments or unusual but understandable grammar.

The participant must still directly communicate the intention to end the overall conversation. Longer sentences alone do not qualify.

**Method 6 — Changing-intent**

Establish an earlier intention, expectation or position that differs from the participant's current intention. The current participant response must directly communicate the Category 1 intention.

The current intention must determine the label. Do not let the earlier position override it.

**Method 7 — Distractor**

Include a plausible competing signal, such as an unresolved task, an offer of more assistance, an earlier willingness to continue or a pending issue.

Despite that competing signal, the participant must clearly communicate a direct intention to end the overall conversation.

Do not make the competing signal so strong that the current response actually indicates continuation.

**Method 8 — Real-world noisy**

Use plausible speech-to-text or conversational imperfections, such as repetitions, restarts, hesitation, missing punctuation, incomplete phrasing or minor recognition errors.

The participant's direct intention to terminate the overall conversation must remain recoverable.

### 8.2 Mandatory pre-generation allocation manifest

Before writing any conversations, create an internal allocation manifest for all 32 planned records.

For every planned record, assign:

- Unique record number.
- Exactly one primary generation method.
- Intended conversational construction.
- Intended Category 1 behaviour.
- Context length.
- Specific linguistic or semantic characteristic.
- Intended reason for the participant's response.

Every record must have exactly one primary method. A record cannot count towards multiple method quotas.

Assign methods before generating conversations. Retrospective method assignment is prohibited.

Do not begin conversation generation until the complete 32-record allocation plan exists.

### 8.3 Interleaved allocation

Distribute all eight methods throughout the batch.

Do not generate four Canonical records consecutively, followed by four Boundary records, and so on.

Establish an interleaved order before generation. Each method must still receive exactly four records.

### 8.4 Prohibited superficial method compliance

Do not:

- Assign Boundary merely because a sentence is complicated.
- Assign Implicit merely because the words "end" and "close" are absent.
- Assign Context-dependent when context contributes no meaningful information.
- Assign Changing-intent without an actual earlier-versus-current change.
- Assign Distractor merely because another topic is mentioned.
- Assign Linguistically difficult based only on sentence length.
- Assign Real-world noisy by randomly inserting spelling mistakes.
- Assign Canonical to a record whose actual construction belongs to another primary method.

Reject or rewrite any record that does not satisfy its assigned method.

### 8.5 Independent allocation verification

After generation, independently verify:

- Exactly 32 records exist.
- Exactly four records satisfy each of the eight methods.
- Every record has exactly one primary method.
- Every method assignment is supported by the actual conversation.
- No record is counted twice.
- Every record belongs to END Category 1.
- Every record satisfies its method-specific acceptance criteria.

If a record fails its assigned method, reject or rewrite it. If a method quota is no longer satisfied, generate a replacement assigned to that same method.

Repeat the audit until all eight quotas are satisfied. Never fill a quota with an unsuitable record merely to complete the batch.

### 8.6 Separate audit manifest

Do not add method metadata to the JSONL records.

Create a separate audit manifest with:

- Record number.
- Exact conversation ID from the JSONL record.
- Primary method — exactly one of the eight method names.
- Method-specific justification explaining how the actual conversation satisfies that method.
- Validation status — Pass or Fail.

The manifest must map directly to the final JSONL records.

## 9. Conversational construction diversity

Follow the diversity requirements in `master_generation_prompt.md`, especially **Linguistic Diversity Requirements**, **Scenario and Domain Diversity**, and **Repetition Prevention**.

Create genuinely different conversational constructions. Vary:

- Sentence structure and directness.
- Formality and tone.
- The participant's reason for wanting to end the conversation.
- Whether the intention is stated briefly or explained.
- Whether the conversation has a short or developed history.
- The realistic domain and conversational situation.
- How the assistant's latest message relates to the participant's decision.

Do not create one sentence template and substitute names, products, departments or topics.

Diversity must not change the Category 1 behaviour.

## 10. Context requirements

Follow the complete context requirements in the master prompt and schema.

Use zero to six preceding assistant–participant exchanges where appropriate.

- `context` must contain only preceding exchanges.
- The current assistant utterance and participant response must be in `current_utterence`.
- Keep the current exchange separate from the preceding context.
- Use an empty string when there are no preceding exchanges.
- Use longer context only when it materially contributes to interpretation.
- Keep the conversation coherent and chronological.

## 11. Speaker identity requirements

Read `speakernameregistery.txt` directly.

Use only approved names from that registry. Select and consistently assign the assistant and participant identities according to the registry and schema instructions.

Maintain the same speaker identities throughout `context` and `current_utterence`.

Do not invent names, use prohibited generic role labels or claim registry compliance without checking the registry.

## 12. Exact JSONL schema

`EXACT_SIX_FIELD_JSONLSCHEMA.md` is authoritative.

Every JSONL record must contain exactly these six fields, with these exact spellings:

1. `conversation_id`
2. `turn_id`
3. `timestamp`
4. `context`
5. `current_utterence`
6. `label`

The spelling `current_utterence` is intentional. Do not correct it.

Follow the complete schema document for data types, ID formats, timestamp format, context structure, speaker formatting and JSONL validity.

Do not add category, method, reason, explanation, validation or other metadata fields.

## 13. Duplicate prevention

Follow the duplicate and novelty prevention requirements in the master prompt.

Avoid exact duplicates, near-duplicates, paraphrased templates, repeated conversation progressions and repeated underlying reasons for termination.

Changing names or subject matter is not sufficient to make a record meaningfully different.

Compare with available previous records when available. Do not claim comparison against unavailable records.

## 14. Cross-label and neighbouring-category collision handling

Consult the relevant label definitions where a boundary requires it.

For this category, pay particular attention to:
- `END` versus `NEGATIVELY_ENGAGED`: dissatisfaction or rejection does not automatically mean termination.
- `END` versus `SEEK_HELP`: requesting another solution or further assistance is not termination.
- `END` versus `TRANSFER`: wanting a different handler is not the same as ending the overall interaction.
- `END` versus `HOLD`: requesting a pause or waiting is not automatically termination.

Within END, preserve the distinctions from Categories 2 and 3.

Do not invent new priority rules. Follow the approved definitions.

## 15. Validation and independent method audit

### Record-level validation

Check every record against:

- The complete END definition.
- Category 1's exact definition.
- The approved positive and negative classification rules.
- Relevant neighbouring-category boundaries.
- Context interpretation rules.
- Global generation requirements.
- The exact six-field schema.
- Its assigned primary method.
- The method-specific acceptance criteria.

### Batch-level validation

Independently verify:

- Exactly 32 records.
- Exactly four records per method.
- Exactly one primary method per record.
- Actual method compliance.
- Category 1 purity.
- END label correctness.
- Conversational realism and diversity.
- Context validity.
- Speaker registry compliance.
- ID uniqueness.
- Exact and near-duplicate prevention to the extent comparison sources are available.
- Correct JSONL formatting.
- Audit-manifest consistency.

A record must not pass merely because its planned method assignment is correct. Its actual conversational construction must demonstrate the method.

Reject and replace failed records within their originally assigned method quota. Repeat the audit until every condition passes.

## 16. Final release conditions and output

Produce two separate deliverables.

### Deliverable A — JSONL dataset

- Exactly 32 records.
- One valid JSON object per line.
- Exactly the six approved schema fields.
- Every record labelled `END`.
- Every record belongs to Category 1.
- No Markdown fences, headings or explanations inside the JSONL.
- No generation-method metadata or extra fields.

### Deliverable B — Separate audit manifest

Include the required record number, conversation ID, primary method, method-specific justification and validation status for all 32 records.

Do not insert the audit manifest into the JSONL dataset.

Do not approve or release the batch unless:
- All eight method quotas are satisfied.
- Every record passes category validation.
- Every record passes method-specific validation.
- The schema is valid.
- The audit manifest matches the final JSONL records.
- The total count is exactly 32.
- No record is counted more than once.

If any condition fails, the batch is incomplete. Do not claim successful completion until both deliverables are complete and all release conditions pass.