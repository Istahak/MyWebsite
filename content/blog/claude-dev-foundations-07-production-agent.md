---
title: "Claude Dev Foundations #07: A Production Agent"
excerpt: "How to choose between a workflow and an agent, wire a safe agent loop, pick where it runs, and stop for a human before an action that cannot be undone, in Bangla and English, with diagrams, HaatBot code and quick quizzes."
date: "2026-12-21"
category: "Guide"
tags: ["Claude Dev Foundations","Claude","CCDV-F","Agents","Bangla","Agents and Workflows","Applications and Integration"]
published: true
---
This is post #07 of **Claude Dev Foundations**, a series that follows Anthropic's Claude Certified Developer Foundations prep path. It finishes Course 2, Production-Grade Prompting, Agents & Tool Use. **A production agent is the simplest design that does the job: fixed code paths where the steps are known, an agent loop only where they are not, hard limits on that loop, and a human approval before anything that cannot be undone, such as sending money.** Post #06 taught HaatBot to manage its context; this post lets it handle a refund from start to finish without paying anyone on its own.

এটা **Claude Dev Foundations** series-এর সপ্তম post, Course 2 (Production-Grade Prompting, Agents & Tool Use)-এর পঞ্চম আর শেষ ধাপ। **Production agent মানে কাজ চালানোর মতো সবচেয়ে সহজ নকশা: যেখানে ধাপ জানা, সেখানে code-এর বাঁধা পথ; যেখানে জানা না, শুধু সেখানে agent loop; সেই loop-এর কড়া সীমা; আর টাকা পাঠানোর মতো ফেরানো যায় না এমন কাজের আগে মানুষের অনুমতি।** আগের post [Context and Memory](/blog/claude-dev-foundations-06-context-memory)-এ HaatBot context সামলাতে শিখেছে। এবার সে একটা refund শুরু থেকে শেষ পর্যন্ত সামলাবে, কিন্তু নিজে কাউকে টাকা পাঠাবে না।

<div class="roadmap">
<a href="#1-workflow-or-agent--workflow-না-agent"><b>01</b>Workflow or Agent<small>Workflow না agent</small></a>
<a href="#2-wiring-the-loop--loop-জোড়া-লাগানো"><b>02</b>Wiring the Loop<small>Loop জোড়া লাগানো</small></a>
<a href="#3-deployment-path--কোথায়-চালাবেন"><b>03</b>Deployment Path<small>কোথায় চালাবেন</small></a>
<a href="#4-human-checkpoint--মানুষের-অনুমতি"><b>04</b>Human Checkpoint<small>মানুষের অনুমতি</small></a>
</div>

<figure class="diagram">
<svg viewBox="0 0 560 220" role="img" aria-label="A customer message goes to a router; refund requests go to an agent loop that uses tools; before the bKash refund a human must approve; the whole system runs on the Messages API, the Agent SDK or Managed Agents">
<defs><marker id="cdf07-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node down" x="10" y="25" width="100" height="40" rx="8"/><text x="60" y="45">customer</text>
<path class="arrow" d="M112 45 L138 45" marker-end="url(#cdf07-arrow)"/>
<rect class="node" x="140" y="25" width="110" height="40" rx="8"/><text x="195" y="45">1 router</text>
<path class="arrow" d="M252 45 L278 45" marker-end="url(#cdf07-arrow)"/>
<rect class="node" x="280" y="25" width="140" height="40" rx="8"/><text x="350" y="45">2 agent loop</text>
<path class="arrow" d="M422 45 L438 45" marker-end="url(#cdf07-arrow)"/>
<rect class="node down" x="440" y="25" width="115" height="40" rx="8"/><text x="497" y="45">4 human OK</text>
<rect class="node skip" x="280" y="110" width="140" height="40" rx="8"/><text x="350" y="130">tools</text>
<path class="arrow" d="M330 67 L330 108" marker-end="url(#cdf07-arrow)"/>
<path class="arrow" d="M370 108 L370 67" marker-end="url(#cdf07-arrow)"/>
<rect class="node up" x="430" y="110" width="125" height="40" rx="8"/><text x="492" y="130">bKash refund</text>
<path class="arrow" d="M497 67 L497 108" marker-end="url(#cdf07-arrow)"/>
<rect class="node skip" x="10" y="170" width="545" height="36" rx="8"/>
<text class="note" x="282" y="188">3 runs on: Messages API, Agent SDK or Managed Agents</text>
</svg>
<figcaption>A router sends refunds to an agent loop, and a human approves before the money moves. Router refund-গুলো agent loop-এ পাঠায়, আর টাকা যাওয়ার আগে একজন মানুষ অনুমতি দেয়।</figcaption>
</figure>

> [!NOTE]
> **কীভাবে পড়বেন:** প্রতিটা chapter বাংলায় বোঝানো। প্রতিটা অংশের শেষে এক লাইনের *In English* সারাংশ আছে। Chapter-এর শেষে ছোট quiz আর পরীক্ষার মতো প্রশ্ন আছে, উত্তর দেখতে click করুন।

> [!IMPORTANT]
> **ঈদের পরে Haat-এ refund-এর ঢল নামে।** ভাঙা ডিম, পচা আম, দেরিতে আসা order। এই post-এ HaatBot **refund-এর কেস নিজে যাচাই করবে,** কিন্তু **bKash-এ টাকা পাঠানোর আগে থামবে** আর Haat-এর একজন কর্মীর অনুমতি চাইবে।

## 1. Workflow or Agent · Workflow না agent

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** workflow আর agent-এর পার্থক্য কী, workflow-এর পাঁচটা পরিচিত ছাঁচ কী, কখন agent দরকার আর তার দাম কী, আর HaatBot-এর কোন অংশ workflow, কোন অংশ agent হবে।
>
> **In short:** In a workflow, your code fixes the path and Claude fills in steps; in an agent, Claude decides its own next step and tool calls in a loop. Start with the simplest thing that works, often one good call; use workflow patterns (prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer) when the steps are known; reach for an agent only when the steps cannot be predicted, and accept the extra latency, cost and risk of compounding errors.

### লেগুনা না রিকশা · Fixed route or free route

Mirpur থেকে Farmgate যাওয়ার দুটো উপায়:

- **লেগুনা:** রুট আগে থেকে ঠিক করা। কোন মোড়ে থামবে, কোন রাস্তায় ঘুরবে, সব জানা। প্রতিদিন **একই পথ, একই সময়, একই ভাড়া।**
- **রিকশা:** আপনি শুধু ঠিকানা বলেন। Rickshaw-ওয়ালা প্রতি মোড়ে **নিজে ঠিক করেন** কোন গলি দিয়ে যাবেন: জ্যাম দেখে, রাস্তা বন্ধ দেখে, দরকার হলে কাউকে জিজ্ঞেস করে।

লেগুনা **নির্ভরযোগ্য,** কিন্তু রুটের বাইরে যেতে পারে না। রিকশা **যেকোনো গলিতে যায়,** কিন্তু কোন পথে যাবে, কত সময় লাগবে, আগে থেকে বলা যায় না। মাঝে মাঝে ভুল গলিতে ঢুকে ঘুরে আসতেও হয়।

Anthropic-এর ["Building effective agents"](https://www.anthropic.com/engineering/building-effective-agents) লেখাটা ঠিক এই ভাগ করে:

- **Workflow = লেগুনা।** "LLMs and tools are orchestrated through predefined code paths"। পথ ঠিক করে **আপনার code,** Claude প্রতিটা ধাপের কাজ করে।
- **Agent = রিকশা।** Claude **নিজেই ঠিক করে** পরের ধাপ কী, কোন tool ডাকবে, কখন থামবে। Post #04-এর tool loop এর সবচেয়ে সহজ রূপ।

দুটোকেই লেখাটা বলে **agentic system।** পার্থক্য একটাই প্রশ্নে: **পথ কে ঠিক করে, code না Claude?**

তুলনা এক জায়গায় থামে: রিকশা ভুল গলিতে ঢুকলে কয়েক মিনিট নষ্ট হয়। Agent ভুল পথে গেলে **ভুলের উপর ভুল জমে,** আর ভুল tool call টাকা পাঠিয়ে দিতে পারে। তাই agent-এর **সীমা আর পাহারা** লাগে (Chapter 2 আর 4)।

*In English: a workflow is the fixed-route leguna, where your code fixes the path; an agent is the rickshaw, where Claude chooses each next step and tool; both are agentic systems, and the difference is who decides the path.*

### Workflow-এর পাঁচটা ছাঁচ · Five workflow patterns

সব workflow-এর ভিত্তি একটা **augmented LLM:** Claude, সাথে retrieval, tool আর memory (post #04 থেকে #06)। এর উপর লেখাটা পাঁচটা ছাঁচের কথা বলে:

| ছাঁচ | কী করে | কখন | HaatBot-এ |
|---|---|---|---|
| **Prompt chaining** | এক call-এর output পরের call-এর input, মাঝে code-এর যাচাই | কাজ পরিষ্কার কয়েকটা ধাপে ভাগ হয় | আগে Bangla উত্তর লেখা, তারপর আলাদা call-এ English অনুবাদ |
| **Routing** | message-এর ধরন ঠিক করে আলাদা পথে পাঠানো | আলাদা আলাদা ধরনের প্রশ্ন, আর ধরন ঠিক করা যায় | refund, order status আর বাকি প্রশ্ন আলাদা পথে |
| **Parallelization** | একসাথে কয়েকটা call: ভাগ করে (sectioning), বা একই কাজ কয়েকবার (voting) | গতি চাই, বা কয়েকটা মত মিলিয়ে নিশ্চিত হতে চাই | উত্তরের সাথে একসাথে আলাদা call-এ ক্ষতিকর কথা যাচাই |
| **Orchestrator-workers** | এক Claude কাজ ভাগ করে, worker-দের দেয়, ফল জোড়ে | **আগে থেকে জানা নেই** কয়টা আর কোন subtask | post #06-এর subagent: কয়টা order দেখতে হবে input-এর উপর নির্ভর করে |
| **Evaluator-optimizer** | এক call লেখে, আরেক call যাচাই করে মতামত দেয়, আবার লেখে | যাচাইয়ের মাপকাঠি পরিষ্কার, আর ঘষামাজায় মান বাড়ে | ঈদের promo SMS লিখে নিয়ম মিলিয়ে ঠিক করা |

Parallelization আর orchestrator-workers দেখতে কাছাকাছি। পার্থক্য: **parallelization-এ subtask আগে থেকে ঠিক করা,** orchestrator-workers-এ subtask ঠিক হয় **input দেখে, চলার সময়।**

*In English: on top of an augmented LLM, the five workflow patterns are prompt chaining, routing, parallelization (sectioning or voting), orchestrator-workers and evaluator-optimizer; orchestrator-workers differs from parallelization because its subtasks are chosen at run time from the input.*

### কখন agent · When an agent earns its place

লেখাটার প্রথম পরামর্শ: **সবচেয়ে সহজ সমাধান খুঁজুন, দরকার হলেই জটিলতা বাড়ান।** অনেক app-এ retrieval আর উদাহরণ সহ **একটা ভালো call-ই যথেষ্ট।**

Agent মানায় যখন:

- কাজ **খোলা:** কয়টা ধাপ লাগবে আগে থেকে বলা যায় না, code-এ বেঁধে দেওয়া যায় না।
- Claude-এর সিদ্ধান্তে **কিছুটা ভরসা** করা যায়, আর পরিবেশ নিয়ন্ত্রিত।

কিন্তু agent-এর দাম আছে:

- **বেশি সময় আর বেশি খরচ:** প্রতিটা ধাপ একটা নতুন call।
- **ভুল জমে:** এক ধাপের ভুল পরের ধাপের ভিত্তি হয়ে যায়।

তাই agent-কে প্রতিটা ধাপে **পরিবেশ থেকে আসল খবর** নিতে হয় (tool result, code চালানোর ফল), যাতে বোঝে কাজ এগোচ্ছে কি না। আর লাগে **থামার শর্ত,** যেমন সর্বোচ্চ কয়টা ধাপ, আর **মানুষের checkpoint।** Agent চালুর আগে **sandbox-এ অনেক test।**

<figure class="diagram">
<svg viewBox="0 0 560 220" role="img" aria-label="Top: a workflow where code sends a message through classify and a fixed step to a reply. Bottom: an agent where Claude calls tools in a loop and decides when it is done">
<defs><marker id="cdf07-arrow2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<text class="start" x="10" y="20">workflow: code picks the path</text>
<rect class="node down" x="10" y="35" width="110" height="40" rx="8"/><text x="65" y="55">message</text>
<path class="arrow" d="M122 55 L148 55" marker-end="url(#cdf07-arrow2)"/>
<rect class="node" x="150" y="35" width="110" height="40" rx="8"/><text x="205" y="55">classify</text>
<path class="arrow" d="M262 55 L288 55" marker-end="url(#cdf07-arrow2)"/>
<rect class="node" x="290" y="35" width="120" height="40" rx="8"/><text x="350" y="55">fixed step</text>
<path class="arrow" d="M412 55 L438 55" marker-end="url(#cdf07-arrow2)"/>
<rect class="node up" x="440" y="35" width="110" height="40" rx="8"/><text x="495" y="55">reply</text>
<text class="start" x="10" y="120">agent: Claude picks the path</text>
<rect class="node down" x="10" y="135" width="110" height="45" rx="8"/><text x="65" y="157">message</text>
<path class="arrow" d="M122 157 L168 157" marker-end="url(#cdf07-arrow2)"/>
<rect class="node" x="170" y="135" width="120" height="45" rx="8"/><text x="230" y="157">Claude</text>
<path class="arrow" d="M292 147 L358 147" marker-end="url(#cdf07-arrow2)"/>
<path class="arrow" d="M358 168 L292 168" marker-end="url(#cdf07-arrow2)"/>
<rect class="node skip" x="360" y="135" width="120" height="45" rx="8"/><text x="420" y="157">tools</text>
<text class="note" x="280" y="205">repeat until Claude is done, then reply</text>
</svg>
<figcaption>In a workflow the code fixes every step; in an agent Claude loops over tools and decides when to stop. Workflow-এ প্রতিটা ধাপ code ঠিক করে; agent-এ Claude tool নিয়ে ঘোরে আর নিজে ঠিক করে কখন থামবে।</figcaption>
</figure>

*In English: start with the simplest solution, often one good call; use an agent only for open-ended tasks whose steps cannot be predicted, and pay for it in latency, cost and compounding errors, so give it ground truth at every step, stopping conditions, human checkpoints and sandbox tests.*

### HaatBot-এর ভাগ · Splitting HaatBot

HaatBot-এর সব কাজ agent না। ভাগটা এমন:

- **"আমার order কোথায়?":** একটা tool call, একটা উত্তর। Post #04-এর loop-ই যথেষ্ট।
- **কোন ধরনের message, সেটা ঠিক করা:** **routing workflow।** ধরন মাত্র কয়েকটা, আর এটা সস্তা model-এর কাজ।
- **Refund-এর কেস যাচাই:** **agent।** প্রতিটা কেস আলাদা। কখনো ছবি দেখতে হয়, কখনো rider-এর log, কখনো customer-এর আগের refund, কখনো দোকানের ফেরতের নিয়ম। কয়টা ধাপ লাগবে আগে থেকে বলা যায় না।
- **bKash-এ টাকা পাঠানো:** agent-এর **হাতে না।** এটা Chapter 4-এর checkpoint-এর পরে।

Router আগে বসে:

```python
# haatbot/router.py
import anthropic

client = anthropic.Anthropic()

LABELS = {"order_status", "refund", "other"}
ROUTER_SYSTEM = (
    "Customer-এর message পড়ে ঠিক একটা শব্দ লেখো: order_status, refund, বা other। "
    "আর কিছু লিখবে না।"
)


def route(text):
    response = client.messages.create(
        model="claude-haiku-5-5",
        max_tokens=10,
        system=ROUTER_SYSTEM,
        messages=[{"role": "user", "content": text}],
    )
    label = "".join(b.text for b in response.content if b.type == "text").strip()
    return label if label in LABELS else "other"
```

```python
# haatbot/main.py
from loop import ask
from refund_agent import handle_refund
from router import route


def handle(text, messages):
    if route(text) == "refund":
        return handle_refund(text)
    reply, _ = ask(text, messages)
    return reply
```

- **`claude-haiku-5-5`:** ধরন চেনা সহজ কাজ। লেখাটার উদাহরণেও routing সহজ প্রশ্ন ছোট model-এ পাঠায়।
- **`label if label in LABELS else "other"`:** Claude অপ্রত্যাশিত কিছু লিখলে **নিরাপদ পথ,** সাধারণ HaatBot।
- **`handle_refund`:** refund agent। Chapter 2-এ বানাব।
- **`ask`:** post #06-এর সাধারণ chat, যা উত্তর আর budget-এর খবর ফেরত দেয়।

একটা ভুল ধরন চেনা মানে ভুল পথ, তাই router-কেও eval করতে হয় (post #11-এ বিস্তারিত)।

*In English: HaatBot keeps simple lookups in the post #04 loop, routes each message with a cheap Haiku call, sends only refund cases to an agent because their steps vary, and keeps the bKash payout outside the agent's hands.*

> [!WARNING]
> **Exam trap:** "agent সবসময় workflow-এর চেয়ে ভালো"। **না।** Agent সময়, খরচ আর জমা ভুলের ঝুঁকি বাড়ায়। ধাপ জানা থাকলে **workflow,** আর অনেক কাজে **একটা ভালো call-ই যথেষ্ট।** আরেকটা ফাঁদ: parallelization আর orchestrator-workers গুলিয়ে ফেলা। **Subtask আগে থেকে ঠিক থাকলে parallelization, input দেখে ঠিক হলে orchestrator-workers।**

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **খরচ আর গতি:** যেখানে লেগুনা যথেষ্ট, সেখানে রিকশা নিলে প্রতিটা chat ধীর আর দামি হয়।
- **ভরসা:** workflow প্রতিবার একই পথে চলে, তাই test আর debug সহজ।
- **পরীক্ষার প্রিয় প্রশ্ন:** কোন কাজে কোন ছাঁচ, আর কখন agent, এটা scenario প্রশ্নে বারবার আসে।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Workflow আর agent-এর মূল পার্থক্য কী?</summary>

**পথ কে ঠিক করে।** Workflow-এ আপনার code আগে থেকে পথ বাঁধে। Agent-এ Claude নিজে ঠিক করে পরের ধাপ আর কোন tool ডাকবে।

</details>

<details class="quiz">
<summary>২. Customer-এর message refund, order status না অন্য কিছু, সেটা ঠিক করে আলাদা পথে পাঠানো কোন ছাঁচ?</summary>

**Routing।** Input-এর ধরন চিনে তাকে আলাদা কাজ বা model-এ পাঠানো।

</details>

<details class="quiz">
<summary>৩. Agent ব্যবহারের দুটো দাম কী?</summary>

**বেশি সময় আর খরচ,** কারণ প্রতিটা ধাপ নতুন call। আর **ভুল জমার ঝুঁকি,** কারণ এক ধাপের ভুল পরের ধাপে বয়ে যায়।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. A teammate proposes a fully autonomous agent with ten tools to answer "where is my order?" messages. Each answer needs one order lookup. Why is this a poor design, and what would you build instead?</summary>

**কেন খারাপ:** কাজটা **ধাপ জানা আর ছোট:** order নম্বর নাও, status দেখো, উত্তর দাও। Agent এখানে:

- প্রতিটা উত্তরে **বেশি call, বেশি সময়, বেশি খরচ।**
- দশটা tool থেকে বাছাই করতে গিয়ে **ভুল tool** বা অপ্রয়োজনীয় ধাপের সুযোগ।
- Test আর debug কঠিন, কারণ প্রতিবার পথ আলাদা হতে পারে।

**কী বানাবেন:** সবচেয়ে সহজ যা কাজ করে। একটা `get_order_status` tool সহ **একটা ভালো call** (post #04)। ধরন আলাদা করতে হলে সামনে একটা **routing** step। Agent রাখুন শুধু খোলা কাজে, যেমন refund যাচাই।

</details>

<details class="quiz">
<summary>Scenario ২. HaatBot's refund cases vary: some need a photo check, some need rider logs, some need past refund history, in no fixed order. The team built a fixed five-step workflow and it fails on half the cases. What should they change, and what must they add to stay safe?</summary>

**কী বদলাবেন:** কেসের ধাপ **আগে থেকে জানা না,** তাই বাঁধা workflow সব কেস ধরতে পারে না। এখানে **agent** মানায়: Claude নিজে ঠিক করবে কোন tool লাগবে, কোন ক্রমে।

**নিরাপদ রাখতে যোগ করবেন:**

1. **প্রতি ধাপে আসল খবর:** tool result থেকে, অনুমান থেকে না।
2. **থামার শর্ত:** সর্বোচ্চ কয়টা ধাপ, তারপর মানুষের কাছে।
3. **মানুষের checkpoint:** bKash refund-এর মতো ফেরানো যায় না এমন কাজের আগে অনুমতি।
4. **Sandbox-এ test,** চালুর আগে।

</details>

#### MCQ

**MCQ ১.** How does Anthropic's "Building effective agents" define a workflow?

- **A.** A system where the LLM decides its own steps and tools
- **B.** A system where LLMs and tools are orchestrated through predefined code paths
- **C.** Any system that uses more than one model
- **D.** A system with no tools

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Workflow-এ পথ code আগে থেকে বাঁধে। A agent-এর সংজ্ঞা। C model-এর সংখ্যা দিয়ে workflow ঠিক হয় না। D ভুল, workflow-এ tool থাকতেই পারে।

</details>

**MCQ ২.** HaatBot sends refund messages to one handler and order-status messages to another, after a cheap model labels each message. Which pattern is this?

- **A.** Prompt chaining
- **B.** Routing
- **C.** Evaluator-optimizer
- **D.** Voting

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** ধরন চিনে আলাদা পথে পাঠানো routing। A-তে এক call-এর output পরের call-এর input, ধরন চেনা না। C-তে লেখা আর যাচাইয়ের loop। D একই কাজ কয়েকবার করে মত মেলায়।

</details>

**MCQ ৩.** Which of these is NOT a cost of using an agent instead of a workflow?

- **A.** Higher latency
- **B.** Higher cost
- **C.** Risk of compounding errors
- **D.** The same steps on every run

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** প্রতিবার একই ধাপ workflow-এর গুণ, agent-এর দাম না। Agent-এ ধাপ বদলাতে পারে। A, B, C সবই agent-এর পরিচিত দাম।

</details>

**MCQ ৪.** What separates orchestrator-workers from parallelization?

- **A.** Orchestrator-workers uses only one model call
- **B.** In orchestrator-workers the subtasks are chosen at run time from the input, not predefined
- **C.** Parallelization cannot run calls at the same time
- **D.** Orchestrator-workers never uses tools

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Orchestrator input দেখে ঠিক করে কয়টা আর কোন subtask। A ভুল, orchestrator আর worker মিলে অনেক call। C উল্টো, parallelization-এর মূল কথাই একসাথে চালানো। D-র ভিত্তি নেই।

</details>

**MCQ ৫.** A new team wants to add Claude to HaatBot. What does Anthropic's guidance suggest they try first?

- **A.** A multi-agent system with an orchestrator
- **B.** The simplest solution, often one well-built call with retrieval and examples
- **C.** An evaluator-optimizer loop on every reply
- **D.** A framework that hides the prompts

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** আগে সহজ সমাধান, দরকার প্রমাণ হলে জটিলতা। A আর C শুরুতেই অপ্রয়োজনীয় জটিলতা। D ভুল, prompt লুকানো framework debug কঠিন করে।

</details>

**MCQ ৬.** Why must an agent get ground truth from the environment at each step?

- **A.** To judge whether it is making progress, using real tool results instead of guesses
- **B.** Because the API rejects requests without tool results
- **C.** To make the agent cheaper than a workflow
- **D.** To avoid the need for stopping conditions

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** আসল tool result দেখে agent বোঝে কাজ এগোচ্ছে কি না, ভুল ধরা পড়ে। B ভুল, tool ছাড়া request-ও চলে। C ভুল, এতে খরচ কমে না। D ভুল, থামার শর্ত তবুও লাগে।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **Workflow:** code পথ ঠিক করে। **Agent:** Claude পথ ঠিক করে।
> - পাঁচ ছাঁচ: **chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer।**
> - **সবচেয়ে সহজ সমাধান আগে,** প্রায়ই একটা ভালো call।
> - Agent শুধু **খোলা কাজে,** দাম: সময়, খরচ, জমা ভুল।
> - Agent-এর সাথে: **প্রতি ধাপে আসল খবর, থামার শর্ত, মানুষের checkpoint।**

## 2. Wiring the Loop · Loop জোড়া লাগানো

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** refund agent প্রতিটা ধাপে কীভাবে আসল খবর নেয়, তার tool কীভাবে বানালে ভুল কম হয়, loop-এর কোন সীমাগুলো code-এ বসাতে হয়, আর সীমা ফুরোলে agent কী করবে।
>
> **In short:** An agent loop is the post #04 tool loop with a goal and guard rails: every step reads real tool results, tools are designed so mistakes are hard (whole taka, propose instead of pay), money rules live in the tool code, failures return as `is_error`, every step is logged, and a step cap hands the case to a person instead of crashing.

### প্রতি মোড়ে রাস্তা জিজ্ঞেস · Ask at every turn

ভালো rickshaw-ওয়ালা ঠিকানা মুখস্থ করে চোখ বন্ধ করে চালান না। **প্রতি মোড়ে দেখেন,** দরকার হলে দোকানিকে জিজ্ঞেস করেন: "ভাই, Shewrapara-র গলিটা কোনটা?" তারপর পরের বাঁক ঠিক করেন।

Refund agent-ও তাই করে। Nusrat লিখলেন: "HB-1042-এর ডিম ভাঙা এসেছে, ব্যাগও ছেঁড়া।" Agent:

1. **Order দেখে:** HB-1042 Nusrat-এর তো? ডিম ছিল তো? দাম কত?
2. **Delivery log দেখে:** rider কি ব্যাগ ছেঁড়ার কথা লিখেছেন?
3. **আগের refund দেখে:** Nusrat কি প্রতি সপ্তাহে refund চান?
4. প্রমাণ মিললে **refund-এর প্রস্তাব** দেয়। না মিললে customer-কে ছবি চায়।

প্রতিটা ধাপের সিদ্ধান্ত আসে **আগের ধাপের আসল tool result** থেকে, অনুমান থেকে না। এটাই লেখাটার **"ground truth"।** Delivery log-এ ব্যাগ ছেঁড়ার কথা না থাকলে agent পথ বদলায়, যেমন rickshaw-ওয়ালা বন্ধ গলি দেখে ঘোরেন।

*In English: like a rickshaw puller checking each corner, the refund agent takes every decision from the real result of the last tool call (order, delivery log, refund history), which is the ground truth that keeps it on course.*

### Refund agent-এর tool · Tools that are hard to misuse

লেখাটা বলে, **agent আর tool-এর মাঝের জায়গাটা** (agent-computer interface) মানুষের UI-এর মতোই যত্ন চায়। Tool এমনভাবে বানান যাতে **ভুল করাই কঠিন হয়।** জাপানি কারখানায় একে বলে **poka-yoke:** যন্ত্রাংশ এমন আকারের যে উল্টো লাগানোই যায় না।

HaatBot-এর refund tool-এ poka-yoke:

- **টাকা পাঠানোর tool নেই।** আছে শুধু **`propose_refund`,** যা একটা অনুরোধ তৈরি করে। ভুল হলেও টাকা যায় না।
- **টাকা পূর্ণ সংখ্যায়, শুধু ৳:** `amount_taka` একটা `integer`। "১২৫০.৫০" বা "1,250 tk" লেখার সুযোগ নেই।
- **Description-এ কখন ডাকবে, কখন না:** "order আর delivery log দেখার পরেই ডাকো"।

```python
# haatbot/refund_tools.py
import json
import uuid

ORDERS = {
    "HB-1042": {"customer": "Nusrat", "total": 1250, "items": {"ডিম ১ ডজন": 160, "আম ২ কেজি": 360}},
}
DELIVERY_LOG = {"HB-1042": ["19:02 picked up by Karim", "19:41 delivered, bag torn at the bottom"]}
PAST_REFUNDS = {"Nusrat": []}
PENDING = {}


def find_order(order_id):
    if order_id not in ORDERS:
        raise ValueError(f"No Haat order {order_id}. Ask the customer to check the number.")
    return ORDERS[order_id]


def get_order(order_id):
    return json.dumps(find_order(order_id), ensure_ascii=False)


def get_delivery_log(order_id):
    find_order(order_id)
    return json.dumps(DELIVERY_LOG.get(order_id, []))


def get_refund_history(customer):
    return json.dumps(PAST_REFUNDS.get(customer, []))


def propose_refund(order_id, amount_taka, reason):
    order = find_order(order_id)
    if amount_taka < 1 or amount_taka > order["total"]:
        raise ValueError(f"Refund must be between ৳1 and the order total ৳{order['total']}.")
    if order_id in PENDING:
        raise ValueError(f"{order_id} already has a refund request. Do not propose another.")
    PENDING[order_id] = {
        "amount_taka": amount_taka,
        "reason": reason,
        "status": "waiting",
        "key": str(uuid.uuid4()),
    }
    return json.dumps({"status": "waiting_for_staff", "order_id": order_id})


PROPOSE_REFUND = {
    "name": "propose_refund",
    "description": (
        "Ask Haat staff to approve a refund. This does NOT send money: it creates a request "
        "that a staff member approves or rejects. Call it only after you have checked the "
        "order and its delivery log. Use whole taka, never more than the order total."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "order_id": {"type": "string", "description": "Haat order number, for example HB-1042."},
            "amount_taka": {"type": "integer", "description": "Refund amount in whole taka."},
            "reason": {"type": "string", "description": "One or two lines of evidence for the staff member."},
        },
        "required": ["order_id", "amount_taka", "reason"],
    },
}

def lookup_tool(name, description, field, field_description):
    return {
        "name": name,
        "description": description,
        "input_schema": {
            "type": "object",
            "properties": {field: {"type": "string", "description": field_description}},
            "required": [field],
        },
    }


ORDER_ID = "Haat order number, for example HB-1042."
GET_ORDER = lookup_tool(
    "get_order", "Look up one Haat order: customer, items with prices, total in taka.", "order_id", ORDER_ID
)
GET_DELIVERY_LOG = lookup_tool(
    "get_delivery_log", "Read the rider's delivery notes for one order, in time order.", "order_id", ORDER_ID
)
GET_REFUND_HISTORY = lookup_tool(
    "get_refund_history", "List a customer's past refunds. Use the customer name from get_order.",
    "customer", "Customer name exactly as get_order returns it.",
)

REFUND_TOOLS = [GET_ORDER, GET_DELIVERY_LOG, GET_REFUND_HISTORY, PROPOSE_REFUND]
RUNNERS = {
    "get_order": get_order,
    "get_delivery_log": get_delivery_log,
    "get_refund_history": get_refund_history,
    "propose_refund": propose_refund,
}
```

- **`find_order`:** ভুল নম্বরে এমন বার্তা দেয় যা বলে **এরপর কী করতে হবে** (post #04-এর `is_error` নিয়ম)।
- **`propose_refund`-এর পাহারা code-এ:** ৳০ বা order-এর চেয়ে বেশি টাকা, আর একই order-এ দ্বিতীয় অনুরোধ, দুটোই বাতিল। **Prompt-এ লেখা নিয়ম Claude ভুলে যেতে পারে, code ভোলে না।**
- **`key`:** প্রতিটা অনুরোধের নিজস্ব চাবি। Chapter 4-এ এটা দিয়ে একই refund দুবার পাঠানো আটকাব।

*In English: design the agent-computer interface with poka-yoke: give the agent a propose tool instead of a pay tool, take money as whole taka, say in the description when to call it, and enforce the money rules (range, one request per order) in the tool code.*

### Loop-এর সীমা · Limits on the loop

এবার loop। Post #04-এর `ask`-এর মতোই, কিন্তু চারটা পার্থক্য:

```python
# haatbot/refund_agent.py
import anthropic
from loop import reply_text
from refund_tools import REFUND_TOOLS, RUNNERS

client = anthropic.Anthropic()

REFUND_SYSTEM = (
    "তুমি Haat-এর refund যাচাইকারী। Customer-এর অভিযোগ tool দিয়ে যাচাই করো: "
    "order, delivery log, আগের refund। প্রমাণ মিললে propose_refund ডাকো, না মিললে "
    "customer-এর কাছে ছবি বা আরও তথ্য চাও। প্রতিটা tool ডাকার আগে এক লাইনে লেখো কেন ডাকছ। "
    "টাকা কখনো নিজে পাঠাবে না: Haat-এর একজন কর্মী অনুমোদন দেবেন।"
)
MAX_STEPS = 8


def run_tool(block):
    try:
        output = RUNNERS[block.name](**block.input)
        return {"type": "tool_result", "tool_use_id": block.id, "content": output}
    except Exception as error:
        return {"type": "tool_result", "tool_use_id": block.id, "content": str(error), "is_error": True}


def log_step(case_log, response):
    for block in response.content:
        if block.type == "text":
            case_log.append("plan: " + block.text)
        elif block.type == "tool_use":
            case_log.append(f"tool: {block.name} {block.input}")


def handle_refund(text):
    messages = [{"role": "user", "content": text}]
    case_log = []
    for _ in range(MAX_STEPS):
        response = client.messages.create(
            model="claude-sonnet-5-5",
            max_tokens=16000,
            system=REFUND_SYSTEM,
            tools=REFUND_TOOLS,
            messages=messages,
        )
        messages.append({"role": "assistant", "content": response.content})
        log_step(case_log, response)
        if response.stop_reason != "tool_use":
            return reply_text(response)
        results = [run_tool(block) for block in response.content if block.type == "tool_use"]
        messages.append({"role": "user", "content": results})
    send_to_staff(text, case_log)
    return "আপনার অভিযোগটা Haat-এর একজন কর্মীর কাছে পাঠানো হয়েছে। তিনি শিগগির যোগাযোগ করবেন।"
```

চারটা পার্থক্য:

1. **`try` আর `is_error`:** কোনো tool ব্যর্থ হলে loop ভাঙে না। Error Claude-এর কাছে যায়, Claude পথ বদলায়।
2. **`log_step` আর "কেন ডাকছ লেখো":** প্রতিটা ধাপের পরিকল্পনা আর tool call খাতায় ওঠে। লেখাটার **transparency** নীতি: agent কী ভেবে কী করল, পরে মানুষ দেখতে পারে। Chapter 4-এ এই খাতাই কর্মীর পর্দায় যাবে।
3. **`MAX_STEPS = 8`:** থামার শর্ত। সাধারণ refund কেস ৪ থেকে ৫ ধাপে শেষ হয়, তাই ৮ উদার।
4. **সীমা ফুরোলে `send_to_staff`, crash না:** post #04 `RuntimeError` ছুড়ত। Production-এ customer-কে error দেখানোর চেয়ে **কেসটা খাতা সহ মানুষের হাতে দেওয়া** ভালো। `send_to_staff` Haat-এর ticket system-এ কেস খোলে; সেই code এখানে দেখাইনি।

<figure class="diagram">
<svg viewBox="0 0 560 235" role="img" aria-label="Claude asks for a tool, code checks the call, the tool runs, and its real result goes back to Claude for the next step; the loop stops when Claude is done or after 8 steps, when the case goes to staff">
<defs><marker id="cdf07-arrow3" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node" x="20" y="30" width="130" height="44" rx="8"/><text x="85" y="52">Claude</text>
<path class="arrow" d="M152 52 L188 52" marker-end="url(#cdf07-arrow3)"/>
<rect class="node skip" x="190" y="30" width="160" height="44" rx="8"/><text x="270" y="52">code checks</text>
<path class="arrow" d="M352 52 L388 52" marker-end="url(#cdf07-arrow3)"/>
<rect class="node" x="390" y="30" width="150" height="44" rx="8"/><text x="465" y="52">tool runs</text>
<path class="arrow" d="M465 76 L465 108" marker-end="url(#cdf07-arrow3)"/>
<rect class="node up" x="390" y="110" width="150" height="44" rx="8"/><text x="465" y="132">real result</text>
<path class="arrow" d="M388 132 L85 132 L85 77" marker-end="url(#cdf07-arrow3)"/>
<text class="note" x="236" y="150">next step reads it</text>
<rect class="node skip" x="20" y="182" width="520" height="40" rx="8"/>
<text class="note" x="280" y="202">stop: done → reply · 8 steps → hand to staff</text>
</svg>
<figcaption>Every step reads a real result, and the loop always ends: with a reply, or with the case in a person's hands. প্রতিটা ধাপ আসল ফল পড়ে, আর loop সবসময় শেষ হয়: উত্তর দিয়ে, নয়তো কেসটা মানুষের হাতে দিয়ে।</figcaption>
</figure>

*In English: the refund loop returns tool failures as `is_error` instead of crashing, logs Claude's plan and every tool call for transparency, caps the run at eight steps, and when the cap is hit hands the case and its log to staff with a polite message to the customer.*

### Runner না নিজের loop · Runner or your own loop

Post #04-এর **tool runner** দিয়েও এই agent চলে: `@beta_tool` function, আর `max_iterations=8` হলো `MAX_STEPS`। Function exception ছুড়লে runner সেটা error হিসেবে Claude-কে পাঠায়।

কোনটা নেবেন?

| প্রয়োজন | পছন্দ |
|---|---|
| সাধারণ loop, সব tool নিরাপদ (যেমন আমাদের `propose_refund`) | **Runner,** কম code |
| প্রতি ধাপে নিজের log, নিজের সীমা ফুরোনোর আচরণ | **নিজের loop,** বা runner-এর প্রতিটা message ধরে log |
| কোনো tool চলার **আগে** loop থামিয়ে মানুষের জন্য অপেক্ষা | **নিজের loop** (Chapter 4) |

আমাদের `propose_refund` নিজেই নিরাপদ, তাই runner-ও চলত। Log আর সীমা ফুরোনোর আচরণ পরিষ্কার দেখাতে এখানে নিজের loop রাখলাম।

*In English: the post #04 tool runner can drive this agent too, with `max_iterations` as the step cap; write your own loop when you need custom logging, your own behaviour at the cap, or a pause before a tool runs.*

> [!WARNING]
> **Exam trap:** "System prompt-এ লিখে দিয়েছি 'order total-এর বেশি refund দেবে না', তাই নিরাপদ"। **না।** Prompt নির্দেশনা, পাহারা না। **টাকার নিয়ম tool-এর code-এ বসান,** ভাঙলে `is_error` ফেরত দিন। আরেকটা ফাঁদ: step-এর সীমা নেই এমন agent। **থামার শর্ত না থাকলে ভুলের loop খরচ বাড়াতেই থাকে।**

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **ভুল জমা আটকানো:** প্রতি ধাপে আসল ফল পড়লে এক ধাপের ভুল পরের ধাপে ধরা পড়ে।
- **খরচের সীমা:** `MAX_STEPS` ছাড়া একটা বিভ্রান্ত agent সারা রাত call করতে পারে।
- **Debug:** কর্মী বা আপনি log দেখে বুঝবেন agent কোথায় ভুল পথে গেল।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Agent-এর "ground truth" কোথা থেকে আসে?</summary>

**প্রতিটা ধাপের আসল tool result থেকে,** যেমন order-এর তথ্য বা delivery log। অনুমান থেকে না।

</details>

<details class="quiz">
<summary>২. HaatBot-এর refund agent-এর হাতে কেন টাকা পাঠানোর tool নেই?</summary>

**Poka-yoke:** `propose_refund` শুধু অনুরোধ তৈরি করে। Agent ভুল করলেও টাকা যায় না, কারণ পাঠানোর ক্ষমতাই তার নেই।

</details>

<details class="quiz">
<summary>৩. `MAX_STEPS` ফুরোলে production agent-এর কী করা উচিত?</summary>

**কেসটা log সহ মানুষের হাতে দেওয়া,** আর customer-কে ভদ্রভাবে জানানো। Crash করে error দেখানো না।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. In testing, HaatBot's refund agent proposed a ৳12,500 refund on a ৳1,250 order. The system prompt says "never refund more than the order total". What went wrong, and how do you fix it so it cannot happen again?</summary>

**কী হয়েছে:** নিয়মটা ছিল **শুধু prompt-এ।** Prompt Claude-কে পথ দেখায়, কিন্তু আটকায় না। হয়তো Claude একটা শূন্য বেশি লিখেছে।

**ঠিক করা:**

1. **নিয়ম code-এ:** `propose_refund` নিজে order total-এর সাথে মেলায়। বেশি হলে `ValueError`, যা `is_error` হয়ে Claude-এর কাছে ফেরে, আর Claude সংখ্যা ঠিক করে।
2. **Input-এর আকার:** `amount_taka` integer, পূর্ণ ৳। দশমিক বা কমা নিয়ে গোলমাল কমে।
3. **তবু মানুষের অনুমতি:** টাকা যাওয়ার আগে কর্মী দেখেন (Chapter 4)।
4. **Eval-এ এই কেস রাখুন,** যাতে পরের বদলে আবার না ফেরে।

</details>

<details class="quiz">
<summary>Scenario ২. A customer's complaint confuses the refund agent: it keeps calling get_delivery_log for different order numbers and never reaches an answer. The request finally times out and the customer sees an error page. What should the loop have done?</summary>

**থামার শর্ত লাগত:** `MAX_STEPS`-এর মতো সর্বোচ্চ ধাপ, যেমন ৮। এতে খরচও সীমায় থাকে।

**সীমায় পৌঁছালে:**

1. **Crash না,** কেসটা **খাতা (log) সহ** Haat-এর কর্মীর কাছে পাঠানো।
2. Customer-কে ভদ্র বার্তা: "একজন কর্মী শিগগির যোগাযোগ করবেন"।
3. Log দেখে কারণ খোঁজা: হয়তো customer order নম্বর দেননি, তখন agent-এর উচিত ছিল **প্রশ্ন করা।** System prompt-এ সেটা যোগ করুন, আর কেসটা eval-এ রাখুন।

</details>

#### MCQ

**MCQ ১.** What does "ground truth from the environment" mean for an agent loop?

- **A.** The model's training data
- **B.** Real results from tools and the environment at each step, used to judge progress
- **C.** The system prompt
- **D.** A human reviewing every step

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** প্রতি ধাপের আসল ফল, যেমন tool result। A পুরোনো, এই কেসের খবর জানে না। C নির্দেশনা, পরিবেশের খবর না। D checkpoint, প্রতি ধাপের ground truth না।

</details>

**MCQ ২.** Where should the rule "a refund can never exceed the order total" be enforced?

- **A.** Only in the system prompt
- **B.** Only in the tool description
- **C.** In the tool's code, which returns an error the agent can read
- **D.** Nowhere, Claude will follow common sense

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Code নিয়ম ভাঙতে দেয় না, আর `is_error` দিয়ে Claude বোঝে কী ঠিক করতে হবে। A আর B পথ দেখায়, আটকায় না; ওগুলো থাকুক, কিন্তু একা যথেষ্ট না। D ঝুঁকি।

</details>

**MCQ ৩.** Which change is an example of poka-yoke in tool design?

- **A.** Giving the agent a propose_refund tool instead of a send_money tool
- **B.** Writing a longer system prompt
- **C.** Raising max_tokens
- **D.** Using a bigger model

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** Tool-এর নকশাই ভুলের ক্ষতি আটকায়: অনুরোধ ভুল হলেও টাকা যায় না। B, C, D কোনোটাই ভুল করা কঠিন বানায় না।

</details>

**MCQ ৪.** A refund agent reaches its step cap without finishing. What is the best production behaviour?

- **A.** Raise an exception that shows a stack trace to the customer
- **B.** Remove the cap and keep going
- **C.** Hand the case and its step log to a person, and tell the customer politely
- **D.** Approve the refund automatically

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** কেস হারায় না, customer জানে কী হচ্ছে, আর log দেখে কারণ খোঁজা যায়। A খারাপ অভিজ্ঞতা। B খরচ আর ভুলের loop। D যাচাই ছাড়া টাকা দেওয়া, সবচেয়ে বিপজ্জনক।

</details>

**MCQ ৫.** In the Python SDK's tool runner, which parameter plays the role of MAX_STEPS?

- **A.** `max_tokens`
- **B.** `max_iterations`
- **C.** `stop_sequences`
- **D.** `tool_choice`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** `max_iterations` runner-এর loop-এর সীমা। A একটা উত্তরের দৈর্ঘ্যের সীমা। C লেখা থামানোর শব্দ। D কোন tool ডাকবে সেটা নিয়ন্ত্রণ করে।

</details>

**MCQ ৬.** Why does HaatBot ask Claude to write one line of reasoning before each tool call and log it?

- **A.** It makes the API cheaper
- **B.** Transparency: people can see the agent's plan and find where it went wrong
- **C.** The API requires text before every tool call
- **D.** It removes the need for a step cap

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** লেখাটার transparency নীতি: পরিকল্পনা দেখা গেলে review আর debug সহজ। A উল্টো, কিছু token বাড়ে। C ভুল, text বাধ্যতামূলক না। D ভুল, সীমা তবুও লাগে।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - Agent প্রতি ধাপে **আসল tool result** পড়ে সিদ্ধান্ত নেয়।
> - Tool-এ **poka-yoke:** পাঠানো না, **প্রস্তাব;** পূর্ণ ৳; কখন ডাকবে description-এ।
> - **টাকার নিয়ম code-এ,** ভাঙলে `is_error`।
> - **`MAX_STEPS`** (runner-এ `max_iterations`), সীমা ফুরোলে **মানুষের হাতে,** crash না।
> - প্রতিটা ধাপ **log** করুন: transparency।

## 3. Deployment Path · কোথায় চালাবেন

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** একটা agent চালানোর তিনটা পথ কী (Messages API-তে নিজের loop, Claude Agent SDK, Claude Managed Agents), প্রতিটায় loop আর tool কোথায় চলে, আপনাকে কী বানাতে হয়, আর HaatBot-এর কোন কাজ কোন পথে যাবে।
>
> **In short:** On the Messages API you write and host the loop and the tools yourself, for the most control. The Claude Agent SDK gives you Claude Code's loop, built-in tools, permissions and hooks as a library inside a process you run. Claude Managed Agents (beta) runs the loop for you on Anthropic's side, with tools in a managed sandbox, a versioned agent config and sessions driven by events; your own custom tools still run in your code. Pick by how much control you need, where the tools must run, and how long the work takes.

### রান্নার তিন উপায় · Three ways to get dinner

Haat-এর অফিসে ঈদের দাওয়াত। খাবারের তিন উপায়:

- **নিজে বাজার করে নিজের চুলায় রান্না:** মসলা থেকে পরিবেশন, সব আপনার হাতে। সবচেয়ে বেশি নিয়ন্ত্রণ, সবচেয়ে বেশি খাটুনি।
- **রেডিমেড kitchen set কিনে নিজের বাসায় বসানো:** চুলা, হাঁড়ি, রেসিপি সব তৈরি। রান্না হয় **আপনার বাসাতেই,** কিন্তু যন্ত্রপাতি বানাতে হয় না।
- **Catering company:** তাদের রান্নাঘর, তাদের বাবুর্চি। আপনি menu ঠিক করেন, খাবার আসে। শুধু **নিজের বাড়ির বিশেষ আচার** নিজে পাঠান।

Agent চালানোর পথও তিনটা, ঠিক এই ক্রমে:

| পথ | Loop কে চালায় | Tool কোথায় চলে | আপনাকে বানাতে হয় | মানায় |
|---|---|---|---|---|
| **Messages API + নিজের loop** (বা tool runner) | আপনার code | আপনার server | loop, state, retry, log সব | পুরো নিয়ন্ত্রণ, নিজের tool, ছোট কাজ |
| **Claude Agent SDK** | SDK, আপনার process-এ | আপনার machine; file পড়া-লেখা, command, web search আগে থেকেই আছে | process চালানো, নিজের tool যোগ | file আর command নিয়ে কাজ, Claude Code-এর মতো agent |
| **Claude Managed Agents** (beta) | Anthropic | Anthropic-এর sandbox container (বা আপনার নিজের sandbox); custom tool আপনার code-এ | agent config একবার, প্রতি কাজে session, event সামলানো | লম্বা, async কাজ, নির্দিষ্ট সময়ে চলা কাজ |

<figure class="diagram">
<svg viewBox="0 0 560 245" role="img" aria-label="Three rows: Messages API, where the loop and tools run on your side; Agent SDK, where the loop runs in your process and tools on your server; Managed Agents, where Anthropic runs the loop and tools run in an Anthropic sandbox; custom tools always run in your code">
<text class="start" x="185" y="14">loop runs in</text>
<text class="start" x="375" y="14">tools run in</text>
<rect class="node" x="10" y="25" width="160" height="44" rx="8"/><text x="90" y="47">Messages API</text>
<rect class="node down" x="185" y="25" width="175" height="44" rx="8"/><text x="272" y="47">your code</text>
<rect class="node down" x="375" y="25" width="180" height="44" rx="8"/><text x="465" y="47">your server</text>
<rect class="node" x="10" y="85" width="160" height="44" rx="8"/><text x="90" y="107">Agent SDK</text>
<rect class="node down" x="185" y="85" width="175" height="44" rx="8"/><text x="272" y="107">your process</text>
<rect class="node down" x="375" y="85" width="180" height="44" rx="8"/><text x="465" y="107">your server</text>
<rect class="node" x="10" y="145" width="160" height="44" rx="8"/><text x="90" y="167">Managed Agents</text>
<rect class="node up" x="185" y="145" width="175" height="44" rx="8"/><text x="272" y="167">Anthropic</text>
<rect class="node up" x="375" y="145" width="180" height="44" rx="8"/><text x="465" y="167">a sandbox</text>
<rect class="node skip" x="10" y="203" width="545" height="36" rx="8"/>
<text class="note" x="282" y="221">on every path, your custom tools run in your code</text>
</svg>
<figcaption>Moving down the rows, you hand more of the work to Anthropic and write less code yourself. নিচের সারিতে যত নামবেন, তত বেশি কাজ Anthropic-এর হাতে, আর আপনার code তত কম।</figcaption>
</figure>

*In English: like cooking yourself, installing a ready kitchen at home, or hiring a caterer, you can run the loop yourself on the Messages API, run Claude Code's harness in your own process with the Agent SDK, or let Anthropic run the loop and sandbox with Managed Agents.*

### নিজের loop · Your own loop on the Messages API

Chapter 2-এর `handle_refund` এই পথে। আমরাই loop লিখেছি, আমরাই tool চালাই, আমাদের server-এ।

- **সুবিধা:** প্রতিটা ধাপ আপনার হাতে: কোন model, কোন tool, কতবার, কখন থামবে, কী log হবে। Haat-এর database আর payment service আপনার network-এর ভেতরেই থাকে।
- **খরচ:** সব আপনার দায়িত্ব। লম্বা কাজ হলে state সংরক্ষণ, server restart হলে আবার শুরু, timeout, retry।

লেখাটার পরামর্শও এখানে মেলে: **শুরু করুন সরাসরি API দিয়ে।** Framework ব্যবহার করলেও তার ভেতরের code বুঝে নিন, কারণ framework prompt আর response আড়াল করে debug কঠিন করতে পারে।

*In English: your own Messages API loop gives full control and keeps Haat's database and payments inside your network, at the cost of building state, restarts, timeouts and retries yourself; start here and understand any framework you add.*

### Claude Agent SDK · Claude Code as a library

**Claude Agent SDK** হলো Claude Code-এর loop, tool আর context ব্যবস্থাপনা, Python আর TypeScript-এ library হিসেবে। এতে **file পড়া, লেখা, edit, command চালানো, web search** আগে থেকেই আছে, সাথে hook, subagent, MCP, permission আর session। চলে **আপনার নিজের process-এ।** Python-এ `pip install claude-agent-sdk`।

HaatBot-এর একটা ভালো কাজ এই পথে: প্রতি সপ্তাহের refund CSV পড়ে কারণ খোঁজা।

```python
# tools/refund_report.py
import asyncio
from claude_agent_sdk import ClaudeAgentOptions, query


async def main():
    options = ClaudeAgentOptions(
        system_prompt="তুমি Haat-এর refund খাতার বিশ্লেষক। শুধু পড়বে, কিছু বদলাবে না।",
        allowed_tools=["Read", "Grep", "Glob"],
        disallowed_tools=["Bash", "Write", "Edit"],
        max_turns=10,
    )
    prompt = "refunds/ folder-এ এই সপ্তাহের CSV পড়ে refund-এর সবচেয়ে বড় তিনটা কারণ বলো।"
    async for message in query(prompt=prompt, options=options):
        print(message)


asyncio.run(main())
```

- **`allowed_tools`:** এই tool-গুলো **অনুমতি না চেয়েই** চলে। কিন্তু এটা Claude-কে **শুধু এগুলোতে বাঁধে না।**
- **`disallowed_tools`:** নাম দিলে tool-টাই Claude-এর সামনে থেকে সরে যায়। **বাঁধতে চাইলে এটা লাগে।**
- **`max_turns`:** agent-এর ধাপের সীমা, Chapter 2-এর `MAX_STEPS`-এর মতো।
- নিজের tool যোগ করতে `@tool` decorator আর `create_sdk_mcp_server()`; Claude সেটা দেখে `mcp__<server>__<tool>` নামে।

Refund agent কেন এই পথে না? তার কাজ file বা command না, Haat-এর database আর ছোট কয়েকটা tool। Agent SDK-এর বড় সুবিধা (file আর command-এর built-in tool) এখানে কাজে লাগে না।

*In English: the Claude Agent SDK packages Claude Code's loop, built-in file, command and web tools, hooks, subagents and permissions as a Python or TypeScript library running in your process; `allowed_tools` auto-approves but does not restrict, so use `disallowed_tools` to remove tools, and `max_turns` to cap the run.*

### Claude Managed Agents · Anthropic runs the loop

**Claude Managed Agents** (এখন **beta**) একটা তৈরি agent harness, যা Anthropic-এর infrastructure-এ চলে। **Loop চালায় Anthropic।** Bash, file আর web-এর tool চলে প্রতিটা session-এর নিজস্ব **sandbox container-এ,** Anthropic-এর বা আপনার নিজের চালানো। চারটা মূল জিনিস:

| জিনিস | কাজ | কতবার |
|---|---|---|
| **Agent** | model, system prompt, tool, MCP server, skill; **version সহ** সংরক্ষিত | **একবার** তৈরি, id রেখে বারবার ব্যবহার |
| **Environment** | session কোথায় চলবে (cloud sandbox বা নিজের) | একবার |
| **Session** | একটা চলমান agent, নিজের কথোপকথন সহ | প্রতিটা কাজে |
| **Events** | আপনার app আর agent-এর মাঝের বার্তা | কাজ চলাকালীন |

**Custom tool** (যেমন `propose_refund`) Claude নিজে চালায় না। Agent একটা `agent.custom_tool_use` event পাঠায়, **আপনার code** tool চালিয়ে `user.custom_tool_result` ফেরত পাঠায়। মানে Haat-এর database তখনো আপনার server-এই থাকে:

```python
# haatbot/managed_refund.py
import anthropic
from refund_tools import RUNNERS

client = anthropic.Anthropic()

AGENT_ID = "agent_..."        # setup script-এ একবার agents.create, id এখানে
ENVIRONMENT_ID = "env_..."


def handle_refund_managed(text):
    session = client.beta.sessions.create(agent=AGENT_ID, environment_id=ENVIRONMENT_ID)
    with client.beta.sessions.events.stream(session_id=session.id) as stream:
        client.beta.sessions.events.send(
            session_id=session.id,
            events=[{"type": "user.message", "content": [{"type": "text", "text": text}]}],
        )
        for event in stream:
            if event.type == "agent.custom_tool_use":
                output = RUNNERS[event.name](**event.input)
                client.beta.sessions.events.send(
                    session_id=session.id,
                    events=[{
                        "type": "user.custom_tool_result",
                        "custom_tool_use_id": event.id,
                        "content": [{"type": "text", "text": output}],
                    }],
                )
            elif event.type == "session.status_idle" and event.stop_reason.type != "requires_action":
                return session.id
```

- **`AGENT_ID`:** agent **প্রতিবার তৈরি করবেন না।** Setup-এ একবার `client.beta.agents.create(...)`, id সংরক্ষণ। Config বদলালে agent update করুন, নতুন version হয়; চলমান session নিজের version-এ থাকে।
- **আগে stream খুলুন, তারপর বার্তা পাঠান:** stream খোলার পরের event-ই শুধু আসে।
- **`requires_action`:** session থেমে **আপনার উত্তরের অপেক্ষায়** (custom tool-এর ফল বা অনুমতি)। তখন বেরোবেন না।
- সংক্ষেপে রাখতে tool-এর error ধরিনি; Chapter 2-এর `try` এখানেও লাগবে।

**কখন মানায়:** লম্বা, async কাজ, যেখানে agent অনেকক্ষণ file আর command নিয়ে কাজ করে, বা নির্দিষ্ট সময়ে নিজে চলে। Loop, sandbox, session-এর state আর ইতিহাস Anthropic সামলায়।

**মাথায় রাখুন:** Managed Agents এখনো beta। Session মুছে না দেওয়া পর্যন্ত থাকে, আর এটা ZDR বা HIPAA-র আওতায় নেই। Customer-এর তথ্য পাঠানোর আগে Haat-এর তথ্য-নীতি মিলিয়ে নিন।

*In English: Claude Managed Agents (beta) runs the loop on Anthropic's infrastructure with tools in a per-session sandbox; create the versioned agent once and start a session per task, drive it with events, and answer `agent.custom_tool_use` with `user.custom_tool_result` from your own code; it suits long, asynchronous or scheduled work, and you should check data rules first because it is in beta, keeps sessions until deleted, and is not ZDR or HIPAA eligible.*

### HaatBot-এর পছন্দ · HaatBot's choice

| কাজ | পথ | কেন |
|---|---|---|
| Refund যাচাই (Chapter 2) | **Messages API, নিজের loop** | ছোট কাজ, Haat-এর নিজের database, প্রতি ধাপে নিয়ন্ত্রণ |
| সাপ্তাহিক refund CSV বিশ্লেষণ | **Agent SDK** | file পড়ার built-in tool, Haat-এর নিজের machine-এ |
| রাতভর অনেক order-এর লম্বা audit | **Managed Agents** বিবেচনায় | লম্বা, async, sandbox লাগে; তবে আগে তথ্য-নীতি দেখুন |

নিয়ম একটাই: **যে পথে সবচেয়ে কম জটিলতায় কাজ হয়।** Chapter 1-এর পরামর্শ এখানেও খাটে।

*In English: HaatBot keeps the short refund check on its own Messages API loop, uses the Agent SDK for a file-reading weekly report, and would consider Managed Agents for long overnight work after checking data rules.*

> [!WARNING]
> **Exam trap:** "Agent SDK-এ `allowed_tools=["Read"]` দিলাম, তাই agent শুধু Read চালাতে পারবে"। **না।** `allowed_tools` শুধু **অনুমতি ছাড়া চালানোর** তালিকা। **Tool সরাতে `disallowed_tools`।** আরেকটা ফাঁদ: Managed Agents-এ **প্রতিটা run-এ `agents.create`।** Agent একবার তৈরি হয়, **প্রতি run-এ নতুন session।**

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **ভুল পথ মানে বাড়তি খাটুনি:** ছোট কাজে বড় harness, বা লম্বা কাজে নিজের হাতে state সামলানো।
- **নিরাপত্তা:** tool কোথায় চলে আর তথ্য কোথায় যায়, সেটা পথের উপর নির্ভর করে।
- **পরীক্ষা:** "কোন পরিস্থিতিতে কোন পথ" scenario প্রশ্নে আসে।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. তিন পথের কোনটায় loop Anthropic চালায়?</summary>

**Claude Managed Agents।** Messages API-তে আপনার code, Agent SDK-তে আপনার process চালায়।

</details>

<details class="quiz">
<summary>২. Managed Agents-এ একটা custom tool কে চালায়?</summary>

**আপনার code।** Agent `agent.custom_tool_use` পাঠায়, আপনি tool চালিয়ে `user.custom_tool_result` ফেরত দেন।

</details>

<details class="quiz">
<summary>৩. Agent SDK-এ একটা tool পুরো সরিয়ে দিতে কোন option?</summary>

**`disallowed_tools`।** `allowed_tools` শুধু অনুমতি ছাড়া চালানোর তালিকা, বাঁধে না।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. Haat wants a nightly job: an agent reads thousands of order files, runs scripts on them and writes a report. It can take hours. The team does not want to host a sandbox or keep state between restarts. Which deployment path fits, and what must they set up once versus per run?</summary>

**পথ: Claude Managed Agents।** লম্বা, async কাজ, file আর script চালাতে sandbox লাগে, আর loop ও state Anthropic সামলায়।

**একবার:**

1. **Environment:** session কোথায় চলবে।
2. **Agent:** model, system prompt, tool; id আর version সংরক্ষণ। বদলাতে update, নতুন create না।

**প্রতি run-এ:** একটা নতুন **session,** তারপর event: বার্তা পাঠানো, stream পড়া, custom tool-এর ফল ফেরত দেওয়া।

**আগে দেখুন:** এটা beta, session মুছে না দেওয়া পর্যন্ত থাকে, ZDR বা HIPAA-র আওতায় নেই। Customer-এর তথ্য থাকলে নীতি মিলিয়ে নিন।

</details>

<details class="quiz">
<summary>Scenario ২. A developer builds a read-only report agent with the Agent SDK and sets allowed_tools=["Read", "Grep"]. In testing, the agent tries to run a Bash command that deletes a temp folder. Why did this happen, and how should they lock it down?</summary>

**কেন:** `allowed_tools` শুধু বলে কোন tool **অনুমতি না চেয়ে** চলবে। এটা Claude-কে অন্য tool থেকে **আটকায় না।** তাই Claude Bash চাইতে পেরেছে।

**ঠিক করা:**

1. **`disallowed_tools=["Bash", "Write", "Edit"]`:** নাম দিলে tool-টাই Claude-এর সামনে থেকে সরে যায়।
2. **`max_turns`** দিয়ে ধাপের সীমা।
3. দরকার হলে **`PreToolUse` hook** দিয়ে প্রতিটা call যাচাই; hook-এর নিষেধ সব mode-এ খাটে।

</details>

#### MCQ

**MCQ ১.** In Claude Managed Agents, who runs the agent loop?

- **A.** Your web server
- **B.** Anthropic's infrastructure
- **C.** The customer's browser
- **D.** The Agent SDK in your process

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Managed Agents-এ loop Anthropic চালায়, tool চলে sandbox-এ। A Messages API-র পথ। C-র ভিত্তি নেই। D Agent SDK-এর পথ।

</details>

**MCQ ২.** A Managed Agents session emits `agent.custom_tool_use`. What should your code do?

- **A.** Nothing, Anthropic runs custom tools in the sandbox
- **B.** Run the tool and send back `user.custom_tool_result` with the event's id
- **C.** Send a new `user.message` with the result
- **D.** Create a new agent

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Custom tool আপনার code চালায়, ফল যায় `user.custom_tool_result`-এ, `custom_tool_use_id` সহ। A ভুল, Claude custom tool নিজে চালায় না। C ভুল event। D অপ্রাসঙ্গিক।

</details>

**MCQ ৩.** In the Agent SDK, what does `allowed_tools` do?

- **A.** Restricts Claude to only those tools
- **B.** Auto-approves those tools without asking; it does not remove other tools
- **C.** Deletes all other tools from the machine
- **D.** Sets the maximum number of turns

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** তালিকার tool অনুমতি ছাড়া চলে, বাকিগুলো সরে না। A এই পরীক্ষার সবচেয়ে পরিচিত ভুল; সরাতে `disallowed_tools`। C-র ভিত্তি নেই। D হলো `max_turns`।

</details>

**MCQ ৪.** In Managed Agents, which object do you create once and reuse, with versions?

- **A.** Session
- **B.** Event
- **C.** Agent
- **D.** Stream

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Agent একবার তৈরি হয়, বদলালে নতুন version। A প্রতি কাজে নতুন। B আর D কাজ চলাকালীন বার্তা আর তার প্রবাহ।

</details>

**MCQ ৫.** HaatBot's refund check is short, uses a few custom tools against Haat's own database, and needs control over every step. Which path fits best?

- **A.** Messages API with your own loop
- **B.** Managed Agents with a cloud sandbox
- **C.** Agent SDK with Bash enabled
- **D.** A single call with no tools

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** ছোট কাজ, নিজের tool, প্রতি ধাপে নিয়ন্ত্রণ: নিজের loop সবচেয়ে সহজ। B লম্বা async কাজের জন্য, এখানে বাড়তি। C-তে Bash-এর দরকারই নেই। D-তে যাচাইয়ের tool ছাড়া refund-এর কেস দেখা যায় না।

</details>

**MCQ ৬.** Which Agent SDK option caps how many agentic turns a run can take?

- **A.** `max_tokens`
- **B.** `max_turns`
- **C.** `allowed_tools`
- **D.** `system_prompt`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** `max_turns` ধাপের সীমা। A উত্তরের দৈর্ঘ্য। C অনুমতির তালিকা। D নির্দেশনা।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **Messages API:** loop আর tool আপনার, নিয়ন্ত্রণ সবচেয়ে বেশি।
> - **Agent SDK:** Claude Code-এর harness library হিসেবে, **আপনার process-এ;** built-in file, command, web tool।
> - **Managed Agents (beta):** **loop Anthropic-এর,** tool sandbox-এ; **Agent একবার, Session প্রতি কাজে।**
> - **Custom tool সব পথে আপনার code চালায়।**
> - `allowed_tools` বাঁধে না, **`disallowed_tools`** সরায়।

## 4. Human Checkpoint · মানুষের অনুমতি

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** কোন কাজের আগে মানুষের অনুমতি লাগে, HaatBot-এ প্রস্তাব, অনুমতি আর টাকা পাঠানো কীভাবে আলাদা থাকে, একই refund দুবার যাওয়া কীভাবে আটকায়, loop থামিয়ে কীভাবে অপেক্ষা করা যায়, আর Agent SDK ও Managed Agents-এ একই পাহারা কোথায় বসে।
>
> **In short:** Put a human between the agent and any action that cannot be undone, such as sending money. The safest shape is propose, approve, pay: the agent can only propose, a signed-in staff member approves, and plain code pays once, guarded by a status check and an idempotency key. If the agent itself must call a risky tool, stop the loop, save it, and resume with the tool result or an `is_error` rejection. The Agent SDK does this with `can_use_tool`, and Managed Agents with the `always_ask` permission policy and `user.tool_confirmation`.

### দ্বিতীয় সই · The second signature

Haat-এর ব্যাংক হিসাবের নিয়ম: **৳৫০,০০০-এর বেশি cheque-এ দুটো সই লাগে,** accounts-এর কর্মীর আর finance head-এর। ছোট cheque একজনের সইতে চলে। কারণ সোজা: **বড় টাকা একবার গেলে আর ফেরে না।**

Agent-এর ক্ষেত্রেও একই। লেখাটা বলে, agent **checkpoint-এ থেমে মানুষের মতামত** নিতে পারে। কোন কাজে থামাবেন?

- **ফেরানো যায় না:** টাকা পাঠানো, data মুছে ফেলা।
- **বাইরে যায়:** অনেক customer-কে SMS, সবার জন্য দাম বদল।
- **ঝুঁকি বড়:** কারও account বন্ধ করা।

তথ্য পড়া, order দেখা, প্রস্তাব লেখা: এগুলোতে থামার দরকার নেই। **প্রতিটা ধাপে অনুমতি চাইলে agent ধীর হয়, আর কর্মীরা না পড়েই "OK" চাপা শুরু করেন।** তাই পাহারা শুধু দরজায়, যেখানে ক্ষতি ফেরানো যায় না।

ছোট cheque-এর মতো নিয়মও রাখা যায়: যেমন ৳২০০-এর নিচে আর গত ৩০ দিনে কোনো refund নেই, এমন কেস **code নিজে** অনুমোদন দেয়, আর কর্মী দিনের শেষে তালিকা দেখেন। কিন্তু সেই সীমা থাকে **code-এ, Claude-এর হাতে না।**

*In English: like a cheque above a set amount needing a second signature, put a human checkpoint before actions that cannot be undone or that reach outside, such as payments, deletions and bulk messages; do not gate harmless reads, and if small cases skip the human, that rule lives in code, not with Claude.*

### প্রস্তাব, অনুমতি, পাঠানো · Propose, approve, pay

Chapter 2-এ agent শুধু `propose_refund` ডাকতে পারে। অনুরোধ `PENDING`-এ "waiting" অবস্থায় থাকে। এবার বাকি দুই ধাপ:

<figure class="diagram">
<svg viewBox="0 0 560 240" role="img" aria-label="The agent calls propose_refund, which creates a waiting request; a staff member decides; on reject the customer is told why; on approve plain code pays through bKash; the agent has no pay tool">
<defs><marker id="cdf07-arrow4" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node" x="10" y="20" width="120" height="44" rx="8"/><text x="70" y="42">agent</text>
<path class="arrow" d="M132 42 L148 42" marker-end="url(#cdf07-arrow4)"/>
<rect class="node" x="150" y="20" width="180" height="44" rx="8"/><text x="240" y="42">propose_refund</text>
<path class="arrow" d="M332 42 L348 42" marker-end="url(#cdf07-arrow4)"/>
<rect class="node skip" x="350" y="20" width="120" height="44" rx="8"/><text x="410" y="42">waiting</text>
<path class="arrow" d="M410 66 L410 98" marker-end="url(#cdf07-arrow4)"/>
<rect class="node down" x="335" y="100" width="150" height="44" rx="8"/><text x="410" y="122">staff decides</text>
<path class="arrow" d="M333 122 L292 122" marker-end="url(#cdf07-arrow4)"/>
<rect class="node" x="10" y="100" width="280" height="44" rx="8"/><text x="150" y="122">reject: tell customer why</text>
<path class="arrow" d="M410 146 L410 178" marker-end="url(#cdf07-arrow4)"/>
<rect class="node up" x="315" y="180" width="240" height="44" rx="8"/><text x="435" y="202">approve: code pays</text>
<rect class="node skip" x="10" y="180" width="290" height="44" rx="8"/>
<text class="note" x="155" y="202">the agent has no pay tool</text>
</svg>
<figcaption>The agent can only ask; a person decides; plain code moves the money. Agent শুধু চাইতে পারে; মানুষ সিদ্ধান্ত নেয়; টাকা পাঠায় সাধারণ code।</figcaption>
</figure>

```python
# haatbot/approvals.py
from payments import bkash_refund, notify_customer
from refund_tools import PENDING


def waiting_request(order_id):
    request = PENDING[order_id]
    if request["status"] != "waiting":
        raise ValueError(f"{order_id} is already {request['status']}.")
    return request


def approve_refund(order_id, staff):
    request = waiting_request(order_id)
    request.update(status="approved", staff=staff)
    payment_id = bkash_refund(order_id, request["amount_taka"], idempotency_key=request["key"])
    request.update(status="paid", payment_id=payment_id)
    notify_customer(order_id, f"আপনার ৳{request['amount_taka']} refund bKash-এ পাঠানো হয়েছে।")


def reject_refund(order_id, staff, reason):
    request = waiting_request(order_id)
    request.update(status="rejected", staff=staff, staff_reason=reason)
    notify_customer(order_id, f"দুঃখিত, এই refund দেওয়া যাচ্ছে না: {reason}")
```

- **কে ডাকে:** Haat-এর কর্মীদের dashboard, **login করা কর্মী।** এই function agent-এর tool তালিকায় নেই।
- **`waiting_request`:** শুধু "waiting" অনুরোধেই কাজ। কর্মী দুবার click করলে দ্বিতীয়বার error।
- **`idempotency_key`:** network-এ timeout হয়ে call আবার গেলেও `payments.py` (Haat-এর payment wrapper, এখানে দেখাইনি) একই key দেখে **দ্বিতীয়বার টাকা পাঠায় না।**
- **`staff`:** কে অনুমতি দিল, খাতায় থাকে।
- **বাতিলের কারণ customer-এর কাছে যায়,** যাতে তিনি ছবি পাঠাতে বা অন্য উপায় নিতে পারেন।

কর্মীর পর্দায় কী দেখাবেন? Order, টাকা, agent-এর `reason`, customer-এর আগের refund, আর **Chapter 2-এর `case_log`** (`handle_refund` শেষে অনুরোধের সাথে রেখে দিন)। প্রমাণ পাশাপাশি থাকলে কর্মী দ্রুত আর ঠিক সিদ্ধান্ত নেন।

<div class="chat">
<div class="msg user"><span class="role">user</span>HB-1042-এর ডিম ভাঙা এসেছে, ব্যাগও নিচে ছেঁড়া ছিল।</div>
<div class="msg tool"><span class="role">tool</span>get_order: Nusrat, ডিম ১ ডজন ৳160, আম ২ কেজি ৳360, total ৳1250</div>
<div class="msg tool"><span class="role">tool</span>get_delivery_log: 19:41 delivered, bag torn at the bottom</div>
<div class="msg tool"><span class="role">tool</span>propose_refund: HB-1042, ৳160, waiting_for_staff</div>
<div class="msg assistant"><span class="role">assistant</span>দুঃখিত Nusrat আপা! ডিমের ৳১৬০ refund-এর অনুরোধ করেছি। Haat-এর একজন কর্মী দেখে অনুমোদন দিলেই bKash-এ টাকা যাবে, অনুমোদনের খবর SMS-এ পাবেন।</div>
<div class="msg system"><span class="role">staff</span>Jamal approved HB-1042, ৳160. Paid through bKash.</div>
</div>

খেয়াল করুন, agent customer-কে **"টাকা পাঠিয়েছি" বলেনি,** বলেছে অনুরোধ করেছে। কারণ টাকা পাঠানো তার হাতে নেই। এটা system prompt-এও লিখে দিন।

*In English: the agent only proposes; a signed-in staff member approves or rejects from a dashboard; plain code pays once, guarded by a waiting-status check and an idempotency key, records who approved, tells the customer the outcome, and shows staff the order, the reason, the history and the agent's step log.*

### Loop থামিয়ে অপেক্ষা · Pausing the loop itself

কখনো agent-এর **নিজেরই** ঝুঁকির tool ডাকতে হয়, আর ফল দেখে পরের ধাপ ঠিক করতে হয়। তখন নিজের loop-এ এভাবে থামান:

1. Claude ঝুঁকির tool (`tool_use`) চাইলে **tool চালাবেন না।** Claude-এর turn সহ পুরো `messages` database-এ রাখুন, অবস্থা "waiting"।
2. কর্মী **অনুমতি দিলে:** tool চালান, তার `tool_result` পাঠিয়ে loop আবার চালান।
3. কর্মী **বাতিল করলে:** একই `tool_use_id`-এ `tool_result`, **`is_error: true`** আর কারণ, যেমন "Haat staff rejected: photo shows no damage"। Claude তখন customer-কে জানায় বা অন্য পথ নেয়।
4. Claude-এর `tool_use`-এর **ঠিক পরের user message-এই** `tool_result` লাগে (post #04)। অপেক্ষার মধ্যে customer নতুন কিছু লিখলে সেটা আলাদা রাখুন, ফলাফল পাঠানোর পরে দিন।

অপেক্ষা কয়েক ঘণ্টাও হতে পারে, তাই state **memory-তে না, database-এ।**

*In English: when the agent itself must call a risky tool, do not run it; save the whole conversation, wait for staff, then send either the real `tool_result` or an `is_error` result with the reason, and keep the tool result as the very next user message.*

### অন্য পথে একই পাহারা · The same gate on other paths

Chapter 3-এর অন্য দুই পথেও এই পাহারা আছে, নিজস্ব নামে:

| পথ | পাহারা | সাবধান |
|---|---|---|
| **Messages API** | ঝুঁকির tool agent-কে না দেওয়া (propose), বা উপরের মতো loop থামানো | সবটা আপনার code; state database-এ রাখুন |
| **Agent SDK** | **`can_use_tool`** callback: tool-এর নাম আর input দেখে `PermissionResultAllow` বা `PermissionResultDeny(message=...)` ফেরত | ঝুঁকির tool **`allowed_tools`-এ রাখবেন না,** নইলে callback ডাকাই হয় না। সবসময় চলা যাচাইয়ের জন্য **`PreToolUse` hook** |
| **Managed Agents** | built-in বা MCP tool-এ **`always_ask`** permission policy: call থামে, session **`requires_action`**-এ idle, আপনি **`user.tool_confirmation`** দিয়ে `allow` বা `deny` পাঠান | **`auto`-তে server নিজে ঠিক করে,** তাই এটা নিশ্চিত মানুষের পাহারা না। Custom tool আপনার code চালায়, পাহারা সেখানেই বসান |

**কেউ দেখছে না এমন run-এ** (যেমন রাতের কাজ) থেমে থাকা call-এর উত্তর **`deny`,** কখনো সবকিছুতে `allow` না।

*In English: on the Agent SDK the gate is the `can_use_tool` callback, which never runs for tools listed in `allowed_tools`, with `PreToolUse` hooks for checks that always apply; on Managed Agents it is the `always_ask` policy answered with `user.tool_confirmation` while the session idles with `requires_action`, since `auto` lets the server decide; deny paused calls when nobody is watching.*

> [!WARNING]
> **Exam trap:** "System prompt-এ লিখেছি 'refund-এর আগে অনুমতি নাও', তাই checkpoint আছে"। **না।** Checkpoint মানে **code-এ এমন দরজা যা মানুষ ছাড়া খোলে না।** Claude-কে "are you sure?" জিজ্ঞেস করাও মানুষের অনুমতি না। আরেকটা ফাঁদ: Agent SDK-এ ঝুঁকির tool `allowed_tools`-এ রেখে `can_use_tool`-এ পাহারা বসানো। **Auto-approved tool callback-এ পৌঁছায়ই না।**

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **টাকা ফেরে না:** একটা ভুল refund-এর ক্ষতি পুরো মাসের API খরচের চেয়ে বেশি হতে পারে।
- **ভরসা:** Haat-এর finance team agent মেনে নেবে তখনই, যখন টাকার শেষ সিদ্ধান্ত মানুষের হাতে।
- **পরীক্ষা:** "কোথায় checkpoint বসাবেন, কীভাবে" Course 2-এর শেষ প্রশ্নগুলোর প্রিয় বিষয়।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. HaatBot-এ bKash-এ টাকা কে পাঠায়?</summary>

**সাধারণ code,** কর্মী `approve_refund` ডাকার পরে। Agent শুধু `propose_refund` দিয়ে অনুরোধ করে; পাঠানোর tool তার নেই।

</details>

<details class="quiz">
<summary>২. একই refund দুবার যাওয়া কোন দুটো জিনিস আটকায়?</summary>

**Status যাচাই** (শুধু "waiting" অনুরোধে কাজ) আর **idempotency key** (একই key-তে payment wrapper দ্বিতীয়বার টাকা পাঠায় না)।

</details>

<details class="quiz">
<summary>৩. Managed Agents-এ `always_ask` tool থামলে session-এর stop reason কী, আর আপনি কী পাঠান?</summary>

**`requires_action`।** উত্তরে **`user.tool_confirmation`,** `allow` বা `deny` দিয়ে।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. Karim, a Haat staff member, clicks "Approve" on a ৳900 refund. The page hangs, so he clicks again. The customer receives ৳1,800. What two safeguards were missing, and where do they go?</summary>

**অনুপস্থিত পাহারা:**

1. **Status যাচাই:** approve-এর আগে দেখা অনুরোধ এখনো "waiting" কি না। প্রথম click-এর পরে অবস্থা "approved", তাই দ্বিতীয় click error দিত। এটা `approve_refund`-এ।
2. **Idempotency key:** অনুরোধ তৈরির সময়ই একটা চাবি (`uuid`), আর payment call-এ সেটা পাঠানো। একই key দ্বিতীয়বার এলে payment wrapper নতুন করে টাকা পাঠায় না। এটা `propose_refund` (চাবি তৈরি) আর `payments.py`-তে।

সাথে, কে অনুমতি দিল সেটা খাতায় রাখুন, যাতে এমন ঘটনা খুঁজে বের করা যায়।

</details>

<details class="quiz">
<summary>Scenario ২. A team runs a refund agent on Managed Agents overnight. Its payment MCP tool uses the auto permission policy. In the morning they find refunds were paid with no human review. What should they change?</summary>

**সমস্যা:** `auto`-তে **server নিজে** ঠিক করে allow, deny না ask। তাই এটা নিশ্চিত মানুষের পাহারা না।

**বদলাবেন:**

1. Payment tool-এ **`always_ask`:** প্রতিটা call থামবে, session `requires_action`-এ idle হবে।
2. Client **`user.tool_confirmation`** পাঠাবে, শুধু কর্মীর সিদ্ধান্তের পরে। **কেউ না দেখলে `deny`।**
3. আরও ভালো: payment-কে agent-এর tool-ই না রাখা। Agent শুধু প্রস্তাব দেবে, সকালে কর্মী অনুমোদন দেবেন, তারপর code টাকা পাঠাবে।

</details>

#### MCQ

**MCQ ১.** Which design gives the strongest human checkpoint before a bKash refund?

- **A.** A system prompt that says "ask before refunding"
- **B.** The agent can only propose; a signed-in staff member approves; plain code pays
- **C.** The agent asks itself "are you sure?" before paying
- **D.** A bigger model that makes fewer mistakes

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** টাকা পাঠানোর ক্ষমতাই agent-এর নেই, দরজা খোলে শুধু মানুষ। A নির্দেশনা, পাহারা না। C-তে কোনো মানুষ নেই। D ভুল কমায়, কিন্তু ফেরানো যায় না এমন ভুল আটকায় না।

</details>

**MCQ ২.** In the Agent SDK, a refund tool is listed in `allowed_tools` and also checked in `can_use_tool`. What happens when Claude calls it?

- **A.** `can_use_tool` runs first, then the tool
- **B.** The call is auto-approved and `can_use_tool` is never called
- **C.** The SDK raises an error for the conflict
- **D.** The tool is removed from Claude's context

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** `allowed_tools`-এর tool অনুমতি ছাড়াই চলে, callback পর্যন্ত পৌঁছায় না। A এটাই ফাঁদ। C এমন error নেই। D হলো `disallowed_tools`-এর কাজ।

</details>

**MCQ ৩.** A Managed Agents session idles with `stop_reason` `requires_action` after a tool with the `always_ask` policy is called. What should the client send?

- **A.** `user.message` with "yes"
- **B.** `user.tool_confirmation` with `allow` or `deny`
- **C.** `user.interrupt`
- **D.** Nothing; the session continues by itself after a timeout

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** থেমে থাকা call-এর উত্তর `user.tool_confirmation`, `tool_use_id` সহ। A এই অবস্থায় নতুন কাজের বার্তা নেওয়া হয় না। C কাজ থামায়, অনুমতি দেয় না। D ভুল, session আপনার উত্তরের অপেক্ষায় থাকে।

</details>

**MCQ ৪.** Why does each refund request carry an idempotency key?

- **A.** To encrypt the customer's bKash number
- **B.** So a retried or repeated payment call with the same key does not pay twice
- **C.** To speed up the model
- **D.** To let the agent approve its own refund

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** একই key মানে একই payment, তাই timeout বা দুবার click-এ টাকা দুবার যায় না। A এটা encryption না। C model-এর সাথে সম্পর্ক নেই। D উল্টো, অনুমতি মানুষের।

</details>

**MCQ ৫.** Your own loop is paused on a risky `tool_use`, and staff reject it. What do you send to Claude?

- **A.** Nothing; delete the conversation
- **B.** A new user message saying "rejected", without a `tool_result`
- **C.** A `tool_result` for the same `tool_use_id` with `is_error: true` and the reason
- **D.** Run the tool anyway and hide the result

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** প্রতিটা `tool_use`-এর একটা `tool_result` লাগে; বাতিল হলে `is_error` আর কারণ, যাতে Claude customer-কে জানায়। A customer উত্তর পান না। B-তে `tool_result` নেই, তাই 400। D কর্মীর সিদ্ধান্ত অমান্য।

</details>

**MCQ ৬.** Which action needs a human checkpoint the most?

- **A.** Reading an order's delivery log
- **B.** Looking up a customer's past refunds
- **C.** Sending a refund to a customer's bKash
- **D.** Writing a one-line plan before a tool call

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** টাকা একবার গেলে ফেরে না। A, B আর D শুধু পড়া বা লেখা পরিকল্পনা, ক্ষতি নেই; এগুলোতে থামালে agent শুধু ধীর হয়।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - পাহারা **ফেরানো যায় না এমন কাজের দরজায়:** টাকা, মোছা, বাইরে পাঠানো।
> - **Propose, approve, pay:** agent প্রস্তাব দেয়, **login করা কর্মী** অনুমতি দেয়, **code** পাঠায়।
> - দুবার পাঠানো আটকায় **status যাচাই আর idempotency key।**
> - Loop থামালে state database-এ; বাতিল হলে **`is_error` আর কারণ।**
> - Agent SDK: **`can_use_tool`** (tool `allowed_tools`-এ না)। Managed Agents: **`always_ask`, `user.tool_confirmation`;** `auto` নিশ্চিত পাহারা না।

## এরপর কী · What's next

HaatBot এখন বোঝে কোন কাজে workflow যথেষ্ট আর কোথায় agent লাগে। Refund agent প্রতি ধাপে আসল তথ্য দেখে, সীমার মধ্যে থাকে, নিজের পথে চলে, আর টাকা পাঠানোর আগে থামে, যাতে Haat-এর একজন কর্মী সিদ্ধান্ত নেন। এখানেই Course 2 শেষ। পরের post [Claude Dev Foundations #08: Working with Claude Code](/blog/claude-dev-foundations-08-claude-code)-এ Course 3 শুরু: HaatBot-এর repo Claude Code দিয়ে কাজের জন্য সাজাব। থাকবে explore, plan, code; permission mode; AI-র লেখা code review; আর CLAUDE.md, rules, hooks ও subagent।

*In English: HaatBot now picks workflows or agents by the task, runs a bounded refund agent on the right path, and stops for a staff member before any bKash refund; post #08 starts Course 3 by setting up the HaatBot repo for Claude Code.*

## References

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), Anthropic Engineering
- [Tool runner](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner), Claude Docs
- [Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls), Claude Docs
- [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview), Claude Code Docs
- [Agent SDK: Permissions](https://code.claude.com/docs/en/agent-sdk/permissions), Claude Code Docs
- [Agent SDK: User input and approvals](https://code.claude.com/docs/en/agent-sdk/user-input), Claude Code Docs
- [Agent SDK reference: Python](https://code.claude.com/docs/en/agent-sdk/python), Claude Code Docs
- [Claude Managed Agents overview](https://platform.claude.com/docs/en/managed-agents/overview), Claude Docs
- [Managed Agents: Tools](https://platform.claude.com/docs/en/managed-agents/tools), Claude Docs
- [Managed Agents: Permission policies](https://platform.claude.com/docs/en/managed-agents/permission-policies), Claude Docs
- [Managed Agents: Events and streaming](https://platform.claude.com/docs/en/managed-agents/events-and-streaming), Claude Docs
- [Claude Certified Developer - Foundations Prep Course](https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations), Anthropic Academy
