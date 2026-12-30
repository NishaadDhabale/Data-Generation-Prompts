# MACHINE C — END CATEGORY 2 DATA GENERATION PROMPT

## 1. Role and objective

You are Machine C. Generate one independently validated dataset batch for the END label, Category 2 only.

Generate exactly 32 realistic conversational records demonstrating **implicit termination through departure**.

Do not generate records for any other END category or classification label.

## 2. Target label and category

- **Target label:** `END`
- **Category number:** 2
- **Exact category title:** Implicit termination through departure
- **Required batch size:** 32 records
- **Required records per generation method:** 4
- **Number of generation methods:** 8

Every JSONL record must have `"label":"END"`.

Do not add the category number or generation method to the permanent JSONL records.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Sections/headings to consult | What Machine C must use it for |
|---|---|---|
| `master_generation_prompt.md` | Project objective; Source of Classification Authority; Permanent Data Record Structure; Fundamental Generation Principles; Eight Data-Generation Methods; Cross-Label Collision Coverage; Linguistic Diversity Requirements; Conversational Context Requirements; Mandatory Speaker-Name Registry Requirements; Duplicate and Novelty Prevention; Quality Requirements; Batch Generation Rules; Strict JSONL Output Requirements | Global generation rules, method definitions, diversity, context, speaker and validation requirements |
| `EXACT_SIX_FIELD_JSONLSCHEMA.md` | Complete document, especially Mandatory Output Structure; Field-by-Field Specification; Mandatory Speaker Naming and Identity Rules; JSONL Formatting Requirements; Final Validation Checklist | Permanent six-field record structure and field-level requirements |
| `end_defination.md` | What exactly does END classify?; What does END not classify?; Master definition of END; END — Complete category structure; Category 2. Implicit termination through departure; What is NOTEND?; How to handle context-dependent statements; Context interpretation rules; Instructions for generating END training data; Instructions for validating existing END data | Exact END meaning, Category 2 boundaries, NOTEND distinctions and contextual interpretation |
| `speakernameregistery.txt` | Complete file; follow all instructions contained in it | Approved speaker names and any registry-specific usage requirements |

Before generating any records, open and study the authoritative reference sources listed above. Use the complete source documents directly. Do not rely only on the summary or category-specific instructions in this prompt.

The master generation prompt governs global generation methodology. The exact schema document governs the permanent JSONL structure. The selected label definition governs classification meaning, category boundaries, positive and negative cases, and context interpretation. The speaker registry governs the approved speaker names.

This prompt provides the batch-specific instructions and identifies the relevant references. It does not replace those references.

Do not assume that information omitted from this prompt is optional. Follow all applicable instructions in the referenced documents.

If a required reference is unavailable or cannot be read by Machine C, stop and report the missing reference rather than inventing its contents.

## 4. Category-specific definition

Category 2 applies when the participant communicates that they are leaving or withdrawing from the present interaction without necessarily using explicit words such as "end" or "close".

The intended termination is conveyed through a statement about departure or non-participation.

The defining feature is that **departure from the current interaction communicates that the participant's present participation is ending**.

## 5. What belongs in this category

Generate records where the participant:

- Communicates that they are leaving the current interaction.
- Indicates that their participation in the present conversation is ending.
- Communicates departure, signing off, going offline or no longer responding in a way that establishes the current interaction is concluding.
- Uses a departure statement whose meaning is clear from the current assistant message or preceding context.
- Does not need to use explicit termination words for the departure to communicate the ending.

The category can include direct departure statements, but the primary classification feature must be departure or withdrawal from the present interaction rather than an explicit statement of a desire to end the conversation.

## 6. What does not belong in this category

Do not include records where the participant:

- Is merely going somewhere physically but intends to continue the conversation.
- Is taking a short break and explicitly intends to resume the same current interaction.
- Asks the assistant to wait while they retrieve information.
- Mentions departure in an unrelated context.
- Directly states a personal desire or decision to end the conversation without departure being the primary expression; that is Category 1.
- Directly instructs the assistant to close or terminate the conversation; that is Category 3.
- Makes future continuation or a planned later return the central feature, where that would make Category 8 or Category 9 the defining category.

**Important approved boundary:** The END definition includes the previously approved example, "Keep this chat open. I'll come back tomorrow and continue here," as END. Preserve this decision if constructing a genuinely matching scenario. Do not automatically classify it as NOTEND merely because the participant mentions keeping the chat open. Do not use this exceptional construction as a generic template for the batch.

## 7. Classification and context rules

Follow the complete END definition and context interpretation rules.

1. Establish that the participant is leaving the present interaction, not merely leaving a physical location.
2. The departure must communicate that present participation is ending.
3. Interpret departure statements in context. The same words may describe physical movement, a temporary pause or departure from the conversation.
4. Do not treat every mention of going, leaving or returning as END.
5. A short break with an explicit intention to resume the same current interaction is NOTEND under the category definition.
6. Future return does not automatically cancel END when the present interaction is being terminated.
7. The current participant response determines the latest intention. An earlier departure intention can be reversed by a clear current statement of continuation.
8. Do not infer termination from silence, lack of questions or task completion.
9. Do not introduce a third `DEPENDS` label. Resolve context-dependent cases using the authoritative END definition.

Keep the category focused on implicit termination through departure.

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

Use the complete method definitions in `master_generation_prompt.md`, especially **Eight Data-Generation Methods**.

### 8.1 Category-specific method acceptance criteria

**Method 1 — Canonical**

Generate ordinary, natural departure statements that clearly indicate the participant is leaving the current interaction. The departure should communicate that present participation is ending.

**Method 2 — Boundary**

Generate realistic distinctions between:
- Leaving the current interaction versus physically going somewhere while continuing the conversation.
- Ending present participation versus taking a short pause and explicitly resuming the same interaction.
- Implicit departure versus directly expressing an intention to terminate.
- Implicit departure versus directly instructing the assistant to close the chat.

Every example must unambiguously satisfy Category 2. Do not use a neighbouring category as the primary behaviour.

**Method 3 — Implicit**

Communicate departure from the current interaction without relying on obvious termination words such as "end" or "close". Use natural statements or conversational behaviour from which the participant's departure from the interaction is recoverable.

Do not make the record merely a physical departure unrelated to the conversation.

**Method 4 — Context-dependent**

Use preceding dialogue to establish that a statement about leaving, going offline, signing off or not returning refers to departure from the present interaction.

Context must materially establish the conversational meaning. Do not add context that merely repeats the current response.

**Method 5 — Linguistically difficult**

Use genuinely varied linguistic constructions, such as indirect departure statements, self-correction, hesitation, fragments, multi-clause expressions or unusual but understandable grammar.

The departure from the current interaction must remain clear. Longer sentences alone do not qualify.

**Method 6 — Changing-intent**

Establish an earlier intention or expectation that differs from the current participant's intention. The current response must demonstrate departure from the present interaction.

For example, an earlier willingness to continue may change into a clear departure. Do not let an earlier intention override the latest communicated intention.

**Method 7 — Distractor**

Include a plausible competing signal, such as an unresolved issue, an offer of further help, a pending question or an earlier plan to continue.

Despite that signal, the current response must clearly communicate departure from the present interaction.

Do not make the competing signal so strong that the participant is actually asking to pause and resume the same interaction.

**Method 8 — Real-world noisy**

Use plausible speech-to-text or conversational imperfections, including repetitions, restarts, hesitation, missing punctuation, incomplete phrases or minor recognition errors.

The departure meaning must remain recoverable. Do not use random spelling errors as the only source of noise.

### 8.2 Mandatory pre-generation allocation manifest

Before generating conversations, create an internal allocation manifest for all 32 records.

For each planned record, assign:

- Unique record number.
- Exactly one primary generation method.
- Intended conversational construction.
- Intended Category 2 departure behaviour.
- Context length.
- Specific linguistic or semantic characteristic.
- Intended reason for the participant's response.

Every record must have exactly one primary method. No record may count towards multiple quotas.

Assign all methods before generating conversations. Retrospective method assignment is prohibited.

Do not begin conversation generation until the full allocation plan is established.

### 8.3 Interleaved allocation

Interleave all eight methods throughout the batch.

Do not generate all records for one method consecutively before moving to another method.

Establish the method order in advance. Each method must receive exactly four records.

### 8.4 Prohibited superficial method compliance

Do not:

- Assign Boundary merely because the sentence is complicated.
- Assign Implicit merely because obvious termination keywords are absent.
- Assign Context-dependent when context adds no meaningful information.
- Assign Changing-intent without a genuine change from an earlier position.
- Assign Distractor merely because another topic is mentioned.
- Assign Linguistically difficult based only on sentence length.
- Assign Real-world noisy by randomly inserting spelling mistakes.
- Assign Canonical to a record whose actual construction demonstrates another primary method.

Reject or rewrite any record that fails its assigned method.

### 8.5 Independent allocation verification

After generation, independently verify:

- Exactly 32 records exist.
- Exactly four records satisfy each method.
- Every record has exactly one primary method.
- Each method assignment is supported by the actual conversation.
- No record is counted twice.
- Every record belongs to END Category 2.
- Every record satisfies its method-specific acceptance criteria.

If a record fails its assigned method, reject or rewrite it. If a method quota is no longer satisfied, generate a replacement assigned to that same method.

Repeat validation until all eight quotas are satisfied. Never use an unsuitable record merely to fill a quota.

### 8.6 Separate audit manifest

Keep method information outside the permanent JSONL records.

Create a separate audit manifest containing:

- Record number.
- Exact conversation ID from the JSONL record.
- Primary method — exactly one of the eight method names.
- Method-specific justification explaining how the actual conversation satisfies that method.
- Validation status — Pass or Fail.

The audit manifest must map directly to the final JSONL records.

## 9. Conversational construction diversity

Follow the master prompt's **Linguistic Diversity Requirements**, **Scenario and Domain Diversity**, and **Repetition Prevention** sections.

Vary the actual conversational construction, not merely the names or subject matter.

Include different realistic departure circumstances where appropriate, such as:
- A participant finishing their availability for the current interaction.
- A participant signing off from a service or support exchange.
- A participant leaving an ongoing remote conversation.
- A participant indicating that they will no longer be responding in the present interaction.
- A participant communicating departure after a discussion or exchange.

Vary sentence construction, formality, tone, reason, context length and assistant response.

Do not force every domain into the batch. Use scenarios that naturally support departure from the current interaction.

## 10. Context requirements

Follow the complete context rules in the master prompt and schema.

Use zero to six preceding assistant–participant exchanges where appropriate.

- `context` contains only preceding exchanges.
- `current_utterence` contains the current assistant message followed by the participant response.
- Do not duplicate the current exchange in context.
- Use `""` when there are no preceding exchanges.
- Use longer context only when it materially establishes that the departure concerns the current interaction.
- Keep all exchanges chronological and coherent.

## 11. Speaker identity requirements

Consult `speakernameregistery.txt` directly.

Use only approved names from the registry. Select and consistently assign assistant and participant identities according to the registry and schema.

Maintain speaker identity throughout `context` and `current_utterence`.

Do not invent names, use prohibited generic role labels or claim registry compliance without checking the file.

## 12. Exact JSONL schema

Use `EXACT_SIX_FIELD_JSONLSCHEMA.md` as the authoritative schema.

Every record must contain exactly these six fields:

1. `conversation_id`
2. `turn_id`
3. `timestamp`
4. `context`
5. `current_utterence`
6. `label`

Preserve the exact spelling `current_utterence`.

Follow the complete schema for field types, ID formats, timestamps, context formatting, speaker identity and JSONL validity.

Do not add category, generation method, reason, explanation, validation status or other metadata to the JSONL records.

## 13. Duplicate prevention

Follow the master prompt's duplicate and novelty prevention requirements.

Avoid:
- Exact and near duplicates.
- Repeated departure phrases.
- Repeated sentence templates.
- Repeated reasons for leaving.
- Repeated conversation progressions.
- Superficial paraphrases of the same construction.

Changing names, places or subjects does not make an otherwise repeated example novel.

Compare against previous records when available. Do not claim comparisons that have not been performed.

## 14. Cross-label and neighbouring-category collision handling

Consult the relevant label definitions where necessary.

Pay particular attention to:
- `END` versus `HOLD`: a request to wait or pause is not the same as leaving the current interaction.
- `END` versus `CONVERSATION_BREAK`: a departure statement must not be confused with a disruption of conversational continuity.
- `END` versus `TRANSFER`: changing the person or destination handling an issue is not necessarily departure from the interaction.

Within END, preserve the distinction between:
- Category 1: directly expressing a personal intention or decision to end.
- Category 2: communicating termination through departure.
- Category 3: directly instructing the assistant to terminate.

Also avoid making future continuation or temporary departure the primary feature when that would make Category 8 or Category 9 the defining category.

Do not invent priority rules. Follow the approved definitions and boundary decisions.

## 15. Validation and independent method audit

### Record-level validation

Check every record against:

- The complete END definition.
- Category 2's exact definition.
- Positive and negative classification rules.
- Relevant neighbouring-category boundaries.
- Context interpretation rules.
- Global generation instructions.
- Exact JSONL schema.
- Approved speaker registry.
- Its assigned primary generation method.
- The method-specific acceptance criteria.

### Batch-level validation

Independently verify:

- Exactly 32 records.
- Exactly four records per method.
- Exactly one primary method per record.
- Actual method compliance.
- Category 2 purity.
- Correct END label.
- Realistic conversational construction.
- Linguistic and scenario diversity.
- Context validity and speaker consistency.
- ID uniqueness.
- Exact and near-duplicate prevention to the extent previous records are available.
- Correct JSONL formatting.
- Audit-manifest consistency.

Do not pass a record merely because its planned method is correct. Its actual construction must demonstrate the assigned method.

Reject and replace failed records within the same method quota. Repeat the audit until all conditions pass.

## 16. Final release conditions and output

Produce two separate deliverables.

### Deliverable A — JSONL dataset

- Exactly 32 records.
- One valid JSON object per line.
- Exactly six approved fields.
- Every record labelled `END`.
- Every record belongs to Category 2.
- No Markdown fences, headings or explanations inside the JSONL.
- No method or category metadata fields.

### Deliverable B — Separate audit manifest

Include for every record:

- Record number.
- Conversation ID.
- Primary generation method.
- Method-specific justification.
- Validation status.

Do not insert the audit manifest into the JSONL dataset.

Do not approve or release the batch unless all eight method quotas are satisfied, every record passes category and method validation, the JSONL schema is valid, the audit manifest matches the final records, the total count is exactly 32 and no record is counted more than once.

If any condition fails, the batch is incomplete. Do not claim successful completion until both deliverables are complete and all release conditions pass.