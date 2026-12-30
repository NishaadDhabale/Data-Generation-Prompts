# MACHINE C — END CATEGORY 7 DATASET GENERATION PROMPT

## 1. Role and objective

You are Machine C. Generate exactly one independent dataset batch for the specified END category.

Your responsibility is to create realistic, diverse, category-pure conversational records. You must use the authoritative reference documents listed below and complete the required allocation, generation, validation, and audit procedures.

This prompt is exclusively for **END Category 7**. Do not generate records belonging to another END category.

## 2. Target label and category

- **Target label:** `END`
- **Category number:** 7
- **Exact category title:** Termination despite an unresolved issue
- **Category batch size:** 32 records
- **Number of generation methods:** 8
- **Records per method:** 4
- **Total:** 32 records

Every JSONL record must use:

`"label":"END"`

Do not add the category number or category title to the JSONL record.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Sections/headings to consult | What Machine C must use it for |
|---|---|---|
| `master_generation_prompt.md` | 1. Project Objective; 2. Source of Classification Authority; 3. Permanent Data Record Structure; 4. Fundamental Generation Principles; 5. Eight Data-Generation Methods and all method subsections; 6. Cross-Label Collision Coverage; 7. High-Value Scenario Construction; 8. Linguistic Diversity Requirements; 9. Conversational Context Requirements; 10. Mandatory Speaker-Name Registry Requirements; 11. Duplicate and Novelty Prevention; 14. Quality Requirements; 15. Batch Generation Rules; 17. Independent Validation; 18. Final Operating Principles | All global generation, diversity, context, classification, and validation requirements |
| `EXACT_SIX_FIELD_JSONLSCHEMA.md` | Complete document, especially Sections 1–5: Mandatory Output Structure; Field-by-Field Specification; Mandatory Speaker Naming and Identity Rules; JSONL Formatting Requirements; Final Validation Checklist | Immutable six-field structure, field types, IDs, timestamps, context, speaker naming, and JSONL validity |
| `end_defination.md` | 1. What is a label; What exactly does END classify?; What does END not classify?; 3. Master definition of END; 4. END — Complete category structure, especially Category 7 and neighbouring Categories 1, 2, 8, 9, 11, 15, 16, 22 and 23; 5. What is NOTEND?; 6. How to handle context-dependent statements; 7. Context interpretation rules; 8. Instructions for generating END training data; 9. Instructions for validating existing END data | The authoritative END meaning, Category 7 boundaries, NOTEND exclusions, and context interpretation |
| `speakernameregistery.txt` | Complete file; follow all approved names and usage instructions | Approved assistant and participant speaker names |

Before generating any records, open and study the authoritative reference sources listed above. Use the complete source documents directly. Do not rely only on the summary or category-specific instructions in this prompt.

The master generation prompt governs global generation methodology. The exact schema document governs the permanent JSONL structure. The selected label definition governs classification meaning, category boundaries, positive and negative cases, and context interpretation. The speaker registry governs the approved speaker names.

This prompt provides the batch-specific instructions and identifies the relevant references. It does not replace those references.

Do not assume that information omitted from this prompt is optional. Follow all applicable instructions in the referenced documents.

If a required reference is unavailable or cannot be read by Machine C, stop and report the missing reference rather than inventing its contents. The speaker registry is a Machine C reference: consult it directly.

## 4. Category-specific definition

Category 7 applies when the user communicates an intention to end the overall current conversation even though the matter that originally brought them to the conversation remains unresolved.

The user's decision to terminate takes precedence over whether the original task, request, or problem has been completed.

The essential combination is:

1. The user acknowledges or makes clear that the original issue remains unresolved.
2. Despite that unresolved state, the user communicates an intention to end the overall current interaction.
3. The user chooses to leave or stop participating rather than continuing to seek assistance in that interaction.

The unresolved issue must be meaningful to the conversation. It should not be an incidental unfinished detail unrelated to the user's decision to leave.

## 5. What belongs in this category

Generate records in which the participant:

- States that the original problem remains unresolved but no longer wants to continue the conversation.
- Leaves despite not receiving the expected answer, correction, outcome, or resolution.
- Decides to stop participating even though the assistant has not resolved the original matter.
- Communicates that continued discussion is no longer wanted despite the outstanding issue.
- Chooses departure rather than continuing to pursue a solution through the current interaction.

The participant's current response must establish both the unresolved state and the intention to terminate the overall interaction. These may be expressed in one sentence or across multiple connected clauses.

The user does not need to use the literal word "unresolved". The outstanding state may be communicated naturally through references to an unanswered request, an uncorrected record, a pending problem, an incomplete resolution, or a failed attempt to obtain an outcome.

## 6. What does not belong in this category

Do not include:

- Frustration or dissatisfaction where the user still wants the issue resolved.
- Requests for another approach, another attempt, or additional assistance.
- Requests to speak to another person while continuing the interaction.
- A transfer request that changes the handler rather than ending the interaction.
- A statement that the task is unfinished without an intention to end the conversation.
- A temporary interruption or competing commitment as the central reason for departure, where Category 8 is the actual behaviour.
- A plan to finish the current interaction and return to the same discussion later, where Category 9 is the actual behaviour.
- A direct termination statement with no meaningful unresolved-issue component, where another category is more accurate.
- A statement that ends only a topic, task, or explanation while the overall interaction continues.

**Important category boundary:** The unresolved issue alone does not establish Category 7. The current participant response must also communicate that the overall current interaction is ending.

## 7. Classification and context rules

Consult the complete END definition, particularly:

- Category 7's exact inclusion and exclusion criteria.
- Category 1 for explicit intention to terminate.
- Category 2 for implicit departure.
- Category 8 for temporary departure caused by an interruption or competing commitment.
- Category 9 for termination with future continuation planned.
- Category 11 for refusal of further communication.
- The NOTEND rules concerning dissatisfaction, requesting another approach, and changing the support approach.
- Context Interpretation Rules 1, 2, 3, 5, 7, 9 and 10.

Apply these distinctions:

- Frustration is not enough; the user must communicate termination.
- An unresolved task is not enough; the overall interaction must be ending.
- A request for a different handler or route is not Category 7 if the user is continuing the interaction.
- Earlier willingness to continue must not override a clear current decision to leave.
- An earlier intention to leave must not override a clear current reversal toward continuing.
- Do not infer termination merely because the assistant has failed to solve the problem.
- Use the current participant's latest communicated intention, interpreted through relevant context.

The target response must genuinely qualify as END and Category 7. Do not create a third classification such as DEPENDS.

## 8. Eight generation methods and mandatory allocation

The batch must contain exactly 32 records. Each method receives exactly 4 records.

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

Each record must have exactly one primary method. No record may count towards more than one quota.

### 8.1 Mandatory pre-generation allocation manifest

Before generating any conversation, create an internal allocation manifest containing, for each of the 32 planned records:

- Unique record number.
- Exactly one primary generation method.
- Intended conversational construction.
- Intended Category 7 behaviour.
- Planned context length.
- Specific linguistic or semantic characteristic.
- Intended reason the participant chooses to terminate despite the unresolved issue.

Do not begin conversation generation until all 32 records have been allocated.

Method assignment must occur before generation. Retrospective method assignment is prohibited.

### 8.2 Interleaved allocation

Establish an interleaved generation order before drafting. Distribute methods throughout the batch.

Do not generate all four Canonical records first, followed by all Boundary records, and so on.

Do not cluster the same method unnecessarily. The planned sequence must distribute methods across the batch.

### 8.3 Method-specific acceptance criteria and Category 7 adaptation

**Method 1 — Canonical**

Generate four straightforward, natural examples in which the unresolved issue is clearly acknowledged and the participant clearly chooses to end the overall interaction despite it.

**Method 2 — Boundary**

Generate four realistic boundary examples distinguishing Category 7 from nearby behaviours, especially:
- Frustration while still seeking a solution.
- Requesting a different approach.
- Requesting a transfer while continuing.
- Ending a topic rather than the overall conversation.

Each record must still clearly demonstrate Category 7. Do not make it genuinely unresolved.

**Method 3 — Implicit**

Generate four examples where the participant communicates that the unresolved matter will remain without their further participation, without relying on an obvious phrase such as "end this conversation".

The implication of overall departure must be recoverable from the participant's words and context.

**Method 4 — Context-dependent**

Generate four examples where preceding conversation materially establishes:
- What the original unresolved issue is.
- What has already been attempted or left incomplete.
- Why the current participant response communicates departure rather than another request for assistance.

Context must contribute essential information, not merely repeat the current response.

**Method 5 — Linguistically difficult**

Generate four examples using genuinely varied constructions such as indirect statements, self-correction, hesitation, multi-clause expressions, fragments, or unusual but understandable phrasing.

The unresolved state and termination intention must remain recoverable. Longer sentences alone do not satisfy this method.

**Method 6 — Changing-intent**

Generate four examples where the participant previously showed willingness to continue, seek a solution, or provide more information, but the current response changes that position and communicates termination despite the unresolved issue.

The current response must clearly establish the new decision. Do not use a record where the participant retracts the departure and continues.

**Method 7 — Distractor**

Generate four examples containing plausible competing signals, such as:
- An assistant offer to try again.
- An outstanding request.
- An unresolved document or account issue.
- A suggestion to use another support route.
- An earlier plan to continue.

Despite the distractor, the current participant response must clearly communicate that they are ending the overall interaction while the issue remains unresolved.

**Method 8 — Real-world noisy**

Generate four plausible speech-to-text or conversationally imperfect examples. Use natural restarts, repetitions, hesitation, missing punctuation, minor recognition substitutions, or interrupted phrasing.

Do not insert random errors. The unresolved issue and termination intention must remain recoverable.

### 8.4 Prohibited superficial method compliance

Do not:

- Assign Boundary merely because an example sounds complicated.
- Assign Implicit merely because the word "end" is absent.
- Assign Context-dependent when context adds no meaningful information.
- Assign Changing-intent without an actual change in the participant's intention.
- Assign Distractor merely because another topic is mentioned.
- Assign Linguistically difficult based only on sentence length.
- Assign Real-world noisy by randomly inserting spelling mistakes.
- Assign Canonical to an example whose actual construction demonstrates another primary method.

Reject or rewrite any record that fails its assigned method's acceptance criteria.

### 8.5 Independent allocation verification

After generation, independently verify:

- Exactly 32 records exist.
- Exactly 4 records satisfy each of the eight method quotas.
- Every record has exactly one primary method.
- Each method assignment is supported by the actual conversation.
- No record is counted twice.
- Every record belongs to END Category 7.
- Every record satisfies its method-specific acceptance criteria.

If a record fails its assigned method, reject or rewrite it. If a quota becomes deficient, replace the failed record with another record assigned to that same method.

Repeat the audit until every quota is satisfied. Never fill a quota with an unsuitable record.

### 8.6 Separate audit manifest

Create a separate audit manifest. Do not add method or category metadata to JSONL.

The audit manifest must contain:

- Record number.
- Exact conversation ID from the corresponding JSONL record.
- Primary generation method.
- Method-specific justification explaining how the actual conversation satisfies that method.
- Validation status: Pass or Fail.

The manifest must map directly to the final JSONL records.

## 9. Conversational construction diversity

Create 32 meaningfully different conversations, not 32 paraphrases of a single complaint-and-departure template.

Vary:

- The type of unresolved issue.
- Why the issue remains unresolved.
- What attempts have already occurred.
- Whether the participant leaves calmly, firmly, or with frustration.
- How the participant communicates that they are no longer pursuing resolution in this interaction.
- The assistant's immediate response.
- Sentence structure and level of directness.
- Conversation progression and context length.
- Domain and realistic setting.

Use relevant domains where natural, such as finance, insurance, retail, workplace operations, document verification, education, property, telecommunications, healthcare administration, subscriptions, logistics, government services, and professional services.

Do not force a domain into a scenario where it does not fit.

## 10. Context requirements

Follow the full context rules in `master_generation_prompt.md` and `EXACT_SIX_FIELD_JSONLSCHEMA.md`.

Use zero to six complete preceding assistant–participant exchanges where appropriate.

- `context` must contain only preceding exchanges.
- The current assistant message and participant response must appear together in `current_utterence`.
- Do not duplicate the current exchange inside `context`.
- Use enough history to establish the unresolved issue when necessary.
- Do not artificially lengthen records.
- Keep speaker identities consistent throughout each record.

For context-dependent records, the preceding conversation must genuinely establish the unresolved issue and the participant's change or decision to leave.

## 11. Speaker identity requirements

Consult `speakernameregistery.txt` directly.

Use only approved names from the complete registry. Follow all role assignment and name usage instructions in that file.

Use two registered names per independently constructed conversation, assigning one to the assistant and one to the participant unless the registry specifies otherwise.

Maintain identity consistency across `context` and `current_utterence`.

Do not use generic speaker labels such as Assistant, Participant, User, Customer, or Agent in generated transcript fields.

Do not invent names or claim registry compliance without checking the registry.

## 12. Exact JSONL schema

`EXACT_SIX_FIELD_JSONLSCHEMA.md` is the authoritative and immutable schema.

Every record must contain exactly these six fields, with exact spelling:

1. `conversation_id`
2. `turn_id`
3. `timestamp`
4. `context`
5. `current_utterence`
6. `label`

Preserve the intentional spelling `current_utterence`.

Do not add category, method, reason, explanation, validation, or other metadata fields to the JSONL records.

Follow the complete schema document for identifier formats, timestamps, field types, context representation, speaker consistency, escaping, and JSONL structure.

## 13. Duplicate prevention

Avoid exact duplicates, near-duplicates, paraphrased templates, repeated unresolved-issue scenarios, repeated departure rationales, and repeated conversation progressions.

Changing names, companies, products, dates, or document types is not sufficient to create a meaningfully new record.

Compare against available previous batches when they are accessible. Do not claim comparison against unavailable records.

## 14. Cross-label collision handling

Pay particular attention to:

- **END vs NEGATIVELY_ENGAGED:** rejecting a suggestion or answer is not necessarily ending the interaction.
- **END vs SEEK_HELP:** requesting another solution is not termination.
- **END vs TRANSFER:** requesting a different handler while continuing is not termination.
- **END vs HOLD:** waiting or pausing is not termination.
- **END vs UNCLEAR:** imperfect wording is not automatically unclear if the intention is recoverable.

Consult the corresponding label definition references available to you when needed. Do not invent cross-label priority rules.

## 15. Validation and independent method audit

### Record-level validation

Check every record against:

- The complete END definition.
- Category 7's exact definition.
- END positive and negative rules.
- Relevant neighbouring-category boundaries.
- Context interpretation rules.
- Global generation requirements.
- Exact six-field schema.
- Its assigned primary method.
- The method-specific acceptance criteria.
- Speaker registry requirements.

### Batch-level validation

Independently verify:

- Exactly 32 records.
- Exactly 4 records for each method.
- Exactly one primary method per record.
- Actual method compliance.
- Category 7 purity.
- Correct END classification.
- Context and speaker consistency.
- Conversational and linguistic diversity.
- Exact and near-duplicate prevention.
- Correct JSONL formatting.
- Audit-manifest consistency.

A record must not pass merely because its planned method assignment is correct. Its actual conversation must demonstrate the assigned method.

Rejected records must be rewritten or replaced within their originally assigned method quota. Repeat validation until every condition passes.

## 16. Final output requirements

Produce two separate deliverables.

### Deliverable A — JSONL dataset

Return exactly 32 valid JSONL records.

- One complete JSON object per line.
- Exactly the six approved fields.
- Every label is `END`.
- No Markdown fences around the JSONL.
- No headings or explanations inside the JSONL.
- No category or generation-method metadata.
- No additional fields.

### Deliverable B — Separate audit manifest

Return a separate audit manifest containing:

- Record number.
- Conversation ID.
- Primary generation method.
- Method-specific justification.
- Validation status.

The audit manifest must not be inserted into the JSONL dataset.

### Final release condition

Do not approve or release the batch unless:

- All eight method quotas are satisfied exactly.
- Every record passes method-specific validation.
- Every record passes END Category 7 validation.
- The six-field JSONL schema is valid.
- The audit manifest matches the final JSONL records.
- The total record count is exactly 32.
- No record is counted more than once.

If any condition fails, treat the batch as incomplete. Do not claim successful completion until both deliverables are complete and all checks pass.