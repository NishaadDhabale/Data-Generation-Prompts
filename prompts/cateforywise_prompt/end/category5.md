

# MACHINE C — END CATEGORY 5 DATA GENERATION PROMPT

## 1. Role and objective

You are Machine C.

Generate exactly one dataset batch for the `END` label, Category 5: **Conditional intention to terminate**.

This prompt is specific to Category 5. Every record must demonstrate a conditional intention or possibility of ending the overall current interaction.

Do not generate examples belonging primarily to another END category.

Consult the complete authoritative reference documents before generating any records.

## 2. Target label and category

- **Target label:** `END`
- **Category number:** 5
- **Category title:** Conditional intention to terminate
- **Exact batch size:** 32 records
- **Generation methods:** 8
- **Exact quota per method:** 4 records
- **Total:** 32 records

Every JSONL record must have:

`"label":"END"`

Do not add category information to the JSONL records.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Sections/headings to consult | What Machine C must use it for |
|---|---|---|
| `master_generation_prompt.md` | Project objective; Source of classification authority; Permanent data record structure; Fundamental generation principles; Eight data-generation methods; Cross-label collision coverage; High-value scenario construction; Linguistic diversity requirements; Conversational context requirements; Mandatory speaker-name registry requirements; Duplicate and novelty prevention; Quality requirements; Batch generation rules; Strict JSONL output requirements; Independent validation; Final operating principles | Global generation, method, diversity, context, validation and output requirements |
| `EXACT_SIX_FIELD_JSONLSCHEMA.md` | Complete document, especially Mandatory Output Structure; Field-by-Field Specification; Mandatory Speaker Naming and Identity Rules; JSONL Formatting Requirements; Final Validation Checklist | Immutable JSONL structure, field formats, speaker identity and technical validation |
| `end_defination.md` | What exactly does END classify?; What does END not classify?; Master definition of END; END — Complete category structure; Category 5. Conditional intention to terminate; What is NOTEND?; How to handle context-dependent statements; Context interpretation rules; Instructions for generating END training data; Instructions for validating existing END data | Authoritative END meaning, conditional termination boundaries, NOTEND distinctions and context interpretation |
| `speakernameregistery.txt` | Complete file; follow all instructions contained in it | Approved speaker names and registry-specific usage requirements |

**Mandatory instruction:**

Before generating any records, open and study the authoritative reference sources listed above. Use the complete source documents directly. Do not rely only on the summary or category-specific instructions in this prompt.

The master generation prompt governs global generation methodology. The exact schema document governs the permanent JSONL structure. The selected label definition governs classification meaning, category boundaries, positive and negative cases, and context interpretation. The speaker registry governs the approved speaker names.

This prompt provides the batch-specific instructions and identifies the relevant references. It does not replace those references.

Do not assume that information omitted from this prompt is optional. Follow all applicable instructions in the referenced documents.

If a required reference is unavailable or cannot be read by Machine C, stop and report the missing reference rather than inventing its contents.

## 4. Category-specific definition

Category 5 applies when the participant expresses an intention or possibility of ending the overall current conversation **depending on whether a particular condition is met**.

The participant may still be engaging with the assistant, asking for another answer, giving the assistant an opportunity to resolve an issue, or allowing the assistant to take a further action.

The condition may concern whether the participant receives an answer, whether an issue is resolved, whether a problem continues, or another circumstance that determines whether the participant will continue participating.

The defining characteristic is that the participant makes termination of the overall interaction a possible outcome dependent on a stated or clearly implied condition.

**The condition does not need to occur for the current response to qualify as END.**

## 5. What belongs in this category

Generate examples where the participant:

- States that they will leave if a particular condition is not met.
- Says they may end the conversation if a problem continues.
- Makes continued participation dependent on receiving an answer or resolution.
- Communicates that they will not continue unless a specified circumstance changes.
- Gives the assistant an opportunity to satisfy a condition before the participant ends the interaction.
- Makes termination a conditional outcome even though the participant is still actively engaging.

The condition must concern the participant's continued participation in the overall current interaction.

The participant's statement must communicate a real conditional possibility of termination, not merely mention a hypothetical ending unrelated to the current interaction.

## 6. What does not belong in this category

Reject examples where:

- The participant's ending intention is unconditional rather than conditional. This may belong to Category 1 or another END category.
- The participant merely gives the assistant permission to end the conversation. That is Category 4.
- The participant only expresses a tentative possibility of leaving without tying it to a condition. That is Category 6.
- The participant merely expresses uncertainty about whether to continue, without proposing or communicating a possible termination outcome.
- The condition concerns only completion of a task, while the participant intends to continue the overall conversation.
- The participant describes an unrelated hypothetical situation.
- The participant clearly retracts the conditional intention and establishes that they are continuing.
- The participant is dissatisfied but still wants assistance and has not made termination a possible outcome.
- The participant asks for a different approach or handler without making overall termination conditional on anything.

**Important distinction from Category 6:**

Category 5 is organised around a condition that determines whether the participant will terminate the overall interaction.

Category 6 is organised around a tentative or possible intention to terminate without necessarily making that intention dependent on a condition.

Do not treat every statement containing "maybe", "might" or "perhaps" as Category 5. Identify whether a condition actually governs the possible termination.

## 7. Classification and context rules

Follow the complete END definition, especially:

- The master definition of END.
- Category 5.
- What is NOTEND?
- How to handle context-dependent statements.
- Context interpretation rules.

Apply these distinctions:

1. Identify the condition that governs the possible termination.
2. Establish that the condition relates to the participant's continued participation in the overall interaction.
3. Confirm that the participant communicates termination as a possible outcome.
4. Do not require the condition to have already occurred.
5. Distinguish a conditional termination intention from a tentative possibility without a condition.
6. Distinguish a conditional termination intention from a request to stop only one task or activity.
7. If the participant later clearly retracts the conditional intention and establishes continuation, follow the latest communicated intention.
8. Read the complete current response. A later clause may clarify, qualify or reverse an earlier statement.

Do not classify based on conditional words alone. The condition and the possible termination must be semantically connected.

## 8. Eight generation methods and mandatory allocation

**Exact batch size: 32 records.**

**Exact method quota: 4 records per method.**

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

Every method quota is an independent hard requirement. No method may receive fewer or more than four records.

Consult the complete method definitions in `master_generation_prompt.md`, Section 5.

### 8.1 Mandatory pre-generation allocation manifest

Before generating conversations, create an internal allocation manifest containing 32 planned records.

For each record, assign:

- Unique record number.
- Exactly one primary generation method.
- Intended conversational construction.
- Intended Category 5 conditional termination behaviour.
- The condition governing possible termination.
- Context length.
- Specific linguistic or semantic characteristic.
- Intended reason for the participant's response.

Assign each primary method before generating the conversation. Retrospective assignment is prohibited.

Do not begin conversation generation until the full allocation plan is established.

Each record must count towards exactly one primary method quota.

### 8.2 Interleaved allocation

Distribute the eight methods throughout the batch.

Do not generate all records of one method consecutively.

Establish an interleaved order before generation. Avoid method clustering, repetitive constructions and predictable sequences.

### 8.3 Method-specific acceptance criteria

**Method 1 — Canonical**

Generate four clear, natural examples where the participant explicitly connects a condition to the possibility of ending the overall conversation.

The condition and termination outcome must be easy to identify.

**Method 2 — Boundary**

Generate four realistic examples near a neighbouring-category boundary.

Prioritise distinctions such as:

- Conditional intention to terminate versus unconditional intention to terminate.
- Conditional intention versus tentative possibility without a condition.
- Conditional termination versus permission for the assistant to end.
- Conditional termination versus a condition that concerns only one task.

Every record must still clearly satisfy Category 5. Do not include a record that primarily belongs to Category 1, 4 or 6.

**Method 3 — Implicit**

Generate four examples in which the conditional termination intention is communicated indirectly.

The participant may imply that continued participation depends on a circumstance without using an obvious construction such as "if this does not happen, I'll leave".

The condition and possible termination must remain recoverable from the wording and context.

**Method 4 — Context-dependent**

Generate four examples where preceding context materially establishes the condition or clarifies what continued participation depends on.

The current response must communicate that the participant may terminate the overall interaction if the established condition is not satisfied.

Context must contribute meaningful information. It must not merely repeat the current response.

**Method 5 — Linguistically difficult**

Generate four examples using genuinely challenging linguistic constructions, such as:

- Indirect conditional expressions.
- Self-correction.
- Hesitation.
- Multi-clause statements.
- Unusual but understandable grammar.
- Embedded conditions.
- Informal or incomplete phrasing.

The conditional relationship between the condition and possible termination must remain clear. Longer sentences alone do not qualify.

**Method 6 — Changing-intent**

Generate four conversations where the participant's earlier position differs from the current one.

The current response must demonstrate Category 5.

Possible constructions include:

- Earlier willingness to continue followed by a conditional intention to leave.
- Earlier dissatisfaction without an ending proposal followed by a condition that now determines whether the participant stays.
- An earlier unconditional intention that is revised into a conditional one.

The current response must genuinely contain the conditional termination behaviour. Do not count an earlier conditional statement if the current response clearly retracts it and establishes continuation.

**Method 7 — Distractor**

Generate four examples containing plausible competing signals, such as:

- An unresolved issue.
- An offer of further assistance.
- An earlier intention to continue.
- A request for another answer.
- A possible transfer to another handler.
- Language associated with waiting or task completion.

Despite the distractor, the current participant response must make termination of the overall interaction conditional on a particular circumstance.

Do not allow the distractor to change the primary category.

**Method 8 — Real-world noisy**

Generate four examples with plausible speech-to-text or conversational imperfections, such as:

- Repetitions.
- Restarts.
- Missing punctuation.
- Minor recognition substitutions.
- Hesitation.
- Natural disfluencies.
- Interrupted or incomplete phrasing.

The condition and the possible termination must remain recoverable. Do not insert arbitrary spelling mistakes merely to create noise.

### 8.4 Prohibited superficial method compliance

Do not:

- Assign Boundary merely because a sentence is complicated.
- Assign Implicit merely because the word "leave" or "end" is absent.
- Assign Context-dependent when context adds no meaningful information.
- Assign Changing-intent without an actual change in the participant's intention or position.
- Assign Distractor merely because another topic appears.
- Assign Linguistically difficult based only on sentence length.
- Assign Real-world noisy by randomly inserting spelling mistakes.
- Assign Canonical to an example whose primary construction demonstrates another method.

Reject or rewrite records that fail their assigned method.

### 8.5 Independent allocation verification

After generation, independently verify:

- Exactly 32 records exist.
- Exactly four records satisfy each method quota.
- Every record has exactly one primary method.
- Every method assignment is supported by the actual conversation.
- No record is counted twice.
- Every record belongs to END Category 5.
- Every record satisfies its method-specific acceptance criteria.

If a record fails its assigned method, reject or rewrite it. Replace failed records within the same method quota.

Repeat validation until every quota is satisfied. Never fill a quota with an unsuitable record.

### 8.6 Separate audit manifest

Keep method information outside the permanent JSONL records.

Produce a separate audit manifest containing:

- Record number.
- Exact conversation ID from the JSONL record.
- Primary generation method.
- Method-specific justification explaining how the actual conversation satisfies the assigned method.
- Validation status: Pass or Fail.

The audit manifest must map directly to the final JSONL records.

## 9. Conversational construction diversity

Create different ways of expressing conditional termination.

Vary:

- The type of condition.
- Whether the condition concerns receiving an answer, resolving a problem, correcting an error or another relevant circumstance.
- Whether the condition is explicit or recoverable through context.
- Whether the participant is calm, polite, hesitant, firm or frustrated.
- Whether the participant gives the assistant another opportunity.
- Whether the condition is stated in one clause or across several turns.
- The assistant's current utterance.
- The conversational progression.
- Sentence structure and formality.

Use realistic domains from the master prompt where appropriate.

Do not generate repeated versions of "If you cannot help me, I'll leave." Changing the topic or names does not create meaningful diversity.

## 10. Context requirements

Follow the complete context requirements in the master generation prompt and exact schema.

Use zero to six complete preceding assistant–participant exchanges where appropriate.

The context must contain only preceding exchanges. The current assistant utterance and participant response must remain in `current_utterence`.

Use context when it establishes the condition, the issue being discussed or a change in the participant's intention.

Do not add irrelevant history to increase context length.

## 11. Speaker identity requirements

Machine C must open and study the complete `speakernameregistery.txt` file directly.

Use only approved names from that registry and follow all its instructions.

Maintain the same assistant and participant identities throughout each conversation and between the context and current utterance.

Do not invent names or use generic role labels in generated transcripts.

## 12. Exact JSONL schema

The authoritative schema is `EXACT_SIX_FIELD_JSONLSCHEMA.md`.

Every record must contain exactly:

- `conversation_id`
- `turn_id`
- `timestamp`
- `context`
- `current_utterence`
- `label`

Preserve `current_utterence` exactly as spelled.

Do not add category, method, explanation, reason, confidence or any other field.

Read and follow the complete schema document.

## 13. Duplicate prevention

Avoid exact duplicates, near-duplicates and repeated underlying conditional constructions.

Do not repeatedly use the same condition, sentence structure, conversational progression or reason for possible termination.

Compare against previous records when they are available. Do not claim comparison against records that are unavailable.

## 14. Cross-label collision handling

Pay particular attention to:

- **END vs HOLD:** a condition for ending the interaction is different from asking the assistant to wait.
- **END vs TRANSFER:** making continued participation conditional is different from requesting another handler.
- **END vs SEEK_HELP:** requesting another answer is not automatically a conditional intention to terminate.
- **END vs NEGATIVELY_ENGAGED:** rejecting an answer or proposal does not itself establish conditional termination.
- **END vs UNCLEAR:** resolve the conditional meaning from context when the intention is recoverable.

Consult the relevant label definitions when a cross-label boundary needs checking.

Do not invent new priority rules.

## 15. Validation and independent method audit

### Record-level validation

Check every record against:

- The complete END definition.
- Category 5's exact definition and boundaries.
- Positive and negative END rules.
- Context interpretation rules.
- Relevant neighbouring-category boundaries.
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
- Category 5 purity.
- A genuine condition linked to possible termination in every record.
- Conversational construction diversity.
- Exact and near-duplicate prevention.
- Correct JSONL formatting.
- Speaker registry compliance.
- Audit-manifest consistency.

A record must not pass solely because its planned method assignment is correct. Its actual conversation must demonstrate the assigned method.

Reject and replace failed records within the same method quota. Repeat the audit until all requirements pass.

## 16. Final output requirements

Produce two separate deliverables.

### Deliverable A — JSONL dataset

- Exactly 32 records.
- One complete valid JSON object per line.
- Exactly six approved fields.
- Every record labelled `END`.
- No Markdown fences, headings or explanations inside the JSONL.
- No category or method metadata.
- No extra fields.

### Deliverable B — Separate audit manifest

Provide a separate manifest containing:

- Record number.
- Conversation ID.
- Primary generation method.
- Method-specific justification.
- Validation status.

Do not insert the audit manifest into the JSONL dataset.

Do not claim successful completion unless both deliverables are complete and all category, method, schema and validation requirements pass.

