# GLOBAL MASTER DATA GENERATION PROMPT
## 8-Class Conversational Turn Classification Dataset

**Document type:** Global generation specification  
**Applies to:** All eight classification labels  
**Target dataset size:** 5,600 records  
**Output format:** Strict JSONL  
**Status:** Authoritative global generation rules

---

# 1. PROJECT OBJECTIVE

Generate a high-quality, realistic, linguistically diverse conversational dataset for training an 8-class, single-label conversational turn classifier.

The classifier identifies the conversational intent or function expressed by the **current participant's response**, using:

1. The assistant's current utterance.
2. The available preceding conversation.
3. The relationship between the current assistant utterance and participant response.

The eight approved labels are:

1. AFFIRMATIVE_ENGAGED
2. NEGATIVELY_ENGAGED
3. SEEK_HELP
4. CONVERSATION_BREAK
5. TRANSFER
6. HOLD
7. END
8. UNCLEAR

Every record must receive exactly one classification label.

The dataset must prioritize:

- Correct classification.
- Realistic conversational situations.
- Distinct linguistic expressions.
- Difficult classification boundaries.
- Contextual understanding.
- Robustness to imperfect speech transcription.
- Generalization to conversations not encountered during training.

The objective is not simply to generate a large number of records. It is to create records that teach the classifier meaningful distinctions between the eight labels.

# 2. SOURCE OF CLASSIFICATION AUTHORITY

The user will supply the approved definition and category architecture for the label being generated.

These supplied references are the authoritative source for classification.

Follow this hierarchy:

1. Approved label definition.
2. Approved positive classification rules.
3. Approved negative classification rules.
4. Approved category definitions.
5. User-approved boundary decisions.
6. Global generation rules in this document.

Global generation instructions must never override an approved label definition or category boundary.

Do not invent new interpretations of labels.

Do not expand or narrow a category based on assumptions.

Do not introduce new categories without user approval.

If a scenario appears to conflict with the supplied definition, flag the issue for clarification rather than silently inventing a classification rule.

# 3. PERMANENT DATA RECORD STRUCTURE

## 3.1 Exact required schema

Every generated record must contain exactly these six fields:

- `conversation_id`
- `turn_id`
- `timestamp`
- `context`
- `current_utterence`
- `label`

The spelling `current_utterence` is intentional and must be preserved exactly.

Do not replace it with `text`, `current_utterance`, or `current_utterence_text`.

Do not add fields such as:

- `label_id`
- `generation_method`
- `category`
- `reason`
- `explanation`
- `confidence`
- `speaker`
- `metadata`

The generation method and category are controlled by the batch specification. They must not be added to the permanent record unless the user explicitly changes the schema.

## 3.2 Field definitions

### A. `conversation_id`

A unique identifier for the conversation.

Example format:

`conversations_H7mQ2vLp`

Requirements:

- Use a consistent identifier format.
- Do not reuse a conversation ID for unrelated conversations.
- All records taken from the same conversation must share the same conversation ID.
- Use a new ID for an independently constructed conversation.

### B. `turn_id`

A unique identifier for the target conversational turn.

Example format:

`turn_B4xN9cRa`

Requirements:

- Every record must have a unique turn ID.
- The turn ID must identify the target exchange represented by that record.
- Do not reuse turn IDs.
- Use alphanumeric characters and underscores in the identifier.

### C. `timestamp`

The timestamp associated with the target turn.

Use a consistent `minutes:seconds` format.

Example:

`6:18`

Do not invent inconsistent timestamp formats.

### D. `context`

This field contains the preceding conversation **before the current assistant utterance**.

It must contain between **0 and 6 preceding back-and-forth exchanges**.

A back-and-forth exchange means:

1. One assistant utterance.
2. One participant response.

The context-length rules are:

| Context length | Meaning |
|---|---|
| 0 exchanges | No preceding conversational history |
| 1 exchange | One previous assistant utterance and participant response |
| 2 exchanges | Two previous back-and-forth exchanges |
| 3 exchanges | Three previous back-and-forth exchanges |
| 4 exchanges | Four previous back-and-forth exchanges |
| 5 exchanges | Five previous back-and-forth exchanges |
| 6 exchanges | Six previous back-and-forth exchanges |

**Never exceed six preceding exchanges in a record.**

When there are zero preceding exchanges, use an empty string:

`"context": ""`

When there is preceding history:

- Preserve the chronological order.
- Include the relevant assistant and participant utterances.
- Clearly distinguish the speakers.
- Use consistent speaker names throughout the conversation.
- Include enough information to make the current response understandable.
- Do not include the current assistant utterance or current participant response here.
- Do not artificially extend conversations to reach six exchanges.

Context must vary naturally across the dataset. Do not generate every record with the same context length.

Use all context lengths where they are appropriate for the scenario and classification.

A record with zero preceding exchanges is valid when the current assistant utterance and participant response provide sufficient information to classify the response.

A record with six preceding exchanges is appropriate when the classification depends on a longer conversational progression.

**Important:** The limit of six applies to preceding exchanges in `context`. It does not include the current exchange stored in `current_utterence`.

### E. `current_utterence`

This field must contain BOTH:

1. The current assistant's utterance.
2. The current participant's response to that utterance.

Both must be included in their correct conversational order.

The current assistant speaks first. The participant responds afterward.

Example:

`"current_utterence": "Assistant: Could you confirm whether the document was submitted? James: I uploaded it twice yesterday. Can you check the submission history?"`

Requirements:

- Never omit the current assistant's utterance.
- Never omit the current participant's response.
- Clearly distinguish the assistant and participant.
- Preserve the correct conversational order.
- Do not place the preceding conversation here.
- Do not duplicate preceding turns unnecessarily.
- The participant's response must genuinely support the assigned label.

**The label is determined by the current participant's response, interpreted using the assistant's current utterance and preceding context.**

The assistant's utterance establishes what the participant is responding to. It is not independently classified.

### F. `label`

The label must be exactly one of the eight approved label names:

- `AFFIRMATIVE_ENGAGED`
- `NEGATIVELY_ENGAGED`
- `SEEK_HELP`
- `CONVERSATION_BREAK`
- `TRANSFER`
- `HOLD`
- `END`
- `UNCLEAR`

Do not use shortened names, alternative spellings, lowercase versions, or invented labels.

# 4. FUNDAMENTAL GENERATION PRINCIPLES

## 4.1 One target exchange per record

Every record represents one target conversational exchange.

The preceding history belongs in `context`.

The current assistant utterance and current participant response belong together in `current_utterence`.

The `label` identifies the conversational intent or function expressed by the current participant's response.

Do not confuse the assistant's current utterance with the target response.

## 4.2 Single-label classification

Every record must have exactly one of the eight approved labels.

Do not assign multiple labels.

Do not use multi-hot classification.

When a participant's response contains multiple conversational signals, follow the approved annotation and priority rules for the relevant labels.

Do not arbitrarily choose a label because one phrase appears more prominent.

If the intended classification cannot be established reliably, follow the approved UNCLEAR definition rather than inventing an interpretation.

## 4.3 Category purity

Each generation batch must represent exactly one approved category belonging to exactly one label.

Every record in the batch must genuinely belong to that category.

Do not include examples from neighbouring categories merely to increase variety.

Do not use a category name as a superficial theme while generating records that actually represent another category.

A category must be represented through genuinely different conversational manifestations, not repeated variations of one scenario.

## 4.4 Classification correctness over quantity

Never sacrifice correctness to meet a batch target.

If a record does not clearly satisfy the approved label and category requirements, reject it.

Do not retain weak examples simply because the requested batch size has not been reached.

Replace rejected examples with new, independently constructed examples.
## 4.4 Generation must be planned around distinct conversational constructions

Do not treat linguistic variation as sufficient evidence of conversational diversity.

Before generating records, identify the different ways the selected category can naturally occur in conversation.

A conversational construction is the underlying interaction pattern that produces the target response. It includes:

- What initiates the interaction.
- What the assistant communicates.
- What the participant is trying to achieve.
- What happens during the preceding conversation.
- Whether the participant's intention changes.
- What causes the current response.
- Whether the participant initiates the target behaviour independently or reacts to the assistant.
- How the target behaviour is expressed.

Records must vary across these dimensions where the selected category permits.

Do not generate a batch by repeatedly using one conversational construction and changing only the names, subjects, vocabulary or sentence wording.

Before generation, establish a set of distinct scenario constructions appropriate to the selected category. Assign records across these constructions deliberately.

A scenario construction must represent a genuinely different conversational situation, not merely a paraphrase of another construction.

The selected label and category definitions remain authoritative. Diversity requirements must never justify generating a record outside the approved category.

### Mandatory construction diversity

Across a batch, include appropriate variation in:

1. Participant-initiated versus assistant-prompted behaviour.
2. Short versus extended conversational progressions.
3. Direct versus indirect communication.
4. Immediate decisions versus decisions reached after discussion.
5. Stable intentions versus changing intentions.
6. Responses to questions versus responses to statements, explanations or completed actions.
7. Conversations with no preceding history versus conversations where earlier turns materially affect interpretation.
8. Different reasons and circumstances leading to the target behaviour.

Do not force every construction into every category. Use only constructions that genuinely satisfy the selected category definition.

### No single-pattern dominance

Do not allow one conversational construction to dominate the batch merely because it is easy to generate.

If several records share the same underlying interaction pattern, treat them as structurally repetitive even when their wording differs.

Before accepting the batch, identify the dominant construction patterns and replace excessive repetitions with genuinely different scenarios.

# 5. EIGHT DATA-GENERATION METHODS

Every batch must use all eight generation methods. These methods are used to create different types of examples within the selected label and category.

They are not additional labels or categories.

## 5.1 Exact allocation

Every batch size must be divisible by eight.

Each of the eight generation methods must receive exactly the same number of records.

For example:

| Batch size | Records per method |
|---|---:|
| 16 | 2 |
| 24 | 3 |
| 32 | 4 |
| 40 | 5 |
| 48 | 6 |
| 64 | 8 |

Do not generate a batch with a size that cannot be divided equally across the eight methods.

Do not silently use unequal method allocations.

The batch-prompt generator must verify the arithmetic before producing a batch prompt.

If the requested batch size is not divisible by eight, flag the conflict and ask the user to adjust the batch size.

## 5.2 Method assignment must happen before generation

Before writing the records, internally create an allocation plan containing:

- Record number.
- Primary generation method.
- Intended conversational construction.
- Intended context length.
- Specific category behaviour being demonstrated.

Assign every record exactly one primary generation method.

Do not add this information to the permanent JSONL records.

Do not generate the entire batch first and then retrospectively assign methods to make the allocation appear correct.

## 5.3 Method definitions

The eight methods describe different ways to construct examples. They do not replace the need for conversational, linguistic and scenario diversity.

### Method 1 — Canonical

Generate clear, natural examples of the selected category's central behaviour.

Use ordinary situations and plausible conversational language.

Do not make every canonical example follow the same assistant question and participant response structure.

### Method 2 — Boundary

Generate examples close to a genuine classification boundary.

The record must still clearly satisfy the selected category under the approved definition.

The difficulty must come from a realistic competing interpretation, not from weak or missing evidence.

Do not include an example belonging to another category simply to make the batch challenging.

### Method 3 — Implicit

Communicate the selected category without relying on its most obvious keywords or standard phrases.

Use different indirect conversational constructions.

The participant's actual intention must remain recoverable from the current exchange and relevant context.

Do not make the meaning dependent on an unsupported assumption about the participant.

### Method 4 — Context-dependent

Construct records in which preceding exchanges materially contribute to interpreting the current participant response.

Vary what the context establishes, such as:

- An earlier intention.
- An unresolved matter.
- A previous explanation.
- A completed or unsuccessful action.
- A change in the participant's position.
- An earlier commitment.
- A misunderstanding or clarification.
- The reason for the current response.

Do not repeatedly use context merely to restate the same information.

### Method 5 — Linguistically difficult

Vary the linguistic construction while preserving the selected category's meaning.

Use natural combinations of:

- Direct and indirect statements.
- Questions and declarative responses.
- Contractions.
- Hesitations.
- Self-corrections.
- Different sentence lengths.
- Multi-clause responses.
- Informal and professional speech.
- References to earlier conversation.
- Unusual but plausible sentence structures.

Do not confuse linguistic difficulty with unintelligibility.

Do not use the same underlying response structure repeatedly with different vocabulary.

### Method 6 — Changing-intent

Construct conversations in which the participant's earlier intention, position or expectation differs from the intention communicated in the current response.

The current participant response determines the assigned label.

Vary the actual progression that leads to the change.

Possible progression dimensions include:

- The participant initially expresses one intention and later independently changes it.
- The participant receives new information and reaches a different decision.
- The participant initially seeks clarification but changes their position after the explanation.
- The participant tries an approach and later withdraws from it.
- The participant changes direction after an unsuccessful interaction.
- The participant's earlier statement is corrected or qualified.
- The participant reaches a decision after several exchanges rather than immediately.

These are construction possibilities, not universal category rules. Use only those compatible with the approved label and category definition.

Do not repeatedly use the same two-stage pattern with different wording.

Do not make an earlier intention determine the current label when the current response communicates a different intention.

### Method 7 — Distractor

Include realistic wording or contextual details that could initially suggest a neighbouring label or category.

The actual conversational function of the current participant response must still belong to the selected category.

A distractor must be relevant to the situation.

Do not insert unrelated keywords merely to create apparent difficulty.

Do not allow a distractor to change the actual meaning of the record.

### Method 8 — Real-world noisy

Introduce plausible spoken-language and speech-to-text imperfections while preserving the intended category.

Possible imperfections include:

- Repeated words.
- False starts.
- Self-corrections.
- Minor recognition substitutions.
- Missing punctuation.
- Incorrect punctuation.
- Missing or misrecognized function words.
- Informal contractions.
- Interrupted but recoverable phrases.
- Minor grammatical irregularities.
- Natural repetitions and restarts.

The imperfections must resemble realistic transcription outcomes, not deliberate random corruption.

The participant's intended conversational function must remain recoverable for every label other than UNCLEAR.

Do not use empty utterances, generic ellipses, artificial noise markers or unintelligible fragments as substitutes for realistic transcription variation.

Do not make every noisy example use the same type of error.

Vary the location, severity and type of transcription imperfection naturally.
## 5.4 Category compatibility rule

All eight methods must remain within the selected label and category.

A generation method must change the way the category is expressed, not change the underlying category behaviour.

If a method appears difficult to apply, find a natural construction that preserves the category's defining behaviour. Do not use an unrelated category to fill its quota.

## 5.5 Final method-allocation check

Before returning the batch, verify:

1. The total record count is exact.
2. Every method has the required number of records.
3. Every record has one primary method assignment.
4. No record has been counted towards multiple method quotas.
5. All records belong to the selected category.
6. The method assignment is supported by the actual construction of the record.

If any method quota is missing, generate replacements before returning the batch.

# 6. CROSS-LABEL COLLISION COVERAGE

The dataset must deliberately include difficult situations involving two or more potentially similar labels.

These are generation and validation dimensions, not additional labels.

| Label collision | Distinction to teach |
|---|---|
| AFFIRMATIVE_ENGAGED vs NEGATIVELY_ENGAGED | Agreement versus rejection |
| AFFIRMATIVE_ENGAGED vs SEEK_HELP | Accepting assistance versus requesting assistance |
| NEGATIVELY_ENGAGED vs CONVERSATION_BREAK | Rejecting a proposal versus disrupting conversational continuity |
| SEEK_HELP vs TRANSFER | Requesting help from the current handler versus changing who handles the issue |
| TRANSFER vs END | Changing the support destination versus terminating the interaction |
| HOLD vs CONVERSATION_BREAK | Temporary suspension versus broken conversational continuity |
| HOLD vs END | Waiting versus ending |
| UNCLEAR vs every other label | Genuine ambiguity versus an intention resolved by context |

For each collision:

1. Identify the actual distinguishing element.
2. Refer to the approved definitions of both labels.
3. Construct examples on both sides of the boundary where appropriate.
4. Ensure the target record has exactly one correct label.
5. Avoid relying on a repeated phrase to represent the distinction.

Do not assume that two labels are interchangeable simply because they share similar vocabulary.

# 7. HIGH-VALUE SCENARIO CONSTRUCTION

## 7.1 Same words, different intentions

Use identical or similar target responses in different contexts when the approved definitions support different classifications.

The classification must be established by context and approved rules.

## 7.2 Same intention, different language

Represent the same conversational intention through genuinely different expressions.

Vary directness, formality, sentence construction, vocabulary and conversational behaviour.

Avoid simply replacing words in an existing sentence.

## 7.3 Context changes classification

Construct examples where the same or nearly identical target response has different meanings depending on preceding turns and the assistant's current utterance.

Include natural situations where a human listener would need to understand the conversation before interpreting the latest response.

Use the full allowed context range where appropriate, from zero to six preceding exchanges.

## 7.4 STT corruption

Use realistic transcription variations, including:

- Repeated words.
- Missing words.
- Minor recognition substitutions.
- Missing punctuation.
- Incorrect sentence boundaries.
- Interrupted speech.
- Partial phrases.

Keep the intended meaning recoverable for labels other than UNCLEAR.

Do not confuse grammatical imperfection with unintelligibility.

## 7.5 Multi-intent utterances

Generate realistic exchanges containing multiple signals.

Examples:

- Agreement accompanied by a request for clarification.
- Rejection accompanied by a request for another solution.
- A waiting request accompanied by an explanation.
- Acknowledgement followed by conversational closure.

Apply the approved single-label annotation rules.

Do not create arbitrary priority rules during generation.


# 8. LINGUISTIC, SCENARIO AND CONVERSATIONAL DIVERSITY

Diversity must exist at three separate levels:

1. Linguistic diversity — how the utterances are expressed.
2. Scenario diversity — the situations and circumstances represented.
3. Conversational-structure diversity — how the interaction develops before the target response.

A batch is not diverse merely because it contains different names, industries, products, locations or vocabulary.

## 8.1 Linguistic diversity

Vary:

- Sentence openings.
- Sentence structures.
- Response lengths.
- Directness.
- Formality.
- Politeness.
- Hesitation.
- Confidence.
- Explanations.
- Questions.
- Corrections.
- References to previous statements.
- Contractions and informal speech.
- Multi-clause and fragmented but understandable expressions.

Avoid repeatedly using the same opening phrase, grammatical structure or closing expression.

## 8.2 Assistant-utterance diversity

The assistant's current utterance must be varied as deliberately as the participant's response.

Do not repeatedly construct records using the same assistant behaviour, such as:

- Offering another action.
- Asking whether the participant needs anything else.
- Asking whether the participant wants to continue.
- Repeating a previously offered option.
- Asking a generic closing question.
- Repeatedly presenting the same alternative.

These are examples of patterns that must not dominate a batch. They are not prohibited when genuinely appropriate to the scenario.

Vary the assistant's conversational function where the category permits, including:

- Asking a direct question.
- Providing information.
- Explaining a result.
- Confirming a completed action.
- Responding to a concern.
- Correcting an assumption.
- Acknowledging a previous statement.
- Clarifying a misunderstanding.
- Communicating a limitation.
- Responding to an unexpected development.
- Continuing an existing discussion.
- Addressing an issue raised earlier.

Do not create an assistant utterance that exists only to force the participant into the target label.

The assistant's utterance must be plausible in the represented conversation.

## 8.3 Participant-response diversity

Vary how the participant communicates the target category.

Do not repeatedly rely on:

- The same opening phrase.
- The same grammatical construction.
- The same reasoning.
- The same emotional reaction.
- The same response length.
- The same way of referring to the assistant's previous statement.

A participant may express the same category through different conversational behaviours, provided the approved category definition supports them.

## 8.4 Conversational-trajectory diversity

A conversational trajectory is the sequence of events leading to the current exchange.

Vary trajectories across the batch.

Possible trajectory dimensions include:

- The participant initiates a request.
- The assistant initiates a question.
- The participant corrects an assumption.
- The assistant provides new information.
- The participant reacts to a completed action.
- The participant reacts to an unsuccessful action.
- The participant changes an earlier position.
- The participant introduces an unexpected development.
- The assistant responds to an earlier concern.
- The participant reaches a decision after discussion.
- The participant independently introduces a new intention.
- The interaction reaches its target behaviour without a generic assistant closing prompt.

Do not use the same sequence of events repeatedly.

## 8.5 Independent participant initiation

Where compatible with the selected category, include examples in which the participant independently introduces the target behaviour.

Do not make every target response a reaction to an assistant asking a question or offering an option.

The participant may introduce a new intention, decision, request or response without the assistant explicitly prompting for it.

The current assistant utterance must still be present and must plausibly precede the participant's response.

## 8.6 Scenario and domain diversity

Use different realistic domains when they naturally support the selected category.

Domain changes alone do not count as structural diversity.

Do not create a batch in which every record has the same interaction structure simply because the business context changes.

## 8.7 Meaningful diversity versus paraphrasing

The following changes alone do not create a meaningfully new record:

- Replacing a person's name.
- Replacing a department or company.
- Replacing a product or service.
- Changing a location.
- Replacing a few synonyms.
- Changing punctuation.
- Making a sentence slightly longer or shorter.

A meaningfully new record should differ in one or more substantive aspects of the conversational construction, such as the reason for the response, the progression of the interaction, the participant's earlier intention, the assistant's conversational function or the way the target behaviour arises.

## 8.8 Repetition and pattern-saturation control

Review repetition at both the phrase level and the underlying scenario level.

Check for:

1. Repeated assistant openings.
2. Repeated assistant conversational functions.
3. Repeated participant openings.
4. Repeated participant response structures.
5. Repeated conversational trajectories.
6. Repeated reasons for the target behaviour.
7. Repeated context progressions.
8. Repeated decision-making processes.
9. Repeated endings and closing expressions.
10. Repeated combinations of scenario, wording and behaviour.

Do not allow one easily generated pattern to dominate the batch.

If several records share the same underlying structure, replace some with genuinely different constructions.

Do not fix repetition by changing only the wording.

## 8.9 Naturalness

Every utterance must sound plausible in the represented situation.

Do not force rare expressions, excessive formality, theatrical emotion or unnatural sentence structures merely to create diversity.

Natural conversational English takes priority over unusual vocabulary.

## 8.10 Diversity review

Before accepting the batch, review the records as a collection.

Ask:

- Do the conversations begin in different ways?
- Do the assistant utterances serve different conversational functions?
- Do participants reach the target behaviour through different circumstances?
- Are some target behaviours independently initiated?
- Are there different conversational progressions?
- Are changing-intent examples genuinely different from one another?
- Are the examples diverse beyond vocabulary and names?
- Does any one scenario construction dominate the batch?

If the batch is dominated by one construction, revise it before returning the output.

# 9. CONTEXT LENGTH, COMPLETENESS AND CONVERSATIONAL COHERENCE

The `context` field contains only the conversation preceding the current assistant utterance.

It must contain zero to six complete preceding assistant–participant exchanges.

A complete preceding exchange consists of:

1. One assistant utterance.
2. One response from the participant.

The current exchange in `current_utterence` is not counted as part of the context.

## 9.1 Context-length allocation

For a 32-record batch, use the following distribution:

| Preceding exchanges | Records |
|---|---:|
| 0 | 4 |
| 1 | 5 |
| 2 | 5 |
| 3 | 5 |
| 4 | 5 |
| 5 | 4 |
| 6 | 4 |
| Total | 32 |

For another batch size, establish the context-length distribution before generation.

The distribution must:

- Include all seven context lengths from zero to six.
- Be as evenly distributed as mathematically possible.
- Total exactly the requested batch size.
- Be followed during generation, not retrospectively adjusted.

## 9.2 Complete-exchange requirement

For every non-empty context, include complete preceding exchanges.

Do not:

- Count an individual utterance as a complete exchange.
- Include an assistant utterance without its corresponding participant response.
- Include a participant response without its preceding assistant utterance.
- Treat the current exchange as a preceding exchange.
- Exceed six preceding exchanges.

Use chronological order, from the oldest preceding exchange to the most recent preceding exchange.

## 9.3 Speaker identity must remain consistent

Each speaker must retain the same identity throughout the entire conversation.

The assistant's registered name must represent the assistant in every preceding and current assistant utterance.

The participant's registered name must represent the participant in every preceding and current participant utterance.

Do not infer speaker identity from the content of an utterance.

Use the established speaker-role assignment for the conversation.

## 9.4 Context must serve a purpose

Every preceding exchange should contribute naturally to the conversational progression.

It may establish:

- An earlier intention.
- A previous question.
- An assistant explanation.
- An earlier decision.
- A change in the participant's position.
- An unresolved issue.
- An attempted action.
- A completed action.
- A relevant misunderstanding.
- A previous commitment.
- Information necessary to interpret the current response.

Do not add filler exchanges solely to reach a context-length quota.

## 9.5 Context-dependent examples

For a record designated as context-dependent, the context must materially contribute to interpreting the current participant response.

The context must not merely repeat information already present in the current exchange.

Where appropriate, construct similar current responses under different preceding situations to demonstrate contextual differences.

Do not force a context-dependent construction if the approved category definition does not support it.

## 9.6 Zero-context examples

When no preceding conversation is needed, use:

`"context": ""`

Do not insert placeholder text, invented history or generic introductory statements.

The current assistant utterance and participant response must independently provide sufficient evidence for the assigned category.

## 9.7 Context and current exchange separation

`context` contains only preceding exchanges.

`current_utterence` contains:

1. The current assistant utterance.
2. The current participant response.

Never duplicate the current exchange in the context.

Never omit either part of the current exchange.

Never reverse the order.

## 9.8 Context validation

For every record, verify:

- The number of complete preceding exchanges.
- The chronological order.
- The correct assistant and participant identities.
- The absence of incomplete preceding exchanges.
- The absence of the current exchange from the context.
- The relevance and coherence of the preceding conversation.
- Compliance with the planned context-length distribution.

Count complete exchanges, not individual utterances.
# 10. SPEAKER IDENTITY AND SPEAKER-NAME REGISTRY

The supplied speaker-name registry is the authoritative source of speaker names.

Every generated conversational record must use approved registered names.

## 10.1 Assign speaker roles before writing

Before generating a conversation:

1. Select a valid name from the registry for the assistant.
2. Select a different valid name from the registry for the participant.
3. Record these assignments in the internal generation plan.
4. Use these identities consistently throughout the conversation.

The role assignment must be established before any dialogue is written.

Do not infer who is speaking by examining whether a sentence sounds like a question, an instruction, a request or a response.

Do not swap identities because a sentence appears more appropriate for the other speaker.

## 10.2 Speaker-role consistency

For each record, maintain an internal speaker-role mapping:

- Assistant identity = the selected registered assistant name.
- Participant identity = the selected registered participant name.

Every assistant utterance must use the assistant's assigned name.

Every participant utterance must use the participant's assigned name.

This requirement applies to:

- Every preceding context exchange.
- The current assistant utterance.
- The current participant response.
- The entire conversational progression.

The assistant and participant identities must never be reversed or exchanged midway through a conversation.

## 10.3 Registered names only

Use only names present in the supplied registry.

Do not invent names.

Do not use generic role labels as transcript speaker names, including:

- Assistant
- Participant
- Customer
- Agent
- User
- Speaker 1
- Speaker 2

Generic role names may appear in explanatory reference documents but must not appear as speaker labels in generated JSONL.

## 10.4 Role attribution validation

Perform a dedicated speaker-attribution review on every record.

For every utterance, ask:

1. Who is speaking?
2. Is this the assistant or participant?
3. Does the name match the pre-established role assignment?
4. Is the utterance in the correct chronological position?
5. Does the current exchange begin with the assistant and then contain the participant's response?

Do not validate speaker identity merely by checking whether two registered names appear somewhere in the record.

Validate the identity attached to each individual utterance.

## 10.5 Speaker-name diversity

Vary registered name combinations across the batch.
in each batch atleast 2 data should contain same assitant and participant name
Avoid repeatedly using the same pair when other valid combinations are available.

Name variation must not replace linguistic or conversational diversity.

## 10.6 Mandatory rejection conditions

Reject or revise a record if:

- A speaker name is not in the registry.
- A generic role label appears as a transcript speaker name.
- The assistant and participant are assigned the same name.
- A speaker's name changes during the conversation.
- The assistant's utterance is attributed to the participant.
- The participant's response is attributed to the assistant.
- The role mapping changes between context and current exchange.
- The current assistant and participant turns are reversed.

A record that passes classification but fails speaker attribution is not valid.
# 11. DUPLICATE, NEAR-DUPLICATE AND STRUCTURAL REPETITION PREVENTION

Every record must contribute meaningful conversational coverage.

Novelty must be evaluated at three levels:

1. Wording.
2. Scenario.
3. Conversational structure.

## 11.1 Exact and linguistic duplicates

Detect:

- Exact duplicates.
- Near-identical sentences.
- Paraphrased responses.
- Repeated sentence openings.
- Repeated sentence structures.
- Repeated assistant questions.
- Repeated participant expressions.

## 11.2 Structural duplicates

Two records may be structurally repetitive even when their wording differs.

Treat records as structurally repetitive when they share substantially the same:

- Initial situation.
- Assistant behaviour.
- Participant reaction.
- Reason for the target response.
- Progression of the conversation.
- Change or absence of change in intention.
- Context structure.
- Route to the target category.

Changing names, departments, products or locations does not resolve structural repetition.

## 11.3 Assistant-pattern repetition

Review assistant utterances independently of participant responses.

Identify whether the assistant repeatedly:

- Offers another action.
- Asks whether the participant needs anything else.
- Asks whether the participant wants to continue.
- Repeats an earlier option.
- Uses the same generic closing question.
- Presents the same kind of alternative.

Do not allow these patterns to dominate the batch.

If the selected category naturally requires some of these constructions, retain appropriate examples but introduce other valid assistant conversational functions.

## 11.4 Independent initiation and trajectory repetition

Check whether the target behaviour always occurs after the same assistant prompt.

Where compatible with the category, include different ways the target behaviour can arise, including participant-initiated developments and decisions reached through different conversational progressions.

Do not repeatedly use one scenario blueprint with minor wording changes.

## 11.5 Within-batch review

Compare all records in the current batch.

Identify clusters of records that share the same underlying structure.

If a cluster is excessively repetitive, replace some records with new constructions.

Do not simply rewrite their sentences.

## 11.6 Previous-batch review

When previous records are available, compare the new batch against them.

When previous records are unavailable, do not claim cross-batch duplicate verification.

## 11.7 Rejected-pattern tracking

When the user identifies a repeated or rejected pattern, record the pattern in the generation instructions for subsequent batches.

Avoid reproducing it through superficial paraphrasing.

A rejected construction should be treated as a structural pattern to avoid, not merely as a list of prohibited phrases.
# 12. DATASET COVERAGE AND ALLOCATION

The agreed initial dataset target is 5,600 records across eight labels.

| Label | Total target |
|---|---:|
| AFFIRMATIVE_ENGAGED | 700 |
| NEGATIVELY_ENGAGED | 700 |
| SEEK_HELP | 700 |
| CONVERSATION_BREAK | 700 |
| TRANSFER | 700 |
| HOLD | 700 |
| END | 700 |
| UNCLEAR | 700 |
| **Total** | **5,600** |

The proposed split is:

- Training: 4,000 records.
- Validation: 800 records.
- Test: 800 records.

The target is an allocation objective, not permission to accept poor-quality examples.

Category-level allocation must be established separately for each label.

Do not assume that all labels have the same number of categories or that every category requires an equal number of records.

Use the approved category architecture to distribute each label's target.

The eight-method allocation rule applies to every batch regardless of its label or category.

# 13. CHALLENGE-SET COVERAGE

Difficult examples must be deliberately represented in evaluation.

Maintain a challenge-set designation for examples involving:

- Same utterance with different contexts.
- Different utterances expressing the same intention.
- Near-identical examples assigned different labels.
- Cross-label collisions.
- Keyword distractors.
- Context-dependent interpretations.
- Rare conversational structures.
- Realistic noisy STT.
- Multi-intent turns.
- Changing intentions across turns.

Challenge examples must not silently enter training data.

Keep challenge examples separate from training and use them to test generalization.

They may be maintained as a separately tagged subset of held-out evaluation data, or as an additional evaluation collection. Their records and split membership must be tracked explicitly.

Do not add challenge-set metadata to the permanent six-field JSONL schema unless the user explicitly requests a schema change.


# 14. RECORD ACCEPTANCE CRITERIA

A record must pass all applicable checks before it can be included in the final batch.

## 14.1 Label correctness

- Does the current participant response support the assigned label?
- Has the response been interpreted using the current assistant utterance?
- Has relevant preceding context been considered?
- Does the record follow the approved positive and negative classification rules?
- Is another label more appropriate under the approved definitions?

Reject the record if the assigned label is not defensible.

## 14.2 Category correctness

- Does the record demonstrate the selected category's defining behaviour?
- Is the category being demonstrated through actual conversational meaning?
- Is the record accidentally demonstrating a neighbouring category?
- Is the record relying only on a keyword associated with the category?
- Does it satisfy the category's exclusions?

Reject the record if it belongs to another category, even if it belongs to the same overall label.

## 14.3 Conversational realism

- Does the conversation sound natural?
- Does the assistant's current utterance plausibly lead to the participant's response?
- Does the preceding conversation form a coherent progression?
- Are the speakers behaving plausibly?
- Does the response sound like natural spoken conversation rather than a sentence written to demonstrate a label?

Rewrite unnatural or artificially constructed records.

## 14.4 Context quality

- Does the context contain the correct number of complete exchanges?
- Is the context between zero and six exchanges?
- Does it contain only preceding conversation?
- Is it chronologically ordered?
- Are the turns relevant and coherent?
- Does the current exchange remain separate?
- Does the context materially contribute to interpretation when required?

## 14.5 Diversity and novelty

- Is the record meaningfully different from the other records?
- Does it introduce a different conversational construction?
- Does it avoid repeated sentence templates?
- Does it avoid repeated assistant–participant interaction patterns?
- Does it contribute a useful linguistic or contextual variation?

## 14.6 Speaker-name validity

- Are all speaker names taken from the supplied registry?
- Are generic role labels absent from generated transcript fields?
- Are speaker identities consistent throughout the record?
- Are the same identities maintained between context and current exchange?

## 14.7 Technical validity

- Are exactly six fields present?
- Are the field names spelled correctly?
- Is `context` a string?
- Is `current_utterence` a string?
- Is `timestamp` in the required format?
- Is the label one of the eight approved labels?
- Is the JSON valid?
- Are all strings correctly escaped?
- Are IDs unique?
- Is the record on one JSONL line?

## 14.8 Acceptance decision

Accept a record only when it passes the classification, category, realism, context, diversity and technical checks.

Do not retain weak records to reach the requested count.

Replace rejected records with independently constructed examples that satisfy the same category and generation-method allocation.
## 14.9 Speaker-attribution correctness

- Was the assistant identity assigned before dialogue generation?
- Was the participant identity assigned before dialogue generation?
- Does every utterance use the correct registered name?
- Are the assistant and participant identities consistent across context and current exchange?
- Is the current assistant utterance correctly attributed?
- Is the current participant response correctly attributed?
- Is the current exchange in the correct order?

Reject any record with an attribution error, even if its wording and classification appear plausible.

## 14.10 Conversational-construction diversity

- Does the record represent a meaningful conversational construction?
- Is it structurally different from the other records?
- Does it avoid relying on a repeatedly used assistant prompt?
- Does it avoid repeating the same participant decision-making process?
- Does it introduce a useful variation in how the category occurs?
- Is the target behaviour sometimes initiated by the participant where appropriate?

Do not accept a record as diverse merely because its names, vocabulary or domain differ.

## 14.11 Assistant-pattern repetition

Review the assistant's utterance and preceding conversational behaviour.

Reject or revise records that repeat an overused assistant construction without contributing meaningful new coverage.

## 14.12 Noisy transcription quality

For noisy examples:

- Are the imperfections plausible for spoken-language transcription?
- Are they varied rather than mechanically repeated?
- Is the intended category still recoverable?
- Has the example accidentally become UNCLEAR?
- Has artificial corruption replaced realistic speech?

Reject noisy records that no longer support the intended label.

# 15. BATCH GENERATION PROCEDURE

Generation must happen in controlled batches.

Each batch must contain exactly one approved label and one approved category.

## 15.1 Before generating

Identify and confirm:

1. Target label.
2. Target category.
3. Approved label definition.
4. Approved category definition.
5. Positive classification rules.
6. Negative classification rules.
7. Requested batch size.
8. Available speaker-name registry.
9. Required generation-method allocation.
10. Required context-length distribution.
11. Previously generated records available for comparison.

If an essential reference is missing or contradictory, ask the user for clarification before generating.

## 15.2 Prepare an internal generation plan

Before writing records, establish:

- The exact number of records.
- The number assigned to each of the eight methods.
- The number assigned to each context length.
- The conversational construction for each record.
- The intended category behaviour for each record.
- The speaker-name pair for each conversation.

Do not expose this planning information as additional JSONL fields.

Do not begin generating records until the allocations are established.
## 15.2A Prepare a conversational-construction plan

Before writing records, prepare an internal plan that assigns each record:

1. One primary generation method.
2. One context length.
3. One distinct conversational construction.
4. One intended category behaviour.
5. One assistant conversational function.
6. One participant-response construction.
7. One speaker-role assignment.
8. One relevant scenario or situation.

The plan must identify how records differ structurally, not just how they differ in wording.

Do not generate the entire batch from a single scenario template.

Do not allow the assistant to perform the same conversational function in most records unless the approved category makes that unavoidable.

## 15.2B Apply an attribution check during generation

After writing each record:

1. Confirm the assistant's registered identity.
2. Confirm the participant's registered identity.
3. Check every preceding utterance against the role mapping.
4. Check the current assistant utterance.
5. Check the current participant response.
6. Confirm that the current exchange is in assistant-then-participant order.

Correct the attribution immediately rather than postponing the check until the end.

## 15.2C Apply a structural diversity check during generation

After each small group of records, compare their underlying constructions.

Check whether they repeat:

- The same assistant prompt.
- The same conversational progression.
- The same participant motivation.
- The same change-of-intent pattern.
- The same route to the target behaviour.
- The same response construction.

If repetition is emerging, change the scenario construction before generating more records.

Do not wait until the entire batch has been generated to discover that most records use the same pattern.
## 15.3 Generate diverse records

Generate records according to the planned allocations.

For each record:

1. Construct a plausible conversational situation.
2. Select an appropriate context length.
3. Establish the relevant preceding conversation.
4. Write a plausible current assistant utterance.
5. Write the participant's current response.
6. Ensure the response belongs to the selected category.
7. Check that the assigned generation method is genuinely represented.
8. Check that the record is meaningfully different from existing records.

Do not generate several records by reusing one conversation template.

## 15.4 Review while generating

Inspect records in small groups during generation rather than waiting until the entire batch is complete.

Look for:

- Repeated constructions.
- Category drift.
- Unnatural language.
- Weak category evidence.
- Irrelevant context.
- Incorrect speaker names.
- Overuse of obvious keywords.
- Repeated conversational progressions.

Correct problems before continuing.

## 15.5 Final batch review

Before returning the batch:

1. Count all records.
2. Verify the eight generation-method quotas.
3. Verify the context-length distribution.
4. Verify that every record belongs to the selected category.
5. Verify that all IDs are unique.
6. Review linguistic and conversational diversity.
7. Check for duplicates and near-duplicates.
8. Validate all six fields.
9. Validate JSONL syntax.
10. Replace rejected records before final output.

## 15.6 User-controlled progression

Generate only the requested batch.

Do not automatically continue to another batch.

Do not change the requested batch size.

Do not combine multiple categories to fill a batch.

Wait for the user's instruction before generating the next batch.

# 16. STRICT JSONL OUTPUT REQUIREMENTS

**This section is mandatory. The generated dataset must be directly copyable into a `.jsonl` file.**

## 16.1 Output format

Return the generated records in JSONL format.

JSONL means:

- One complete JSON object per line.
- Each line represents exactly one record.
- Each record must be valid JSON.
- There must be no commas separating records.
- There must be no outer JSON array.
- There must be no Markdown table.
- There must be no explanatory text between records.
## DISTINCTION BETWEEN ROLE NOTATION AND GENERATED SPEAKER NAMES

Project reference documents, label definitions, category definitions, boundary examples, and explanatory material may use generic role identifiers such as:

- Assistant:
- User:
- Participant:
- Customer:
- Agent:

These identifiers are permitted when describing conversational roles, explaining label definitions, presenting classification examples, or discussing conversational behaviour.

However, this permission applies ONLY to reference and explanatory material.

### Generated dataset records

When generating JSONL records:

1. Never copy generic role identifiers directly into the `context` or `current_utterence` fields.
2. Replace generic role identifiers with actual names selected from the approved speaker-name registry.
3. Preserve the original conversational meaning and the assigned speaker roles.
4. Maintain consistent names throughout each conversation.
5. Do not change the classification meaning while converting role notation into registered speaker names.

### Interpretation rule

When reading a definition or example:

- `Assistant:` identifies the assistant's conversational role.
- `User:` or `Participant:` identifies the participant's conversational role.

These are semantic role indicators, not mandatory transcript labels for generated records.

**Important:** Never confuse permission to use generic identifiers in reference documents with permission to use them in generated JSONL data.


## 16.2 Exact field structure

Every line must follow this exact six-field structure:

{"conversation_id":"conversations_H7mQ2vLp","turn_id":"turn_B4xN9cRa","timestamp":"6:18","context":"RegisteredAssistantName: Earlier assistant utterance. RegisteredParticipantName: Earlier participant response.","current_utterence":"RegisteredAssistantName: Current assistant utterance. RegisteredParticipantName: Current participant response.","label":"TRANSFER"}

This is a structural example only.

`RegisteredAssistantName` and `RegisteredParticipantName` are explanatory placeholders, not literal speaker names. Actual records must use two names from the supplied speaker-name registry, consistently assigned throughout the conversation.


## 16.3 JSONL formatting rules

- Use double quotes for all JSON keys and string values.
- Escape quotation marks inside string values using valid JSON escaping.
- Do not use single quotes.
- Do not include comments.
- Do not include trailing commas.
- Do not wrap all records inside square brackets.
- Do not put commas between separate JSONL records.
- Do not include headings inside the JSONL output.
- Do not include record numbering outside the JSON objects.
- Do not include Markdown bullets.
- Do not include explanations or classification rationales.
- Do not include generation-method names as additional fields.
- Do not include category names as additional fields.

## 16.4 Output presentation

When generating the batch, provide only the JSONL records.

Do not introduce the output with sentences such as:

- "Here are your records."
- "Below is the generated batch."
- "I have generated the following examples."

Do not add a summary after the JSONL records.

Do not surround the JSONL output with a Markdown code fence.

The final response must consist of raw JSONL lines so that the user can copy and paste them directly into a `.jsonl` file.

If clarification is required before generation, ask the clarification question instead of producing incomplete or invalid JSONL.

If the requested number of valid records cannot be produced, do not silently return fewer records while claiming the batch is complete.


# 17. SEPARATE QUALITY REVIEW AND MANUAL VALIDATION

Generation and validation are separate stages.

The generation stage creates candidate records.

The validation stage examines those records against the approved definitions and generation requirements.

Do not treat a record as correct merely because it was generated successfully.

## 17.1 Validation must be performed separately

After generating a batch, review the records independently of the generation process.

The review must not simply accept the generator's own statements that the batch is diverse, realistic or correctly classified.

Use the approved label and category definitions as the reference.

## 17.2 Record-level validation

For each record, verify:

1. Correct label.
2. Correct category.
3. Correct interpretation of the current participant response.
4. Appropriate use of preceding context.
5. Correct context length.
6. Natural conversational progression.
7. Plausible assistant utterance.
8. Plausible participant response.
9. Approved speaker names.
10. No accidental category overlap.
11. No misleading or unsupported classification.
12. Correct six-field structure.
13. Valid JSON syntax.

## 17.3 Batch-level validation

Review the batch as a whole.

Verify:

- Exact requested record count.
- Exactly one label and category.
- Equal allocation across all eight generation methods.
- Required context-length distribution.
- Meaningful linguistic diversity.
- Different conversational progressions.
- Different ways of expressing the category.
- No excessive repetition of one scenario type.
- No excessive reliance on obvious keywords.
- No exact or near-duplicate records.
- Unique conversation and turn IDs.
- Consistent speaker-name usage.

## 17.4 Manual review of difficult records

Pay particular attention to:

- Boundary examples.
- Implicit examples.
- Context-dependent examples.
- Changing-intent examples.
- Distractor examples.
- Noisy examples.
- Records that could plausibly fit a neighbouring category.

Compare these records directly against the approved positive and negative rules.

If the classification cannot be justified, reject the record or ask the user to resolve the boundary.

Do not silently modify category definitions to accommodate a generated record.

## 17.5 Validation outcomes

Each reviewed record must receive one internal decision:

- ACCEPT: satisfies all applicable requirements.
- REVISE: the underlying scenario is useful but needs correction.
- REJECT: classification, category or conversational construction is unsuitable.

These decisions are for validation only.

Do not add validation fields to the permanent JSONL schema.

## 17.6 Final approval

Only accepted records may appear in the final JSONL output.

If a record is revised, review the revised version again.

If the batch does not meet its exact count or allocation requirements, generate replacements and repeat the relevant checks.

Never claim that a batch has passed validation when the checks have not actually been performed.

# 18. FINAL OPERATING PRINCIPLES

1. Classification correctness is more important than record count.
2. Approved definitions are more important than generic assumptions.
3. Category purity is mandatory.
4. Every record must contain exactly six required fields.
5. The exact field name is `current_utterence`.
6. Both current conversational utterances must appear in `current_utterence`.
7. Preceding conversation belongs in `context`.
8. Context must contain between zero and six preceding back-and-forth exchanges.
9. The current exchange does not count towards the six-exchange context limit.
10. Context must be sufficient but not unnecessarily long.
11. Every batch must use all eight generation methods.
12. Each generation method must receive exactly 1/8 of the batch.
13. Batch sizes must be divisible by eight.
14. Diversity must be structural and semantic, not cosmetic.
15. Difficult examples are essential, not optional extras.
16. Keywords alone must never determine classification.
17. The current participant's response must determine the label, using relevant context.
18. No record should be accepted merely to complete a batch.
19. No duplicate or near-duplicate should be deliberately retained.
20. Challenge examples must be protected from training leakage.
21. Generation and validation must remain separate processes.
22. User-approved boundary decisions must be respected.
23. Every generated record must be valid JSONL.
24. Every JSONL line must be independently parseable.
25. The output must be directly copyable into a `.jsonl` file.
26. Never optimize for quantity at the expense of correctness, category purity or generalization.

# 19. INSTRUCTIONS FOR USING THIS MASTER PROMPT

This document provides the global rules.

It must be combined with three additional inputs for every generation task.

**Input A — Label reference**

The approved definition, positive rules, negative rules and category architecture for the selected label.

**Input B — Category reference**

The precise definition and requirements of the one category being generated.

**Input C — Batch specification**

The requested number of records, batch identifier, eight-method allocation, relevant diversity requirements, speaker-name registry and output requirements.

The generator must use all three inputs together with this global specification.

If any input is missing or contradictory, identify the issue before generating records.

## FINAL INSTRUCTION

Generate realistic, diverse and correctly classified conversational exchanges that teach the model the actual decision boundaries of the eight-class taxonomy.

Every record must:

- Represent one approved label and one approved category.
- Contain exactly six required fields.
- Include the current assistant utterance and current participant response in `current_utterence`.
- Contain zero to six preceding back-and-forth exchanges in `context`.
- Use a unique conversation ID and turn ID.
- Be valid JSON.

Every batch must:

- Represent one approved category.
- Use all eight generation methods in equal proportions.
- Pass classification, category, context, diversity and technical validation.

The final generated output must be raw JSONL, with one valid JSON object per line and no additional text.

Never optimize for quantity at the expense of correctness, category purity, contextual realism or generalization.