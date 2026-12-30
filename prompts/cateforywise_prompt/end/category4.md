

# MACHINE C — END CATEGORY 4 DATA GENERATION PROMPT

## 1. Role and objective

You are Machine C.

Generate exactly one dataset batch for the `END` label, Category 4: **Authorization or permission to terminate**.

This prompt is specific to Category 4. Do not generate examples belonging primarily to another END category.

You must consult the complete authoritative reference documents listed below before generating any records. This prompt supplies the category-specific batch instructions; it does not replace the reference documents.

## 2. Target label and category

- **Target label:** `END`
- **Category number:** 4
- **Category title:** Authorization or permission to terminate
- **Exact batch size:** 32 records
- **Generation methods:** 8
- **Exact quota per method:** 4 records
- **Total:** 32 records

Every JSONL record must have:

`"label":"END"`

Do not add the category number or category title to the JSONL records.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Sections/headings to consult | What Machine C must use it for |
|---|---|---|
| `master_generation_prompt.md` | Project objective; Source of classification authority; Permanent data record structure; Fundamental generation principles; Eight data-generation methods; Cross-label collision coverage; High-value scenario construction; Linguistic diversity requirements; Conversational context requirements; Mandatory speaker-name registry requirements; Duplicate and novelty prevention; Quality requirements; Batch generation rules; Strict JSONL output requirements; Independent validation; Final operating principles | All global generation, diversity, context, validation and output rules |
| `EXACT_SIX_FIELD_JSONLSCHEMA.md` | Complete document, especially Mandatory Output Structure; Field-by-Field Specification; Mandatory Speaker Naming and Identity Rules; JSONL Formatting Requirements; Final Validation Checklist | Immutable six-field JSONL structure, field formats, speaker identity and technical validation |
| `end_defination.md` | What exactly does END classify?; What does END not classify?; Master definition of END; END — Complete category structure; Category 4. Authorization or permission to terminate; What is NOTEND?; How to handle context-dependent statements; Context interpretation rules; Instructions for generating END training data; Instructions for validating existing END data | Authoritative END meaning, Category 4 boundaries, NOTEND distinctions and context interpretation |
| `speakernameregistery.txt` | Complete file; follow all instructions contained in it | Approved speaker names and any registry-specific usage requirements |

**Mandatory instruction:**

Before generating any records, open and study the authoritative reference sources listed above. Use the complete source documents directly. Do not rely only on the summary or category-specific instructions in this prompt.

The master generation prompt governs global generation methodology. The exact schema document governs the permanent JSONL structure. The selected label definition governs classification meaning, category boundaries, positive and negative cases, and context interpretation. The speaker registry governs the approved speaker names.

This prompt provides the batch-specific instructions and identifies the relevant references. It does not replace those references.

Do not assume that information omitted from this prompt is optional. Follow all applicable instructions in the referenced documents.

If a required reference is unavailable or cannot be read by Machine C, stop and report the missing reference rather than inventing its contents.

## 4. Category-specific definition

Category 4 applies when the participant **authorizes or permits the assistant to conclude the overall current conversation or interaction**.

The participant does not need to say that they personally want to leave. Giving the assistant permission to terminate the overall interaction is sufficient.

The defining feature is authorization: the participant gives the assistant permission or discretion to bring the current overall interaction to a close.

The permission may be polite, neutral, indirect or direct. The wording does not have to contain the word "end", provided the conversational meaning and context establish permission to terminate the overall interaction.

## 5. What belongs in this category

Generate examples where the participant:

- Gives the assistant permission to end the current overall conversation.
- Authorizes the assistant to close the chat or session.
- Indicates that the assistant is free to conclude the current interaction.
- Communicates that the assistant does not need to continue the overall interaction.
- Gives permission for the assistant to stop participating in the current exchange because the overall conversation can conclude.
- Confirms, in context, that the assistant may bring the interaction to an end.

The permission must concern the **overall current interaction**, not merely one task, explanation, answer or activity.

The participant does not have to express a personal desire to leave. The authorization itself is the category-defining behaviour.

## 6. What does not belong in this category

Reject examples where:

- The participant merely states a personal intention to leave without authorizing the assistant. That may belong to Category 1 or another category.
- The participant directly commands the assistant to end the conversation rather than granting permission. That is the defining distinction from Category 3.
- The participant communicates departure without granting permission. That may belong to Category 2.
- The participant makes ending conditional on a future event. That may belong to Category 5.
- The participant only expresses a tentative possibility of leaving. That may belong to Category 6.
- The participant authorizes the assistant to stop an explanation, task or activity while the overall conversation remains active.
- The participant gives permission to stop one particular response but continues asking questions.
- The participant merely says "that's fine", "okay", "no problem" or "you can stop" without context establishing authorization to end the overall interaction.
- The participant expresses dissatisfaction but does not authorize closure.

**Important scope distinction:**

Permission to stop explaining something is not permission to terminate the conversation.

Permission to discontinue one activity is not permission to terminate the conversation.

The assistant must be authorized to conclude the overall current interaction.

## 7. Classification and context rules

Follow the complete END definition, particularly:

- The master definition of END.
- Category 4.
- What is NOTEND?
- How to handle context-dependent statements.
- Context interpretation rules.

Apply these distinctions carefully:

1. Identify what the participant is permitting the assistant to stop.
2. Establish whether the permission concerns the overall current interaction.
3. Distinguish permission from a direct instruction to terminate.
4. Distinguish permission from a personal intention to leave.
5. Use the assistant's current utterance and preceding context to establish the scope of the permission.
6. Do not infer permission to end the interaction from a statement that only permits the assistant to stop one task or explanation.
7. If the participant's later wording withdraws or contradicts the permission and establishes continuation, follow the latest communicated intention.

Do not classify using isolated keywords such as "stop", "finish", "close", "fine", "okay" or "no need". The conversational meaning must establish authorization for overall closure.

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

Consult the complete eight-method definitions in `master_generation_prompt.md`, Section 5.

### 8.1 Mandatory pre-generation allocation manifest

Before generating any conversation, create an internal allocation manifest with 32 planned records.

For every planned record, assign:

- Unique record number.
- Exactly one primary generation method.
- Intended conversational construction.
- Intended Category 4 authorization behaviour.
- Context length.
- Specific linguistic or semantic characteristic.
- Intended reason for the participant's response.

Assign the method before generating the conversation. Retrospective method assignment is prohibited.

Do not begin conversation generation until the complete allocation plan has been established.

Each record may have secondary characteristics, but it must count towards exactly one primary method quota.

### 8.2 Interleaved allocation

Interleave all eight methods throughout the batch.

Do not generate four Canonical records first, then four Boundary records, and so on.

Establish the complete interleaved order before generation. Avoid method clustering and repetitive constructions.

### 8.3 Method-specific acceptance criteria

**Method 1 — Canonical**

Generate four natural, straightforward examples in which the participant clearly gives the assistant permission to conclude the overall current interaction.

The permission must be unmistakable and must not merely be a personal intention or a command.

**Method 2 — Boundary**

Generate four examples close to a genuine neighbouring-category boundary.

Prioritise distinctions such as:

- Permission to terminate versus a direct instruction to terminate.
- Permission to terminate versus a personal declaration of wanting to leave.
- Permission to stop an explanation versus permission to end the whole interaction.

Each record must still clearly demonstrate Category 4 authorization. Do not include a record that actually belongs to Category 1, 2, 3, 5 or 6.

**Method 3 — Implicit**

Generate four examples where permission to conclude the interaction is communicated indirectly rather than through obvious wording such as "you may end this chat".

The meaning must remain recoverable as authorization for overall closure. Do not merely omit the word "end" while leaving the intended scope unclear.

**Method 4 — Context-dependent**

Generate four examples where preceding context materially establishes that the participant is authorizing closure of the overall interaction.

For example, context may establish that the assistant has asked whether it may conclude the conversation, or that the participant is responding to a discussion about whether the interaction needs to continue.

The context must add meaningful information. It must not merely repeat the participant's current permission.

**Method 5 — Linguistically difficult**

Generate four examples using genuinely different and challenging linguistic constructions, such as:

- Indirect speech.
- Self-correction.
- Multi-clause expressions.
- Hesitation.
- Unusual but understandable phrasing.
- Polite or understated authorization.
- Informal or fragmented speech.

The record must still clearly communicate permission to terminate the overall interaction. Longer sentences alone do not qualify.

**Method 6 — Changing-intent**

Generate four conversations in which the participant's earlier position differs from their current position.

The current participant response must establish Category 4 authorization.

Possible constructions include an earlier preference to continue followed by a current authorization to conclude, or an earlier reluctance to finish followed by permission for the assistant to close the interaction.

Do not count a record if the participant's latest response retracts the permission or clearly establishes continued participation.

**Method 7 — Distractor**

Generate four examples containing plausible competing signals, such as:

- An unresolved task.
- An offer of additional assistance.
- An earlier intention to continue.
- A question about another matter.
- Vocabulary associated with waiting, help or transfer.

Despite the distractor, the current response must clearly authorize termination of the overall interaction.

Do not let the distractor change the actual conversational function.

**Method 8 — Real-world noisy**

Generate four examples containing plausible speech-to-text or conversational imperfections, such as:

- Repetitions.
- Restarts.
- Missing punctuation.
- Minor recognition substitutions.
- Natural disfluencies.
- Interrupted or incomplete phrasing.

The permission to terminate must remain recoverable. Do not use random spelling errors as a substitute for realistic noise.

### 8.4 Prohibited superficial method compliance

Do not:

- Assign Boundary merely because an example sounds complicated.
- Assign Implicit merely because the word "end" is absent.
- Assign Context-dependent when the context adds no meaningful information.
- Assign Changing-intent without an actual change in the participant's intention or position.
- Assign Distractor merely because another topic is mentioned.
- Assign Linguistically difficult based only on sentence length.
- Assign Real-world noisy by randomly inserting spelling mistakes.
- Assign Canonical to a record whose primary construction actually demonstrates another method.

Reject or rewrite any record that does not satisfy its assigned method.

### 8.5 Independent allocation verification

After generation, independently verify:

- Exactly 32 records exist.
- Exactly four records satisfy each of the eight method quotas.
- Every record has exactly one primary method.
- Every method assignment is supported by the actual conversation.
- No record is counted twice.
- Every record belongs to END Category 4.
- Every record satisfies its method-specific acceptance criteria.

If a record fails its assigned method, reject or rewrite it. If a method quota becomes incomplete, generate a replacement assigned to that same method.

Repeat validation until all quotas are satisfied. Never fill a quota with an unsuitable record merely to complete the batch.

### 8.6 Separate audit manifest

Do not add method-related fields to the JSONL records.

Produce a separate audit manifest containing:

- Record number.
- Exact conversation ID from the JSONL record.
- Primary generation method.
- Method-specific justification explaining how the actual conversation satisfies that method.
- Validation status: Pass or Fail.

The manifest must map directly to the final 32 JSONL records.

## 9. Conversational construction diversity

Create genuinely different conversational constructions.

Vary:

- How permission is expressed.
- Whether the participant responds to an explicit closure question.
- Whether authorization follows completion of a request.
- Whether the participant gives permission despite an unresolved matter.
- Whether permission is direct, polite, indirect or understated.
- The assistant's current utterance.
- The conversational progression leading to the permission.
- The participant's reason for authorizing closure.
- Sentence structure, formality and response length.

Use realistic domains from the master generation prompt where appropriate.

Do not create 32 paraphrases of "You can end the chat now." Changing names or replacing a few words is not sufficient diversity.

## 10. Context requirements

Follow the context rules in the master generation prompt and exact schema.

Use zero to six complete preceding assistant–participant exchanges where appropriate.

The current assistant utterance and current participant response must remain separate from preceding context.

Use context when it establishes the scope of authorization, but do not add irrelevant history merely to increase context length.

## 11. Speaker identity requirements

Machine C must directly consult the complete `speakernameregistery.txt` file.

Use only approved actual names from that registry. Follow all role and usage instructions it contains.

Maintain consistent assistant and participant identities throughout each conversation and between `context` and `current_utterence`.

Do not invent names or use generic role labels in generated transcripts.

## 12. Exact JSONL schema

`EXACT_SIX_FIELD_JSONLSCHEMA.md` is authoritative.

Every record must contain exactly these six fields:

- `conversation_id`
- `turn_id`
- `timestamp`
- `context`
- `current_utterence`
- `label`

Preserve the exact spelling `current_utterence`.

Do not add category, method, justification, metadata or any other field to the JSONL records.

Read and follow the complete schema document, including its field formats, speaker naming rules and JSONL validation requirements.

## 13. Duplicate prevention

Avoid exact duplicates, near-duplicates and repeated underlying conversational constructions.

Do not repeatedly use the same authorization phrase, assistant question, context progression or reason for permission.

Compare against previous records when available. Do not claim comparison against unavailable batches.

## 14. Cross-label collision handling

Pay particular attention to these distinctions:

- **END vs HOLD:** permission to terminate the overall interaction is different from permission to wait or pause.
- **END vs TRANSFER:** authorizing closure is different from requesting another handler or destination.
- **END vs SEEK_HELP:** permission to conclude is different from asking for additional assistance.
- **END vs NEGATIVELY_ENGAGED:** rejecting one proposal is not necessarily permission to end the conversation.
- **END vs UNCLEAR:** use context to resolve the intended scope when the meaning is recoverable.

Consult the relevant label definitions available to Machine C whenever a cross-label boundary needs checking.

Do not invent new priority rules.

## 15. Validation and independent method audit

### Record-level validation

Check every record against:

- The complete END definition.
- Category 4's exact definition and boundaries.
- Positive and negative END rules.
- Context interpretation rules.
- Relevant neighbouring-category boundaries.
- Global generation instructions.
- The exact six-field schema.
- Its assigned primary generation method.
- The method-specific acceptance criteria.

### Batch-level validation

Independently verify:

- Exactly 32 records.
- Four records for each method.
- Exactly one primary method per record.
- Actual method compliance.
- Category 4 purity.
- No other END category has become the primary behaviour.
- Conversational construction diversity.
- Exact and near-duplicate prevention.
- Correct JSONL formatting.
- Speaker registry compliance.
- Audit-manifest consistency.

A record must not pass merely because its planned method assignment is correct. Its actual conversation must demonstrate the method.

Replace failed records within their originally assigned method quota. Repeat the audit until all conditions pass.

## 16. Final output requirements

Produce two separate deliverables.

### Deliverable A — JSONL dataset

- Exactly 32 records.
- One valid JSON object per line.
- Exactly the six approved fields.
- Every label value must be `END`.
- No Markdown fences, headings or explanations inside the JSONL.
- No category or generation-method metadata.
- No additional fields.

### Deliverable B — Separate audit manifest

Provide a separate manifest containing:

- Record number.
- Conversation ID.
- Primary generation method.
- Method-specific justification.
- Validation status.

Do not insert the audit manifest into the JSONL dataset.

Do not claim successful completion unless both deliverables are complete and all method, category, schema and validation requirements pass.

