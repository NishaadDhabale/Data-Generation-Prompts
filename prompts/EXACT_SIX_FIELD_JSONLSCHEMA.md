# EXACT SIX-FIELD JSONL SCHEMA SPECIFICATION

## 1. Mandatory Output Structure

Every generated conversational record MUST contain exactly six fields.

The schema is fixed across all eight classification labels and every category within those labels.

The six fields are:

1. `conversation_id`
2. `turn_id`
3. `timestamp`
4. `context`
5. `current_utterence`
6. `label`

Do not rename, remove, reorder, or introduce additional fields.

**Important:** The field name `current_utterence` is intentionally spelled this way. Do not correct it to `current_utterance`.

The `context` field MUST be a string, not an array, list, object, or nested JSON structure.

### Canonical JSONL template

```json
{"conversation_id":"conversations_<unique_id>","turn_id":"turn_<unique_id>","timestamp":"<timestamp>","context":"<previous conversational exchanges>","current_utterence":"<current assistant message> <current participant response>","label":"<TARGET_LABEL>"}
```

Every record must follow this structure.

---

## 2. Field-by-Field Specification

### Field 1: `conversation_id`

**Data type:** String

**Purpose:** Identifies the continuous conversation to which the target interaction belongs.

**Required format:**

`conversations_<unique_alphanumeric_identifier>`

Examples:

- `conversations_H7mQ2vLp`
- `conversations_K8pR4nXa`
- `conversations_M3vT9cWd`

**Generation requirements:**

1. Use the exact `conversations_` prefix.
2. Generate a unique alphanumeric suffix.
3. Avoid sequential identifiers such as `conversation_001`.
4. Every independently constructed conversation must receive a different conversation ID.
5. If multiple records represent different target turns from the same continuous conversation, retain the same conversation ID.
6. Every unrelated conversation must have a different conversation ID.
7. Never reuse an ID merely to group records belonging to the same label, category or generation batch.
8. When previous batches are supplied, check that new IDs do not conflict with previously generated conversation IDs.

The ID must be a string enclosed in double quotation marks.
### Field 2: `turn_id`

**Data type:** String

**Purpose:** Uniquely identifies the specific target interaction being classified.

**Required format:**

`turn_<unique_alphanumeric_identifier>`

Examples:

- `turn_B4xN9cRa`
- `turn_P7mK2vLd`
- `turn_R5qT8nXa`

**Generation requirements:**

1. Use the exact `turn_` prefix.
2. Generate a unique alphanumeric suffix.
3. Every record must have a different turn ID.
4. Never reuse a turn ID, even when two records share the same conversation ID.
5. Do not use the conversation ID as the turn ID.
6. Keep turn IDs independent of the classification label and category.
7. The turn ID must identify the current target interaction, not an earlier exchange in the context.
8. When previous batches are supplied, check new turn IDs against all previously generated turn IDs.
9. When previous batches are unavailable, verify uniqueness within the current batch without claiming cross-batch verification.

The ID must be a string enclosed in double quotation marks.
### Field 3: `timestamp`

**Data type:** String

**Purpose:** Represents the approximate elapsed conversation time at which the current target interaction occurs.

**Required format:**

`minutes:seconds`

Examples:

- `"0:08"`
- `"0:42"`
- `"1:15"`
- `"3:27"`
- `"8:04"`
- `"12:36"`

**Generation requirements:**

1. Always store the timestamp as a string.
2. Use minutes and seconds separated by a colon.
3. Seconds must be between `00` and `59`.
4. Use plausible elapsed times for the represented conversation.
5. The timestamp must correspond to the current target interaction.
6. For multiple records from the same continuous conversation, timestamps should reflect the chronological order of their target turns.
7. Do not require timestamps from independent conversations to follow any common sequence.
8. Avoid assigning identical timestamps to every record.
9. Do not use calendar dates or ISO timestamps.

Invalid examples:

- `5:48` — not a string.
- `"5 minutes"` — incorrect format.
- `"2:75"` — invalid seconds.
- `"2026-12-29"` — not an elapsed conversation timestamp.
### Field 4: `context`

**Data type:** String

**Purpose:** Contains the preceding conversation history needed to interpret the current interaction correctly.

**This field is NOT an array.**

It must contain a plain-text conversational transcript stored inside one JSON string.

#### 4.1 Context length

The context must vary naturally from zero to six complete preceding assistant–participant exchanges.

One complete exchange consists of:

1. One assistant message.
2. One participant response.

The context may therefore contain:

| Context level | Previous exchanges | Total previous messages |
|---|---:|---:|
| Level 0 | 0 | 0 |
| Level 1 | 1 | 2 |
| Level 2 | 2 | 4 |
| Level 3 | 3 | 6 |
| Level 4 | 4 | 8 |
| Level 5 | 5 | 10 |
| Level 6 | 6 | 12 |

These are maximum structural levels, not mandatory context lengths for every record.

Do not force six exchanges into every record.

Use the amount of preceding dialogue that would realistically occur before the current interaction.
#### Context distribution across a batch

When generating a batch, context lengths must be deliberately varied rather than selected randomly without monitoring.

The generation process should:

1. Include records with zero preceding exchanges.
2. Include records with one preceding exchange.
3. Include records with two preceding exchanges.
4. Include records with three preceding exchanges.
5. Include records with four preceding exchanges.
6. Include records with five preceding exchanges.
7. Include records with six preceding exchanges.

For batch sizes large enough to accommodate all seven levels, distribute context lengths as evenly as mathematically possible unless the batch-specific generation instructions specify a different distribution.

For example, a 32-record batch can use:

| Previous exchanges | Records |
|---|---:|
| 0 | 4 |
| 1 | 5 |
| 2 | 5 |
| 3 | 5 |
| 4 | 5 |
| 5 | 4 |
| 6 | 4 |
| **Total** | **32** |

Do not sacrifice conversational realism merely to satisfy a context-length allocation.

#### 4.2 Zero-context records

When no preceding conversational history is needed, the context must be an empty string:

`"context":""`

Do not use:

- `"context":null`
- `"context":[]`
- `"context":{}`
- `"context":"No previous context"`
- `"context":"N/A"`

An empty string is the only valid representation of zero preceding exchanges.

#### 4.3 Context formatting

For non-empty context, include the preceding messages in chronological order.

Use the following generalized format:

`"context":"<Assistant speaker>: <assistant message> <Participant speaker>: <participant response> <Assistant speaker>: <assistant message> <Participant speaker>: <participant response>"`

Example:

```json
"context":"Rachel: Have you received the revised application? Daniel: Yes, I received it this morning. Rachel: Were you able to check the updated information? Daniel: I noticed that the registration date is still incorrect."
```

Formatting requirements:

1. Keep the entire transcript inside one string.
2. Separate consecutive speaker turns with spaces, following the canonical example.
3. Identify the speaker before each message.
4. Maintain chronological order.
5. Include only preceding messages.
6. Do not include the current target interaction in this field.
7. Do not include labels, annotations, explanations, or metadata inside the transcript.
8. Do not convert the transcript into an array of message objects.
9. Do not add nested quotation marks unnecessarily.

#### 4.4 Context must contain genuine conversational history

The context should provide realistic preceding interactions.

Depending on the record, it may contain:

- A conversation beginning with an initial question.
- An assistant explaining a process.
- A participant responding to an explanation.
- A participant asking a follow-up question.
- An assistant requesting additional information.
- A participant correcting previously supplied information.
- A conversation involving repeated attempts to resolve an issue.
- A conversation involving a change in participant intent.
- A conversation involving a misunderstanding or clarification.
- A conversation involving a decision reached after several exchanges.

Do not create artificial history simply to increase context length.

The history must be consistent with the current interaction.

#### 4.5 Context and current interaction separation

This distinction is mandatory.

`context` contains only previous messages.

`current_utterence` contains the current assistant message and the current participant response.

For example:

```json
"context":"Rachel: I have already submitted the corrected document. Daniel: I can see the submission, but the review is still pending."
```

The current interaction is separate:

```json
"current_utterence":"Daniel: The review has not progressed, and I don't have another update. Rachel: I need to speak with someone who can actually resolve this."
```

Do not duplicate the current interaction inside the context.

---

### Field 5: `current_utterence`

**Data type:** String

**Purpose:** Contains the immediate conversational interaction that the classification model must evaluate.

This is the most important field for identifying the current classification target.

It must contain:

1. The current assistant message.
2. The current participant response.

Both messages must be included in the same string.

**Required generalized structure:**

`"current_utterence":"<Assistant speaker>: <current assistant message> <Participant speaker>: <current participant response>"`

Example:

```json
"current_utterence":"Daniel: I can see that the application is still awaiting review. Rachel: Could you connect me with someone who can take responsibility for resolving it?"
```

#### 5.1 Assistant message requirements

The assistant message should represent what the assistant actually says immediately before the participant's current response.

Depending on the scenario, it may:

- Ask a question.
- Provide information.
- Explain a situation.
- Request confirmation.
- Offer assistance.
- State that an action has been completed.
- Explain that an action is pending.
- Clarify an earlier statement.
- Respond to the participant's concern.
- Indicate that no further update is available.

The assistant message must be relevant to the participant's response.

Do not make the assistant message an unrelated introduction or an artificial sentence added solely to produce a particular label.

#### 5.2 Participant response requirements

The participant response is the actual target being classified.

It must be interpreted using:

- Its own wording.
- The immediately preceding assistant message.
- The preceding conversational history, when available.

The response must genuinely represent the requested target label.

Do not classify a record based only on keywords.

The intended meaning and conversational function must support the target label.

#### 5.3 Speaker consistency

The speaker names used in `current_utterence` must correspond to the same speakers used in `context`.

For example, if Rachel and Daniel appear in the context, retain their identities in the current interaction.

Do not randomly change a speaker's identity halfway through a record.

---

### Field 6: `label`

**Data type:** String

**Purpose:** Specifies the single classification label assigned to the current interaction.

The value must be one of the eight approved labels:

- `AFFIRMATIVE_ENGAGED`
- `NEGATIVELY_ENGAGED`
- `SEEK_HELP`
- `CONVERSATION_BREAK`
- `TRANSFER`
- `HOLD`
- `END`
- `UNCLEAR`

**Generation requirements:**

1. Use the exact uppercase label name.
2. Do not introduce alternative spellings.
3. Do not use numeric label IDs.
4. Do not use arrays or multiple labels.
5. Do not include category names in this field.
6. Every record must have exactly one label.
7. Every generated record must belong to the target label specified for the current batch.

For example, when generating END Category 1 records, every record must contain:

`"label":"END"`

Do not include the category number in the JSONL record.

---

## 3. Mandatory Speaker Naming and Identity Rules

All generated records must use names from the approved speaker-name registry supplied for this project.

### 3.1 Approved speaker names

1. Use only names present in the supplied registry.
2. Never invent names outside the registry.
3. Do not use generic role descriptions as transcript speaker labels.
4. Do not treat illustrative names in schema examples as additional approved registry entries.
5. This requirement applies to every utterance in both `context` and `current_utterence`.

The following generic labels are prohibited in generated transcript fields:

- `Assistant:`
- `Participant:`
- `Customer:`
- `Agent:`
- `User:`
- `Speaker 1:`
- `Speaker 2:`

### 3.2 Speaker-role assignment

Before generating each independently constructed conversation:

1. Select two different registered names.
2. Assign one name exclusively to the assistant.
3. Assign the other name exclusively to the participant.
4. Establish and retain this assignment throughout the conversation.
5. Use the same assignment in all preceding exchanges and the current exchange.

Do not infer a speaker's identity from the meaning of an utterance.

Do not decide who is speaking based on whether a sentence sounds like a question, explanation, instruction or response.

Speaker roles must be assigned before dialogue generation.

### 3.3 Correct attribution of every utterance

Every individual utterance must be attributed to the correct registered speaker.

The assistant's name must introduce assistant messages.

The participant's name must introduce participant messages.

The following requirements are mandatory:

- Never attribute an assistant message to the participant.
- Never attribute a participant response to the assistant.
- Never reverse the identities halfway through a conversation.
- Never change speaker identities between `context` and `current_utterence`.
- Never use the same registered name for both roles.
- Never use generic role labels as substitutes for registered names.

### 3.4 Current exchange ordering

The `current_utterence` field must always contain:

1. The current assistant message.
2. The current participant response.

The assistant must appear first and the participant second.

This ordering is mandatory regardless of the order or content of preceding context exchanges.

### 3.5 Context identity consistency

When the context contains preceding exchanges, the same assistant and participant identities must be maintained throughout.

The names must not be exchanged or reassigned between preceding exchanges and the current exchange.

### 3.6 Name diversity

Across a batch:

- Vary registered name combinations.
- Avoid excessive reuse of the same pair.
- Use the registry broadly where appropriate.
- Do not let name diversity replace actual linguistic or conversational diversity.

### 3.7 Mandatory identity validation

Inspect every speaker attribution in every record.

Verify:

1. The speaker name is registered.
2. The speaker has the correct assigned role.
3. The identity remains consistent throughout the conversation.
4. The current assistant message has the assistant's name.
5. The current participant response has the participant's name.
6. No generic speaker labels appear in the generated transcript.

Reject or revise any record that fails these checks.

### 3.8 Mandatory Semantic Speaker-Role Consistency

Speaker identity validation must include both syntactic speaker attribution and semantic speaker-role consistency.

Correct registered speaker names, alternating turns and chronological ordering are necessary but insufficient to establish valid speaker attribution.

#### A. Syntactic speaker consistency

Every generated record must maintain:

1. Two distinct registered speaker names.
2. A fixed assistant-to-name assignment.
3. A fixed participant-to-name assignment.
4. Correct speaker attribution throughout preceding and current exchanges.
5. Correct chronological ordering.
6. Assistant-first and participant-second ordering in the `current_utterence` field.

#### B. Semantic speaker consistency

Every utterance must remain consistent with the attributed speaker's established:

- Conversational role.
- Objectives and intentions.
- Knowledge and responsibilities.
- Personal circumstances and experiences.
- Preferences and decisions.
- Ownership of relevant objects, accounts, devices and appointments.
- Family and interpersonal relationships.
- Previously communicated actions and information.

No unexplained exchange of semantic roles, personal circumstances, intentions, ownership or responsibilities between speakers is permitted.

#### C. Consistency between context and current exchange

The assistant and participant identities established within `context` must remain semantically consistent within `current_utterence`.

The current participant response must be attributable to the same participant whose preceding messages establish the relevant concerns, preferences, intentions or circumstances.

For changing-intent records, the earlier and current intentions must be attributed to the correct participant.

For context-dependent records, contextual evidence must be attributed to the correct speaker or explicitly identified entity.

When `context` is empty, the current exchange must independently preserve coherent and distinguishable assistant and participant roles.

#### D. Personal-reference validation

First-person, second-person and collective references must remain semantically consistent throughout the conversation.

Validate references to personal possessions, appointments, accounts, previous actions, experiences, preferences, relationships and decision-making responsibilities.

Do not mechanically prohibit first-person expressions or infer speaker identity from question-answer patterns.

Natural collaborative dialogue and legitimate changes in conversational function are permitted when they remain consistent with the established speaker identities and conversational circumstances.

#### E. Mandatory semantic validation

Inspect the meaning of every preceding and current utterance in addition to checking speaker names and message ordering.

Reject any record containing:

- Unexplained semantic speaker-role reversal.
- Incorrect ownership attribution.
- Incorrect attribution of earlier intentions or preferences.
- Inconsistent personal references.
- Unexplained transfer of responsibilities between speakers.
- Semantic contradiction between preceding speaker roles and the current exchange.

Correct or regenerate the affected record and repeat all applicable validation checks before acceptance.

A record that passes syntactic attribution but fails semantic attribution must not be included in the final dataset or receive a Pass status in the audit manifest.

#### F. Schema preservation

These requirements apply to both `context` and `current_utterence`.

Semantic role assignments, ownership mappings, attribution explanations and validation results may be maintained internally or in a separate authorized audit artifact.

They must not be added to the permanent JSONL record.

The exact six-field structure, field names, field order and field types remain unchanged.

This requirement is mandatory across all eight labels, all categories and all generation methods.


## 4. JSONL Formatting Requirements

The final dataset must be directly copyable into a `.jsonl` file.

### 4.1 One record per line

Every line must contain exactly one complete JSON object.

Each record must be independently parseable as valid JSON.

Example:

```jsonl
{"conversation_id":"conversations_H7mQ2vLp","turn_id":"turn_B4xN9cRa","timestamp":"1:18","context":"","current_utterence":"Rachel: Is there anything else you would like me to explain about the registration? Daniel: No, that covers everything. I'd like to end the conversation here.","label":"END"}
{"conversation_id":"conversations_K8pR4nXa","turn_id":"turn_P7mK2vLd","timestamp":"3:42","context":"Arjun: Have you submitted the requested information? Priya: Yes, I have already sent it.","current_utterence":"Arjun: The submission has been received and is awaiting review. Priya: All right, I don't need to discuss anything further. Thank you.","label":"END"}
```

The two records must be separated by an actual newline character.

Do not join consecutive JSON objects on the same line.

Do not place commas between separate records.

Do not wrap the records in an outer JSON array.

The names in these examples are illustrative only. Actual generated records must use names from the supplied approved speaker-name registry.
### 4.2 JSON validity

Every record must:

- Use double quotation marks around all keys.
- Use double quotation marks around all string values.
- Avoid trailing commas.
- Avoid comments.

### 4.3 Prohibited output structures

Do not produce:

- A JSON array containing all records.
- Multiple records inside one JSON object.
- Markdown tables as dataset output.
- Python dictionaries.
- Single-quoted JSON-like objects.
- Extra metadata fields.
- Explanatory text between records.
- Numbered records.
- Markdown code fences around the actual generated batch.

### 4.4 No additional fields

The following are prohibited:

- `text`
- `current_utterance`
- `label_id`
- `category`
- `category_id`
- `generation_method`
- `speaker_names`
- `context_length`
- `reason`
- `explanation`

These may be useful internally during generation or auditing, but they must never appear in the final six-field JSONL records.

---
## 4.5 Mandatory Transcript Content Validation

The `context` and `current_utterence` fields must contain plain-text conversational transcripts consisting exclusively of correctly attributed speaker messages.

Both fields must satisfy the following mandatory requirements:

1. No square bracket opening or closing characters.
2. No transcript annotations or editorial descriptions of speech.
3. No artificial noise markers or missing-content placeholders.
4. No phonetic transcription notation unless explicitly required and authorized by the dataset specification.
5. No Unicode replacement characters or artificial corruption symbols.
6. No label names, category descriptions, classification explanations or generation-method metadata inserted as annotations.
7. No empty current assistant or participant utterances.
8. No unescaped line breaks that invalidate the JSONL record.

These restrictions apply to the decoded string values of `context` and `current_utterence`. They do not prohibit required JSON structural syntax or explanatory notation in reference documents.

Every record must be parsed using a standard JSON parser before acceptance.

Perform both automated character-level validation and semantic transcript-content validation.

Any violation requires rejection and regeneration followed by complete revalidation.

No additional fields may be introduced.

The final batch must contain zero prohibited transcript-content violations.
### Natural STT Punctuation and Content Requirements

Both `context` and `current_utterence` must follow the global natural spoken-language transcription standard.

The following are mandatory:

1. Zero three-dot ellipses.
2. Zero Unicode ellipsis characters.
3. Zero square bracket characters.
4. Zero trailing commas at the end of individual speaker utterances.
5. Zero artificial transcript annotations.
6. Zero prohibited phonetic notation or artificial corruption characters.

Ordinary punctuation, natural spoken fillers, repetitions, false starts, self-corrections and informal grammar are permitted.

Do not remove natural speech characteristics merely to improve grammatical correctness.

These restrictions apply to the decoded conversational string values, not the punctuation required by JSON syntax.

Perform automated validation of prohibited patterns and independent semantic validation of realistic spoken-language content before releasing the dataset.

## 5. Final Validation Checklist

Before returning a generated batch, validate every record.

| Validation | Required condition |
|---|---|
| Field count | Exactly six |
| Field names | Exact approved spelling and order |
| `conversation_id` | Valid unique conversation identifier |
| `turn_id` | Valid unique turn identifier |
| `timestamp` | Valid elapsed-time string |
| `context` | String, never an array |
| Context length | Zero to six complete preceding exchanges |
| Empty context | Represented as `""` |
| Context chronology | Oldest to newest |
| Context completeness | Every preceding exchange has assistant and participant messages |
| Current interaction | Assistant message followed by participant response |
| Context separation | Current interaction not duplicated in context |
| Speaker registry | All transcript speaker names are registered |
| Speaker attribution | Every utterance attributed to its correct speaker |
| Speaker consistency | Same identities throughout the conversation |
| Label | Exactly one approved uppercase label |
| JSON validity | Every line parses independently |
| JSONL structure | One JSON object per line |
| Extra fields | None |
| Output commentary | None |

### Additional ID validation

- Check conversation IDs for uniqueness across independent conversations.
- Check turn IDs for uniqueness across all records.
- Reuse a conversation ID only when records genuinely belong to the same continuous conversation.
- Do not reuse a turn ID.

### Additional speaker-attribution validation

Do not merely check whether two registered names appear in the record.

Inspect every individual utterance and verify that its speaker matches the previously assigned conversational role.

### Final instruction

The six-field schema is immutable.

All generated records must conform to it, regardless of target label, category, generation method, conversation length, speaker names or linguistic style.

The final output must be raw, valid, directly copyable JSONL.
## DISTINCTION BETWEEN ROLE NOTATION AND GENERATED SPEAKER NAMES

Generic identifiers such as `Assistant:`, `User:`, `Participant:`, `Customer:`, and `Agent:` may be used in project reference documents, classification definitions, category descriptions, explanatory material, and illustrative examples.

These identifiers describe conversational roles. They are not permitted as speaker names in generated JSONL records.

When generating dataset records:

1. Replace generic role identifiers with actual names from the approved speaker-name registry.
2. Preserve the original role assignment.
3. Maintain the same identity throughout the entire conversation.
4. Keep the assistant and participant roles distinct.
5. Always place the assistant message first and the participant response second in `current_utterence`.

The permission to use generic role identifiers in reference material must never be interpreted as permission to use them in generated dataset records.