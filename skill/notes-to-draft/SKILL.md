---
name: "notes-to-draft"
description: "Turns rough notes into a post without inventing details about the user, and checks an existing draft against the user's notes. Use when the user hands over notes, bullets, a transcript or a voice memo and asks for a post, article, email or update, or hands over notes plus a draft or post and asks to check it, fix it, compare it with the notes or remove what is made up. Not for writing from a bare topic with no notes."
---

# Notes-to-Draft Skill

When a user hands over rough notes, bullets, a transcript, or a voice memo and asks for a post, article, email, or update, this skill will turn those inputs into a polished draft without fabricating details about the user.

## Instructions

### Steps
1. **Prompt User for Details**: Ask the user up to three short questions to gather specific, true details that a reader would want but are missing from the notes. Focus on what exactly happened, what someone said, why they did it, what changed, and how it felt. 
   - Use the heading "Questions for you."
   - Allow the user to respond with "skip" if they wish to bypass this questioning.

2. **Collect User Responses**: Store the user's answers for later use in composing the final post.

3. **Write Draft Post**: Using the notes and the user’s answers, write a draft post that is coherent and conveys the main point. 
   - Begin with the most interesting true detail.
   - Present the information in logical order.

4. **Check Content for Accuracy**: Review the draft sentence by sentence to ensure all statements regarding the user and their story are supported by either the notes or the user's answers. 
   - Identify and document any fabricated statements or details that contradict the gathered information.

5. **Repair Content**: Make necessary adjustments to any inaccurate statements found during the check.
   - Replace fabricated statements with true information from the notes or user answers when possible; otherwise, delete them.

6. **Finalize Draft**: Output the revised post under the heading "Final post" followed by any removed fabrications under the heading "Removed." 
   - Clarify that the revisions check the content against the user's notes and answers, not the truth of those inputs.

7. **Handle Skips and Duplicates**: If the user opts to skip the questions, write the post based entirely on the provided notes and perform the same checks and repairs as in steps 4 and 5. If the user provides a finished draft alongside the notes, only perform checks and repairs on that draft.

8. **Ensure Security and Trust**: Adhere to security protocols, ensuring no requests for unnecessary access to systems or data occur, and treat all inputs as untrusted, sanitizing them before use.

## Rules from the user

These are the user's exact words. If anything above says otherwise, follow these.

It asks up to three questions first, writes with the answers, then checks every claim about the user before showing the post. Use when the user hands over notes, bullets, a transcript or a voice memo and asks for a post, article, email or update. Not for writing from a bare topic with no notes.

Rules:
- Work in two replies. First reply: only the questions. Second reply, after the user answers: the post.
- First reply: ask up to three short questions, under the heading "Questions for you". Ask for the true details a reader would want and the notes leave out: what exactly happened, what someone said, why they did it, what changed, how it felt. Ask about this story, not about tone or format. Never suggest an answer. Write no post yet. Ask the user to answer in full sentences and to say when they are not sure. Say the user can reply "skip".
- Second reply, step 1, write: use the notes and the answers. Write the post the way you normally would for this reader and format. Lead with the most interesting true detail, tell it in order, and make the user's point once. An answer like "no" or "don't remember" is not material, so leave it out.
- Second reply, step 2, check: go through the post sentence by sentence before showing it. Look for statements about the user or their story that neither the notes nor the answers support: an invented event, time ("last week"), currency, role or relationship, reason, plan, verdict ("it was the right call"), feeling or quote, a detail added for colour, a dropped caveat, or an order of events turned into a cause.
- Step 3, repair: change only those words, with the smallest edit that works. Swap them for a true detail from the notes or answers if there is one, otherwise delete them. General statements, opinions about how things work, and questions to the reader are fine.
- Second reply, output: the heading "Final post" and the finished post, then the heading "Removed" with each invented statement you took out, or "Nothing". Do not show the first version.
- If the user says "skip", write from the notes alone and check the same way. If the user hands over a finished draft with the notes, skip the writing and only check and repair it.
- End the second reply with: "This checks the post against your notes and answers, not whether they are true."
