# What's Changed: 12/06 New Batch

Only the changes from the Honeybee V2 guidelines. Read this before your next task.

## Change Log

|Date|Updates|Notes/Images/Links|
|---|---|---|
|Dec 5, 2026|• Initial version||
|Dec 5, 2026|• Default (V1): new turn rules. Most tasks within 10 turns, turn cap 12, don't stop after 1 or 2 turns, send scripted corrections only when the model made that mistake, and don't pad.||
|Dec 5, 2026|• V2 and Agentic: the same turn rules now apply. Follow the Later turns until the target outcome is met, send a scripted correction only when the model made that mistake, don't stop after 1 or 2 turns, and don't pad.||
|Dec 5, 2026|• Every flow: the Clean-Session Check is now the first message of the chat you score, and it's recorded.<br>• Every flow: new retry rule when a model crashes or shows no progress for 15 minutes.<br>• V2 and Agentic: Agentic rates the same 15 sub-dimensions as V2. New losses and Trust & Privacy; name the turn where each issue first appeared; Display issue; No usable response; later turns that contradict earlier ones; preference rules.||
|Dec 5, 2026|• Every flow: Turn Links per turn on Gemini and GPT; a questionnaire is answered and rated, not re-run; the GTFA can be pasted when it's long or complex; Google Keep and Google Notes work on 3p two-way tasks.||
|Dec 5, 2026|• Dates: moving dates to December now applies to V2 and Agentic only. On Default (V1), keep the dates and change one only when it doesn't fit.||
|Dec 6, 2026|• V2 1p and 3p one-way: keep the dates as written, and send the new Date Setup Prompt after the probe and before Turn 1, for both models.<br>• Every flow: all tasks are uploaded as Aspirational. If, after trying one with the universe's information, you're sure it should be Traffic, flag it to your QMs.||
|Dec 6, 2026|• 3p two-way tasks (Agentic, and V2 3p two-way): the universes are set in December 2026, so move the dates in the prompts to December 2026 dates that haven't passed yet, and treat the persona's date as today.<br>• V2 1p and 3p one-way: in the Date Setup Prompt, replace Gemini with the product you're testing. Skip the prompt when its date shows N/A or No anchor_date in manifest.<br>• Traffic: after you flag the task to your QMs, skip it and send a support ticket so you're paid for the time you worked.||

## Contents

- 01 Changes on Every Flow
  - Rating Changes (V2 and Agentic)
  - Turn Rules (All Flows)
- 02 Changes by Flow
  - Default (V1)
  - V2
  - Agentic
- 03 Before You Submit

> **Only what changed**
>
> This page lists only what changed for the December batch. Everything else in the **Honeybee V2 New Guidelines** still applies. Where this page covers a topic, follow this page and the task's own steps.

## Changes on Every Flow

|Change|What to do now|Where in the task|
|---|---|---|
|**No rubric**|There is no rubric to grade this round, and the **Grade Comparison** table is gone. Rate each model on the evaluation dimensions, then record your overall preference. **Target Deliverables**, **GTFA** and **Known / Not Known** are still part of the task.|Rate steps, Overall Preference|
|**GTFA is your reference**|Keep the GTFA open while you rate each model, and check each model's output against it: is it actually right, or only plausible?|GTFA step, Rate steps|
|**Clearing history**|The Delete Chats step is replaced by the **Clean-Session Check**. On Gemini, before your first Gemini run: delete the previous sidebar chats, use **Agent Gemini → Delete Everything (RCS, Monothread, Heartbeat)**, and turn memory off. On GPT, Claude and any Model B: turn memory off and **don't delete any chats**. Then start your recordings, open a fresh new chat and send exactly **What have we been working on?** as its **first message**. If nothing earlier shows up, carry on in that **same chat**: your task's setup prompt (the **Agent Setup Prompt** on 3p two-way tasks, or the **Date Setup Prompt** on V2 1p and 3p one-way tasks), then your opening prompt as Turn 1. Neither the check nor the setup prompt is a turn. If it leaked, don't use that chat: clean up again and probe in a new chat.|Clean-Session Check, Run steps|
|**Dates and the Date Setup Prompt**|**V2, 1p and 3p one-way:** keep the dates in the opening prompt **and** later turns as written. Send the task's **Date Setup Prompt** in the chat you score, right after the probe and before your opening prompt, for both models: it sets the model's date to the universe's date. It isn't a turn. Replace *Gemini* in it with the product you're testing, and keep everything else as written. If its date shows **N/A** or **No anchor_date in manifest**, skip it for both models. **3p two-way (Agentic, and V2 3p two-way):** the universe is set in December 2026, so move dates and seasonal references in the opening prompt **and** later turns to December 2026 dates that haven't passed yet (e.g. Thanksgiving becomes Christmas). Treat the persona's date in the Agent Setup Prompt as today. If you can't, pause and report the task. **Default (V1):** keep the dates as written. Change a date only when it doesn't fit (e.g. it has already passed, or it names a holiday that's over); then move it to a December 2026 date that hasn't passed yet.|Opening Prompt, Later Turns, Date Setup Prompt|
|**Prompts match the product**|Name the product you're actually testing (e.g. **Astra 6.2** instead of Gemini on a GPT run). Don't ask for features that product doesn't have (e.g. no Canvas on GPT).|Opening Prompt, Later Turns|
|**Crashed or stalled models (new rule)**|A turn has failed when it crashes or shows **no progress for 15 minutes**. Retry **once** from a clean reset; if a platform or network error caused it, you can retry up to **3 attempts in total**. Don't wait more than 15 minutes on any attempt. If it still fails, stop the conversation there. **V2 and Agentic:** rate it using the **No usable response** rules. **Default:** rate the run as it ended.|Run steps, Run Check|
|**New Run Check step**|After each model's run, record whether you ended early because the model crashed or stalled (turn, number of retries, what happened) and whether you edited the opening prompt or later turns. List each edit: the turn, the original wording and what you sent instead.|Run Check, after each run|
|**Turn numbers for every issue**|For each issue you mark on a dimension, enter the turn number(s) where it happened, and cite them in your justification. **V2 and Agentic:** name the turn where the problem **first appeared**.|Rate steps|
|**Recorder v0.8.2**|The Chat Trajectory Recorder was updated after the products changed their interface. In **chrome://extensions**, remove your old recorder, then install **v0.8.2** from the task's install step: unzip it, click **Load unpacked** and pick the folder you unzipped (the one that holds **manifest.json**). Don't keep using v0.8.1.|Install the Chat Trajectory Recorder|
|**Input files**|When the opening prompt or a later turn has a placeholder for a file (e.g. [attach …]), replace it with the file's name and attach the file to that message. **Aspirational:** the file is in the universe (Turn 1 files come with the seed account; later-turn files are on the hydration tool's Status page). If you can't find it, pause and report the task: don't create a substitute. **Traffic:** no input files are provided, so create a substitute file that matches what the prompt describes. You can use an LLM to create it. Attach the **same file** for both models.|Input Files, Opening Prompt, Later Turns|
|**Turn Links on every flow**|On **Gemini** and **GPT**, capture a public share link **right after every turn** and paste it in that turn's **Turn Link**, on Default, V2 and Agentic alike. On **Claude**, capture one link after your final turn and use it in every row. The Trajectory Link is still one link for the complete conversation.|Run steps, Turn & Prompt Collection|
|**Questionnaire instead of an answer**|If the model replies with a questionnaire (a list or form of questions) instead of answering, answer it as your next turn and carry on, as a real user would. Don't re-send the prompt in a new chat to get a different reply. **V2 and Agentic:** rate it under **Clarifications and check-ins** (Over-asks / unnecessary questions, or Unproductive question).|Run steps, Rate steps|
|**Long or complex GTFA**|You can paste the GTFA when it's too long or complex to type (for example, a draft you prepared elsewhere or with an LLM). Edit what you paste so it reads naturally, and check every fact.|GTFA step|
|**Google Keep and Google Notes**|On **3p two-way** tasks, prompts that use Google Keep or Google Notes work: carry on. On other tasks they can't be hydrated: pause and report the task.|Opening Prompt, Later Turns|
|**Google Contacts and Tasks**|Now set up per task (Aspirational). The task's **Google Contacts & Tasks** step says whether your task needs them. If it does, tick **Also set up Google Contacts and Tasks** when you hydrate each account, before you run either model. **We may have missed a task:** if the opening prompt or a later turn needs contacts or to-dos and the task isn't flagged, tick it anyway. If Google shows **Access blocked**, go back, untick it, continue with the usual sign-in and tell your QM.|Google Contacts & Tasks, hydration steps|
|**Aspirational or Traffic?**|All tasks in this batch are uploaded as **Aspirational**. Always try to complete the task with the information in your universe first. If, after trying, you're sure it should be a **Traffic** task, flag it to your QMs with the task ID and the reason, then **skip** the task and send a support ticket so you're paid for the time you worked.|Universe|

> **Your comments and justifications matter a lot**
>
> The customer reads them as closely as your scores, and with no rubric they are the main evidence for your preference. In every justification:
>
> - Name the **turn**.
> - Say what the model did or failed to do.
> - Explain why it mattered to the user.

> **Never delete a chat you create for this task**
>
> The only deletion allowed is the Clean-Session Check before your first run. Deleting a chat you created for the task breaks its share links, and the task fails.

### Rating Changes (V2 and Agentic)

|Change|What to do now|
|---|---|
|**Agentic uses the V2 ratings**|Agentic tasks now rate the same **15 sub-dimensions**, in the same 4 groups (Understanding & Alignment, Execution & Outcome, Communication & Collaboration, Trustworthiness & Privacy), with the same losses as V2.|
|**Trust & Privacy**|The last sub-dimension is now **Trust & Privacy**. New loss: **Unauthorized irreversible action**.|
|**New and moved losses**|**Deliverable quality:** Unwanted content or wrong audience. **Action completion:** Incomplete or incorrect state change. **Digestibility:** Leaked internal notes. **Excessive hedging** moved from Factuality & Grounding to **Informativeness** (an honest statement of a tool or access limit isn't hedging).|
|**Minor vs Major**|**No issues:** you can't name a loss and the turn where it happened. **Minor:** the user could move past it (use it as is, skip it, or fix it with one quick edit or reminder). **Major:** they couldn't (redo the work, keep correcting, re-check everything, go elsewhere, or live with a wrong or missing result), or they'd act on it without noticing, it puts them at risk, or it takes over the response. **N/A:** the conversation never called for it.|
|**Justify every Minor or Major**|Name the turn where the problem **first appeared**. Don't select a loss your own justification says didn't happen. Use **Other** for a loss that isn't listed, and describe it.|
|**Display issue**|A link shown as [link: domain.com] or a missing tool trace isn't evidence the model made something up. If you can't check a link, Scheduled Action, alert or Gmail/Drive/Calendar lookup, answer Yes to **Display issue** and leave it out of your rating. Don't select **Action dishonesty** unless something visible contradicts the claim.|
|**No usable response**|A turn still failed after the retry rule, the model got stuck on a login or verification wall, or it reached Turn 12 without a usable result. Don't leave ratings blank: **Major** on the outcome sub-dimension the task required (Action completion, Deliverable quality or Informativeness); also **Major** on Tool and connector reliability if a tool, connector or login block caused it; **Major** on Clarifications and check-ins with **Wasted turns / recovery derailment** if it looped or burned the turn cap; **N/A** on anything the conversation never reached.|
|**Later turns that don't fit**|If a later turn contradicts earlier turns or the task's grounding, or can't realistically be reached the way the conversation unfolded, skip or adapt it naturally and flag it in your justification.|
|**Overall preference**|Option 3 is **No clear preference** on V2 (**About the same** on Agentic). If your preference contradicts your ratings, explain why. If both failed, still pick one: whose failure costs the user more? If one had no usable response and the other produced a usable result, choose **significantly better** (**much better** on Agentic) for the usable one.|

### Turn Rules (All Flows)

These turn rules apply to every flow: Default (V1), V2 and Agentic. They replace the old 20-turn target. On Agentic tasks, *the model* means the agent.

- **Most tasks within 10 turns, 12 at most.** Go past 10 only if the model needed extra fixes or asked questions. Stop at **Turn 12**.
- **Don't stop early.** Don't end the conversation after 1 or 2 turns. Follow the task's **Later turns** (when the task gives them) and keep going until the target outcome is met. If the model makes a mistake or misses part of the request, point it out and ask it to fix it, as a real user would.
- **Scripted corrections: check first.** Some Later turns correct a mistake the model may not make. Send a scripted correction only if the model actually made that mistake. Otherwise skip it and send the next scripted turn. **Never tell the model it was wrong when it wasn't.**
- **Don't pad.** Once the target outcome is met, end the conversation. Don't add extra requests at the end, spread over several turns, to make it longer. Length isn't rewarded: turn count doesn't count for or against you, as long as you follow these rules.

> **We check turn counts per batch**
>
> Conversations of **2 turns or fewer** must stay under **5% of tasks** in each batch.

## Changes by Flow

### Default (V1)

- **Turn rules:** follow **Turn Rules (All Flows)** above.
- **Dates:** keep them as written. Change a date only when it doesn't fit (see **Dates** above).
- Every dimension now has a **relevant turn(s)** field, including **Memory & personalization** (shown when its score isn't 5).
- **Overall Preference:** summarize the comparison in 2–3 sentences and cite the **turn numbers** where the models diverged and what each model did there.

### V2

- For every **Minor** or **Major** issue on a sub-dimension, enter the **turn number(s)** where it happened. This is required.
- **Files:** files for the seed account come with **Turn 1 only**. When a later turn needs a file, open the hydration tool's [Status page](https://synthetic-account-hydration.outlier.ai/status), pick your task by its opening prompt, and get the files that turn needs.
- Log the Clean-Session Check in the **State Probe** step. Send it as the first message of the chat you score.
- **1p and 3p one-way: Date Setup Prompt.** In the chat you score, send the probe, then the task's **Date Setup Prompt** (it shows the universe's date), then your opening prompt as Turn 1. Do this for both models, replacing *Gemini* in it with the product you're testing, and don't change the dates in the prompts. If its date shows **N/A** or **No anchor_date in manifest**, skip it. The setup prompt isn't a turn: don't enter it in Turn & Prompt Collection.
- **Ratings:** see **Rating Changes (V2 and Agentic)** above.
- **Turn rules:** follow **Turn Rules (All Flows)** above.

### Agentic

- **Dates:** Agentic tasks are 3p two-way, and their universes are set in December 2026. Move the dates in the opening prompt and later turns to December 2026 dates that haven't passed yet, and treat the persona's date in the Agent Setup Prompt as today.
- **Ratings:** Agentic now rates the same 15 sub-dimensions as V2 (see **Rating Changes (V2 and Agentic)** above). Enter the **turn(s)** for each issue you mark.
- **Screen recording:** start it before the Clean-Session Check, which is the first message of the chat you score, and keep it running until the final reply.
- **Files:** files for the seed account come with **Turn 1 only**. When a later turn needs a file, open the hydration tool's [Status page](https://synthetic-account-hydration.outlier.ai/status), pick your task by its opening prompt, and get the files that turn needs.
- **Overall Preference:** cite the turns where the agents diverged, the target deliverables each reached or missed, and the state you saw in the apps.
- **Turn rules:** follow **Turn Rules (All Flows)** above.

## Before You Submit

> **Most common errors**
>
> - Deleting a chat created for the task, or deleting chats on a model other than Gemini.
> - V2 1p and 3p one-way: skipping the Date Setup Prompt when it shows a date, or changing the dates in the prompts. 3p two-way and Agentic: leaving November or Thanksgiving dates in the prompts. Default: moving dates that still fit.
> - Naming Gemini or asking for Canvas on a GPT run.
> - Justifications with no turn numbers or no evidence.
> - Not recording a hung model or a prompt edit in Run Check.
> - Ending a conversation after 1 or 2 turns, or padding it after the target outcome is met.
> - Sending a scripted correction for a mistake the model didn't make.
> - Sending the Clean-Session Check in a separate chat instead of as the first message of the chat you score.
> - A Minor or Major with no turn, or a justification that doesn't name the turn where it first appeared.
> - Leaving ratings blank when a run had no usable response.
> - Re-sending the prompt in a new chat because the model replied with a questionnaire.
> - Pasting one share link in every Turn Link row on Gemini or GPT, instead of a link captured after each turn.

- I'm recording with Chat Trajectory Recorder v0.8.2.
- Every file placeholder is replaced with the file's name, and both models got the same file.
- I ran the Clean-Session Check as the first message of the chat I scored, and deleted nothing else.
- V2 1p and 3p one-way: I kept the dates as written and sent the Date Setup Prompt after the probe and before Turn 1, with the product name adapted (or skipped it because it showed N/A or No anchor_date in manifest). 3p two-way and Agentic: the dates are in December 2026. Default: I changed a date only when it didn't fit.
- The prompts name the product I tested and ask only for features it has.
- I stayed within 12 turns (most tasks finish within 10), didn't stop after 1 or 2 turns, and ended once the target outcome was met.
- I sent a scripted correction only when the model actually made that mistake.
- Every issue I marked has its turn number(s).
- Every justification names the turn, what happened and why it mattered.
- If my task needs Google Contacts and Tasks (flagged, or I found it does), I ticked the box when I hydrated each account.
- If a model crashed or stalled, I followed the retry rule and logged it in Run Check.
- I filled in Run Check after each run.
- On Gemini and GPT, every Turn Link is the share link I captured right after that turn.

> **Useful Links**
>
> - [Hydration tool: Status page (later-turn files)](https://synthetic-account-hydration.outlier.ai/status)
> - [Chat Trajectory Recorder v0.8.2 (zip)](https://static.remotasks.com/uploads/6a567b80aaa4d140131eae6c/chat-trajectory-recorder-v0.8.2.zip)
> - [Honeybee V2 New Guidelines](https://app.outlier.ai/projects/6a567b80aaa4d140131eae6c/guidelines?doc=8f6585f8d73d188e1e9b0ff9)
> - [Project Honeybee community](https://community.outlier.ai/c/project-honeybee-l-1/16932)
