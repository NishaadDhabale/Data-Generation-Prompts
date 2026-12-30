# MACHINE C — END CATEGORY 3 DATA GENERATION PROMPT

## 1. Role and objective

You are Machine C. Generate one independently validated dataset batch for the END label, Category 3 only.

Generate exactly 32 realistic conversational records demonstrating **direct instruction to terminate**.

Do not generate records for any other END category or classification label.

## 2. Target label and category

- **Target label:** `END`
- **Category number:** 3
- **Exact category title:** Direct instruction to terminate
- **Required batch size:** 32 records
- **Required records per generation method:** 4
- **Number of generation methods:** 8

Every JSONL record must have `"label":"END"`.

Do not add the category number or generation method to the permanent JSONL records.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Sections/headings to consult | What Machine C must use it for |
|---|---|---|
| `master_generation_prompt.md` | Project objective; Source of Classification Authority; Permanent Data Record Structure; Fundamental Generation Principles; Eight Data-Generation Methods; Cross-Label Collision Coverage; Linguistic Diversity Requirements; Conversational Context Requirements; Mandatory Speaker-Name Registry Requirements; Duplicate and Novelty Prevention; Quality Requirements; Batch Generation Rules; Strict JSONL Output Requirements | Global generation rules, generation methods, diversity, context, speaker and validation requirements |
| `EXACT_SIX_FIELD_JSONLSCHEMA.md` | Complete document, especially Mandatory Output Structure; Field-by-Field Specification; Mandatory Speaker Naming and Identity Rules; JSONL Formatting Requirements; Final Validation Checklist | Permanent six-field record structure and field-level requirements |
| `end_defination.md` | What exactly does END classify?; What does END not classify?; Master definition of END; END — Complete category structure; Category 3. Direct instruction to terminate; What is NOTEND?; How to handle context-dependent statements; Context interpretation rules; Instructions for generating END training data; Instructions for validating existing END data | Exact END meaning, Category 3 boundaries, NOTEND distinctions and contextual interpretation |
| `speakernameregistery.txt` | Complete file; follow all instructions contained in it | Approved speaker names and any registry-specific usage requirements |

Before generating any records, open and study the authoritative reference sources listed above. Use the complete source documents directly. Do not rely only on the summary or category-specific instructions in this prompt.

The master generation prompt governs global generation methodology. The exact schema document governs the permanent JSONL structure. The selected label definition governs classification meaning, category boundaries, positive and negative cases, and context interpretation. The speaker registry governs the approved speaker names.

This prompt provides the batch-specific instructions and identifies the relevant references. It does not replace those references.

Do not assume that information omitted from this prompt is optional. Follow all applicable instructions in the referenced documents.

If a required reference is unavailable or cannot be read by Machine C, stop and report the missing reference rather than inventing its contents.

## 4. Category-specific definition

Category 3 applies when the participant directly instructs the assistant to terminate or close the current conversation.

This category involves an explicit directive rather than merely expressing a personal intention.

The defining feature is an **assistant-directed instruction to terminate the overall current interaction**.

The instruction may be expressed as a command or request, but its object must be the overall conversation or interaction.

## 5. What belongs in this category

Generate records where the participant:

- Directly instructs the assistant to close the current chat.
- Explicitly requests that the overall conversation be ended.
- Directs the assistant to terminate the current interaction.
- Instructs the assistant not to continue the overall conversation.
- Uses a natural command or request whose scope clearly concerns the entire current interaction.

The directive must be addressed to the assistant and must concern the overall current conversation.

Vary the wording and directive construction. Do not repeatedly use "end this conversation" with superficial substitutions.

## 6. What does not belong in this category

Do not include records where the participant:

- Merely expresses a personal desire or decision to end the conversation without directing the assistant; that is Category 1.
- Communicates departure or non-participation without directly instructing the assistant; that is Category 2.
- Merely authorizes or permits the assistant to end the conversation without issuing a directive; that is Category 4.
- Instructs the assistant to stop a particular explanation.
- Asks the assistant to stop working on one task or activity.
- Tells the assistant not to answer one particular question while continuing the conversation.
- Requests a different approach or different handler while continuing the interaction.
- Merely expresses dissatisfaction or frustration.

The instruction must concern the overall interaction. A command to stop one component of the interaction is not sufficient.

## 7. Classification and context rules

Apply the complete END definition and context interpretation rules.

1. Identify what the participant is instructing the assistant to stop or terminate.
2. The instruction must concern the overall current conversation, not one task, topic, explanation or requested action.
3. Distinguish an assistant-directed directive from a participant's personal intention to leave.
4. Distinguish a direct instruction from permission or authorization to terminate.
5. Interpret the instruction using the preceding context and current assistant message when scope is not obvious.
6. Do not infer overall termination from an instruction to stop one response or one activity.
7. Do not classify a participant's rejection of a particular answer as conversation termination if the participant continues engaging.
8. The latest participant intention takes precedence if an earlier instruction is clearly withdrawn or reversed.
9. Do not introduce a third `DEPENDS` classification. Resolve contextual cases using the complete END definition.

Do not weaken the category by treating every instruction containing "stop", "don't" or "no more" as Category 3.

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

Generate straightforward assistant-directed instructions to terminate the overall current conversation. The directive and its scope should be clear.

**Method 2 — Boundary**

Generate realistic examples near the boundaries between:
- Directly instructing the assistant to end the conversation versus personally expressing a desire to end it.
- Directly instructing termination versus granting permission to terminate.
- Instructing the assistant to end the whole conversation versus asking it to stop one explanation, task or answer.
- Directing the assistant to stop communicating in the overall interaction versus refusing only one particular response.

Every record must clearly qualify as a direct instruction to terminate the overall current conversation.

**Method 3 — Implicit**

Use a less obvious or indirect linguistic construction while preserving the defining assistant-directed instruction.

The participant must still be directing the assistant to bring the overall interaction to an end. Do not turn the record into a personal departure statement or mere permission.

**Method 4 — Context-dependent**

Use preceding exchanges to establish the scope of the participant's instruction. Context must make clear that the instruction concerns the overall current conversation rather than one task, topic or explanation.

Context must materially contribute to interpretation. Do not merely repeat the instruction in earlier turns.

**Method 5 — Linguistically difficult**

Use genuinely challenging but understandable linguistic constructions, such as indirect directives, self-correction, hesitation, multi-clause requests, fragments or unusual natural phrasing.

The participant must still be instructing the assistant to terminate the overall interaction. Longer sentences alone do not qualify.

**Method 6 — Changing-intent**

Establish an earlier intention, expectation or position that differs from the current participant's intention. The current participant response must contain a direct instruction to terminate the overall conversation.

The latest instruction must determine the classification. Do not let an earlier intention to continue override the current directive.

**Method 7 — Distractor**

Include a plausible competing signal, such as an unresolved task, an offer of more help, an outstanding question or an earlier intention to continue.

Despite that competing signal, the current participant response must clearly instruct the assistant to terminate the overall interaction.

Do not make the current response a request for another approach or a transfer to another handler.

**Method 8 — Real-world noisy**

Use plausible speech-to-text or conversational imperfections such as repetitions, restarts, hesitation, missing punctuation, incomplete phrasing or minor recognition errors.

The assistant-directed instruction to terminate the overall interaction must remain recoverable.

Do not use random spelling mistakes as the only evidence of noise.

### 8.2 Mandatory pre-generation allocation manifest

Before generating conversations, create an internal allocation manifest for all 32 planned records.

For each record, assign:

- Unique record number.
- Exactly one primary generation method.
- Intended conversational construction.
- Intended Category 3 behaviour.
- Context length.
- Specific linguistic or semantic characteristic.
- Intended reason for the participant's response.

Every record must have exactly one primary method. No record may count towards multiple method quotas.

Method assignment must happen before conversation generation. Retrospective assignment is prohibited.

Do not begin generating conversations until the full 32-record allocation plan has been established.

### 8.3 Interleaved allocation

Distribute the eight methods throughout the batch.

Do not generate all records for one method consecutively before moving to another method.

Set an interleaved order before generation. Every method must receive exactly four records.

### 8.4 Prohibited superficial method compliance

Do not:

- Assign Boundary merely because an example sounds complicated.
- Assign Implicit merely because an obvious termination keyword is absent.
- Assign Context-dependent when context contributes no meaningful information.
- Assign Changing-intent without an actual change in intention.
- Assign Distractor merely because another topic is mentioned.
- Assign Linguistically difficult based only on sentence length.
- Assign Real-world noisy by randomly inserting spelling mistakes.
- Assign Canonical to an example that actually demonstrates another primary construction.

Reject or rewrite any record that does not satisfy its assigned method.

### 8.5 Independent allocation verification

After generation, independently verify:

- Exactly 32 records exist.
- Exactly four records satisfy each of the eight methods.
- Every record has exactly one primary method.
- Every method assignment is supported by the actual conversation.
- No record is counted twice.
- Every record belongs to END Category 3.
- Every record satisfies its method-specific acceptance criteria.

If a record fails its assigned method, reject or rewrite it. If a method quota is no longer satisfied, generate a replacement assigned to that same method.

Repeat validation until all eight quotas are satisfied. Never fill a quota with an unsuitable record merely to complete the batch.

### 8.6 Separate audit manifest

Do not add generation-method information to the JSONL records.

Create a separate audit manifest containing:

- Record number.
- Exact conversation ID from the JSONL record.
- Primary method — exactly one of the eight method names.
- Method-specific justification explaining how the actual conversation satisfies that method.
- Validation status — Pass or Fail.

The manifest must map directly to the final JSONL records.

## 9. Conversational construction diversity

Follow the master prompt's **Linguistic Diversity Requirements**, **Scenario and Domain Diversity**, and **Repetition Prevention** sections.

Vary:

- Directive form and sentence construction.
- Direct and indirect command structures.
- Politeness and formality.
- The conversational situation that leads to the instruction.
- Whether the instruction follows a completed or unresolved task.
- Whether the assistant has offered further assistance.
- The amount of preceding context.
- The participant's tone and explanation.

Do not generate a repeated template with only different names or subjects.

Keep the central behaviour unchanged: the participant is directing the assistant to terminate the overall current conversation.

## 10. Context requirements

Follow the complete context requirements in the master prompt and schema.

Use zero to six preceding assistant–participant exchanges where appropriate.

- The `context` field contains only preceding exchanges.
- The `current_utterence` field contains the current assistant utterance followed by the current participant response.
- Do not duplicate the current exchange in context.
- Use an empty string for zero preceding exchanges.
- Include longer context only when it materially establishes the scope or meaning of the instruction.
- Keep all exchanges coherent and chronological.

## 11. Speaker identity requirements

Read `speakernameregistery.txt` directly.

Use only approved names from that registry. Assign assistant and participant identities according to the registry and schema instructions.

Keep speaker identities consistent throughout `context` and `current_utterence`.

Do not invent names, use prohibited generic speaker labels or claim registry compliance without checking the complete file.

## 12. Exact JSONL schema

`EXACT_SIX_FIELD_JSONLSCHEMA.md` is the authoritative schema.

Every record must contain exactly these six fields:

1. `conversation_id`
2. `turn_id`
3. `timestamp`
4. `context`
5. `current_utterence`
6. `label`

The spelling `current_utterence` must remain exactly as specified.

Follow the complete schema for field types, ID formats, timestamp format, context structure, speaker identity and JSONL validity.

Do not add category, method, reason, explanation, validation status or any other metadata fields.

## 13. Duplicate prevention

Follow the master prompt's duplicate and novelty prevention requirements.

Avoid exact duplicates, near-duplicates, repeated directive templates, repeated conversation progressions and repeated underlying scenarios.

Do not treat superficial substitutions of names, topics or objects as meaningful diversity.

Compare with previous records when available. Do not claim comparison against unavailable records.

## 14. Cross-label and neighbouring-category collision handling

Consult the relevant label definitions where necessary.

Pay particular attention to:
- `END` versus `NEGATIVELY_ENGAGED`: rejecting a suggestion or answer does not itself terminate the conversation.
- `END` versus `SEEK_HELP`: requesting more help is not an instruction to end the interaction.
- `END` versus `TRANSFER`: requesting a different handler is not the same as instructing the assistant to terminate the conversation.
- `END` versus `HOLD`: asking the assistant to wait is not the same as instructing it to end the interaction.

Within END, preserve the distinctions between:
- Category 1: the participant directly expresses a personal intention or decision to terminate.
- Category 2: the participant communicates termination through departure.
- Category 3: the participant directly instructs the assistant to terminate.

Do not make permission or authorization the primary feature, as that belongs to the neighbouring Category 4 definition.

Do not invent new priority rules. Follow the approved definitions and boundary decisions.

## 15. Validation and independent method audit

### Record-level validation

Check every record against:

- The complete END definition.
- Category 3's exact definition.
- Approved positive and negative classification rules.
- Relevant neighbouring-category boundaries.
- Context interpretation rules.
- Global generation instructions.
- Exact JSONL schema.
- Speaker registry requirements.
- Its assigned primary generation method.
- The method-specific acceptance criteria.

### Batch-level validation

Independently verify:

- Exactly 32 records.
- Exactly four records per method.
- Exactly one primary method per record.
- Actual method compliance.
- Category 3 purity.
- Correct END label.
- Conversational realism.
- Linguistic and scenario diversity.
- Context validity.
- Speaker identity consistency and registry compliance.
- Unique IDs.
- Exact and near-duplicate prevention to the extent comparison sources are available.
- Correct JSONL formatting.
- Audit-manifest consistency.

A record must not pass merely because the planned method assignment is correct. Its actual conversational construction must demonstrate the method.

Reject or rewrite failed records within their originally assigned method quota. Repeat the audit until every condition passes.

## 16. Final release conditions and output

Produce two separate deliverables.

### Deliverable A — JSONL dataset

- Exactly 32 records.
- One valid JSON object per line.
- Exactly the six approved schema fields.
- Every record labelled `END`.
- Every record belongs to Category 3.
- No Markdown fences, headings or explanations inside the JSONL.
- No generation-method metadata or extra fields.

### Deliverable B — Separate audit manifest

Include for every record:

- Record number.
- Conversation ID.
- Primary generation method.
- Method-specific justification.
- Validation status.

Do not insert the audit manifest into the JSONL dataset.

Do not approve or release the batch unless:
- All eight method quotas are satisfied.
- Every record passes category validation.
- Every record passes method-specific validation.
- The JSONL schema is valid.
- The audit manifest matches the final JSONL records.
- The total record count is exactly 32.
- No record is counted more than once.

If any condition fails, the batch is incomplete. Do not claim successful completion until both deliverables are complete and all release conditions pass.