# **Master definition: UNCLEAR conversation label**

**Consolidated classification specification**

**For generation and validation**

Based on your original definition, the initial classification decisions, subsequent boundary tests, and the additional examples you approved, the major classification boundaries for the **UNCLEAR** label are sufficiently established for a consolidated working specification.

The central principle is:

**UNCLEAR applies when the participant's communication cannot be reliably understood from the available text and relevant conversation context.**

It does not apply merely because a statement is unusual, incomplete, contradictory, grammatically incorrect, ambiguous, or difficult to act upon.

The most important distinction is between **understanding what the participant communicates** and **having enough information to complete what the participant requests**.

# **1. Core definition**

**UNCLEAR is a conversational classification label applied when the participant's available textual communication is unintelligible, severely corrupted, semantically incoherent, or internally incompatible in a way that prevents the participant's communicated meaning or conversational intention from being reliably established.**

The communication may be UNCLEAR because:

- The words or phrases are unintelligible or severely corrupted.
- The sentence contains readable words but their relationships do not produce a reasonably interpretable meaning.
- The participant combines invented, meaningless, or unresolvable expressions with ordinary language.
- The communication is fragmented, disconnected, or interrupted so severely that its intended message cannot be recovered.
- Repetition becomes so disorganised that the participant's intended communication cannot be established.
- Essential parts of a statement are unintelligible and the remaining understandable portions do not establish the intended message.
- The participant expresses genuinely incompatible intentions that cannot be reconciled from the available communication.
- References or relationships within the statement are so unresolved that the intended meaning cannot reasonably be established.
- A conditional or unfinished statement is left in a form that prevents its intended communication from being understood.

The label must be based on the actual available text and relevant conversational context.

**The classifier must not assume missing words, invent an intended meaning, or speculate about what the participant might have said.**

### **The fundamental distinction**

| UNCLEAR                                                                          | NOT UNCLEAR                                                                           |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| The communication cannot reasonably be interpreted.                              | The communication is understandable, even if unusual.                                 |
| Words are severely corrupted or unintelligible.                                  | Grammar, spelling, or pronunciation may be imperfect, but meaning is recoverable.     |
| Readable words have no interpretable semantic relationship.                      | An unusual expression still communicates an understandable request or statement.      |
| Fragmentation prevents the intended message from being established.              | An incomplete sentence still communicates a recognisable intention.                   |
| Repetition destroys the recoverable meaning.                                     | Repetition does not prevent understanding.                                            |
| Essential unintelligible portions prevent identification of the intended action. | Some words are missing, but the overall message remains understandable.               |
| Genuinely incompatible intentions cannot be reconciled.                          | Contradictions, reversals, and complex instructions can still be understood.          |
| References cannot be interpreted even after considering context.                 | References are vague or unidentified, but the communication itself is understandable. |

### **The fundamental rule**

**UNCLEAR means the communication cannot reliably be understood. It does not mean the request cannot reliably be completed.**

For example:

- "I need to change my appointment." — NOT UNCLEAR. The request is understandable, even though the participant has not provided a new date.
- "Please send the document to..." — NOT UNCLEAR in the established boundary example. The recipient is missing, but the communication is understandable.
- "My account is sleeping under the blue number." — UNCLEAR. The statement does not communicate a reasonably recoverable meaning.
- "The moon is wearing my invoice, so please update the account." — NOT UNCLEAR. The opening is unusual, but the request to update the account is understandable.

# **2. Main categories of UNCLEAR**

The UNCLEAR label can be divided into the following working categories.

These categories describe different ways communication can become uninterpretable. They are not mutually exclusive, and one utterance may belong to multiple categories.

## **UNCLEAR category structure**

1. Garbled or unintelligible communication.
2. Semantically incoherent communication.
3. Fragmented or disconnected communication.
4. Repetitive or disorganised communication.
5. Uninterpretable relationships between words or statements.
6. Uninterpretable invented expressions.
7. Unresolvable mixed expressions.
8. Unresolvable private or unexplained codes.
9. Genuinely incompatible intentions.
10. Unresolvable contextual meaning.
11. Partially unintelligible communication.
12. Unrecoverable unfinished conditional communication.

The categories are explained below.

## **Category 1: Garbled or unintelligible communication**

UNCLEAR

### **Definition**

The participant's communication is so corrupted, garbled, or unintelligible that the actual message cannot reasonably be understood.

The problem is not simply poor grammar, spelling mistakes, unusual pronunciation, or informal language. The available text itself must prevent reliable interpretation.

This category includes communication where:

- Words are unrecognisable.
- The available text contains severely corrupted expressions.
- Most meaningful linguistic content is missing or unintelligible.
- The utterance contains disconnected sounds or unreadable text represented in the transcript.
- The available communication does not provide enough interpretable information to establish what the participant is communicating.

### **Subtypes**

**1A. Completely unintelligible communication**

- "[unintelligible]"
- "[garbled text]"
- "Narm flinter voss..."
- "[unrecognisable words throughout the utterance]"

**1B. Severely corrupted words**

- "Pls snd teh... [unrecognised characters] ...whrn thm."
- "I need the acc... [unreadable] ...yest..."
- "Trnfr... [garbled] ...bln."

**1C. Unintelligible sequences**

- "The... [unintelligible] ...because... [unintelligible]."
- "[garbled]... account... [garbled]... payment."

### **Important boundary**

Not every spelling or transcription error is UNCLEAR.

| Statement                                               | Classification | Reason                                      |
| ------------------------------------------------------- | -------------- | ------------------------------------------- |
| "Pls snd teh documnt tomorow."                          | NOT UNCLEAR    | The intended words are recoverable.         |
| "I need to update my address."                          | NOT UNCLEAR    | Fully understandable.                       |
| "Pls snd teh... [unrecognised characters] ...whrn thm." | UNCLEAR        | The communication is severely corrupted.    |
| "I need to... [garbled] ...the payment... [garbled]."   | UNCLEAR        | The intended message cannot be established. |

**Generation instruction:** Generate genuinely unintelligible or severely corrupted textual communication. Do not rely on ordinary spelling mistakes or grammatical imperfections.

**Validation instruction:** Determine whether the actual available text permits reliable interpretation. Do not speculate about missing audio or hypothetical recognition errors.

## **Category 2: Semantically incoherent communication**

UNCLEAR

### **Definition**

The participant uses recognisable words and may construct a grammatically formed sentence, but the words do not combine into a reasonably interpretable meaning.

The sentence may contain ordinary nouns, verbs, adjectives, and grammatical structures. However, their semantic relationship is incoherent or impossible to establish.

This category concerns the meaning of the combined expression, rather than the correctness of individual words.

### **Subtypes**

**2A. Meaningless subject-action relationships**

- "My account is sleeping under the blue number."
- "The invoice is dancing because the account forgot its shoes."
- "The payment has become a window."

**2B. Meaningless descriptions**

- "The account is supposed to be yesterday, but the reason is underneath the other one."
- "The payment is green on the left of tomorrow."

**2C. Incoherent comparative constructions**

- "Make the account less more than it was before."
- "Move the balance into a smaller amount of yesterday."

**2D. Grammatically formed but semantically meaningless statements**

- "The account is running because the number has forgotten the table."
- "The document is underneath the colour of the payment."

### **Important boundary: Unusual language versus incoherence**

An unusual expression does not automatically qualify as UNCLEAR.

Your classifications establish the following:

| Statement                                                       | Classification | Reason                                                     |
| --------------------------------------------------------------- | -------------- | ---------------------------------------------------------- |
| "The moon is wearing my invoice, so please update the account." | NOT UNCLEAR    | The request is understandable despite the unusual opening. |
| "Please move the payment into the yesterday category."          | NOT UNCLEAR    | The requested action is interpretable.                     |
| "My account is sleeping under the blue number."                 | UNCLEAR        | The meaning is not reasonably recoverable.                 |
| "The invoice is dancing because the account forgot its shoes."  | UNCLEAR        | The semantic relationships are incoherent.                 |
| "Make the account less more than it was before."                | UNCLEAR        | The intended comparative meaning cannot be established.    |

**Generation instruction:** Generate statements in which the semantic relationships genuinely prevent understanding. Include examples that contain grammatically correct words but produce incoherent overall meaning.

**Validation instruction:** Do not label unusual metaphors, creative expressions, strange descriptions, or unfamiliar terminology as UNCLEAR when the participant's actual request or statement remains understandable.

## **Category 3: Fragmented or disconnected communication**

UNCLEAR

### **Definition**

The participant communicates through fragments, disconnected phrases, incomplete expressions, or interrupted sequences that collectively fail to establish a reasonably understandable message.

Fragmentation alone is not sufficient.

This category applies only when the fragments are so incomplete or disconnected that the intended communication cannot reliably be recovered.

### **Subtypes**

**3A. Disconnected word fragments**

- "The... when... because... that one..."
- "Payment... account... yesterday... other..."
- "The number... no... the... because..."

**3B. Interrupted and unrecoverable expressions**

- "I want to... no... the... [unreadable]..."
- "Please... [unintelligible] ...the payment... tomorrow."
- "I need to... [garbled] ...the account... [garbled]."

**3C. Multiple disconnected statements**

- "The account was... yesterday. The other one... because... no."
- "Payment... not that... the document... tomorrow\... why?"

### **Important boundary: Incomplete but understandable communication**

A sentence can end abruptly without becoming UNCLEAR.

Examples:

| Statement                                                | Classification |
| -------------------------------------------------------- | -------------- |
| "I want to change my appointment to..."                  | NOT UNCLEAR    |
| "I was actually hoping that we could..."                 | NOT UNCLEAR    |
| "I need the invoice because..."                          | NOT UNCLEAR    |
| "Can you tell me whether..."                             | NOT UNCLEAR    |
| "The... when... because... that one..."                  | UNCLEAR        |
| "Please... [unintelligible] ...the payment... tomorrow." | UNCLEAR        |

The difference is whether the available fragments communicate a reasonably identifiable intention.

**Generation instruction:** Generate fragmented communication where the missing connections prevent recovery of the intended message. Include both genuinely unclear fragments and incomplete but understandable negative examples.

**Validation instruction:** Do not classify a statement as UNCLEAR merely because it is unfinished, interrupted, or grammatically incomplete.

## **Category 4: Repetitive or disorganised communication**

UNCLEAR

### **Definition**

The participant repeats words, phrases, or fragments in such a disorganised or disconnected manner that the intended message cannot reliably be established.

Repetition itself is not UNCLEAR.

The category applies when repetition combines with disorganisation, fragmentation, or semantic incoherence to prevent understanding.

### **Subtypes**

**4A. Excessive repetition without recoverable meaning**

- "Payment... payment... yesterday... payment... no... yesterday..."
- "The... the... the... [unreadable]... the... [unreadable]."

**4B. Repetition combined with fragmented speech**

- "I... I... payment... no... the... [garbled]... yesterday... what..."
- "The other... the other... no, the... [unreadable]... that... the other..."

**4C. Repetitive and disconnected instructions**

\- "Change... no... change... that... the other... no... change..."

### **Important boundary**

| Statement                                                         | Classification | Reason                                                          |
| ----------------------------------------------------------------- | -------------- | --------------------------------------------------------------- |
| "Help, help, help!"                                               | NOT UNCLEAR    | Clear request for help.                                         |
| "I need help, help with the payment."                             | NOT UNCLEAR    | Meaning is recoverable.                                         |
| "No, no, no, I don't want that."                                  | NOT UNCLEAR    | Clear rejection.                                                |
| "Change it, change it, change it."                                | NOT UNCLEAR    | Clear instruction.                                              |
| "Send it tomorrow. Tomorrow, not today."                          | NOT UNCLEAR    | Clear correction.                                               |
| "Payment, payment, yesterday, payment, no, yesterday, payment..." | UNCLEAR        | Repetition and disorganisation prevent reliable interpretation. |

**Generation instruction:** Include repeated words and phrases that genuinely obscure the intended message. Also include realistic repetitive but understandable negative examples.

**Validation instruction:** Evaluate whether repetition destroys recoverable meaning. Do not treat emphasis, panic, insistence, stuttering, or ordinary repetition as UNCLEAR.

## **Category 5: Uninterpretable relationships between words or statements**

UNCLEAR

### **Definition**

The participant's words or statements may individually be understandable, but their relationships cannot be reasonably interpreted.

The communication may contain multiple references, comparisons, conditions, or interdependent expressions that fail to establish a coherent intended meaning.

This category is not intended to capture every complicated sentence or reference.

It applies when the relationships themselves become unrecoverable.

### **Subtypes**

**5A. Uninterpretable relational descriptions**

- "The payment is green on the left of tomorrow."
- "The account is underneath the reason for the other number."

**5B. Unresolvable layered references**

\- "The other one, not the one that isn't the other one."

**5C. Uninterpretable relationships between statements**

\- "The account should be yesterday, but the reason is underneath the other one."

**5D. Incoherent comparative relationships**

\- "Make the account less more than it was before."

### **Important boundary: Complexity is not incoherence**

The following examples were classified NOT UNCLEAR:

- "I said yes, but that wasn't my answer."
- "Don't do what I just told you to do."
- "That is exactly what I didn't mean."
- "It happened because it didn't happen when it was supposed to happen."
- "The invoice is not unpaid unless it was never not processed."
- "I want the earlier date, not the later one, unless the earlier one is later."

These statements may be complicated, circular, or apparently contradictory. However, their communication can still be understood.

**Generation instruction:** Create expressions where the relationships between words or references prevent reliable interpretation. Avoid treating complex grammar or multiple negatives as automatically unclear.

**Validation instruction:** Distinguish a genuinely uninterpretable relationship from an awkward but understandable sentence.

## **Category 6: Uninterpretable invented expressions**

UNCLEAR

### **Definition**

The participant uses invented, fabricated, or apparently meaningless words in a way that prevents the overall communication from being understood.

The invented expressions must not have an established meaning in the available conversation.

This category applies when the participant's message depends on words that cannot reasonably be interpreted.

### **Examples**

- "Flinter the voss before the narm."
- "The account must be brenched before the flintering."
- "Move the invoice into the vossed position."
- "Narm the payment before the account becomes flinter."

### **Important boundary**

Invented expressions do not automatically make an entire message UNCLEAR if another part clearly communicates the participant's request.

For example:

- "Flinter the voss before the narm." — UNCLEAR.
- "The payment is flarm, but please update the account address." — The clearly understandable request must be considered; an invented expression alone does not automatically make the entire message UNCLEAR.

**Generation instruction:** Generate invented expressions that are genuinely uninterpretable in their context.

**Validation instruction:** Do not assume that unfamiliar words, technical terms, names, abbreviations, or industry-specific vocabulary are meaningless.

## **Category 7: Unresolvable mixed expressions**

UNCLEAR

### **Definition**

The participant combines ordinary language with invented, meaningless, or uninterpretable expressions in a way that prevents the overall communication from being understood.

Unlike Category 6, the utterance contains a mixture of recognisable and unrecognisable language.

The combination itself makes the intended meaning unrecoverable.

### **Examples**

- "The payment is flarm, but the account should be twen."
- "Please make the account voss before moving the payment into the narm."
- "The invoice is correctly flintered, so the balance must be under the blue narm."

### **Important boundary**

A mixed expression is not automatically UNCLEAR if the participant's actual intention can still be established.

For example:

- "The account is flarm, but I need you to send me the invoice." — The request to send the invoice is understandable.
- "The payment is flarm, but the account should be twen." — UNCLEAR when neither expression nor their relationship can be interpreted.

**Generation instruction:** Combine understandable language with invented expressions so that the overall intended meaning is genuinely unrecoverable.

**Validation instruction:** Evaluate the entire communication. Do not label an otherwise clear request UNCLEAR simply because it contains an unfamiliar or meaningless phrase.

## **Category 8: Unresolvable private or unexplained codes**

UNCLEAR

### **Definition**

The participant uses a private, unexplained, or invented code or expression as the central content of the communication, and the available conversation does not provide enough information to interpret it.

The code must prevent understanding of what the participant is communicating.

### **Examples**

- "Do the 7-Blue-Thursday thing."
- "Move it into category XQ-19 before the other one."
- "Apply the Voss-Delta procedure."
- "Use the blue-seven action from the previous system."

### **Important boundary: Unfamiliar codes are not automatically UNCLEAR**

An unexplained code or reference number does not automatically make the message UNCLEAR.

For example:

- "Please do the usual thing with reference code QX-19." — NOT UNCLEAR.
- "I need to speak about transaction TX-4821." — NOT UNCLEAR.
- "Do the 7-Blue-Thursday thing." — UNCLEAR when the expression is the central instruction and cannot be interpreted from context.

**Generation instruction:** Generate codes or private expressions that are genuinely uninterpretable and essential to understanding the message.

**Validation instruction:** Do not label transaction numbers, reference codes, identifiers, or unfamiliar terminology as UNCLEAR merely because their meanings are not independently known.

## **Category 9: Genuinely incompatible intentions**

UNCLEAR

### **Definition**

The participant communicates two or more intentions that are directly incompatible, and the available message and conversation context do not establish which intention is operative.

The contradiction must prevent the participant's intended communication from being reliably established.

This category concerns incompatible intentions, not merely contradictory factual claims.

### **Subtypes**

**9A. Simultaneously incompatible requests**

- "I want you to continue explaining, but I don't want to hear any more of this explanation."
- "Cancel the payment, but make sure the payment goes through."

**9B. Incompatible instructions without clarification**

- "Do not send the document, but send it immediately."
- "Close the account while keeping it open."

**9C. Unresolved changes in intention**

\- "I want to cancel... no, [unintelligible] ...the appointment."

### **Important boundary: Contradictions do not automatically mean UNCLEAR**

This is one of the most important boundaries established in your classifications.

The following are NOT UNCLEAR:

- "I don't want to proceed. Actually, yes, let's proceed."
- "I want to transfer the money to John, no, to James."
- "I want to transfer the money to John, no, [unintelligible], not John."
- "Don't cancel the order unless I tell you to cancel it."
- "I definitely attended the meeting, but I was not physically present at any point."

The participant may correct themselves, reverse a decision, express contradictory information, or use complicated conditions while still communicating something understandable.

**Generation instruction:** Generate genuinely incompatible intentions where no final or operative intention can be established.

**Validation instruction:** Look for a clear correction, final instruction, condition, or other contextual resolution before assigning UNCLEAR.

## **Category 10: Unresolvable contextual meaning**

UNCLEAR

### **Definition**

The participant's communication depends on contextual references or relationships that cannot be reliably interpreted, even after considering the available conversation.

This category applies only when the unresolved contextual meaning prevents understanding of the actual communication.

A vague reference, missing identity, or unidentified object is not automatically UNCLEAR.

### **Subtypes**

**10A. Multiple competing referents**

- "The other one, not the one that isn't the other one."
- "Use that one, except the one that was the other one."

**10B. Unresolvable contextual relationships**

- "Move it to the one that was before the one I didn't choose."
- "Do what happened to the other one when the previous one was different."

**10C. Context-dependent expressions that remain unrecoverable**

- "That is not the one that wasn't the one I meant."
- "Use the previous other one, not the current previous one."

### **Important boundary: Missing context does not automatically mean UNCLEAR**

Your classifications establish that the following are NOT UNCLEAR:

- "Move that over there too." — NOT UNCLEAR.
- "I want to speak to him about my payment." — NOT UNCLEAR.
- "Please send the document to..." — NOT UNCLEAR.
- "I want to change my appointment." — NOT UNCLEAR.
- "That was not what I meant when I said that was what I meant." — NOT UNCLEAR.
- "Use the previous address, not the current previous address." — NOT UNCLEAR.

The participant can communicate an understandable intention even when the evaluator does not know the exact object, person, date, or destination.

**Generation instruction:** Create examples where the references themselves prevent interpretation of the communication, not merely examples with missing details.

**Validation instruction:** Do not confuse an unidentified referent with an unintelligible utterance.

## **Category 11: Partially unintelligible communication**

UNCLEAR when the overall message is unrecoverable

### **Definition**

The participant communicates a mixture of understandable and unintelligible material, but the unintelligible portion prevents the overall intended communication from being reliably established.

The presence of an unintelligible segment is not sufficient by itself.

The classifier must evaluate the whole utterance and determine whether the remaining understandable information establishes the participant's main communication.

### **Subtypes**

**11A. Essential action is unintelligible**

- "Please... [unintelligible] ...the payment... tomorrow."
- "I want to... [garbled] ...the account."

**11B. Unintelligible correction**

\- "I want to cancel... no, [unintelligible] ...the appointment."

**11C. Unintelligible information obscures the message**

\- "The account... [unintelligible] ...because the other one..."

### **Important boundary: Recoverable meaning**

Your classifications establish these distinctions:

| Statement                                                                 | Classification | Reason                                            |
| ------------------------------------------------------------------------- | -------------- | ------------------------------------------------- |
| "I need to change my... [unintelligible] ...because it is wrong."         | NOT UNCLEAR    | The main intention is recoverable.                |
| "Please... [unintelligible] ...the payment... tomorrow."                  | UNCLEAR        | The intended action is not established.           |
| "I want to cancel... no, [unintelligible] ...the appointment."            | UNCLEAR        | The correction obscures the final intention.      |
| "The payment was... [unintelligible] ...but I received the receipt."      | NOT UNCLEAR    | The overall communication remains understandable. |
| "Change the address. The address... [unintelligible] ...not the payment." | NOT UNCLEAR    | The main instruction remains clear.               |
| "I... I need to... change my address, please."                            | NOT UNCLEAR    | Hesitation does not prevent understanding.        |

There is no fixed percentage of understandable words required.

The relevant question is whether the overall message can be reliably interpreted.

**Generation instruction:** Generate examples with varying amounts of intelligible and unintelligible material. Include cases where the main intention survives and cases where it does not.

**Validation instruction:** Do not classify an utterance based on the number of unreadable words alone. Evaluate whether the missing portion is essential to understanding the message.

## **Category 12: Unrecoverable unfinished conditional communication**

UNCLEAR

### **Definition**

The participant begins a conditional or dependent statement but the available communication ends before the statement establishes an interpretable intended message.

This category is based on a specific established boundary example. It must not be generalised to all unfinished sentences or conditional expressions.

### **Established example**

\- "If payment arrives before Friday..." — UNCLEAR.

In this example, the conditional statement is left without enough information to establish the intended communication.

### **Important boundary**

An unfinished statement is not automatically UNCLEAR.

The following were classified NOT UNCLEAR:

- "I want to change my appointment to..."
- "I need the invoice because..."
- "Can you tell me whether..."
- "I was actually hoping that we could..."

These examples communicate an understandable intention even though the sentence is unfinished.

**Generation instruction:** Use this category narrowly. Generate conditional fragments only where the available communication genuinely prevents the intended message from being established.

**Validation instruction:** Do not classify every unfinished conditional, sentence, or explanation as UNCLEAR. The actual recoverability of the communication must determine the label.

# **3. Categories and situations that must NOT be classified as UNCLEAR**

This section is essential because many false positives arise from treating unusual or incomplete communication as unintelligible.

The following are established exclusion categories.

## **N1. Understandable but incomplete communication**

A sentence may be unfinished while still communicating a recognisable intention.

Examples:

- "I want to change my appointment to..."
- "I need the invoice because..."
- "I was hoping that we could..."
- "Can you tell me whether..."

**Rule:** Missing information does not automatically mean missing meaning.

## **N2. Missing task details**

A participant may not provide enough information to complete a request.

Examples:

- "I need to change my appointment."
- "Please send the document to..."
- "I want to speak to him about my payment."
- "Move that over there."

**Rule:** The participant's intention may be clear even when the requested action lacks essential details.

## **N3. Understandable contradictions**

A participant may communicate contradictory facts or descriptions without becoming unclear.

Examples:

- "I definitely attended the meeting, but I was not physically present at any point."
- "The payment was made yesterday, but the receipt says today."
- "It happened because it didn't happen when it was supposed to happen."

**Rule:** Logical inconsistency and communication unintelligibility are different things.

## **N4. Clear corrections and changed intentions**

Examples:

- "I want to send it to John, no, to James."
- "I don't want to proceed. Actually, yes, let's proceed."
- "Send it tomorrow. Tomorrow, not today."

**Rule:** A clear final correction resolves the earlier statement.

## **N5. Hesitation and disfluency**

Examples:

- "Um, well, I think... maybe we should move it to Friday."
- "I... I need to... change my address, please."
- "Uh, let me just check."

**Rule:** Hesitation does not mean the participant's communication is unintelligible.

## **N6. Participant confusion or uncertainty**

Examples:

- "I don't understand what approved means."
- "I'm not sure whether to accept the offer."
- "Transfer forty or fourteen, I can't remember which."

**Rule:** A participant can be confused about a matter while communicating that confusion clearly.

## **N7. Unusual but meaningful statements**

Examples:

- "The moon is wearing my invoice, so please update the account."
- "Please move the payment into the yesterday category."
- "The computer is taking a holiday."

**Rule:** Unusual expressions must not be labelled UNCLEAR when the communication remains understandable.

## **N8. Understandable grammatical errors**

Examples:

- "Yesterday me go office and then payment not happen."
- "Pls snd teh documnt tomorow."
- "I need account change because wrong."

**Rule:** Grammar and spelling are not the deciding criteria.

## **N9. Unfamiliar codes and references**

Examples:

- "I need to speak about transaction TX-4821."
- "Please do the usual thing with reference code QX-19."

**Rule:** A code or reference does not need to be independently understood if the overall communication is clear.

## **N10. Understandable statements with missing contextual references**

Examples:

- "Why did that happen?"
- "Yes, that one."
- "I want to speak to him."
- "That one was wrong."

**Rule:** The absence of a clearly identifiable referent does not automatically make the communication UNCLEAR.

## **N11. Understandable topic changes**

A participant may unexpectedly introduce an unrelated subject.

This is not automatically UNCLEAR.

**Rule:** A change of subject is different from an unintelligible statement.

## **N12. Understandable disagreement or negative feedback**

Examples:

- "No, I don't agree."
- "That is incorrect."
- "You misunderstood what I meant."

**Rule:** Disagreement is meaningful communication.

## **N13. Multiple understandable requests**

Examples:

- "Update my address and send me the new statement."
- "Cancel the appointment and book another one."

**Rule:** Multiple requests do not make an utterance UNCLEAR merely because they contain more than one action.

## **N14. Language changes**

A language change must not be treated as UNCLEAR merely because the classifier does not understand the language.

**Rule:** Do not classify language changes as unintelligible communication.

## **N15. Database-recoverable information**

Examples:

- "I want to discuss transaction TX-4821."
- "I have an issue with my last order."

**Rule:** Do not classify a statement as UNCLEAR because some information needs to be retrieved from an external record or database.

## **N16. Silence or absence of speech**

Silence is not an UNCLEAR utterance.

**Rule:** When no utterance is supplied, there is no textual communication to classify as UNCLEAR.

# **4. Cross-cutting rules that apply to every UNCLEAR category**

These are global classification rules. They take priority over superficial similarities between examples.

## **Rule A: Judge only the available text and relevant context**

The classifier does not have access to the original audio.

Therefore:

- Do not speculate about what the speaker might have said.
- Do not invent hypothetical ASR errors.
- Do not assume that a meaningful transcript must have been misrecognised.
- Do not reconstruct missing words from imagined audio.
- Do not classify meaningful text as UNCLEAR because the original audio might have contained something different.

If the actual available text is severely corrupted, it can be UNCLEAR because of the corruption present in that text.

## **Rule B: Evaluate the overall communication**

Do not classify individual words in isolation.

Consider:

1. What does the participant communicate in the complete available utterance?
2. Which parts are understandable?
3. Which parts are unintelligible?
4. Do the understandable parts establish the main intention?
5. Does the relevant conversation resolve any ambiguity?
6. Does an unintelligible portion prevent the final meaning from being established?

A single unclear phrase does not automatically make the entire utterance UNCLEAR.

## **Rule C: Do not invent missing information**

The classifier must distinguish three things:

| Information type                     | Meaning                                                             |
| ------------------------------------ | ------------------------------------------------------------------- |
| Communicated information             | What the participant actually says.                                 |
| Contextually recoverable information | What can reasonably be established from the available conversation. |
| Guessed information                  | What the classifier assumes without sufficient evidence.            |

Only the first two can support a classification.

Do not use guesses to repair an otherwise unintelligible statement.

## **Rule D: Understandability takes priority over grammatical correctness**

A statement can be grammatically incorrect but understandable.

A statement can also be grammatically correct but meaningless.

Examples:

- "Yesterday me go office and then payment not happen." — NOT UNCLEAR.
- "The invoice is dancing because the account forgot its shoes." — UNCLEAR.

The classifier must assess meaning, not grammar.

## **Rule E: Complexity does not automatically mean UNCLEAR**

Complex negatives, circular wording, layered references, and unusual sentence structures can still be understood.

Examples:

- "Don't do what I just told you to do."
- "That is exactly what I didn't mean."
- "The payment is stopped until it is no longer stopped."

These must not automatically receive UNCLEAR.

## **Rule F: Contradiction must be evaluated carefully**

Distinguish:

- Contradictory factual information.
- Clear corrections.
- Changed intentions.
- Conditional instructions.
- Simultaneously incompatible instructions with no resolution.

Only the final situation may justify UNCLEAR when the intended communication cannot be established.

## **Rule G: Context can resolve meaning, but cannot justify guessing**

Context should be used to interpret references and relationships.

However, context must not be used to invent a meaning that the participant did not communicate.

A reference that is unidentified may still be understandable as a reference.

An expression that has no recoverable meaning remains UNCLEAR even if the conversation concerns a related topic.

## **Rule H: Do not use a fixed intelligibility percentage**

There is no established percentage of readable words that determines UNCLEAR.

A short utterance can be UNCLEAR if its essential meaning is unintelligible.

A longer utterance can be NOT UNCLEAR if the main message remains recoverable despite missing sections.

## **Rule I: One understandable intention can be sufficient**

An utterance may contain irrelevant, unusual, or incoherent material while also containing a clear request.

For example:

"The moon is wearing my invoice, so please update the account."

The unusual opening does not erase the understandable request.

The classifier must evaluate the complete communication rather than automatically rejecting an utterance because one part is strange.

## **Rule J: Distinguish unclear communication from insufficient task information**

This is one of the most important global rules.

| Participant statement                                          | Communication understandable? | UNCLEAR? |
| -------------------------------------------------------------- | ----------------------------- | -------- |
| "I need to change my appointment."                             | Yes                           | No       |
| "Send the document to..."                                      | Yes                           | No       |
| "Please update my account."                                    | Yes                           | No       |
| "My account is sleeping under the blue number."                | No                            | Yes      |
| "The invoice is dancing because the account forgot its shoes." | No                            | Yes      |

The fact that an assistant needs to ask a follow-up question does not mean the participant's communication is UNCLEAR.

# **5. Master decision procedure for validation**

Use the following procedure when deciding whether a candidate utterance should receive UNCLEAR or NOT UNCLEAR.

## **UNCLEAR validation decision tree**

**Start: Evaluate the participant's actual available text together with relevant conversation context.**

**1. Is there an actual utterance to classify?**

- NO → Do not classify silence or absent input as UNCLEAR.
- YES → Continue.

**2. Can the communication be reasonably understood from the available text?**

- YES → Continue to Step 3.
- NO → UNCLEAR.

**3. Are the words and their semantic relationships interpretable?**

- YES → Continue.
- NO → UNCLEAR.

**4. Is the communication fragmented, repetitive, or partially unintelligible?**

- NO → Continue.
- YES → Determine whether the overall message remains recoverable.

If the main communication remains recoverable → NOT UNCLEAR.

If the main communication cannot be established → UNCLEAR.

**5. Does the communication contain contradictory or apparently incompatible statements?**

- NO → Continue.
- YES → Determine whether the contradiction is resolved through correction, context, conditions, or a clear final intention.

If resolved or understandable → NOT UNCLEAR.

If genuinely incompatible intentions remain unresolved → UNCLEAR.

**6. Does the communication contain unfamiliar words, invented expressions, codes, or unusual descriptions?**

- NO → Continue.
- YES → Determine whether the overall intended meaning remains understandable.

If understandable → NOT UNCLEAR.

If the expressions prevent reliable interpretation → UNCLEAR.

**7. Is the only problem missing information, incomplete details, or an unidentified reference?**

- YES → NOT UNCLEAR, unless the actual communication itself is unrecoverable.
- NO → Continue.

**8. Can the participant's overall communication be reliably established without guessing?**

- YES → NOT UNCLEAR.
- NO → UNCLEAR.

### **Important application note**

The decision tree is an evaluation framework, not a mechanical keyword test.

The final classification must reflect the actual communication, rather than the presence of a particular word, grammatical construction, or sentence pattern.

# **6. Rules for generating UNCLEAR examples**

The generation process should cover all the established categories without producing repetitive examples of the same underlying pattern.

### **Generation dimensions**

| Dimension               | What to generate                                                                    |
| ----------------------- | ----------------------------------------------------------------------------------- |
| Intelligibility         | Completely unintelligible and severely corrupted text.                              |
| Semantics               | Grammatically formed but incoherent statements.                                     |
| Fragmentation           | Disconnected phrases and unrecoverable interruptions.                               |
| Repetition              | Repeated fragments that prevent meaning recovery.                                   |
| Word relationships      | Uninterpretable relationships between otherwise recognisable words.                 |
| Invented expressions    | Fabricated words without recoverable meaning.                                       |
| Mixed expressions       | Ordinary words combined with meaningless expressions.                               |
| Codes                   | Unexplained expressions that are essential to the instruction.                      |
| Contradictions          | Genuinely incompatible intentions without resolution.                               |
| Context                 | Unresolvable contextual relationships.                                              |
| Partial intelligibility | Mixed understandable and unintelligible communication.                              |
| Conditional fragments   | Narrowly defined unfinished conditional examples where meaning cannot be recovered. |

### **Generation quality requirements**

Every generated UNCLEAR example must satisfy these requirements:

1. The communication must genuinely prevent reliable understanding.
2. The example must not be labelled UNCLEAR merely because it is incomplete.
3. The example must not depend on missing task details alone.
4. The example must not depend on hypothetical audio or ASR errors.
5. The example must not be a simple grammatical error.
6. The example must not be a clear correction or change of intention.
7. The example must not be a merely unusual but understandable statement.
8. The example must not be a meaningful request containing unfamiliar terminology.
9. The example must not be a contradiction that can be resolved through context.
10. The example must be distinguishable from other examples in the same category.
11. Where context is necessary, provide enough context to establish why the meaning cannot be recovered.
12. Include difficult NOT UNCLEAR examples to prevent overclassification.

### **Recommended dataset coverage**

The following is a suggested generation distribution, not an additional classification rule.

| Category                                 | Suggested share |
| ---------------------------------------- | --------------- |
| Garbled or unintelligible communication  | 12%             |
| Semantically incoherent communication    | 15%             |
| Fragmented or disconnected communication | 10%             |
| Repetitive or disorganised communication | 8%              |
| Uninterpretable word relationships       | 10%             |
| Invented expressions                     | 7%              |
| Mixed expressions                        | 7%              |
| Unexplained codes                        | 5%              |
| Genuinely incompatible intentions        | 8%              |
| Unresolvable contextual meaning          | 5%              |
| Partially unintelligible communication   | 8%              |
| Unfinished conditional communication     | 5%              |

These proportions can be adjusted according to the target dataset size and the importance of each pattern.

# **7. Rules for validating UNCLEAR examples**

Validation must test both whether the communication is genuinely unclear and whether it has been incorrectly labelled UNCLEAR due to superficial characteristics.

### **Positive validation checklist**

A candidate may receive UNCLEAR when:

- The available text is genuinely unintelligible.
- Severe textual corruption prevents interpretation.
- Recognisable words form an incoherent overall statement.
- Fragmented communication prevents the intended message from being recovered.
- Repetition and disorganisation destroy the message's meaning.
- Relationships between words or statements cannot reasonably be interpreted.
- Invented expressions make the central communication unintelligible.
- Mixed expressions prevent the overall meaning from being established.
- An unexplained code is essential to the communication and cannot be interpreted.
- Genuinely incompatible intentions remain unresolved.
- Essential portions of the utterance are unintelligible.
- An unfinished conditional statement leaves the intended communication unrecoverable.

### **Negative validation checklist**

A candidate should receive NOT UNCLEAR when:

- The sentence is incomplete but its intention is understandable.
- The participant omits information needed to complete the request.
- The participant uses incorrect grammar.
- The participant makes spelling mistakes.
- The participant hesitates or repeats words.
- The participant corrects an earlier statement.
- The participant expresses contradictory factual information.
- The participant uses complex or circular wording.
- The participant uses an unusual metaphor or description.
- The participant changes the subject.
- The participant expresses confusion or uncertainty.
- The participant uses a reference that is not independently identified.
- The participant uses a transaction ID, code, or unfamiliar technical term.
- Part of the utterance is unintelligible but the main intention remains recoverable.
- The communication is meaningful even though the requested task cannot yet be completed.

### **Validation errors to avoid**

**False positive 1: Treating incomplete sentences as UNCLEAR**

Incorrect: "I need to change my appointment to..." is UNCLEAR.

Correct: The participant's intention to change the appointment is understandable.

**False positive 2: Treating missing information as UNCLEAR**

Incorrect: "Please send the document to..." is UNCLEAR.

Correct: The participant is requesting that the document be sent. The recipient is missing, but the communication is understandable.

**False positive 3: Treating all contradictions as UNCLEAR**

Incorrect: "I want John, no, James" is UNCLEAR.

Correct: The correction establishes the final intention.

**False positive 4: Treating unusual language as UNCLEAR**

Incorrect: Every sentence containing an unusual metaphor is UNCLEAR.

Correct: Evaluate whether the overall communication remains understandable.

**False positive 5: Treating unfamiliar codes as UNCLEAR**

Incorrect: A transaction reference makes the sentence UNCLEAR.

Correct: A code can be meaningful as an identifier even when its underlying details are unknown.

**False positive 6: Treating every repetition as UNCLEAR**

Incorrect: "No, no, no, I don't want that" is UNCLEAR.

Correct: The rejection is understandable.

**False negative 1: Accepting meaningless grammar as understandable**

Incorrect: "My account is sleeping under the blue number" is NOT UNCLEAR because every word is recognisable.

Correct: Recognisable words do not guarantee a coherent meaning.

**False negative 2: Ignoring incompatible intentions**

Incorrect: "Cancel the payment, but make sure it goes through" is NOT UNCLEAR.

Correct: The two instructions are directly incompatible and no resolution is provided.

**False negative 3: Ignoring essential unintelligible corrections**

Incorrect: "I want to cancel... no, [unintelligible] ...the appointment" is NOT UNCLEAR.

Correct: The missing correction prevents the final intention from being established.

# **8. Important distinction: UNCLEAR versus related conversational intents**

UNCLEAR must remain separate from other conversational labels.

| Related conversational intent | Difference from UNCLEAR                                                                                                 |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| HOLD                          | HOLD communicates an understandable temporary pause. UNCLEAR concerns communication that cannot reliably be understood. |
| SEEK_HELP                     | A participant can clearly ask for assistance, even when they are confused or uncertain.                                 |
| CONVERSATION_BREAK            | A participant can meaningfully change the topic or move away from the current subject.                                  |
| NEGATIVELY_ENGAGED            | Negative feedback, frustration, disagreement, or rejection can be clearly communicated.                                 |
| AFFIRMATIVE_ENGAGED           | Agreement and positive acknowledgement can be understandable even when brief.                                           |
| END                           | A participant can clearly communicate that they want to finish the interaction.                                         |

**Important:** A statement must not be labelled UNCLEAR simply because it could belong to another conversational category.

The participant's actual communication must be understood before determining which conversational intent applies.

# **9. Reference examples for generation and validation**

These examples consolidate the major boundaries established during the classification process.

| #  | Statement                                                                                   | Classification |
| -- | ------------------------------------------------------------------------------------------- | -------------- |
| 1  | "The moon is wearing my invoice, so please update the account."                             | NOT UNCLEAR    |
| 2  | "My account is sleeping under the blue number."                                             | UNCLEAR        |
| 3  | "Please move the payment into the yesterday category."                                      | NOT UNCLEAR    |
| 4  | "The invoice is dancing because the account forgot its shoes."                              | UNCLEAR        |
| 5  | "Make the account less more than it was before."                                            | UNCLEAR        |
| 6  | "I need to change my appointment to..."                                                     | NOT UNCLEAR    |
| 7  | "If payment arrives before Friday..."                                                       | UNCLEAR        |
| 8  | "I want to transfer the money to John, no, to James."                                       | NOT UNCLEAR    |
| 9  | "Cancel the payment, but make sure the payment goes through."                               | UNCLEAR        |
| 10 | "Don't cancel the order unless I tell you to cancel it."                                    | NOT UNCLEAR    |
| 11 | "The payment is green on the left of tomorrow."                                             | UNCLEAR        |
| 12 | "Please do the usual thing with reference code QX-19."                                      | NOT UNCLEAR    |
| 13 | "The other one, not the one that isn't the other one."                                      | UNCLEAR        |
| 14 | "That is exactly what I didn't mean."                                                       | NOT UNCLEAR    |
| 15 | "Please... [unintelligible] ...the payment... tomorrow."                                    | UNCLEAR        |
| 16 | "I need to change my... [unintelligible] ...because it is wrong."                           | NOT UNCLEAR    |
| 17 | "I... I need to... change my address, please."                                              | NOT UNCLEAR    |
| 18 | "Payment... payment... yesterday... payment... no..."                                       | UNCLEAR        |
| 19 | "Help, help, help!"                                                                         | NOT UNCLEAR    |
| 20 | "I want you to continue explaining, but I don't want to hear any more of this explanation." | UNCLEAR        |
| 21 | "I don't want to proceed. Actually, yes, let's proceed."                                    | NOT UNCLEAR    |
| 22 | "Do the 7-Blue-Thursday thing."                                                             | UNCLEAR        |
| 23 | "I want to speak about transaction TX-4821."                                                | NOT UNCLEAR    |
| 24 | "The computer is taking a holiday."                                                         | NOT UNCLEAR    |
| 25 | "Yesterday me go office and then payment not happen."                                       | NOT UNCLEAR    |
| 26 | "The account should remain open after it has been closed, but it must not be open."         | NOT UNCLEAR    |
| 27 | "The payment has become a window."                                                          | UNCLEAR        |
| 28 | "I want to cancel... no, [unintelligible] ...the appointment."                              | UNCLEAR        |
| 29 | "Change the address. The address... [unintelligible] ...not the payment."                   | NOT UNCLEAR    |
| 30 | "Why did that happen?"                                                                      | NOT UNCLEAR    |

These examples should be treated as reference cases for the specific boundaries they illustrate. Do not turn an individual example into an unrestricted rule that overrides the core definition.

# **10. Final authoritative definition**

The following is the compact master definition suitable for placing at the beginning of dataset-generation and validation specifications.

# **UNCLEAR — Master definition**

**UNCLEAR** is a conversational classification label applied when the participant's available textual communication cannot be reliably understood from the utterance and relevant conversation context.

It applies when communication is unintelligible, severely corrupted, semantically incoherent, fragmented beyond recovery, excessively disorganised, or constructed from word and statement relationships that do not establish a reasonably interpretable meaning. It also includes invented or mixed expressions that make the central communication unrecoverable, essential unintelligible portions that prevent identification of the intended message, and genuinely incompatible intentions that cannot be reconciled through the available context.

The label can apply to completely unintelligible communication, partially intelligible communication, meaningless combinations of recognisable words, disorganised repetitions, unresolved contextual relationships, unexplained expressions that are essential to the message, and narrowly defined unfinished statements where the intended communication cannot be established.

However, **UNCLEAR does not mean incomplete, grammatically incorrect, unusual, contradictory, ambiguous, or difficult to fulfil.**

A statement must not be classified as UNCLEAR merely because the participant has omitted a date, recipient, amount, reference, or other information required to complete a task. It must not be classified as UNCLEAR merely because the participant uses poor grammar, misspells words, hesitates, repeats themselves, changes their mind, expresses uncertainty, uses unfamiliar terminology, or communicates an unusual but understandable statement.

Likewise, factual contradictions, complex negatives, circular expressions, and layered references must not automatically receive UNCLEAR when their overall communication remains reasonably interpretable.

Classification must use only the actual available textual communication and relevant conversation context. The classifier must not speculate about missing audio, hypothetical speech-recognition errors, or words that were not supplied. Context may resolve a reference or clarify a statement, but it must not be used to invent an unsupported meaning.

The overall communication must be evaluated rather than individual words or isolated fragments. Partially unintelligible communication should receive UNCLEAR only when the remaining understandable content is insufficient to establish the participant's main communicated meaning or intention.

**The central distinction is between communication that cannot be reliably understood and communication that is understandable but lacks information needed to complete the requested task.**

**Core test: Can a reasonable listener establish what the participant is communicating from the available text and relevant context without inventing or guessing missing meaning?**

- If YES → **NOT UNCLEAR**.
- If NO → **UNCLEAR**.

# **11. Final category summary**

| No. | UNCLEAR category                                          | Main characteristic                                       |
| --- | --------------------------------------------------------- | --------------------------------------------------------- |
| 1   | Garbled or unintelligible communication                   | Text cannot be reliably understood.                       |
| 2   | Semantically incoherent communication                     | Recognisable words produce no recoverable meaning.        |
| 3   | Fragmented or disconnected communication                  | Disconnected fragments prevent message recovery.          |
| 4   | Repetitive or disorganised communication                  | Repetition destroys the intended meaning.                 |
| 5   | Uninterpretable relationships between words or statements | Relationships cannot reasonably be interpreted.           |
| 6   | Uninterpretable invented expressions                      | Fabricated words prevent understanding.                   |
| 7   | Unresolvable mixed expressions                            | Ordinary and invented language combine incoherently.      |
| 8   | Unresolvable private or unexplained codes                 | Essential code-based meaning cannot be recovered.         |
| 9   | Genuinely incompatible intentions                         | Conflicting intentions remain unresolved.                 |
| 10  | Unresolvable contextual meaning                           | References and relationships cannot be established.       |
| 11  | Partially unintelligible communication                    | Missing essential content prevents recovery.              |
| 12  | Unrecoverable unfinished conditional communication        | A specific unfinished conditional prevents understanding. |

**These are working categories, not mutually exclusive labels.** The final binary classification must always be determined by the core definition.

## **12. Most important rules to preserve during generation and validation**

1. **Understandability is the deciding factor, not grammatical correctness.**
2. **Incomplete sentences are not automatically UNCLEAR.**
3. **Missing task information is not the same as missing meaning.**
4. **Unusual language is not automatically UNCLEAR.**
5. **Contradictions are not automatically UNCLEAR.**
6. **Clear self-corrections are NOT UNCLEAR.**
7. **Repetition is not automatically UNCLEAR.**
8. **Partial unintelligibility matters only when it prevents recovery of the main communication.**
9. **Context should be used to understand, not to guess.**
10. **Do not speculate about audio or hypothetical ASR errors.**
11. **An unfamiliar code or reference is not automatically UNCLEAR.**
12. **Evaluate the participant's entire communication before assigning the label.**

The most important sentence for the entire specification remains:

**UNCLEAR means the communication cannot reliably be understood. It does not mean the request cannot reliably be completed.**