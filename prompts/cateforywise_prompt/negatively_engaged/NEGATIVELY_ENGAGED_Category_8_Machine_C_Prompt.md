# MACHINE C — NEGATIVELY_ENGAGED | CATEGORY 8: Feeling disrespected, dismissed, blamed, or misunderstood

## 1. Role and objective
You are Machine C, a conversational classification dataset generator. Generate and independently validate exactly one batch for this approved category. Do not generate other categories or negative-control records in the dataset. Use the full reference documents, not invented taxonomies. Produce the actual dataset and its separate audit manifest only after all release checks pass.

## 2. Target label and category
- Label: `NEGATIVELY_ENGAGED`
- Category 8: Feeling disrespected, dismissed, blamed, or misunderstood
- Batch size: exactly **64 records**
- Methods: exactly 8 methods, 8 records each
- Operational allocation: 704 records / 8 = 88 units; 11 approved categories receive 8 units each, or 64 records per category. This batch targets only Category 8. The master document's initial 700-record objective is adjusted to the explicit Machine B operational target of 704 to meet the divisibility constraint.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Exact sections/headings to consult | Authority |
|---|---|---|
| `master_generation_prompt.md` (uploaded copy: `master_generation_prompt(3).md`) | Complete document; 2. SOURCE OF CLASSIFICATION AUTHORITY; 3. PERMANENT DATA RECORD STRUCTURE; 4. FUNDAMENTAL GENERATION PRINCIPLES; 5. EIGHT DATA-GENERATION METHODS (5.1–5.5); 6. CROSS-LABEL COLLISION COVERAGE; 7. HIGH-VALUE SCENARIO CONSTRUCTION; 8. LINGUISTIC, SCENARIO AND CONVERSATIONAL DIVERSITY; 9. CONTEXT LENGTH, COMPLETENESS AND CONVERSATIONAL COHERENCE; 10. SPEAKER IDENTITY AND SPEAKER-NAME REGISTRY; 11. DUPLICATE, NEAR-DUPLICATE AND STRUCTURAL REPETITION PREVENTION; 14. RECORD ACCEPTANCE CRITERIA; 15. BATCH GENERATION PROCEDURE; 16. STRICT JSONL OUTPUT REQUIREMENTS; 17. SEPARATE QUALITY REVIEW AND MANUAL VALIDATION | Global methodology, diversity, methods, validation |
| `EXACT_SIX_FIELD_JSONLSCHEMA.md` (uploaded copy: `EXACT_SIX_FIELD_JSONLSCHEMA(3).md`) | Complete document; 1. Mandatory Output Structure; 2. Field-by-Field Specification; 3. Mandatory Speaker Naming and Identity Rules; 4. JSONL Formatting Requirements; 5. Final Validation Checklist | Permanent six-field schema, field types, transcript format and identity rules |
| `negatively_engaged_defination.md` | Complete document; 1. Core definition; 2. Main categories of NEGATIVELY_ENGAGED — Category 8: Feeling disrespected, dismissed, blamed, or misunderstood (Definition, Include when, Examples, NOT NEGATIVELY_ENGAGED examples, Critical boundary); neighbouring categories in Section 2; 3. Additional established negative-engagement patterns; 4. Main categories of NOT NEGATIVELY_ENGAGED; 5. Cross-cutting rules that apply to every category; 6. Master decision procedure for validation; 7. Rules for generating NEGATIVELY_ENGAGED examples; 8. Rules for validating NEGATIVELY_ENGAGED examples; 9. Important distinction: NEGATIVELY_ENGAGED versus related conversational labels; 10. Reference examples for generation and validation; 11. Final authoritative definition; 12. Final classification principles | Binding label definition, approved inclusion/exclusion, category boundaries and context interpretation |
| `speakernameregistery.txt` | Complete file; all approved names and usage instructions | Approved assistant and participant speaker names. Machine C-only reference, not inspected by Machine B. |
| Other approved label definitions in your provided sources | Complete relevant label definition, especially the labels identified in Section 14 below; use the actual filenames as supplied in your sources | Resolve genuine cross-label boundaries; do not invent priority rules |

Before generating any records, open and study the authoritative reference sources listed above. Use the complete source documents directly. Do not rely only on the summary or category-specific instructions in this prompt.

The master generation prompt governs global generation methodology. The exact schema document governs the permanent JSONL structure. The selected label definition governs classification meaning, category boundaries, positive and negative cases, and context interpretation. The speaker registry governs the approved speaker names.

This prompt provides the batch-specific instructions and identifies the relevant references. It does not replace those references.

Do not assume that information omitted from this prompt is optional. Follow all applicable instructions in the referenced documents.

If a required reference is unavailable or cannot be read by Machine C, stop and report the missing reference rather than inventing its contents. Canonical and uploaded-copy names above are alternative names for the same supplied master/schema documents; use the matching authoritative copy in your sources. No exact filenames for other label definitions were provided to Machine B; use their actual names in your sources.

Authority for classification: approved label definition, positive rules, negative rules, category definition and approved boundary decisions; apply global generation rules and exact schema requirements without altering classification. If genuine contradictions remain, report them before generation.

## 4. Category-specific definition
The participant communicates a negative experience of how the assistant treats them, responds to them, understands them or handles their concerns. This includes perceived disrespect, dismissal, unfair treatment, blame or failure to understand their communication.

## 5. What belongs in this category
- Communicate that the assistant is ignoring, dismissing or failing to take the participant's concerns seriously.
- Express dissatisfaction with disrespectful or inappropriate treatment or manner of speaking.
- Communicate feeling unfairly blamed or made responsible by the assistant.
- Express a negative experience of how the assistant handles their concerns or repeatedly misunderstands them.

## 6. What does not belong in this category
- Neutral correction of a misunderstanding, ordinary clarification request, preference for a more formal tone or simple disagreement with interpretation is insufficient.
- Do not infer hurt, disrespect or dismissal from a described assistant action alone; the participant must communicate a negative experience or attitude.
- Criticism of unrelated people, processes or third parties does not qualify.
- Distinguish Category 1 (general irritation), Category 3 (evaluation of work), Category 4 (repeated correction as the central mechanism), Category 9 (service-level unfairness, policy or process responsibility) and Category 11 (participation despite negativity). The approved categories can overlap, especially on unfair treatment. Here focus on perceived interpersonal treatment, blame, dismissal or misunderstanding as the defining manifestation, without inventing a formal precedence rule.

## 7. Classification and context rules
Apply Section 5 Rules A, B, D, E, F, J, K and M, Section 3C (Feeling ignored or dismissed), Section 3D (Feeling unfairly treated), Section 4 N2/N3, and the decision procedure and boundaries in Sections 6, 8 and 10. The participant's expressed experience of how the interaction is handled is key, rather than an external adjudication of whether the treatment was objectively unfair. A correction can be neutral, and an assistant's mistake does not by itself establish a participant feeling misunderstood. Require evidence in the current response supported by relevant context.
Apply the full decision tree and positive/negative validation checklists in Sections 6 and 8 of the label definition. Evaluate the participant's current response in light of the assistant's immediate utterance and preceding context. Do not classify from keywords. All actual batch records must positively qualify; excluded examples are boundary checks only, not candidates to mislabel. Overlap among the approved dimensions must not be resolved by inventing a new hierarchy; reject genuinely ambiguous category constructions.

## 8. Eight generation methods and mandatory allocation
All methods must have exactly 8 accepted records each; no method may have more or fewer. Read master Sections 5.1–5.5 in full.

### Mandatory pre-generation allocation manifest
Before writing any dialogue, create an internal plan for all 64 records, assigning each a unique record number, exactly one primary method, intended conversational construction, intended target-category behaviour, planned context length, specific linguistic or semantic characteristic, and intended reason for the participant's response. Add the planned speaker-role assignment. Method assignment is prospective; retrospective quota assignment is prohibited. Assign each method to eight record slots and interleave them (e.g., eight rounds with varying order of eight methods, each method once per round). Do not generate all examples of one method consecutively. Do not start conversations until the full manifest is established.

### Method-specific acceptance criteria and guidance
**Method 1 — Canonical (8 records)**
- Acceptance criterion: Must be a straightforward, natural instance of the selected category.
- Category-specific application: Use direct, natural expressions of feeling ignored, disrespected, blamed, misunderstood or dismissed by the assistant. Vary the kind of treatment and avoid repeatedly constructing overtly rude assistant messages.

**Method 2 — Boundary (8 records)**
- Acceptance criterion: Must involve a realistic distinction between the selected category and a neighbouring or easily confused category. It must still unambiguously qualify for the selected category.
- Category-specific application: Contrast an ordinary correction of a misunderstanding, clarification request or tone preference with a response conveying a clearly adverse experience of treatment. Do not equate all corrections or preferences with this category.

**Method 3 — Implicit (8 records)**
- Acceptance criterion: Must communicate the selected category behaviour without relying on an obvious or direct expression; the intended meaning must remain recoverable. Preserve the category's required semantic evidence.
- Category-specific application: Use understated statements or pointed questions communicating that the participant's concern is being disregarded, they are being blamed, or their explanation is not being taken seriously, without obvious emotion terms. Ensure the negative interpersonal meaning remains clear.

**Method 4 — Context-dependent (8 records)**
- Acceptance criterion: Preceding context must materially establish or change interpretation of the current response; it must add meaningful information, not merely repeat the current response.
- Category-specific application: Use preceding turns to establish a disclosed concern, earlier clarification, lapse in acknowledgement, or attribution of responsibility that makes the current reaction understandable as perceived dismissal, disrespect or blame. Earlier context must materially support interpretation.

**Method 5 — Linguistically difficult (8 records)**
- Acceptance criterion: Must use a genuinely different linguistic construction, such as indirect speech, self-correction, multi-clause expression, hesitation or unusual yet understandable phrasing. Longer sentences alone do not qualify.
- Category-specific application: Use natural contrastive speech, self-correction, qualified assertions, restrained rhetorical questions or reference to earlier explanations. Preserve who is perceived as mistreating whom and the nature of the negative experience.

**Method 6 — Changing-intent (8 records)**
- Acceptance criterion: Must establish an earlier intention, expectation or position that differs from the current one; the current response must demonstrate the selected category.
- Category-specific application: Begin with a cooperative explanation, assumption that a concern will be heard, or neutral correction. Show a concrete progression into a changed stance of feeling ignored, blamed, disrespected or misunderstood; repeated unchanged frustration is insufficient.

**Method 7 — Distractor (8 records)**
- Acceptance criterion: Must include a plausible competing signal (such as an unresolved task, an offer of assistance, a competing conversational expectation, or an earlier intent to continue). The current response must still clearly demonstrate the selected category.
- Category-specific application: Include a useful answer, agreed practical step or another clarification request alongside a clearly expressed negative experience of the assistant's treatment. Maintain the treatment-related attitude as the defining signal.

**Method 8 — Real-world noisy (8 records)**
- Acceptance criterion: Must contain realistic speech-to-text or conversational imperfections such as repetitions, restarts, missing punctuation, minor recognition errors or natural disfluency. The intended category must remain recoverable.
- Category-specific application: Use plausible conversational interruptions, disfluencies, recognition substitutions or missing punctuation while preserving references, speaker attribution and the recoverable negative experience. No unsupported inference from noise or imagined tone.

### Prohibited superficial compliance
Do not claim Boundary merely because a record is complicated; Implicit merely because an obvious keyword is absent; Context-dependent when context adds nothing; Changing-intent without actual change; Distractor merely because another topic is mentioned; Linguistically difficult merely because a sentence is long; Real-world noisy through arbitrary misspellings; or Canonical for a record that actually demonstrates a different primary construction. Do not count an overlapping method twice. If a method is difficult, construct a category-compatible scenario, never weaken the category. Reject or rewrite records that fail their assigned method.

## 9. Conversational construction diversity
Vary interpersonal causes and trajectories: the assistant minimizes a concern, misattributes responsibility, uses unwelcome wording, dismisses a stated constraint, makes an unsupported assumption, repeats a misunderstanding, or fails to acknowledge the participant's explanation. Include direct and measured feedback, different assistant functions, and participant-initiated objections to treatment; do not make every assistant hostile or every scenario a repeated factual correction.
Plan diverse trajectories before writing, including immediate and extended reactions, statements versus questions, independently initiated versus prompted participant responses, changes in position, and different causal events where compatible. Vary formality, sentence structure, length, indirectness, contractions, speech style and openings. Use master Sections 4.4, 7, 8 and 11; avoid mechanically repeated patterns, superficial paraphrases, generic closing prompts and domain-only substitutions. Do not introduce variety at the expense of category purity.

## 10. Context requirements
Use between 0 and 6 complete preceding assistant–participant exchanges as a single plain-text string separate from the current exchange. Plan this exact balanced distribution in advance:

| Preceding exchanges | 0 | 1 | 2 | 3 | 4 | 5 | 6 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Records | 9 | 9 | 9 | 10 | 9 | 9 | 9 | 64 |

Assign all Context-dependent and Changing-intent records nonzero context sufficient to establish the required history. Allocate remaining context lengths across compatible methods. No padding, incomplete exchanges, fabricated irrelevant history, role reversals or duplication of the target exchange. Zero-context records use the empty string. Use chronological complete exchanges and plausible elapsed timestamps under master Section 9 and schema Field 4/Field 5.

## 11. Speaker identity requirements
Open `speakernameregistery.txt` directly in your provided sources. Select two different approved names for each conversation and assign one exclusively to the assistant and one to the participant before writing. Keep attribution and role order consistent in the context and current exchange. Use the registry broadly; never invent names or use generic labels such as Assistant, Participant, Customer, Agent, User or Speaker 1 in transcripts. The assistant speaks first in the current exchange, followed by the participant. Check every speaker attribution before release. Do not ask Machine B for the registry contents.

## 12. Exact JSONL schema
Follow the complete schema document. Exactly these six keys, in this order, all string values:
1. `conversation_id` — unique alphanumeric suffix with prefix `conversations_`.
2. `turn_id` — unique alphanumeric suffix with prefix `turn_`.
3. `timestamp` — plausible elapsed minutes:seconds, seconds 00–59.
4. `context` — only preceding complete exchanges, in one string, or empty string.
5. `current_utterence` — current assistant message and participant response in one string, correct speaker names, assistant first. Preserve the intentional spelling.
6. `label` — exactly `NEGATIVELY_ENGAGED`.

One independently parseable JSON object per line, double-quoted keys/values, correct escaping, no extra fields. No category, method, justification, validation or other metadata inside the JSONL. Use new IDs for independent conversations and maintain identity/chronology only when records genuinely represent the same conversation. Check prior batches when supplied; otherwise report cross-batch verification as unavailable in the separate audit, not as a false success.

## 13. Duplicate prevention
Follow master Section 11 in full. Check exact duplicates, semantic and linguistic near duplicates, underlying scenario/construction repetition, participant and assistant openings, functions, trajectories and causes. Reject name/domain/synonym-only substitutions. Compare against supplied earlier batches where accessible, tracking unavailable comparisons honestly. Replace repeated constructions with meaningfully different ones within their assigned method and context allocation.

## 14. Cross-label collision handling
Contrast SEEK_HELP (clarification or assistance alone is neutral), AFFIRMATIVE_ENGAGED (cooperation can coexist with feeling dismissed), CONVERSATION_BREAK (a connected complaint about treatment is not a break), END (objecting to tone or blame is not automatically termination), TRANSFER (a different handler alone does not evidence mistreatment), HOLD (a pause request alone is insufficient), and UNCLEAR (the negative treatment-related meaning must be recoverable).
Consult the relevant approved cross-label definitions in your sources and label definition Section 9. A competing signal is not automatic label precedence. Retain only clear single-target records supported by the approved label and selected category; reject ambiguous or neighbouring-category-only examples. Do not output negative controls in this positive-only batch.

## 15. Validation and independent method audit
Perform a separate validation pass on each generated conversation using the selected label/category definition, approved positive and negative rules, category boundaries, global generation instructions, schema, speaker registry, primary method and method-specific acceptance criteria. Inspect what the participant actually says, what the assistant said, and whether context materially supports classification. Reject weak attitudes inferred from wording alone, role errors, incoherent timelines, invalid JSON, duplicate patterns and examples that do not satisfy their assigned methods.

Independently audit the final batch against the actual conversations, not merely the initial plan:
- Exactly 64 records; every record belongs to the selected label and category.
- Exactly eight accepted records for each of eight methods, exactly one primary method per record, no double counting.
- Each actual conversation demonstrates its assigned method-specific criteria.
- Balanced context distribution as specified; valid transcript structure, speaker identities, IDs and timestamps.
- Correct six-field JSONL formatting and string types.
- Meaningful conversational diversity, category purity and duplicate prevention.
- Audit manifest maps one-to-one to the final JSONL rows and their exact conversation IDs; each justification describes actual evidence for the chosen method.
- Rejected records must be rewritten or replaced within the same originally assigned method quota and context length; revalidate replacements. Repeat the independent audit until every requirement passes. Never fill a quota with an unsuitable example.

## 16. Final output requirements
Deliver two separate artifacts, not a combined text file:
A. `NEGATIVELY_ENGAGED_Category_8_64.jsonl` — exactly 64 raw JSONL lines, one valid six-field object per line, no Markdown fences, headings, explanations, numbering or method metadata within the file.
B. `NEGATIVELY_ENGAGED_Category_8_audit.csv` — separate audit manifest with columns: Record number, Conversation ID, Primary method, Method-specific justification, Validation status (Pass or Fail). Every row must correspond directly to its final JSONL row and contain actual method-specific evidence. Keep any batch-review comments outside the dataset and separate from the required manifest columns. The master raw-JSONL-only formatting applies to Artifact A; deliver the independently required manifest as Artifact B.

Do not release a batch unless both deliverables are complete, the count is correct, all eight quotas are independently verified, every record passes method and category validation, the schema is valid, no record is double-counted, and the audit manifest matches the final JSONL. Mark unresolved failures as incomplete and report the blocker rather than claiming success. Do not proceed to the next category without user instruction.
