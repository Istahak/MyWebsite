---
title: "Claude Dev Foundations #04: The Tool-Use Loop"
excerpt: "How to define tools, run the tool-use loop, order the message blocks, keep thinking across tool turns, and handle parallel calls, in Bangla and English, with diagrams, HaatBot code and quick quizzes."
date: "2026-12-11"
category: "Guide"
tags: ["Claude Dev Foundations","Claude","CCDV-F","Tool Use","Bangla","Tools and MCP","Agents and Workflows"]
published: true
---
This is post #04 of **Claude Dev Foundations**, a series that follows Anthropic's Claude Certified Developer Foundations prep path. It continues Course 2, Production-Grade Prompting, Agents & Tool Use. **Claude never runs a tool itself: it asks, your code runs the tool, and you send the result back, in a loop, until Claude has what it needs.** Post #03 gave HaatBot its briefing; this post gives it hands.

এটা **Claude Dev Foundations** series-এর চতুর্থ post, Course 2 (Production-Grade Prompting, Agents & Tool Use)-এর দ্বিতীয় ধাপ। **Claude নিজে কোনো tool চালায় না: সে চায়, আপনার code tool চালায়, আর ফলাফল ফেরত পাঠায়। দরকার মেটা পর্যন্ত এই loop চলে।** আগের post [Production Prompts](/blog/claude-dev-foundations-03-production-prompts)-এ HaatBot পরিচয় আর নিয়ম পেয়েছে। এবার সে হাত পাবে।

System prompt, structured outputs আর extended thinking আগের post-এ আছে। এখানে সেগুলো আবার বোঝাব না, দরকার হলে link দেব।

<div class="roadmap">
<a href="#1-tool-schema--tool-এর-পরিচয়পত্র"><b>01</b>Tool Schema<small>Tool-এর পরিচয়পত্র</small></a>
<a href="#2-the-loop--ঘুরে-ঘুরে-কাজ"><b>02</b>The Loop<small>ঘুরে ঘুরে কাজ</small></a>
<a href="#3-message-blocks--block-সাজানোর-নিয়ম"><b>03</b>Message Blocks<small>Block সাজানোর নিয়ম</small></a>
<a href="#4-thinking-between-tools--tool-এর-ফাঁকে-ভাবা"><b>04</b>Thinking Between Tools<small>Tool-এর ফাঁকে ভাবা</small></a>
<a href="#5-parallel-calls--একসাথে-অনেক-tool"><b>05</b>Parallel Calls<small>একসাথে অনেক tool</small></a>
</div>

<figure class="diagram">
<svg viewBox="0 0 560 215" role="img" aria-label="The five chapters as one loop: tool definitions and the customer message go to Claude; Claude sends tool_use to your code, which runs the tool and sends tool_result back; when Claude has enough, it writes the final reply">
<defs><marker id="cdf04-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node down" x="10" y="20" width="185" height="40" rx="8"/><text x="102" y="40">1 tool definitions</text>
<rect class="node skip" x="10" y="90" width="185" height="40" rx="8"/><text x="102" y="110">customer message</text>
<rect class="node" x="230" y="80" width="110" height="60" rx="10"/><text x="285" y="110">Claude</text>
<rect class="node down" x="380" y="20" width="170" height="50" rx="10"/><text x="465" y="45">2 your code</text>
<rect class="node up" x="380" y="150" width="170" height="45" rx="10"/><text x="465" y="172">final reply</text>
<path class="arrow" d="M195 40 L228 90" marker-end="url(#cdf04-arrow)"/>
<path class="arrow" d="M195 110 L228 110" marker-end="url(#cdf04-arrow)"/>
<path class="arrow" d="M340 88 L378 40" marker-end="url(#cdf04-arrow)"/>
<path class="arrow" d="M392 70 L342 104" marker-end="url(#cdf04-arrow)"/>
<path class="arrow" d="M340 128 L378 165" marker-end="url(#cdf04-arrow)"/>
<text class="note" x="318" y="55">tool_use</text>
<text class="note" x="455" y="102">3 tool_result</text>
<text class="note" x="465" y="10">5 one call or many</text>
<text class="note" x="285" y="162">4 thinking kept</text>
</svg>
<figcaption>Claude asks for a tool, your code runs it and sends the result back, and the loop repeats until Claude can reply. Claude tool চায়, আপনার code সেটা চালিয়ে ফলাফল ফেরত পাঠায়, আর উত্তর দেওয়ার মতো তথ্য না পাওয়া পর্যন্ত loop ঘোরে।</figcaption>
</figure>

> [!NOTE]
> **কীভাবে পড়বেন:** প্রতিটা chapter বাংলায় বোঝানো। প্রতিটা অংশের শেষে এক লাইনের *In English* সারাংশ আছে। Chapter-এর শেষে ছোট quiz আর পরীক্ষার মতো প্রশ্ন আছে, উত্তর দেখতে click করুন।

> [!IMPORTANT]
> **HaatBot এই post-এ প্রথমবার Haat-এর আসল data দেখবে।** আগের post পর্যন্ত সে শুধু নিয়ম জানত, কোনো order-এর অবস্থা জানত না। এবার সে দুটো tool পাবে: **`get_order_status`** (order কোথায়) আর **`create_return`** (ভাঙা বা ভুল জিনিসের return)।

## 1. Tool Schema · Tool-এর পরিচয়পত্র

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** tool আসলে কী আর কে সেটা চালায়, একটা tool definition-এর অংশগুলো কী, ভালো description কীভাবে লিখতে হয়, Claude tool চাইলে response দেখতে কেমন, আর `tool_choice` দিয়ে কী ঠিক করা যায় (আর নতুন model-এ কী করা যায় না)।
>
> **In short:** A tool is a function in your code that Claude may ask you to run. You describe it with a name, a detailed description and a JSON Schema for its inputs; Claude answers with a `tool_use` block and `stop_reason: "tool_use"`, and your code does the actual work.

### দেয়ালের phone list · Claude asks, your code acts

Nusrat Haat-এর office-এ বসে customer সামলায়। **গুদাম সে নিজের চোখে দেখতে পায় না।** তার দেয়ালে একটা list টাঙানো: "Order-এর অবস্থা জানতে গুদামের Karim-কে জিজ্ঞেস করো, order number বলো।" Customer জিজ্ঞেস করলে Nusrat একটা চিরকুট লেখে, "Karim ভাই, HB-1042 কোথায়?"। Office-এর ছেলে চিরকুট নিয়ে গুদামে যায়, উত্তর এনে দেয়। তারপর Nusrat customer-কে জানায়।

Claude-এর tool use ঠিক এভাবে চলে:

- **Tool definition** হলো দেয়ালের list: কোন কাজ আছে, কখন লাগে, কী তথ্য দিতে হয়।
- Claude tool চাইলে response-এ একটা **`tool_use` block** আসে, আর `stop_reason` হয় **`"tool_use"`**। এটা Nusrat-এর চিরকুট।
- **আপনার code** হলো office-এর ছেলে। সে আসল function চালায়, database-এ খোঁজে।
- ফলাফল ফেরত যায় একটা **`tool_result` block**-এ। সেটা কীভাবে পাঠাতে হয়, Chapter 2 আর 3-এ।

তুলনাটা এক জায়গায় থেমে যায়। Nusrat চাইলে নিজে গুদামে হেঁটে যেতে পারে। **Claude পারে না।** আপনি যে tool দেননি, সেটার কথা সে জানেই না, আর যা দিয়েছেন সেটাও **আপনার code না চালালে কিছুই ঘটে না।**

এই ধরনের tool-কে বলে **client tool:** এটা চলে আপনার application-এ। আরেক ধরনের tool আছে, **server tool**, যেমন `web_search` বা `code_execution`। সেগুলো Anthropic-এর server-এ চলে, আপনাকে চালাতে হয় না। HaatBot-এর দুটো tool-ই client tool, কারণ Haat-এর database শুধু Haat-এর কাছে আছে।

*In English: a client tool is a function in your app; Claude only asks for it with a `tool_use` block, and your code runs it, while server tools such as web search run on Anthropic's side.*

### একটা tool-এর চার অংশ · Name, description, schema, examples

দেয়ালের list-এর প্রতিটা লাইনের মতো, প্রতিটা tool-এর কয়েকটা নির্দিষ্ট অংশ আছে:

<figure class="diagram">
<svg viewBox="0 0 560 235" role="img" aria-label="The parts of a tool definition: name, description and input_schema are required; input_examples is optional; Claude reads all of them before choosing a tool">
<rect class="node down" x="20" y="16" width="200" height="38" rx="8"/><text x="120" y="35">name</text>
<rect class="node down" x="20" y="66" width="200" height="38" rx="8"/><text x="120" y="85">description</text>
<rect class="node down" x="20" y="116" width="200" height="38" rx="8"/><text x="120" y="135">input_schema</text>
<rect class="node skip" x="20" y="166" width="200" height="38" rx="8"/><text x="120" y="185">input_examples</text>
<path class="edge" d="M220 35 L236 35"/>
<path class="edge" d="M220 85 L236 85"/>
<path class="edge" d="M220 135 L236 135"/>
<path class="edge" d="M220 185 L236 185"/>
<text class="note start" x="242" y="35">the tool's ID, like get_order_status</text>
<text class="note start" x="242" y="85">what it does, when to use it</text>
<text class="note start" x="242" y="135">the inputs, as JSON Schema</text>
<text class="note start" x="242" y="185">optional sample inputs</text>
<text class="note" x="280" y="224">Claude reads all of it before it picks a tool</text>
</svg>
<figcaption>A tool needs a name, a description and an input schema; examples are optional. একটা tool-এর লাগে name, description আর input schema; উদাহরণ ঐচ্ছিক।</figcaption>
</figure>

- **`name`:** Tool-এর নাম। শুধু ইংরেজি অক্ষর, সংখ্যা, `_` আর `-` চলে, সর্বোচ্চ 128 অক্ষর (regex `^[a-zA-Z0-9_-]{1,128}$`)। তাই `get_order_status` ঠিক আছে, কিন্তু space বা বাংলা অক্ষর দেওয়া নাম চলবে না।
- **`description`:** Tool কী করে আর কখন লাগে। পরের অংশে বিস্তারিত।
- **`input_schema`:** Tool কী input নেবে, একটা JSON Schema object হিসেবে: `properties`, প্রতিটার `type` আর `description`, আর `required`। নির্দিষ্ট কয়েকটা মানের জন্য `enum` দিন।
- **`input_examples`** (ঐচ্ছিক): ঠিক input-এর নমুনা। প্রতিটা উদাহরণ schema মেনে হতে হবে, আর এতে input token বাড়ে (সাধারণ উদাহরণে প্রায় 100, nested হলে প্রায় 200)।

আরও কয়েকটা ঐচ্ছিক field আছে। সবচেয়ে কাজের **`strict: true`:** এতে Claude-এর পাঠানো input **সবসময় schema মেনে** আসে। এর জন্য schema-র প্রতিটা object-এ `"additionalProperties": false` দিতে হয়। এটা post #03-এর structured outputs-এর tool সংস্করণ।

*In English: a tool definition has a `name` (letters, digits, `_` and `-`, up to 128 characters), a `description`, an `input_schema` in JSON Schema and optional `input_examples`; `strict: true` guarantees schema-valid inputs.*

### ভালো description · The description decides when Claude calls

Docs বলে, description হলো tool ঠিকমতো কাজ করার **"by far the most important factor"** (Claude Docs, Define tools)। Claude শুধু description পড়েই ঠিক করে কখন tool চাইবে। তাই এটা post #03-এর briefing-এর মতোই লিখুন। **অন্তত ৩ থেকে ৪ বাক্য,** আর এই চারটা কথা যেন থাকে:

1. **Tool কী করে।**
2. **কখন ব্যবহার করবে, আর কখন করবে না।**
3. **প্রতিটা parameter-এর মানে।**
4. **সীমাবদ্ধতা:** tool কী ফেরত দেয় না।

<div class="versus">
<div><b>WEAK · দুর্বল</b>

- name: `lookup`
- "Looks up stuff."

Claude বোঝে না কী খোঁজে, কখন লাগে, বা refund-এর প্রশ্নে এটা কাজের কি না।

</div>
<div><b>STRONG · শক্ত</b>

- name: `get_order_status`
- "Look up the current status of one Haat order by its order number. Use it whenever a customer asks where an order is or when it will arrive. ... It does not return payment or refund details."

কী করে, কখন লাগে, কী দেয় না, সব স্পষ্ট।

</div>
</div>

আরও দুটো পরামর্শ docs থেকে:

- **কাছাকাছি কাজ এক tool-এ রাখুন।** `get_order_rider`, `get_order_eta`, `get_order_items` আলাদা না করে একটা `get_order_status`, যেটা সব ফেরত দেয়। Tool কম হলে Claude-এর **বাছাইয়ে গোলমাল কমে।**
- **অনেক service-এর tool একসাথে থাকলে নামের আগে service-এর নাম দিন,** যেমন `github_list_prs`, `slack_send_message`। HaatBot-এর tool এখন মাত্র দুটো, তাই এখনই দরকার নেই।

*In English: the description is the most important part; write at least three to four sentences covering what the tool does, when to use it and when not, what each parameter means, and what it does not return; consolidate related tools and namespace names when services mix.*

### HaatBot-এর প্রথম tool · get_order_status and create_return

এবার HaatBot-এর দুটো tool লিখি। দুটোতেই `strict: true`, তাই schema-তে `additionalProperties: false`:

```python
# haatbot/tools.py
GET_ORDER_STATUS = {
    "name": "get_order_status",
    "description": (
        "Look up the current status of one Haat order by its order number. "
        "Use it whenever a customer asks where an order is, when it will arrive, "
        "or whether it was delivered. "
        "Returns the status (placed, packed, out_for_delivery, delivered or cancelled), "
        "the rider's name and the expected delivery time. "
        "It does not return payment or refund details."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "order_id": {
                "type": "string",
                "description": "The Haat order number, for example HB-1042.",
            },
        },
        "required": ["order_id"],
        "additionalProperties": False,
    },
    "strict": True,
}

CREATE_RETURN = {
    "name": "create_return",
    "description": (
        "Open a return request for one item of a delivered Haat order. "
        "Use it only after the customer has given the order number and said "
        "which item is damaged, wrong or missing. "
        "It creates a return ticket; the refund reaches the customer's bKash or Nagad "
        "account in 3 to 5 working days. "
        "Do not use it to check an order's status, or for items the customer "
        "simply no longer wants, because Haat does not accept those returns."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "order_id": {"type": "string", "description": "The Haat order number, for example HB-1042."},
            "item": {"type": "string", "description": "The item to return, as the customer named it."},
            "reason": {
                "type": "string",
                "enum": ["damaged", "wrong_item", "missing"],
                "description": "Why the item is being returned.",
            },
        },
        "required": ["order_id", "item", "reason"],
        "additionalProperties": False,
    },
    "strict": True,
}

TOOLS = [GET_ORDER_STATUS, CREATE_RETURN]
```

এবার একটা customer-এর প্রশ্ন পাঠাই, আর দেখি Claude কী ফেরত দেয়। পড়ার সুবিধার জন্য system prompt ছোট রাখলাম, আসল app-এ post #03-এর পুরো `SYSTEM` বসবে:

```python
# haatbot/ask_with_tools.py
import anthropic
from tools import TOOLS

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    system="তুমি Haat-এর support assistant। Order-এর খবর জানতে get_order_status tool ব্যবহার করো।",
    tools=TOOLS,
    messages=[{"role": "user", "content": "Bhai HB-1042 order ta kothay? 2 din hoye gelo"}],
)

for block in response.content:
    if block.type == "text":
        print("[text]", block.text)
    elif block.type == "tool_use":
        print("[tool_use]", block.id, block.name, block.input)

print("stop_reason:", response.stop_reason)
```

Output এমন কিছু আসবে (`id` প্রতিবার আলাদা, আর আগে একটা ছোট `text` block-ও আসতে পারে):

```text
[tool_use] toolu_01A09q90qw90lq917835lq9 get_order_status {'order_id': 'HB-1042'}
stop_reason: tool_use
```

- **`tools=TOOLS`:** Tool-এর list request-এর আলাদা field-এ যায়।
- **`tool_use` block-এ তিনটা জিনিস:** `id` (এই চিরকুটের নম্বর), `name` (কোন tool), `input` (schema মেনে তৈরি input)।
- **`stop_reason: "tool_use"`** মানে Claude থেমে আছে, **আপনার উত্তরের অপেক্ষায়।** HaatBot এখনো customer-কে কিছু বলেনি। Tool চালিয়ে ফলাফল পাঠানো Chapter 2-এর কাজ।

একটা খরচের কথা: tool দিলে API নিজে থেকে একটা **tool-use system prompt** যোগ করে। Sonnet 5.5-এ `tool_choice` `auto` বা `none` হলে সেটা **286 input token।** এর সাথে আপনার tool definition-গুলোও input token হিসেবে গোনা হয়, **প্রতিটা call-এ।**

*In English: pass the list in `tools`; Claude replies with a `tool_use` block (`id`, `name`, `input`) and `stop_reason: "tool_use"`, then waits; the tool-use system prompt (286 tokens on Sonnet 5.5) and your definitions are billed as input on every call.*

### tool_choice · Who decides whether a tool is used

`tool_choice` ঠিক করে Claude tool ব্যবহার করবে কি না:

| `tool_choice` | মানে |
|---|---|
| `{"type": "auto"}` | Claude নিজে ঠিক করে। Tool দিলে এটাই default। |
| `{"type": "any"}` | কোনো একটা tool ব্যবহার করতেই হবে। |
| `{"type": "tool", "name": "get_order_status"}` | এই নির্দিষ্ট tool-টাই ব্যবহার করতে হবে। |
| `{"type": "none"}` | কোনো tool না। Tool না দিলে এটাই default। |

**কিন্তু নতুন কয়েকটা model জোর করে tool চালানো মানে না।** Claude Sonnet 5.5, Opus 5.5, Fable 5.1, Fable 5.2 (আর Mythos 5.1, 5.2)-এ `any` বা `tool` পাঠালে **400 error** আসে। Docs-এর পরামর্শ:

- `auto` রাখুন, আর **prompt-এ বলে দিন** কখন tool লাগবে (আমাদের system prompt-এ যেমন বলেছি)।
- Input schema মেনে আসা নিশ্চিত করতে **`strict: true`** দিন।
- `auto` tool call-এর নিশ্চয়তা দেয় না, তাই **response-এ `tool_use` block আছে কি না দেখুন।**

আরও দুটো কথা: পুরনো ধাঁচের manual thinking (`thinking: {"type": "enabled"}`)-এর সাথে `any` বা `tool` চলে না। আর যেকোনো `tool_choice`-এ `disable_parallel_tool_use` দেওয়া যায়, সেটা Chapter 5-এ।

*In English: `auto` is the default when tools are given and `none` when they are not; Sonnet 5.5 and Opus 5.5 reject `any` and `tool` with a 400, so use `auto`, say in the prompt when to call, add `strict: true`, and check that a call was made.*

> [!WARNING]
> **Exam trap:** "Claude `get_order_status` চালিয়ে database দেখে নেবে।" ভুল। Client tool **আপনার code চালায়,** Claude শুধু `tool_use` block দিয়ে চায়। আরেকটা ফাঁদ: Sonnet 5.5-এ `tool_choice: {"type": "tool", ...}` দিয়ে tool জোর করা। **এটা 400 দেয়।** ঠিক পথ `auto`, prompt-এ নির্দেশ, আর `strict: true`।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **ভুল tool, ভুল কাজ:** Description দুর্বল হলে Claude ভুল সময়ে tool চায়, বা দরকারের সময় চায় না। Customer ভুল তথ্য পায়।
- **খরচ:** প্রতিটা call-এ tool-use system prompt আর সব definition বিল হয়। অকারণে অনেক tool দিলে প্রতিটা প্রশ্ন দামি হয়।
- **পরীক্ষা:** Exam-এ প্রায়ই জিজ্ঞেস করে কে tool চালায়, `stop_reason` কী হয়, আর কোন model-এ `tool_choice` কী মানে না।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Claude tool চাইলে response-এ কোন block আসে, আর `stop_reason` কী হয়?</summary>

**`tool_use` block,** যাতে থাকে `id`, `name` আর `input`। `stop_reason` হয় **`"tool_use"`**, মানে Claude আপনার ফলাফলের অপেক্ষায় থেমে আছে।

</details>

<details class="quiz">
<summary>২. Client tool আর server tool-এর পার্থক্য কী?</summary>

**Client tool আপনার application-এ চলে,** আপনার code চালায় আর `tool_result` ফেরত পাঠায়। **Server tool** (যেমন `web_search`, `code_execution`) **Anthropic-এর server-এ চলে,** আপনাকে চালাতে হয় না।

</details>

<details class="quiz">
<summary>৩. Tool দিলে `tool_choice`-এর default কী?</summary>

**`{"type": "auto"}`:** Claude নিজে ঠিক করে tool লাগবে কি না। Tool না দিলে default `none`।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. HaatBot has one tool named `lookup` with the description "Looks up stuff." Claude calls it for refund questions, and sometimes ignores it when a customer asks where an order is. Why does this happen, and how would you fix the tool definition?</summary>

**কারণ:** Claude শুধু description পড়ে ঠিক করে কখন tool চাইবে। **"Looks up stuff." কিছুই বলে না:** কী খোঁজে, কখন লাগে, কখন লাগে না, কী ফেরত দেয়। তাই Claude আন্দাজ করছে।

**সমাধান:**

1. **নাম স্পষ্ট করুন:** `get_order_status`।
2. **অন্তত ৩ থেকে ৪ বাক্যের description লিখুন:** কী করে (order number দিয়ে order-এর অবস্থা খোঁজে), কখন ব্যবহার করবে (order কোথায়, কবে আসবে), প্রতিটা parameter-এর মানে, আর সীমাবদ্ধতা (payment বা refund-এর তথ্য দেয় না)।
3. Refund-এর জন্য আলাদা tool (`create_return`) দিন, যার description বলে কখন সেটা লাগে।

</details>

<details class="quiz">
<summary>Scenario ২. The team split order lookups into six tools: `get_order_status`, `get_order_rider`, `get_order_eta`, `get_order_items`, `get_order_address` and `get_order_payment`. Claude often picks the wrong one, or calls three of them for one question. What is the problem, and what does the tool-definition guidance suggest?</summary>

**সমস্যা:** কাছাকাছি কাজের অনেকগুলো tool। **Description-গুলো প্রায় একই রকম,** তাই Claude-এর বাছাইয়ে গোলমাল হয়। প্রতিটা tool-এর definition প্রতিটা call-এ input token-ও খায়।

**সমাধান:** **কাছাকাছি কাজ এক tool-এ রাখুন।** একটা `get_order_status`, যেটা অবস্থা, rider, সময় আর জিনিসের list একসাথে ফেরত দেয়। Tool কম হলে বাছাই সহজ হয়। যেটা সত্যিই আলাদা কাজ (যেমন return খোলা), শুধু সেটা আলাদা tool থাকে।

</details>

#### MCQ

**MCQ ১.** In a tool definition, which field describes the tool's inputs as JSON Schema?

- **A.** `parameters`
- **B.** `input_schema`
- **C.** `arguments`
- **D.** `tool_input`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Claude API-তে input-এর JSON Schema যায় **`input_schema`** field-এ। A অন্য কিছু API-র নাম, Claude-এর না। C আর D Claude-এর tool definition-এ কোনো field না। Claude যে input পাঠায় সেটা `tool_use` block-এর `input`-এ আসে, definition-এ না।

</details>

**MCQ ২.** Which of these is a valid tool name?

- **A.** `get order status`
- **B.** `অর্ডার_খোঁজা`
- **C.** `get_order_status`
- **D.** `get.order.status`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** নাম হতে হবে `^[a-zA-Z0-9_-]{1,128}$` মেনে: ইংরেজি অক্ষর, সংখ্যা, `_` আর `-`। A-তে space আছে। B-তে বাংলা অক্ষর, যেটা এই regex-এ নেই। D-তে `.` আছে, সেটাও চলে না।

</details>

**MCQ ৩.** According to the tool-definition guidance, which of these does NOT belong in a tool description?

- **A.** What the tool does
- **B.** When it should be used, and when it should not
- **C.** The full source code of the function behind the tool
- **D.** What the tool does not return

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Claude-এর জানা দরকার tool **কী করে আর কখন লাগে,** ভেতরে কীভাবে কাজ করে তা না। Source code দিলে শুধু token নষ্ট হয়। A, B আর D তিনটাই docs-এর তালিকায় আছে: কী করে, কখন লাগে বা লাগে না, আর সীমাবদ্ধতা।

</details>

**MCQ ৪.** HaatBot runs on `claude-sonnet-5-5` and sends `tool_choice: {"type": "tool", "name": "get_order_status"}`. The API returns a 400 error. What is the recommended fix?

- **A.** Switch to `{"type": "any"}`
- **B.** Use `{"type": "auto"}`, say in the prompt when to call the tool, and set `strict: true` on the tool
- **C.** Remove `input_schema` from the tool
- **D.** Send the tool definitions inside the user message instead

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Sonnet 5.5 জোর করে tool চালানো (`any` বা `tool`) মানে না। তাই `auto`, prompt-এ নির্দেশ, আর schema-র নিশ্চয়তার জন্য `strict: true`, সাথে response-এ `tool_use` আছে কি না দেখা। A-ও জোর করা, তাই একই 400। C-তে tool-এর definition অসম্পূর্ণ হয়, schema লাগবেই। D-তে tool আর tool থাকে না, শুধু লেখা হয়ে যায়।

</details>

**MCQ ৫.** HaatBot uses Sonnet 5.5 with `tool_choice` `auto`. The tool-use system prompt adds 286 input tokens, and HaatBot's two tool definitions add 414 more. How many extra input tokens do 20,000 calls a day use for tools alone?

- **A.** 5,720,000
- **B.** 8,280,000
- **C.** 14,000,000
- **D.** 700

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** প্রতি call-এ 286 + 414 = **700 token,** আর 700 × 20,000 = **14,000,000।** A শুধু system prompt-এর হিসাব (286 × 20,000), definition বাদ পড়েছে। B শুধু definition-এর হিসাব (414 × 20,000)। D এক call-এর হিসাব, দিনের না।

</details>

**MCQ ৬.** HaatBot defines `get_order_status` as a client tool. Who actually looks up the order?

- **A.** Anthropic's servers, using HaatBot's database
- **B.** Claude, inside the model
- **C.** HaatBot's own application code
- **D.** The customer's phone

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Client tool চলে **আপনার application-এ।** Claude শুধু `tool_use` block দিয়ে চায়, আপনার code database খুঁজে `tool_result` পাঠায়। A ভুল, Anthropic-এর server চালায় শুধু server tool (যেমন `web_search`), আর Haat-এর database তার কাছে নেই। B ভুল, model নিজে কোনো code চালায় না। D-এর এখানে কোনো ভূমিকা নেই।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - Tool চায় **Claude,** চালায় **আপনার code।** Response-এ `tool_use` block, `stop_reason: "tool_use"`।
> - Definition-এর তিন জরুরি অংশ: **`name`, `description`, `input_schema`।** `strict: true` দিলে input schema মেনে আসে।
> - **Description সবচেয়ে জরুরি:** অন্তত ৩ থেকে ৪ বাক্য, কী করে, কখন লাগে, কী দেয় না।
> - Tool দিলে default **`auto`।** Sonnet 5.5 আর Opus 5.5-এ **`any` আর `tool` 400 দেয়।**
> - Tool-use system prompt আর সব definition **প্রতিটা call-এ বিল হয়।**

## 2. The Loop · ঘুরে ঘুরে কাজ

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** tool-use loop-এর প্রতিটা ধাপ, প্রতিটা `stop_reason`-এ কী করতে হয়, কেন প্রতিবার পুরো কথোপকথন আবার পাঠাতে হয়, loop-এ সীমা কেন লাগে, আর SDK-এর tool runner কী করে দেয়।
>
> **In short:** Call Claude; while `stop_reason` is `"tool_use"`, append Claude's turn, run every requested tool, send the results back and call again. Any other stop reason ends the loop, and each needs its own handling. Cap the number of rounds.

### রিকশাওয়ালার পথ খোঁজা · Ask, act, repeat

Rahim মামা রিকশা চালান, কিন্তু **Dhanmondi-র এই গলিটা তিনি চেনেন না।** প্রতিটা মোড়ে তিনি থামেন, চায়ের দোকানে জিজ্ঞেস করেন, "ভাই, ১২ নম্বর বাড়ি কোন দিকে?" উত্তর শুনে আবার চালান। ঠিকানায় পৌঁছালে আর জিজ্ঞেস করেন না, ভাড়া নিয়ে থামেন।

Tool-use loop ঠিক এরকম:

1. আপনার code Claude-কে call করে: system prompt, `tools` আর কথোপকথন দিয়ে।
2. `stop_reason` যদি **`"tool_use"`** হয়, Claude একটা মোড়ে থেমেছে। তার পুরো response (`response.content`) কথোপকথনে যোগ করুন।
3. প্রতিটা `tool_use` block-এর tool চালান, ফলাফল `tool_result` হিসেবে যোগ করুন।
4. আবার call করুন। **`stop_reason` যতক্ষণ `"tool_use"`, ততক্ষণ এই loop চলে।**
5. অন্য কোনো `stop_reason` এলে loop শেষ। সাধারণত সেটা **`"end_turn"`:** Claude উত্তর লিখে ফেলেছে।

<figure class="diagram">
<svg viewBox="0 0 560 240" role="img" aria-label="The tool-use loop: call Claude, check stop_reason; on tool_use run each tool, append the results and call again; on end_turn send the reply to the customer">
<defs><marker id="cdf04-arrow2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node down" x="10" y="20" width="150" height="44" rx="8"/><text x="85" y="42">call Claude</text>
<rect class="node" x="195" y="20" width="170" height="44" rx="8"/><text x="280" y="42">stop_reason?</text>
<rect class="node up" x="430" y="20" width="120" height="44" rx="8"/><text x="490" y="42">reply</text>
<rect class="node down" x="195" y="120" width="170" height="44" rx="8"/><text x="280" y="142">run each tool</text>
<rect class="node skip" x="10" y="120" width="150" height="44" rx="8"/><text x="85" y="142">add results</text>
<path class="arrow" d="M160 42 L193 42" marker-end="url(#cdf04-arrow2)"/>
<path class="arrow" d="M365 42 L428 42" marker-end="url(#cdf04-arrow2)"/>
<path class="arrow" d="M280 64 L280 118" marker-end="url(#cdf04-arrow2)"/>
<path class="arrow" d="M195 142 L162 142" marker-end="url(#cdf04-arrow2)"/>
<path class="arrow" d="M85 120 L85 66" marker-end="url(#cdf04-arrow2)"/>
<text class="note" x="397" y="10">end_turn</text>
<text class="note start" x="290" y="92">tool_use</text>
<text class="note" x="280" y="198">other stop reasons: stop and check</text>
<text class="note" x="280" y="224">cap the rounds, for example 10</text>
</svg>
<figcaption>While stop_reason is tool_use, run the tools and call again; end_turn means the reply is ready. stop_reason যতক্ষণ tool_use, tool চালিয়ে আবার call; end_turn মানে উত্তর তৈরি।</figcaption>
</figure>

তুলনাটা এক জায়গায় থেমে যায়। Rahim মামা আগের মোড়গুলো মনে রাখেন। **Claude রাখে না।** API আগের call মনে রাখে না (post #03), তাই প্রতিটা call-এ **শুরু থেকে পুরো কথোপকথন** পাঠাতে হয়: customer-এর প্রশ্ন, Claude-এর প্রতিটা `tool_use`, আর প্রতিটা `tool_result`। Loop যত ঘোরে, input তত বড় হয়।

*In English: call Claude; while `stop_reason` is `"tool_use"`, append its turn, run the tools, add the results and call again with the whole history, because the API remembers nothing between calls.*

### প্রতিটা stop_reason-এ কী করবেন · Handle every way the loop can end

`end_turn` ছাড়াও loop অন্য কারণে থামতে পারে। প্রতিটার আলাদা ব্যবস্থা লাগে:

| `stop_reason` | মানে | কী করবেন |
|---|---|---|
| `tool_use` | Claude tool চাইছে | Tool চালান, ফলাফল পাঠিয়ে আবার call |
| `end_turn` | উত্তর শেষ | উত্তরটা customer-কে দিন |
| `max_tokens` | `max_tokens`-এর সীমায় কাটা পড়েছে | `max_tokens` বাড়িয়ে আবার চেষ্টা। **কাটা `tool_use` চালাবেন না** |
| `refusal` | Claude নিরাপত্তার কারণে থেমেছে | এই turn-এর কোনো tool চালাবেন না। `stop_details` দেখুন |
| `pause_turn` | Server tool-এর loop সীমায় পৌঁছেছে | Response-টা assistant message হিসেবে ফেরত পাঠিয়ে চালিয়ে যান |

HaatBot-এর tool দুটোই client tool, তাই `pause_turn` তার হবে না। ওটা আসে `web_search`-এর মতো server tool থেকে।

`max_tokens`-এ কাটা পড়া `tool_use` বিপজ্জনক: **input অর্ধেক কিন্তু দেখতে ঠিকঠাক লাগতে পারে।** তাই কাটা turn-এর tool কখনো চালাবেন না।

*In English: `end_turn` means use the reply; `max_tokens` means retry with a higher limit and never run a cut-off tool call; `refusal` means run none of that turn's tools; `pause_turn` comes only from server tools.*

### HaatBot-এর loop · The loop in code

Chapter 1-এর `tools.py` থেকে tool-এর list নিই। Haat-এর আসল database-এর বদলে শেখার জন্য একটা ছোট `dict`:

```python
# haatbot/loop.py
import json
import anthropic
from tools import TOOLS

client = anthropic.Anthropic()

SYSTEM = "তুমি Haat-এর support assistant। Order-এর খবর জানতে get_order_status tool ব্যবহার করো।"
MAX_ROUNDS = 10

# Haat-এর database-এর জায়গায় শেখার জন্য একটা ছোট dict
ORDERS = {
    "HB-1042": {"status": "out_for_delivery", "rider": "Karim", "eta": "আজ সন্ধ্যা ৭টা"},
    "HB-1043": {"status": "delivered", "rider": "Rahim", "eta": None},
}


def get_order_status(order_id):
    return json.dumps(ORDERS[order_id], ensure_ascii=False)


def create_return(order_id, item, reason):
    return json.dumps({"ticket": "RT-" + order_id[3:], "item": item, "reason": reason})


RUNNERS = {"get_order_status": get_order_status, "create_return": create_return}


def run_tool(block):
    output = RUNNERS[block.name](**block.input)
    return {"type": "tool_result", "tool_use_id": block.id, "content": output}


def reply_text(response):
    if response.stop_reason == "max_tokens":
        raise RuntimeError("Reply was cut off: raise max_tokens and try again")
    if response.stop_reason == "refusal":
        return "দুঃখিত, এই প্রশ্নে সাহায্য করতে পারছি না। আমাদের একজন সহকারী শিগগির যোগাযোগ করবেন।"
    return "".join(block.text for block in response.content if block.type == "text")


def ask(question):
    messages = [{"role": "user", "content": question}]
    for _ in range(MAX_ROUNDS):
        response = client.messages.create(
            model="claude-sonnet-5-5",
            max_tokens=16000,
            system=SYSTEM,
            tools=TOOLS,
            messages=messages,
        )
        messages.append({"role": "assistant", "content": response.content})
        if response.stop_reason != "tool_use":
            return reply_text(response)
        results = [run_tool(block) for block in response.content if block.type == "tool_use"]
        messages.append({"role": "user", "content": results})
    raise RuntimeError(f"HaatBot used all {MAX_ROUNDS} tool rounds without a reply")


print(ask("Bhai HB-1042 order ta kothay? 2 din hoye gelo"))
```

- **`messages.append(... response.content)`:** Claude-এর পুরো turn, যেমন এসেছে তেমন। কেন হুবহু, সেটা Chapter 3 আর 4-এ।
- **`if response.stop_reason != "tool_use"`:** এখানেই loop থামে। `reply_text` বাকি stop reason সামলায়।
- **`MAX_ROUNDS = 10`:** Claude বারবার tool চাইতে থাকলে loop অনন্তকাল চলবে না। খরচও সীমায় থাকে।
- **`max_tokens=16000`:** Sonnet 5.5-এ thinking নিজে থেকেই চালু থাকে, আর thinking-ও `max_tokens`-এর ভেতরে গোনা হয় (post #03)। তাই সীমা উদার রাখলাম।

এই উদাহরণে দুটো call হয়: প্রথমটা `tool_use` দেয়, দ্বিতীয়টা `tool_result` দেখে `end_turn` দিয়ে উত্তর লেখে, যেমন "আপনার order HB-1042 এখন পথে আছে, rider Karim, আজ সন্ধ্যা ৭টার মধ্যে পৌঁছাবে।"

*In English: HaatBot's loop appends each turn, runs the tools, stops on any stop reason other than `tool_use`, handles `max_tokens` and `refusal`, and caps the rounds.*

### SDK-এর tool runner · Let the SDK run the loop

এই loop প্রায় সব app-এ একই রকম। তাই Python SDK-এ একটা **tool runner** আছে (এখনো **beta**)। আপনি function লেখেন, runner নিজে loop চালায়: tool call দেখে function চালায়, ফলাফল পাঠায়, আর Claude tool চাওয়া বন্ধ করলে থামে।

```python
# haatbot/runner.py
import anthropic
from anthropic import beta_tool

client = anthropic.Anthropic()


@beta_tool
def get_order_status(order_id: str) -> str:
    """Look up the current status of one Haat order by its order number.

    Args:
        order_id: The Haat order number, for example HB-1042.
    """
    return '{"status": "out_for_delivery", "rider": "Karim"}'


runner = client.beta.messages.tool_runner(
    model="claude-sonnet-5-5",
    max_tokens=16000,
    tools=[get_order_status],
    messages=[{"role": "user", "content": "HB-1042 kothay?"}],
    max_iterations=10,
)

final = runner.until_done()
print("".join(block.text for block in final.content if block.type == "text"))
```

- **`@beta_tool`** function-এর type hint আর docstring থেকে schema বানিয়ে নেয়। তাই docstring-ই এখন description: Chapter 1-এর নিয়মে লিখুন।
- **`max_iterations`** আমাদের `MAX_ROUNDS`-এর কাজ করে।
- Function exception ছুড়লে runner সেটা **error ফলাফল** হিসেবে Claude-কে পাঠায় (Chapter 3)।

Production-এ runner সুবিধাজনক। কিন্তু **পরীক্ষা আর debugging-এর জন্য হাতে লেখা loop বোঝা জরুরি,** কারণ runner ঠিক এই কাজগুলোই আড়ালে করে।

*In English: the Python SDK's beta tool runner (`@beta_tool`, `client.beta.messages.tool_runner`) runs the same loop for you, with `max_iterations` as the cap; know the manual loop anyway, because the runner does exactly that work.*

> [!WARNING]
> **Exam trap:** "`end_turn` না আসা পর্যন্ত loop চালাও", কোনো সীমা বা অন্য stop reason না দেখে। `max_tokens` বা `refusal` এলে এমন loop **কাটা tool call চালায়, বা একই জিনিস বারবার পাঠায়।** ঠিক নিয়ম: **`tool_use` হলে loop চলে, অন্য যেকোনো stop reason-এ থেমে সেটা সামলান,** আর round-এর সীমা রাখুন। আরেকটা ফাঁদ: শুধু শেষ `tool_result` পাঠানো, আগের কথোপকথন বাদ দিয়ে। **API কিছু মনে রাখে না,** প্রতিবার পুরো history লাগে।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **আটকে যাওয়া bot:** সীমা ছাড়া loop একটা খারাপ দিনে হাজারবার ঘুরতে পারে। Customer উত্তর পায় না, বিল বাড়তে থাকে।
- **ভুল কাজ:** কাটা `tool_use` চালালে অর্ধেক input দিয়ে return তৈরি হতে পারে। Refund-এর মতো কাজে এটা টাকার ক্ষতি।
- **খরচের হিসাব:** প্রতিটা round-এ পুরো history আবার input হিসেবে যায়। Round যত বেশি, প্রশ্ন তত দামি।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Tool-use loop কোন শর্তে চলতে থাকে?</summary>

**`stop_reason` যতক্ষণ `"tool_use"`।** অন্য যেকোনো stop reason এলে loop থামে, আর সেই কারণ অনুযায়ী সামলাতে হয়।

</details>

<details class="quiz">
<summary>২. প্রতিটা call-এ পুরো কথোপকথন কেন পাঠাতে হয়?</summary>

**API আগের call মনে রাখে না।** Claude আগের `tool_use` আর `tool_result` না দেখলে জানবে না কী খুঁজেছে আর কী পেয়েছে।

</details>

<details class="quiz">
<summary>৩. `max_tokens`-এ কাটা পড়া response-এ `tool_use` block থাকলে কী করবেন?</summary>

**Tool চালাবেন না।** Input অর্ধেক হতে পারে, যদিও দেখতে ঠিক লাগে। `max_tokens` বাড়িয়ে আবার call করুন।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. HaatBot's loop is `while response.stop_reason != "end_turn": run the tools and call again`. During the Eid rush, one chat hit `max_tokens` in the middle of a `create_return` call, and the loop kept calling the API until the team noticed the bill. Why did this happen, and how would you fix the loop?</summary>

**কারণ:** Loop শুধু `end_turn` খুঁজছে। **`max_tokens` এলে loop থামে না,** আবার একই রকম call করে, আর প্রতিবার একই জায়গায় কাটা পড়তে পারে। কাটা `create_return` চালালে অর্ধেক input দিয়ে return খোলার ঝুঁকিও আছে।

**সমাধান:**

1. **Loop চলবে শুধু `stop_reason == "tool_use"` হলে।** অন্য সব stop reason-এ থেমে আলাদা করে সামলান।
2. `max_tokens` এলে **কাটা tool চালাবেন না,** `max_tokens` বাড়িয়ে একবার আবার চেষ্টা করুন, নইলে মানুষের কাছে পাঠান।
3. **Round-এর সীমা দিন,** যেমন ১০।

</details>

<details class="quiz">
<summary>Scenario ২. To save tokens, a developer sends Claude only the latest `tool_result` in each call, without the customer's question or the earlier turns. Claude now replies "What would you like to know?" instead of answering. What went wrong, and what is the fix?</summary>

**কী ভুল:** **API কিছু মনে রাখে না।** শুধু `tool_result` পেলে Claude জানে না customer কী জিজ্ঞেস করেছিল বা সে কোন tool চেয়েছিল। তাছাড়া `tool_result`-এর আগে মিলিয়ে দেখার মতো `tool_use`-ও নেই।

**সমাধান:** প্রতিটা call-এ **পুরো কথোপকথন** পাঠান: customer-এর প্রশ্ন, Claude-এর প্রতিটা turn (`response.content` হুবহু), আর প্রতিটা `tool_result`। Token বাঁচাতে history কাটবেন না। Prompt caching বা context ছোট রাখার কৌশল ব্যবহার করুন (context-এর কৌশল post 06-এ)।

</details>

#### MCQ

**MCQ ১.** In a manual tool-use loop, when should the loop call Claude again?

- **A.** While `stop_reason` is `"end_turn"`
- **B.** While `stop_reason` is `"tool_use"`
- **C.** While `stop_reason` is `"max_tokens"`
- **D.** Always exactly three times

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Claude tool চাইলে `stop_reason` হয় `"tool_use"`, তখনই tool চালিয়ে আবার call করতে হয়। A উল্টো: `end_turn` মানে উত্তর শেষ। C-তে উত্তর কাটা পড়েছে, আগে `max_tokens` বাড়াতে হবে। D-র কোনো ভিত্তি নেই, round সংখ্যা প্রশ্নের উপর নির্ভর করে।

</details>

**MCQ ২.** Which of these is NOT a step of the tool-use loop?

- **A.** Append Claude's response content as an assistant message
- **B.** Run each requested tool in your own code
- **C.** Send the results back as `tool_result` blocks
- **D.** Ask Anthropic's servers to run HaatBot's client tools

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** Client tool চলে **আপনার code-এ,** Anthropic-এর server-এ না। A, B আর C loop-এর আসল তিন ধাপ: Claude-এর turn যোগ করা, tool চালানো, ফলাফল ফেরত পাঠানো।

</details>

**MCQ ৩.** A response has `stop_reason: "max_tokens"` and ends with a `create_return` `tool_use` block whose input looks complete. What should HaatBot do?

- **A.** Run `create_return`, since the input looks fine
- **B.** Do not run the tool; retry with a higher `max_tokens`
- **C.** Treat it as `end_turn` and send the text to the customer
- **D.** Remove the `tool_use` block and continue the loop

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** `max_tokens`-এ কাটা `tool_use`-এর input **দেখতে ঠিক লাগলেও অসম্পূর্ণ হতে পারে।** তাই চালাবেন না, সীমা বাড়িয়ে আবার চেষ্টা করুন। A ঝুঁকি নেয়: অর্ধেক input দিয়ে return খোলা। C ভুল, উত্তর শেষ হয়নি। D কথোপকথনকে ভাঙা অবস্থায় রাখে।

</details>

**MCQ ৪.** HaatBot's first call uses 1,200 input tokens. Each tool round adds 250 tokens to the history. For one question, Claude calls a tool twice, one after another, and then replies. How many input tokens do all the calls use together?

- **A.** 1,200
- **B.** 1,700
- **C.** 3,150
- **D.** 4,350

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** দুটো tool round আর শেষ উত্তর মিলে **তিনটা call।** প্রতিটা call পুরো history পাঠায়: 1,200 + 1,450 + 1,700 = **4,350।** A শুধু প্রথম call। B শুধু শেষ call। C শুধু দ্বিতীয় আর শেষ call গোনে (1,450 + 1,700), প্রথম call বাদ পড়েছে।

</details>

**MCQ ৫.** What does the Python SDK's tool runner do?

- **A.** It runs HaatBot's tools on Anthropic's servers
- **B.** It runs the tool-use loop for you: calls your functions, sends the results back, and stops when Claude stops calling tools
- **C.** It forces Claude to call a tool on every turn
- **D.** It removes the need for tool descriptions

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Runner (beta) হাতে লেখা loop-এর কাজটাই করে, `max_iterations` দিয়ে সীমাও দেওয়া যায়। A ভুল, function চলে আপনার process-এ। C ভুল, runner `tool_choice` বদলায় না। D ভুল, `@beta_tool` docstring থেকেই description নেয়, তাই সেটা ভালো করে লিখতে হয়।

</details>

**MCQ ৬.** A response has `stop_reason: "refusal"` and contains a `tool_use` block. What should the loop do?

- **A.** Run the tool, then stop
- **B.** Run none of that turn's tools, and handle the refusal
- **C.** Call Claude again with the same messages until it agrees
- **D.** Change the system prompt to remove all safety rules

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Refusal একটা `tool_use`-কে মাঝপথে কেটে দিতে পারে, তাই **ওই turn-এর কোনো tool চালাবেন না।** `stop_details` দেখে কারণ বুঝুন, customer-কে নিরাপদ বার্তা দিন। A কাটা tool চালানোর ঝুঁকি নেয়। C একই কথা বারবার পাঠিয়ে বিল বাড়ায়। D নিরাপত্তা ভাঙার চেষ্টা, সমাধান না।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - Loop চলে **`stop_reason == "tool_use"`** হলে। অন্য যেকোনো কারণে থেমে সেটা সামলান।
> - প্রতিটা call-এ **পুরো কথোপকথন** পাঠান, কারণ API কিছু মনে রাখে না।
> - **`max_tokens` বা `refusal`-এর turn-এর tool কখনো চালাবেন না।**
> - **Round-এর সীমা** রাখুন, যেমন ১০।
> - SDK-এর **tool runner** (beta) এই loop নিজে চালায়, `max_iterations` দিয়ে সীমা দেয়।

## 3. Message Blocks · Block সাজানোর নিয়ম

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** `tool_use_id` দিয়ে উত্তর কীভাবে প্রশ্নের সাথে মেলে, assistant-এর turn কেন হুবহু ফেরত পাঠাতে হয়, user message-এ `tool_result` কোথায় বসে, কোন ভুল ক্রম 400 দেয়, আর tool ব্যর্থ হলে `is_error` দিয়ে কীভাবে জানাতে হয়।
>
> **In short:** Append Claude's turn unchanged, then answer it in the very next user message with one `tool_result` per `tool_use`, matched by `tool_use_id`, placed before any text. When a tool fails, still send a result, with `is_error: true` and a message that says what to do next.

### ব্যাংকের token · tool_use_id ties the answer to the call

ব্যাংকে ঢুকলে একটা token পান, ধরুন **৩৭।** Counter থেকে ডাক আসে, "৩৭ নম্বর"। আপনি গিয়ে কাজ সারেন। Token নম্বর না মিললে counter জানবে না কোন কাজটা কার।

Claude-এর প্রতিটা `tool_use` block-এর একটা `id` থাকে, যেমন `toolu_01A0...`। ফলাফল পাঠানোর সময় `tool_result`-এর **`tool_use_id`-এ ঠিক এই `id`** বসাতে হয়। এভাবেই Claude বোঝে কোন উত্তর কোন প্রশ্নের।

তুলনাটা এক জায়গায় থেমে যায়। ব্যাংকে কেউ চলে গেলে তার token ফাঁকা থাকে, সমস্যা নেই। **Claude-এর ক্ষেত্রে প্রতিটা `tool_use`-এর একটা `tool_result` লাগবেই,** tool ব্যর্থ হলেও। একটা বাদ পড়লে request ভাঙে।

*In English: every `tool_use` has an `id`, and its `tool_result` must carry the same value in `tool_use_id`; every `tool_use` needs a result, even when the tool fails.*

### ক্রমের নিয়ম · Where each block goes

Tool round-এর পর `messages` list দেখতে এমন হয়:

<figure class="diagram">
<svg viewBox="0 0 560 250" role="img" aria-label="The messages list after one tool round: the user question, the assistant turn with text and tool_use, the user turn with the matching tool_result, and the final assistant reply; the tool_result must answer the tool_use directly above it">
<rect class="node skip" x="20" y="16" width="300" height="40" rx="8"/><text x="170" y="36">user: HB-1042 kothay?</text>
<rect class="node up" x="20" y="68" width="500" height="40" rx="8"/><text x="270" y="88">assistant: text + tool_use (id toolu_01)</text>
<rect class="node down" x="20" y="120" width="500" height="40" rx="8"/><text x="270" y="140">user: tool_result (tool_use_id toolu_01)</text>
<rect class="node up" x="20" y="172" width="500" height="40" rx="8"/><text x="270" y="192">assistant: the final reply</text>
<path class="edge" d="M520 88 L545 88 L545 140 L520 140"/>
<text class="note" x="280" y="234">the tool_result answers the tool_use right above it</text>
</svg>
<figcaption>Each tool_result sits in the next user message and carries the id of the tool_use it answers. প্রতিটা tool_result পরের user message-এ বসে, আর যে tool_use-এর উত্তর তার id বহন করে।</figcaption>
</figure>

Docs-এর নিয়মগুলো, Haat-এর ভাষায়:

1. **Claude-এর turn হুবহু যোগ করুন।** `response.content` যেমন এসেছে, `text` আর `tool_use` block দুটোই, কোনো বদল ছাড়া।
2. **ঠিক পরের message-টাই `tool_result`-এর user message।** মাঝে অন্য কোনো message বসানো যাবে না। বসালে API **400 error** দেয়: `tool_use`-এর পরে `tool_result` পাওয়া যায়নি।
3. **User message-এ `tool_result` block সবার আগে,** কোনো লেখা থাকলে তার পরে। `tool_result`-এর আগে text দিলে **400।**
4. **প্রতিটা `tool_use`-এর জন্য একটা `tool_result`,** ব্যর্থ হলেও।

একটা ছোট সতর্কতাও আছে: `tool_result`-এর ঠিক পরে অকারণে text জুড়ে দিলে Claude কখনো **খালি `end_turn`** ফেরত দিতে পারে। তাই দরকার না থাকলে **`tool_result` একা পাঠান।**

<div class="versus">
<div><b>WRONG · ভুল</b>

```python
{"role": "user", "content": [
    {"type": "text", "text": "Here is the result:"},
    {"type": "tool_result", "tool_use_id": "toolu_01", "content": "..."},
]}
```

Text আগে, তাই 400।

</div>
<div><b>RIGHT · ঠিক</b>

```python
{"role": "user", "content": [
    {"type": "tool_result", "tool_use_id": "toolu_01", "content": "..."},
]}
```

শুধু `tool_result`, ঠিক `id` দিয়ে।

</div>
</div>

*In English: append the assistant turn unchanged; the very next message is the user message with the results; `tool_result` blocks come before any text (text first is a 400); and every `tool_use` gets exactly one result.*

### ব্যর্থ হলে জানান · Report failures with is_error

Customer ভুল নম্বর লিখল: "HB-1402"। Chapter 2-এর `get_order_status` তখন `KeyError` ছুড়বে, আর পুরো loop ভেঙে যাবে। ঠিক পথ: **ব্যর্থতাও একটা ফলাফল।** `tool_result`-এ **`is_error: true`** দিন, আর `content`-এ এমন বার্তা লিখুন যা বলে **এরপর কী করতে হবে:**

```python
# haatbot/loop.py (changed parts)
def get_order_status(order_id):
    order = ORDERS.get(order_id)
    if order is None:
        raise LookupError(
            f"No Haat order {order_id}. Ask the customer to check the number; "
            "order numbers look like HB-1042."
        )
    return json.dumps(order, ensure_ascii=False)


def run_tool(block):
    try:
        output = RUNNERS[block.name](**block.input)
        return {"type": "tool_result", "tool_use_id": block.id, "content": output}
    except Exception as error:
        return {
            "type": "tool_result",
            "tool_use_id": block.id,
            "content": str(error),
            "is_error": True,
        }
```

এবার কথোপকথনটা এমন চলে:

<div class="chat">
<div class="msg user"><span class="role">user</span>HB-1402 order ta kothay?</div>
<div class="msg assistant"><span class="role">assistant</span>tool_use: get_order_status {"order_id": "HB-1402"}</div>
<div class="msg tool"><span class="role">tool</span>is_error: No Haat order HB-1402. Ask the customer to check the number; order numbers look like HB-1042.</div>
<div class="msg assistant"><span class="role">assistant</span>HB-1402 নম্বরে কোনো order পাইনি। নম্বরটা একটু দেখে আবার লিখবেন? Order number দেখতে HB-1042-এর মতো।</div>
</div>

- **নির্দিষ্ট বার্তা লিখুন।** "Error" লিখলে Claude জানে না কী করবে। "নম্বরটা আবার জিজ্ঞেস করো" লিখলে জানে।
- Error পেলে Claude আবার চেষ্টা করতে পারে, তাই **Chapter 2-এর round-এর সীমা এখানেও কাজে লাগে।**
- Input ভুল এলে (যেমন জরুরি parameter নেই) সেটাও `is_error` দিয়ে জানান। আর **`strict: true`** দিলে input schema-র বাইরে যায়ই না (Chapter 1)।

*In English: catch tool failures and return them as `tool_result` with `is_error: true` and a specific message that says what to try next, so Claude can recover; keep the round cap, and use `strict: true` to prevent invalid inputs.*

> [!WARNING]
> **Exam trap:** User message-এ `tool_result`-এর আগে একটা ভদ্র লাইন ("Here is the result:") লেখা। **এটা 400 দেয়,** `tool_result` আগে বসাতে হয়। আরেকটা ফাঁদ: tool ব্যর্থ হলে `tool_result` বাদ দিয়ে শুধু text পাঠানো। **প্রতিটা `tool_use`-এর একটা `tool_result` লাগবেই,** ব্যর্থ হলে `is_error: true` দিয়ে।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **ভাঙা request:** Block-এর ক্রম ভুল হলে প্রতিটা tool round 400 দেয়। Customer কোনো উত্তরই পায় না।
- **নিজে সারিয়ে নেওয়া:** ভালো error বার্তা পেলে Claude নিজেই customer-কে ঠিক প্রশ্ন করে। আপনার code-এ আলাদা if-else লাগে না।
- **পরীক্ষা:** Exam প্রায়ই একটা `messages` list দেখিয়ে জিজ্ঞেস করে এটা কেন 400 দিচ্ছে। ক্রম, `id` মেলানো আর বাদ পড়া result, এই তিনটা আগে দেখুন।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. `tool_result` কোন field দিয়ে তার `tool_use`-এর সাথে মেলে?</summary>

**`tool_use_id`,** যেখানে `tool_use` block-এর `id` হুবহু বসে।

</details>

<details class="quiz">
<summary>২. User message-এ `tool_result` আর text থাকলে কোনটা আগে বসবে?</summary>

**`tool_result` আগে,** text পরে। Text আগে দিলে 400 error আসে।

</details>

<details class="quiz">
<summary>৩. Tool ব্যর্থ হলে কী পাঠাবেন?</summary>

একটা **`tool_result`, `is_error: true` দিয়ে,** আর `content`-এ নির্দিষ্ট বার্তা যা বলে এরপর কী করতে হবে। Result বাদ দেওয়া যাবে না।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. After every tool round, HaatBot's code adds a user message `{"type": "text", "text": "Tool finished. Results below."}` followed by the `tool_result` block. Every second call now fails with a 400 error. Why, and how would you fix it?</summary>

**কারণ:** User message-এ **`tool_result`-এর আগে text বসেছে।** নিয়ম অনুযায়ী `tool_result` block-গুলো content-এর শুরুতে থাকতে হয়। Text আগে থাকলে API 400 দেয়।

**সমাধান:** Text-টা বাদ দিন, **শুধু `tool_result` পাঠান।** কোনো লেখা সত্যিই লাগলে সেটা `tool_result`-এর পরে বসান। তবে অকারণে text জুড়লে Claude কখনো খালি `end_turn` দিতে পারে, তাই দরকার না থাকলে একাই পাঠান।

</details>

<details class="quiz">
<summary>Scenario ২. Haat's order database times out. HaatBot's code catches the exception, skips the `tool_result`, and sends the user message "Sorry, the system is down." The next API call returns a 400 error. What went wrong, and what should the code send instead?</summary>

**কী ভুল:** Claude-এর `tool_use`-এর **কোনো `tool_result` যায়নি।** প্রতিটা `tool_use`-এর পরের user message-এ তার ফলাফল থাকতে হয়, না থাকলে 400।

**ঠিক পথ:** একই `tool_use_id` দিয়ে একটা **`tool_result`, `is_error: true`,** আর `content`-এ যেমন "Haat's order system is not responding. Tell the customer to try again in a few minutes."। তখন Claude নিজেই customer-কে ভদ্রভাবে জানাবে, আর request-ও ভাঙবে না।

</details>

#### MCQ

**MCQ ১.** Which field links a `tool_result` to the call it answers?

- **A.** `id`
- **B.** `name`
- **C.** `tool_use_id`
- **D.** `stop_reason`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** `tool_result`-এর `tool_use_id`-এ `tool_use` block-এর `id` বসে। A হলো `tool_use` block-এর নিজের field, `tool_result`-এর না। B দিয়ে মেলানো যায় না, কারণ একই tool একাধিকবার ডাকা হতে পারে। D response-এর field, block মেলানোর না।

</details>

**MCQ ২.** Which user message content is valid right after an assistant turn with one `tool_use` (`id` `toolu_01`)?

- **A.** `[{"type": "text", ...}, {"type": "tool_result", "tool_use_id": "toolu_01", ...}]`
- **B.** `[{"type": "tool_result", "tool_use_id": "toolu_01", ...}]`
- **C.** `[{"type": "text", "text": "The order is on its way."}]`
- **D.** `[{"type": "tool_result", "tool_use_id": "toolu_02", ...}]`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** ঠিক `id` দিয়ে `tool_result`, আর কোনো text আগে নেই। A-তে text আগে, তাই 400। C-তে `tool_result`-ই নেই, `tool_use` উত্তরহীন থাকে। D-তে `id` মেলে না, তাই `toolu_01`-এর উত্তর পাওয়া যায় না।

</details>

**MCQ ৩.** What should HaatBot append as the assistant message after a `tool_use` response?

- **A.** Only the `tool_use` blocks
- **B.** Only the `text` blocks
- **C.** The full `response.content`, unchanged
- **D.** A summary of the response written by HaatBot's code

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Docs বলে response-এর `content` **হুবহু** assistant message হিসেবে যোগ করতে। A আর B কিছু block ফেলে দেয়, যার মধ্যে thinking block-ও থাকতে পারে (Chapter 4)। D-তে Claude-এর আসল `tool_use` আর `id` হারিয়ে যায়, তাই `tool_result` মেলানোর কিছু থাকে না।

</details>

**MCQ ৪.** Which of these breaks the tool-use message rules?

- **A.** Sending a `tool_result` with `is_error: true`
- **B.** Inserting another user message between the assistant `tool_use` message and the `tool_result` message
- **C.** Sending a `tool_result` whose `content` is a JSON string
- **D.** Sending the `tool_result` with no text after it

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** `tool_use`-এর **ঠিক পরের message-ই** `tool_result` হতে হবে, মাঝে কিছু না। A ঠিক আছে, ব্যর্থতা জানানোর নিয়মই এটা। C ঠিক, `content` string হতে পারে। D শুধু ঠিক না, docs এটাই পছন্দ করে।

</details>

**MCQ ৫.** `get_order_status` fails because the order number does not exist. Which `tool_result` content helps Claude most?

- **A.** `"Error"`
- **B.** `"KeyError: 'HB-1402'"`
- **C.** `"No Haat order HB-1402. Ask the customer to check the number; order numbers look like HB-1042."`
- **D.** No `tool_result`, so Claude does not see the failure

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** বার্তাটা বলে **কী হয়েছে আর এরপর কী করতে হবে,** তাই Claude customer-কে ঠিক প্রশ্ন করে। A কিছুই বলে না। B প্রোগ্রামারের ভাষা, কী করতে হবে বলে না। D request ভাঙে, কারণ প্রতিটা `tool_use`-এর result লাগে।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - `tool_result`-এর **`tool_use_id` = `tool_use`-এর `id`।**
> - Claude-এর turn **হুবহু** যোগ করুন, আর **ঠিক পরের message-এ** ফলাফল দিন।
> - User message-এ **`tool_result` আগে, text পরে।** Text আগে দিলে 400।
> - **প্রতিটা `tool_use`-এর একটা `tool_result`,** ব্যর্থ হলে `is_error: true`।
> - Error বার্তায় লিখুন **এরপর কী করতে হবে।**

## 4. Thinking Between Tools · Tool-এর ফাঁকে ভাবা

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** Claude কীভাবে প্রতিটা tool-এর ফলাফল দেখে আবার ভাবে, thinking block কেন হুবহু ফেরত পাঠাতে হয়, `signature` কী কাজ করে, লুকানো thinking কেন খালি দেখায়, আর Sonnet 5.5-এ thinking কমানোর ঠিক উপায় কী।
>
> **In short:** With adaptive thinking, Claude thinks between tool calls on its own. A whole tool loop is one assistant turn, so send every block back exactly as it came, thinking and `redacted_thinking` included, signature untouched. Keep the history append-only.

### মিস্ত্রির খাতা · Interleaved thinking

Jamal মিস্ত্রি একটা দোকানের বিদ্যুৎ সারাচ্ছেন। প্রথমে meter দেখেন, খাতায় লেখেন: "meter ঠিক আছে, তাহলে সমস্যা ভেতরের wiring-এ।" তারপর wiring দেখেন, আবার লেখেন: "এই তারটা পুড়েছে, বদলাতে হবে।" **প্রতিটা পরীক্ষার পর একটু ভাবা,** তারপর পরের পরীক্ষা।

Claude-ও tool-এর ফাঁকে এভাবে ভাবে। একে বলে **interleaved thinking:** প্রতিটা `tool_result` পাওয়ার পর পরের ধাপ ঠিক করার আগে একটা thinking block।

- **Adaptive thinking-এ এটা নিজে থেকেই হয়,** কোনো beta header লাগে না। Sonnet 5.5, Opus 5.5 আর Haiku 5.5-এ adaptive thinking নিজে থেকেই চালু (post #03)।
- পুরনো manual mode (`budget_tokens`) এখনকার model-এ (Sonnet 5.5, Opus 5.5 ইত্যাদি) **400 দেয়।** তাই পুরনো লেখায় interleaved thinking-এর beta header দেখলে মনে রাখুন, সেটা পুরনো model-এর নিয়ম।

<figure class="diagram">
<svg viewBox="0 0 560 140" role="img" aria-label="One assistant turn across a tool loop: thinking, tool_use, the tool result from your code, thinking again, then the reply; every block goes back unchanged">
<defs><marker id="cdf04-arrow3" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<path class="edge" d="M10 46 L10 34 L558 34 L558 46"/>
<text class="note" x="284" y="16">one assistant turn: send every block back unchanged</text>
<rect class="node up" x="10" y="56" width="100" height="44" rx="8"/><text x="60" y="78">thinking</text>
<rect class="node up" x="122" y="56" width="100" height="44" rx="8"/><text x="172" y="78">tool_use</text>
<rect class="node down" x="234" y="56" width="100" height="44" rx="8"/><text x="284" y="78">result</text>
<rect class="node up" x="346" y="56" width="100" height="44" rx="8"/><text x="396" y="78">thinking</text>
<rect class="node up" x="458" y="56" width="100" height="44" rx="8"/><text x="508" y="78">reply</text>
<path class="arrow" d="M110 78 L120 78" marker-end="url(#cdf04-arrow3)"/>
<path class="arrow" d="M222 78 L232 78" marker-end="url(#cdf04-arrow3)"/>
<path class="arrow" d="M334 78 L344 78" marker-end="url(#cdf04-arrow3)"/>
<path class="arrow" d="M446 78 L456 78" marker-end="url(#cdf04-arrow3)"/>
<text class="note" x="60" y="124">signature</text>
<text class="note" x="284" y="124">your code</text>
<text class="note" x="396" y="124">signature</text>
</svg>
<figcaption>Claude thinks again after each tool result; the whole loop is one assistant turn. প্রতিটা tool result-এর পর Claude আবার ভাবে; পুরো loop একটাই assistant turn।</figcaption>
</figure>

*In English: with adaptive thinking, on by default on Sonnet 5.5, Opus 5.5 and Haiku 5.5, Claude thinks after each tool result without any beta header; the old manual `budget_tokens` mode returns a 400 on current models.*

### খাতা ছিঁড়বেন না · Pass thinking blocks back unchanged

তুলনাটা এখানেই কাজে লাগে। কেউ যদি কাজের মাঝে Jamal মিস্ত্রির খাতার পাতা ছিঁড়ে ফেলে, তিনি ভুলে যাবেন কেন ওই তারটা সন্দেহ করছিলেন। **Claude-এর thinking block-ও তার খাতা।** নিয়মগুলো:

1. **পুরো tool loop একটাই assistant turn।** তাই প্রতিটা round-এ `response.content` হুবহু ফেরত পাঠান, thinking block সহ।
2. **প্রতিটা thinking block-এর একটা `signature` আছে।** এটা সিল-মারা খাম: ভেতরে কী আছে আপনার পড়ার দরকার নেই, শুধু অক্ষত রাখুন। Block বদলালে **400।**
3. **`type == "thinking"` দিয়ে ছাঁকবেন না।** কখনো `redacted_thinking` block আসে, যার ভেতরে encrypted `data`। ছাঁকলে সেটা হারায়, আর block-এর ক্রম ভাঙে।
4. **খালি দেখালেও ফেরত দিন।** Default `display: "omitted"`-এ thinking block-এর `thinking` লেখা খালি আসে, কিন্তু **`signature`-এর ভেতরে পুরো ভাবনাটা থাকে।** ফেরত দিলে Claude তার পুরো note আবার পায়।

তুলনাটা এক জায়গায় থেমে যায়। মিস্ত্রির খাতা আপনি পড়তে পারেন। **Claude-এর খাতা প্রায়ই সিল-করা,** আপনি পাতা দেখেন কিন্তু লেখা না। তবু পাতাটা ফেরত দেওয়া আপনার দায়িত্ব।

<div class="versus">
<div><b>WRONG · ভুল</b>

```python
content = [
    block for block in response.content
    if block.type in ("text", "tool_use")
]
messages.append({"role": "assistant", "content": content})
```

Thinking ফেলে দিল।

</div>
<div><b>RIGHT · ঠিক</b>

```python
messages.append({
    "role": "assistant",
    "content": response.content,
})
```

যেমন এসেছে তেমন।

</div>
</div>

Chapter 2-এর loop শুরু থেকেই ডান দিকের মতো লেখা, তাই সেখানে কিছু বদলাতে হবে না।

*In English: append `response.content` unchanged on every round; never edit a thinking block, never filter blocks by type (you would drop `redacted_thinking`), and send empty-looking thinking blocks back too, because the signature carries the full reasoning.*

### ভাবনা দেখা আর কমানো · Seeing and lowering thinking

Debug করার সময় Claude কী ভাবছে দেখতে চাইলে `display: "summarized"` দিন। তখন thinking block-এ ভাবনার সারাংশ আসে:

```python
# haatbot/loop.py (changed parts)
response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=16000,
    thinking={"type": "adaptive", "display": "summarized"},
    system=SYSTEM,
    tools=TOOLS,
    messages=messages,
)
for block in response.content:
    if block.type == "thinking" and block.thinking:
        print("[thinking]", block.thinking)
messages.append({"role": "assistant", "content": response.content})
```

Sonnet 5.5-এ আরও তিনটা জিনিস জানা দরকার:

- **Tool-এর ফাঁকের কথাও thinking block-এ আসে।** দু-এক বাক্যের বেশি progress note (যেমন "order পেয়েছি, এবার return খুলছি") `text` না হয়ে thinking block হিসেবে আসে, default-এ খালি। শুধু `text` দেখালে customer-এর screen tool-এর ফাঁকে চুপ হয়ে যায়।
- **Thinking বন্ধ করতে `{"type": "disabled"}` দিলে 400।** সবচেয়ে কম setting হলো **`{"type": "between_tools"}`:** আগে থেকে ভাবে না, শুধু tool-এর ফাঁকে ছোট progress note লেখে। এটা শুধু Sonnet 5.5-এ চলে, আর effort `high` বা তার কম হতে হয়। Docs-এর পরামর্শ: আগে adaptive thinking `low` effort-এ চেষ্টা করুন।
- **History শুধু বাড়বে, বদলাবে না।** Thinking block তৈরির পর system prompt, `tools` বা আগের কোনো message বদলালে নতুন account-এ (31 August 2026 বা তার পরে তৈরি) **400 আসে।** প্রতিটা call-এ system prompt-এ "এখন সময় ৩টা ১০" বসানোর মতো অভ্যাস তাই ভাঙে। বদলানো তথ্য নতুন user message-এ দিন।

*In English: use `display: "summarized"` to read thinking while debugging; on Sonnet 5.5, progress notes between tool calls arrive as thinking blocks, `disabled` returns a 400 (`between_tools` is the lowest setting), and editing the system prompt, tools or earlier messages after a thinking block can return a 400, so keep history append-only.*

> [!WARNING]
> **Exam trap:** "Token বাঁচাতে tool loop-এ thinking block বাদ দিয়ে শুধু `text` আর `tool_use` ফেরত পাঠাও।" **ভুল।** পুরো loop একটা assistant turn, thinking block হুবহু (signature সহ) ফেরত না দিলে Claude তার যুক্তি হারায় বা request 400 দেয়। আরেকটা ফাঁদ: খালি `thinking` লেখা দেখে block-টাকে অপ্রয়োজনীয় ভাবা। **ভাবনা থাকে `signature`-এ।**

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **ভালো সিদ্ধান্ত:** Return খোলার আগে Claude order-এর অবস্থা দেখে ভাবে: "delivered হয়েছে? item ঠিক?" এই ভাবনা হারালে ভুল return খোলার ঝুঁকি বাড়ে।
- **হঠাৎ 400:** Thinking block ছাঁটা বা system prompt বদলানো code পরীক্ষায় ঠিক চলে, কিন্তু আসল tool loop-এ ভাঙে।
- **চুপ UI:** Sonnet 5.5-এ শুধু `text` দেখালে লম্বা কাজের সময় customer ভাবে bot আটকে গেছে।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Adaptive thinking-এ interleaved thinking চালু করতে কী লাগে?</summary>

**কিছুই না।** Adaptive thinking-এ Claude নিজে থেকেই tool-এর ফাঁকে ভাবে, কোনো beta header লাগে না।

</details>

<details class="quiz">
<summary>২. `display: "omitted"`-এ thinking block-এর লেখা খালি। তবু কেন ফেরত পাঠাবেন?</summary>

**`signature`-এর ভেতরে পুরো ভাবনা থাকে।** ফেরত দিলে Claude তার যুক্তি আবার পায়, আর turn-এর block-এর ক্রমও ঠিক থাকে।

</details>

<details class="quiz">
<summary>৩. Sonnet 5.5-এ thinking সবচেয়ে কমাতে কোন setting?</summary>

**`thinking: {"type": "between_tools"}`,** effort `high` বা কম। `{"type": "disabled"}` এই model-এ 400 দেয়।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. To keep the stored chat small, HaatBot saves only the `text` and `tool_use` blocks of each assistant turn and rebuilds the history from them. With adaptive thinking on, returns are now sometimes opened for orders that were never delivered, and some calls fail with a 400. What is wrong, and what is the fix?</summary>

**কী ভুল:** Thinking block ফেলে দেওয়া হচ্ছে। পুরো tool loop একটা assistant turn, তাই **Claude পরের round-এ তার আগের যুক্তি পায় না** ("order এখনো delivered না")। আর ছাঁটা বা বদলানো block-এর কারণে request 400 দেয়।

**সমাধান:** **`response.content` হুবহু রাখুন,** thinking আর `redacted_thinking` সহ। Token কমাতে হলে history কাটার বদলে context-এর কৌশল ব্যবহার করুন (post 06)।

</details>

<details class="quiz">
<summary>Scenario ২. HaatBot puts the current time in its system prompt, updated before every API call. After moving to `claude-sonnet-5-5` on a new account, the second call of every tool loop fails with a 400. Why, and how would you fix it?</summary>

**কারণ:** Thinking block তৈরির পর **system prompt বদলে যাচ্ছে।** নতুন account-এ API দেখে history-র আগের অংশ (system prompt, `tools`, আগের message) অপরিবর্তিত কিনা। বদলালে আগের thinking block আর বৈধ থাকে না, তাই 400।

**সমাধান:** **System prompt স্থির রাখুন।** সময়ের মতো বদলানো তথ্য নতুন user message-এ দিন, যাতে history শুধু সামনে বাড়ে।

</details>

#### MCQ

**MCQ ১.** HaatBot uses `claude-sonnet-5-5` with adaptive thinking. What is needed for Claude to think between tool calls?

- **A.** The `interleaved-thinking-2025-05-14` beta header
- **B.** Nothing extra; it happens automatically
- **C.** `thinking: {"type": "enabled", "budget_tokens": 8000}`
- **D.** `tool_choice: {"type": "any"}`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Adaptive thinking-এ interleaved thinking নিজে থেকেই চলে। A পুরনো model-এর manual mode-এর header। C এখনকার model-এ 400 দেয়। D-ও Sonnet 5.5-এ 400 দেয় (Chapter 1), আর thinking-এর সাথে এর সম্পর্ক নেই।

</details>

**MCQ ২.** What should HaatBot do with thinking blocks during a tool loop?

- **A.** Delete them to save input tokens
- **B.** Rewrite them in shorter words
- **C.** Send them back unchanged, with their signatures, in the assistant turn
- **D.** Move them into the next user message

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** পুরো loop একটা assistant turn, thinking block হুবহু ফেরত যায়। A-তে Claude যুক্তি হারায় বা 400 আসে। B block বদলায়, তাই signature মেলে না। D ভুল জায়গা, thinking block assistant-এর turn-এর অংশ।

</details>

**MCQ ৩.** A thinking block arrives with an empty `thinking` field, because `display` is `"omitted"`. What is true?

- **A.** The block is useless and can be dropped
- **B.** The block's `signature` still carries the full reasoning, so send it back unchanged
- **C.** Claude did not think at all in this turn
- **D.** The response is an error

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** লেখা লুকানো, কিন্তু ভাবনা `signature`-এ আছে। A ভুল, ফেলে দিলে Claude তার যুক্তি হারায়। C ভুল, ভাবনা হয়েছে, শুধু দেখানো হয়নি। D ভুল, এটা স্বাভাবিক default।

</details>

**MCQ ৪.** A developer keeps assistant blocks with `[b for b in response.content if b.type in ("text", "tool_use", "thinking")]`. Which block can this silently drop?

- **A.** `tool_result`
- **B.** `redacted_thinking`
- **C.** `text`
- **D.** `stop_reason`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** `redacted_thinking`-এর type আলাদা, তাই এই filter সেটা বাদ দেয়, আর turn-এর ক্রম ভাঙে। তাই **type দিয়ে ছাঁকবেন না,** পুরো content পাঠান। A user message-এর block, assistant-এর না। C filter-এ রাখা আছে। D block না, response-এর field।

</details>

**MCQ ৫.** A team wants the lowest thinking setting on `claude-sonnet-5-5` for a fast tool-using route. What should they send?

- **A.** `thinking: {"type": "disabled"}`
- **B.** `thinking: {"type": "between_tools"}`, with effort `high` or below
- **C.** `thinking: {"type": "enabled", "budget_tokens": 0}`
- **D.** Remove the `tools` parameter

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Sonnet 5.5-এ `between_tools` সবচেয়ে কম setting, effort `high` বা কম লাগে। A এই model-এ 400 দেয়। C-ও 400, manual budget আর চলে না। D tool-ই সরিয়ে দেয়, route আর কাজ করে না।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - Adaptive thinking-এ Claude **নিজে থেকেই tool-এর ফাঁকে ভাবে।**
> - পুরো tool loop **একটা assistant turn।** `response.content` হুবহু ফেরত দিন।
> - **Signature-এ হাত দেবেন না, type দিয়ে ছাঁকবেন না,** খালি thinking-ও ফেরত দিন।
> - Sonnet 5.5-এ সবচেয়ে কম thinking: **`between_tools`।** `disabled` দিলে 400।
> - **History শুধু সামনে বাড়ে।** System prompt বা আগের message বদলাবেন না।

## 5. Parallel Calls · একসাথে অনেক tool

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** Claude কখন এক response-এ একাধিক tool চায়, তাদের ফলাফল কীভাবে এক message-এ ফেরত পাঠাতে হয়, tool-গুলো কোন ক্রমে চালাবেন, আর `disable_parallel_tool_use` দিয়ে কীভাবে এক সময়ে একটা tool রাখবেন।
>
> **In short:** One response can hold several `tool_use` blocks. Run them in any order you like, then return every result in one user message, each with its own `tool_use_id`. Put `disable_parallel_tool_use: true` inside `tool_choice` to allow at most one tool per response.

### এক চিঠিতে তিন ফরমায়েশ · One response, many tool calls

Chapter 1-এ Nusrat Karim-কে একটা চিরকুট পাঠাত। এবার একজন customer দুটো order-এর খবর চাইল। Nusrat দুবার গুদামে লোক পাঠায় না। **একই চিরকুটে দুটো নম্বর লেখে,** Karim দুটো খুঁজে একসাথে উত্তর পাঠায়।

Claude-ও তাই করে। **Claude 4 থেকে পরের model-গুলো দরকার হলে নিজে থেকেই একসাথে একাধিক tool চায়:**

```python
# haatbot/ask_two_orders.py
import anthropic
from tools import TOOLS

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=16000,
    system="তুমি Haat-এর support assistant। Order-এর খবর জানতে get_order_status tool ব্যবহার করো।",
    tools=TOOLS,
    messages=[{"role": "user", "content": "HB-1042 ar HB-1043 duto order er khobor ki?"}],
)

for block in response.content:
    if block.type == "tool_use":
        print("[tool_use]", block.id, block.name, block.input)
print("stop_reason:", response.stop_reason)
```

এরকম কিছু আসবে (id প্রতিবার আলাদা):

```text
[tool_use] toolu_01Xa9 get_order_status {'order_id': 'HB-1042'}
[tool_use] toolu_01Xb3 get_order_status {'order_id': 'HB-1043'}
stop_reason: tool_use
```

**একটা response, দুটো `tool_use` block, আর `stop_reason` আগের মতোই `"tool_use"`।** Loop-এর নিয়ম বদলায় না।

*In English: Claude 4 and later models may put several `tool_use` blocks in one response when the calls are independent; `stop_reason` is still `"tool_use"`, and the loop works the same.*

### সব উত্তর এক message-এ · All results in one user message

<figure class="diagram">
<svg viewBox="0 0 560 190" role="img" aria-label="One assistant message with two tool_use blocks, A and B, answered by one user message with two tool_result blocks matched by id">
<defs><marker id="cdf04-arrow4" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node skip" x="10" y="10" width="230" height="140" rx="10"/><text x="125" y="32">assistant message</text>
<rect class="node up" x="25" y="52" width="200" height="36" rx="8"/><text x="125" y="70">tool_use · id A</text>
<rect class="node up" x="25" y="100" width="200" height="36" rx="8"/><text x="125" y="118">tool_use · id B</text>
<rect class="node skip" x="320" y="10" width="230" height="140" rx="10"/><text x="435" y="32">one user message</text>
<rect class="node down" x="335" y="52" width="200" height="36" rx="8"/><text x="435" y="70">tool_result · A</text>
<rect class="node down" x="335" y="100" width="200" height="36" rx="8"/><text x="435" y="118">tool_result · B</text>
<path class="arrow" d="M225 70 L333 70" marker-end="url(#cdf04-arrow4)"/>
<path class="arrow" d="M225 118 L333 118" marker-end="url(#cdf04-arrow4)"/>
<text class="note" x="280" y="174">every result in the next message, before any text</text>
</svg>
<figcaption>Several tool_use blocks are answered together in one user message. একাধিক tool_use-এর উত্তর একসাথে, এক user message-এ।</figcaption>
</figure>

নিয়ম Chapter 3-এর মতোই, শুধু সংখ্যা বেশি:

- **ঠিক পরের user message-এ প্রতিটা `tool_use`-এর ফলাফল,** প্রতিটা নিজের `tool_use_id` দিয়ে, কোনো text-এর আগে।
- **আলাদা আলাদা message-এ পাঠাবেন না।** প্রথম message-এ শুধু A-এর ফলাফল থাকলে B-এর `tool_use` উত্তরহীন থাকে, আর API **400** দেয়: `tool_use` id-এর পরে `tool_result` পাওয়া যায়নি।
- **চালানোর ক্রম আপনার ইচ্ছা:** একসাথে, একটার পর একটা, বা মিশিয়ে। ফলাফল `tool_use_id` দিয়ে মেলে, ক্রম দিয়ে না।

Chapter 2-এর loop-এ list comprehension আগে থেকেই সব ফলাফল এক message-এ রাখে। Database-এর lookup ধীর হলে একসাথে চালিয়ে সময় বাঁচান, আর prompt-এ বলে দিন একসাথে call করতে:

```python
# haatbot/loop.py (changed parts)
from concurrent.futures import ThreadPoolExecutor

SYSTEM = (
    "তুমি Haat-এর support assistant। Order-এর খবর জানতে get_order_status tool ব্যবহার করো। "
    "একাধিক স্বাধীন tool call লাগলে সবগুলো একসাথে করো।"
)


def run_tools(response):
    calls = [block for block in response.content if block.type == "tool_use"]
    with ThreadPoolExecutor() as pool:
        return list(pool.map(run_tool, calls))


# inside ask(), replacing the list comprehension:
#     results = run_tools(response)
#     messages.append({"role": "user", "content": results})
```

- **`pool.map`** সব call একসাথে চালায়, আর ফলাফল একই list-এ ফেরত দেয়।
- **`run_tool`** Chapter 3-এর মতো error ধরে `is_error` ফলাফল বানায়, তাই একটা ব্যর্থ হলেও বাকিগুলোর ফলাফল যায়।
- **System prompt-এর শেষ লাইন** docs-এর পরামর্শ: স্বাধীন tool একসাথে call করতে স্পষ্ট বলা।

*In English: return one `tool_result` per `tool_use`, all in the next user message, before any text; splitting them leaves a `tool_use` unanswered and returns a 400; run the tools in any order, for example concurrently with a thread pool.*

### কখন একটা, কখন অনেক · Controlling parallel calls

সব কাজ একসাথে করা যায় না। **`create_return` খোলার আগে জানতে হবে order delivered কিনা,** তাই Claude এই দুটো সাধারণত আলাদা round-এ করে: আগে `get_order_status`, ফলাফল দেখে তারপর `create_return`। একটার ফলাফল অন্যটার input হলে সেগুলো একসাথে হয় না।

কখনো আপনি নিজেই এক সময়ে একটা tool চান, যেমন return-এর system একবারে একটা অনুরোধই নিতে পারে। তখন **`tool_choice`-এর ভেতরে** `disable_parallel_tool_use` দিন:

```python
# haatbot/one_at_a_time.py (the changed argument)
tool_choice={"type": "auto", "disable_parallel_tool_use": True},
```

| `tool_choice` | `disable_parallel_tool_use: true` দিলে |
|---|---|
| `auto` | প্রতি response-এ **সর্বোচ্চ একটা** tool, অথবা শুধু text উত্তর |
| `any` বা `tool` | **ঠিক একটা** tool (তবে Sonnet 5.5 আর Opus 5.5-এ এই দুটো 400 দেয়) |

দুটো সূক্ষ্ম কথা:

- **শুধু একটার পর একটা চালাতে চাইলে parallel বন্ধ করার দরকার নেই।** Claude দুটো চাইলেও আপনি loop-এ পরপর চালাতে পারেন। বন্ধ করলে বরং বেশি round লাগে।
- পরপর চালাতে গিয়ে একটা ব্যর্থ হলে আর পরেরটা না চালালে, **না-চালানো call-এরও `tool_result` পাঠান,** `is_error: true` আর ছোট কারণ দিয়ে।

*In English: dependent calls naturally run in separate rounds; `disable_parallel_tool_use: true` goes inside `tool_choice` and limits Claude to at most one tool per response with `auto`; you can run parallel calls one after another without disabling them, and a call you skip still gets an `is_error` result.*

> [!WARNING]
> **Exam trap:** একাধিক `tool_use`-এর প্রতিটার ফলাফল আলাদা user message-এ পাঠানো। **এটা 400 দেয়,** কারণ ঠিক পরের message-এ সব `tool_use`-এর ফলাফল থাকতে হয়। আরেকটা ফাঁদ: `disable_parallel_tool_use` request-এর উপরের স্তরে রাখা। **এটা থাকে `tool_choice` object-এর ভেতরে।**

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **দ্রুত উত্তর:** তিনটা order একসাথে খুঁজলে একটা round-এই শেষ। একটা একটা করে খুঁজলে তিনটা round, তিনগুণ অপেক্ষা।
- **কম খরচ:** প্রতিটা round পুরো history আবার পাঠায় (Chapter 2)। Round কমলে input token কমে।
- **ভাঙা request:** Parallel call চালু থাকে default-এ। আপনার code একটা `tool_use` ধরে নিলে প্রথম দিনের ভিড়েই 400 দেখবেন।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Claude একটা response-এ তিনটা `tool_use` দিলে ফলাফল কতগুলো user message-এ যাবে?</summary>

**একটা।** তিনটা `tool_result`, প্রতিটা নিজের `tool_use_id` দিয়ে, একই user message-এ।

</details>

<details class="quiz">
<summary>২. `disable_parallel_tool_use` কোথায় বসে?</summary>

**`tool_choice` object-এর ভেতরে,** যেমন `{"type": "auto", "disable_parallel_tool_use": True}`।

</details>

<details class="quiz">
<summary>৩. `get_order_status` আর `create_return` কেন সাধারণত একসাথে call হয় না?</summary>

**দ্বিতীয়টা প্রথমটার ফলাফলের উপর নির্ভর করে।** Order delivered কিনা না জেনে return খোলা যায় না, তাই এগুলো আলাদা round-এ হয়।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. HaatBot's loop handles each `tool_use` block in turn: it runs the tool, appends a user message with that one result, and moves to the next block. It worked in testing, but when customers ask about two orders at once, the next API call fails with a 400. Why, and what is the fix?</summary>

**কারণ:** দুটো `tool_use` এলে প্রথম user message-এ শুধু প্রথমটার ফলাফল থাকে। **দ্বিতীয় `tool_use`-এর ফলাফল ঠিক পরের message-এ নেই,** তাই 400। Test-এ একটা order-ই জিজ্ঞেস করা হয়েছিল, তাই ধরা পড়েনি।

**সমাধান:** সব tool চালিয়ে **সব `tool_result` একটা user message-এ** দিন, প্রতিটা নিজের `tool_use_id` দিয়ে। Test-এ দুই-তিনটা order একসাথে জিজ্ঞেস করার case যোগ করুন।

</details>

<details class="quiz">
<summary>Scenario ২. Haat's return system accepts only one request at a time. A developer proposes `tool_choice={"type": "any", "disable_parallel_tool_use": True}` on `claude-sonnet-5-5`. What is wrong with this, and what would you do instead?</summary>

**কী ভুল:** **`any` Sonnet 5.5-এ 400 দেয়।** তাছাড়া `any` প্রতিবার tool call বাধ্য করে, তাই HaatBot সাধারণ কথায়ও tool চাইত।

**বিকল্প:**

1. **`{"type": "auto", "disable_parallel_tool_use": True}`:** প্রতি response-এ সর্বোচ্চ একটা tool, আর দরকার হলে শুধু text উত্তর।
2. অথবা parallel চালু রেখে **নিজের code-এ `create_return` call-গুলো পরপর চালান।** Round কম লাগে, return system-ও একবারে একটাই অনুরোধ পায়।

</details>

#### MCQ

**MCQ ১.** Claude's response has three `tool_use` blocks. How should HaatBot send the results?

- **A.** Three user messages, one result each
- **B.** One user message with three `tool_result` blocks, each with its own `tool_use_id`
- **C.** One user message with a single combined `tool_result` for all three
- **D.** Only the result of the first call

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** প্রতিটা `tool_use`-এর একটা `tool_result`, সবগুলো ঠিক পরের user message-এ। A-তে দ্বিতীয় আর তৃতীয় `tool_use` উত্তরহীন থাকে, তাই 400। C-তে দুটো `id`-এর উত্তর নেই। D-ও বাকি দুটোকে উত্তরহীন রাখে।

</details>

**MCQ ২.** Where does `disable_parallel_tool_use` go?

- **A.** At the top level of the request, next to `model`
- **B.** Inside the `tool_choice` object
- **C.** Inside each tool's `input_schema`
- **D.** In the system prompt

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** এটা `tool_choice`-এর একটা field। A, C আর D-তে API এটাকে এই setting হিসেবে চেনে না। System prompt-এ লিখলে সেটা শুধু অনুরোধ, নিয়ম না।

</details>

**MCQ ৩.** With `tool_choice={"type": "auto", "disable_parallel_tool_use": True}`, what can Claude do in one response?

- **A.** Call exactly one tool, always
- **B.** Call at most one tool, or answer in text only
- **C.** Call up to three tools
- **D.** Answer in text only, never call a tool

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** `auto`-তে Claude নিজে ঠিক করে tool লাগবে কিনা, আর এই setting সর্বোচ্চ একটায় বেঁধে দেয়। A হলো `any` বা `tool`-এর আচরণ। C-র কোনো ভিত্তি নেই। D হলো `tool_choice: none`।

</details>

**MCQ ৪.** Claude asks for `get_order_status` on HB-1042 and HB-1043 in one response. In what order must HaatBot run them?

- **A.** In the order the blocks appear
- **B.** In reverse order
- **C.** Any order, including both at once, as long as each result carries the right `tool_use_id`
- **D.** One per API call, with a new request in between

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** চালানোর ক্রম আপনার ইচ্ছা, ফলাফল `id` দিয়ে মেলে। A আর B কোনো নিয়ম না। D ভুল, দুটোর ফলাফল একই পরের message-এ যেতে হবে, মাঝে নতুন request না।

</details>

**MCQ ৫.** A customer asks about 3 orders. With parallel calls, Claude asks for all three in one response, then replies. With `disable_parallel_tool_use`, it asks for one per response. How many API calls does the parallel version save?

- **A.** 0
- **B.** 1
- **C.** 2
- **D.** 3

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Parallel: একটা call-এ তিনটা `tool_use`, আরেকটা call-এ উত্তর, মোট **2।** একটা একটা করে: তিনটা tool round আর শেষ উত্তর, মোট **4।** তাই বাঁচে **4 - 2 = 2।** A ধরে নেয় সংখ্যা একই। B শুধু একটা round বাদ দেয়। D শেষ উত্তরের call-টাও বাদ দেয়, যেটা দুই ক্ষেত্রেই লাগে।

</details>

**MCQ ৬.** HaatBot runs two `create_return` calls one after another. The first fails, so the code does not run the second. What should it send back?

- **A.** Only the first call's error
- **B.** Both: the first with its error, the second with `is_error: true` and a short reason it was skipped
- **C.** Nothing, and start a new conversation
- **D.** A text message saying "something went wrong"

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** না-চালানো call-এরও `tool_result` লাগে, `is_error: true` দিয়ে। A-তে দ্বিতীয় `tool_use` উত্তরহীন, তাই 400। C customer-এর পুরো কথোপকথন হারায়। D-তে কোনো `tool_result` নেই, আর text আগে বসলে সেটাও 400।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - এক response-এ **একাধিক `tool_use`** আসতে পারে, default-এ চালু।
> - **সব ফলাফল ঠিক পরের এক user message-এ,** প্রতিটা নিজের `tool_use_id` দিয়ে।
> - **চালানোর ক্রম আপনার ইচ্ছা,** একসাথে চালিয়ে সময় বাঁচান।
> - **`disable_parallel_tool_use` থাকে `tool_choice`-এর ভেতরে।** `auto`-তে সর্বোচ্চ একটা tool।
> - নির্ভরশীল call আলাদা round-এ হয়। **না-চালানো call-এরও `is_error` ফলাফল পাঠান।**

## এরপর কী · What's next

HaatBot এখন নিজে order খুঁজতে আর return খুলতে পারে: tool-এর পরিচয়পত্র, loop, block-এর ক্রম, tool-এর ফাঁকে ভাবা, আর একসাথে অনেক tool। কিন্তু সে এখনো শুধু লেখা পড়ে, আর উত্তর আসে একবারে। পরের post **[Claude Dev Foundations #05: Streaming, Files and Batches](/blog/claude-dev-foundations-05-streaming-files-batches)**-এ HaatBot উত্তর stream করবে, ভাঙা আমের বাক্সের ছবি পড়বে, আর রাতের সব review একটা batch-এ পাঠাবে।

*In English: HaatBot can now look up orders and open returns through the tool-use loop; post #05 adds streaming, reading a photo of a damaged mango box, and batching the night's reviews.*

## References

- [Tool use overview](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), Claude Docs
- [How tool use works](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works), Claude Docs
- [Define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools), Claude Docs
- [Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls), Claude Docs
- [Parallel tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use), Claude Docs
- [Tool runner](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner), Claude Docs
- [Tool reference](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-reference), Claude Docs
- [Handling stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons), Claude Docs
- [Adaptive thinking](https://platform.claude.com/docs/en/build-with-claude/thinking), Claude Docs
- [Extended thinking](https://platform.claude.com/docs/en/build-with-claude/extended-thinking), Claude Docs
- [Claude Certified Developer - Foundations Prep Course](https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations), Anthropic Academy
