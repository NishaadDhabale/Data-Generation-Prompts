# **END — Complete label definition, taxonomy and annotation guidelines**

Approved categories incorporated

This document establishes the detailed definition of the `END` label, its purpose, category structure, inclusion and exclusion criteria, context interpretation rules, and instructions for generating and validating training data.

It is intended to serve as a reference for both:

1. **Training-data generation:** Creating realistic conversational examples that correctly represent END.
2. **Training-data validation:** Checking whether an existing conversation turn has been assigned the correct label.

Your approved additions have been incorporated. I have also retained the previously established categories and distinctions.

# **1. What is a label?**

A label is a classification assigned to a particular conversational turn based on what that turn communicates and what the user intends within the conversation.

In this dataset, a label does not classify individual words, sentences, emotions, or topics in isolation. It classifies the conversational intention represented by the current turn, interpreted using its preceding context.

For example:

- "Goodbye" may communicate termination.
- "That's enough" may communicate that the user wants an explanation to stop.
- "I'm done with the payment issue" may communicate that one topic is finished.
- "I'm done with this conversation" communicates that the overall interaction is ending.

Although these statements contain similar expressions, they do not necessarily represent the same conversational intention.

**The label must therefore represent the meaning of the user's current conversational action, not merely the words used to express it.**

## **What exactly does END classify?**

`END` classifies a user's communication when the user expresses, indicates, proposes, considers, requests, instructs, or authorizes the termination of the overall current conversation or interaction.

The termination can be:

- Immediate or intended for a later point in the current interaction.
- Explicit or implicit.
- Conditional or unconditional.
- Based on completion or dissatisfaction.
- Based on a personal decision or external circumstances.
- Expressed through a direct instruction or indirect statement.
- Accompanied by an intention to return later.
- Accompanied by an intention to open another conversation.

The essential characteristic is that the user's communication establishes an intention or authorization for the **current overall interaction to conclude**, rather than merely stopping one part of it.

## **What does END not classify?**

`END` does not classify a user turn merely because:

- The user has finished asking a particular question.
- The user has received the requested information.
- A task has been completed.
- The user wants an explanation to stop.
- The user wants to discontinue one topic.
- The user is dissatisfied with an answer.
- The user wants to pause temporarily.
- The user says "thanks", "okay", or "that's all" without sufficient contextual evidence of termination.
- The user is discussing ending something unrelated to the conversation.
- The user is considering an action but has not communicated an intention to terminate the current interaction.

The distinction between ending a part of a conversation and ending the entire interaction is fundamental.

# **2. The official input structure**

Your model receives conversational records in the following structure:

```json
{
  "conversation_id": "conversations_H7mQ2vLp",
  "turn_id": "turn_B4xN9cRa",
  "timestamp": "6:18",
  "context": "Mary Johnson: The replacement certificate still has the wrong registration date. Raghav: I have corrected the date in the form twice already. Could you check the original submission? Mary Johnson: The record currently displays the date entered in the latest request. Raghav: That date is not what I submitted. The original certificate shows 14 March. Mary Johnson: I understand. Please send the corrected date again. Raghav: I have given you 14 March in each of my last two messages. Mary Johnson: I can see the date in the conversation, but the record remains unchanged.Raghav: So we're back to asking for the same date rather than correcting it.",
  "current_utterence": "Mary Johnson: The system is still showing the existing entry, and I don't have a new update to give you. Raghav: This is the fifth time I've brought up the incorrect registration date. I need a different support route to get the record corrected; repeating the date here isn't moving it forward.",
  "label": "TRANSFER"
}
```

The example is illustrative of your dataset structure. The actual task here is to classify `END`.

There are three essential conversational components.

## **A. Context**

The `context` field contains the preceding conversation.

It provides information needed to interpret the current utterance.

The context may establish:

- What the user and assistant were discussing.
- Whether the assistant has completed the request.
- Whether the user has another question.
- Whether the assistant asked whether the conversation should end.
- Whether the user previously announced an intention to leave.
- Whether the user is waiting for an answer.
- Whether the user has already indicated that a question is their final question.
- Whether the user is stopping a topic or the entire interaction.

Context is essential because identical current utterances can have different classifications.

## **B. Current utterance**

The `current_utterence` field contains the latest conversational turn being classified.

This is the primary object of classification.

The model must identify what the current utterance communicates, using the preceding context to resolve its meaning.

The model must not classify the conversation merely from something that happened several turns earlier if the current utterance clearly changes the user's intention.

For example:

Context: The user says, "I think I should leave."

Current utterance: "Actually, I have another question. Let's continue."

The current utterance indicates continuation, so the earlier intention to leave should not automatically determine the current label.

## **C. Label**

The `label` field contains the expected classification.

For this taxonomy, the relevant output values are:

- `END`
- `NOTEND`

There is no separate `DEPENDS` label.

When a case depends on context, the model must use that context to determine whether the correct classification is END or NOTEND.

# **3. Master definition of END**

**END is a conversational-intention label assigned when the current utterance, interpreted in the context of the preceding conversation, communicates that the user intends, proposes, conditionally considers, requests, instructs, or authorizes the termination of the overall current conversation or interaction.**

This includes explicit and implicit termination, departure, withdrawal from participation, cancellation of the interaction, refusal of further communication, conclusive closure, and termination after a specified action.

The user may intend to return later, continue the same subject in a new chat, or receive a final piece of information before leaving. These possibilities do not automatically prevent END.

However, stopping an individual topic, task, explanation, or activity does not constitute END unless the user's communication also establishes termination of the overall current interaction.

**Context determines the scope of termination. The current utterance determines the user's latest communicated intention.**

# **4. END — Complete category structure**

The following are the 23 working categories, incorporating your previously established categories and the eight additional categories you approved.

These categories describe different forms, motivations, or expressions of termination. They are not necessarily mutually exclusive: a single conversational turn can belong to several categories.

## **Category 1. Explicit intention to terminate the conversation**

**Definition**

The user directly expresses a desire or decision to end the overall current conversation.

The user clearly communicates that they no longer want to participate in the ongoing interaction.

The expression may be polite, neutral, frustrated, or firm. The emotional tone does not determine the label.

**Examples**

- "I want to end this conversation."
- "I'm finished with this chat."
- "I don't want to continue this conversation."
- "We can finish here."
- "I'm done talking to you."
- "I don't wish to continue this interaction."

**Include when**

- The user explicitly identifies the conversation or interaction as something they want to end.
- The user communicates a definite decision to stop participating.
- The user expresses an intention to terminate despite the issue remaining unresolved.

**Do not include when**

- The user is referring only to a particular topic.
- The user is stopping a task but wants to continue discussing something else.
- The user expresses uncertainty without proposing or considering termination.

**Important distinction**

"I'm done with the payment issue" does not necessarily mean END.

"I'm done with this conversation" communicates termination of the overall interaction.

## **Category 2. Implicit termination through departure**

**Definition**

The user communicates that they are leaving or withdrawing from the present interaction without necessarily using explicit words such as "end" or "close".

The intended termination is conveyed through a statement about departure or non-participation.

**Examples**

- "I'm leaving now."
- "I have to go."
- "I'm going offline."
- "I'll be back another day."
- "I won't be responding anymore."
- "I'm signing off."

**Include when**

- The user communicates that they are leaving the current interaction.
- The user indicates that their participation is ending.
- The context establishes that the departure means the current conversation is concluding.

**Do not include when**

- The user is simply going somewhere physically but intends to continue the conversation.
- The user is taking a short break and explicitly intends to resume the current interaction.
- The user is mentioning departure in an unrelated context.

## **Category 3. Direct instruction to terminate**

**Definition**

The user directly instructs the assistant to terminate or close the current conversation.

This category involves an explicit directive rather than merely expressing a personal intention.

**Examples**

- "Close this chat."
- "End this conversation."
- "Please terminate this interaction."
- "Don't send any more messages."
- "Close the session now."
- "Stop this conversation permanently."

**Include when**

- The instruction concerns the overall current interaction.
- The user explicitly requests that the conversation be closed.
- The user directs the assistant not to continue communicating.

**Do not include when**

- The user instructs the assistant to stop a particular explanation.
- The user asks the assistant to stop working on one task.
- The user says not to answer a particular question but continues the conversation.

## **Category 4. Authorization or permission to terminate**

**Definition**

The user authorizes or permits the assistant to conclude the current interaction.

The user does not have to express a personal desire to leave. Permission to end the overall conversation is sufficient.

**Examples**

- "You can end the chat now."
- "You can finish whenever you're ready."
- "Feel free to close this conversation."
- "There's no need to continue this interaction."
- "You may close the session."

**Include when**

- The user gives permission to terminate the overall interaction.
- The context establishes that the permission concerns conversation closure.
- The user authorizes the assistant to stop participating in the current exchange.

**Do not include when**

- The user gives permission to stop only an explanation.
- The user permits the assistant to stop a particular activity.
- The intended scope of "stop" is a specific task rather than the overall interaction.

## **Category 5. Conditional intention to terminate**

**Definition**

The user expresses an intention or possibility of ending the conversation depending on whether a particular condition is met.

The user may still be engaging with the assistant, requesting another answer, or giving the assistant an opportunity to resolve an issue.

**Examples**

- "If you cannot help me, I'll leave."
- "Maybe I'll leave if this keeps happening."
- "Unless this is resolved, I don't want to continue."
- "I'm done with this conversation unless you can fix the problem."
- "If you cannot give me an answer, I will end this conversation."

**Include when**

- The user communicates a conditional possibility of ending the overall interaction.
- The condition concerns whether the user will continue participating.
- The user makes departure or termination a possible outcome.

**Do not include when**

- The user describes an unrelated hypothetical ending.
- The condition concerns only completing a task.
- The user clearly retracts the intention and establishes that they are continuing.

A conditional statement can qualify as END even when the condition has not yet occurred.

## **Category 6. Tentative or possible termination**

**Definition**

The user suggests, considers, or expresses a possibility of ending the overall conversation without making an unconditional declaration.

**Examples**

- "Maybe we should stop talking."
- "I might end this conversation."
- "I think I should leave."
- "Perhaps we should finish here."
- "I may stop this interaction."

**Include when**

- The user genuinely communicates a possible intention to terminate.
- The possibility concerns the overall current interaction.
- The user proposes ending or considers leaving as an actual conversational outcome.

**Do not include when**

- The user merely says they are unsure whether they want to continue.
- The user mentions a hypothetical possibility unrelated to their current intention.
- The user immediately rejects the possibility and explicitly continues.

**Important distinction**

"I might leave" can be END.

"I don't know whether I want to continue or stop" is NOTEND when it expresses uncertainty without a clear proposal or communicated possibility of termination under your established classification rules.

## **Category 7. Termination despite an unresolved issue**

**Definition**

The user communicates an intention to end the conversation even though the matter that originally brought them to the conversation remains unresolved.

The user's desire to terminate takes precedence over whether the original task has been completed.

**Examples**

- "My problem is still unresolved, but I don't want to continue."
- "I haven't received the answer I wanted. I'm leaving."
- "This is going nowhere. I'm done talking."
- "I don't want to continue even if the issue remains unresolved."

**Include when**

- The user acknowledges that the issue remains unresolved.
- The user nevertheless communicates an intention to end the overall interaction.
- The user chooses departure instead of continuing to seek assistance.

**Do not include when**

- The user is frustrated but still wants the issue resolved.
- The user requests another approach.
- The user asks to speak to another person while continuing the interaction.

## **Category 8. Temporary departure with termination of the current interaction**

**Definition**

The user communicates that they are leaving the current interaction because of a temporary circumstance, interruption, or competing commitment.

They may intend to resume later, but the present interaction is being terminated.

**Examples**

- "I have to take another call. We can continue after that."
- "I'll come back tomorrow."
- "I'm leaving this chat now."
- "We can continue later, but I'm leaving this chat."
- "I need to go now. We'll talk another time."

**Include when**

- The user communicates that they are leaving the present interaction.
- The user indicates that continuation will happen at a later point.
- The current interaction is being brought to a close despite a possible future return.

**Do not include when**

- The user explicitly asks to pause the current interaction and keep it open for immediate continuation.
- The user only asks the assistant to wait while they retrieve information.
- The user says they are temporarily unavailable but continues the current interaction.

Your previous classification of "I have to take another call. We can continue after that" as END is retained.

## **Category 9. Termination with future continuation planned**

**Definition**

The user communicates that the current interaction should end, while indicating that they may return to the same discussion or task later.

**Examples**

- "Let's finish this for today. I'll continue tomorrow."
- "I'll message you again when I'm ready."
- "I'm done for today."
- "We can discuss this another time."
- "I'll return to this discussion later."

**Include when**

- The user intends to stop the present interaction.
- The user identifies a possible future continuation.
- The future continuation does not mean that the present interaction is being kept active.

**Do not include when**

- The user explicitly wants to continue the current interaction after a short pause.
- The user is simply postponing one task while continuing another part of the conversation.

## **Category 10. Termination of the current chat with a new chat planned**

**Definition**

The user communicates an intention to close the current chat and start a separate chat later.

The subject of discussion may remain unchanged.

**Examples**

- "I'll open a new chat for my next question."
- "Let's close this chat and continue in a new one."
- "I want to stop this conversation and start a separate conversation later."
- "I'll create another conversation to discuss the same issue."

**Include when**

- The current conversation is being closed.
- The user explicitly intends to use a separate conversation later.
- The same topic may continue, but the current interaction is ending.

**Do not include when**

- The user is only considering opening another chat without communicating that the current one should end.
- The user is continuing the current conversation while discussing a new chat as an unrelated possibility.

## **Category 11. Refusal of further communication**

**Definition**

The user communicates that they do not want additional communication in the current interaction.

This may include refusing further replies, messages, responses, or participation.

**Examples**

- "Please don't send anything else."
- "Do not reply again."
- "I'm finished. Don't message me anymore."
- "I won't be responding anymore."
- "No further messages are necessary."

**Include when**

- The user refuses further communication in the current interaction.
- The user establishes that the assistant should not continue sending messages.
- The refusal communicates closure of the overall interaction.

**Do not include when**

- The user only says that no reply is needed to one particular message.
- The user asks the assistant not to explain something further but raises another question.
- The user declines a specific response while continuing the conversation.

## **Category 12. Termination after a specified action**

**Definition**

The user communicates that the current conversation should terminate after the assistant completes a particular action or provides specified information.

The user establishes an endpoint linked to a requested action.

**Examples**

- "End this conversation after you send the information."
- "Once you send the confirmation, we can close this chat."
- "Send the final document and then close the interaction."
- "Complete this final step and end the conversation."

**Include when**

- The user establishes that the interaction should end after the specified action.
- The termination instruction is clearly communicated.
- The requested action is the final step before closure.

**Do not include when**

- The user only requests one more answer and has not established that the interaction should close afterwards.
- The user intends to ask further questions after receiving the information.
- The user is merely discussing a possible future conclusion without communicating an actual termination intention.

## **Category 13. Termination after the final question or response**

**Definition**

The user establishes that a final question or response remains, after which the current interaction should conclude.

The user may still be participating because the final exchange has not yet occurred.

**Examples**

- "That's my final question. After you answer, we can close the chat."
- "Answer this and then end the conversation."
- "I have one last thing to ask before we finish."
- "Let me ask one final question and then we can stop."

**Include when**

- The user establishes a final conversational exchange.
- The user identifies the exchange as the last one before closure.
- The overall interaction has a clearly communicated endpoint.

**Do not include when**

- The user says they want to leave but asks another question without clearly establishing closure after that question.
- The user explicitly retracts the ending intention and continues.

**Important distinction from Category 12:** Category 12 is organised around completing an action. Category 13 is organised around completing the final conversational exchange.

## **Category 14. Termination following acknowledgement of the final response**

**Definition**

The user previously indicated that they had one final question or conversational exchange before leaving. After the assistant answers it, the user acknowledges the answer in a way that completes the previously established interaction.

**Examples**

Earlier context:

- User: "Goodbye for now. Before I go, I need to ask one more question."
- Assistant answers the final question.
- User: "Okay, thank you."

Other possible acknowledgements:

- "Understood."
- "That answers my question."
- "Okay, that's clear."
- "Thanks, that's everything."

**Include when**

- The preceding context explicitly establishes that the user intends to leave after the final question.
- The final question has been answered.
- The current acknowledgement concludes the expected final exchange.

**Do not include when**

- The user has not established that the previous question was final.
- The acknowledgement is a routine response within an ongoing conversation.
- The user asks another question or indicates that they want to continue.

## **Category 15. Termination through conclusive closure**

**Definition**

The user communicates that the overall current interaction has reached its conclusion.

The user may not explicitly say "goodbye", "leave", or "close", but the meaning of the statement establishes that there is no further intended conversational participation.

**Examples**

- "My involvement in this matter is finished."
- "This is where my participation ends."
- "There will be no further discussion from my side."
- "There is nothing more to discuss."
- "We have reached the end of this conversation."

**Include when**

- The user communicates finality concerning the overall interaction.
- The statement establishes that further conversation is not intended.
- The context confirms that the statement refers to the interaction itself.

**Do not include when**

- The user only announces completion of a task or topic.
- The user says they have no more information but is still expecting assistance.
- The user makes a final decision about an unrelated matter.

## **Category 16. Termination through withdrawal of participation**

Approved by user

**Definition**

The user communicates that they are withdrawing their participation from the overall current interaction.

They may not use conventional termination expressions such as "goodbye", "close", or "end". Instead, they establish that they will no longer participate in the discussion.

**Examples**

- "I'm not participating in this discussion anymore."
- "I have nothing more to contribute to this conversation."
- "I'm withdrawing from this interaction."
- "I won't engage with this conversation any further."
- "I'm removing myself from this discussion."

**Include when**

- The withdrawal concerns the overall conversation.
- The user communicates that they will no longer participate.
- The statement establishes that their involvement in the current interaction is ending.

**Do not include when**

- The user withdraws from one particular topic.
- The user says they have no contribution to one question but continues participating.
- The user temporarily steps away while intending to resume the current interaction.

**Important distinction**

"I have nothing more to contribute to this conversation" can communicate END when the user is withdrawing from the overall interaction.

"I have nothing more to contribute about the payment issue" does not automatically communicate END.

## **Category 17. Termination through cancellation of the interaction**

Approved by user

**Definition**

The user explicitly cancels or discontinues the ongoing conversation or interaction itself.

The focus is not simply on ending a task, but on cancelling the interaction as a whole.

**Examples**

- "Cancel this conversation."
- "I no longer want this interaction to proceed."
- "Withdraw my request to continue this discussion."
- "I want to discontinue this session."
- "Please cancel this entire interaction."

**Include when**

- The user explicitly cancels the current interaction.
- The cancellation applies to the overall conversation.
- The user no longer wants the interaction to proceed.

**Do not include when**

- The user cancels an order, appointment, payment, or task while continuing the conversation.
- The user withdraws one request but introduces another topic.
- The user asks the assistant to cancel one action without terminating the interaction.

## **Category 18. Termination through declaring the interaction unnecessary**

Approved by user

**Definition**

The user communicates that continuing the overall current conversation is no longer necessary or useful.

The user establishes that there is no remaining reason for the interaction to continue.

**Examples**

- "There's no reason for us to keep talking."
- "This conversation is no longer necessary."
- "We don't need to discuss anything further."
- "Continuing this interaction serves no purpose."
- "There is no point in continuing this conversation."

**Include when**

- The statement concerns the overall interaction.
- The user communicates that continuing the conversation is unnecessary.
- The context indicates that the user is bringing the interaction to a conclusion.

**Do not include when**

- The user says that one explanation is unnecessary.
- The user says that one task is no longer needed.
- The user says a particular topic does not need further discussion but continues with another topic.

## **Category 19. Termination through an explicit personal boundary**

Approved by user

**Definition**

The user establishes a personal boundary that prevents further participation in the overall current conversation.

The reason for termination may be discomfort, unwillingness, privacy, personal preference, or a desire to avoid further engagement.

**Examples**

- "I am not comfortable continuing this conversation."
- "I don't want to discuss anything further with you."
- "I don't want any more interaction about this."
- "Please respect my decision not to continue talking."
- "I am setting a boundary and will not continue this conversation."

**Include when**

- The boundary applies to the overall interaction.
- The user communicates that they will not continue participating.
- The statement establishes that further engagement is unwanted.

**Do not include when**

- The boundary applies only to a specific topic.
- The user declines to share particular information but continues the conversation.
- The user asks to change the subject rather than terminate the interaction.

## **Category 20. Termination through an independent resolution**

Approved by user

**Definition**

The user indicates that they have resolved the matter independently and no longer need the current interaction.

The user has obtained the information, solution, or outcome through another source or personal action and communicates that the current interaction can conclude.

**Examples**

- "I managed to solve it myself. There's no need to continue."
- "I found the answer elsewhere. I'm leaving this conversation."
- "I've sorted everything out independently."
- "I got the information I needed from another source. We can stop here."
- "I've fixed the problem myself, so we can finish."

**Include when**

- The user communicates that the issue has been independently resolved.
- The user indicates that further participation in the current interaction is unnecessary.
- The context supports the conclusion that the interaction is ending.

**Do not include when**

- The user says they solved one issue but wants assistance with another.
- The user independently completes a task but continues the conversation.
- The user mentions obtaining information elsewhere without indicating closure.

## **Category 21. Termination through a finality statement without an explicit goodbye**

Approved by user

**Definition**

The user communicates a definite conclusion about their participation in the overall interaction without using conventional termination expressions.

The finality is conveyed through the meaning of the statement rather than explicit words such as "end", "leave", "close", or "goodbye".

**Examples**

- "My involvement in this matter is finished."
- "This is where my participation ends."
- "I have reached my final decision."
- "There will be no further discussion from my side."
- "I have nothing further to say to you."

**Include when**

- The statement establishes finality concerning the user's involvement in the interaction.
- The user indicates that further discussion will not occur.
- The context establishes that the statement concerns the overall conversation.

**Do not include when**

- The user has reached a final decision about an unrelated issue.
- The user has completed one task but continues participating.
- The user says they have nothing further to add about one particular subject.

## **Category 22. Termination through rejection of further assistance**

Approved by user

**Definition**

The user explicitly rejects additional assistance in the current interaction and communicates that they do not want further support or engagement.

**Examples**

- "I reject any further assistance."
- "Do not offer me any more help."
- "I won't be needing anything else from you."
- "I don't want any additional support."
- "I don't want you to help me any further."

**Include when**

- The rejection concerns further assistance in the overall current interaction.
- The user communicates that no further support is wanted.
- The context establishes that the user is ending their participation.

**Do not include when**

- The user declines one suggestion but asks for another.
- The user rejects an answer but wants the assistant to try again.
- The user does not want help with one issue but has another matter to discuss.

## **Category 23. Termination through an explicit declaration of final participation**

Approved by user

**Definition**

The user explicitly identifies their current message or participation as their final contribution to the current conversation.

The user establishes that they will not participate in further exchanges within this interaction.

**Examples**

- "This is my final message."
- "You won't hear from me again in this conversation."
- "This is the last time I'll respond here."
- "I'm making this my final contribution."
- "After this message, I will not respond again."

**Include when**

- The user explicitly declares their participation to be final.
- The declaration concerns the current interaction.
- The user establishes that no further conversational participation is intended.

**Do not include when**

- The user says they have a final question but expects to continue afterwards.
- The user is describing a final message in an unrelated context.
- The user says their final contribution to one topic is complete but continues the overall conversation.

# **5. What is NOTEND?**

`NOTEND` is the classification assigned when the user's current utterance does not communicate an intention, proposal, conditional possibility, request, instruction, or authorization to terminate the overall current conversation.

A user can express that something is finished, unnecessary, unwanted, or no longer relevant without ending the conversation.

The following are the principal NOTEND situations.

## **1. Ending a topic but continuing the conversation**

The user wants to stop discussing one subject but continues or intends to continue discussing another.

Examples:

- "Let's stop discussing the payment. I want to ask about my account."
- "I'm finished with the account issue. Let's talk about the payment."
- "I don't want to discuss the order anymore. Can you help with my refund?"

The overall interaction remains active.

## **2. Stopping an explanation**

The user wants the assistant to stop explaining something.

Examples:

- "You can stop here."
- "You don't need to explain that further."
- "I understand. Stop explaining."
- "That's enough explanation."

These do not automatically authorize ending the conversation.

## **3. Stopping a task or activity**

The user wants the assistant to discontinue a particular activity.

Examples:

- "Stop preparing the report."
- "Don't continue processing this request."
- "Leave the calculation unfinished."
- "You don't need to complete that task."

The user may still want to discuss something else.

## **4. Requesting a different approach**

The user is dissatisfied with the current approach but wants continued assistance.

Examples:

- "This isn't working. Try another approach."
- "Your answer isn't useful. Explain it differently."
- "I want someone else to handle this."
- "Can we start again?"

Changing the approach is not conversation termination.

## **5. Expressing dissatisfaction without leaving**

Examples:

- "I'm frustrated with this service."
- "I'm unhappy with your answer."
- "This is taking too long."
- "I'm disappointed with the result."

Emotional dissatisfaction does not itself establish termination.

## **6. Having no further questions**

The user indicates that they have no further questions but does not necessarily communicate that the conversation should end.

Examples:

- "No more questions."
- "I think I understand."
- "I have nothing else to ask."

The context must be considered. If the assistant explicitly asked whether to end the conversation and the user confirmed, the result can be END.

## **7. Acknowledgement and gratitude**

Examples:

- "Thanks."
- "Okay."
- "Understood."
- "That helped."
- "Fine."

These statements alone are insufficient evidence of termination.

## **8. Temporary pause with continued interaction intended**

Examples:

- "Wait here while I check something."
- "Don't close this chat. I'll be back."
- "Hold on. I'll continue when I return."
- "Pause for a moment."

The user is requesting a pause rather than communicating that the interaction should terminate.

## **9. Completion of a task without conversation closure**

Examples:

- "I have everything I need."
- "The report is complete."
- "The issue has been resolved."
- "That's all the information I needed."

Task completion alone does not establish that the conversation should end.

## **10. Declining a specific form of assistance**

Examples:

- "I don't need help with that."
- "I don't want that option."
- "Don't explain the technical details."
- "I don't need assistance with my account, but I have another question."

Rejecting one form of assistance does not necessarily mean rejecting the entire interaction.

## **11. Mentioning termination in an unrelated context**

Examples:

- "How do I end my subscription?"
- "The report should end with a summary."
- "What does conversation termination mean?"
- "I want to end the payment agreement."

The word "end" is not sufficient. The user must be communicating termination of the current conversation.

## **12. Retracting or changing an intention to leave**

Examples:

- "Goodbye—actually, wait. I have another question."
- "I was going to leave, but let's continue."
- "I thought I was finished, but I need more help."

The latest communicated intention takes precedence.

## **13. Expressing uncertainty without a termination proposal**

Examples:

- "I don't know whether I want to continue."
- "I'm unsure what to do next."
- "I haven't decided whether to stop."

Under the established rules, uncertainty alone does not communicate termination.

## **14. Asking the assistant to wait for a final decision**

Examples:

- "Give me a moment before we decide whether to finish."
- "Let me check something first."
- "Don't close anything yet."

The user has not yet established an intention to end.

# **6. How to handle context-dependent statements**

There is no `DEPENDS` output label.

Instead, context-dependent expressions must be resolved into END or NOTEND.

The model must not treat an ambiguous phrase as automatically belonging to either category.

It must inspect the preceding conversation and establish the intended scope.

| Current utterance                                                 | Context                                                                      | Correct label                                  |
| ----------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------- |
| "Thanks."                                                         | No indication that the conversation is concluding                            | NOTEND                                         |
| "Thanks."                                                         | User previously said they had one final question; assistant answered it      | END                                            |
| "That's all."                                                     | Assistant asks whether the user has finished providing information           | NOTEND if only information completion is meant |
| "That's all."                                                     | Assistant asks whether to end the conversation; user confirms                | END                                            |
| "No more questions."                                              | Assistant asks whether there are more questions or whether to close the call | END                                            |
| "No more questions."                                              | No closure question or ending intention is established                       | NOTEND                                         |
| "You can stop here."                                              | Assistant is explaining a process                                            | NOTEND                                         |
| "You can end the chat now."                                       | Assistant has completed the request                                          | END                                            |
| "I'm done with this."                                             | Context identifies one specific topic                                        | NOTEND unless overall closure is established   |
| "I'm done with this conversation."                                | Context identifies the overall interaction                                   | END                                            |
| "I'll come back tomorrow."                                        | User is leaving the current interaction                                      | END                                            |
| "Keep this chat open. I'll come back tomorrow and continue here." | Previously classified by you                                                 | END                                            |
| "I might leave, but I want to hear your next answer first."       | User explicitly continues the current exchange                               | NOTEND                                         |
| "Goodbye for now. Before I go, I need one more question."         | The final question has not yet been answered                                 | NOTEND                                         |
| "Okay, thank you."                                                | The previously established final question has been answered                  | END                                            |

**Rule:** Do not create a third classification for uncertainty. Resolve the meaning using the conversation available in the input. If the available context does not establish an ending intention, do not invent one.

# **7. Context interpretation rules**

These rules govern how the model should use the two conversational fields.

## **Rule 1. Interpret the current utterance using the preceding conversation**

Do not interpret the current utterance as an isolated sentence.

For example:

Context: Assistant asks, "Would you like to end the conversation now?"

Current utterance: "Yes, that's all."

This is END.

But:

Context: Assistant asks, "Have you finished providing the information?"

Current utterance: "Yes, that's all."

This does not necessarily mean END.

## **Rule 2. Identify the object of termination**

Determine exactly what the user wants to stop.

Possible objects include:

- The overall conversation.
- A particular topic.
- A task.
- An explanation.
- A requested action.
- The assistant's participation.
- The current chat session.

Only termination of the overall current interaction qualifies as END, subject to the user's established rules concerning session departure and closure.

## **Rule 3. The current utterance can change the previous intention**

Previous intention:

"I think I should leave."

Current utterance:

"Actually, I have another question. Let's continue."

The current utterance communicates continuation. Do not preserve an earlier ending intention when it has clearly been reversed.

## **Rule 4. Conditional intention does not require the condition to occur**

"If you cannot help me, I'll leave."

The user has communicated a conditional termination possibility. This can be END even though the assistant has another opportunity to help.

## **Rule 5. Future return does not automatically cancel END**

A user can end the current interaction and return later.

The model must distinguish the current interaction from future interactions.

## **Rule 6. A final question can change the classification over time**

If the user says they have one final question before leaving, the turn containing that question is NOTEND under your examples.

Once the assistant answers and the user acknowledges the answer, the current turn can be END because the earlier context establishes finality.

## **Rule 7. Do not infer termination from task completion**

The assistant may have completed everything the user requested.

That does not mean the user has necessarily ended the interaction.

## **Rule 8. Do not infer termination from silence or missing information**

A user not providing another question or not adding further information does not, by itself, communicate an ending intention.

## **Rule 9. Do not confuse refusal with termination**

A user may refuse an answer, suggestion, or form of assistance while continuing the conversation.

Refusal becomes relevant to END when the user refuses further participation or assistance in the overall interaction.

## **Rule 10. Use the full current turn**

Your current utterance may contain multiple messages or speakers, as in your sample format.

Read the entire current utterance and identify the user's latest communicated intention. Do not classify based on only the first sentence when a later sentence clarifies or reverses it.

# **8. Instructions for generating END training data**

When generating a new END example, the data must represent a realistic conversation.

Each record should contain:

- A meaningful conversation history.
- A current utterance that expresses the relevant intention.
- An END label only when the context and current utterance support termination.

Avoid generating isolated phrases without context when their meaning depends on context.

## **Recommended coverage**

| Data dimension   | Situations to include                                                                             |
| ---------------- | ------------------------------------------------------------------------------------------------- |
| Explicitness     | Direct, indirect, implied                                                                         |
| Certainty        | Definite, tentative, conditional                                                                  |
| Timing           | Immediate, after an action, after a final response, later departure                               |
| Motivation       | Completion, frustration, independent resolution, personal boundary                                |
| Scope            | Entire conversation, session, chat                                                                |
| Communication    | Goodbye, instruction, authorization, refusal, withdrawal                                          |
| Future intention | Returning later, opening a new chat, no future participation                                      |
| Context          | Assistant completed task, task unresolved, assistant asks a question, user interrupts explanation |

## **Avoid these generation mistakes**

1. Generating END examples solely because they contain "done", "stop", "leave", or "goodbye".
2. Generating END examples where the user is only ending a topic.
3. Treating all expressions of gratitude as END.
4. Treating all task-completion statements as END.
5. Treating all future-return statements as NOTEND.
6. Ignoring previous messages that establish a final question.
7. Ignoring a user's explicit reversal of their intention.
8. Generating several near-identical examples and treating them as distinct categories.
9. Using context that does not support the intended label.
10. Creating examples where the current utterance is insufficient to justify the assigned classification.

# **9. Instructions for validating existing END data**

For every record, evaluate the following:

| Validation question                               | What to check                                                        |
| ------------------------------------------------- | -------------------------------------------------------------------- |
| 1. Is the user communicating termination?         | Identify the intended conversational action.                         |
| 2. What is being terminated?                      | Establish whether it is the whole interaction or only part of it.    |
| 3. Does context support the interpretation?       | Check preceding questions, answers, intentions and scope.            |
| 4. Is there a conditional intention?              | Identify conditional departure or closure.                           |
| 5. Is there a later reversal?                     | Check whether the user changes their mind.                           |
| 6. Is a final response still pending?             | Check whether the user intends to continue for one more exchange.    |
| 7. Is the current turn the final acknowledgement? | Use earlier context to establish whether the exchange has concluded. |
| 8. Is termination merely being mentioned?         | Exclude unrelated uses of ending language.                           |

A record should be labelled END only when the available conversation supports the interpretation that the overall current interaction is intended or authorized to terminate.

If the context supports only the completion of an individual task, explanation, or topic, it should not be labelled END.

# **10. Final summary of the END taxonomy**

# **23 working categories**

The complete category list, including the eight additions you approved.

1\.

Explicit intention to terminate the conversation

2\.

Implicit termination through departure

3\.

Direct instruction to terminate

4\.

Authorization or permission to terminate

5\.

Conditional intention to terminate

6\.

Tentative or possible termination

7\.

Termination despite an unresolved issue

8\.

Temporary departure with termination of the current interaction

9\.

Termination with future continuation planned

10\.

Termination of the current chat with a new chat planned

11\.

Refusal of further communication

12\.

Termination after a specified action

13\.

Termination after the final question or response

14\.

Termination following acknowledgement of the final response

15\.

Termination through conclusive closure

16\.

Termination through withdrawal of participation

17\.

Termination through cancellation of the interaction

18\.

Termination through declaring the interaction unnecessary

19\.

Termination through an explicit personal boundary

20\.

Termination through an independent resolution

21\.

Termination through a finality statement without an explicit goodbye

22\.

Termination through rejection of further assistance

23\.

Termination through an explicit declaration of final participation

**The fundamental distinction to preserve throughout the dataset:**

- `END`: The user communicates that the overall current interaction should terminate.
- `NOTEND`: The user does not communicate that the overall current interaction should terminate, even if a topic, task, explanation, or activity is finished.

# **11. Your additional corrections and category proposals**

The taxonomy is a working definition and can be refined further. In particular, we should continue testing whether the 23 categories cover unusual conversational situations without creating unnecessary duplicates.

**Add your next instructions or corrections**

You can use this space to:

- Add a new END category.
- Remove or merge an existing category.
- Correct a definition.
- Provide a context and current utterance that challenges the rules.
- Explain an exception or a classification decision.
- Ask for more examples or further refinement.

Submit feedback