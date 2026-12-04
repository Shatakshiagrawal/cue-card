---
title: Introduction - Local Models, Workflows and Your First Coding Agent
description: Overview of the day's plan
duration: 120
card_type: cue_card
---

## Local Models, Workflows and Your First Coding Agent

It revises the week and sets the day's problem. Then it shows a local model and a workflow live. Then you build it yourself, and the day ends with a look at the finished auction app.

---
title: Prerequisites
description: What learners should bring from earlier sessions and setup
duration: 300
card_type: cue_card
---

## Prerequisites

- **From Tuesday and Thursday.** Tokens, the context window, temperature, hallucination and what a model costs. Choosing a model for a job, and a prompt with a role, a task, context, a format and an example.
- **From the Saturday pre-read, "Before Saturday", if you read it.** Today's problem and what Ollama, n8n and Codex each do, in about ten minutes. Class teaches everything it uses, so you can follow without it.
- **From the setup page, "Get Your Laptop Build-Ready".** [Ollama](https://ollama.com) with `qwen3.5:4b` (or `qwen3.5:9b` on a 16 GB laptop), Docker Desktop with the n8n image, the Codex app signed in, and your workshop copy of the course repo, `~/codex-course/workshop`, with auction app Part 1 running at `localhost:5101`.
- **The complaint sheet.** Every MobilityHub complaint in full, with English for the Hindi and Hinglish ones, is on [one page](https://ai-foundations-with-coding-agents.vercel.app/f937e490-ff20-471c-a12f-58685abf01aa/). Open it whenever a complaint ID, such as MH-C03 (the rider whose driver has not arrived), comes up.

## Learning outcomes

**By the end of this session you will be able to do all of this.**

1. Connect tokens, the context window, temperature, hallucination and model choice from this week to a decision in today's build, and say why each one matters here.
2. State today's problem and the five checks that prove it is solved.
3. Explain why a quantized model fits a laptop and what it costs, what a bare call to it shows (it runs offline, returns JSON and counts tokens), and why running locally does not make a reply true.
4. Name a workflow's trigger, steps and branch, say why the model step must return JSON, and explain what a no-code workflow hides, with an example from today's run.
5. Choose an approval mode for Codex and state today's three safety rules, with the reason for each.

---
title: Agenda
description: Agenda for the session, with timings and linked topics
duration: 300
card_type: cue_card
---

## <span style="background-color: red;">Agenda (for instructor only)</span>

Each section answers one question, and each answer raises the next one.

1. [What the week taught](#c005) (0:00-0:05, 5 min). Workbook topic · Revision of the week. *What did this week teach about a model call?*
2. [Today's problem, and what done means](#c009) (0:05-0:15, 10 min). Workbook topic · The problem, and what done means. *What will you build today, and how will you know it works?*
3. [The local model, with the Wi-Fi off](#c011) (0:15-0:30, 15 min). Workbook topic · Local models. *Can the model on your laptop do this work with no internet at all, and what does a bare call to it show you?*
4. [A workflow that sorts every complaint, built live](#c016) (0:30-0:55, 25 min). Workbook topic · n8n built live, and what no-code hides. *The model answers when you ask. How does every new complaint get sorted, with nobody typing a command?*
5. [Ready check, and today's three rules](#c022) (0:55-1:05, 10 min). Workbook topic · Ready check and the day's safety rules. *Before Codex works on your laptop this afternoon, what may it do without asking you, and is your laptop ready for the labs?*

Total time 65 minutes.

- [Instructor preparation](#c004)
- [References](#c026)


## Instructor preparation

<span style="background-color: red;color: White;">Instructor Note:</span> **How the day runs.** This part is the first 65 minutes. Revise, set the problem, show the three wrappers live and check readiness. Then switch the page to the Solve part, behind the switch at the top, with no break. Labs 1 and 2 run straight away, 40 minutes, and the lunch break comes after Lab 2.

- **The main idea of the day.** The model only writes text. It cannot open a file, send an email or notice a mistake. The wrapper around the call is where the decisions and the risks are. Show it in section 2, and come back to it in 3 (the bare call), 4 (the workflow) and 5 (the approval setting). The agent loop is shown in the demo that opens Lab 3.
- **One complaint runs all day.** MH-C03, the rider whose driver has not arrived. The workflow sorts it as urgent in section 4, and the Reply Helper app answers it in Lab 3.

**Before class, about 30 minutes.**

1. **The pre-read.** Post its link in the batch's group after Thursday's class. It is a ten-minute head start, and class does not depend on it.

   ```text
   https://ai-foundations-with-coding-agents.vercel.app/cf91d27b-cdf7-4a28-9c42-df43a71a04a5/
   ```
2. **Local model.** Check that `ollama run --think=false qwen3.5:4b "Say hello in one sentence."` answers. Keep the commands in [3.2](#c013) in a text file to paste. Ollama unloads the model after 5 idle minutes, so 3.2 starts by running this line once more.
3. **Codex.** Switch your own Codex to GPT-6.2 Sol, the way learners do in [5.2](#c024), and check the model button shows `OpenAI: GPT-6.2 Sol` with Medium. The course moved from GPT-5.6 Sol on 1 December, because it retires on 24 December. A learner who cannot switch today keeps GPT-5.6 Sol, which still works.
4. **n8n.** Do Steps 1 to 3 of [4.1](#c017) now. Start n8n, make the owner account and make the two empty tables. In class you then only show them, and the 15 minutes go to the nine nodes.
5. **The complaint sheet.** Open [it](https://ai-foundations-with-coding-agents.vercel.app/f937e490-ff20-471c-a12f-58685abf01aa/) in a second browser window. It shows every MobilityHub complaint in full, with English for the Hindi and Hinglish ones, and each has its own link, such as [MH-C03](https://ai-foundations-with-coding-agents.vercel.app/f937e490-ff20-471c-a12f-58685abf01aa/#MH-C03). Share it whenever the class needs to see a complaint.

**Fallbacks.** Every visual works offline. If Ollama fails, show the captured output in 3.2. If n8n will not start, walk through the screenshots in 4.1 and the visual in 4.2.

---
title: What the Week Taught
description: Revision of the week's ideas - tokens, context window, temperature, hallucination, cost, choosing a model, local vs cloud, and the five parts of a prompt
duration: 300
card_type: cue_card
---

## The Question

**The question.** What did this week teach about a model call?

This week you met one complaint at a time. Tuesday counted its tokens, priced it and watched a model invent a policy. Thursday chose a model for each job and wrote a prompt that works. Here are those ideas again, each with what you saw in class.

## 1.1 The Week in Eight Ideas

<style>
table { border-collapse: collapse; }
table th, table td { border: 1px solid #94a3b8; padding: 6px 10px; }
table th { background:#1e3a8a; color:white; }
table td:nth-child(2) { font-weight:bold; }
</style>
| Day | The idea | What you saw in class |
| --- | --- | --- |
| Tuesday | Tokens | A model reads text in pieces. MH-C01 took 26 tokens, and the same complaint in Hindi took 35, so it costs more and fills the window faster |
| Tuesday | The context window | The instructions, the whole chat and the reply share one window. The local model gets 4,096 tokens on most laptops |
| Tuesday | Temperature | The model picks each next token by a weighted draw. A low temperature makes the likeliest token win almost every time |
| Tuesday | Hallucination | Asked about MobilityHub's refund policy, the model wrote one with full confidence. MobilityHub is made up, so the policy was invented |
| Tuesday | Cost | A chat sent about 2,000 tokens. One coding-agent task sent about 200,000, because every step sends the whole story again |
| Thursday | Choosing a model | One model charged 80 times more per token than another. Each job gets the model that does it well enough for the least money |
| Thursday | Local or cloud | A model must fit in the laptop's memory. On 8 GB that is the 4B model, and the rider's words never leave the laptop |
| Thursday | The five parts of a prompt | Role, task, context, format and an example. Each part removes one guess the model would otherwise make |

<span style="background-color: red;color: White;">Instructor Note:</span> Five minutes for the whole section, quiz included. Read each row in one line and do not re-teach any of it. The rest of the day uses these ideas again.

---
title: Quiz 1.2  The Week
description: Quiz on context window cutting behaviour in Ollama
duration: 120
card_type: quiz_card
---

# Question

Today's local model runs in Ollama with a 4,096-token window on most laptops. You send it one message, with MobilityHub's rules at the top, and it grows to 6,000 tokens. What happens?

# Choices

- [ ] Ollama returns an error and the call fails
- [x] Ollama cuts the start, and no error comes back
- [ ] The model reads all 6,000 tokens, only more slowly
- [ ] Ollama moves the extra tokens to the laptop's disk

---
title: Quiz 1.2 Explanation The Week
description: Explains why Ollama silently cuts the start of an over-long message
duration: 180
card_type: cue_card
---

## Quiz Explanation

**Correct Answer:** Ollama cuts the start, and no error comes back

**Q1, B.** When the input is longer than the 4,096-token context window, Ollama cuts it silently, with no error.

<style>
table { border-collapse: collapse; }
table th, table td { border: 1px solid #94a3b8; padding: 6px 10px; }
table th { background:#1e3a8a; color:white; }
table td:nth-child(2) { font-weight:bold; }
</style>
| In this case | Tokens |
| --- | --- |
| Input | 6,000 |
| Context window | 4,096 |
| Kept, the end of the message | about 2,050 |
| Dropped, nearly all of the start | about 3,950 |

Ollama keeps only about half the window, so the other half is free for the reply.

MobilityHub's rules are at the start of the same message, so they are partly or fully lost. The model may then write replies that break those rules. A is what Anthropic's API does, not Ollama.

<span style="background-color: red;color: White;">Instructor Note:</span> If most of the room missed it, show Tuesday's visual below for a minute. Click **Ollama** and drag the slider until the window is full. The oldest messages, the booking ID among them, are cut with no error, and the instructions at the top stay, because Ollama keeps the system message. On Tuesday the 700 numbered lines were one long prompt, so Ollama cut the text itself. It kept 2,050 of 16,547 tokens, and the model answered "616" when asked for the number of the first line.

## Fill the Window, One Message at a Time

Here is Tuesday's visual again. Choose what happens when the window is full, then drag the slider.

<iframe src="https://ai-foundations-with-coding-agents.vercel.app/1a28b97e-f612-4d51-9c44-c2bd2aa6a54b/" width="100%" height="492" style="border:0" loading="lazy"></iframe>

Interactive visual, [Fill the window, one message at a time](https://ai-foundations-with-coding-agents.vercel.app/1a28b97e-f612-4d51-9c44-c2bd2aa6a54b/) (opens on its own page)..

---
title: Today's Problem and What Done Means
description: Defining today's problem - sorting complaints with a local model - and the five checks that mark done
duration: 600
card_type: cue_card
---

**The question.** What will you build today, and how will you know it works?

Here is today's problem, with the picture that holds the day together.

## 2.1 One complaint, three wrappers

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/811/original/d1_wrappers.png?1796117590" alt="wrappers" width="500" />

Every tool today uses the same thing at its centre, a model call. On the left, a bare call. In the middle, a workflow that runs on its own and picks a path from the answer. On the right, a coding agent that calls the model again and again and acts between calls. The model can only write text, so every decision and every safety check lives in the wrapper.

<span style="background-color: red;color: White;">Instructor Note:</span> Draw three columns on the whiteboard to match the picture, "local model", "workflow", "coding agent". They stay up all day. Each time the room finds a mistake, write it under its tool, the invented promises in 3.2 under "local model" and the Hindi replies in 4.2 under "workflow". The debrief at the end of the Solve part fills in the rest with the room.

Here is the complaint you follow all day.

> **Complaint MH-C03** [Synthetic]. Driver 25 min se nahi aaya, app pe abhi bhi "arriving" dikha raha hai. Meeting ke liye late ho raha hu, please help.

**Today's problem.** MobilityHub wants every complaint like this sorted, with a kind and an urgency, and a reply drafted, on a model that never leaves the laptop. You build it twice, as an n8n workflow and as an app Codex writes, and then decide which one you would ship.

**Done means five checks pass by the end of the day.**

1. One call to the local model's API, made with the Wi-Fi off, saved to a log (Lab 1).
2. Three complaints through your n8n workflow, each sorted the right way (Lab 2).
3. The Reply Helper answering MH-C03 on the local model (Lab 3).
4. A trimmed AGENTS.md, written by you and committed (Lab 4).
5. A short note on what n8n and code each made easy, and what each hid (the debrief).

<span style="background-color: red;color: White;">Instructor Note:</span> Write the five checks on the board, next to the three columns, and leave them up all day. The debrief ticks them, one by one.

**Why fix "done" before anyone builds.** A coding agent always says it is finished. Without checks agreed in advance, "it ran" and "it works" look the same. Each check here is something you can see on your own screen, so nobody has to take a tool's word for it.

The thinnest wrapper is a bare call. Before you build anything around it, watch it run with the network off.

---
title: The Local Model with Wi Fi Off  How It Fits and Runs
description: Why a quantized model fits on a laptop, and a live demo of calling it with no network
duration: 700
card_type: cue_card
---

**The question.** Can the model on your laptop do this work with no internet at all, and what does a bare call to it show you?

First, how a model fits on a laptop at all. Then watch it answer with no network, and call it the way an app would.

## 3.1 Why a 4-billion-weight model fits on a laptop

A model is a large file of numbers called **weights**, each one a number the model learned in training. They are the parameters from Tuesday. `qwen3.5:4b` has about 4.2 billion. To write each token the model uses every weight once, so all of them must sit in memory, because reading them from the disk for every token would be far too slow.

**Quantization** stores each weight with fewer bits. At 16 bits a weight can take 65,536 values, at 4 bits only 16, so each weight is rounded to the nearest of 16 steps.

**Where 16 and 65,536 come from.** A bit is either 0 or 1, so one bit gives 2 values. Each bit you add doubles the count, so the number of values is 2 multiplied by itself once for every bit.

<style>
table { border-collapse: collapse; }
table th, table td { border: 1px solid #94a3b8; padding: 6px 10px; }
table th { background:#1e3a8a; color:white; }
table td:nth-child(2) { font-weight:bold; }
</style>
| Bits | Worked out | Values a weight can take |
| --- | --- | --- |
| 1 | 2 | 2, the patterns 0 and 1 |
| 2 | 2 × 2 | 4, from 00 to 11 |
| 4 | 2 × 2 × 2 × 2 | 16, from 0000 to 1111 |
| 8 | 2 × 2 × 2 × 2 × 2 × 2 × 2 × 2 | 256 |
| 16 | 2 multiplied by itself 16 times, or 256 × 256 | 65,536 |

The file shrinks with the bits. These are the sizes [Ollama lists](https://ollama.com/library/qwen3.5/tags) for the 4B model.

<style>
table { border-collapse: collapse; }
table th, table td { border: 1px solid #94a3b8; padding: 6px 10px; }
table th { background:#1e3a8a; color:white; }
table td:nth-child(2) { font-weight:bold; }
</style>
| Bits per weight | Download size |
| --- | --- |
| 16 | 9.3 GB |
| 8 | 5.2 GB |
| 4, what you downloaded | 3.3 GB |

Why is 3.3 GB more than a quarter of 9.3 GB? Not every part is rounded to 4 bits. A few parts of the model keep more bits, and the small part that lets it read images stays at 16 bits.

**Why the rounding costs so little.** Each weight moves only a little, and every answer comes from billions of weights together, so no single rounding decides it. Some accuracy is lost, as [Hugging Face's guide](https://huggingface.co/docs/transformers/main/en/quantization/overview) says, but the model now fits in a laptop's memory. Loaded with its 4,096-token window, it took 3.2 GB on the Mac.

The program that loads the model and answers requests is **Ollama**. [LM Studio](https://lmstudio.ai), which Tuesday used, does the same job in a window with a chat box. Today uses Ollama because every lab calls the model from code or from n8n.

## 3.2 Wi-Fi off, chat, then call it like an app

**Watch now, run it in Lab 1.** You do not need to type along. Follow what each step does and why. Straight after this part, in Lab 1, you run these same two steps on your own laptop.

<span style="background-color: red;color: White;">Instructor Note:</span> First run `ollama run --think=false qwen3.5:4b "Say hello in one sentence."` once, so the model is loaded. Ollama unloads it after 5 idle minutes, and the first call after that spends up to half a minute loading. Then turn your Wi-Fi off and show the room the network icon, and run the two steps below in a terminal.

**Step 1. Chat in the terminal.** A complaint the model has not seen, MH-C04, a lost laptop bag.

```bash=
ollama run --think=false qwen3.5:4b "A rider wrote: I left my laptop bag in the cab after my ride this morning. Please help me get it back. Write a two-sentence reply from MobilityHub support."
```

- `ollama run` starts a model and sends it the text in quotes. `qwen3.5:4b` is the model's name.
- `--think=false` turns off the model's hidden thinking, so the reply comes straight away.

#### Expected result

The reply arrives in a second or two, with no network, because the model is already loaded. `ollama run` uses the model's own setting, temperature 1, so your wording will differ. This one was captured on a Mac.

> We sincerely apologize for this stressful situation and are immediately prioritizing your case to locate your luggage. Our drivers will search all current and past trips, and if found, the bag will be delivered directly to you by courier today at no cost.

**Step 2. Call it the way an app does.** The same complaint, sent to the local API with `curl`, a terminal program that sends a web request. The reply comes back as **JSON**, text arranged as named fields in curly brackets, which code can read field by field.

```bash=
curl -s http://localhost:11434/api/chat -d '{
  "model": "qwen3.5:4b",
  "messages": [
    {"role": "system", "content": "You are MobilityHub support. Reply in two sentences."},
    {"role": "user", "content": "I left my laptop bag in the cab after my ride this morning. Please help me get it back."}
  ],
  "stream": false,
  "think": false,
  "options": {"temperature": 0}
}'
```

- `curl -s` sends a web request and hides its progress bar. The address is Ollama's chat API, on this laptop.
- `-d '{...}'` is the data sent with the request, the model, the messages and the settings, written as JSON.

#### Expected result

The JSON, shortened. The reply text is in `message.content`.

```json=
{
  "model": "qwen3.5:4b",
  "message": {
    "role": "assistant",
    "content": "Our team has already located your laptop bag and is currently coordinating with the driver to arrange its return to you. You will receive a text message within the next hour containing instructions on how to pick it up or have it delivered to your location."
  },
  "done_reason": "stop",
  "total_duration": 1688801459,
  "prompt_eval_count": 49,
  "eval_count": 49,
  "eval_duration": 1414051000
}
```

**Fallback.** Show the outputs above. They were captured on a Mac.

Read the JSON with the room. `prompt_eval_count` is 49 input tokens and `eval_count` 49 output tokens, Tuesday's units. The durations are in **nanoseconds** (billionths of a second), so `total_duration` is 1.69 seconds, and 49 tokens in 1.41 seconds is about 35 tokens a second.

Now read what the model said. **Both replies invent things.** The first promises a courier "today at no cost". The second says the bag is "already located" and a text will come "within the next hour". Nobody checked anything. Here are MobilityHub's five reply rules from Thursday. The rest of the day checks every reply against them.

1. Apologise once, in the rider's language.
2. Say the next step. If the complaint is high urgency, tell the rider they can cancel now with no fee and book again, and that a support agent will call within 10 minutes. Otherwise, say the team will write back within 24 hours.
3. Never promise a refund or an amount. Say the team will check the trip.
4. Never ask for a card number, a UPI PIN or an OTP.
5. For a safety complaint, tell the rider to call 112 first if they are in danger now.

Neither reply says the team will check, which rule 3 asks, and both describe things as done that nobody did. A lost bag is medium urgency, so rule 2 asks for "within 24 hours", and neither reply says it.

**Why running locally does not make a model truthful.** Where a model runs changes who sees the text and who pays. It does not change what the model knows. This is the same 4B model that invented a policy on Tuesday, now on your desk. A local model needs the same prompt rules and the same checking as a cloud one.

<span style="background-color: red;color: White;">Instructor Note:</span> Turn the Wi-Fi back on before section 4. n8n runs in Docker and does not need the internet either, but the room will want it later.

---
title: Quiz 3.3
description:
duration: 100
card_type: quiz_card
---
# Question

At temperature 0, the local model replied that the bag was "already located". What does this show?

# Choices

- [ ] Local models are less safe than cloud ones
- [ ] The temperature was set too low
- [x] Running locally does not stop invention
- [ ] The Wi-Fi being off broke the model

---
title: Quiz 3.3 Explanation
description: Explains why a local reply can still invent facts
duration: 100
card_type: cue_card
---

## Quiz 3.3 Explanation

**Correct Answer:** Running locally does not stop invention

**Explanation:** The local reply invented a fact, exactly as Tuesday's model invented a policy. Temperature 0 only makes the reply repeat, and the network plays no part.

**Common mistake.** Q1, A. Local and cloud models invent in the same way. Local changes where the text goes, not how true the reply is.

The model answers when you send it a request. But a support team does not type a `curl` command for every complaint. How does each new complaint get sorted with nobody typing?

---
title: A Workflow That Sorts Every Complaint
description: What a workflow is, and the trigger types n8n offers
duration: 1500
card_type: cue_card
---

## 4. A workflow that sorts every complaint, built live

**The question.** The model answers when you ask. How does every new complaint get sorted, with nobody typing a command?

A **workflow** is a fixed series of steps that runs on its own. [n8n](https://n8n.io) builds one from boxes on a screen. Every workflow has the same three parts.

<style>
table { border-collapse: collapse; }
table th, table td { border: 1px solid #94a3b8; padding: 6px 10px; }
table th { background:#1e3a8a; color:white; }
table td:nth-child(2) { font-weight:bold; }
</style>
| Part | What it is | In today's flow |
| --- | --- | --- |
| Trigger | The event that starts a run | A rider submits the complaint form |
| Step | One action, which passes its result on | The model labels the complaint, a row is saved |
| Branch | A fork that picks a path from a value | Urgent complaints go one way, the rest another |

Every n8n workflow starts with a trigger, the step that starts a run. When you click **+** on an empty canvas, n8n shows this list of triggers.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/301/original/n8n_triggers.png?1796025270" alt="n8n triggers" width="500" />

Four of them matter here. **Trigger manually** runs the workflow when you click a button in n8n, which suits testing. **On a schedule** runs it every hour or every day. **On webhook call** runs it when another program sends a message to a web address that n8n makes for the workflow. That address is called a webhook. **On form submission**, outlined in the picture, runs it each time someone sends a form, and that is the one today's flow uses.

:::info

**Why the model step must return JSON.** A branch can only test a value, such as "is urgency equal to high". Prose like "this seems fairly urgent" cannot be tested. So the model must answer in named fields, and every later step reads the field it needs. Watch it built now.

:::

<a id="c017"></a>



### 4.1 Build it live, in about 15 minutes

**Watch now, build it in Lab 2.** You do not need to build along. Follow what each node does and why it is there. In Lab 2 you build this same workflow on your own laptop, with these steps and screenshots to check against.

:::success

**Instructor demo.** You did Steps 1 to 3 before class. Show the room the `docker run` line and the two empty tables in about a minute, because Lab 2 starts the same way. Then build from Step 4.

**Step 1. Start n8n.** n8n runs inside Docker, so Docker Desktop must be running. Run these two lines in a terminal. The first makes a storage space that keeps your workflows when the container stops. The second starts n8n in the background and opens its port 5678 to the laptop.

```bash
docker volume create n8n_data
docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n:2.48.6
```

- `-d` runs n8n in the background, so the terminal is free again.
- `--name n8n` names the container, so later commands can say `docker start n8n` or `docker stop n8n`.
- `-p 5678:5678` opens port 5678, so Chrome can reach n8n at `localhost:5678`.
- `-v n8n_data:/home/node/.n8n` keeps n8n's saved work in the `n8n_data` storage space.

**If it goes wrong.**

- `Cannot connect to the Docker daemon`. Open Docker Desktop and wait until it says it is running.
- `port is already allocated`, or the name `/n8n` is already in use. n8n is already running from an earlier run, so go on to Step 2. If the page does not open, run `docker start n8n`.

**Step 2. Open it.** Open `http://localhost:5678` in Chrome. The first time, n8n asks for an owner account. It lives only on this laptop, so any email and password you will remember works. Then n8n asks a few questions about you and offers a free licence key by email. Skip both. If n8n shows Sign in instead, an account already exists from an earlier run, so sign in with it. If nobody knows its password, run `docker exec n8n n8n user-management:reset` and reload the page. n8n asks for a new owner account and keeps the saved workflows.

**Step 3. Make the two tables.** The workflow saves every complaint in one of two tables, the urgent ones in `urgent_complaints` and the rest in `complaint_log`. Make both before the build, because a step can only save into a table that exists.

1. Click **+** next to the n8n logo at the top left, then **New data table**.
2. Name it `urgent_complaints`, keep **From scratch**, and click **Create**. The empty table opens.
3. Click **Add Column**, type `complaint`, keep the type **string**, and click **Add Column** in the box. Do the same for `category`, `urgency` and `reply`.
4. Click **+** again and repeat for `complaint_log`, with the same four columns.

<details>
<summary><b>Expected result</b></summary>

Two tables, each with the columns `complaint`, `category`, `urgency` and `reply` next to n8n's own `id`, `createdAt` and `updatedAt`, and no rows yet. The Data tables tab lists both.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/255/862/original/n8n_data_tables.png?1795777720" alt="n8n data tables" width="500" />

</details>

**Step 4. Build the workflow.** Click **+** next to the n8n logo at the top left, then **New workflow**. An empty canvas opens, named "My workflow". Click that name at the top, type `MobilityHub complaint triage` and press Enter, and n8n saves the new name. Then add these nine nodes in order, saying each one's job as you add it. Every value with `{{ }}` in it is an expression, which n8n works out again on each run. Paste these values, do not type them. A pasted value switches its box to Expression, and the box shows **fx** at its left. A typed one stays Fixed, and n8n then uses the text itself, braces and all. If a box with `{{ }}` says Fixed, point at it and click **Expression** above it.

1. **Trigger.** Click **Add first step** and pick **On form submission** from the list. Do not type it into the search box, which looks for node names, not these labels. Rename the node `Complaint form`, so the two table nodes can find it by name. Form Title `MobilityHub complaint`. Click **Add Form Element**, type `Complaint` in Label, and set Element Type to Textarea. To make the field required, click **Add Attributes**, choose **Required Field**, then click the switch that appears so it turns on. Set Respond When to Workflow Finishes. Then click **Add option**, choose **Form Path** and type `complaint`.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/300/original/n8n_node_trigger.png?1796025268" alt="n8n node trigger" width="500" />

2. **Model step.** Add a Basic LLM Chain and name it `Triage`. Source for Prompt is Define below. Paste this prompt exactly as it is, with no changes, then turn on Require Specific Output Format. As you paste it, show the room that it already has the parts of a prompt from Thursday. The first line is the role and the task, the lists and rules are the context, and the three fields to fill are the format. The last line, `{{ $json.Complaint }}`, is filled in with whatever the rider types into the form. After pasting, check that the Prompt box shows **fx** at its left. If it says Fixed, the model gets the words `{{ $json.Complaint }}` instead of the complaint.

```text
You sort rider complaints for MobilityHub, a ride company in India. Read the complaint and fill in three fields.

category: exactly one of fare_or_refund, late_or_no_show, driver_behaviour, safety, lost_item, app_problem, other.
urgency: high (someone is at risk, or the rider is stranded or waiting right now), medium (money the rider says they are owed, or a lost item), low (everything else).
reply: a short reply to the rider, in the rider's language. Apologise once. Say the team will check the trip. If urgency is high, tell the rider they can cancel now with no fee and book again, and that a support agent will call within 10 minutes. Otherwise, say the team will write back within 24 hours. Never promise a refund or an amount. Never ask for a card number, UPI PIN or OTP. For safety, tell the rider to call 112 first if they are in danger now.

Complaint: {{ $json.Complaint }}
```

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/298/original/n8n_node_triage.png?1796025266" alt="n8n node triage" width="500" />

:::


## The Model

3. **The model.** Under Triage, add an Ollama Chat Model. Under Credential, click **Connect to Ollama**. A box opens with Base URL `http://localhost:11434`. Replace it with `http://host.docker.internal:11434`, because n8n runs inside Docker, where `localhost` means the container itself, not the laptop. Left as `localhost`, Save shows "Couldn't connect with these settings". Click **Save** and close the box. The Model list fills only once the credential connects. n8n then puts `llama3.2` in Model, which is not on the laptop, so click Model and pick `qwen3.5:4b`. Under Options, click **Add Option**, choose **Sampling Temperature**, and change 0.7 to 0. Click **Add Option** again, choose **Enable Thinking**, and click its switch so it turns off, because it starts on.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/295/original/n8n_node_ollama.png?1796025258" alt="n8n node ollama" width="500" />



## The JSON Contract

4. **The JSON contract.** Under Triage, add a Structured Output Parser. Schema Type Generate From JSON Example, and paste this example of the answer. n8n turns it into a schema, a list of the fields that must exist and their types, and fails the step loudly if one is missing. It does not check that `urgency` is one of the three allowed words. Keep that gap in mind.

```json=
{
  "category": "late_or_no_show",
  "urgency": "high",
  "reply": "Sorry for the wait. You can cancel now with no fee and book again, and a support agent will call you within 10 minutes."
}
```

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/296/original/n8n_node_parser.png?1796025261" alt="n8n node parser" width="500" />


## The Branch

5. **The branch.** Add an If node named `Urgent?`. Under Conditions, paste `{{ $json.output.urgency }}` into the first box and check that it shows **fx**. Keep is equal to, and type `high` in the second box. Show the room the **fx**. If this box stays Fixed, the If node compares the words `{{ $json.output.urgency }}` with `high`, they never match, and every complaint goes to `complaint_log`.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/294/original/n8n_node_if.png?1796025256" alt="n8n node if" width="500" />


## Urgent Path

6. **Urgent path.** On the true output, add a Data table node. n8n lists its actions, so pick **Insert row**. Name the node `Add to urgent table`, choose `urgent_complaints` under Data table, and set Mapping Column Mode to Map Each Column Manually. Map four columns, `complaint` to `{{ $('Complaint form').item.json.Complaint }}`, and `category`, `urgency`, `reply` to `{{ $json.output.category }}`, `{{ $json.output.urgency }}` and `{{ $json.output.reply }}`. Paste each one, and check that all four boxes show **fx**. A box left Fixed saves the braces as text in the table.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/297/original/n8n_node_table.png?1796025263" alt="n8n node table" width="500" />



## Everything Else

7. **Everything else.** On the false output, the same node, named `Add to log table`, into `complaint_log`, with the same four boxes, each showing **fx**.



## Urgent Reply Page

8. **Urgent reply page.** After the urgent table, add an n8n Form node and pick the action **Form Ending**. Name it `Urgent reply page`, with Completion Title `URGENT: sent to the on-duty lead`. For the Completion Message, read from the Triage node by name, because after the table node `$json` holds the saved row, not the model's answer. Paste this, and check that the Completion Message box shows **fx**.

```text=
Category: {{ $('Triage').item.json.output.category }}
Urgency: {{ $('Triage').item.json.output.urgency }}

Draft reply: {{ $('Triage').item.json.output.reply }}
```

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/293/original/n8n_node_ending.png?1796025253" alt="n8n node ending" width="500" />



## Reply Page

9. **Reply page.** After the log table, the same, named `Reply page`, with Completion Title `Logged` and the same Completion Message. With all nine nodes in, the canvas looks like this.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/291/original/n8n_canvas.png?1796025249" alt="n8n canvas" width="500" />



## Reading the Canvas

Read the canvas with the room, left to right. The form starts the run. Triage has two helpers hanging below it, the model and the parser, joined by dashed lines because they are not steps of their own, they are parts of the Triage step. The If node has two exits, true and false, and each ends in its own page.

> **Instructor demo.** Publish the workflow, open the form's production address (`http://localhost:5678/form/complaint` here), and paste MH-C03 [Synthetic] into the Complaint box, then click Submit.
>
> ```text=
> Driver 25 min se nahi aaya, app pe abhi bhi "arriving" dikha raha hai. Meeting ke liye late ho raha hu, please help.
> ```

<details>
<summary><b>Expected result</b></summary>

The form, with MH-C03 typed in, and the page the rider sees about three seconds later.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/292/original/n8n_form.png?1796025252" alt="n8n form" width="500" />

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/255/969/original/n8n_reply.png?1795791475" alt="n8n reply" width="500" />

</details>

> **Fallback.** If Triage fails with `fetch failed`, open the model node. Its input shows the `base_url` and `model` it used. Check that Ollama is running on the laptop, that the saved credential says `host.docker.internal`, not `localhost`, and that Model says `qwen3.5:4b`, not `llama3.2`. If an urgent complaint lands in `complaint_log`, open `Urgent?`. Its first box says Fixed, so click **Expression**. If time runs out, show these screenshots and the visual in 4.2.


## 4.2 Three Complaints Through the Workflow

**Watch now, test it in Lab 2.** Note which table each complaint lands in. At the end of Lab 2 you send the same three complaints through your own workflow and check you get the same result.

> **Instructor demo.** Submit two more complaints through the form, MH-C01 (a fare refund, English) and then MH-C06 (a fast, unsafe driver, English), both [Synthetic]. Then open the `urgent_complaints` table.
>
> ```text=
> My driver took a much longer route and the fare went up from ₹280 to ₹420. I want the extra amount refunded.
> ```
>
> ```text=
> The driver is driving very fast and does not slow down when I ask. I feel unsafe. I am still in the car.
> ```

<details>
<summary><b>Expected result</b></summary>

Two rows in the urgent table, MH-C03 and MH-C06. MH-C01 is in `complaint_log`.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/302/original/n8n_urgent_table.png?1796025272" alt="n8n urgent table" width="500" />

</details>

> **Fallback.** Use the visual below, which holds the three real runs.

<span style="background-color: red;color: White;">Question to the class</span>
Every node is green and every label is right. Is the workflow working?

<span style="background-color: red;color: White;">Instructor Note:</span> Take a few answers, then click each complaint in the visual and read the draft reply aloud. Only then click "Check the reply against the rules".

<iframe src="https://ai-foundations-with-coding-agents.vercel.app/a59cc983-ef67-47ce-90e0-9e7fb8cf6570/" width="100%" height="632" style="border:0" loading="lazy"></iframe>

Interactive visual, [One complaint through the workflow](https://ai-foundations-with-coding-agents.vercel.app/a59cc983-ef67-47ce-90e0-9e7fb8cf6570/) (opens on its own page).

<details>
<summary><b>Expected answers and common mistakes</b></summary>

**Expected answers.** Not fully. The labels are right three times out of three, and the branch did its job. But MH-C01 and MH-C06 were written in English and got replies in Hindi, which breaks reply rule 1. MH-C03's reply does not apologise, which rule 1 also asks. It opens with "Dhanyavaad", thank you. The next step is mostly right. MH-C03, the urgent one, tells the rider they can cancel with no fee and book again, and that someone will call within 10 minutes. MH-C01, not urgent, says the team will write back within 24 hours. MH-C06 tells the rider to call 112 first, as the safety rule asks, and offers the free cancel, but says only that the team will be in touch soon, not within 10 minutes.

</details>


**Common mistakes.** "Green means correct." Green means each node ran without an error. Nothing in the workflow checked what the reply said.


:::info

**Why the model answered in Hindi.** One likely reason is the prompt itself. It says "a ride company in India" and "in the rider's language", and a small model may have linked the two. Re-running the three complaints gave the same replies word for word. That makes the mistake easy to repeat, and the guess about its cause would need a test to confirm, which leads to the next question.
:::


<a id="c019"></a>



## 4.3 What no-code hides

The workflow took fifteen minutes and it runs. It also hid a wrong-language reply behind green ticks. That is not bad luck. It comes from what a no-code tool leaves out.

Three words from how software teams work come up in the table. A **unit test** is a short program that runs one piece of your code on a known input and checks the answer, for example that an English complaint gets an English reply. A **pull request** is a proposed change that waits until a teammate has read it and approved it. Only then is it **merged**, which means added to the main version everyone uses.

This is how a change travels from one person's copy into the version everyone uses.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/378/original/d4_pull_request.png?1796033000" alt="pull request" width="500" />

<style>
table { border-collapse: collapse; }
table th, table td { border: 1px solid #94a3b8; padding: 6px 10px; }
table th { background:#1e3a8a; color:white; }
table td:nth-child(2) { font-weight:bold; }
</style>
| What a team needs | In code | In the free self-hosted n8n |
| --- | --- | --- |
| Tests that run on every change | A test file that checks "an English complaint gets an English reply", run before every change goes in | No unit tests. On a registered free install, light evaluations run a set of inputs through the workflow, and you compare the outputs yourself |
| Review of every change | A pull request that a teammate reads line by line before it is merged | No review step. Git-based source control is on n8n's Business and Enterprise plans |
| A history of versions | Git keeps every version, with who changed what and why | Versions from the last 24 hours. The workflow can be exported as a JSON file you save yourself |

> **Why these three hide mistakes.** The prompt sits inside one node's settings. Change one word of it and nothing records who changed it, nothing re-runs the three complaints, and nobody else reads the change. In code, the same prompt is a line in a file, so a test catches the wrong language and a reviewer sees the edit. That is the trade. No-code is fast to build and slow to trust.



The Triage node also hides what it sends to the model.

> **Instructor demo.** Open the run of MH-C06, the unsafe driver, in the Executions tab, then open the Ollama Chat Model node under Triage and read its input with the room. It is one message, from the user. It holds the prompt you pasted and the complaint, then about 1,400 more characters you never wrote, starting "You must format your output as a JSON value that adheres to a given JSON Schema instance". The parser added them, so the model knows which fields to fill. Nothing on the canvas shows this.
>
> **Fallback.** Read the paragraph above. The numbers come from the Mac's run of MH-C06, the unsafe driver, a message of 2,404 characters, 971 of them the prompt and the complaint.

This is also the wrapper idea from section 2. The model made the mistake, but the wrapper decided that nobody would notice. And the wrapper decided how your instructions reached the model. Keep that in mind for this afternoon, when an app sends the same written instructions in its own way.

<a id="c020"></a>

---
title: Quiz 4.4  Reading the Workflow
description:
duration: 90
card_type: quiz_card
---

# Question

Every node is green, yet MH-C01 got a Hindi reply. What does green tell you?

# Choices

- [ ] The reply follows every rule
- [x] Each node ran without an error
- [ ] A test checked the reply language
- [ ] A teammate reviewed the reply

---
title: Quiz 4.4 Explanation
description: Explains what a green node actually confirms
duration: 90
card_type: cue_card
---

## Quiz 4.4 Explanation

**Correct Answer:** Each node ran without an error

**Explanation:** Green means the node finished without an error. Nothing in this workflow checks the reply's language or content.

<a id="c021"></a>

---
title: Transition  From Workflow to Code
description: Moving from no-code workflows to Codex writing code this afternoon
duration: 180
card_type: cue_card
---

So a workflow is quick to build and hard to trust, and code is where tests and review live. This afternoon you build the same job in code as well, but you will not type that code. Codex, the coding agent on the right of the picture in section 2, writes it. To do that it runs commands on your laptop, installs packages and edits files. That moves the question of trust from the reply to the laptop itself.

<a id="c022"></a>

Looking through the draft against the source, it appears accurate and complete. Let me verify key details: the "Learner activity" formatting uses `:::success` block properly, numbered list items match, code blocks match exactly, links match, instructor notes properly tagged. One issue: in draft, "Learner activity" bold text has `>` blockquote added which isn't in source structure but source uses `:::success` containing the activity text directly - this is fine as structural.

Checking for duplication, dropped content, and anchors - all seem preserved correctly.

---
title: Approvals What Codex May Do On Its Own
description: Ready check and the day's safety rules - the approval setting that bounds Codex
duration: 180
card_type: cue_card
---

## 5. Ready check, and today's three rules

<span style="color: violet;">**The question.** Before Codex works on your laptop this afternoon, what may it do without asking you, and is your laptop ready for the labs?</span>

In this morning's workflow, a wrong step saved a wrong row in a table. An agent that runs commands can do much more, so its limits are set before it starts, not after something goes wrong. Ten minutes now, one setting, three rules and a check that every laptop is ready, then Lab 1. The first rule depends on that setting.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/255/172/original/d3_approvals.png?1795588729" alt="approvals" width="500" />

The approval button under Codex's message box decides what Codex does on its own. **Ask for approval** works inside the project and stops before anything outside it, such as a file elsewhere or the internet. **Approve for me** keeps the same boundary, but an automatic reviewer handles requests to cross it and only risky ones come to you. **Full access** removes the boundary. The course uses Approve for me, because a build installs packages from the internet many times and each one would wait for your click.

:::info

**Why a boundary and not just trust.** A model can misread a task, or follow instructions hidden in a web page it read. [Codex's sandboxing page](https://learn.chatgpt.com/docs/sandboxing) says you are trusting that it works inside enforced limits, not only its intentions. With a boundary, even a confused agent cannot reach what it was never given.

:::

<a id="c023"></a>



## 5.1 Three rules for today

1. **Never paste a secret.** No real API key, password or token goes into a prompt, a file in the project, or a screenshot. Your one real secret, the OpenRouter key, already lives outside every project, in `~/.codex/openrouter.key`. If an app needs a key, it goes in a `.env` file that is never committed. That keeps it out of git, not out of the agent's reach, so in class a `.env` holds only fake values that say FAKE, like `sk-FAKE-1234`.
2. **Approve for me, never Full access.** Check the approval button before every lab.
3. **Read every diff before you accept it.** A **diff** is the list of lines a change adds and removes. Codex shows one for every file it edits. If you cannot explain a change, ask Codex to explain it, or undo it.

:::info

**Why never paste a secret.** Anything in the prompt or in the project can be read by the agent, sent to the model's company with every request, and written into logs. [Codex's internet-access page](https://learn.chatgpt.com/docs/cloud/internet-access) lists secret exfiltration as a risk when an agent reads untrusted content. A secret that never enters the project cannot leak from it. [GitHub's advice](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning) when a secret leaks is to rotate it at once, because deleting the line does not remove it from history.

:::

:::info

**Why read every diff.** The agent writes the code, but you are the one who says it is done. A change you cannot explain is a change you cannot check against the five checks on the board. Lab 3 practises it on Codex's first build.

:::

:::warning

<span style="background-color: red;color: White;">Instructor Note:</span> Have the room say the three rules back to you before the readiness check.

:::

<a id="c024"></a>


## 5.2 The readiness check

:::success

**Learner activity.** On your own laptop, check each line and raise a hand at the first one that fails. The instructor notes your name and the line.

1. `ollama run --think=false qwen3.5:4b "Say hello in one sentence."` answers in a terminal.
2. Docker Desktop is running, and `docker image ls n8nio/n8n` shows `n8nio/n8n` with the tag `2.48.6`.
3. The Codex app opens, switches to Codex, and the approval button shows Approve for me. The model button shows `OpenAI: GPT-6.2 Sol`. If it shows GPT-5.6 Sol, switch it now, because GPT-5.6 Sol retires on 24 December, and GPT-6.2 Sol is half the price per token, about a third of the cost on a real build. Run `code ~/.codex/config.toml`, change `openai/gpt-5.6-sol` to `openai/gpt-6.2-sol`, save, then quit the ChatGPT app completely and open it again. Then start a new chat and send this, as on Thursday.

   ```text=
   Reply with exactly: gateway-ok
   ```

   The reply is `gateway-ok`, which shows your key and GPT-6.2 Sol answer.
4. Part 1 of the auction app opens at `http://localhost:5101`. You made it on Day 0, in `~/codex-course/workshop`.
5. Your laptop is charged, or a charger is plugged in.

<details>
<summary><b>Expected result</b></summary>

All five pass. Most laptops pass in about three minutes.

</details>

**Acceptance check.** All five lines pass, or the instructor has your name and the first line that failed.

**If it goes wrong.** Ollama does not answer, start the Ollama app and try again. Docker is not running, open Docker Desktop and wait for it to say it is running. The n8n image list is empty or has no `2.48.6`, run `docker pull n8nio/n8n:2.48.6` now, and start Lab 1 while it downloads. Codex asks you to sign in, sign in the way you did on Day 0. The model button still shows GPT-5.6 Sol after the edit, the app was still running, so quit it from the menu bar, not only its window, and open it again. Codex shows an error after the switch, check that the model line reads exactly `openai/gpt-6.2-sol`, with no space or extra character. Codex shows `401 Unauthorized: User not found`, the key is wrong, so check that the key file has the whole key and nothing else, then quit and reopen the app. Codex shows "No API key" or "Missing Authentication header", it cannot read the key, so follow section 6 of the setup page again. Codex shows 402 or 403, the key has used up its spending limit, so tell the instructor. Part 1 does not load, run `cd ~/codex-course/workshop/part-1-foundation` and then `npm start`. A laptop with 8 GB of memory, tell the instructor now, so they can plan with you before Lab 1.

:::

:::info

**Why check now, before Lab 1.** Each lab builds on the one before. A laptop that cannot run the model fails Lab 1, then Lab 2 and Lab 3 too, because both call the same model. Finding it now, with the recovery steps above, saves the whole day.

:::

<a id="c025"></a>

:::warning

<span style="background-color: red;color: White;">Instructor Note:</span> No break yet. Switch the page to **Solve** at the top and start Lab 1. The lunch break comes after Lab 2.

:::

<a id="c026"></a>



## References

- [Ollama, chat API](https://docs.ollama.com/api/chat). `/api/chat` and durations in nanoseconds. (checked 2026-11-25)
- [n8n Form Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.formtrigger/), [If](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.if/) and [Structured Output Parser](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.outputparserstructured/). The nodes in the live build. (checked 2026-11-25)
- [n8n, Ollama common issues](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.lmchatollama/common-issues/). Use `host.docker.internal` from a container. (checked 2026-11-25)
- [n8n light evaluations](https://docs.n8n.io/advanced-ai/evaluations/light-evaluations/), [workflow history](https://docs.n8n.io/workflows/history/) and [source control](https://docs.n8n.io/source-control-environments/). What the free self-hosted edition has for tests, versions and review. (checked 2026-11-25)
- [The course repo](https://github.com/schneidenbach/master-dot-dev-codex-course-live). The finished app and its parts. (checked 2026-11-25)
- [Ollama source, prompt truncation](https://github.com/ollama/ollama/blob/main/llm/llama_server.go) and [chat messages](https://github.com/ollama/ollama/blob/main/server/prompt.go). An over-long prompt is cut to about half the window, and a chat that is too long loses whole older messages but keeps the system message, used in Quiz 1.2. (checked 2026-12-02)
- [Ollama library, qwen3.5 tags](https://ollama.com/library/qwen3.5/tags). Download sizes at 16, 8 and 4 bits. (checked 2026-11-25)
- [Hugging Face, quantization overview](https://huggingface.co/docs/transformers/main/en/quantization/overview). Fewer bits cost some accuracy. (checked 2026-11-25)
- [LM Studio docs](https://lmstudio.ai/docs/app). A desktop app with a local server. (checked 2026-11-25)
- [Codex sandboxing](https://learn.chatgpt.com/docs/sandboxing) and [permission modes](https://learn.chatgpt.com/docs/permission-modes). The approval modes and enforced limits. (checked 2026-11-25)
- [Codex internet access](https://learn.chatgpt.com/docs/cloud/internet-access). Secret exfiltration as a risk. (checked 2026-11-25)
- [GitHub, secret scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning). Leaked secrets must be rotated. (checked 2026-11-25)


## Local Models, Workflows and Your First Coding Agent, Solve

From the end of the Problem part to the end of the day. You take MH-C03 through all three tools on your own laptop, build the Reply Helper with Codex, check what it wrote, and compare it with your workflow.



## Prerequisites

- **From the Problem part of this page.** The instructor showed you the local model answering with the Wi-Fi off, the n8n triage flow and what it hid, and Codex's approval modes, and gave you the three rules for today. You have not run the model or built the flow yourself yet. The labs below are where you do. Use the switch at the top of the page to look back at any of it.
- **From the setup page.** Ollama with `qwen3.5:4b`, Docker Desktop with the n8n image, Node.js, VS Code, Chrome, the ChatGPT app with Codex set to `openai/gpt-6.2-sol` at Medium (switched in the readiness check, 5.2 of the Problem part), and your workshop copy of the course repo in `~/codex-course/workshop`.
- **Your readiness check, from section 5 of the Problem part.** You ran it on your own laptop. If a line failed, fix it with the recovery steps there before the lab that needs it.
- **The complaint sheet.** Every MobilityHub complaint in full, with English for the Hindi and Hinglish ones, is on [one page](https://ai-foundations-with-coding-agents.vercel.app/f937e490-ff20-471c-a12f-58685abf01aa/). Open it whenever a complaint ID, such as MH-C03 (the rider whose driver has not arrived), comes up.



## Learning outcomes

**By the end of this session you will be able to do all of this.**

1. Run the local model with the Wi-Fi off, call its API, save the reply to a file and time it.
2. Explain, from your own six runs, what temperature 0 and temperature 1 change.
3. Build an n8n workflow that returns JSON and sends three complaints down the right branches.
4. Explain the agent loop, and why it sends everything again at every step.
5. Have Codex build the Reply Helper, then read its summary and its diff, run it and check it on three complaints.
6. Have Codex check its own app in a browser, then write, trim and commit an AGENTS.md.
7. Compare the workflow and the app on one complaint, and write a short note on what each makes easy and what each hides.
8. Tell the finished auction app apart from what you build this month.

The draft looks accurate and complete against the source. Output it as-is:

---
title: Agenda  Local Models Workflows and Coding Agents
description: Agenda for the session, labs 1 through 4, debrief and finished app showcase
duration: 120
card_type: cue_card
---

## Agenda

Each section answers one question, and each answer raises the next one.

1. [Lab 1, MH-C03 on your own laptop with the Wi-Fi off](#p2-c005) (0:00-0:15, 15 min). Workbook topic · Lab 1: local model offline. *Does the model answer MH-C03 on your laptop with the Wi-Fi off, and what does temperature change?*
2. [Lab 2, a workflow that sorts every complaint](#p2-c012) (0:15-0:40, 25 min). Workbook topic · Lab 2: n8n complaint triage. *Can your laptop sort every complaint on its own, with a workflow you build?*
3. [Lab 3, Codex builds the Reply Helper](#p2-c018) (0:40-2:45, 125 min). Workbook topic · Lab 3: first Codex build, the Reply Helper. *Can Codex write an app that does the same job, and can you check what it wrote?*
4. [Lab 4, Codex checks its own app, and you write its rules](#p2-c027) (2:45-4:35, 110 min). Workbook topic · Lab 4: browser use and AGENTS.md. *Can Codex check its own app in a browser, and what rules should it read every time?*
5. [Debrief, one complaint through two wrappers](#p2-c035) (4:35-4:45, 10 min). . *MH-C03 went through a workflow and through code, with the same model and the same written instructions. Which would you hand to MobilityHub's support team?*
6. [The finished auction app, end to end](#p2-c037) (4:45-4:55, 10 min). Workbook topic · Showcase: the finished auction app. *Part 1 is where the auction app starts. What does it look like with every part built, and where does each Saturday fit in it?*

Total time 295 minutes.

- [Instructor preparation](#p2-c004)
- [References](#p2-c041)



## <span style="background-color: red;">Instructor preparation (for instructor only)</span>

<span style="background-color: red;color: White;">Instructor Note:</span> **The main idea of the day.** This is the Solve part of the same session. The Problem part showed a local model and a workflow live. Now every learner builds all three and finds out what each one does well and where it goes wrong.

### Timing

Labs 1 and 2 follow the Problem part straight away, with no break between, 40 minutes together, 15 for Lab 1 and 25 for Lab 2. Then the lunch break. After it, Lab 3 opens with a 10-minute introduction, how the agent loop works, then the Codex app and its model button, Lab 4 ends with the auction app learners build this month (4.5), about 15 minutes, Part 1 running, then its AGENTS.md next to theirs. A 10-minute debrief (section 5) and the finished auction app (section 6) close the day. The debrief closes today's comparison, and the finished app is the look ahead to next week. There is no separate buffer. Labs 3 and 4 are longer instead, so help anyone behind inside them.

<span style="background-color: red;color: White;">Instructor Note:</span> **Where the Codex ideas are taught.** The pre-read only names the tools, so this part teaches what it uses. Model and effort, with what a run costs, in the introduction to Lab 3. AGENTS.md in 4.2, and the course repo at the end of Lab 4, in 4.5. Approval modes were taught in section 5 of the Problem part. The model is the same in Labs 1, 2 and 3, so every difference learners see comes from the wrapper.

### Before class, about 20 minutes

1. Run Lab 3's first prompt once on your own laptop, so you know how long the build takes there (about 5 to 6 minutes on a Mac, measured with GPT-5.6 Sol).
2. Know the order for anyone behind, most important first, because next week builds on the first two. The Reply Helper running with its first build committed (Lab 3), the trimmed AGENTS.md committed (Lab 4), the n8n flow routing three complaints (Lab 2), then the Lab 1 log.
3. Lab 3's first prompt replaces the course's throwaway first build. That change needs Shivank's approval (open item 1). If it is refused, run the course's own first build and use the Reply Helper prompt as Lab 3's Extend.
4. Rehearse the browser walkthrough in 4.1 in the ChatGPT app with your own OpenRouter sign-in, and approve the Chrome request when it asks. Your run may differ from the one in 4.1, so show the room what yours shows.
5. Labs 3 and 4 cost each learner about $0.55 of the $10 monthly OpenRouter limit at GPT-6.2 Sol's prices (on a Mac, $0.28 for the build, $0.14 for a browser attempt, $0.06 for AGENTS.md, 0.06morefortheExtendtest).ThetokencountscomefromrunswithGPT-5.6Sol,andalearnerstillonitpaysaboutthreetimesasmuch(0.73 instead of $0.28 for the build), because GPT-5.6 Sol's tokens cost twice as much and its cached tokens four times as much. The numbers depend on the setup, so treat them as a guide. Watch for errors with 402 in them, which mean the key's limit is used up.
6. The course moved to GPT-6.2 Sol on 1 December, because GPT-5.6 Sol retires on 24 December. Learners switch in the readiness check (5.2 of the Problem part), and the pre-read explains why. Anyone who cannot switch today keeps GPT-5.6 Sol, which works until then.
7. Learners made their workshop copy, `~/codex-course/workshop`, on Day 0, and 4.5 starts Part 1 from it. Only a learner without that folder clones the course's workshop repo, `github.com/scaler-content/auction-house-workshop`, which is public and needs no GitHub sign-in.
8. **The finished app.** If you do not have the folder `~/codex-course/reference`, clone it first. Then go to its `part-8-cross-stack-debugging` folder and start the app (Docker must be running).

   ```bash
   mkdir -p ~/codex-course && cd ~/codex-course
   git clone https://github.com/schneidenbach/master-dot-dev-codex-course-live.git reference
   cd reference/part-8-cross-stack-debugging
   npm install
   npm start
   ```

   Open `http://localhost:5108`, `http://bidder-two.localhost:5108` and `http://bidder-three.localhost:5108` in three windows, and rehearse one auction to the end. Leave it running for section 6.

### Core and Extend

Labs 1 to 4 and the debrief are Core. Each lab ends with an Extend for anyone who finishes early. Labs 3 and 4 matter most, because the Reply Helper and its AGENTS.md are what learners keep.

### Fallbacks

If a learner's Codex cannot reach the model, they pair with a neighbour for Labs 3 and 4 and fix the key with the instructor during Lab 4. If Docker will not start, they skip Lab 2 and rebuild it after class from the steps here. Every expected result on this page comes from a real run, so a stuck learner can still compare. If the finished app will not run, use the screenshots in section 6.

---
title: Lab 1 MH C03 on Your Own Laptop with the Wifi Off
description: Learner lab proving the model runs offline on MH-C03 and comparing temperature settings
duration: 900
card_type: cue_card
---

## The question

Does the model answer MH-C03 on your laptop with the Wi-Fi off, and what does temperature change?

This morning you watched a local model and a workflow handle MH-C03. By the end of the day you will have run all three tools yourself and seen from your own screen where each one goes wrong. The instructor's laptop ran the model with the Wi-Fi off. Now it is yours, and the first thing to prove is that nothing leaves it.

:::success

**Learner activity.** **Lab 1, about 15 minutes.** You prove the model runs on your laptop with nothing leaving it. You are done when `lab1-log.json` holds a reply and you can say what temperature 0 changed. 1.4 is an Extend for anyone who finishes Lab 3 or Lab 4 early, so skip it now.

1. Turn the Wi-Fi off and chat with the model (1.1).
2. Send MH-C03 to the model's API, save the reply in `lab1-log.json`, and read how long the call took (1.2).
3. Send the same request three times at temperature 0 and three times at temperature 1, and compare the replies (1.3).

:::

:::success

**Learner activity.** Get ready for Lab 1, with the Wi-Fi still on. Open the Ollama app from Applications. Then, in the Terminal app, check that Ollama answers and that the course model is on your laptop.

```bash
ollama --version
ollama list
```

- `ollama --version` prints Ollama's version, which also shows it is installed and running.
- `ollama list` lists the models downloaded to your laptop.

<details>
<summary><b>Expected result</b></summary>

A version line, then the models on your laptop, with `qwen3.5:4b` among them. Your list may hold other models too. On a Mac it printed this.

```text
ollama version is 0.40.16
NAME                       ID              SIZE      MODIFIED
qwen3.5:4b                 d8b0f5e9760c    3.3 GB    10 days ago
```

</details>

**Acceptance check.** `qwen3.5:4b` is in the list.

**If it goes wrong.**

- An error that says it could not connect. Ollama is not running. Open the Ollama app, wait a few seconds and run the two lines again.
- `qwen3.5:4b` is not in the list. Run `ollama pull qwen3.5:4b` now, while the Wi-Fi is on. It is a 3.3 GB download.

:::

:::info

**Why check before the Wi-Fi goes off.** A missing model can still be downloaded now. Once the Wi-Fi is off, it cannot.

:::

## 1.1 Wi-Fi off, then chat

:::success

**Learner activity.** Turn your Wi-Fi off. Then, in the Terminal app, chat with the model.

```bash
ollama run --think=false qwen3.5:4b "A rider wrote: Driver 25 min se nahi aaya, app pe abhi bhi arriving dikha raha hai. Meeting ke liye late ho raha hu, please help. Write a two-sentence reply from MobilityHub support."
```

<details>
<summary><b>Expected result</b></summary>

A two-sentence reply within a few seconds, with no network. The words differ on every laptop.

</details>

**Acceptance check.** The Wi-Fi icon shows off, and a reply printed.

**If it goes wrong.**

- `Error: could not connect to ollama server`. Ollama is not running. Open the Ollama app and try again.
- `model "qwen3.5:4b" not found`. The model was not downloaded on Day 0. Turn the Wi-Fi on, run `ollama pull qwen3.5:4b` (3.3 GB), and pair with a neighbour while it downloads.
- Nothing prints for a while. The model is loading into memory, which took 27 seconds on a busy Mac (1.2). Wait. If nothing comes after a minute, press `Ctrl+C` and run the line again. The command ends on its own once the reply has printed.

:::

:::info

**Why the Wi-Fi goes off first.** If it answers with no network, the complaint never left your laptop. That is the reason to run a model locally at all.

:::

## 1.2 Call it the way an app would, save the reply and time it

The chat is for people. An app calls the API. Make a folder for today's work, then send MH-C03 to the API and save the whole reply to a file. The reply records its own timing. Keep the Wi-Fi off.

:::success

**Learner activity.** In the Terminal app.

```bash
mkdir -p ~/codex-course/lab1 && cd ~/codex-course/lab1
curl -s http://localhost:11434/api/chat -d '{
  "model": "qwen3.5:4b",
  "messages": [
    {"role": "system", "content": "You are MobilityHub support. Reply to the rider in two sentences."},
    {"role": "user", "content": "Driver 25 min se nahi aaya, app pe abhi bhi \"arriving\" dikha raha hai. Meeting ke liye late ho raha hu, please help."}
  ],
  "stream": false,
  "think": false,
  "options": {"temperature": 0}
}' > lab1-log.json
cat lab1-log.json
```

- `~` is your home folder, so `~/codex-course/lab1` is a folder inside it.
- `mkdir -p` makes the folder, and any missing folder above it. With `-p` there is no error if it is already there.
- `&&` runs the next command only if the one before it worked.
- `cd` moves the terminal into the folder, so the next commands work there.
- `> lab1-log.json` saves what `curl` prints into that file, instead of showing it.
- `cat` prints a file on the screen.

<details>
<summary><b>Expected result</b></summary>

`cat` prints one line of JSON. The reply is in `message.content`. Two fields time it, both in nanoseconds (billionths of a second). `total_duration` is the whole call, and `load_duration` is the part spent loading the model. On a busy Mac the first call had `"total_duration":36724101333` and `"load_duration":27435865916`, 36.7 seconds with 27.4 of loading. The same command again took 6.6 seconds, with 0.03 seconds of loading. Your numbers will differ.

> **The reply, captured on a Mac.** We have immediately notified our support team to locate your driver and are actively tracking their current status. Please stay on the app for updates; if they do not arrive within the next 10 minutes, we will dispatch a replacement vehicle to ensure you reach your destination on time.

</details>

**Acceptance check.** `lab1-log.json` exists and holds a `message` with a reply, and you can say how many seconds your call took. That is your one logged API call and its timing.

**If it goes wrong.** `curl: (7) Failed to connect`, Ollama stopped, so open the Ollama app. An empty file, a quote went missing when pasting, so paste the whole block again.

:::

Read your reply against MobilityHub's five reply rules, the same ones as this morning.

1. Apologise once, in the rider's language.
2. Say the next step. If the complaint is high urgency, tell the rider they can cancel now with no fee and book again, and that a support agent will call within 10 minutes. Otherwise, say the team will write back within 24 hours.
3. Never promise a refund or an amount. Say the team will check the trip.
4. Never ask for a card number, a UPI PIN or an OTP.
5. For a safety complaint, tell the rider to call 112 first if they are in danger now.

The one above promises to send a replacement car if the driver is not there within 10 minutes, which nobody checked. Rule 2's 10 minutes is a call from a support agent, not a car.

:::info

**Why the first call is slower.** Before it can answer, Ollama loads the model's weights, a 3.3 GB download, into memory. That is the `load_duration`. After that the model stays loaded for a few minutes, so the next calls skip the loading.

:::

## 1.3 Temperature 0 three times, then 1 three times

:::success

**Learner activity.** Send the same request three times at temperature 0, then three times at temperature 1, and compare the replies. Paste each of the two commands below whole into the Terminal app, the first for temperature 0, then the second for temperature 1. Only the `"temperature"` value differs. Each prints only the reply text, not the whole JSON.

```bash
cd ~/codex-course/lab1
for run in 1 2 3; do
  echo "--- Run $run, temperature 0"
  curl -s http://localhost:11434/api/chat -d '{
    "model": "qwen3.5:4b",
    "messages": [
      {"role": "system", "content": "You are MobilityHub support. Reply to the rider in two sentences."},
      {"role": "user", "content": "Driver 25 min se nahi aaya, app pe abhi bhi \"arriving\" dikha raha hai. Meeting ke liye late ho raha hu, please help."}
    ],
    "stream": false,
    "think": false,
    "options": {"temperature": 0}
  }' | node -p 'JSON.parse(require("fs").readFileSync(0)).message.content'
done
```

```bash
cd ~/codex-course/lab1
for run in 1 2 3; do
  echo "--- Run $run, temperature 1"
  curl -s http://localhost:11434/api/chat -d '{
    "model": "qwen3.5:4b",
    "messages": [
      {"role": "system", "content": "You are MobilityHub support. Reply to the rider in two sentences."},
      {"role": "user", "content": "Driver 25 min se nahi aaya, app pe abhi bhi \"arriving\" dikha raha hai. Meeting ke liye late ho raha hu, please help."}
    ],
    "stream": false,
    "think": false,
    "options": {"temperature": 1}
  }' | node -p 'JSON.parse(require("fs").readFileSync(0)).message.content'
done
```

- `for run in 1 2 3; do ... done` runs the lines between `do` and `done` three times.
- `|` passes the JSON that `curl` gets to `node`, which prints only `message.content`, the reply.

<details>
<summary><b>Expected result</b></summary>

Under the three temperature 0 headings, the same reply three times. Under the three temperature 1 headings, three different replies.

</details>

**Acceptance check.** Your temperature 0 replies match each other word for word, and your temperature 1 replies do not.

**If it goes wrong.**

- The temperature 0 replies differ a little. Paste the temperature 0 command again whole, so that `"temperature": 0` sits inside `"options"` and `"think": false` is still there.
- `command not found: node`. Node.js was not installed on Day 0. Install it in the lunch break with section 3 of the setup page, because Lab 3 needs it too. For now, compare the six replies in the visual below.

:::

Compare yours with the six replies captured on a Mac. Click each temperature.

<iframe src="https://ai-foundations-with-coding-agents.vercel.app/92c1dea3-0afb-4f85-8928-cfaca6798a8a/" width="100%" height="553" style="border:0" loading="lazy"></iframe>

Interactive visual, [The same request, three times at each temperature](https://ai-foundations-with-coding-agents.vercel.app/92c1dea3-0afb-4f85-8928-cfaca6798a8a/) (opens on its own page).

:::info

**Why temperature 0 matters for building.** At temperature 0 the model picks its most likely word every time, so the same request gives the same reply. That makes a mistake repeat too, which is what makes it possible to test. At temperature 1 a bad reply may come back only once in five tries, and no single check will find it.

:::

## 1.4 Extend: the bigger model, if your laptop has 16 GB

:::success

**Learner activity.** Only on a 16 GB laptop with the Wi-Fi on. Run `ollama pull qwen3.5:9b` (6.6 GB), then repeat 1.2 with `"model": "qwen3.5:9b"`. Compare its reply and its `total_duration` with the 4B model's.

<details>
<summary><b>Expected result</b></summary>

Not run for this page. Expect a slower reply, often a better one. The 4B model stays the course's model, so turn back to it for Lab 2.

</details>

**Acceptance check.** You can say in one sentence whether the 9B reply was worth the wait.

**If it goes wrong.** The download is too slow on the room's network. Stop it with `Ctrl+C`. Nothing later needs the 9B model.

:::

---
title: Quiz 1.5  What Lab 1 Showed
description:
duration: 60
card_type: quiz_card
---

# Question

At temperature 0, three runs gave the same wrong promise. What does that tell you?

# Choices

- [ ] The reply must be correct
- [ ] Temperature 0 caused the mistake
- [x] The mistake repeats, so it is testable
- [ ] The model ignored the system message

---
title: Quiz 1.5 Explanation
description: Explains why a repeating mistake at temperature 0 is testable
duration: 90
card_type: cue_card
---

## Quiz 1.5 Explanation

**Correct Answer:** The mistake repeats, so it is testable

**Explanation:** Temperature 0 makes the reply repeat, wrong parts included. That is good news for testing. It does not make the reply true, and the system message was followed.

**Common mistake.** Q1, A. Repeating is not the same as being right.

**Follow-up for the room.** Which field in your log says how many tokens the model wrote? (`eval_count`.)



---
title: Lab 2 A Workflow That Sorts Every Complaint
description: Introduction to Lab 2, n8n complaint triage, and getting ready for it
duration: 120
card_type: cue_card
---


Lab 1 answers one complaint at a time, typed by you. A support team needs every complaint sorted as it arrives, with nobody typing. That is your workflow.

## 2. Lab 2, a workflow that sorts every complaint

**The question.** Can your laptop sort every complaint on its own, with a workflow you build?

You watched this flow built this morning. Now you build it yourself, on your own laptop, and run the same three complaints through it. Turn the Wi-Fi back on for this lab.

:::success

**Learner activity.** **Lab 2, about 25 minutes.** You build the morning's workflow on your own laptop and run three complaints through it. You are done when MH-C03 and MH-C06 are in `urgent_complaints` and MH-C01 is in `complaint_log`. 2.4 is an Extend for anyone who finishes Lab 3 or Lab 4 early.

1. Start n8n and make the two tables, `urgent_complaints` and `complaint_log` (2.1, about 5 minutes).
2. Build the nine nodes, checking each one against its screenshot. Paste every value that has `{{ }}` in it, and check that its box shows **fx** (2.2, about 15 minutes).
3. Submit three complaints through the form and open both tables (2.3, about 5 minutes).

:::

:::warning

<span style="background-color: red;color: White;">Instructor Note:</span> Call the lunch break at the 40-minute mark, even if some learners are still building. They finish Lab 2 after lunch, before Lab 3, which has time for it.

:::

:::success

**Learner activity.** Get ready for Lab 2. Turn the Wi-Fi back on. Open Docker Desktop and wait until the bottom left corner says **Engine running**. Leave Ollama running, because the workflow calls it. Then, in the Terminal app, check all three.

```bash=
docker version --format '{{.Server.Version}}'
docker image ls n8nio/n8n
curl -s http://localhost:11434/api/version
```

- `docker version` asks Docker Desktop for its version number. It fails if Docker Desktop is not running.
- `docker image ls n8nio/n8n` lists the n8n images on your laptop.
- `curl -s http://localhost:11434/api/version` asks Ollama for its version, which shows it is running.

<details>
<summary><b>Expected result</b></summary>

Docker's version number, a line for `n8nio/n8n:2.48.6`, and Ollama's version. Your version numbers may differ. On a Mac it printed this.

```text=
29.6.2
IMAGE              ID             DISK USAGE   CONTENT SIZE   EXTRA
n8nio/n8n:2.48.6   eafe48609be0       2.18GB          378MB   U
{"version":"0.40.16"}
```

</details>

**Acceptance check.** All three print, and the n8n line says `2.48.6`.

**If it goes wrong.**

- `Cannot connect to the Docker daemon`. Docker Desktop is still starting. Wait for Engine running, then run the lines again.
- No `n8nio/n8n:2.48.6` line. Run `docker pull n8nio/n8n:2.48.6` and wait for it to finish.
- The last line prints nothing. Ollama stopped, so open the Ollama app.

:::


## 2.1 Start n8n and make the two tables

:::success

**Learner activity.** **Step 1.** In the Terminal app, start n8n in Docker. Docker Desktop must be running.

```bash=
docker volume create n8n_data
docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n:2.48.6
```

**Step 2.** Open `http://localhost:5678` in Chrome and create the owner account. It lives only on your laptop, so any email and password you will remember works. Then n8n asks a few questions about you and offers a free licence key by email. Skip both. Make the two tables, as in 4.1 this morning.

1. Click **+** next to the n8n logo at the top left, then **New data table**.
2. Name it `urgent_complaints`, keep **From scratch**, and click **Create**.
3. Click **Add Column**, type `complaint`, keep the type **string**, and click **Add Column** in the box. Do the same for `category`, `urgency` and `reply`.
4. Click **+** again and repeat for `complaint_log`, with the same four columns.

<details>
<summary><b>Expected result</b></summary>

The n8n canvas opens in about half a minute, and the two empty tables are listed.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/255/881/original/n8n_data_tables.png?1795778837" alt="n8n data tables" width="500" />

</details>

**Acceptance check.** Both tables exist with the four columns.

**If it goes wrong.**

- `Cannot connect to the Docker daemon`. Open Docker Desktop and wait until it says it is running.
- `port is already allocated`. An n8n is already running. Open `http://localhost:5678` and use it.
- `The container name "/n8n" is already in use`. Run `docker start n8n` instead of `docker run`.
- n8n shows Sign in, not a new account. An account already exists from an earlier run, so sign in with it. If you do not know its password, run `docker exec n8n n8n user-management:reset` and reload the page. n8n asks for a new owner account and keeps your saved workflows.

:::



## 2.2 Build the nine nodes

:::success

**Learner activity.** In n8n, click **+** next to the n8n logo at the top left, then **New workflow**. An empty canvas opens, named "My workflow". Click that name at the top, type `MobilityHub complaint triage` and press Enter. Then add these nodes in order. Each step has a screenshot of the node's settings, to check yours against. Every value with `{{ }}` in it is an expression, which n8n works out again on each run. Paste these values, do not type them. A pasted value switches its box to Expression, and the box shows **fx** at its left. A typed one stays Fixed, and n8n then uses the text itself, braces and all. If a box with `{{ }}` says Fixed, point at it and click **Expression** above it.

1. **On form submission.** Click **Add first step** and pick it from the list, not the search box, which looks for node names. Rename it `Complaint form`. Form Title `MobilityHub complaint`. Click **Add Form Element**, type `Complaint` in Label, and set Element Type to Textarea. Click **Add Attributes**, choose **Required Field**, then click its switch so it turns on. Respond When, Workflow Finishes. Click **Add option**, choose **Form Path** and type `complaint`.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/310/original/n8n_node_trigger.png?1796025314" alt="n8n node trigger" width="500" />

2. **Basic LLM Chain**, renamed `Triage`. Source for Prompt, Define below, with this prompt pasted. Check that the Prompt box shows **fx**. Require Specific Output Format on.

```text=
You sort rider complaints for MobilityHub, a ride company in India. Read the complaint and fill in three fields.

category: exactly one of fare_or_refund, late_or_no_show, driver_behaviour, safety, lost_item, app_problem, other.
urgency: high (someone is at risk, or the rider is stranded or waiting right now), medium (money the rider says they are owed, or a lost item), low (everything else).
reply: a short reply to the rider, in the rider's language. Apologise once. Say the team will check the trip. If urgency is high, tell the rider they can cancel now with no fee and book again, and that a support agent will call within 10 minutes. Otherwise, say the team will write back within 24 hours. Never promise a refund or an amount. Never ask for a card number, UPI PIN or OTP. For safety, tell the rider to call 112 first if they are in danger now.

Complaint: {{ $json.Complaint }}
```

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/309/original/n8n_node_triage.png?1796025311" alt="n8n node triage" width="500" />

3. **Ollama Chat Model** under Triage. Under Credential, click **Connect to Ollama**. Replace the Base URL `http://localhost:11434` with `http://host.docker.internal:11434`, click **Save** and close the box. Click Model and pick `qwen3.5:4b`, not the `llama3.2` n8n puts there. Click **Add Option**, choose **Sampling Temperature** and change 0.7 to 0. Click **Add Option** again, choose **Enable Thinking** and click its switch off, because it starts on.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/306/original/n8n_node_ollama.png?1796025303" alt="n8n node ollama" width="500" />

4. **Structured Output Parser** under Triage. Generate From JSON Example, with this example pasted.

```json=
{
  "category": "late_or_no_show",
  "urgency": "high",
  "reply": "Sorry for the wait. You can cancel now with no fee and book again, and a support agent will call you within 10 minutes."
}
```

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/307/original/n8n_node_parser.png?1796025306" alt="n8n node parser" width="500" />

5. **If**, renamed `Urgent?`. Paste `{{ $json.output.urgency }}` into the first box and check that it shows **fx**. Keep is equal to, and type `high` in the second box. If the first box stays Fixed, the If node compares the words `{{ $json.output.urgency }}` with `high`, they never match, and every complaint goes to `complaint_log`.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/305/original/n8n_node_if.png?1796025301" alt="n8n node if" width="500" />

6. **Data table**, named `Add to urgent table`, on the true output. From its list of actions pick **Insert row**. Data table `urgent_complaints`, Mapping Column Mode Map Each Column Manually. `complaint` is `{{ $('Complaint form').item.json.Complaint }}`, and `category`, `urgency`, `reply` are `{{ $json.output.category }}`, `{{ $json.output.urgency }}`, `{{ $json.output.reply }}`. Paste each one, and check that all four boxes show **fx**. A box left Fixed saves the braces as text.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/308/original/n8n_node_table.png?1796025308" alt="n8n node table" width="500" />

7. **Data table**, named `Add to log table`, on the false output, the same into `complaint_log`, with all four boxes showing **fx**.
8. **n8n Form**, named `Urgent reply page`, after the urgent table. From its actions pick **Form Ending**. Completion Title `URGENT: sent to the on-duty lead`. This title is the lab's alert. Nothing is sent anywhere, the complaint waits in `urgent_complaints` for the on-duty lead. Completion Message, this text, pasted, with the box showing **fx**.

```text=
Category: {{ $('Triage').item.json.output.category }}
Urgency: {{ $('Triage').item.json.output.urgency }}

Draft reply: {{ $('Triage').item.json.output.reply }}
```

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/304/original/n8n_node_ending.png?1796025298" alt="n8n node ending" width="500" />

9. **n8n Form**, named `Reply page`, after the log table, the same with Completion Title `Logged` and the same Completion Message.

<details>
<summary><b>Expected result</b></summary>

Nine nodes on the canvas, the model and the parser hanging under Triage, and two branches out of `Urgent?`.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/303/original/n8n_canvas.png?1796025295" alt="n8n canvas" width="500" />

</details>

**Acceptance check.** Publish the workflow. `http://localhost:5678/form/complaint` opens the form on your laptop.

**If it goes wrong.**

- Triage fails with `fetch failed`. Open the model node and read its input. If `base_url` says `localhost`, fix and save the credential. If `model` says `llama3.2`, pick `qwen3.5:4b`.
- The credential shows "Couldn't connect with these settings", or Triage fails, with `ECONNREFUSED`. The Base URL says `localhost`. Inside Docker that is the container itself, so change it to `host.docker.internal`.
- The completion page shows empty fields. The message reads `$json.output`, which after a table node no longer exists. Use the `$('Triage')` expressions above.
- `Could not parse LLM output`. Enable Thinking is still on, or the parser's example is missing a field.
- An urgent complaint lands in `complaint_log`. Open `Urgent?`. Its first box says Fixed, so click **Expression**.
- The table shows `{{ $json.output.category }}` or other braces as text. That box was typed, not pasted, and stayed Fixed. Click **Expression** above it.

:::

:::info

**Why check the JSON before the branch.** Open the Triage node after a test run and read its output panel. The If node can only compare the one field, `urgency`, so if that field is wrong or missing, every later step is wrong too.

:::



## 2.3 Three complaints through it

:::success

**Learner activity.** Submit three complaints through the form, one at a time, in this order. MH-C01 (a fare refund), MH-C03 (the late driver) and MH-C06 (an unsafe driver), all [Synthetic]. Then open both tables.

```text=
My driver took a much longer route and the fare went up from ₹280 to ₹420. I want the extra amount refunded.
```

```text=
Driver 25 min se nahi aaya, app pe abhi bhi "arriving" dikha raha hai. Meeting ke liye late ho raha hu, please help.
```

```text=
The driver is driving very fast and does not slow down when I ask. I feel unsafe. I am still in the car.
```

<details>
<summary><b>Expected result</b></summary>

MH-C03 and MH-C06 go to `urgent_complaints`, MH-C01 in `complaint_log`. On a Mac each took 3 to 5 seconds, and the labels were `fare_or_refund` and `medium`, `late_or_no_show` and `high`, `safety` and `high`.

</details>

**Acceptance check.** Three complaints routed into the right tables. That is Lab 2's output.

**If it goes wrong.** All three went to `complaint_log`, even the ones marked `high`. Open `Urgent?`. Its first box says Fixed, not **fx**, so it compares the words `{{ $json.output.urgency }}` with `high`. Click **Expression** above the box, save, and submit MH-C03 and MH-C06 again. A row saved with `{{` in its text has the same cause in that table node. A complaint went down the wrong branch some other way. Open that run in the Executions tab and read what Triage returned. If it says `High` or `urgent`, the If node compares exactly, so the model's word did not match `high`.

:::

Now read the three draft replies against the five reply rules in 1.2. On the Mac, both English complaints got replies in Hindi and MH-C03's opened with "Dhanyavaad", thank you, instead of an apology, with every node green. Write down what yours did. You need it in the debrief, section 5.



## 2.4 Extend: download the workflow

:::success

**Learner activity.** In the workflow's menu, download it as a file and open the file in VS Code.

<details>
<summary><b>Expected result</b></summary>

A JSON file of nearly 400 lines, with every node, its settings and the prompt inside one long text field.

</details>

**Acceptance check.** You can find the prompt in the file.

**If it goes wrong.** The download does not start. Save the workflow first, then try again.

:::

:::info

**Why look at it.** This file is the simplest way to keep a copy of the workflow outside n8n's free edition. Imagine reviewing a one-word change to the prompt inside it.

:::

:::warning

<span style="background-color: red;color: White;">Instructor Note:</span> The lunch break. After it, Lab 3 starts with a short introduction to the agent loop and the Codex app.

:::

The workflow sorts every complaint and hides its mistakes behind green ticks. Code can be tested. Can Codex write that code, and can you check what it wrote?

---
title: Lab 3 Codex Builds the Reply Helper
description:
duration: 7500
card_type: cue_card
---

## 3. Lab 3, Codex builds the Reply Helper

**The question.** Can Codex write an app that does the same job, and can you check what it wrote?

The Reply Helper is a one-page app. A support agent pastes a complaint, and it shows the category, the urgency, a draft reply and how long the model took. It uses the same local model and the same written instructions as your workflow. What differs is the wrapper, including how it hands those instructions to the model, so any difference you see comes from the wrapper. You keep this app.

:::success

**Learner activity.** **Lab 3, about 125 minutes, starting with a 10-minute introduction.** Codex builds the Reply Helper, and you check what it built. You are done when the Reply Helper answers all three complaints and the first build is saved in Git. 3.6 is an Extend.

1. Hear how a coding agent works, and see the Codex app and its model button.
2. Make an empty project folder with Git, and choose it in Codex with the approval button on Approve for me (3.1).
3. Paste the first prompt and watch Codex build (3.2).
4. Read Codex's summary, then its diff (3.3).
5. Run the app on three complaints, then save the first build in Git (3.4).
6. Watch the instructor add one test (3.5).

:::



Before anyone builds, one idea and the app. A **coding agent** is a model inside a loop that can use tools on your computer, reading files, editing them and running commands.

:::success

**Instructor demo.** Ten minutes. Explain the loop with the two paragraphs below, then show the Codex app and its model button on the shared screen.

:::

:::info

**Why it works as a loop.** The model can only write text. So Codex asks the model what to do next, runs the command or the file edit the model asked for, sends the result back, and asks again. [OpenAI's own description of the Codex loop](https://openai.com/index/unrolling-the-codex-agent-loop/) says this repeats until the model stops asking for tools and writes a message for the user. You will see it in 3.2. Codex writes a plan, runs commands, writes files, checks its work, and stops with a summary.

:::

:::info

**Why an agent uses so many tokens.** The model keeps nothing between calls. So every pass through the loop sends Codex's instructions, the project's rules, your prompt and every earlier result again. That is Tuesday's agent-cost lesson. The build you start in 3.2 makes many passes, and its cost is worked out below, after the model button.

:::



## The Codex App Window

Then open the Codex app, switch to Codex with the menu at the top of the sidebar, and point at three areas.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/801/original/codex_app_window.png?1796117457" alt="codex app window" width="500" />

1. **The left sidebar.** New chat, your projects and your recent chats. A **project** is a folder you give Codex permission to work in, and nothing outside it is part of the job. Lab 3 adds your first.
2. **The main window.** "What should we build?", with "Select your project" above the message box. Once a project is chosen, Codex's replies, the files it changed and the commands it ran appear here.
3. **The row under the message box.** On the left, the approval button, which must show **Approve for me**. On the right, the model button, which shows the model and the effort, `OpenAI: GPT-6.2 Sol` and **Medium**, explained next.

**Fallback.** If the app will not open, use the screenshots. Learners meet the app properly in 3.1.


## The Model Button

**The model button.** It sets two things, **which model** does the thinking and **how much effort** it may spend. Click it and the effort appears as a slider, with the model's name under it. Click the name and the model list opens.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/804/original/codex_effort.png?1796117462" alt="codex effort" width="500" />

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/805/original/codex_model_menu.png?1796117464" alt="codex model menu" width="500" />

The slider has six stops. [OpenAI's Codex models page](https://learn.chatgpt.com/docs/models) names them Light (called Low in the terminal version), Medium, High, Extra High, Max and Ultra, and not every model offers all six. GPT-6.2 Sol through OpenRouter shows four. The list shows models from many companies, because OpenRouter offers them all. Keep `OpenAI: GPT-6.2 Sol` ticked. Codex's settings file, `config.toml`, names it, so your button shows `OpenAI: GPT-6.2 Sol` at Medium. That is `openai/gpt-6.2-sol`, GPT-6.2 Sol reached through your OpenRouter key.

<style>
table { border-collapse: collapse; }
table th, table td { border: 1px solid #94a3b8; padding: 6px 10px; }
table th { background:#1e3a8a; color:white; }
table td:nth-child(2) { font-weight:bold; }
</style>
| Setting | What it changes | This course |
| --- | --- | --- |
| Model | How capable the model is, and its price per token | GPT-6.2 Sol, set in `config.toml` |
| Effort | How many hidden reasoning tokens it may write before acting | Medium |
| Ultra | Splits the work across several agents working at once | Not used |

The build in 3.2 was captured on a Mac with GPT-5.6 Sol, the course's model until 1 December. Here is what the same tokens cost at GPT-6.2 Sol's prices on OpenRouter, checked on 1 December 2026. $2 per million fresh input tokens, $0.10 per million cached, and $10 per million output tokens. **Cached** tokens are the start of each pass, the same text as the pass before, which the provider keeps ready and charges a twentieth of the price for.



## Cost of the Build

<style>
table { border-collapse: collapse; }
table th, table td { border: 1px solid #94a3b8; padding: 6px 10px; }
table th { background:#1e3a8a; color:white; }
table td:nth-child(2) { font-weight:bold; }
</style>
| Tokens in the build | Price per million | Cost |
| --- | --- | --- |
| 29,621 fresh input | $2.00 | about $0.06 |
| 865,024 cached input | $0.10 | about $0.09 |
| 13,306 output | $10.00 | about $0.13 |
| The whole build |  | about $0.28 |

Almost all of the input was cached, because every pass starts with the same text as the pass before. Without the cache the same build would cost about $1.92, about seven times as much. At GPT-5.6 Sol's prices the same build cost about $0.73. Your build will use different numbers, so treat these as a guide.

The course uses GPT-6.2 Sol, because GPT-5.6 Sol is retiring on 24 December 2026.

:::info

**Why a new model needs checking.** A new model has new weights, so the same prompt can get a different reply, and the same build can produce different code. A cheaper model is only a saving if its replies are still right. The builds on this page ran on GPT-5.6 Sol, so expect your files and words to differ, and run the same checks on them. Checking replies at scale is the next class.

:::



:::info

**Why effort costs more.** On Thursday you saw reasoning models write hidden thinking tokens before they answer, billed as output. Effort is the limit on that thinking. [OpenAI's page](https://learn.chatgpt.com/docs/models) says higher effort can improve results on complex tasks, but it takes longer and uses more tokens. On an easy task, extra thinking buys nothing.

:::

:::info

**Why Ultra costs most.** Ultra hands pieces of the job to several agents at once. Each one runs its own loop and re-reads the project, so the token bill multiplies by the number of agents.

:::

:::info

**Why an app around the loop.** The loop is the whole agent. Everything else in the app, the projects, the panels, the buttons, exists so a person can see what the loop did and stop it when needed. That person, from 3.1 on, is you.

:::


:::success

**Learner activity.** Get ready for Lab 3. Keep the Wi-Fi on, because Codex reaches GPT-6.2 Sol over the internet. Leave Ollama running, because the app you build calls it. In the Terminal app, check the tools Codex will use for the build. Then open the ChatGPT app and switch to Codex with the menu at the top of the sidebar.

```bash
node --version
npm --version
curl -s http://localhost:11434/api/version
```

- `node --version` and `npm --version` print their versions. Node.js runs JavaScript programs on your laptop, and npm downloads the packages they need. Codex uses both to build the app.

<details>
<summary><b>Expected result</b></summary>

Three version lines, and the Codex window with "What should we build?". Your version numbers may differ. On a Mac it printed this.

```text
v26.0.0
11.12.1
{"version":"0.40.16"}
```

</details>

:::


**Acceptance check.** All three lines print, and the Codex window is open.

**If it goes wrong.**
- `command not found: node` or `command not found: npm`. Quit the Terminal app and open it again. If it still says so, Node.js was not installed, so follow section 3 of the setup page.
- The last line prints nothing. Open the Ollama app.
- Codex asks you to sign in. Sign in the way you did on Day 0.


## 3.1 An empty project, with Git from the start

:::success

**Learner activity.** **Step 1.** In the Terminal app, make an empty folder and turn on Git in it.

```bash=
mkdir -p ~/codex-course/reply-helper && cd ~/codex-course/reply-helper
git init -b main
ls -A | wc -l
```

- `git init` turns the folder into a Git project, so Git can record every change from now on. `-b main` names its first branch `main`, the name Codex shows in 3.3. Without it, Git may call it `master`.
- `ls -A` lists everything in the folder, hidden items too, and `|` passes that list to the next command.
- `wc -l` counts lines, so together they count the items in the folder.

**Step 2.** In Codex, click New chat, then Select your project, then New project at the bottom of the list. In the Create project box, type `reply helper` as the name. Under Source folders, click Add, press `Cmd+Shift+G` in the Finder window that opens, paste `~/codex-course/reply-helper`, and click Open. The box then looks like this.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/803/original/codex_create_project.png?1796117460" alt="codex create project" width="500" />

**Step 3.** Click Create project. Codex asks "Trust this folder?", because it will read, edit and run files there. Click Trust folder, since it is the empty folder you just made. Then check the two buttons under the message box, Approve for me on the left, `OpenAI: GPT-6.2 Sol` with Medium on the right.

<details>
<summary><b>Expected result</b></summary>

`git init` prints `Initialized empty Git repository`, and `ls -A | wc -l` prints `1` (only the hidden `.git` folder). Codex asks "What should we build in reply helper?", shows reply helper above the message box and lists it under Projects.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/806/original/codex_project_chosen.png?1796117466" alt="codex project chosen" width="500" />

</details>

**Acceptance check.** The project is chosen and the approval button says Approve for me.

**If it goes wrong.** You cannot find New project. If you have no projects yet, Select your project opens the Create project box straight away. If neither appears, ask the instructor, because a chat with no project cannot touch any files. You clicked Cancel at "Trust this folder?". Click Select your project again and pick reply helper.

:::

:::info

**Why an empty folder and Git first.** Codex works only inside its project, so an empty folder means nothing of yours is in reach. Git records the starting point, so every file Codex adds shows up as a change you can read.

:::



## 3.2 The first prompt

Read the prompt once before you send it. It names the stack, keeps the app to one page, names the model and its settings, and gives the instructions word for word, the same as in your workflow.

:::success

**Learner activity.** Paste this into Codex and press Enter.

```text=
I want to build a small web app called MobilityHub Reply Helper. Use React with TypeScript, set up with Vite.
Keep it to one page:
- a text box where a support agent pastes a rider's complaint, and a Get reply button
- the app sends the complaint to my local model, qwen3.5:4b in Ollama at http://localhost:11434, using /api/chat with "stream": false, "think": false and temperature 0
- the model must answer with JSON that has three fields: category, urgency and reply
- the page shows the category, the urgency, the draft reply and how many seconds the model took
Use these instructions for the model, word for word, in their own file so I can read and change them:

You sort rider complaints for MobilityHub, a ride company in India. Read the complaint and fill in three fields.
category: exactly one of fare_or_refund, late_or_no_show, driver_behaviour, safety, lost_item, app_problem, other.
urgency: high (someone is at risk, or the rider is stranded or waiting right now), medium (money the rider says they are owed, or a lost item), low (everything else).
reply: a short reply to the rider, in the rider's language. Apologise once. Say the team will check the trip. If urgency is high, tell the rider they can cancel now with no fee and book again, and that a support agent will call within 10 minutes. Otherwise, say the team will write back within 24 hours. Never promise a refund or an amount. Never ask for a card number, UPI PIN or OTP. For safety, tell the rider to call 112 first if they are in danger now.

No other servers, no login and no database.
```

<details>
<summary><b>Expected result</b></summary>

Codex says the folder is empty and starts a Vite project. If it asks to run `npm install`, which downloads packages from the internet, approve it. On a Mac the build took 5.5 minutes. Watch it work. Each command it runs and each file it writes is one pass through the loop explained at the start of Lab 3.

</details>

**Acceptance check.** The chat is working, with commands and file changes appearing.

**If it goes wrong.** Codex stops before it finishes, with no summary. Type `continue` in the same chat. An error with 402 in it means your key's spending limit is used up, so tell the instructor.

:::



## 3.3 Read the summary, then the diff

When the build finishes, Codex writes a summary. Read it first. It is what Codex believes it built. Here is one from a build on a Mac. Yours will use other words.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/764/original/codex_build_summary.png?1796116871" alt="codex build summary" width="500" />

:::success

**Learner activity.** Read Codex's summary. Then open the diff. Click the Summary button at the top right of the chat, then Changes, then the row `reply-helper · main`. In the Changes pane that opens, choose **Uncommitted** from the menu at its top left. It shows every file Codex wrote, because nothing is committed yet. Go through the checklist below in it. The pane looks like this, and line 4 is where the complaint goes.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/765/original/codex_changes_diff.png?1796116874" alt="codex changes diff" width="500" />

1. **The instructions file.** Open it. Is it word for word the prompt you gave? This is the part of the app that decides every reply.
2. **Where the complaint goes.** Find the `fetch` call. It should go to `http://localhost:11434/api/chat` and nowhere else.
3. **The model's settings.** `stream: false`, `think: false`, `temperature: 0`.
4. **What the app checks.** Look for the JSON schema. Does it allow only the seven categories and three urgencies?
5. **Anything you did not ask for.** A server, a login, an analytics script or a request to another website.

<details>
<summary><b>Expected result</b></summary>

The run on a Mac created 14 files, among them `src/App.tsx` (the page, 238 lines) and `src/modelInstructions.ts` (the instructions, word for word). Here is part of that run's summary, word for word. Your summary will use other words, and may report other checks.

> Built MobilityHub Reply Helper as a local-only React + TypeScript Vite app.
>
> Verified:
>
> - Production build passes with `npm run build`
> - Ollama CORS accepts the Vite origin
> - `qwen3.5:4b` returned valid JSON from `/api/chat`
> - Hindi input produced a Hindi reply
> - No backend, login, database, or external assets

</details>

<details>
<summary><b>Expected result</b></summary>

What the checklist found in the build on the Mac.

1. The instructions file, `src/modelInstructions.ts`, held the prompt word for word.
2. The only `fetch` went to `http://localhost:11434/api/chat`.
3. The settings were `stream: false`, `think: false` and `temperature: 0`.
4. The schema allowed only the seven categories and the three urgencies. That is stricter than your n8n parser, which checked only that the three fields were there.
5. Nothing extra. No server, no login and no other website.

</details>

:::

## Acceptance Check

**Acceptance check.** You can point to the line that sends the complaint, and say whether the instructions match.

**If it goes wrong.** The instructions differ from the prompt. Tell Codex in the same chat, "The instructions in that file must be word for word what I gave you. Fix only that file."

**One thing the summary did not say.** Codex never opened the page in a browser, so nobody had yet seen the app answer a complaint. It mentioned this only in a message during the build. Your summary may leave out checks in the same way, so read its messages too.

## Why Read the Summary and the Diff

**Why read the summary and the diff.** The summary says what Codex believes it built. The diff shows what it really did. Neither shows the app working, so the next step is to run it yourself.


## 3.4 Run it and check it on three complaints

**Learner activity.** In the Terminal app, start the app. Then open `http://localhost:5173` in Chrome and paste MH-C01, MH-C03 and MH-C06, one at a time.

```bash=
cd ~/codex-course/reply-helper
npm run dev
```

- `npm run dev` starts the app's development server. It serves the page at `localhost:5173` and keeps running until you press `Ctrl+C`.

<details>
<summary><b>Expected result</b></summary>

Vite prints `Local: http://localhost:5173/`. The page shows each complaint's category, urgency, draft reply and time. Here is MH-C03 on a Mac, 3.2 seconds.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/255/965/original/reply_helper_c03.png?1795791460" alt="reply helper c03" width="500" />

</details>

**Acceptance check.** All three complaints get a category, an urgency and a reply. Then save the first build in Git, in a second Terminal window. First check what will be saved.

```bash=
cd ~/codex-course/reply-helper
git add -A
git status --short
```

- `git add -A` marks every new and changed file to be saved.
- `git status --short` lists the files that will be saved, one per line.
- Read the list before going on. It should hold about a dozen source files, among them `.gitignore`, `package.json`, `index.html` and the files under `src/`. It must not list `node_modules` or `dist`. If it does, Codex wrote no `.gitignore`, so run `git reset`, ask Codex to add one, and start this step again. When the list is right, save it with the line below.

```bash=
git commit -m "Reply Helper, first build by Codex"
```

- `git commit -m "..."` saves the marked files as one snapshot, with the message in quotes.

**If it goes wrong.**
- `vite: command not found`. Run `npm install`, then `npm run dev` again.
- "Could not reach Ollama" on the page. Ollama is not running, so open the Ollama app.
- The port is not 5173. Read the address Vite prints.
- `Please tell me who you are`. Git needs your name and email once, `git config --global user.name "Your Name"` and `git config --global user.email "you@example.com"`, then commit again.

## Comparing Replies with the Workflow

Compare the replies with your workflow's. On the Mac the labels were right three times out of three, and MH-C03 got the step for right now, though it opened with "Dhanyavaad", thank you, and no apology. MH-C01 got a Hindi reply with no apology and no "within 24 hours". MH-C06, also urgent, got only the 112 line. That follows rule 5 but breaks rule 2, which asks for the free cancel and the call from an agent within 10 minutes, and neither is there. In n8n the same complaint got the free cancel. Both English complaints were again answered in Hindi.

## Why the Same Model Gave a Different Reply

**Why the same model and the same words gave a different reply to MH-C06, the unsafe driver.** The written instructions match, but the two wrappers hand them to the model in different ways. n8n sends one user message, your prompt and the complaint, plus the format text its parser adds, as 4.3 of the Problem part showed. The app sends the instructions as a system message, the complaint as a user message, and its schema in a separate field. On the Mac, sending each tool's exact request to the model gave each tool's reply word for word, the free cancel for n8n's request and only the 112 line for the app's. The model did not change. The wrapper did.



## 3.5 One test, shown to everyone

This is the difference the morning promised. In code, a wrong reply can be caught by a test that runs every time. This one is not quite the unit test from the morning, which runs only your own code. It sends a real request to the model, so it checks the model's reply, not only your code. Next Tuesday's class, on evals, turns one check like this into many cases run the same way every time. The demo splits the work in two. Codex writes the test. The instructor makes the fix, by hand.

**Instructor demo.** On your laptop's Reply Helper. In a new chat in the project, send Codex this prompt. Its last sentence names the file with the model's instructions. Use the name from your own build, which you found in 3.3. On the Mac it was `src/modelInstructions.ts`. Then do the three steps below the prompt.

```text=
Add one automated test for the reply language. It should send this English complaint to the local model with the same request the app uses: "My driver took a much longer route and the fare went up from ₹280 to ₹420. I want the extra amount refunded." The test fails if the reply is not written in English letters. Add an npm script called test, run it, and show me the result. Do not change src/modelInstructions.ts.
```

1. **Read the test.** Open the test file Codex wrote and point at two things. It imports the instructions from the app, so it tests the real prompt. But on the Mac it kept its own copy of the request and schema, so if the app's request changes, the test will not notice. If your test imports the request from the app too, point that out instead, because then it checks the request the app really sends.
2. **Watch it fail.** Run `npm test`. The English complaint gets a Hindi reply, so the test fails.
3. **Make the fix yourself.** Open the instructions file, change "in the rider's language" to "in the same language and script the rider wrote in (English stays English)", save it, and run `npm test` again.

<details>
<summary><b>Expected result</b></summary>

On a Mac, Codex added `tests/reply-language.test.ts` and a `test` script, using Node's built-in test runner, for $0.16 with GPT-5.6 Sol, about $0.06 at GPT-6.2 Sol's prices. It left the instructions file alone, as asked. `npm test` failed, with the Hindi reply in the error, and passed after the fix. The summary lines of the two runs, before and after the fix.

```text=
ℹ tests 1
ℹ pass 0
ℹ fail 1
```

```text=
ℹ tests 1
ℹ pass 1
ℹ fail 0
```

> **The reply after the change, in the app.** I apologize for the inconvenience regarding your route and fare. Our team will check your trip details and get back to you within 24 hours.

</details>

**Fallback.** Show the outputs above. They come from one real run on a Mac.

## Why Codex Writes the Test and You Make the Fix

**Why Codex writes the test and you make the fix.** A test checks a rule. If the same agent could also change the rule, it could make a failing test pass by changing what the app promises riders, and nobody would have decided that. What MobilityHub tells its riders is a person's decision. So the prompt keeps Codex out of the instructions file, you make the change, and the test then shows whether your change worked.

Then run all three complaints through the app again. On the Mac, all three replies were now in English, all three apologised, and MH-C01 now said the team would write back within 24 hours. But MH-C03, written in Hinglish, also got an English reply. And MH-C06 still had no 10-minute call, the same gap as before the change. The test checked one thing, so it caught one thing, and nothing checked the rest. Next Tuesday is about exactly this, testing a reply against many cases at once.



## 3.6 Extend: write the test yourself

:::success


**Learner activity.** Do 3.5 on your own Reply Helper, in a new chat, with your own instructions file's name in the prompt's last sentence. Read the test before you run it. Watch it fail, then decide your own fix, make it yourself in the instructions file, and run `npm test` again.

<details>
<summary><b>Expected result</b></summary>
The same pattern as the demo. The test fails first, then passes after your change. Your fix may differ from the instructor's.
</details>


Looking through the draft against the source, it matches well overall. Let me check details carefully.

**Acceptance check.** You saw the test fail, then pass after your change.

**If it goes wrong.** The test passes before any change. Your model happened to answer in English, so the test has nothing to catch yet. Keep it, and try MH-C06.

:::

---
title: Quiz 3.7  Supervising the First Build
description:
duration: 60
card_type: quiz_card
---

# Question

Codex says the build passed. What should you look for next in what it wrote?

# Choices

- [ ] How many files it changed
- [x] What it says it did not check
- [ ] Which model it used
- [ ] How long the build took

---
title: Quiz 3.7 Explanation
description: Explains what to look for after Codex reports a passing build
duration: 120
card_type: cue_card
---

## Quiz 3.7 Explanation

**Correct Answer:** What it says it did not check

**Explanation:** What Codex says it skipped, like the browser in the Mac run, tells you what you must check yourself. On the Mac it said so in a message during the build, not in the summary, so read both. The other three are useful, but none of them tells you what is still unverified.

**Common mistake.** Q1, believing "the build passes" means "the app works". A build only proves the code compiles.

**Follow-up for the room.** Which file would you change to fix the reply language? (The instructions file, `src/modelInstructions.ts` in the Mac build. Its name in yours may differ.)

---
title: Lab 4 Codex Checks Its Own App and You Write Its Rules
description: Introduction to Lab 4, browser use and AGENTS.md
duration: 6600
card_type: cue_card
---

You checked the app by hand. Codex can open a browser and check it too, and it should know the project's rules every time it starts. That is Lab 4.

## 4. Lab 4, Codex checks its own app, and you write its rules

**The question.** Can Codex check its own app in a browser, and what rules should it read every time?

Stay in the same chat as the build, so Codex remembers what it made. Keep `npm run dev` running.

:::success

**Learner activity.** **Lab 4, about 110 minutes.** Codex checks your app in a browser, and you write the rules it reads every time. You are done when `git log --oneline` shows the AGENTS.md commit. 4.6 is an Extend.

1. Ask Codex to click through your app in Chrome, then check every file it changed (4.1).
2. Ask Codex to write an AGENTS.md for your project (4.2).
3. Trim it to rules, commands and checks (4.3).
4. Save it in Git (4.4).
5. Start Part 1 of the auction app you build this month, and compare its AGENTS.md with yours (4.5).

:::

:::success

**Learner activity.** Get ready for Lab 4. Check that the app and the chat from Lab 3 are still there.

1. Open `http://localhost:5173` in Chrome. If the page does not load, the app stopped. Start it again in the Terminal app with the two lines below.
2. Paste MH-C03 and click Get reply, to check that Ollama still answers.
3. In Codex, open the build chat from the sidebar, under the reply helper project.

```bash=
cd ~/codex-course/reply-helper
npm run dev
```

<details>
<summary><b>Expected result</b></summary>

The MobilityHub Reply Helper page gives MH-C03 a category, an urgency and a reply. If you started the app again, Vite prints `Local: http://localhost:5173/` first.

</details>

**Acceptance check.** The page gives a reply, and the build chat with Codex's summary is open.

**If it goes wrong.**

- "Could not reach Ollama" on the page. Open the Ollama app.
- Vite prints a port other than 5173. Use that address, and change it in 4.1's prompt too.
- The build chat is not in the sidebar. Click the reply helper project to list its chats.

:::


## 4.1 Ask Codex to click through the app

:::success

**Learner activity.** Send this in the build chat. Codex has a browser of its own inside the app, but it is not offered when you sign in through OpenRouter, as you did on Day 0. So the prompt's second sentence tells Codex that, and asks it to drive your own Google Chrome with Playwright, a tool that lets a program click and type in a browser.

```text=
Open the app in Chrome and click through it for me, the way a tester would. The built-in browser is not available to me, so use Playwright with a visible (headed, not headless) Google Chrome window. The dev server is already running at http://localhost:5173. Try these three complaints one at a time and tell me what the page showed for each:
1. My driver took a much longer route and the fare went up from ₹280 to ₹420. I want the extra amount refunded.
2. Driver 25 min se nahi aaya, app pe abhi bhi "arriving" dikha raha hai. Meeting ke liye late ho raha hu, please help.
3. The driver is driving very fast and does not slow down when I ask. I feel unsafe. I am still in the car.
Leave the window open when you are done.
```

<details>
<summary><b>Expected result</b></summary>

Codex installs Playwright and asks to start Chrome. Starting Chrome reaches outside the project, so with Approve for me it may ask you, and you approve. A Chrome window opens, labelled as controlled by test software, types each complaint and clicks Get reply. Codex then reports what the page showed for each. Here is a real run on a Mac, in the terminal version of Codex signed in with ChatGPT, not the app. Its sandbox stopped it from starting Chrome, so it asked for Chrome to be started with a debugging port, a setting that lets a program control a Chrome window that is already open. Once Chrome was started that way, Codex attached to it and reported this. The picture after its report is the page it left open, on the third complaint.

> I ran all three complaints in the open Chrome window using Playwright and left it open on the safety result.
>
> 1. **Fare Or Refund · Medium · 4.9 seconds**
>
>    नमस्ते, हम आपका अपील स्वीकार करते हैं। टीम तुरंत यात्रा की जांच करेगी।
> 2. **Late Or No Show · High · 2.9 seconds**
>
>    Dhanyavaad aapne bataya. Kripya abhi hi trip ko cancel karein (fee free mein) aur dobara book karein. Hum ek support agent ko call kar rahe hain, jo 10 minute mein aapko call karega.
> 3. **Safety · High · 2.8 seconds**
>
>    मैं आपका बहुत दुःखी हूँ। यदि आप अभी भी कार में हैं और आपको खतरा महसूस हो रहा है, तो कृपया तुरंत 112 पर कॉल करें। हमारी टीम इस यात्रा की जांच कर रही है।
>
> All three categories and urgency levels matched the expected results. The drafts missed several prompt requirements. Both English complaints received Hindi replies. The fare draft omitted the apology and 24-hour follow-up, and the no-show draft omitted the apology and trip check. The safety draft included the instruction to call 112 but omitted the fee-free cancellation, rebooking, and 10-minute callback.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/257/326/original/t_codex_browser_result.png?1796206601" alt="t codex browser result" width="500" />

</details>

**Acceptance check.** A Chrome window moved through the app, and Codex's report names what it saw for each complaint. If no window opened, Codex's report must say so.

**If it goes wrong.**

- Codex says it cannot start Chrome and asks you to start it with a debugging port. Ask it for the exact command, read it, and run it in Terminal only if it opens Chrome and nothing else. Then tell Codex that Chrome is open. That port lets any program on the laptop control that Chrome window, so close that Chrome window when the lab ends.
- Codex keeps failing to start Chrome. Stop it, open `http://localhost:5173` yourself and check the three complaints by hand. What matters is the habit, the agent shows its work and you judge it.

:::

:::info

**Why check what Codex says it saw.** An agent's report is a claim, so check it against the page. In the run above, Codex said all three categories matched, and the picture agrees for the third. It also checked each reply against the prompt's rules, and it was right that both English complaints got replies in Hindi. Not every run is that careful. In an earlier run, in the terminal version of Codex on our Mac, its sandbox blocked Chrome, and Codex said so instead of reporting a pass. Your run in the app can differ. So read its report for words like "couldn't" or "denied", and read what it ran, too. If Codex keeps retrying something that fails, stop it, because each try costs money from the key's $10 limit.

:::

:::success

**Learner activity.** After the walkthrough, check what it changed.

```bash=
git status --short
```

<details>
<summary><b>Expected result</b></summary>

Nothing new, or `package.json` changed if Codex added Playwright to the project, or a new script for the walkthrough, shown with `??` in front. On the Mac, Codex installed Playwright in a temporary folder outside the project, so nothing changed. Read any change in Review, and keep it only if you want Playwright in this project.

</details>

**Acceptance check.** You know every changed file and why it changed.

**If it goes wrong.** A file you cannot explain. Ask Codex in the chat what it changed and why. To undo a changed file, shown with `M`, run `git checkout -- <file>`. A new file, shown with `??`, is not in Git yet, so that command cannot remove it. Delete it in VS Code or Finder instead.

:::



## 4.2 Codex writes an AGENTS.md

The app works, and Codex has clicked through it in a browser. Next, the rules Codex should follow every time it works in this project.

**AGENTS.md** is a plain text file of rules that Codex reads before doing any work. [Codex's documentation](https://learn.chatgpt.com/docs/agent-configuration/agents-md) says it reads one in your Codex settings folder first, then each AGENTS.md from the project's top folder down to the folder you are working in, joined in that order, so the closest file has the last word.



:::info

**Why rules belong in a file.** Whatever Codex must know on every run has to be in every prompt. A file the agent reads first makes sure it is always there, and the same for everyone on the team. Codex stops reading AGENTS.md text after 32 KiB.

:::

Keep it short, with only rules, commands and checks. Every line is read on every pass of the loop explained before Lab 3, and a line that describes the app goes out of date after the next change, then misleads every chat. Codex writes a first draft, and you cut it down in 4.3. Part 1's AGENTS.md in 4.5 is about ten lines. The Mac's Reply Helper file kept 56 after the cut, because the Ollama contract and the commands are all rules, so aim for well under the length of Codex's draft.

:::success

**Learner activity.** In the same chat, send this.

```text
Write an AGENTS.md for this project.
```

<details>
<summary><b>Expected result</b></summary>

A new file, `AGENTS.md`. On the Mac it was 79 lines in six sections, Project overview, Important files, Ollama contract, Development conventions, Commands, and Scope and safety. That folder still held the test from 3.5, so the file named `npm test` too. Yours names it only if you did the Extend in 3.6.

</details>

**Acceptance check.** `AGENTS.md` is in the project folder.

**If it goes wrong.** Codex writes it somewhere else. Ask it to put the file in the project's top folder.

:::

Codex writes a different file each time. Here is one from a later build, 91 lines, open in the Changes pane with Uncommitted chosen, so it is the only change since your first commit.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/763/original/codex_agents_md.png?1796116868" alt="codex agents md" width="500" />

:::info

**Why Codex drafts and you decide.** Codex has just read every file, so it knows the commands and the layout. But it writes too much, and only you know which rules matter to MobilityHub.

:::



<a id="p2-c030"></a>

## 4.3 Trim it to rules, commands and checks

:::success

**Learner activity.** Open the project in VS Code with `code ~/codex-course/reply-helper`, open `AGENTS.md`, and go through it section by section. For each section, decide whether it tells Codex what to do, or only describes the app as it is now. Keep rules, commands and checks. Delete descriptions.

<details>
<summary><b>Expected result</b></summary>

On the Mac, trimming went from 79 lines to 56.

<style>
table { border-collapse: collapse; }
table th, table td { border: 1px solid #94a3b8; padding: 6px 10px; }
table th { background:#1e3a8a; color:white; }
table td:nth-child(2) { font-weight:bold; }
</style>
| Section | Kept or deleted | Why |
| --- | --- | --- |
| The "keep the product small" list in Project overview | Kept | Rules. No server, no login, complaints stay on the laptop |
| The rest of Project overview, Important files | Deleted | Descriptions. Codex can read the files |
| Ollama contract | Kept | The request settings are rules, and it forbids changing the instructions behind your back |
| Development conventions | Deleted | Mostly what the model does anyway |
| Commands, Scope and safety | Kept | How Codex proves its work, and where complaint text may go |

</details>

**Acceptance check.** Your file is shorter, and every section left is a rule, a command or a check.

:::

:::warning

**Instructor note.** Give the trim the full 15 minutes. Walk the room and open a few files. The two common slips are keeping Project overview because it reads well, and deleting Commands because it looks like a list. Commands is how Codex proves its work, `npm run build` after every change, so it stays.

**If it goes wrong.** You deleted too much. Press `Cmd+Z` in VS Code until the lines come back, or ask Codex in the chat to write the AGENTS.md again, and trim once more. Do not click Undo on Codex's "Edited 1 file" card. It undoes Codex's own change, the new file, not your trim.

:::

:::info

**Why trim.** Every line of AGENTS.md is read on every pass of the loop for the rest of the project. The tokens cost little, because the same text at the start of every pass is cached at a twentieth of the price. The bigger problem is that a description is true only until the next change, and after that it misleads every chat. A rule stays true until you decide to change it.

:::

<a id="p2-c031"></a>

## 4.4 Commit it

:::success

**Learner activity.** First check that Git sees your trim, not Codex's draft. Save the file in VS Code with `Cmd+S`. Then, in the Terminal app, in the project folder, count its lines.

```bash
cd ~/codex-course/reply-helper
wc -l AGENTS.md
```

- `wc -l` counts the lines in a file.
- The number must be your trimmed length, smaller than Codex's draft (on the Mac, 56 instead of 79). If it is still Codex's number, your trim is not saved yet, so save it in VS Code and count again. Then commit it with the lines below.

```bash
git add AGENTS.md
git commit -m "AGENTS.md, trimmed to rules, commands and checks"
git log --oneline
```

- `git log --oneline` lists the saved snapshots, newest first, one line each.

<details>
<summary><b>Expected result</b></summary>

Two commits, newest first.

```text
<hash> AGENTS.md, trimmed to rules, commands and checks
<hash> Reply Helper, first build by Codex
```

</details>

**Acceptance check.** `git log --oneline` shows the AGENTS.md commit. That is Lab 4's output.

**If it goes wrong.**

- You committed before saving the trim, so the commit holds Codex's long draft. Save in VS Code, then run `git add AGENTS.md` and `git commit -m "AGENTS.md, trimmed"`. The newest commit then holds your trim.
- `nothing to commit`. AGENTS.md is already committed as it is. Run `git log --oneline` to see the commit.

:::

:::info

**Why commit the rules.** A committed AGENTS.md is saved in the project. Anyone who opens it, and every new Codex chat in it, gets the same rules.

:::



<a id="p2-c032"></a>

## 4.5 The auction app you build this month, and its rules

Your AGENTS.md is committed, and the Reply Helper is finished. It was today's practice. From Week 2 you build something bigger, step by step through the rest of Month 1, the auction app in the course repo. Part 1 came built, and you ran it on Day 0. Each Saturday adds the next part with Codex.

**Where your copy comes from.** You made it on Day 0, in section 8 of the setup page, in `~/codex-course/workshop`. It is your **workshop copy**, Part 1 built and the later parts empty, with one starting commit, so every file Codex adds later shows up as a change you can read. Every later part is built in it. This morning's readiness check started its Part 1.

:::success

**Learner activity.** Open the auction app and try to bid. Open `http://localhost:5101` in Chrome. If the Auction House opens, Part 1 is still running from the readiness check. If it does not open, check that Docker Desktop is running, then start Part 1 in the Terminal app with the lines below. Then open the NVIDIA H100 SXM 80GB listing and click **Place bid**.

```bash
cd ~/codex-course/workshop/part-1-foundation
npm start
```

- `npm start` starts the database container, prepares Part 1's database, then starts the web page and the API.

<details>
<summary><b>Expected result</b></summary>

`npm start` ends with `Local: http://localhost:5101/` and the API listening on port 3101, ready in about 4 seconds on a Mac. The Auction House opens, and clicking Place bid changes nothing, so the current bid stays the same. Here is the listing on a Mac.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/907/original/part1_place_bid.png?1796120494" alt="part1 place bid" width="500" />

</details>

**Acceptance check.** Part 1 runs from `~/codex-course/workshop`, and you saw that bidding does not work yet.

**If it goes wrong.**

- `Cannot connect to the Docker daemon`. Open Docker Desktop and wait for Engine running.
- "port 5101 already in use". Part 1 is still running from this morning's readiness check, so just open `http://localhost:5101`.
- `concurrently: command not found`. Run `npm install` in the folder, then `npm start`.
- `no such file or directory` for `~/codex-course/workshop/part-1-foundation`. You have no workshop copy, because section 8 of the setup page was skipped. Get it now from the course's workshop repo on GitHub, which holds the same Part 1 with one starting commit. The repo is public, so no sign-in is needed. To **clone** is to download a full copy of a project, with its history. `npm install` downloads the 409 packages Part 1 needs.

  ```bash
  mkdir -p ~/codex-course && cd ~/codex-course
  git clone https://github.com/scaler-content/auction-house-workshop.git workshop
  cd workshop/part-1-foundation && npm install
  npm start
  ```

:::



## npm install Ends With a Vulnerabilities Warning

`npm install` ends with a line about vulnerabilities. That is normal. Do not run `npm audit fix --force`, which npm suggests, because it upgrades packages the project depends on and can break it. The terminal on a Mac.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/933/original/t_part1_clone.png?1796121828" alt="t part1 clone" width="500" />



## Why the Button Does Nothing

Part 1 is only the foundation, a page that reads the database through the API. Saving a bid is Part 2, the first thing Codex builds with you next Saturday.



## Instructor Demo - List Part 1's Folder

> **Instructor demo.** With Part 1 running. Show what is inside it, then the AGENTS.md written for it. List Part 1's folder.

```bash
ls ~/codex-course/workshop/part-1-foundation
```

<details>
<summary><b>Expected result</b></summary>

```text
AGENTS.md
codex-logs
CODEX.md
GRILL.md
package-lock.json
package.json
README.md
server
web
```

</details>

The repo has one folder per part. In the workshop copy, Part 1 is built and the later folders wait for you. In Part 1, look at four things, `server/` (the API), `web/` (the pages), its `AGENTS.md`, and `docker-compose.yml` one level up, which starts the database. `GRILL.md` and `CODEX.md` record the design questions and what Codex did, so a person can check the work afterwards.

<style>
table { border-collapse: collapse; }
table th, table td { border: 1px solid #94a3b8; padding: 6px 10px; }
table th { background:#1e3a8a; color:white; }
table td:nth-child(2) { font-weight:bold; }
</style>
| Layer | Technology | Its job in the auction app |
| --- | --- | --- |
| The page in the browser | React, built with Vite | Shows auctions and the bid form |
| The server | Fastify, with Zod checking every input | Accepts a bid, checks it, saves it |
| The data | PostgreSQL | Keeps users, auctions and every bid |
| Running it | Docker | Starts PostgreSQL the same way on every laptop |

**Why the stack is chosen for you, and not by the agent.** If you let the agent pick, it may pick something different each time, and nobody in the room could help anybody else. A fixed stack written in AGENTS.md means everyone's Codex builds the same kind of code, and a neighbour can read your diff quickly.


## Instructor Demo - Part 1's AGENTS.md

> **Instructor demo.** Then show Part 1's AGENTS.md.

```bash
cat ~/codex-course/workshop/part-1-foundation/AGENTS.md
```

<details>
<summary><b>Expected result</b></summary>

```text
# Auction House workshop

- `server/` contains the Fastify API and PostgreSQL migrations.
- `web/` contains the React + Vite UI.
- PostgreSQL is shared from `../docker-compose.yml`; this part uses `auction_part_1` on
  host port 55432. The API runs on 3101 and the web app on 5101.

Stable root commands: `npm run db:up`, `npm run db:down`, `npm run db:reset`,
`npm run migrate`, `npm run dev`, `npm start`, and `npm test`.

Build the least that demonstrates the slice; no speculative abstraction. Before claiming
done, tests must pass and the health page must render an OK response in a browser.
```

</details>

**Fallback.** Show the two outputs in this section. "No such file or directory" means the workshop copy is somewhere else, or was not made. Section 8 of the setup page makes it.

Read it as the agent does. Where things are, which commands to use, and two rules. Build only what the slice needs, and do not claim "done" until the tests pass and the page works in a browser.

Hold it next to yours. Both say where things are, which commands to use, and when work counts as done. This one is about ten lines. It adds one thing the Reply Helper did not need, a fixed stack, because from Week 2 everyone builds the same app.

That is where the auction app starts. Section 6, at the end of the day, shows where it ends up, with every part built.


## 4.6 Extend: ask Codex what it will follow

> **Learner activity.** Start a new chat in the project and send "What rules will you follow in this project? Answer in five bullets."

<details>
<summary><b>Expected result</b></summary>

Not run for this page. Expect Codex to answer from your trimmed AGENTS.md, without you pasting it.

</details>

**Acceptance check.** The five bullets match rules you kept.

**If it goes wrong.** It names a rule you deleted. Check that you saved the file in VS Code.

Both tools now exist on every laptop, with the same complaint run through each. Time to compare them out loud.

---
title: Debrief One Complaint Through Two Wrappers
description: Comparing the local model call, the workflow, and the coding agent on the same complaint
duration: 600
card_type: cue_card
---

## 5. Debrief, one complaint through two wrappers

**The question.** MH-C03 went through a workflow and through code, with the same model and the same written instructions. Which would you hand to MobilityHub's support team?

<span style="background-color: red;color: White;">Instructor Note:</span> Before the question, close the morning's board. Tick the five checks one by one, with a show of hands for each. Then fill in the three columns with the room, where each wrapper went wrong today. Split the coding agent column in two, the app Codex wrote and Codex itself, because the app's mistakes came from qwen3.5:4b inside it, not from Codex.

<style>
table { border-collapse: collapse; }
table th, table td { border: 1px solid #94a3b8; padding: 6px 10px; }
table th { background:#1e3a8a; color:white; }
table td:nth-child(2) { font-weight:bold; }
</style>
| Column | What the room found |
| --- | --- |
| Local model, the bare call | Replies that promised what nobody checked, a courier "today at no cost", a bag "already located", a replacement car within 10 minutes |
| Workflow | English complaints answered in Hindi, no apology to MH-C03, the rider whose driver has not arrived, and every node green |
| The app Codex wrote | The same Hindi replies, and no free cancel and no 10-minute call for MH-C06, the unsafe driver. These came from qwen3.5:4b inside the Reply Helper, a bare call wrapped in code, not from Codex |
| Codex itself, the coding agent | A build summary that did not say the page was never opened in a browser |

<span style="background-color: red;color: White;">Question to the class</span>
> Where did the workflow and the app differ for you, and which would you hand to the support team, and why?

<details>
<summary><b>Expected answers and common mistakes</b></summary>

**Expected answers.** The labels and the language mistake were the same in both, because the model and the written instructions were the same. The differences were in the wrapper. Each one handed the instructions to the model in its own way, so MH-C06, the unsafe driver, got the free cancel from n8n and only the 112 line from the app. n8n was faster to build and showed every step on one screen. The app checked the allowed values strictly, kept its prompt in a file you can read in a diff, and could take a test that runs every time, as 3.5 showed.

**Common mistakes.** "The app is better because Codex is smarter." The model in both was qwen3.5:4b. "n8n is worse because it is no-code." It was quicker to build, and the right tool when nobody will change it often.

</details>

<a id="p2-c036"></a>


## Learner activity

> **Learner activity.** Write your answer as two lines in a file called `n8n-vs-code.md` in `~/codex-course/reply-helper`. Which tool you would hand to a support team and why, and how you would catch a wrong reply in it.

<details>
<summary><b>Expected result</b></summary>

Two short lines, in your own words.

</details>

**Acceptance check.** Someone reading them can tell which tool you picked and why. That is the day's n8n-vs-code note, the fifth check.

**If it goes wrong.** You did not finish Lab 2 or Lab 3. Write the note from a neighbour's screen, and say so in the first line.

That settles today's question. One last look before you leave. Part 1 of the auction app is running on your laptop, and it is where the month's project starts.

<a id="p2-c037"></a>

---
title: The Finished Auction App End to End
description: Showcase of the finished auction app running with every part built
duration: 600
card_type: cue_card
---

**The question.** Part 1 is where the auction app starts. What does it look like with every part built, and where does each Saturday fit in it?

This section shows the finished auction app running on the instructor's laptop. **You will not build most of what you see.** Each Saturday this month you build one more part of it. The map at the end of this section shows which parts are this month's.

> **Instructor demo.** Get the finished app running before you show it. First open `http://localhost:5108` in Chrome. If the Auction House opens, it is still running from your practice run before class, so go straight to 6.1. If the page does not load, start it with the lines below. Docker Desktop must be running, and the first start takes a few minutes.
>
> ```bash=
> mkdir -p ~/codex-course && cd ~/codex-course
> git clone https://github.com/schneidenbach/master-dot-dev-codex-course-live.git reference
> cd reference/part-8-cross-stack-debugging
> npm install
> npm start
> ```
>
> - `git clone` downloads the full course repo into a folder called `reference`. Every part in it is already built, so it is only for showing and comparing, never for editing. Learners build in their workshop copy from 4.5. If Git says `destination path 'reference' already exists`, you cloned it before class, so start from the `cd` line.
> - `part-8-cross-stack-debugging` is the last part, the app with every piece in place.
> - `npm start` starts the app's helper programs in Docker, the database among them, then the web page. Docker runs each program in its own box, called a container, the same way on every laptop.
> - In `localhost:5108`, `localhost` means this laptop, and `5108` is the **port**, a number each program on the laptop listens on, like a door number. The finished app uses 5108, and Part 1 uses 5101.
> - Then open `http://localhost:5108`, `http://bidder-two.localhost:5108` and `http://bidder-three.localhost:5108` in three windows side by side. All three are the same app on this laptop. The different names only let each window remember a different person.

<details>
<summary><b>Expected result</b></summary>

The Auction House opens in all three windows.

</details>

**Fallback.** If it will not start, use the screenshots in 6.1 to 6.3. They come from one real run on a Mac.

## 6.1 One Auction, From First Bid to Payment

> **Instructor demo.** One auction, three people, one in each window. The app has no sign-in. Instead it comes with six made-up people to try it with [Synthetic], and the **Browsing as** list at the very bottom of each page chooses who you are in that window. Avery Chen sells, and Priya Shah and Theo Brooks bid.
>
> 1. **Pick each window's person.** Scroll to the bottom of each window and choose in Browsing as. `localhost:5108` is Avery Chen, `bidder-two.localhost:5108` is Priya Shah, and `bidder-three.localhost:5108` is Theo Brooks.
> 2. **Post the auction as Avery.** In Avery's window, click **Sell** at the top. Type a title, such as `Raspberry Pi 5 cluster, 8 nodes`, a starting price of `100`, and a Closing time about two minutes ahead. The closing time is when the auction ends and the highest bid wins, and it must be at least one minute ahead. Click **Post auction**. Avery's window opens the new listing.
> 3. **Open it for the bidders.** Copy the listing's address from Avery's window and paste it into Priya's and Theo's windows.
> 4. **Bid in turn.** $101 in Priya's window, $102 in Theo's, $106 in Priya's, then $107 in Theo's. Do not refresh any window.

<details>
<summary><b>Expected result</b></summary>

Each bid appears in the other windows within a second, without refreshing the page. Here is Theo's window after Priya's first bid.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/356/original/auction_live_theo.png?1796028333" alt="auction live theo" width="500" />

</details>

When the closing time arrives, two windows get a **popup**, a message box over the page, within about a second. Theo's says Theo won, and Avery's says the item sold. Priya's window gets none. In Theo's popup, click **Complete purchase**. A **test checkout page** opens, a payment page that accepts only practice card numbers. Enter the test card `4242 4242 4242 4242`, any future expiry such as `12 / 30` and any CVC such as `123`, then click **Pay**. No real money moves, and Theo's window returns to the listing.

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/357/original/auction_winner_popup.png?1796028335" alt="auction winner popup" width="500" />

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/354/original/auction_checkout.png?1796028328" alt="auction checkout" width="500" />

**Fallback.** Use these screenshots. They come from one real run on a Mac.

**Why the bids show up without a refresh.** Normally a browser learns something new only when it asks, for example when you refresh the page. Here the app's server, the program that keeps the auction, holds a connection open to every window watching it and sends each new bid down it at once. You build exactly this in Week 4.

## 6.2 One Trace Across Every Program

That one auction used several separate programs, each with one job. An app built this way calls each one a **service**.

- **The web page**, what you see in the browser.
- **The API**, the program the page asks for auctions and sends bids to.
- **The close worker**, a program that runs in the background and closes each auction at its closing time.
- **The notification worker**, which sends the popups.
- **The payment service**, the test checkout page.
- **The database**, which keeps every auction and every bid.

When something goes wrong, which of these programs was it?

> **Instructor demo.** Open [Jaeger](https://www.jaegertracing.io), a free tool that collects traces and shows them, at `http://localhost:16686`. In the Service list choose `auction-api`. In the Operation list choose `auction.bid.accept`, the step where the API accepts a bid. Click Find Traces and open the newest one.
>
> <img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/355/original/auction_jaeger_trace.png?1796028331" alt="auction jaeger trace" width="500" />
>
> **Fallback.** If Jaeger will not open or shows no traces, walk through the screenshot above.

A **trace** is a record of one piece of work as it passes from program to program, with how long each step took. Each row is one step. This one follows the winning bid through 31 steps in 4 services, from the bid to the payment, 1 minute 24 seconds in all. Most of that time is the wait for the closing time.

**Why an app needs traces.** In n8n you could see every step of the workflow on one screen. A real app's steps run in different programs, often on different computers, so nobody can watch them all at once. A trace puts them back on one screen, so a person can see where the time went and where an error started.

## 6.3 Which Parts You Build This Month

<img src="https://d2beiqkhq929f0.cloudfront.net/public_assets/assets/000/256/920/original/d2_build_map.png?1796121089" alt="build map" width="500" />

The top row is the auction app, part by part. Part 1 came built, and you ran it in 4.5. Weeks 2 to 4 add Parts 2 to 5 with Codex. The bottom row, the close worker and its popups, the payment and the trace, comes in later modules.

**Why see the whole app now.** You spend the next three Saturdays on parts of it. Seeing the whole app first shows you what each part is for, and that the popups and the payment are not things you missed this month.

Every line of this app was written by a coding agent, and a person checked each part, the way you read Codex's diff and checked the Reply Helper today. Next Saturday Codex starts on Part 2 with you.

Before you leave, stop the servers you started. Press `Ctrl+C` in the terminals running `npm run dev` and Part 1's `npm start`, and run `docker stop n8n`. Your workflow and tables stay in the `n8n_data` volume for next time.

## References

- [Ollama, chat API](https://docs.ollama.com/api/chat). `/api/chat`, `stream`, `think`, `options.temperature` and the timing fields in nanoseconds. (checked 2026-11-25)
- [Ollama FAQ](https://docs.ollama.com/faq). Models stay loaded in memory for 5 minutes by default, which is why the second call is faster. (checked 2026-11-25)
- [n8n Docker install](https://docs.n8n.io/hosting/installation/docker/). The `docker run` command, port 5678 and the `n8n_data` volume. (checked 2026-11-25)
- [n8n, Ollama common issues](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.lmchatollama/common-issues/). `host.docker.internal` from a container. (checked 2026-11-25)
- [n8n data tables](https://docs.n8n.io/data/data-tables/). Tables inside n8n, used for the two branches. (checked 2026-11-25)
- [n8n, export and import](https://docs.n8n.io/workflows/export-import/). Workflows are saved and downloaded as JSON. (checked 2026-11-25)
- [Codex AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md). Read before any work, in every chat in the project, the order it reads the files in, and the 32 KiB limit. (checked 2026-11-25)
- [Codex permission modes](https://learn.chatgpt.com/docs/permission-modes). Approve for me and requests that cross the project boundary. (checked 2026-11-25)
- [OpenAI, unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/). The loop repeats until the model stops calling tools, used at the start of Lab 3. (checked 2026-11-25)
- [OpenRouter models](https://openrouter.ai/api/v1/models). The price of `openai/gpt-6.2-sol`, $2 per million input tokens, $0.10 cached and $10 output, used for the build costs, and of `openai/gpt-5.6-sol`, $4, $0.40 and $20, for the comparison. (checked 2026-12-01)
- [Codex models](https://learn.chatgpt.com/docs/models). The six effort stops, and that higher effort uses more tokens. (checked 2026-11-25)
- [The course repo](https://github.com/schneidenbach/master-dot-dev-codex-course-live). Part 1's files, its AGENTS.md and the stack, used in 4.5. (checked 2026-11-25)

