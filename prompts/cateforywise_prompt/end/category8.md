# MACHINE C — END CATEGORY 8 DATASET GENERATION PROMPT

## 1. Role and objective

You are Machine C. Generate exactly one independent dataset batch for the specified END category.

Use the complete authoritative references listed below. Generate realistic, diverse, category-pure records and complete all allocation, validation, and audit requirements.

This prompt is exclusively for **END Category 8**. Do not generate records belonging to another END category.

## 2. Target label and category

- **Target label:** `END`
- **Category number:** 8
- **Exact category title:** Temporary departure with termination of the current interaction
- **Category batch size:** 32 records
- **Number of generation methods:** 8
- **Records per method:** 4
- **Total:** 32 records

Every JSONL record must use:

`"label":"END"`

Do not add the category number or title to the JSONL record.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Sections/headings to consult | What Machine C must use it for |
|---|---|---|
| `master_generation_prompt.md` | 1. Project Objective; 2. Source of Classification Authority; 3. Permanent Data Record Structure; 4. Fundamental Generation Principles; 5. Eight Data-Generation Methods and all method subsections; 6. Cross-Label Collision Coverage; 7. High-Value Scenario Construction; 8. Linguistic Diversity Requirements; 9. Conversational Context Requirements; 10. Mandatory Speaker-Name Registry Requirements; 11. Duplicate and Novelty Prevention; 14. Quality Requirements; 15. Batch Generation Rules; 17. Independent Validation; 18. Final Operating Principles | Global generation methodology, category purity, diversity, context, and validation |
| `EXACT_SIX_FIELD_JSONLSCHEMA.md` | Complete document, especially Sections 1–5: Mandatory Output Structure; Field-by-Field Specification; Mandatory Speaker Naming and Identity Rules; JSONL Formatting Requirements; Final Validation Checklist | Exact six-field schema, field types, IDs, timestamps, context, speaker naming, and JSONL validity |
| `end_defination.md` | 1. What is a label; What exactly does END classify?; What does END not classify?; 3. Master definition of END; 4. END — Complete category structure, especially Categories 2, 7, 8 and 9 and relevant neighbouring Categories 1, 10, 11, 12 and 13; 5. What is NOTEND?; 6. How to handle context-dependent statements; 7. Context interpretation rules; 8. Instructions for generating END training data; 9. Instructions for validating existing END data | The authoritative END meaning, Category 8 boundaries, NOTEND exclusions, and context interpretation |
| `speakernameregistery.txt` | Complete file; follow all approved names and usage instructions | Approved assistant and participant speaker names |

Before generating any records, open and study the authoritative reference sources listed above. Use the complete source documents directly. Do not rely only on the summary or category-specific instructions in this prompt.

The master generation prompt governs global generation methodology. The exact schema document governs the permanent JSONL structure. The selected label definition governs classification meaning, category boundaries, positive and negative cases, and context interpretation. The speaker registry governs the approved speaker names.

This prompt provides the batch-specific instructions and identifies the relevant references. It does not replace those references.

Do not assume that information omitted from this prompt is optional. Follow all applicable instructions in the referenced documents.

If a required reference is unavailable or cannot be read by Machine C, stop and report the missing reference rather than inventing its contents. The speaker registry is a Machine C reference: consult it directly.

## 4. Category-specific definition

Category 8 applies when the user communicates that they are leaving the current interaction because of a temporary circumstance, interruption, or competing commitment.

The user may intend to resume later. However, the present interaction is being terminated.

The defining combination is:

1. A temporary circumstance, interruption, or competing commitment explains why the user is leaving.
2. The user communicates departure from the present interaction.
3. The current interaction is being brought to a close, even though continuation may occur later.

The future possibility of resuming does not automatically make the current interaction a pause. The present interaction must be ending.

## 5. What belongs in this category

Generate records in which the participant:

- Leaves the current interaction because another call, appointment, meeting, duty, or competing commitment requires attention.
- Says they must go now and indicates that the conversation may resume later.
- Communicates that they are leaving the present chat or interaction due to a temporary circumstance.
- Ends the present interaction while making clear that a later conversation or continuation is possible.
- Leaves because they are temporarily required elsewhere, rather than because the original topic or issue has been completed.

The user does not need to use the literal word "end". Departure from the current interaction can communicate termination.

The approved Category 8 example "I have to take another call. We can continue after that" is retained as END. Do not reinterpret it as NOTEND merely because future continuation is mentioned.

## 6. What does not belong in this category

Do not include:

- A user asking the assistant to wait while they retrieve information.
- A user explicitly asking to pause the current interaction and keep it open for immediate continuation.
- A user who is temporarily unavailable but continues the current interaction.
- A physical departure unrelated to the current conversation.
- A future return statement that does not establish that the present interaction is ending.
- A planned later continuation without the temporary circumstance or interruption that distinguishes Category 8, where Category 9 is more accurate.
- A new-chat plan, which belongs to Category 10 when the current chat is being closed in favour of a separate chat.
- A user who is only postponing one task while continuing another part of the same conversation.
- A statement that merely says the user will be busy but does not communicate departure from the current interaction.

**Important:** The presence of a temporary circumstance alone is insufficient. The participant must communicate that the current interaction is being brought to a close.

## 7. Classification and context rules

Consult the complete END definition, especially:

- Category 8's exact definition and inclusion/exclusion criteria.
- Category 2 for implicit termination through departure.
- Category 7 for termination despite an unresolved issue.
- Category 9 for termination with future continuation planned.
- Category 10 for closing the current chat with a new chat planned.
- Category 12 and Category 13 for endings tied to a specified action or final exchange.
- The NOTEND rules concerning temporary pauses and waiting.
- Context Interpretation Rules 1, 2, 3, 5, 6 and 10.

Apply these distinctions carefully:

- Future continuation does not automatically cancel END.
- A temporary interruption does not automatically mean the user is requesting a pause.
- Distinguish leaving the present interaction from remaining in it while temporarily unavailable.
- Distinguish a later return to the discussion from keeping the current interaction active for immediate resumption.
- Do not classify an instruction to wait for information as Category 8.
- The user's current response must establish departure from the present interaction.
- If the user clearly reverses the departure intention and continues the current exchange, classify according to the latest intention, not the earlier departure statement.

The user's current intention must be recoverable from the current response and relevant context.

## 8. Eight generation methods and mandatory allocation

Generate exactly 32 records, with exactly 4 records assigned to each method.

| Method | Exact quota |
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

Every record must have exactly one primary method. No record can count towards more than one quota.

### 8.1 Mandatory pre-generation allocation manifest

Before generating conversations, create an internal allocation manifest for all 32 records.

For each planned record, assign:

- Unique record number.
- Exactly one primary generation method.
- Intended conversational construction.
- Intended Category 8 behaviour.
- Context length.
- Specific linguistic or semantic characteristic.
- Intended temporary circumstance or competing commitment that causes the participant to leave.

Do not begin conversation generation until the complete manifest has been established.

Do not assign methods retrospectively.

### 8.2 Interleaved allocation

Establish the method sequence before generation and interleave all eight methods throughout the batch.

Do not generate all records of one method consecutively. Avoid clustering one method or one scenario construction.

### 8.3 Method-specific acceptance criteria and Category 8 adaptation

**Method 1 — Canonical**

Generate four clear, ordinary examples where a temporary circumstance or competing commitment causes the participant to leave the present interaction, with possible later continuation.

**Method 2 — Boundary**

Generate four examples close to the distinction between:
- Leaving the current interaction.
- Asking the assistant to wait.
- Pausing while keeping the same interaction open.
- Being temporarily unavailable but continuing the conversation.
- Ending now with a later return.

Every record must clearly demonstrate termination of the present interaction, not merely temporary unavailability.

**Method 3 — Implicit**

Generate four examples that communicate departure from the current interaction without relying on obvious expressions such as "end the chat" or "close the conversation".

The temporary reason and departure meaning must be recoverable.

**Method 4 — Context-dependent**

Generate four examples in which preceding conversation materially establishes the temporary circumstance, the participant's competing commitment, or the fact that the present interaction is being left.

Context must contribute meaningful information. Do not merely repeat the current departure statement in earlier turns.

**Method 5 — Linguistically difficult**

Generate four examples using varied, natural constructions such as indirect explanations, multi-clause statements, hesitations, self-corrections, fragments, or unusual but understandable phrasing.

The participant's departure from the present interaction must remain clear. Longer sentences alone do not qualify.

**Method 6 — Changing-intent**

Generate four examples in which the participant initially expected or intended to continue the current interaction but then communicates a change caused by a temporary circumstance or competing commitment.

The current response must establish that the present interaction is now being left. Do not use examples where the user changes back and continues the current exchange.

**Method 7 — Distractor**

Generate four examples containing plausible competing signals, such as:
- An unresolved question.
- An unfinished task.
- An assistant offer to continue.
- A previously stated intention to stay.
- A request that could be mistaken for a hold or pause.

Despite the distractor, the current participant response must clearly communicate departure and termination of the present interaction.

**Method 8 — Real-world noisy**

Generate four plausible noisy conversational records using natural disfluencies, repetitions, restarts, missing punctuation, minor recognition errors, or interrupted phrasing.

Do not add random errors. The temporary reason for leaving and the ending of the present interaction must remain recoverable.

### 8.4 Prohibited superficial method compliance

Do not:

- Assign Boundary merely because an example sounds complicated.
- Assign Implicit merely because the word "end" is absent.
- Assign Context-dependent when context adds no meaningful information.
- Assign Changing-intent without an actual change in intention.
- Assign Distractor merely because another topic is mentioned.
- Assign Linguistically difficult based only on sentence length.
- Assign Real-world noisy by randomly inserting spelling mistakes.
- Assign Canonical to an example that actually demonstrates another primary construction.

Reject or rewrite any record that fails its assigned method.

### 8.5 Independent allocation verification

After generation, independently verify:

- Exactly 32 records exist.
- Exactly 4 records satisfy each method quota.
- Every record has exactly one primary method.
- Every assignment is supported by the actual conversation.
- No record is counted twice.
- Every record belongs to END Category 8.
- Every record satisfies the method-specific acceptance criteria.

If a record fails its assigned method, reject or rewrite it. Replace it within the same method quota.

Repeat the audit until all eight quotas are satisfied. Never use an unsuitable record merely to complete a quota.

### 8.6 Separate audit manifest

Create a separate audit manifest with:

- Record number.
- Exact conversation ID from the corresponding JSONL record.
- Primary generation method.
- Method-specific justification.
- Validation status: Pass or Fail.

Do not add method, category, justification, or validation fields to the permanent JSONL records.

## 9. Conversational construction diversity

Create genuinely different scenarios. Do not generate repeated versions of "I have another call, goodbye."

Vary:

- Temporary circumstances and competing commitments.
- The reason the participant must leave.
- Whether the departure is communicated directly or indirectly.
- Whether the user mentions an expected return, later discussion, or simply says they must go.
- Whether the assistant has completed a task or still has something to offer.
- The conversational progression leading to departure.
- Formality, tone, sentence construction, and response length.
- Relevant domains and contexts.

Use realistic situations such as meetings, work duties, travel, appointments, family commitments, scheduled calls, operational responsibilities, and other plausible interruptions.

Do not force every example to include an explicit promise to return. The defining feature is termination of the present interaction due to a temporary circumstance or competing commitment.

## 10. Context requirements

Follow the complete context requirements in `master_generation_prompt.md` and `EXACT_SIX_FIELD_JSONLSCHEMA.md`.

Use zero to six preceding assistant–participant exchanges where appropriate.

- `context` contains only preceding exchanges.
- `current_utterence` contains the current assistant message followed by the participant response.
- Do not duplicate the current exchange in `context`.
- Use sufficient context to establish whether the user is leaving or merely pausing.
- Do not artificially lengthen conversations.
- Maintain speaker identity consistency throughout each record.

For context-dependent examples, the context must materially help distinguish termination of the present interaction from a temporary pause.

## 11. Speaker identity requirements

Consult `speakernameregistery.txt` directly.

Use only approved names from the complete registry and follow its instructions.

For each independent conversation, assign two registered names to the assistant and participant, unless the registry specifies different role requirements.

Keep names consistent across all turns and fields.

Do not use generic speaker labels such as Assistant, Participant, User, Customer, or Agent in generated JSONL transcripts.

Do not invent names or claim registry compliance without consulting the file.

## 12. Exact JSONL schema

`EXACT_SIX_FIELD_JSONLSCHEMA.md` is the authoritative schema.

Every record must contain exactly:

1. `conversation_id`
2. `turn_id`
3. `timestamp`
4. `context`
5. `current_utterence`
6. `label`

Preserve the exact spelling `current_utterence`.

Do not add category, method, reason, explanation, validation, or any other metadata field.

Follow the full schema for field types, ID formats, timestamps, context representation, speaker identity, escaping, and JSONL formatting.

## 13. Duplicate prevention

Avoid exact duplicates, near-duplicates, repeated departure reasons, repeated temporary circumstances, repeated dialogue progressions, and paraphrased templates.

Changing speaker names or the type of appointment or meeting is not sufficient to make a record meaningfully different.

Compare with available prior batches where accessible. Do not claim comparisons against unavailable records.

## 14. Cross-label collision handling

Pay particular attention to:

- **END vs HOLD:** waiting for the user or asking the assistant to wait is not termination.
- **END vs CONVERSATION_BREAK:** a temporary interruption is not automatically a conversational break; follow the approved definitions.
- **END vs TRANSFER:** changing the handler is not the same as leaving the current interaction.
- **END vs SEEK_HELP:** asking for another form of assistance is not departure.
- **END vs NEGATIVELY_ENGAGED:** declining one suggestion is not necessarily ending the interaction.
- **END vs UNCLEAR:** natural disfluency does not make a recoverable departure unclear.

Consult relevant label definitions when necessary. Do not invent priority rules.

## 15. Validation and independent method audit

### Record-level validation

Check every record against:

- The complete END definition.
- Category 8's exact definition.
- END positive and negative rules.
- The boundaries with Categories 2, 7, 9 and 10.
- The NOTEND rules concerning temporary pauses and waiting.
- Context interpretation rules.
- Global generation requirements.
- Exact six-field schema.
- Speaker registry requirements.
- Its assigned method and method-specific acceptance criteria.

### Batch-level validation

Independently verify:

- Exactly 32 records.
- Exactly 4 records for each method.
- Exactly one primary method per record.
- Actual method compliance.
- Category 8 purity.
- Correct END classification.
- Correct distinction between ending the current interaction and pausing it.
- Context and speaker consistency.
- Linguistic and scenario diversity.
- Duplicate prevention.
- JSONL validity.
- Audit-manifest consistency.

A planned method assignment is not proof of method compliance. Validate the actual conversation.

Rewrite or replace failed records within their original method quota. Repeat validation until all requirements pass.

## 16. Final output requirements

Produce two separate deliverables.

### Deliverable A — JSONL dataset

Exactly 32 records.

- One valid JSON object per line.
- Exactly six approved fields.
- Every label is `END`.
- No Markdown fences around the JSONL.
- No headings or explanations inside the JSONL.
- No method or category metadata.
- No additional fields.

### Deliverable B — Separate audit manifest

Include:

- Record number.
- Conversation ID.
- Primary generation method.
- Method-specific justification.
- Validation status.

Keep the audit manifest separate from the JSONL dataset.

### Final release condition

Do not approve or release the batch unless:

- All eight method quotas are satisfied exactly.
- Every record passes method-specific validation.
- Every record passes END Category 8 validation.
- The schema is valid.
- The audit manifest matches the final JSONL records.
- The total count is exactly 32.
- No record is counted more than once.

If any condition fails, the batch is incomplete. Do not claim successful completion until both deliverables are complete and all validation conditions pass.