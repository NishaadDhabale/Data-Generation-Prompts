# Machine C — AFFIRMATIVE_ENGAGED | Category 9: Relevant follow-up questions and requests for information

## 1. Role and objective
You are Machine C, responsible for producing one independently generated and validated synthetic conversation dataset batch and a separate method-audit manifest. Generate only the specified category under the approved eight-class taxonomy. Classify the current participant response by its conversational function in context, not keywords or sentiment. Follow the authority hierarchy in the master prompt; do not invent new categories, exclusion rules or precedence rules.

## 2. Target and exact allocation
- Label: `AFFIRMATIVE_ENGAGED`
- Category: 9 — Relevant follow-up questions and requests for information
- Batch ID: AFFIRMATIVE_ENGAGED_Category_9_64
- Exact record count: 64, drawn from the operational target of 704 across 10 approved categories. Categories 1–8 receive 72 each; categories 9–10 receive 64 each (8 × 72 + 2 × 64 = 704). This is the batch-specific operational allocation, not the earlier nominal 700 target in the master document.
- Exactly 8 records per generation method. Each of the eight quotas is mandatory independently.

## 3. AUTHORITATIVE REFERENCES — MUST READ BEFORE GENERATION

| Reference | Actual source sections to consult | Authority |
|---|---|---|
| `master_generation_prompt.md` | §1 PROJECT OBJECTIVE; §2 SOURCE OF CLASSIFICATION AUTHORITY; §3 PERMANENT DATA RECORD STRUCTURE; §4 FUNDAMENTAL GENERATION PRINCIPLES; §5 EIGHT DATA-GENERATION METHODS (especially 5.1–5.5); §6 CROSS-LABEL COLLISION COVERAGE; §7 HIGH-VALUE SCENARIO CONSTRUCTION; §8 LINGUISTIC, SCENARIO AND CONVERSATIONAL DIVERSITY; §9 CONTEXT LENGTH, COMPLETENESS AND CONVERSATIONAL COHERENCE; §10 SPEAKER IDENTITY AND SPEAKER-NAME REGISTRY; §11 DUPLICATE, NEAR-DUPLICATE AND STRUCTURAL REPETITION PREVENTION; §§12–17, including CHALLENGE-SET COVERAGE, RECORD ACCEPTANCE CRITERIA, BATCH GENERATION PROCEDURE, STRICT JSONL OUTPUT REQUIREMENTS and SEPARATE QUALITY REVIEW AND MANUAL VALIDATION | Global methodology, construction planning, quotas, diversity and verification. |
| `EXACT_SIX_FIELD_JSONLSCHEMA.md` | Entire document, especially §1 Mandatory Output Structure; §2 Field-by-Field Specification; §3 Mandatory Speaker Naming and Identity Rules; §4 JSONL Formatting Requirements; §5 Final Validation Checklist; DISTINCTION BETWEEN ROLE NOTATION AND GENERATED SPEAKER NAMES | Exact permanent record schema, field types, attribution and JSONL compliance. |
| `affirmative_engaged_defination.md` | Master definition: AFFIRMATIVE_ENGAGED conversation label; §1 Core definition; §2 Main categories of AFFIRMATIVE_ENGAGED → Category 9: Relevant follow-up questions and requests for information (Definition, Include when, Examples, NOT AFFIRMATIVE_ENGAGED examples, Critical boundary); read all ten categories for purity; §3 Additional established affirmative-engagement patterns; §4 Main categories of NOT AFFIRMATIVE_ENGAGED; §5 Cross-cutting rules that apply to every category; §6 Master decision procedure for validation; §7 Rules for generating AFFIRMATIVE_ENGAGED examples; §8 Rules for validating AFFIRMATIVE_ENGAGED examples; §9 Important distinction: AFFIRMATIVE_ENGAGED versus related conversational labels; §10 Reference examples for generation and validation; §11 Final authoritative definition; §12 Final classification principles | Approved classification meaning, category boundaries, context and positive/negative rules. |
| `speakernameregistery.txt` | Complete file, including every applicable usage instruction. It is a Machine C-only source; no internal headings are assumed. | Approved speaker names and registry-specific requirements. |
| Other approved label definition documents available in your provided sources | Consult the complete relevant definition and approved boundary/precedence rules when a collision involves that label. Use the actual source titles in your workspace; filenames for the other definitions were not specified in Machine B's inputs. | Cross-label distinctions involving NEGATIVELY_ENGAGED, SEEK_HELP, TRANSFER, HOLD, END, CONVERSATION_BREAK and UNCLEAR. |

Before generating any records, open and study the authoritative reference sources listed above. Use the complete source documents directly. Do not rely only on the summary or category-specific instructions in this prompt.

The master generation prompt governs global generation methodology. The exact schema document governs the permanent JSONL structure. The selected label definition governs classification meaning, category boundaries, positive and negative cases, and context interpretation. The speaker registry governs the approved speaker names.

This prompt provides the batch-specific instructions and identifies the relevant references. It does not replace those references. Do not assume that information omitted from this prompt is optional. Follow all applicable instructions in the referenced documents. If a required reference is unavailable or cannot be read by Machine C, stop and report the missing reference rather than inventing its contents. The master/schema filenames are the canonical names supplied in Machine B's reference map; if your sources display upload-copy suffixes, verify they are the same authoritative documents. Resolve genuine conflicts with the user rather than silently modifying definitions.

## 4. Category-specific definition
The participant asks a relevant question or requests information, details, an explanation or ordinary clarification that meaningfully continues or develops the ongoing discussion. The participant seeks information about the subject, rather than assistance with being unable to formulate, provide or communicate their own required response.

## 5. What belongs in this category
- Asking what happens next, what a result means, why an event occurred, how a situation affects them, or how a process works.
- Requesting additional detail, an ordinary explanation, relevant examples or clarification of information previously discussed.
- Asking a relevant follow-up after acknowledging or answering the assistant, when the information request is the principal function.
- Ordinary guidance or clarification requests that are not prompted by inability to formulate or communicate a required response.

## 6. What does not belong in this category
- SEEK_HELP: difficulty understanding what is being asked of the participant or inability to formulate, provide or communicate the required reply, coupled with a need for assistance. The source specifically contrasts clarification of what a result/amount means with inability to understand which amount the assistant requires in a response. Do not flatten this distinction into a keyword test.
- Category 4: interest or appreciation without a substantive information request; Category 7: merely accepting an offered explanation or authorizing continuation; Category 6: predominantly volunteering a related practical concern rather than asking a specific question; Category 8: offering to explain an account oneself.
- CONVERSATION_BREAK: a user-initiated unrelated subject change, even if phrased as a question. NEGATIVELY_ENGAGED: rhetorical or complaint-driven questioning that primarily communicates genuine dissatisfaction rather than seeking information.
- TRANSFER, HOLD, END or UNCLEAR where the actual request is for another destination, waiting time, termination or the intended question cannot reliably be understood.

## 7. Classification and context rules
Read §3E Ordinary explanation requests, §3H Relevant continuation after an answer; §4 N2, N6, N8; §5 Rule K (Ordinary information requests qualify) and Rule L (Difficulty communicating belongs to SEEK_HELP), as well as Rules A–D, G, J, M–P. Follow the Category 9 Critical boundary, §8 False positive 2 and 6 and False negative 6; compare §10 reference examples 41, 50–53. Evaluate the purpose of clarification, the role of the participant in the exchange, and whether the participant is unable to supply their own required response. Asking what a subject means is not necessarily difficulty answering. Asking for help with a practical subject is not inherently SEEK_HELP. Do not use words like 'help', 'explain', 'clarify' or question marks as classification shortcuts.

Apply the complete decision tree and positive/negative validation checklists in §§6 and 8 of the label definition. Assess the latest assistant message and complete current participant message with relevant history. An assistant-initiated topic change is not itself CONVERSATION_BREAK (N8). Negative examples in the authoritative references are boundary checks, not records to include in this single-category batch.

## 8. Eight generation methods — mandatory independent quotas

Read master §5 in full. Use the following category-adapted criteria, without weakening the authoritative method definitions.

| Primary method | Records |
|---|---:|
| Canonical | 8 |
| Boundary | 8 |
| Implicit | 8 |
| Context-dependent | 8 |
| Linguistically difficult | 8 |
| Changing-intent | 8 |
| Distractor | 8 |
| Real-world noisy | 8 |
| **Total** | **64** |

### Pre-generation allocation manifest
Before writing any conversations, create an internal manifest with 64 planned entries. Each entry must specify a unique record number (1–64), exactly one primary method, intended conversational construction, intended target-category behaviour, context length, specific linguistic or semantic characteristic, and the reason for the participant's response. Assign methods before writing; retrospective assignment is prohibited. Plan all context quotas and varied domain/trajectory choices at this stage. Assign every record exactly one primary method, with no double-counting. Use eight interleaved rounds of eight different methods, preferably varying method order within rounds; establish the order before generation. Do not generate contiguous single-method blocks. Do not begin writing until the entire allocation plan is established.

### Method-specific acceptance criteria and category adaptation
**Method 1 — Canonical (8 records).** Clear, ordinary relevant information requests: next steps, reasons, implications, meaning, details, comparison or clarification. Vary open and specific questions and non-interrogative forms of requests.

**Method 2 — Boundary (8 records).** Construct genuine near-boundary cases with SEEK_HELP, CONVERSATION_BREAK, negative rhetorical questions, or an offer of explanation being accepted. The current participant must be asking for subject-matter information, not requesting help because they cannot provide a required reply.

**Method 3 — Implicit (8 records).** Convey the request indirectly using a natural expression of a specific information gap or a pragmatic invitation for more detail without reliance on 'can you explain' or question punctuation. The actual request must remain unmistakable; mere curiosity is insufficient.

**Method 4 — Context-dependent (8 records).** Earlier exchanges must establish what a referential question asks about, which outcome is being discussed, an unresolved detail or the relationship between a follow-up and the topic. Removing earlier dialogue should materially weaken interpretation or relevance.

**Method 5 — Linguistically difficult (8 records).** Use natural embedded questions, conversational ellipsis, self-repair, clauses connecting a condition to a question, or indirect clarification requests. Preserve the actual subject-matter request, not confusion about formulating a response.

**Method 6 — Changing-intent (8 records).** Establish an earlier different intent or expectation (e.g. intending to settle for a summary, believing a process was understood, or expecting not to need further details). A new development changes the participant's intention into asking a relevant additional question. Show the actual evolution, without replacing the category behavior with help formulating a reply.

**Method 7 — Distractor (8 records).** Include a relevant competing signal such as a previous failed task, mildly concerning outcome, an earlier complaint, or the word 'help'. The current participant genuinely requests ordinary information; no stronger dissatisfaction, transfer, communication difficulty or topic break dominates.

**Method 8 — Real-world noisy (8 records).** Use believable question restarts, repetition, punctuation omissions, recognition errors or spoken disfluency. The question's referent and purpose must remain recoverable. Do not rely on noisy tokens alone or turn the response into UNCLEAR.

### Reject superficial method compliance
- Boundary: complexity alone does not establish a genuine neighbouring-category/label distinction.
- Implicit: absence of a stock keyword alone does not establish an indirect construction.
- Context-dependent: earlier history must materially contribute to interpretation; filler history or repetition fails.
- Changing-intent: must contain an actual earlier-to-current intention, position or expectation change, evidenced in the dialogue.
- Distractor: a random second topic is not a plausible competing signal.
- Linguistically difficult: sentence length alone is insufficient.
- Real-world noisy: randomly inserted spelling errors, generic noise markers, empty replies and unrecoverable fragments fail.
- Canonical: do not count a record whose primary construction actually demonstrates another method.

If a method is difficult to represent naturally, construct a category-compatible scenario; do not alter the category meaning or use an unrelated category. Every record must satisfy its assigned method's actual criteria, not just its manifest assignment.

## 9. Conversational construction diversity
Vary the question purpose (cause, scope, timing, next step, terminology, effect, alternatives, condition, procedure, interpretation), the preceding assistant move (answer, update, comparison, explanation, correction, summary), and how the follow-up arises (participant's discovery, a remaining gap, an earlier answer, a changed assumption). Include direct and indirect requests, short and full questions, and diverse domains. Avoid using identical 'what happens next' templates or making every question a support complaint. Make the distinction from SEEK_HELP particularly well represented without including actual SEEK_HELP records.

Follow master §§4.4, 7, 8 and 11, including assistant-utterance diversity, participant-response diversity, independent initiation, conversational trajectories, scenario diversity and structural repetition prevention. Use diverse domains (education, scheduling, workplace, everyday services, logistics, technical support and other ordinary conversations). Vary speech registers, sentence lengths, speaker-led progression and outcome types. Do not equate changed names, nouns, amounts or synonyms with novelty. Avoid forced customer-support scripts and question-answer dominance. Keep category behaviour fixed while varying the construction. Do not copy source examples verbatim as batch records.

## 10. Context requirements
Before generation, commit to this near-even distribution of preceding complete assistant–participant exchanges:

| Previous exchanges | 0 | 1 | 2 | 3 | 4 | 5 | 6 | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Records | 10 | 9 | 9 | 9 | 9 | 9 | 9 | 64 |

Context-dependent and changing-intent records must have sufficient non-empty relevant history to demonstrate the assigned method. Zero-context records must be self-contained in the current exchange and use an empty string for context. Do not pad dialogues to meet the allocation; plan naturally longer trajectories in advance. Context is one plain-text chronological string, alternating the same assistant and participant, not an array. Every preceding exchange must be complete. Current assistant and participant messages belong only in current_utterence. Do not duplicate the current exchange in context. Timestamps must be plausible elapsed conversation times, not calendar dates. Follow master §9 and schema §2 Fields 3–5.

## 11. Speaker identity
Machine C must open `speakernameregistery.txt` directly from its own sources. Use only approved actual names. Assign two distinct registry names to assistant and participant before writing each independent conversation, retain these roles in every prior and current exchange, and verify every attribution. The current assistant is first, the participant second. No generic role labels, invented names or mid-conversation identity switches. Vary registered pairs. Machine B is not the source of registry content; do not request it from Machine B or infer missing names.

## 12. Exact six-field JSONL structure
Use the following exact key order, with all six values strings:

1. `conversation_id`
2. `turn_id`
3. `timestamp`
4. `context`
5. `current_utterence`
6. `label`

The field name `current_utterence` is deliberately spelled this way. Use the exact label `AFFIRMATIVE_ENGAGED` in every record; do not add or append category numbers. Follow the complete schema reference: nonsequential unique alphanumeric suffixes with the exact prefixes `conversations_` and `turn_`; no reuse for independent conversations; timestamps in minutes:seconds with valid seconds; two properly attributed current messages in a single string. Use unique turn IDs throughout and retain conversation IDs only for genuine continuous conversations. No method, category, validation or split metadata in the JSONL.

## 13. Duplicate prevention and challenge-set protection
Review exact, near and structural duplicates within the batch and against previously available batches; vary actual construction, not names and surface synonyms. Compare IDs against previous batches when available; do not claim cross-batch verification otherwise. Reject repeated patterns and replace within the original method quota. Apply master §13 for challenge-set protection: track challenge/evaluation designations outside the six-field dataset and do not allow held-out challenge examples to leak into training.

## 14. Cross-label collision handling
Use the full approved target definition §4 (N1–N8), §5 and §9 plus master §6 and the other approved label definitions where relevant. Apply existing priority rules only. In particular distinguish negative attitude from neutral or mildly hesitant participation; difficulty communicating a response from ordinary conversation; transfer from continued interaction; requested pause from ongoing engagement; ending the whole conversation from finishing a single task; user-originated unrelated change from a response to the assistant's latest question; and an uninterpretable fragment from a contextually grounded response. Apply these distinctions to the category boundaries in §§6–8 above. Retain only unambiguous AFFIRMATIVE_ENGAGED Category 9 positives. Do not output contrasting negative examples in the batch.

## 15. Validation and independent post-generation method audit

Perform a separate review after generation rather than assuming the plan demonstrates compliance. For every actual record:
- Check the label, precise category, positive and negative rules, neighbouring-category boundaries, context interpretation, naturalness, construction diversity and global acceptance rules.
- Confirm the actual conversation satisfies its preassigned method-specific criterion. Record a concrete justification based on that conversation; a generic statement such as “this is a boundary example” is insufficient.
- Verify speaker registry and attribution, two current messages, complete chronological context and valid IDs/timestamp.
- Parse the line as JSON, validate the six ordered keys and string values, and verify the exact label.
- Internally mark ACCEPT, REVISE or REJECT as in master §17. Rewrite or replace failed records with their original assigned primary method and context quota. Review the replacement again.

Independently verify the final batch: exactly 64 valid records; 8 actual compliant records for each of all eight methods; exactly one primary method per record; no double-counted record; all category-pure; context allocation exact; IDs valid and unique as required; natural and varied constructions; no exact or near duplicates; every line passes JSON/schema validation; and the separate audit manifest maps to the final IDs and order. Recount after revisions. Never fill a quota with an unsuitable record. If a quota is not met, regenerate a replacement in that same method and repeat the review until all quotas and validation conditions pass.

### Separate final audit manifest
Create a separate CSV (not part of the JSONL) with exactly these columns: record_number, conversation_id, primary_method, method_specific_justification, validation_status. One row per final JSONL record in matching order; copy its exact conversation ID, use one of the eight method names, explain the actual qualifying construction specifically, and mark Pass or Fail. A release-ready manifest has 64 rows all marked Pass, with exactly 8 per method. Retain the internal pre-generation plan separately; do not retroactively assign methods or count the plan alone as validation.

## 16. Final output and release conditions

**Deliverable A:** `AFFIRMATIVE_ENGAGED_Category_9_64.jsonl` — exactly 64 raw JSONL lines, one valid JSON object per line, no Markdown fences, headers, outer array, commentary, method metadata or extra fields.

**Deliverable B:** `AFFIRMATIVE_ENGAGED_Category_9_audit.csv` — separate audit manifest containing the five columns above and exactly 64 matching entries (plus a CSV header). Properly escape CSV fields.

Respect the raw-JSONL-only requirement within Deliverable A; keep Deliverable B entirely separate, not appended to the dataset. Deliver both files separately. If separate artifacts cannot be produced, report the limitation rather than corrupting the dataset format.

Release only when all 64 records pass the category and schema checks, every one of the eight independent quotas has exactly 8 actual method-compliant records, context allocation and all other validation checks pass, no record is counted twice, and the audit manifest matches the final dataset. If a required reference is missing or any release condition remains unmet, treat the batch as incomplete and report the issue. Do not claim completion or validation without performing the checks.
