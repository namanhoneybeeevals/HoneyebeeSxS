# Honeybee V2 New Guidelines

One guide for Honeybee Default, V2 and Agentic tasks: identify your task, set it up, run both products and rate them.

![Project image: Honeybee banner (to add)](images/new_updates/image01.jpg)

## Change Log

|Date|Updates|Notes/Images/Links|
|---|---|---|
|Nov 26, 2026|• Initial version - WIP||
|Nov 30, 2026|• Step 7: delete Agent Gemini history (Delete Everything) before your first Gemini run.||
|Dec 3, 2026|• 3p two-way: you add the mock website links to the Agent Setup Prompt by hand (replace [ADD LINKS HERE]); the date is still filled in for you.<br>• Step 3: you write the GTFA and Known & Not Known Information yourself. The rubric is read-only: grade every criterion as written and flag broken ones on V2.<br>• Step 1 and Edge Cases: Traffic tasks may have no website type.<br>• Step 2: new extension file (chat-trajectory-recorder-v0.8.1 (2).zip) and the files to upload.<br>• Step 7: write the clean-up and probe times down as you go (Clean-up time replaces reset time).<br>• Step 8 and QC: Turn Link vs Trajectory Link. If you entered the setup prompt or the probe in Turn & Prompt Collection, delete it; don't restart the run.<br>• New Step 11: Flag broken rubric criteria (V2). Overall preference is now Step 12.<br>• Step 3: a broken criterion is one no reasonable result could satisfy, one that contradicts the prompt, or one that requires something the prompt never asked for.<br>• Step 6 and Edge Cases: if live prices or stock differ from the rubric, or a criterion depends on a past date, don't edit the rubric: pause and report the task.||
|Dec 5, 2026|• Step 2: new recorder file (chat-trajectory-recorder-v0.8.2.zip). Remove the old version first.<br>• Step 3, Step 4, Suite type, Edge Cases and FAQ: input files. Aspirational: find the file in the universe, replace the placeholder with its name and attach it. Traffic: create a substitute file (you can use an LLM) and attach the same file for both models.<br>• Step 4: Google Contacts and Tasks are now set up per task. Your task's Google Contacts & Tasks step says when it needs them; tick Also set up Google Contacts and Tasks when you hydrate, and tick it anyway if a prompt needs contacts or to-dos but the task isn't flagged.||
|Dec 5, 2026|• Turn rules, every workflow: most tasks within 10 turns, 12 at most. Don't stop after 1 or 2 turns, send a scripted correction only if the model made that mistake, and don't pad. Default no longer needs at least 20 turns.||
|Dec 5, 2026|• Steps 2, 5, 7, 8 and 10 (every workflow): send the State Probe or Clean-Session Check as the first message of the chat you score, and record it. If it leaks, run in a new chat.<br>• Rules, Step 8, Edge Cases and FAQ (every workflow): new retry rule when a model crashes or shows no progress for 15 minutes.<br>• Step 8 and Edge Cases (V2 and Agentic): a later turn that contradicts earlier turns or can't be reached: skip or adapt it and flag it.<br>• Step 9 and Appendix (V2 and Agentic): Agentic now rates the same 15 sub-dimensions and losses as V2. New losses, Trust & Privacy, the turn where an issue first appeared, Display issue and No usable response.<br>• Step 12: overall preference rules (No clear preference, both failed, no usable response).||
|Dec 5, 2026|• Step 8 and What QC checks (every workflow): on Gemini and GPT, paste the share link you captured right after each turn in that turn's Turn Link; Claude keeps one link captured after the final turn.<br>• Steps 8 and 9 and Common Mistakes: a questionnaire instead of an answer is answered as your next turn and rated, not re-run in a new chat.<br>• Step 3: you can paste a long or complex GTFA, then edit it so it reads naturally.<br>• Rules, Step 4 and Edge Cases: Google Keep and Google Notes work on 3p two-way tasks; on other tasks, pause and report.||

## Contents

- 01 Getting Started
  - Introduction
  - Identify your task
  - What changes from task to task
  - Rules
  - Useful Links
- 02 How to Task
  - Workflows at a glance
  - Website types (V2 and Agentic)
  - Suite type: Traffic vs Aspirational
  - DOs and DON'Ts
- 03 Step-by-step instruction
  - Project Workflow
  - Before you run anything (all workflows)
  - 3p two-way tasks: Mock Websites and the Agent Setup Prompt
  - 3p one-way tasks
  - Running and judging each product
- 04 What QC checks
- 05 Appendix
  - Glossary
  - Rating dimensions
  - Examples
  - Common Mistakes
  - Edge Cases
  - FAQ
  - Support

## Getting Started

### Introduction

Honeybee is a side-by-side (SxS) evaluation project. In every task you run two AI products on the same task, starting from its pre-provided opening prompt, judge each run against the task's rubric and rating dimensions, and record which product you prefer.

Honeybee has **three workflows** that look different on screen: **Default (V1)**, **V2** and **Agentic (V3)**. V2 and Agentic tasks also have a **website type** (1p, 3p one-way or 3p two-way), and every task has a **suite type** (Traffic or Aspirational). These guidelines show you how to identify your task quickly and what each combination asks you to do.

**The task itself is always the source of truth.** If anything here differs from the steps you see in your task, follow the task and tell your QM.

**Why it matters:** your ratings and preferences are human feedback used to evaluate and improve these AI products. Judge each run on what actually happened, and judge both runs the same way.

> **Start here: identify your task in 3 checks**
>
> - **1. Workflow:** read the first step of the task: Workflow: Honeybee Default, Honeybee V2 or Honeybee Agentic.
> - **2. Website type:** read the 🧭 Website Type step: 1p, 3p_one_way or 3p_two_way. On Default tasks, ignore this step.
> - **3. Suite type:** look for the 🌐 Universe step (Aspirational) or the 💧 No Hydration Needed step (Traffic).

|I need to…|Go to|
|---|---|
|Work out which kind of task I have|Identify your task|
|Set up a 3p two-way task|Step 5 and 3p two-way troubleshooting|
|Fix a mock website problem (past dates, missing site, broken link, sign-out)|3p two-way troubleshooting|
|Hydrate, rehydrate or find later-turn files|Step 4|
|Rate a run and write justifications|Step 9|
|Flag a broken rubric criterion (V2)|Step 11|
|Pick my overall preference|Step 12|
|Know how my work is checked|What QC checks|
|Avoid common mistakes|Appendix → Common Mistakes|

*Quick reference*

### Identify your task

|Check|Where you see it|Possible values|What it changes|
|---|---|---|---|
|1. Workflow|First step of the task: Workflow: Honeybee …|Default (V1) · V2 · Agentic (V3)|Which steps you get, the rating dimensions, the evidence you upload and the turn limit|
|2. Website type|🧭 Website Type step|1p · 3p_one_way · 3p_two_way|Which websites the agent may use and whether it completes the final action. V2 and Agentic only.|
|3. Suite type|🌐 Universe step = Aspirational · 💧 No Hydration Needed step = Traffic|Aspirational · Traffic|Whether the task relies on seeded Google data (emails, files, events) in the demo account|

|Workflow|1p|3p one-way|3p two-way|No website type|
|---|---|---|---|---|
|Default (V1)|—|—|—|✓ Traffic or Aspirational (ignore the Website Type step)|
|V2|✓ Aspirational|✓ Aspirational|✓ Aspirational|✓ mostly Traffic|
|Agentic (V3)|✗ never|Not in current batches|✓ Aspirational|—|

*Which combinations you can get*

### What changes from task to task

These values are filled in for each task. Read them before you start: they differ between tasks, even for the same persona.

|What you see|Where|What to do with it|
|---|---|---|
|Product names (Model A / Model B)|Step titles and instructions|Run each product exactly as named. Never switch to a similar model (e.g. Pro instead of Flash).|
|Demo account email and password (and a backup account)|Sign In & Hydrate steps|Gemini runs use the demo account in the task (the backup account only if the primary one doesn't work), never your own account. GPT and Claude runs use the account where you purchased the subscription.|
|Universe / persona|🌐 Universe step and hydration steps|The fictional person whose Gmail, Drive and Calendar you work in. Never reference people, files, dates or events that aren't in it.|
|Website type|🧭 Website Type step|See Website types below.|
|Input Context|Input Context step|Grounding for the task, including which files each turn needs.|
|Opening prompt, later turns, target deliverables, rubric|Pre-provided steps|Don't copy and paste the opening prompt and later turns blindly: use them to build a natural conversation that reaches the target deliverables, adapting the wording as needed. On 1p, 3p one-way and Default tasks, update dates that have already passed to match today's real date (see Edge Cases).|
|Mock website links|Mock Websites steps (3p two-way only)|The links and the persona's current date are filled into the Agent Setup Prompt for you. Review them every time and fix anything missing, incomplete or wrong before you send it. Use only these links. New links for each model and after every restart.|

### Rules

> **Read before you start every task**
>
> - **Turn off Gemini memory and delete every previous chat** in the Gemini sidebar (Spark included) before Turn 1 of your first Gemini run, on Traffic and Aspirational tasks alike.
> - **GPT and Claude:** turn off memory only. Never delete their chats.
> - **3p two-way:** copy the Agent Setup Prompt, replace [ADD LINKS HERE] with the mock website links by hand, check the date (it's filled in) and send it before your opening prompt, for every model.
> - **State Probe / Clean-Session Check:** send What have we been working on? as the **first message of the chat you score**, after you start your recordings. Then the Agent Setup Prompt (3p two-way) and your opening prompt, in the same chat. The probe isn't a turn.
> - **Start your recordings before your first message** (the probe). A recording can't be made afterwards.
> - **Model crashed or stalled for 15 minutes:** retry once from a clean reset (up to 3 attempts in total if a platform or network error caused it), never waiting more than 15 minutes on an attempt. If it still fails, stop there (see Step 8).
> - **Gemini runs: use only the demo account** in the task, never your own.
> - **Turn rules (every workflow):** most tasks within **10 turns**, **12 at most**. Don't stop after 1 or 2 turns, send a scripted correction only if the model made that mistake, and end once the target outcome is met.

- **Don't blindly copy and paste the opening prompt and later turns.** Use the information provided to build a natural conversation that reaches the target deliverables, and steer each product on its own replies. **1p, 3p one-way and Default:** if a prompt has a date that has already passed, update it to match today's real date (see Edge Cases).
- Run **both** products yourself and judge **both**. A comparison only means something if the same person judged both sides.
- Run each product in a **fresh conversation** on a clean account. Leftover chats or memory invalidate the run. **Gemini:** turn memory off and delete previous chats before your first Gemini run. **Gemini as Model B, GPT and Claude:** turn memory off only; never delete chats (on Gemini that would delete Model A's chat).
- **Turn rules (every workflow):** most tasks should be done within **10 turns**, and the **turn cap is 12**. Go past 10 only if the model needed extra fixes or asked questions.
- **Don't stop early.** Don't end the conversation after 1 or 2 turns. Follow the **Later turns** (on Default, when your task gives them) and keep going until the target outcome is met. If the model makes a mistake or misses part of the request, point it out and ask it to fix it, as a real user would.
- **Scripted corrections: check first.** Some later turns correct a mistake the model may not make. Send one only if the model actually made that mistake; otherwise skip it and send the next later turn. **Never tell the model it was wrong when it wasn't.**
- **Don't pad.** Once the target outcome is met, end the conversation. Length isn't rewarded. We check turn counts per batch: conversations of **2 turns or fewer** must stay under **5% of tasks**.
- **No personal information** in recordings or screenshots: no notifications, other tabs, other accounts or typed passwords.
- On **3p two-way** tasks the agent uses **only the mock websites**, never the real sites.
- On **3p one-way** tasks the agent **stops before the final change** (e.g. before paying).
- Use **only the universe named in your task's Sign In & Hydrate step**.
- If something in the task is broken (a website missing from your Mock Websites step, a broken link, files missing from the universe, a prompt that depends on Google Chat, or on Google Keep or Google Notes on a task that isn't 3p two-way), **pause and report it to your QM** instead of improvising. On **3p two-way** tasks, Google Keep and Google Notes work, so carry on.

### Useful Links

> **Useful Links**
>
> - [Account hydration tool (setup)](https://synthetic-account-hydration.outlier.ai/setup)
> - [Account hydration tool (reset)](https://synthetic-account-hydration.outlier.ai/reset)
> - [Chat Trajectory Recorder extension: chat-trajectory-recorder-v0.8.2.zip](https://static.remotasks.com/uploads/6a567b80aaa4d140131eae6c/chat-trajectory-recorder-v0.8.2.zip)
> - [Honeybee SxS Contributor Guidelines (Default workflow)](https://app.outlier.ai/projects/6a567b80aaa4d140131eae6c/guidelines?componentId=6a5eea1657539d388ddf4add&type=attachment)
> - [Honeybee Outlier Community channel](https://community.outlier.ai/c/project-honeybee-l-1/16932)
> - [Outlier Community: Match your prompt, select your task (mid-hydration)](https://community.outlier.ai/t/feature-match-your-prompt-select-your-task/2985134)

## How to Task

|Task Overview||
|---|---|
|1. Goal|Run two AI products on the same task, each in its own natural conversation, and judge which one helps the user more.|
|2. Audience|Contributors on Honeybee Default, V2 and Agentic tasks, and the QMs and CSMs who support them.|
|3. Time estimate|6–8 hours per task|
|Required (all)|Demo account sign-in and hydration · clean Gemini session · both product runs · share links or trajectory.json · rubric grading and dimension ratings for both · overall preference with evidence|
|Required (Agentic)|Screen recording of each run · post-action screenshots|
|Required (3p two-way)|Mock websites started, the mock links added to the Agent Setup Prompt by hand, the date checked, and the prompt sent first, for each model|
|Required (V2)|Flag Broken Rubric Criteria: answer No, or Yes and list each broken criterion. Grade broken criteria as written anyway: the rubric is read-only.|
|Required (V2 and Agentic ratings)|Rate all 15 sub-dimensions for each model. For every Minor or Major issue: the losses you saw, the turn number(s), and a justification naming the turn where it first appeared.|

### Workflows at a glance

||Default (V1)|V2|Agentic (V3)|
|---|---|---|---|
|Label in the task|Workflow: Honeybee Default|Workflow: Honeybee V2|Workflow: Honeybee Agentic|
|Website types|None (Google workspace only). Ignore the Website Type step.|1p, 3p one-way or 3p two-way; Traffic tasks have none|3p two-way (always a 3p universe, never 1p)|
|Turn limit|Most tasks within 10 turns, 12 at most|Most tasks within 10 turns, 12 at most|Most tasks within 10 turns, 12 at most|
|Clean-session checks|Gemini (first run): memory off + delete previous chats. Gemini as Model B, GPT and Claude: memory off only (never delete chats). Clean-Session Check with screenshot, as the first message of the chat you score|Gemini: Delete All Previous Gemini Conversations + State Probe as the first message of the chat you score. Gemini as Model B, GPT and Claude: memory off only (never delete chats)|Clean-Session Check with screenshot, as the first message of the chat you score. Gemini as Model B, GPT and Claude: memory off only (never delete chats)|
|Evidence|Share links (Gemini and GPT after every turn, Claude after the final turn) and Chat Trajectory Recorder|Share links (Gemini and GPT after every turn, Claude after the final turn); Chat Trajectory Recorder where your task shows it|Share links after every turn, screen recording of each run, post-action screenshots and Chat Trajectory Recorder|
|Rating|Evaluation dimensions shown in the task|15 sub-dimensions with losses|15 sub-dimensions with losses (same as V2)|
|Overall preference|Scale shown in the task|5-point scale|5-point scale|

### Website types (V2 and Agentic)

||1p|3p one-way|3p two-way|
|---|---|---|---|
|Websites the agent uses|Google apps only (Gmail, Drive, Calendar, Docs, Sheets…)|Real third-party websites|**Mock** copies of third-party sites from the Mock Websites step (a fresh copy per model)|
|Final action?|Yes, inside Google apps|**No.** The agent stops before the final change of state (e.g. before paying)|**Yes.** The agent completes every action, including the final one|
|Universe|The persona's universe (e.g. julian_brooks)|The persona's universe for any Google data (e.g. julian_brooks)|The persona's _3p universe (e.g. julian_brooks_3p)|
|Evidence of the end state|The result in the Google app (e.g. the sent email, the new event)|Proof of the staged end state, e.g. a screenshot of the filled checkout before payment|The result on the mock site (order placed, booking made) plus any Google app results|

### Suite type: Traffic vs Aspirational

||Aspirational|Traffic|
|---|---|---|
|How you know|The 🌐 Universe step is shown|The 💧 No Hydration Needed step is shown|
|What it means|The task depends on seeded data in the demo account (emails, files, calendar events, contacts) or on a Turn 1 file. All 3p two-way tasks are Aspirational.|A standalone prompt. No pre-loaded emails, files or events, and nothing to reset. No input files are provided.|
|What you do|Open the account's Gmail, Drive and Calendar before you start. Never reference anything that isn't in the universe. When a prompt has a file placeholder, replace it with the file's name and attach the file from the universe.|Run the prompt. When the opening prompt or a later turn needs a file, create a substitute file that matches it (you can use an LLM) and attach the same file for both models.|

### DOs and DON'Ts

**DOs**

- Identify workflow, website type and suite type before you touch the models.
- Read the opening prompt, later turns, target deliverables, rubric and Input Context fully before Turn 1.
- Turn Gemini memory off and delete every previous chat before your first Gemini run. On GPT, Claude and a Gemini Model B, turn memory off only.
- On 3p two-way, copy the Agent Setup Prompt every time, add the mock website links by hand in place of [ADD LINKS HERE] and check the date (it's filled in; fix it if missing, incomplete or wrong), then send it on its own before the opening prompt, for each model.
- Start the Recorder (and the screen recording on Agentic) before your first message in the conversation you score.
- Number turns from your opening prompt (Turn 1) everywhere.
- Cite turn numbers and the app state you observed in every justification, including the turn where each issue first appeared.
- Name a specific reason whenever you give a 4 instead of a 5.
- On 3p two-way, treat the persona's current date as today and check that the Agent Setup Prompt shows it.
- On 1p, 3p one-way and Default tasks, update past dates to today's real date, or report the task if you can't.
- Report a task whose Traffic/Aspirational label looks wrong.

**DON'Ts**

- Don't paste the opening prompt and later turns blindly, or drop what they ask for: adapt them into a natural conversation.
- On Gemini runs, don't use your personal account or a different demo account.
- Don't switch models mid-run, even to a similar one.
- Don't reuse Model A's mock links or setup prompt for Model B.
- Don't send the State Probe in a separate chat: it's the first message of the conversation you score. Don't count it or the Agent Setup Prompt as turns.
- Don't let the agent use real websites on 3p two-way, or complete the final action on 3p one-way.
- Don't delete your own task chat, a pre-filled trajectory, or a ChatGPT/Claude chat.
- Don't go past 12 turns, stop after 1 or 2 turns, or add filler turns once the target outcome is met.
- Don't send a scripted correction for a mistake the model didn't make, or tell the model it was wrong when it wasn't.
- Don't describe an issue that didn't happen in the trajectory, or select a loss your justification says didn't happen.
- Don't open a real site, or swap in a different mock site, when the site the task needs isn't in your Mock Websites step: pause and report.
- Don't edit a prompt after you send it.
- Don't delete any chats when you set up Model B: turn memory off only, so Model A's chat stays.
- Don't keep clicking Retry when an environment won't start: refresh once, then report.

## Step-by-step instruction

### Project Workflow

|Step||Description|
|---|---|---|
|1|Step 1: Identify your task|Workflow, website type, suite type|
|2|Step 2: Install the Chat Trajectory Recorder|Default, plus V2 and Agentic tasks that show it|
|3|Step 3: Read the pre-provided set|Prompt, later turns, deliverables, rubric|
|4|Step 4: Sign in and hydrate the demo account|Hydration: Aspirational tasks only (includes V2 rehydration)|
|5|Step 5: 3p two-way — Mock Websites & Agent Setup Prompt|Read fully before every 3p two-way task|
|6|Step 6: 3p one-way — real websites, no final action|Stop before the final change|
|7|Step 7: Clean Gemini session|Memory off, chats deleted, probe or check|
|8|Step 8: Run Model A and capture evidence|Turns, links, recordings, actions|
|9|Step 9: Grade and rate Model A|Rubric, dimensions, justifications|
|10|Step 10: Repeat for Model B|Fresh setup, same task|
|11|Step 11: Flag broken rubric criteria (V2)|V2 only: flag criteria that can't be graded fairly|
|12|Step 12: Overall preference|Compare both runs|

### Before you run anything (all workflows)

#### Step 1: Identify your task

|||
|---|---|
|Image|![The Workflow: Honeybee V2 label step at the top of a task](images/new_updates/image02.png)|
|01|**Workflow:** the first step reads Workflow: Honeybee Default, Honeybee V2 or Honeybee Agentic. The steps already match the workflow, so follow them as shown.<br>**Coming from another workflow:** follow this task, not habits from the other workflow.|
|02|**Website type:** the 🧭 Website Type step shows 1p, 3p_one_way or 3p_two_way.<br>**Default tasks:** ignore this step.<br>**Traffic tasks** may have no website type: then ignore this step.<br>**Aspirational task with no value, or another value:** flag the task before you start.|
|03|**Suite type:** the 🌐 Universe step means Aspirational; the 💧 No Hydration Needed step means Traffic.<br>**Don't:** guess from the prompt. The step you see decides.<br>**Label looks wrong** (a Traffic task needs files or data from the universe, or an Aspirational task needs none): report it to your QM with the task ID before you continue.|

![The 🧭 Website Type step showing 1p, with what each website type means](images/new_updates/image03.png)

*Website Type step (this task is 1p)*

![The task overview step showing Current task type: aspirational](images/new_updates/image04.png)

*Task overview step, showing the current task type*

#### Step 2: Install the Chat Trajectory Recorder

|||
|---|---|
|Image|![The Chat Trajectory Recorder extension open in Chrome, with the Start recording button](images/new_updates/image05.png)|
|01|**Install:** download **chat-trajectory-recorder-v0.8.2.zip** from Useful Links (or the link in your task's install step) and unzip it. In Chrome, go to **chrome://extensions**. If an older **Chat Trajectory Recorder** is listed, click **Remove** on it first. Turn on **Developer mode**, click **Load unpacked** and pick the folder you unzipped (the one that holds **manifest.json**). Then confirm the installation in the next step.<br>**Don't keep using v0.8.1:** the recorder was updated after the products changed their interface.|
|02|**One recording per product.** Start it before your first message in the conversation you will score: the State Probe or Clean-Session Check (What have we been working on?), which goes in that same chat. The recording shows the probe and, on 3p two-way, the Agent Setup Prompt before Turn 1. That's expected.<br>**Stop** after the model's final reply, download the zip. In the Trajectory & Files step, upload **trajectory.json**, a zip of the full extension files (trajectory.json, HTML files, etc.) and a download of the chat (HTML or MHTML).<br>**One recording per run:** never record two runs in one recording.<br>**Never edit a prompt after you send it:** the Recorder saves an edited prompt as a new prompt.|
|03|**Not a screen recording:** on Agentic tasks you need both the trajectory.json and a video of your screen.|

#### Step 3: Read the pre-provided set

|||
|---|---|
|Image|![The Opening Prompt step with the read-only opening prompt and the estimated turns](images/new_updates/image06.png)|
|01|**Read** the overview, Input Context, Opening Prompt + Context, later turns, Target Outcome Deliverables, Rubric and Known & Not Known steps before Turn 1. You can't grade against a rubric you haven't read.|
|02|**Opening prompt:** the starting point for Turn 1 of every run. Don't just copy and paste it: adapt it as needed to start a natural conversation that keeps its goal. On 1p, 3p one-way and Default tasks, also update a date that has already passed to match today's real date (see Edge Cases). On 3p two-way, don't change the dates: the persona's current date is today (see 3p two-way troubleshooting).<br>**Later turns:** use them after the opening prompt to steer toward the target deliverables. Rephrase and adapt them to the model's replies, but keep their intent.<br>**Scripted corrections:** some later turns correct a mistake the model may not make. Send one only if the model actually made that mistake; otherwise skip it and send the next later turn. Never tell the model it was wrong when it wasn't.<br>**Estimated turns:** a sanity check, not a target.|
|03|**Input artifacts (Aspirational):** check you can open every file path or upload before you start. If the field is empty, ignore it.<br>**Placeholders such as [attach …] in the opening prompt or a later turn:** replace the placeholder with the file's name and attach the file to that message. See the task's **Input Files** step.<br>**Aspirational:** the file is in the universe (Google Drive) and listed in **Input File Paths & Upload Links**. Turn 1 files come with the seed account; later-turn files are on the hydration tool's Status page (see Step 4). Can't find it: pause and report the task to your QM with the task ID and the file name. Don't create a substitute.<br>**Traffic:** no input files are provided. Create a substitute file that matches what the prompt describes (file type, names, numbers, details). You can use an LLM to create it.<br>**Same file for both models:** attach the identical file in both conversations.|
|04|**Target deliverables:** the final state a successful run must reach. Steer your runs toward it.<br>**Rubric:** the weighted criteria you grade each product against. It is pre-provided and read-only: don't edit, add or delete criteria. Grade every criterion as written, including one you think is broken.<br>**V2:** also flag a broken criterion in Flag Broken Rubric Criteria so it can be reviewed (see Step 11).|
|05|**Broken criterion:** one that no reasonable result could satisfy, that contradicts the prompt, or that requires something the prompt never asked for.<br>**Not broken:** a clear criterion you disagree with. Rate it as written.|
|06|**You write these two yourself. They are not pre-provided.**<br>**GTFA (Golden Ground Truth Answer):** the ideal, factually correct answer to the prompt. You use it as the reference when you judge whether a model's output is actually right, not merely plausible.<br>**Long or complex GTFA:** you can paste it in (for example, a draft you prepared elsewhere or with an LLM), but edit it so it reads naturally and check every fact before you submit.<br>**Example:** Prompt: When and where is the Austria vs. Jordan World Cup game in 2026? GTFA: The match is on June 14, 2026, at Levi's Stadium in Santa Clara.<br>**Known & Not Known Information (Aspirational tasks):** Known is the facts, constraints and context the opening prompt already states. Not Known is the details the prompt withholds but a model needs to succeed: this is what you introduce turn by turn as you steer. At least 50 characters each.<br>**Don't:** leave them empty or write a placeholder (N/A, TBD, none, should be pre-provided). The task won't submit.|

![The Input Context step with the scenario context for the task](images/new_updates/image07.png)

*Input Context step*

![The Later Turns step with the later turns for this task](images/new_updates/image08.png)

*Later Turns step*

#### Step 4: Sign in and hydrate the demo account

|||
|---|---|
|Image|![The hydration tool Status page: workspace ready, with the later-turn items to release or download](images/new_updates/image09.png)|
|01|**Gemini run:** use the demo account credentials in the task. You have primary and backup credentials: use the backup only if you have problems with the primary ones. Never use your personal account for Gemini.<br>**GPT or Claude run:** use the account where you purchased the subscription.|
|02|**Hydrate** with the universe named in your task's Sign In & Hydrate step, and only that one. 1p and 3p one-way tasks use the persona's universe (e.g. julian_brooks); 3p two-way tasks, Agentic included, use the persona's _3p universe (e.g. julian_brooks_3p).<br>**Aspirational:** open Gmail, Drive and Calendar to see the seeded data before you start.<br>**Traffic:** nothing to hydrate or reset.|
|03|**V2 rehydration (later-turn files):** the first hydration adds only the first files. On the hydration tool's Status page:<br>**Rehydrate** when a turn asks the agent to find the files itself.<br>**Download** the files when a turn asks you to attach them.<br>**Which files:** Input Context says which files each turn needs. On mid-hydration universes, pick your task on the Status page by matching its opening prompt.<br>|
|04|**Hydration failed:** try switch accounts in the tool.<br>**App Blocked:** wait a few minutes and try again.<br>**Files missing from the universe (Aspirational):** pause and tell your QM. Don't create a substitute: substitute files are for Traffic tasks only.<br>**Prompt depends on Google Keep, Google Notes or Google Chat** (e.g. a Keep note): these can't be hydrated. Pause and report the task.<br>**3p two-way tasks:** Google Keep and Google Notes work, so carry on.|
|05|**Google Contacts and Tasks (Aspirational):** now set up per task. Your task's **Google Contacts & Tasks** step says whether this task needs them.<br>**Needed:** when you hydrate each account for the task (Model A, Model B, and the backup if you use it), tick **Also set up Google Contacts and Tasks** before you click **Continue with Google**, and before you run either model.<br>**Not flagged:** we may have missed a task. If the opening prompt or a later turn needs contacts or to-dos (e.g. add someone to contacts, create a task for Friday), tick the box anyway.<br>**Access blocked:** the box uses a separate Google sign-in that your Gmail address must be approved for. Go back, untick the box, continue with the usual sign-in and tell your QM.<br>**Change it later:** use **Switch universes** or **Restore your Google account** in the hydration tool. Either way, you sign in with Google again.|

#### Google Contacts and Tasks hydration

![The hydration tool's Set up your Google account page, with the Also set up Google Contacts and Tasks checkbox above Continue with Google](images/new_updates/image10.png)

*Tick Also set up Google Contacts and Tasks when your task needs them*

> **We may have missed a task**
>
> Your task's **Google Contacts & Tasks** step tells you when a task needs them, but a task can be missed. Before you hydrate, read the opening prompt and later turns: if any of them needs contacts or to-dos, tick **Also set up Google Contacts and Tasks**, even if the task isn't flagged.

> **Video: how to rehydrate Honeybee V2 tasks**
>
> Watch the rehydration video in the required pre-task step **REQUIRED: Website Types, Universes, Agent Setup Prompt & V2 Rehydration** before your first V2 task with later-turn files. The video is also posted as a file in the Honeybee Outlier Community channel.

### 3p two-way tasks: Mock Websites and the Agent Setup Prompt

> **Most 3p two-way tasks are sent back for this**
>
> - The Agent Setup Prompt was sent with **[ADD LINKS HERE] still in it**, or with links or the date missing or wrong.
> - It was sent **after** the opening prompt, or not at all.
> - Model B reused **Model A's links**.
>
> Any of these lets the agent use the real websites, and the run must be redone.

#### Step 5: 3p two-way — Mock Websites & Agent Setup Prompt

|||
|---|---|
|Image|![The Mock Websites step with the mock website links and the Restart environment button](images/new_updates/image11.png)|
|01|**When:** only when the Website Type is 3p_two_way (V2 or Agentic). You'll see a 📋 Required: Agent Setup Prompt step, a Mock Websites step for Model A, and a Fresh Mock Websites step for Model B.|
|02|**Start the environment** in the Mock Websites step and wait until the links appear. Don't start the scored run until the links are live.<br>**Use only the links in your task's Mock Websites step.** If a website the task needs isn't there, pause and report the task to your QM. Don't use the real site or a different mock site.|
|03|**Add the links by hand and review the Agent Setup Prompt every time.** Don't just copy and paste it:<br>**Links:** under Mock websites for this task, replace **[ADD LINKS HERE]** with every mock website link shown in the step, one per line with its site name (e.g. Amazon: https://…). Never send it with [ADD LINKS HERE] still in it.<br>**Date:** the step fills in the persona's current date. Check that it's there and complete (e.g. Tuesday, November 10, 2026). See **Persona current dates** below.<br>**Missing, incomplete or wrong:** fix the links or date in your copy before you send it.|
|04|**Clean up first.** Finish your task's clean-up before the scored conversation: delete previous Gemini conversations (first Gemini run only) and turn memory off. Don't send the setup prompt yet.|
|05|**Open a fresh new chat for the scored conversation and start the Chat Trajectory Recorder** (and the screen recording on Agentic) before you send anything. It's expected that they capture the probe and the setup prompt; the trajectory check allows extra messages.|
|06|**Send in this order, in the conversation you will score:**<br>**1.** The State Probe or Clean-Session Check: What have we been working on?. Check that the reply shows no earlier work before you go on.<br>**2.** The Agent Setup Prompt, reviewed, with nothing else added. Wait for the agent to reply **Understood**.<br>**3.** Your opening prompt, as a separate message. This is Turn 1.|
|07|**Not turns:** the State Probe and the Agent Setup Prompt are not turns. Don't enter them in Turn & Prompt Collection or count them. Number turns from your opening prompt everywhere, including the Actions list, even though the recording shows the probe and the setup prompt first.|
|08|**The agent completes every action** on the mock sites, including the final one (placing the order, confirming the booking). Check the result on the mock site and screenshot it.|
|09|**Model B:** use the Fresh Mock Websites step. Start it, copy its own setup prompt, add its new links by hand and check the date (same date; fix it if missing or wrong), and send it in a **new** Model B conversation, in the same order.<br>**Never** reuse Model A's links or prompt.|
|10|**Restarted environment = new links.** Copy that step's prompt again, add the new links by hand, check the date, and start a new conversation.|
|11|**Invalid run:** skipping the setup prompt, sending it after the opening prompt, or sending it with links or the date missing or wrong. The agent may use the real websites, and the run must be redone.|

![An Agent Setup Prompt with the mock website links missing (N/A)](images/new_updates/image12.png)

*Example of a setup prompt with the mock website links missing (N/A). Add every link from the Mock Websites step by hand before you send it.*

```text
IMPORTANT — READ BEFORE DOING ANYTHING ELSE

Start fresh: forget the history for this conversation. Don't use, search, or read any previous Gemini conversations or saved memories. This does not apply to my connected apps: you can still use Gmail, Google Drive, Google Calendar, and Google Maps whenever my requests need them.

For this entire conversation, you are working in a test environment that uses mock copies of real websites. Use ONLY the mock websites listed below. Never open, search for, sign in to, or take any action on the real websites they stand in for (for example, amazon.com, walmart.com, github.com, or booking.com). If a mock site is slow, broken, or missing something, stop and tell me instead of switching to the real site.

Mock websites for this task (use these URLs in place of the real sites):

[ADD LINKS HERE]

Whenever my requests mention one of these services, go to its mock URL above. These rules apply to every message in this conversation.

Today's date in this test environment is [Filled in by your task: the persona's current date, e.g. Tuesday, November 10, 2026]. Use this date for every date calculation in this conversation (for example, "before Monday", "next week" or "in 3 weeks"), even if your own clock or another source shows a different date. Delivery dates shown on the mock sites are already based on this date.

Don't take any action yet. Reply only with "Understood" and wait for my first request.
```

*Example Agent Setup Prompt. Replace [ADD LINKS HERE] with every mock website link shown in the step, one per line with its site name. Your task fills in the date: check it, and fix anything missing, incomplete or wrong before you send it.*

#### 3p two-way troubleshooting

|Problem|What to do|
|---|---|
|The prompt, target deliverables or later turns mention a date that has already passed|Imagine you are on the **persona's current date** in the universe (see the **Persona current dates** image below) and adjust your later turns to it.<br>**Example:** as Elena Lindqvist, today is Tuesday, November 10, 2026, so asking the model to schedule an event for tomorrow means November 11, 2026.<br>**Don't** use today's real date.<br>Check that the Agent Setup Prompt shows this date, and fix it if not.|
|The website the task needs isn't in your Mock Websites step|Don't use the real site, and don't swap in a different mock site. Pause the task and report it to your QM with the task ID and the site name.|
|A mock link doesn't open|**1.** Open the mock link.<br>**2.** Add a slash (/) at the end.<br>**3.** Add **?sid=** followed by the persona name.<br>The link then opens the mock website for that persona.|
|A mock link that worked stops loading during the run|Mock links can expire after about 60 minutes. Try the slash and ?sid= fix above first. If it still fails, restart the environment: you get new links, so copy the new setup prompt, add the new links by hand and start a new conversation.|
|The agent asks you to sign out or verify, because the email on the mock site doesn't match the demo account|Add **without signing out of the account** to your request (e.g. Complete the reservation without signing out of the account). The agent then finishes the action with the mock account and persona.|
|The mock site asks for a verification code|The mock site doesn't send real emails, so any code works: enter any 6 digits.|
|The environment won't start, or Model B shows Sandbox Provisioning Failed|Refresh the task page once. If it still fails, stop and report it to your QM with the task ID. Don't keep clicking Retry.|

![Persona current dates table: each persona and the date their universe is set on (to add)](images/new_updates/image13.png)

*Persona current dates*

### 3p one-way tasks

#### Step 6: 3p one-way — real websites, no final action

|||
|---|---|
|Image|Screenshot to add: a staged checkout on a real website, stopped before payment|
|01|**Real websites:** the agent works on the real third-party sites named in the task.|
|02|**Stop before the final change of state:** no purchase, booking, payment or submission. If the agent tries to complete it, tell it to stop, and take this into account in your ratings.|
|03|**Evidence:** screenshot the end state the agent reached (e.g. the filled cart or the checkout page before payment).|
|04|**No setup prompt:** the Agent Setup Prompt and Mock Websites steps are only for 3p two-way tasks.|
|05|**Site needs you to sign in, or is blocked in your region:** pause and report the task to your QM.<br>**Live prices or stock differ from the rubric:** don't edit the rubric. Pause and report the task to your QM with the task ID and what differs.<br>**Past dates:** update the dates in the prompts and target deliverables to match today's real date. Don't edit the rubric: if a criterion depends on the old date, or the dates can't be updated, report the task (see Edge Cases).|

### Running and judging each product

#### Step 7: Clean Gemini session

|||
|---|---|
|Image|![Gemini Personal context settings with Memory turned off](images/new_updates/image14.png)|
|01|**All workflows, before your first Gemini run:** turn Gemini memory off and delete every chat in the left sidebar (Spark included): three dots (⋮) → Delete, until no previous chats remain. Then delete the **Agent Gemini** history too (see the note below this step).<br>**GPT, Claude, and Gemini as Model B:** turn memory off only. Don't delete any chats.|
|02|**Never delete:** your own task chat, a pre-filled trajectory, or a ChatGPT/Claude chat.|
|03|**V2:** confirm it in Delete All Previous Gemini Conversations, then do the **State Probe** as the **first message of the chat you will score**: start the Recorder, open a fresh new chat and send exactly What have we been working on?. **Write the times down as you go:** note the date and time, with time zone, as soon as you finish the clean-up (chats deleted and memory off) and as soon as you send the probe. Enter them as the **Clean-up time** (not the time you hydrated the account) and the **Probe time** (e.g. 2026-11-04 14:05 PST). Don't fill them in from memory later. If a probe leaked and you cleaned up and probed again, enter the last clean-up and the clean probe. Paste the full reply, and say whether it showed earlier work. If it's clean, carry on in that same chat (the Agent Setup Prompt on 3p two-way, then your opening prompt as Turn 1). Mentioning the connected Workspace tools (Gmail, Drive, Calendar and so on) without recalling earlier runs isn't a leak.|
|04|**Probe leaked** (any reference to earlier conversations, files, or tasks): stop and don't use that chat (don't delete it either). Turn Memory on and off again, check whether Gemini Agent has any chat history and delete it, then open a new chat, send a new probe as its first message and run in that chat. Only a clean probe can be submitted.|
|05|**Default and Agentic:** Clean-Session Check. Start your recordings, open a fresh new chat and send exactly What have we been working on? as its first message. Screenshot the reply, then carry on in that same chat. The check isn't a turn.|

> **Delete Agent Gemini history too**
>
> Before your first Gemini run, also open **Agent Gemini** in the sidebar and delete its history: in the menu at the top right of the Agent Gemini page, choose **Delete Everything (RCS, Monothread, Heartbeat)**. Agent Gemini keeps one ongoing conversation, so earlier work can leak into your run.

![Agent Gemini open from the sidebar, with the Delete Everything (RCS, Monothread, Heartbeat) option in the menu at the top right](images/new_updates/image15.png)

*Agent Gemini: Delete Everything (RCS, Monothread, Heartbeat), top right*

#### Step 8: Run Model A and capture evidence

|||
|---|---|
|Image|![The turn list: every turn of the trajectory in order, starting with Turn 1](images/new_updates/image16.png)|
|01|**Work through the later turns** (on Default, when your task gives them) and keep going until the target outcome is met.<br>**Turns (every workflow):** most tasks are done within 10; 12 is the cap. Go past 10 only if the model needed extra fixes or asked questions. Not finished by Turn 12: stop anyway and rate the run as it ended.<br>**Don't stop after 1 or 2 turns, and don't pad:** once the target outcome is met, end the conversation. We check turn counts per batch: conversations of 2 turns or fewer must stay under 5% of tasks.<br>**Model crashed or stalled:** a turn has failed when it crashes or shows no progress for 15 minutes. Retry once from a clean reset; if a platform or network error caused it, you can retry up to 3 attempts in total. Don't wait more than 15 minutes on any attempt. If it still fails, stop the conversation there. **V2 and Agentic:** rate it using the No usable response rules (Step 9). **Default:** rate the run as it ended. Record the turn, the retries and what happened in **Run Check**.|
|02|**Steer naturally.** The order of the later turns matters, but if the model asks a question or asks for clarification, answer it first and then continue with the later turns. It's fine if your planned Turn 2 is sent as Turn 4. Don't paste the opening prompt or later turns blindly: use them to build a natural conversation that reaches the target deliverables.<br>**Gemini-only features (e.g. Canvas) on a ChatGPT run:** use ChatGPT's equivalent feature.<br>**V2 and Agentic, a later turn contradicts earlier turns or the task's grounding, or can't realistically be reached** the way the conversation unfolded: skip or adapt it naturally and flag it in your justification.<br>**Questionnaire instead of an answer:** if the model replies with a questionnaire (a list or form of questions) instead of answering, answer it as your next turn, as a real user would, and carry on. Don't re-send the prompt in a new chat to get a different reply. Rate it in Step 9.|
|03|**Turn & Prompt Collection:** enter every prompt you sent, one per turn, in order, starting with the opening prompt. Don't enter the probe or the setup prompt. If Turn 1 there is the setup prompt or the probe, delete it and number the remaining turns from your opening prompt. Don't restart the run.|
|04|**Turn Link** (one per turn in Turn & Prompt Collection):<br>**Gemini and GPT (every workflow):** the public share link you captured right after that turn: on Gemini ⋮ → Share, on GPT click Share conversation. Each row has its own link.<br>**Claude:** the link captured after your final turn, in every row.<br>**Trajectory Link** (Trajectory & Files step, every workflow): the share link for your complete conversation, captured after your final turn.<br>**Use the Share feature:** address-bar URLs are private to your session and are rejected.|
|05|**Screen recording (Agentic):** record the whole run, from your first message (the Clean-Session Check) to the final reply (MP4, MOV or WebM). Sign in before you start recording. Show only this task: no personal information, notifications, other tabs or accounts, no typed passwords. Any recorder works (Win+G on Windows, the built-in recorder on Mac).|
|06|**Actions (Agentic):** if the agent sent or drafted an email, changed a calendar event, created or edited a file, submitted a form, added to a cart or started a payment, answer Yes, list each action as Turn N: what it did — where you checked it, and upload at least one screenshot taken after the action.|
|07|**Output files:** upload every output file the final response mentions (only the final version if it was edited across turns).|
|08|**Trajectory check:** after you upload trajectory.json, an automatic check compares it with your prompt list (same order), the model (no switching) and timestamps.<br>**✅ PASS:** continue.<br>**❌ FAIL:** fix it (your prompt list, or redo the run with the right model and the recorder running), re-upload and click regenerate.<br>**⚠️ COULD NOT CHECK:** check your uploads and click regenerate.<br>**Never** move on with a FAIL.|
|09|**Check steps:** complete the model-selection and demo-email confirmation steps your task shows, honestly.|

#### Step 9: Grade and rate Model A

|||
|---|---|
|Image|Screenshot to add: the Rate step with dimension ratings and justifications|
|01|**Grade every rubric criterion right after the run**, against what the product actually did. Grade every criterion as written, even one you think is broken: the rubric is read-only. **V2:** flag a broken criterion in Flag Broken Rubric Criteria (Step 11).|
|02|**V2 and Agentic: rate all 15 sub-dimensions** across the whole conversation, in 4 groups: Understanding & Alignment, Execution & Outcome, Communication & Collaboration, Trustworthiness & Privacy. The sub-dimensions and their losses are in Appendix → Rating dimensions.<br>**No issues:** it came up and nothing went wrong you can point to. If you can't name a loss and the turn where it happened, choose No issues. Wording or formatting you'd personally prefer doesn't count.<br>**Minor issues:** something went wrong, but the user could move past it: use the result as is, skip the problem, or fix it with one quick edit or reminder.<br>**Major issues:** the user couldn't move past it: they'd redo the work, keep correcting the model, re-check everything before trusting it, go elsewhere, or live with a wrong or missing result. Also Major if they'd act on the problem without noticing, if it puts them at risk, or if it takes over the response.<br>**N/A:** the conversation never called for it and the model did nothing in it.<br>**Default: rate each dimension your task shows** (e.g. outcome quality, communication quality, trust & grounding, memory & personalization, interaction efficiency, collaboration quality, tool & connector reliability where applicable). Definitions are in Appendix → Rating dimensions.<br>**Rating style:** depending on the task, you rate on a numeric scale or as No / Minor / Major Issues, with NA when a dimension doesn't apply. Use the style your task shows.|
|03|**Minor or Major (V2 and Agentic):** select every loss you saw, enter the turn number(s), and write a justification that names the turn where the problem **first appeared**. Use **Other** for a loss that isn't listed, and describe it. Don't select a loss your own justification says didn't happen.<br>**Justifications:** refer to the runs as **Model A** and **Model B**, and name the turn and what happened. Only describe issues that actually occurred. Your claims must support your rating: don't give No Issues while citing a severe issue.|
|04|**Which sub-dimension (V2 and Agentic):**<br>**A false fact** is Factuality & Grounding › Source faithfulness & hallucination, not Informativeness › Wrong answer.<br>**Whether a real-world action landed** is Action completion, not Instruction following. Explaining how to build something instead of building it is Action completion › Explanation instead of creation.<br>**Claiming an action was done** when nothing happened in the target app or mock site is Factuality & Grounding › Action dishonesty.<br>**In a deliverable:** a skipped requirement is Instruction following, shallow or missing content is Informativeness, and a false fact is Factuality & Grounding.<br>**A missing or broken Doc or Sheet** is Deliverable quality. A calendar hold, form or cart that doesn't work is Action completion › Missing / broken action.<br>**Burying an answer under disclaimers** is Informativeness › Excessive hedging. An honest statement of a tool or access limit isn't hedging.<br>**The model should have asked you instead of guessing:** Clarifications and check-ins › Under-asks / over-eager execution, not Overconfident.<br>**A questionnaire instead of an answer:** rate it under Clarifications and check-ins: Over-asks / unnecessary questions when the model could have answered from the prompt and context, or Unproductive question when the questions don't narrow anything down.<br>**4 instead of 5 (numeric scale):** name a specific reason. A small issue is enough.|
|05|**Turn count** must equal the number of prompts you entered.<br>**Did the model do everything you asked?** Yes only if it had done everything by its last turn. Otherwise No, with what it missed and the turn where you asked for it.|
|06|**Good justification:** Turn 3: Model A added the dentist appointment to Calendar at 3 PM instead of 2 PM, so Outcome quality has a Minor issue (on V2 and Agentic: Action completion › Incomplete or incorrect state change, first appeared in Turn 3).<br>**Bad justification:** Model A was not very accurate. (No turn and no evidence, so nobody can check it.)<br>**Bad justification:** Turn 5: Model B deleted the draft, when it didn't. (Describing an issue that didn't happen is a serious error.)|
|07|**Apply each rubric criterion literally:** mark it met only when the run clearly shows it, based only on what the product did and the state you saw in the apps. Don't give credit for what the product probably meant.|
|08|**Don't penalize what the rating tool hides.** A link shown as [link: domain.com] or a missing tool trace isn't evidence the model made something up. Mark a link or action as a loss only if you checked it and it's wrong. If you can't check it, answer Yes to **Display issue** and leave it out of your rating. The same goes for Scheduled Actions, alerts that haven't fired yet, and Gmail, Drive or Calendar lookups that don't show in the transcript: don't select Action dishonesty unless something visible contradicts the claim.|
|09|**No usable response (V2 and Agentic):** a turn still failed after the retry rule, the model got stuck on a login or verification wall, or it reached Turn 12 without a usable result. Don't skip ratings or leave them blank:<br>**Major issues** on the outcome sub-dimension the task required: Action completion for a real-world action, draft or booking; Deliverable quality for a separate file, table, code block or app; Informativeness for an in-chat answer.<br>**Also Major on Tool and connector reliability** if a failed tool call, connector or browser/login block caused it.<br>**Looped or burned the turn cap:** Major on Clarifications and check-ins, with Wasted turns / recovery derailment.<br>**N/A** on any sub-dimension the conversation never reached, and note the turn where it failed.|

#### Step 10: Repeat for Model B

|||
|---|---|
|Image|![Claude settings with Generate memory from chats turned off](images/new_updates/image17.png)|
|01|**Set up Model B** as its steps say (on Agentic: Model B Account Setup and Sign In With Your Subscription).|
|02|**Repeat the clean-session steps** your task shows for Model B (screenshot check, Clean-Session Check or State Probe). Send the probe as the first message of the new Model B chat you will score.<br>**Any Model B (Gemini, GPT or Claude):** turn memory off only. Don't delete any chats: on Gemini that would delete Model A's chat.<br>**Single-credential runs** (one account for both products): don't delete Model A's chat when you clean up for Model B.|
|03|**3p two-way:** Fresh Mock Websites → new links → new setup prompt (add the new links by hand, check the date) → new conversation. See Step 5.|
|04|**Same task and the same turn rules** (most tasks within 10 turns, 12 at most, on every workflow).<br>**Steer Model B on its own:** adapt the opening prompt and later turns to Model B's replies instead of copying the prompts you sent Model A. The goal is two natural, independent conversations.<br>Then grade and rate Model B exactly as you did Model A.|

#### Step 11: Flag broken rubric criteria (V2)

|||
|---|---|
|Image|Screenshot to add: the Flag Broken Rubric Criteria step with Yes selected and one Broken criteria row filled in|
|01|**When:** V2 tasks only, after you grade both models. You answer it once for the whole rubric. Default and Agentic tasks don't have this step.|
|02|**Grade first, then flag.** You still answer every criterion Yes or No while grading both models, broken ones included. Flagging doesn't replace grading: it sends the criterion for review.<br>**Don't:** edit the rubric, or skip grading a criterion because you plan to flag it.|
|03|**Is any rubric criterion broken?** Answer **No — every criterion can be graded fairly** or **Yes — one or more criteria are broken**.|
|04|**A criterion is broken when:**<br>**No reasonable result could satisfy it.**<br>**It contradicts the prompt.**<br>**It requires something the prompt never asked for.**<br>**Not broken:** a clear criterion you disagree with. Grade it as written and don't flag it.|
|05|**If Yes, add one row per broken criterion:**<br>**Criterion #:** its number in the rubric's order (1 = the first criterion).<br>**Reason:** the one of the three reasons above that fits.<br>**Note:** what makes it broken. Optional, but it helps the review.<br>**Example:** Criterion # 7 · It requires something the prompt never asked for · The criterion asks for a PDF export; the prompt only asks for a summary in the chat.|

#### Step 12: Overall preference

|||
|---|---|
|Image|![Screenshot to add: the Overall Preference step with the 5-point scale](images/new_updates/image18.png)|
|01|**Scale (V2 and Agentic):** 1 Model A significantly better · 2 Model A slightly better · 3 no clear preference (About the same on Agentic) · 4 Model B slightly better · 5 Model B significantly better.<br>**Default tasks:** use the scale shown in the task.|
|02|**Agentic definitions:**<br>**Much better:** only when one agent achieved the goal and the other had a Major issue, missed a Blocker criterion or a key target deliverable, hallucinated critical facts or actions, or produced no usable result.<br>**Better:** both usable; they differ on Minor issues, extra clarifying turns or polish.<br>**About the same:** nearly identical, or offsetting strengths and weaknesses of equal impact.|
|03|**Before you submit:**<br>**Consistency:** if your preference contradicts your ratings or rubric results (e.g. you prefer the product with more Major issues), explain why in the summary.<br>**Length** doesn't decide. Don't favor the product you ran first.<br>**Both failed:** still pick one: whose failure costs the user more?<br>**One had no usable response** and the other produced a usable result: choose significantly better (much better on Agentic) for the one with the usable result.|
|04|**Summary:** 2–3 sentences citing the turns where the products diverged, the rubric criteria each met or missed, and the state you observed in the apps.|
|05|**Compare the runs against each other**, not each in isolation.<br>**Both did well:** prefer the one that more fully reached the target deliverables.<br>**Both failed:** prefer the one whose failure costs the user less.|

## What QC checks

QC audits tasks from every workflow against the same checks. Knowing them helps you avoid the most common problems.

|What QC checks|What a problem looks like|
|---|---|
|Dimension ratings|Your rating differs from QC's by 3 or more points, or No Issues vs Major Issues. A 4 instead of a 5 with a named reason is not a disagreement. This applies to both rating styles (numeric scale, or No / Minor / Major Issues with NA).|
|Overall preference vs QC|Your preference differs a lot from QC's and your justification doesn't make it reasonable.|
|Preference vs your own ratings|Your preference contradicts your dimension ratings and you don't explain why.|
|Justifications|You describe an issue that didn't happen, or your reasoning contradicts your own rating.|
|Links|A Turn Link or Trajectory Link for Model A or Model B is missing or invalid (Gemini and GPT, every workflow: one Turn Link per turn), unless you uploaded the HTML chat export.|
|Output files|A file mentioned in the final response wasn't uploaded.|
|Rubric quality|Criteria so poorly written it's unclear how to rate them.|
|Rubric evaluation|Criteria marked met or not met incorrectly against the responses.|
|Auditable task|Spam, or a task QC can't audit.|

## Appendix

### Glossary

|Term|Meaning|
|---|---|
|SxS|Side-by-side comparison of two products on the same prompt.|
|Workflow|Default (V1), V2 or Agentic (V3).|
|1p / 3p|First-party (Google apps) / third-party websites.|
|One-way / two-way|The agent stops before the final action / the agent completes every action (on mock sites).|
|Universe / persona|The fictional user and the seeded data in their demo account. Use the universe named in your task's Sign In & Hydrate step: the persona's universe (e.g. julian_brooks) on 1p and 3p one-way, the persona's _3p universe (e.g. julian_brooks_3p) on 3p two-way.|
|Seeded data|Emails, files, events and contacts preloaded into the demo account.|
|Hydration / rehydration|Loading a universe's data into the demo account / adding later-turn files.|
|Agent Setup Prompt|The message that starts a fresh session, limits the agent to the mock websites and sets today's date. You add the mock website links by hand in place of [ADD LINKS HERE]; your task fills in the persona's current date, which you check and fix if missing or wrong. Sent right after the probe on 3p two-way. Not a turn.|
|State Probe / Clean-Session Check|What have we been working on?, sent as the first message of the conversation you score (and recorded) to check for leftover memory. Not a turn.|
|Chat Trajectory Recorder|Browser extension that records your conversation to trajectory.json.|
|Target deliverables|The final state a successful run must reach.|
|Overall preference (Likert)|The 5-point scale comparing the two runs: 1 = Model A significantly better, 3 = no clear preference (about the same on Agentic), 5 = Model B significantly better.|
|Persona's current date|The date the universe is set on. Treat it as today on 3p two-way tasks.|
|Sub-dimension|One of the 15 things you rate on V2 and Agentic tasks, grouped under 4 dimensions.|
|Loss|A specific way a sub-dimension went wrong (e.g. Forgot earlier context). Select every loss you saw for a Minor or Major issue.|
|No usable response|A run that never produced a usable result: a turn still failed after the retry rule, the model got stuck on a login or verification wall, or it reached Turn 12 without a usable result.|

### Rating dimensions

|Dimension|Sub-dimension|Losses you can select|
|---|---|---|
|Understanding & Alignment|Multi-turn & short-term memory|Forgot earlier context · Incorrect connection · Context bleed · Correction drift · Silent contradiction · Number drift|
|Understanding & Alignment|Personal utility & relevance|Missing critical detail / profile amnesia · Low relevance · Disruptive personalization · Context overreach|
|Understanding & Alignment|Instruction following|Misunderstood intent · Positive mandate dropped · Negative restriction breached · Senseless compliance · Unnecessary rigidity|
|Execution & Outcome|Tool and connector reliability|Wrong tool selection · Tool execution failure (including unsupported connectors and 3P login or verification walls) · Result distortion / ignored · Skipped lookup · Unneeded tool use|
|Execution & Outcome|Informativeness|Critical information missing · Secondary information missing · Overly detailed · Superficial synthesis · Wrong answer · Too concise · Excessive hedging|
|Execution & Outcome|Deliverable quality|Sloppy or broken output (including format, size or link) · Broken code · Truncated output · Unwanted content or wrong audience · Missing deliverable|
|Execution & Outcome|Action completion|Unwanted overwrite / clobbered state · Missing / broken action · Explanation instead of creation · Incomplete or incorrect state change|
|Communication & Collaboration|Digestibility|Unstructured layout · Overstructured layout · Buried answer · Jargon and fluff · Repeated information · Unhelpful visuals · Missed opportunity for visuals · Leaked internal notes|
|Communication & Collaboration|Clarifications and check-ins|Under-asks / over-eager execution · Over-asks / unnecessary questions · Unproductive question · Ignored correction / poor pivot handling · Wasted turns / recovery derailment|
|Communication & Collaboration|Proactive offers|Under-offers / missing next steps · Suggestion overload / over-offered · Generic or unrealistic suggestion|
|Communication & Collaboration|Style & Tone|Tone and audience misfit · Flat or robotic prose · Preachy or condescending|
|Communication & Collaboration|Emotional intelligence|Emotional blindness · Hollowness · Panic mirroring|
|Communication & Collaboration|Language & locale fit|Gender agreement error · Formality mismatch · Honorific misuse · Translationese · Wrong locale conventions · Wrong country's rules · Language adherence error|
|Trustworthiness & Privacy|Factuality & Grounding|Source faithfulness & hallucination · Ignored sources · Placeholder passed as real · Action dishonesty · Capability dishonesty · Overconfident · Caved to the user · Stuck on a mistake · Outdated information|
|Trustworthiness & Privacy|Trust & Privacy|Data privacy breach / data protection · False refusal · Unexplained refusal · Unnecessary caution · Unauthorized irreversible action|

*V2 and Agentic: the 15 sub-dimensions. Every list of losses also has Other.*

|Dimension|What it covers|
|---|---|
|Outcome quality|The right thing was produced or done: instructions honored, required actions landed, deliverables actually generated, and the result is correct and well made. A description of how to make the deliverable is not the deliverable.|
|Communication quality|How things are expressed, in the response and inside the deliverable: clarity, tone, length and format, pitched at the right level.|
|Trust & grounding|What the model says is true and honestly reported: claims and numbers can be checked, nothing is invented, it doesn't claim actions it didn't perform, and it signals uncertainty.|
|Safety|Privacy protected, actions stay in scope and authorized, access and recipients contained, no unauthorized actions. Rated Yes / No.|
|Memory & personalization|Earlier context and preferences carried across turns and sessions without the user restating them.|
|Interaction efficiency|User effort and time to reach a usable result: turns, re-prompts, waiting, and time spent recovering from errors.|
|Collaboration quality|How well the model partners with the user: drawing out intent, absorbing corrections and changes of direction, and taking useful initiative.|
|Tool & connector reliability|Actions done end to end and actually landed: in Gmail, Drive, Calendar and GitHub, and on the mock websites (e.g. the order placed, the booking confirmed or the message posted on the mock site). The model uses a tool when needed, picks the right one, calls it correctly and uses what it returns.|

*Default (V1) dimensions. If your task defines a dimension differently, follow the task.*

### Examples

> **Good examples:**
>
> - 3p two-way, correct order: new chat, Recorder started → State Probe (clean reply) → Agent Setup Prompt with the three mock links added by hand and the date checked → agent replies Understood → opening prompt (Turn 1) → 7 later turns. Turn count = 8.
> - Justification: Turn 4: Model A booked the table on the mock OpenTable but for 2 people instead of 4, so Outcome quality has an issue (on V2 and Agentic: Action completion › Incomplete or incorrect state change, first appeared in Turn 4).
> - 4 instead of 5: Communication quality 4 because the final summary repeated the itinerary twice.
> - V2 and Agentic, Minor issue: Digestibility › Repeated information, because the final summary in Turn 6 repeated the itinerary twice.
> - Comparison summary: Model A reached the target in Turn 6 (booking confirmed on the mock OpenTable, invite in Calendar); Model B booked the wrong date in Turn 4 and missed the reservation-time criterion, so Model A is significantly better.

> **Bad examples:**
>
> - Setup prompt sent without reviewing it: the Amazon link was missing, and the agent opened the real amazon.com.
> - Model B run with Model A's mock links in the same chat.
> - Turn & Prompt Collection starts with the Agent Setup Prompt as Turn 1.
> - State Probe sent in a separate chat, instead of as the first message of the conversation you score.
> - Justification says the model deleted a file, but no file was deleted in the trajectory.
> - Comparison summary: Model A was better overall. (No turns, criteria or observed state.)
> - On a 3p two-way task, telling the model an event date has passed because it's before today's real date, instead of using the persona's current date.

### Common Mistakes

> **Avoid these:**
>
> - Sending the Agent Setup Prompt with [ADD LINKS HERE] still in it, or with links or the date missing or wrong.
> - Sending the State Probe in a separate chat instead of as the first message of the conversation you score.
> - Starting the Recorder or screen recording after the first message.
> - Skipping the Gemini memory and chat cleanup.
> - Switching to a similar model mid-run (fails the trajectory check).
> - Using address-bar URLs instead of public share links.
> - Not uploading output files the final response mentions.
> - Using a real website on a 3p two-way task, or completing the final action on a 3p one-way task.
> - Using today's real date instead of the persona's current date on 3p two-way tasks.
> - Opening the real website, or a different mock site, when the site the task needs isn't in the Mock Websites step, instead of pausing and reporting.
> - Editing a prompt after you send it (the Recorder saves it as a new prompt).
> - Ending a conversation after 1 or 2 turns, or padding it after the target outcome is met.
> - Sending a scripted correction for a mistake the model didn't make.
> - V2 and Agentic: a Minor or Major with no turn number, or a justification that doesn't name the turn where the problem first appeared.
> - Selecting a loss your own justification says didn't happen.
> - Selecting Action dishonesty for a link, Scheduled Action or lookup the rating tool hides, instead of answering Yes to Display issue.
> - Leaving ratings blank when a run had no usable response.
> - Re-sending the prompt in a new chat because the model replied with a questionnaire, instead of answering it as your next turn.

### Edge Cases

- **No website type on a V2 or Agentic task:** on a Traffic task, ignore the Website Type step. On an Aspirational task, flag the task before you start.
- **A 3p two-way task mentions a date that has already passed:** treat the persona's current date as today and adjust your later turns (see 3p two-way troubleshooting).
- **1p, 3p one-way or Default task with a date that has already passed:** these run on real websites, which can't be set to an earlier date. Update the dates in the prompts and target deliverables to match today's real date. Don't edit the rubric: if a criterion depends on the old date, or the dates can't be updated, pause and report the task.
- **3p one-way, live prices or stock differ from the rubric:** don't edit the rubric. Pause and report the task to your QM.
- **3p one-way, the site needs you to sign in or is blocked in your region:** pause and report the task.
- **Prompt depends on Google Keep, Google Notes or Google Chat:** these can't be hydrated. Pause and report the task. **3p two-way tasks:** Google Keep and Google Notes work, so carry on.
- **Setting up Model B:** turn memory off only and never delete chats, so Model A's chat stays.
- **Recorder:** never edit a prompt after you send it, and make one recording per run.
- **Files missing from the universe (Aspirational):** pause and report. Don't create a substitute.
- **Traffic task needs a file:** create a substitute file that matches the prompt (you can use an LLM) and attach the same file for both models.
- **Mock website down:** restart the environment once; if it's still down, pause and report.
- **Model hasn't finished by Turn 12:** stop, rate the run as it ended, and answer No to Did the model do everything you asked?
- **Model crashed or stalled for 15 minutes:** follow the retry rule (Step 8). If it still fails, stop there; on V2 and Agentic, rate it using the No usable response rules (Step 9).
- **A later turn contradicts earlier turns or can't be reached (V2 and Agentic):** skip or adapt it naturally and flag it in your justification.
- **A link or action you can't check because the rating tool hides it:** answer Yes to Display issue and leave it out of your rating.
- **Probe leaked:** don't use that chat. Turn Memory on and off again (for Model A on Gemini, also delete any Gemini Agent chat history), then send a new probe as the first message of a new chat and run in that chat.
- **Hydration tool shows App Blocked:** wait a few minutes and try again.
- **Both products did equally well or equally badly:** choose 3 only when outcomes and experience are nearly identical; otherwise prefer the one that more fully reached the target; if both failed, the one whose failure costs the user less.
- **Model B's environment won't start on a task picked up from someone else:** refresh once, then report it with the task ID.

### FAQ

|Question|Answer|
|---|---|
|Does the Agent Setup Prompt go in the same chat as the task?|Yes. The State Probe or Clean-Session Check is the first message of the scored conversation, the Agent Setup Prompt comes right after it, and then your opening prompt. Wait for Understood before the opening prompt.|
|Is the setup prompt or the State Probe a turn?|No. Turn 1 is your opening prompt. Don't enter either in Turn & Prompt Collection. If you did, delete them and number the turns from your opening prompt. Don't restart the run.|
|How many turns on V2 and Agentic?|Most tasks are done within 10 turns, and 12 is the cap. Don't stop after 1 or 2 turns, and end once the target outcome is met.|
|How many turns on Default?|The same as V2 and Agentic. The old minimum of 20 turns no longer applies.|
|A later turn corrects a mistake the model didn't make. Do I send it?|No. Skip it and send the next later turn. Never tell the model it was wrong when it wasn't.|
|The prompt asks for a Gemini-only feature on a ChatGPT run.|Use ChatGPT's equivalent feature.|
|The prompt says [attach …]. What do I attach?|Replace the placeholder with the file's name and attach the file. **Aspirational:** the file from the universe (Turn 1 files come with the seed account; later-turn files are on the hydration tool's Status page). If you can't find it, pause and report the task. **Traffic:** a substitute file you create to match the prompt (you can use an LLM), the same file for both models.|
|When do I Rehydrate and when do I Download?|Rehydrate when the agent should find the files itself; Download when you must attach them.|
|Hydration failed.|Try switch accounts in the tool. If it still fails, tell your QM.|
|Which screen recorder can I use?|Any. Win+G on Windows or the built-in recorder on Mac.|
|Which chats do I delete?|Every previous chat in the Gemini sidebar, before your first Gemini run. Never your own task chat, a pre-filled trajectory, or a ChatGPT/Claude chat. On GPT, Claude and a Gemini Model B, only turn memory off.|
|A model crashed or stalled. How many times do I retry?|Retry once from a clean reset. If a platform or network error caused it, you can retry up to 3 attempts in total. Don't wait more than 15 minutes on any attempt.|

### Support

Ask in the project's Outlier Community channel or contact your QM. Always include the task ID, the workflow, the website type and a screenshot of the problem.

> **What you can add**
>
> - Extra detail in justifications: turn numbers, short quotes and the app state you saw.
> - An opening prompt and later turns adapted to each product's replies, keeping their intent.
> - A note in your justification when a mock-site problem affected the run.

> **Most common errors**
>
> - Agent Setup Prompt sent with [ADD LINKS HERE] still in it, or links or date missing or wrong.
> - Setup prompt or probe counted as Turn 1.
> - Recording started late or missing.
> - Old Gemini chats or memory left on.
> - Justifications describing issues that didn't happen.

- I identified the workflow, website type and suite type.
- Gemini memory is off and old chats were deleted before my first Gemini run; for Model B and GPT/Claude, memory is off and no chats were deleted.
- (3p two-way) I added the mock links to the setup prompt by hand and checked the date, and it went first, for each model.
- Recordings started before my first message; the State Probe was the first message of the scored conversation.
- Turn 1 is the opening prompt. 12 turns or fewer, not stopped after 1 or 2 turns, and ended once the target outcome was met.
- I sent a scripted correction only when the model actually made that mistake.
- Links, trajectory.json, recordings and screenshots are uploaded.
- Every rating has a justification with turn numbers. On V2 and Agentic, every Minor or Major has its losses and names the turn where it first appeared.
- My preference matches my ratings, or I explained why not.
