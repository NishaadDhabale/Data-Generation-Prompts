# **Master definition: SEEK_HELP conversation label**

Consolidated classification specification

**For generation and validation**

Based on your original 60 classifications, subsequent boundary answers, and the latest three tests, the major boundaries are sufficiently established to consolidate the SEEK_HELP specification.

Your latest answers add two particularly important distinctions:

- Asking the assistant to write an answer purely to save time is **NOT SEEK_HELP**.
- Asking the assistant to review an already prepared answer and identify overlooked points is **NOT SEEK_HELP**.
- Needing help keeping track of conversational turns, understanding what has happened, and identifying what needs to be addressed next is **SEEK_HELP**.

The last point expands the label beyond understanding individual questions or producing individual responses. It also covers assistance navigating the conversation as a whole.

# **1. Core definition**

**SEEK_HELP is a conversational intent in which a participant expresses, demonstrates, or requests assistance because they need support understanding, interpreting, navigating, or meaningfully participating in the current conversation, including determining what to communicate, understanding what is expected, recalling or locating necessary information, and organising or formulating an appropriate response.**

The participant may need assistance because they:

- Do not understand a question, statement, term, instruction, or explanation.
- Cannot determine how to interpret or apply instructions.
- Need clarification about contradictory or ambiguous instructions.
- Do not know what to communicate in response to the assistant.
- Need to understand what information, format, or level of detail is expected.
- Need help deciding which relevant information to include.
- Have information but cannot organise it into a meaningful response.
- Know what they want to communicate but need help expressing it.
- Need examples or suggestions to understand how to construct an appropriate response.
- Cannot remember or locate information necessary to participate.
- Have lost track of the conversation or its previous conversational turns.
- Need help identifying outstanding matters and determining what they should address next.
- Experience communication-access difficulties that interfere with understanding or participation.

SEEK_HELP does not require the participant to be completely incapable of answering. They may understand the general question and know the information they want to communicate but still need assistance to produce an appropriate contribution.

However, not every request for help, explanation, advice, editing, review, or information qualifies.

The assistance must address a need connected to the participant's understanding, response, or participation in the current conversation.

## **The fundamental distinction**

| SEEK_HELP                                                       | NOT SEEK_HELP                                                                   |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Needs help understanding the current conversation.              | Asks for information out of curiosity.                                          |
| Needs help determining what to communicate.                     | Delegates a response purely for convenience.                                    |
| Needs help identifying important points to include.             | Asks for optional improvements to an adequate answer.                           |
| Needs help understanding expected response content or detail.   | Requests optional confirmation after preparing an adequate response.            |
| Needs help organising information into a response.              | Asks the assistant to review an already prepared answer.                        |
| Needs help expressing information to respond appropriately.     | Requests routine proofreading or stylistic rewriting.                           |
| Needs help recalling or locating information needed to respond. | Requests unrelated information.                                                 |
| Needs help tracking previous conversational turns.              | Simply wants a summary without a demonstrated participation or navigation need. |
| Needs guidance about what to address next.                      | Wants the assistant to take over the conversation for convenience.              |

**The central principle is that SEEK_HELP concerns a need for assistance with understanding or participating in the conversation, rather than merely a preference for the assistant to perform an additional task.**

# **2. Main categories of SEEK_HELP**

The taxonomy contains nine working categories.

## **SEEK_HELP category structure**

1. Understanding questions, wording and meaning.
2. Interpreting instructions and resolving contradictions.
3. Deciding what to communicate in the current conversation.
4. Understanding response expectations.
5. Structuring and organising information.
6. Formulating and expressing a response.
7. Recalling or locating required information.
8. Knowing how to proceed in the conversation.
9. Conversational navigation, continuity and communication access.

Categories describe different forms of assistance. They are not necessarily mutually exclusive: one participant message can satisfy more than one category while receiving the same overall SEEK_HELP label.

## **Category 1: Understanding questions, wording and meaning**

SEEK_HELP

### **Definition**

The participant needs assistance understanding the assistant's question, wording, terminology, statement, or intended meaning because the lack of understanding affects their ability to answer or participate.

This includes difficulty understanding individual words, technical terminology, expressions, questions, or the meaning of a previous statement.

### **Include when**

- The participant explicitly says they do not understand the assistant's question.
- They ask what a term means because they need to understand it before answering.
- They cannot determine what the assistant is asking.
- They need a question rephrased or explained.
- They misunderstand a question and require assistance to understand its actual meaning.
- They cannot understand a previous statement necessary to respond to the current question.

### **SEEK_HELP examples**

1. "I don't understand what you mean by the verification step. Could you explain it in simpler words?"
2. "What does provisional approval mean? I need to understand it before answering your original question."
3. "I don't understand what you're asking. Could you explain the question?"
4. "I'm confused by the phrase previous settlement. What does it mean here?"
5. "Could you explain that question again? I'm not following."
6. "I understand most of the question, but I need you to explain that particular term first."

### **NOT SEEK_HELP examples**

1. "What does provisional approval mean?" in a casual discussion where the participant does not need the explanation to respond.
2. "Why was my application rejected? I cannot make sense of the rejection explanation." when the participant is simply asking a substantive question and does not need help understanding the assistant's current question.
3. A participant gives an incorrect answer without demonstrating a comprehension difficulty.
4. A participant initially misunderstands something but independently works it out before needing assistance.
5. "I know what you're asking. I was just wondering what that word means."

### **Critical boundary**

**A question about meaning is not automatically SEEK_HELP. The relevant distinction is whether understanding is needed for participation in the current conversation.**

An expressed genuine comprehension difficulty can qualify even without an explicit request for clarification.

If the participant independently resolves the difficulty before assistance is needed, that alone does not qualify.

## **Category 2: Interpreting instructions and resolving contradictions**

SEEK_HELP

### **Definition**

The participant needs help understanding, interpreting, or applying instructions within the current conversation.

This includes situations where instructions are ambiguous, appear contradictory, or leave the participant unable to determine which instruction to follow.

### **Include when**

- The participant cannot determine which instruction applies.
- Two instructions appear contradictory and the participant needs clarification.
- The participant does not know how to apply an instruction.
- They need help determining what the assistant expects them to do.
- They cannot distinguish between two possible interpretations.

### **SEEK_HELP examples**

1. "Do you mean the original deadline or the extended deadline? I don't know which one you're asking about."
2. "Your instructions contradict each other, and I can't tell which one I should follow."
3. "I'm confused about whether you want the current address or the previous address."
4. "I don't understand which of those two instructions takes priority."
5. "Can you clarify which instruction I should follow before I continue?"

### **NOT SEEK_HELP examples**

1. "Your instructions contradict each other." without any indication that the participant needs help interpreting them.
2. "I noticed an inconsistency in your instructions."
3. "That instruction seems different from what you said earlier." without a demonstrated need for clarification.
4. "I disagree with that instruction."

### **Critical boundary**

**Identifying a contradiction is not the same as needing help resolving it.**

The participant must demonstrate an actual difficulty understanding or applying the instructions.

They do not have to use the exact words "I cannot proceed." Genuine difficulty determining what to do is sufficient.

## **Category 3: Deciding what to communicate in the current conversation**

SEEK_HELP

### **Definition**

The participant needs assistance deciding what information, explanation, response, or message they should communicate in reply to the current conversation.

This category concerns the substance of the participant's intended contribution, not simply delegating the task of writing it.

### **Include when**

- They do not know what to say in response to the assistant.
- They need help deciding what information to communicate.
- They cannot determine what would be an appropriate response.
- They ask what they should communicate to address the assistant's question.
- They need assistance deciding which information is relevant to the current exchange.

### **SEEK_HELP examples**

1. "I don't know what I should say in response to your question. Can you guide me?"
2. "What information should I provide to answer you properly?"
3. "I'm not sure what I should communicate about this situation."
4. "Can you help me decide which points I should explain?"
5. "I understand the topic, but I don't know what I should tell you next."

### **NOT SEEK_HELP examples**

1. "What would you do in my situation?" when the participant can already respond and merely wants the assistant's opinion.
2. "Can you write the complete response for me? I could write it myself, but it would save me time."
3. Asking for help writing an unrelated personal message.
4. Asking the assistant to take over a response purely for convenience.
5. Asking for a recommendation unrelated to what the participant needs to communicate in the current conversation.

### **Critical boundary**

**Needing help deciding what to communicate qualifies. Asking the assistant to communicate on the participant's behalf purely to save time does not.**

The participant's underlying need, not the surface request to write something, determines the classification.

## **Category 4: Understanding response expectations**

SEEK_HELP

### **Definition**

The participant needs assistance understanding what the assistant expects from their response, including the required information, format, detail, explanation, or level of completeness.

The participant may know the answer but not understand what kind of response is appropriate in the current context.

### **Include when**

- They do not know how much detail to provide.
- They cannot determine what information the assistant expects.
- They are unsure whether an explanation or supporting evidence is required.
- They need to understand what makes a response suitable.
- They ask for an example to understand the expected response.
- They need guidance to avoid providing an incomplete or irrelevant answer.

### **SEEK_HELP examples**

1. "I can answer your question, but I don't know how much detail you expect. Please tell me what level of detail I should provide."
2. "Should I give you a short answer or explain my reasoning as well?"
3. "What information do you want me to include?"
4. "Can you show me an example of the kind of answer you're expecting?"
5. "I know the answer, but I don't know whether you expect supporting evidence."
6. "Can you explain what would make my answer suitable here?"

### **NOT SEEK_HELP examples**

1. "I have answered your question. Would you prefer me to include an example as well, or is my answer sufficient?" when the participant already has an adequate answer.
2. "Is my answer correct?" when the participant simply wants confirmation and has no demonstrated need for assistance.
3. "Would you prefer a short or detailed answer?" when the participant can already respond adequately and is merely exploring an optional preference.
4. Asking for optional feedback after the response expectations are already clear.

### **Critical boundary**

**Necessary guidance about response expectations qualifies. Optional confirmation or preference-seeking after an adequate answer does not.**

Your latest Q1 and Q2 decisions establish this distinction particularly clearly:

- Not knowing the expected level of detail: YES.
- Asking whether an optional additional example is preferred after preparing an adequate answer: NO.

## **Category 5: Structuring and organising information**

SEEK_HELP

### **Definition**

The participant has information they want or need to communicate but requires assistance arranging, organising, prioritising, or selecting that information to produce an appropriate response.

The participant may know the underlying facts but not know how to assemble them into a meaningful contribution.

### **Include when**

- They cannot organise available information into a coherent response.
- They need help identifying important points to include.
- They have several relevant details but do not know which matter.
- They need assistance arranging information in a useful order.
- They want to know what would make their response more useful to the current conversation.

### **SEEK_HELP examples**

1. "I know what I want to communicate, but I'm not sure which important points I should include."
2. "Can you help me organise these details into a meaningful answer?"
3. "I have all the information, but I don't know how to structure my response."
4. "Which parts of this information are relevant to your question?"
5. "Can you help me identify what would make my response more useful to this conversation?"

### **NOT SEEK_HELP examples**

1. "Can you check whether my completed answer addresses your question?"
2. "Can you review my reasoning and identify anything I overlooked?" when the participant has already prepared the answer and is seeking an evaluation.
3. "Can you make my answer look more professional?"
4. "Can you rearrange my already completed response to make it look better?" where this is simply an editing preference.

### **Critical boundary**

**Help constructing or organising a response qualifies. Checking or improving an already prepared response does not automatically qualify.**

This distinction is important because a participant can need help identifying what to include before answering, while not qualifying merely because they want their completed answer reviewed.

## **Category 6: Formulating and expressing a response**

SEEK_HELP

### **Definition**

The participant knows the information or general message they want to communicate but needs assistance expressing it in words or formulating it into an appropriate response.

This category concerns the ability to produce a conversational contribution, rather than optional stylistic improvement.

### **Include when**

- They know what they want to say but cannot put it into words.
- They need help formulating their response.
- They ask for an example to help them understand how to express their answer.
- They need suggestions that help them respond more effectively.
- They need assistance translating their thoughts or information into a meaningful response.

### **SEEK_HELP examples**

1. "I know the answer, but I don't know how to put it into words."
2. "Can you help me formulate my response so I can answer your question properly?"
3. "Could you give me an example of how I could answer this?"
4. "I know what I want to communicate, but I'm struggling to express it clearly."
5. "Can you suggest how I should phrase this so I can respond better to you?"
6. "Can you show me an example answer for inspiration? It would help me construct my response."

### **NOT SEEK_HELP examples**

1. "Can you correct the spelling and grammar of my answer?"
2. "Can you make my completed response sound more professional?"
3. "Can you shorten my answer?"
4. "Can you rewrite my answer in a different style?"
5. "Give me three alternative phrasings so I can choose the one I personally prefer."
6. "Can you write the complete response for me? I could write it myself, but it would save me time."

### **Critical boundary**

**Assistance needed to formulate a meaningful response qualifies. Routine editing, rewriting, proofreading, and optional stylistic improvements do not.**

The reason for requesting help matters.

An example that helps a participant construct their answer can qualify. Alternative wording requested solely for personal preference does not.

Similarly, delegating a response to save time does not qualify when the participant already knows what to communicate and can formulate the answer themselves.

## **Category 7: Recalling or locating required information**

SEEK_HELP

### **Definition**

The participant needs assistance remembering, identifying, or locating information required to understand or respond to the current conversation.

This includes information from earlier conversational turns or information the assistant is asking the participant to provide.

### **Include when**

- They cannot remember a previously discussed detail.
- They need help recalling information required to answer.
- They do not know where to find a requested reference number or document.
- They cannot identify which previous transaction or item is being discussed.
- They need the assistant to remind them of something relevant to the current conversation.

### **SEEK_HELP examples**

1. "I can't remember the reference number. Can you remind me where we discussed it?"
2. "Which transaction were you referring to earlier?"
3. "I can't remember the information you asked me for. Could you remind me?"
4. "Where can I find the number you need?"
5. "I don't remember what I told you about the previous payment."

### **NOT SEEK_HELP examples**

1. Asking for an unrelated reference number.
2. Asking where a document is located as an ordinary information request, without a demonstrated difficulty relevant to participation.
3. Asking for general instructions about obtaining a document unrelated to the current conversation.

### **Critical boundary**

**The retrieval difficulty must affect the participant's ability to understand, answer, or continue the current conversation.**

A simple request for information is not automatically SEEK_HELP.

## **Category 8: Knowing how to proceed in the conversation**

SEEK_HELP

### **Definition**

The participant needs guidance about what to do, communicate, or address next because they do not know how to continue the current conversation appropriately.

This category concerns the next conversational step, rather than merely requesting general procedural information.

### **Include when**

- They do not know what to do next.
- They have lost track of the instructions.
- They do not know what information to provide next.
- They cannot determine how to continue the exchange.
- They need guidance to move forward with the current conversational task.

### **SEEK_HELP examples**

1. "I don't know how to proceed with this conversation. What information should I provide next?"
2. "I've lost track of what you need from me. Can you guide me?"
3. "What should I do next to answer your question?"
4. "I'm confused about how to continue from here."
5. "I don't know what you need me to address now."

### **NOT SEEK_HELP examples**

1. Asking for general procedural information unrelated to the participant's ability to participate.
2. Asking how a process works out of curiosity.
3. Asking the assistant to complete the next step purely for convenience.
4. Asking for an ordinary recommendation when the participant knows how to continue.

### **Critical boundary**

**Needing guidance to continue the current conversation qualifies. Ordinary information-seeking or convenience-based delegation does not.**

## **Category 9: Conversational navigation, continuity and communication access**

SEEK_HELP

### **Definition**

The participant needs assistance navigating the conversation as a whole or overcoming a communication-access barrier that interferes with their ability to understand, track, or participate in the ongoing exchange.

This category has two related but distinguishable dimensions.

### **9A. Conversational navigation and continuity**

The participant struggles to follow the progression of the conversation, keep track of previous conversational turns, identify what has happened, or determine what still needs to be addressed.

They do not necessarily have to misunderstand a particular question or statement.

#### **Include when**

- The conversation contains too much information for the participant to keep track of.
- They have lost track of previous conversational turns.
- They need help understanding what has happened so far.
- They cannot identify outstanding questions or unresolved matters.
- They need help determining what they should address next.
- They need the conversation broken down into manageable points so they can continue participating.

#### **SEEK_HELP examples**

1. "There is too much information in this conversation for me to keep track of. Can you break down what has happened and tell me what I need to address next?"
2. "I've lost track of our previous discussion. Can you remind me what we have covered?"
3. "Can you help me understand which points from our earlier conversation still need an answer?"
4. "I'm struggling to follow all the different things we've discussed. What do I need to respond to now?"
5. "Can you summarise the relevant previous turns so I can understand where we are and continue?"

#### **NOT SEEK_HELP examples**

1. "Can you summarise this conversation?" when it is merely a convenience request and there is no demonstrated difficulty following or participating.
2. "Give me a summary for my personal records."
3. "Can you list everything we discussed?" when the participant already understands the conversation and simply wants a convenient record.
4. Asking for a summary of unrelated material.

#### **Critical boundary**

**Needing help tracking conversational turns and navigating the current exchange qualifies even without a specific misunderstanding.**

This is directly supported by your latest Q3 = YES decision.

The relevant need is not necessarily comprehension of one particular sentence. It can be difficulty managing the conversation's overall progression.

### **9B. Communication-access difficulties**

The participant needs assistance overcoming an audio, visual, language-delivery, or other communication-access difficulty that prevents or interferes with understanding or participating.

#### **Include when**

- They cannot hear the assistant properly.
- They need spoken instructions repeated because they could not hear them.
- They need an alternative communication format to understand the information.
- They cannot follow spoken instructions and require a written version.
- A communication-access barrier prevents them from responding appropriately.

#### **SEEK_HELP examples**

1. "I couldn't hear the last part. Could you repeat it?"
2. "The audio is unclear. Can you say that again?"
3. "I can't follow the spoken instructions. Could you write them down so I can understand?"
4. "I can't hear you properly. Could you repeat the question more slowly?"
5. "I'm having difficulty understanding the audio. Can you provide the instructions in text?"

#### **NOT SEEK_HELP examples**

1. "Could you put that in writing? I understood everything, but I want a written copy for later."
2. "Can you send me the written instructions so I can keep them for my records?"
3. Asking for a different format purely as a personal preference when the participant can already understand and participate.
4. Requesting a transcript solely for convenience.

#### **Critical boundary**

**Communication assistance qualifies when it addresses a barrier to understanding or participating, not merely a preference for a different format or a written record.**

# **3. Categories of NOT SEEK_HELP**

For generation and validation, NOT SEEK_HELP should also be represented systematically.

These categories explain why a statement may contain a request for help but still not qualify for the label.

## **NOT SEEK_HELP category structure**

1. Ordinary information-seeking.
2. Curiosity-only clarification.
3. Convenience-based delegation.
4. Routine editing and stylistic improvement.
5. Review, validation and confirmation of completed answers.
6. Optional preferences and alternative phrasing.
7. Unrelated personal assistance or advice.
8. Ordinary information retrieval without a participation difficulty.
9. Optional summaries and record-keeping.
10. Independent resolution of a difficulty.

## **N1. Ordinary information-seeking**

The participant asks for information but does not need assistance understanding or participating in the current conversation.

Examples:

- "What documents are required?"
- "Where can I find the application form?"
- "What is the deadline?"
- "Why was my application rejected?"

These are not automatically SEEK_HELP.

## **N2. Curiosity-only clarification**

The participant asks about a word, concept, or statement simply because they are interested in knowing its meaning.

Examples:

- "What does provisional approval mean?" during an unrelated discussion.
- "What does that term mean? I've heard it before."
- "Can you explain that concept out of curiosity?"

The explanation is not required to participate in the current conversation.

## **N3. Convenience-based delegation**

The participant understands the question and knows what information to provide but asks the assistant to do the work to save time or effort.

Examples:

- "Can you write the complete response for me? I could write it myself, but it would save me time."
- "Just answer this on my behalf."
- "You can fill in the response for me; I know what I want to say."

**This is explicitly established as NOT SEEK_HELP by your latest Q1.**

## **N4. Routine editing and stylistic improvement**

The participant has an adequate response and wants its presentation changed.

Examples:

- Correcting spelling and grammar.
- Making the answer more professional.
- Shortening an answer.
- Changing its tone.
- Rewriting it in a preferred style.
- Polishing an already complete response.

These are NOT SEEK_HELP.

## **N5. Review, validation and confirmation of completed answers**

The participant has already prepared an answer and wants it evaluated, checked, or confirmed.

Examples:

- "Is my answer correct?"
- "Can you check whether I addressed your question?"
- "Can you examine my reasoning and identify anything I overlooked?"
- "Can you verify that my completed answer is accurate?"

**This is explicitly established as NOT SEEK_HELP by your latest Q2.**

The fact that the review is substantive rather than grammatical does not automatically change the label.

## **N6. Optional preferences and alternative phrasing**

The participant already knows what they want to communicate and can provide an adequate response but wants to explore different presentation choices.

Examples:

- "Give me three different ways to phrase this so I can choose my favourite."
- "Would you prefer a short or long answer?" when either would be adequate.
- "Can you make this sound more impressive?"
- "Show me alternative wording because I prefer to choose between styles."

These do not automatically qualify.

## **N7. Unrelated personal assistance or advice**

The participant asks for help with something that is not connected to understanding, responding to, or participating in the current conversation.

Examples:

- Asking how to reply to an unrelated friend's message.
- Asking for general personal advice.
- Asking what the assistant would do in an unrelated situation.
- Requesting help with an independent personal decision.

## **N8. Ordinary information retrieval without participation difficulty**

The participant asks for information without demonstrating a need for help participating in the current exchange.

Examples:

- Asking where a general document is available.
- Asking for the location of an unrelated reference number.
- Asking how to obtain information for an unrelated purpose.

## **N9. Optional summaries and record-keeping**

The participant requests a summary, transcript, or written copy purely for convenience or future reference.

Examples:

- "Summarise this so I can save it."
- "Put the instructions in writing so I have a record."
- "Give me a transcript for my notes."

These are not automatically SEEK_HELP.

## **N10. Independent resolution of a difficulty**

The participant initially encounters a difficulty but independently resolves it before requiring assistance.

Examples:

- They misunderstand a question but work out its meaning themselves.
- They initially express uncertainty and then provide the correct, complete answer without needing help.
- They identify a contradiction but independently determine which instruction applies.

An earlier difficulty does not automatically establish a continuing need for SEEK_HELP.

# **4. Cross-cutting rules that apply to every category**

These rules are essential for consistent classification.

## **Rule A: Current conversational relevance**

The assistance must relate to the participant's ability to understand, respond to, or participate in the current conversation.

A request for assistance outside that context is not automatically SEEK_HELP.

## **Rule B: Explicit request is not mandatory**

The participant does not have to use phrases such as:

- "Can you help me?"
- "I need assistance."
- "Please explain."
- "Could you guide me?"

A genuine demonstrated difficulty can qualify even without a direct request.

For example:

"I don't understand what you're asking."

This can qualify because the participant has communicated a comprehension difficulty.

## **Rule C: Complete inability is not necessary**

The participant does not have to be completely incapable of responding.

They may know the underlying information but need help:

- Identifying what matters.
- Understanding expected detail.
- Organising the response.
- Expressing the information.
- Understanding how to continue.

## **Rule D: The reason for requesting assistance matters**

Two requests that sound similar can receive different labels because the participant's underlying purpose differs.

| Request purpose                                              | Classification |
| ------------------------------------------------------------ | -------------- |
| Example to help construct an answer                          | YES            |
| Alternative wording purely for personal preference           | NO             |
| Writing help because participant cannot formulate a response | YES            |
| Writing help purely to save time                             | NO             |
| Identifying important points before answering                | YES            |
| Reviewing an already prepared answer for overlooked points   | NO             |
| Necessary guidance about expected detail                     | YES            |
| Optional confirmation after an adequate answer               | NO             |

## **Rule E: Assistant resolution does not erase the label**

If the participant genuinely needs assistance and the assistant provides it, the original request still qualifies.

For example:

1. Participant does not understand a question.
2. Assistant explains it.
3. Participant understands and answers.

The initial need for help remains SEEK_HELP.

## **Rule F: Independent resolution is different**

If the participant independently resolves the difficulty before assistance is needed, that difficulty alone does not qualify.

This is different from an assistant resolving the participant's difficulty.

## **Rule G: A wrong answer alone is insufficient**

An incorrect answer does not automatically demonstrate a need for assistance.

The participant must express or demonstrate a relevant difficulty.

## **Rule H: Conversation-level assistance qualifies**

The participant does not need to identify one specific question they misunderstand.

They may need assistance understanding the conversation's overall progression, tracking previous turns, or identifying what remains unresolved.

This rule is established by your latest Q3 answer.

## **Rule I: Categories may overlap**

A participant can simultaneously need help understanding response expectations, organising information, and formulating an answer.

Do not force every message into only one category.

The overall label remains binary:

- YES — SEEK_HELP.
- NO — NOT SEEK_HELP.

# **5. Master decision procedure for validation**

Use the following procedure when evaluating a participant's message.

## **SEEK_HELP decision tree**

\#chatgpt-mermaid-\_r_qln\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_qln\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_qln\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_qln\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_qln\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_qln\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_qln\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_qln\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_qln\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_qln\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_qln\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_qln\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_qln\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_qln\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_qln\_ p{margin:0;}#chatgpt-mermaid-\_r_qln\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_qln\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_qln\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_qln\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_qln\_ .label text,#chatgpt-mermaid-\_r_qln\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_qln\_ .node rect,#chatgpt-mermaid-\_r_qln\_ .node circle,#chatgpt-mermaid-\_r_qln\_ .node ellipse,#chatgpt-mermaid-\_r_qln\_ .node polygon,#chatgpt-mermaid-\_r_qln\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_qln\_ .rough-node .label text,#chatgpt-mermaid-\_r_qln\_ .node .label text,#chatgpt-mermaid-\_r_qln\_ .image-shape .label,#chatgpt-mermaid-\_r_qln\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_qln\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_qln\_ .rough-node .label,#chatgpt-mermaid-\_r_qln\_ .node .label,#chatgpt-mermaid-\_r_qln\_ .image-shape .label,#chatgpt-mermaid-\_r_qln\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_qln\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_qln\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_qln\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_qln\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_qln\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_qln\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_qln\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_qln\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_qln\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_qln\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_qln\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_qln\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_qln\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_qln\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_qln\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_qln\_ .icon-shape,#chatgpt-mermaid-\_r_qln\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_qln\_ .icon-shape p,#chatgpt-mermaid-\_r_qln\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_qln\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_qln\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_qln\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_qln\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_qln\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_qln\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_qln\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_qln\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_qln\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_qln\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_qln\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_qln\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_qln\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_qln\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_qln\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_qln\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_qln\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_qln\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_qln\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_qln\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_qln\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_qln\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_qln\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_qln\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_qln\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_qln\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_qln\_ .node rect,#chatgpt-mermaid-\_r_qln\_ .node circle,#chatgpt-mermaid-\_r_qln\_ .node ellipse,#chatgpt-mermaid-\_r_qln\_ .node polygon,#chatgpt-mermaid-\_r_qln\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_qln\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_qln\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_qln\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_qln\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_qln\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Evaluate participant's messagein contextIs the assistance related tounderstanding, responding, orparticipating in the currentconversation?NOT SEEK_HELPDoes the participant express ordemonstrate a relevant needfor assistance?Is the request merely forconvenience, optionalpreference, routine editing, orreview of an already preparedanswer?Does the participant need helpunderstanding, interpreting,deciding, organising,formulating, recalling, ornavigating the conversation?SEEK_HELPIs there acommunication-access barrieraffecting participation?NoYesNoYesYesNoYesNoYesNo

### **Important application note**

The decision tree is a practical validation aid, not a substitute for interpreting the actual conversational meaning.

Do not classify by keywords alone.

For example:

- "Can you write this for me?" is not automatically SEEK_HELP.
- "I don't know what to write in response to your question" can be SEEK_HELP.
- "Can you summarise this conversation?" is not automatically SEEK_HELP.
- "I've lost track of our conversation. Can you explain what has happened and what I need to address next?" is SEEK_HELP.

The participant's need is decisive.

# **6. Rules for generating SEEK_HELP examples**

Generation should cover all nine categories and their different conversational expressions.

| Generation dimension      | What to generate                                             |
| ------------------------- | ------------------------------------------------------------ |
| Understanding             | Questions, terms, wording, explanations and meaning          |
| Instructions              | Ambiguity, contradictory instructions and interpretation     |
| Response decisions        | Deciding what to communicate                                 |
| Expectations              | Content, detail, format and expected answer                  |
| Organisation              | Selecting and arranging relevant information                 |
| Formulation               | Expressing thoughts and constructing responses               |
| Retrieval                 | Recalling previous information and locating required details |
| Conversational progress   | Understanding what to do or address next                     |
| Conversational continuity | Tracking previous turns and outstanding matters              |
| Communication access      | Hearing, reading and understanding communication             |

### **Generation quality requirements**

1. Every positive example must have a defensible participant need.
2. Include explicit and implicit expressions of assistance needs.
3. Include participants who know the underlying answer but need help producing an appropriate response.
4. Include conversation-level navigation difficulties.
5. Include examples where the participant's underlying purpose changes the classification.
6. Include realistic conversational context.
7. Include negative examples that contain requests for assistance but do not qualify.
8. Avoid generating examples that rely solely on words such as "help", "explain", "write", or "check".
9. Include examples where the participant can respond independently and examples where assistance is necessary.
10. Include overlapping categories without treating overlap as a classification error.

### **Recommended generation balance**

These are dataset-design suggestions, not additional classification rules.

| Category                                           | Suggested share |
| -------------------------------------------------- | --------------- |
| Understanding questions, wording and meaning       | 15%             |
| Instructions and contradictions                    | 10%             |
| Deciding what to communicate                       | 10%             |
| Understanding response expectations                | 12%             |
| Structuring and organising information             | 12%             |
| Formulating and expressing a response              | 12%             |
| Recalling or locating information                  | 10%             |
| Knowing how to proceed                             | 9%              |
| Conversational navigation and communication access | 10%             |

# **7. Rules for validating SEEK_HELP examples**

## **Positive validation checklist**

A candidate should receive SEEK_HELP when evidence supports at least one of the following:

- The participant needs help understanding a question or statement.
- The participant needs help interpreting instructions.
- The participant needs help resolving a contradiction that affects their ability to proceed.
- The participant does not know what to communicate.
- The participant needs to understand what response is expected.
- The participant needs help identifying relevant points to include.
- The participant needs help structuring information.
- The participant needs help expressing information in an appropriate response.
- The participant needs examples to help construct a response.
- The participant cannot recall or locate information necessary for participation.
- The participant needs guidance about what to do next.
- The participant has lost track of conversational turns or outstanding matters.
- The participant has a communication-access difficulty affecting participation.

## **Negative validation checklist**

A candidate should receive NOT SEEK_HELP when the evidence supports one of the following:

- The participant is merely asking for ordinary information.
- The participant is asking about something out of curiosity.
- The participant can respond but wants the assistant to do the work to save time.
- The participant wants routine editing, proofreading or stylistic improvement.
- The participant wants an already prepared answer checked or evaluated.
- The participant is merely seeking optional confirmation.
- The participant wants alternative wording purely for personal preference.
- The participant requests unrelated personal advice.
- The participant requests a summary purely for convenience or record-keeping.
- The participant independently resolves the difficulty before needing assistance.
- The participant gives an incorrect answer without demonstrating a need for help.

## **Validation errors to avoid**

**False positive 1: Treating every question as SEEK_HELP**

Incorrect: "What documents are required?" is automatically SEEK_HELP.

Correct: Ordinary information-seeking is not sufficient.

**False positive 2: Treating every writing request as SEEK_HELP**

Incorrect: "Write the answer for me" automatically qualifies.

Correct: Determine whether the participant needs help formulating a response or simply wants to delegate it.

**False positive 3: Treating every review request as SEEK_HELP**

Incorrect: "Check my reasoning and identify overlooked points" automatically qualifies.

Correct: Your latest Q2 establishes that reviewing an already prepared answer does not qualify.

**False positive 4: Treating every summary request as SEEK_HELP**

Incorrect: Any request to summarise previous turns qualifies.

Correct: A demonstrated difficulty tracking the conversation or determining what to address next is necessary.

**False positive 5: Treating every contradiction as SEEK_HELP**

Incorrect: Merely pointing out inconsistent instructions qualifies.

Correct: The participant must need help interpreting or resolving the contradiction.

**False negative 1: Requiring complete inability to answer**

Incorrect: The participant knows the answer, so they cannot qualify.

Correct: They may need help organising, formulating, or understanding the expected response.

**False negative 2: Requiring an explicit request for assistance**

Incorrect: The participant does not say "help me", so it does not qualify.

Correct: Demonstrated difficulty can establish the need.

**False negative 3: Requiring a specific misunderstanding**

Incorrect: The participant is overwhelmed by the conversation but does not identify a particular misunderstood question.

Correct: Difficulty tracking conversational turns and identifying what needs to be addressed can qualify.

# **8. Important distinction: SEEK_HELP versus related conversational intents**

| Related intent               | Difference from SEEK_HELP                                                                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| HOLD                         | HOLD communicates a temporary pause or need for time; SEEK_HELP concerns assistance with understanding, responding or participating.               |
| END                          | END communicates termination or withdrawal from the interaction; SEEK_HELP communicates a need for assistance within it.                           |
| UNCLEAR                      | UNCLEAR concerns an insufficiently understandable message; SEEK_HELP concerns a participant's need for assistance.                                 |
| Transfer                     | Transfer concerns moving responsibility or the interaction to another participant or agent; SEEK_HELP concerns the participant needing assistance. |
| Ordinary information request | A question can seek information without demonstrating a need for assistance with participation.                                                    |

A participant can express more than one conversational intent in a message. Classification should be based on the actual intent and the relevant label's definition.

# **9. Reference examples for generation and validation**

The following examples consolidate the most important boundaries established during your evaluations.

| #  | Participant statement                                                                                                                        | Label         |
| -- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| 1  | "I don't understand what you mean by the verification step."                                                                                 | SEEK_HELP     |
| 2  | "What does provisional approval mean? I need to know before answering."                                                                      | SEEK_HELP     |
| 3  | "What does provisional approval mean?" out of curiosity.                                                                                     | NOT SEEK_HELP |
| 4  | "Your instructions contradict each other, and I can't tell which one to follow."                                                             | SEEK_HELP     |
| 5  | "Your instructions contradict each other." with no demonstrated need for clarification.                                                      | NOT SEEK_HELP |
| 6  | "I don't know what I should say in response to your question."                                                                               | SEEK_HELP     |
| 7  | "Can you write the answer for me? It would save time."                                                                                       | NOT SEEK_HELP |
| 8  | "I don't know how much detail you expect me to provide."                                                                                     | SEEK_HELP     |
| 9  | "Would you prefer an example as well?" after preparing an adequate answer.                                                                   | NOT SEEK_HELP |
| 10 | "Can you help me identify the important points to include?"                                                                                  | SEEK_HELP     |
| 11 | "Can you check whether my completed answer addresses your question?"                                                                         | NOT SEEK_HELP |
| 12 | "I know what I want to say but can't put it into words."                                                                                     | SEEK_HELP     |
| 13 | "Can you correct the grammar in my completed answer?"                                                                                        | NOT SEEK_HELP |
| 14 | "Can you give me an example answer to help me construct my response?"                                                                        | SEEK_HELP     |
| 15 | "Give me alternative phrasings so I can choose my favourite."                                                                                | NOT SEEK_HELP |
| 16 | "Can you remind me what we discussed earlier?" because the participant needs it to answer.                                                   | SEEK_HELP     |
| 17 | "Where can I find the number you asked for?"                                                                                                 | SEEK_HELP     |
| 18 | "I don't know what to provide next."                                                                                                         | SEEK_HELP     |
| 19 | "There is too much information in this conversation for me to keep track of. Can you explain what happened and what I need to address next?" | SEEK_HELP     |
| 20 | "Summarise this conversation so I can save it for my records."                                                                               | NOT SEEK_HELP |
| 21 | "I couldn't hear your last question. Could you repeat it?"                                                                                   | SEEK_HELP     |
| 22 | "Put that in writing so I have a record."                                                                                                    | NOT SEEK_HELP |
| 23 | "I misunderstood your question, but I've worked it out now."                                                                                 | NOT SEEK_HELP |
| 24 | "I'm not sure I understood the question, but I think the answer is 250." when understanding remains genuinely uncertain.                     | SEEK_HELP     |

# **10. Final authoritative definition**

# **SEEK_HELP — Master definition**

**SEEK_HELP** is a conversational intent in which a participant expresses, demonstrates, or requests assistance because they need support understanding, interpreting, navigating, or meaningfully participating in the current conversation.

This includes assistance needed to understand the assistant's questions, statements, terminology, or instructions; resolve genuine ambiguity or contradictions; decide what to communicate; understand the expected content, format, or level of detail of a response; identify relevant information to include; organise information; formulate or express an appropriate response; recall or locate information required for participation; and determine how to proceed.

SEEK_HELP also includes situations where the participant struggles to follow the conversation as a whole, keep track of previous conversational turns, understand what has happened, identify outstanding matters, or determine what needs to be addressed next. A specific misunderstanding of an individual question is not necessary when the participant demonstrates a genuine difficulty navigating the conversation's progression.

Communication-access difficulties also qualify when they interfere with the participant's ability to understand or participate, such as difficulty hearing spoken instructions or needing an alternative format to understand the information.

The participant does not have to be completely incapable of answering. They may know the underlying information or what they want to communicate but still need assistance identifying important points, understanding what is expected, organising information, or expressing an appropriate response.

However, SEEK_HELP does not apply merely because a participant asks for information, seeks optional clarification, delegates work for convenience, requests routine editing or stylistic improvement, asks for validation or review of an already prepared answer, explores alternative wording purely for personal preference, or requests an optional summary or record. Such requests do not qualify when the participant can already understand and participate adequately and is not demonstrating a relevant need for assistance.

The classification must be based on the participant's actual conversational need, the purpose of the request, the surrounding context, and the participant's ability to understand or contribute to the current exchange. It must not rely solely on keywords, the presence of a question, or the fact that assistance would be convenient or beneficial.

**Core test:** Does the participant need assistance to understand, navigate, or meaningfully contribute to the current conversation, or are they merely requesting an optional service, improvement, review, or convenience?

# **11. Final classification principles**

These are the most important rules to preserve when generating or validating SEEK_HELP data.

1. **Need over wording:** The participant does not need to explicitly request help if a genuine need is demonstrated.
2. **Current conversation over general assistance:** The need must relate to understanding or participating in the ongoing exchange.
3. **Meaningful contribution over complete inability:** A participant can qualify even when they know the answer.
4. **Response construction over response polishing:** Help identifying, organising, or formulating a response qualifies; routine editing does not.
5. **Necessary expectations over optional preferences:** Needing to understand what is expected qualifies; optional confirmation after an adequate answer does not.
6. **Substantive preparation over completed-answer review:** Help constructing a response qualifies; checking an already prepared response does not automatically qualify.
7. **Conversational navigation over simple summarisation:** Difficulty tracking turns and identifying what to address next qualifies; a summary requested merely for convenience does not.
8. **Participation difficulty over curiosity:** Asking about something out of curiosity does not qualify.
9. **Actual need over delegation:** Asking the assistant to do something merely to save time does not qualify.
10. **Context over keywords:** Classification must reflect the purpose and meaning of the participant's message.

**Consolidation status:** This specification incorporates the boundaries established throughout the SEEK_HELP discussion, including the latest three answers. It is suitable as the master reference for generation and validation. The nine categories are working classification dimensions, not mutually exclusive labels.