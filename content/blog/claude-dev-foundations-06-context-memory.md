---
title: "Claude Dev Foundations #06: Context and Memory"
excerpt: "How to budget the context of a long chat, compact old turns, clear old tool results, hand work to a subagent, and remember a customer across sessions with the memory tool, in Bangla and English, with diagrams, HaatBot code and quick quizzes."
date: "2026-12-20"
category: "Guide"
tags: ["Claude Dev Foundations","Claude","CCDV-F","Context","Bangla","Prompt and Context Engineering","Agents and Workflows"]
published: true
---
This is post #06 of **Claude Dev Foundations**, a series that follows Anthropic's Claude Certified Developer Foundations prep path. It continues Course 2, Production-Grade Prompting, Agents & Tool Use. **A long chat does not fail at the context limit; it gets worse long before it, so a production app measures its context every turn and keeps only what Claude needs: summaries of old turns, fresh tool results, small reports from subagents, and memory saved outside the chat.** Post #05 gave HaatBot eyes and a night shift; this post gives it a tidy desk and a notebook.

এটা **Claude Dev Foundations** series-এর ষষ্ঠ post, Course 2 (Production-Grade Prompting, Agents & Tool Use)-এর চতুর্থ ধাপ। **লম্বা chat context-এর সীমায় গিয়ে ভাঙে না, তার অনেক আগেই খারাপ হতে থাকে। তাই production app প্রতি turn-এ context মাপে, আর শুধু দরকারি জিনিস রাখে: পুরোনো কথার সারাংশ, নতুন tool result, subagent-এর ছোট report, আর chat-এর বাইরে রাখা memory।** আগের post [Streaming, Files and Batches](/blog/claude-dev-foundations-05-streaming-files-batches)-এ HaatBot চোখ আর রাতের shift পেয়েছে। এবার সে পাবে গোছানো টেবিল আর একটা খাতা।

Context window কী, input আর output কীভাবে একই বাজেট ভাগ করে, আর সীমা ছাড়ালে API কী করে, সেটা post [#01](/blog/claude-dev-foundations-01-how-claude-works)-এ আছে। এখানে আমরা দেখব **লম্বা chat-এ সেই বাজেট কীভাবে সামলাতে হয়।**

<div class="roadmap">
<a href="#1-context-budget--context-এর-হিসাব"><b>01</b>Context Budget<small>Context-এর হিসাব</small></a>
<a href="#2-compaction--পুরোনো-কথার-সারাংশ"><b>02</b>Compaction<small>পুরোনো কথার সারাংশ</small></a>
<a href="#3-clearing--পুরোনো-tool-result-সরানো"><b>03</b>Clearing<small>পুরোনো tool result সরানো</small></a>
<a href="#4-subagent-handoff--কাজ-ভাগ-করে-দেওয়া"><b>04</b>Subagent Handoff<small>কাজ ভাগ করে দেওয়া</small></a>
<a href="#5-memory--customer-কে-মনে-রাখা"><b>05</b>Memory<small>Customer-কে মনে রাখা</small></a>
</div>

<figure class="diagram">
<svg viewBox="0 0 560 230" role="img" aria-label="A long chat's context in the middle, measured every turn; four tools keep it small: compaction summarizes old turns, clearing removes old tool results, a subagent works in its own context and returns a short report, and memory keeps facts in files outside the chat">
<defs><marker id="cdf06-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node" x="190" y="85" width="180" height="60" rx="10"/><text x="280" y="108">1 long chat</text><text class="note" x="280" y="130">measured every turn</text>
<rect class="node up" x="10" y="15" width="160" height="45" rx="8"/><text x="90" y="37">2 compaction</text>
<rect class="node up" x="390" y="15" width="160" height="45" rx="8"/><text x="470" y="37">3 clearing</text>
<rect class="node skip" x="10" y="170" width="160" height="45" rx="8"/><text x="90" y="192">4 subagent</text>
<rect class="node down" x="390" y="170" width="160" height="45" rx="8"/><text x="470" y="192">5 memory files</text>
<path class="arrow" d="M170 45 L225 83" marker-end="url(#cdf06-arrow)"/>
<path class="arrow" d="M390 45 L335 83" marker-end="url(#cdf06-arrow)"/>
<path class="arrow" d="M225 147 L170 185" marker-end="url(#cdf06-arrow)"/>
<path class="arrow" d="M335 147 L390 185" marker-end="url(#cdf06-arrow)"/>
<text class="note" x="90" y="80">summarize old turns</text>
<text class="note" x="470" y="80">drop old results</text>
<text class="note" x="100" y="160">own context, report</text>
<text class="note" x="470" y="160">kept across sessions</text>
</svg>
<figcaption>Measure the long chat every turn, then keep it small with compaction, clearing, subagents and memory. লম্বা chat প্রতি turn-এ মাপুন, তারপর compaction, clearing, subagent আর memory দিয়ে ছোট রাখুন।</figcaption>
</figure>

> [!NOTE]
> **কীভাবে পড়বেন:** প্রতিটা chapter বাংলায় বোঝানো। প্রতিটা অংশের শেষে এক লাইনের *In English* সারাংশ আছে। Chapter-এর শেষে ছোট quiz আর পরীক্ষার মতো প্রশ্ন আছে, উত্তর দেখতে click করুন।

> [!IMPORTANT]
> **ঈদের ভিড়ে HaatBot-এর chat অনেক লম্বা হয়।** একজন customer পাঁচটা order নিয়ে এক ঘণ্টা কথা বলে, প্রতিটায় tool call। এই post-এ HaatBot শিখবে **লম্বা chat-এ মাথা ঠান্ডা রাখতে,** আর পরের দিন **customer-এর নিয়মিত order মনে রাখতে।**

## 1. Context Budget · Context-এর হিসাব

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** লম্বা agent chat-এ context কীসে ভরে, কোন জিনিস সবচেয়ে দ্রুত বাড়ে, প্রতি turn-এ context-এর আসল মাপ কীভাবে পড়তে হয়, কেন 1M token পুরোটা ব্যবহার করা ঠিক না, আর context ছোট রাখার চারটা উপায় কী।
>
> **In short:** Everything Claude sees takes room: the system prompt, tool definitions, every message, tool results, images, and the thinking blocks kept from earlier turns. In an agent chat, tool results usually grow fastest. Read the real size each turn as `input_tokens + cache_creation_input_tokens + cache_read_input_tokens`. Current models are not told their remaining budget, and recall drops as context grows, so set a working budget well below 1M and act before you reach it.

### ঈদের ব্যাগ · What fills the bag

Karim ঈদে বাসে করে বাড়ি যাবে। সাথে **একটাই ব্যাগ,** তার মাপ নির্দিষ্ট। ব্যাগে যায় নিজের কাপড়, সবার জন্য উপহার, আর মা-এর বলা দুটো **কম্বল।** উপহারগুলো ছোট। জায়গা খেয়ে ফেলে কম্বল।

আরেকটা সমস্যা: ব্যাগ যত ঠাসা, **বাসের টিকিটটা খুঁজে পাওয়া তত কঠিন।** টিকিট ব্যাগেই আছে, কিন্তু কম্বলের নিচে চাপা।

Claude-এর context ঠিক এমন:

- **ব্যাগ:** context window। Post #01-এর সেই নির্দিষ্ট বাজেট।
- **কাপড় আর উপহার:** system prompt, tool definition, customer-এর message, HaatBot-এর উত্তর।
- **কম্বল:** **tool result।** একটা `get_order_status` ছোট, কিন্তু order-এর পুরো ইতিহাস বা একটা PDF অনেক বড়। Agent chat-এ প্রতিটা tool call একটা নতুন কম্বল।
- **চাপা টিকিট:** **context rot।** Docs বলে, token যত বাড়ে, accuracy আর recall তত কমে। শুরুতে বলা order নম্বর context-এই আছে, তবু Claude সেটা ঠিকমতো ধরতে পারে না।

তুলনাটা এক জায়গায় থামে। ব্যাগ থেকে Karim নিজে জিনিস বের করতে পারে। **Context থেকে Claude কিছু বের করতে পারে না।** কী থাকবে আর কী যাবে, সেটা ঠিক করে **আপনার code** (বা আপনার চালু করা API-এর সুবিধা)।

*In English: the context window is a fixed bag; the system prompt, tools and messages are small items, tool results are the bulky blankets that fill it in an agent chat, and context rot is the ticket lost under them; your code, not Claude, decides what stays.*

### কী কী জায়গা নেয় · What counts toward the window

Docs অনুযায়ী context window-এ গোনা হয়:

| জিনিস | লম্বা chat-এ কী হয় |
|---|---|
| System prompt, tool definition | **প্রতি request-এ একই,** বাড়ে না |
| Customer আর HaatBot-এর message | প্রতি turn-এ একটু করে বাড়ে |
| **Tool result** | **সবচেয়ে দ্রুত বাড়ে।** বড় result একাই হাজার হাজার token |
| ছবি আর PDF | একবার ঢুকলে প্রতি turn-এ আবার গোনা হয় |
| আগের turn-এর thinking block | **এখনকার model-এ (যেমন Sonnet 4.6 আর পরে, Haiku 5.5) default-এ রাখা হয়,** তাই গোনা হয় |
| নতুন উত্তর, thinking সহ | `max_tokens`-এর ভেতরে, একই বাজেট থেকে |

দুটো জিনিস প্রায়ই ভুল বোঝা হয়:

1. **Cache করা অংশও জায়গা নেয়।** Prompt caching **টাকা আর সময়** বাঁচায়, **জায়গা না।** Cache থেকে পড়া system prompt-ও window-এর ভেতরে।
2. **পুরোনো thinking block ফেলে দেওয়া হয় না।** পুরোনো model-এ (যেমন Haiku 4.5) আগের turn-এর thinking পরের request-এ বাদ পড়ত। এখনকার model-এ সেগুলো থাকে, আর জায়গা নেয়। (কীভাবে সরাতে হয়, Chapter 3-এ।)

*In English: the window holds the system prompt, tools, every message, tool results, images and PDFs, the reply, and, on current models, the thinking blocks kept from earlier turns; cached prefixes still take room, because caching saves money and time, not space.*

### প্রতি turn-এ মাপুন · Read the real size every turn

Post #01-এ আমরা পাঠানোর **আগে** `count_tokens` দিয়ে গুনেছি। লম্বা chat-এ আরও সহজ পথ আছে: **প্রতিটা উত্তরের `usage` পড়া।** কিন্তু একটা ফাঁদ আছে।

Caching চালু থাকলে `usage.input_tokens` শুধু **cache-এর বাইরের অংশ।** পুরো input-এর মাপ তিনটা যোগ করে:

> **context-এর input = `input_tokens` + `cache_creation_input_tokens` + `cache_read_input_tokens`**

আরেকটা কারণে নিজে মাপা জরুরি: **এখনকার model নিজের বাকি বাজেট জানে না।** Docs অনুযায়ী শুধু Sonnet 4.5 আর Haiku 4.5 প্রতি tool call-এর পরে "কত token বাকি" জানতে পারত। HaatBot-এর `claude-sonnet-5-5` পায় না। **হিসাব রাখার দায় আপনার code-এর।**

Post #04-এর loop-এ প্রতিটা response-এর পরে একটা মাপ যোগ করি:

```python
# haatbot/budget.py
WORK_BUDGET = 150_000


def context_size(usage):
    return (
        usage.input_tokens
        + (usage.cache_creation_input_tokens or 0)
        + (usage.cache_read_input_tokens or 0)
    )


def check_budget(response):
    used = context_size(response.usage) + response.usage.output_tokens
    print(f"{used:,} tokens in context")
    return used > WORK_BUDGET
```

```python
# haatbot/loop.py (changed parts)
from budget import check_budget


def ask(question, messages):
    messages.append({"role": "user", "content": question})
    for _ in range(MAX_ROUNDS):
        response = client.messages.create(
            model="claude-sonnet-5-5",
            max_tokens=16000,
            system=SYSTEM,
            tools=TOOLS,
            messages=messages,
        )
        if check_budget(response):
            print("working budget ছাড়িয়েছে: পুরোনো অংশ ছোট করুন")
        messages.append({"role": "assistant", "content": response.content})
        # ... বাকিটা post #04-এর মতোই
```

`ask` এখন পুরো chat-এর `messages` list নেয়, যাতে একই customer-এর পরের প্রশ্নেও আগের ইতিহাস থাকে। লম্বা chat ঠিক এভাবেই বড় হয়।

একটা লম্বা ঈদের chat-এ এরকম কিছু আসতে পারে:

```text
4,210 tokens in context
9,875 tokens in context
61,340 tokens in context
152,906 tokens in context
working budget ছাড়িয়েছে: পুরোনো অংশ ছোট করুন
```

- **`context_size`:** তিনটা input field যোগ। `or 0` কারণ caching না থাকলে cache field খালি আসতে পারে।
- **`+ output_tokens`:** এই উত্তরও পরের turn-এ input হয়ে ফিরবে, তাই এখনই গুনে রাখি।
- **9,875 থেকে 61,340-এ লাফ:** মাঝের ধাপগুলোতে order-এর পুরো ইতিহাস আনা tool result। কম্বল।

*In English: with caching on, `input_tokens` is only the uncached part, so the real input size is `input_tokens + cache_creation_input_tokens + cache_read_input_tokens`; current models are not told their remaining budget, so HaatBot measures it after every response.*

### আসল বাজেট 1M না · Set a working budget

`claude-sonnet-5-5`-এর window 1M token। তাহলে 150,000-এ থামব কেন?

- **Context rot:** সীমার অনেক আগেই recall কমতে শুরু করে। Customer-এর বলা order নম্বর হারানো 900K-এ না, অনেক আগে ঘটে।
- **খরচ:** প্রতি turn-এ পুরো context আবার input হিসেবে যায়। Context দ্বিগুণ মানে প্রতি turn-এর input খরচও প্রায় দ্বিগুণ। Haiku 5.5-এ 100,000 token-এর বেশি prompt-এর দাম আরও বেশি।
- **গতি:** বড় input পড়তে সময় লাগে।

তাই **working budget** একটা দলের নিজের ঠিক করা সংখ্যা, docs-এর না। HaatBot-এর দল নিজেদের eval-এ দেখেছে, 150,000-এর পরে order নম্বর ভুলে যাওয়া বাড়ে। আপনার app-এ সংখ্যাটা আলাদা হতে পারে। **সংখ্যা ঠিক করুন মেপে, অনুমানে না।**

Budget ছাড়ালে কী করবেন, তার চারটা পথ, এই post-এর বাকি chapter:

| সমস্যা | উপায় | Chapter |
|---|---|---|
| পুরোনো কথাবার্তা জমে গেছে | **Compaction:** পুরোনো অংশের সারাংশ রেখে বাকিটা বাদ | 2 |
| পুরোনো tool result জায়গা খাচ্ছে | **Clearing:** পুরোনো result সরিয়ে দেওয়া | 3 |
| একটা কাজ অনেক পড়াশোনা চায় | **Subagent:** আলাদা context-এ কাজ, ফেরে শুধু ছোট report | 4 |
| তথ্য পরের session-এও লাগবে | **Memory:** chat-এর বাইরে file-এ রাখা | 5 |

<figure class="diagram">
<svg viewBox="0 0 560 165" role="img" aria-label="A context bar from 0 to 1M tokens: a working budget line at 150K marks where HaatBot acts; recall already starts to drop well before the 1M limit">
<defs><marker id="cdf06-arrow2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<text class="start" x="10" y="25">context in one chat</text>
<rect class="node down" x="10" y="45" width="90" height="40" rx="6"/><text x="55" y="65">used</text>
<rect class="node skip" x="100" y="45" width="450" height="40" rx="6"/><text x="325" y="65">free room</text>
<path class="edge" d="M90 35 L90 100"/>
<text class="note" x="90" y="118">150K: act here</text>
<text class="note" x="530" y="118">1M</text>
<path class="arrow" d="M200 145 L480 145" marker-end="url(#cdf06-arrow2)"/>
<text class="note" x="340" y="135">recall drops as context grows</text>
</svg>
<figcaption>HaatBot acts at its own working budget, long before the 1M limit, because recall drops as context grows. HaatBot নিজের working budget-এ ব্যবস্থা নেয়, 1M সীমার অনেক আগে, কারণ context বাড়লে recall কমে।</figcaption>
</figure>

*In English: because recall drops as context grows, and every turn resends and re-bills the whole context, set a working budget from your own evals well below the window, and act when you pass it with compaction, clearing, subagents or memory.*

> [!WARNING]
> **Exam trap:** `usage.input_tokens`-কে পুরো context-এর মাপ ধরা। **Caching চালু থাকলে এটা শুধু cache-এর বাইরের অংশ,** তিন field যোগ করতে হয়। আরেকটা ফাঁদ: "prompt caching context-এর জায়গা বাঁচায়"। **বাঁচায় না,** cache করা অংশও window-এ থাকে। আর "window 1M, তাই 900K পর্যন্ত চিন্তা নেই" ভুল: **context rot আগেই শুরু হয়।**

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **মান:** লম্বা chat-এ HaatBot যদি শুরুর কথা ভুলে যায়, customer একই কথা বারবার বলে বিরক্ত হয়।
- **খরচ:** context না মাপলে ঈদের ভিড়ে বিল কেন লাফ দিল বোঝা যায় না।
- **সঠিক উপায় বাছা:** কোন সমস্যায় compaction, কোনটায় clearing, এটা পরীক্ষার প্রিয় প্রশ্ন।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. লম্বা agent chat-এ সাধারণত কোন জিনিস context সবচেয়ে দ্রুত ভরে?</summary>

**Tool result।** System prompt আর tool definition একই থাকে, message ছোট, কিন্তু প্রতিটা tool call নতুন, প্রায়ই বড় result আনে।

</details>

<details class="quiz">
<summary>২. Caching চালু থাকলে context-এর পুরো input মাপ কীভাবে পাবেন?</summary>

**`input_tokens + cache_creation_input_tokens + cache_read_input_tokens`।** `input_tokens` একা শুধু cache-এর বাইরের অংশ।

</details>

<details class="quiz">
<summary>৩. 1M window থাকতে working budget কেন অনেক কম রাখা হয়?</summary>

**Context rot:** context বাড়লে accuracy আর recall কমে। সাথে প্রতি turn-এর খরচ আর গতিও খারাপ হয়।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. HaatBot's dashboard logs `usage.input_tokens` per turn to watch context size. In long chats it shows only about 3,000 tokens, yet the token bill keeps rising and HaatBot forgets early details. Why is the dashboard wrong, and how would you fix it?</summary>

**কেন ভুল:** HaatBot prompt caching ব্যবহার করে। তখন **`input_tokens` শুধু cache-এর বাইরের অংশ।** Chat-এর আগের সব অংশ আসে `cache_read_input_tokens`-এ, আর নতুন লেখা cache-এ যায় `cache_creation_input_tokens`-এ। Dashboard আসল মাপের ছোট একটা টুকরো দেখাচ্ছে।

**সমাধান:**

1. Context-এর মাপ হিসেবে **তিনটা field যোগ করে** log করুন।
2. চাইলে এই উত্তরের `output_tokens`-ও যোগ করুন, কারণ সেটা পরের turn-এ input হবে।
3. এই মোটের উপর একটা **working budget** বসান, আর ছাড়ালে ব্যবস্থা নিন (compaction বা clearing)।

</details>

<details class="quiz">
<summary>Scenario ২. A teammate says: "Sonnet 5.5 has a 1M window, so we never need to manage context in HaatBot. Claude will tell us when it runs low." Point out the two mistakes.</summary>

**ভুল ১: "1M আছে, তাই চিন্তা নেই"।** Docs বলে token বাড়লে accuracy আর recall কমে, একে বলে **context rot।** সমস্যা সীমার অনেক আগেই শুরু হয়। সাথে প্রতি turn-এ পুরো context আবার বিল হয়।

**ভুল ২: "Claude জানাবে"।** এখনকার model **নিজের বাকি বাজেট জানে না।** শুধু Sonnet 4.5 আর Haiku 4.5 এই তথ্য পেত। তাই **code-কেই প্রতি turn-এ মাপতে হবে,** আর নিজের working budget-এ ব্যবস্থা নিতে হবে।

</details>

#### MCQ

**MCQ ১.** In a long HaatBot chat with many tool calls, what usually grows the context fastest?

- **A.** The system prompt
- **B.** The tool definitions
- **C.** Tool results
- **D.** The model name

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** প্রতিটা tool call নতুন result আনে, আর সেগুলো প্রায়ই বড়। A আর B প্রতি request-এ একই থাকে, বাড়ে না। D context-এর অংশই না।

</details>

**MCQ ২.** A response with caching on reports `input_tokens: 3,000`, `cache_creation_input_tokens: 2,000` and `cache_read_input_tokens: 95,000`. How big was the input?

- **A.** 3,000
- **B.** 5,000
- **C.** 98,000
- **D.** 100,000

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** তিনটা যোগ: 3,000 + 2,000 + 95,000 = **100,000।** A শুধু cache-এর বাইরের অংশ। B cache read বাদ দেয়। C cache creation বাদ দেয় (3,000 + 95,000)।

</details>

**MCQ ৩.** Which statement about prompt caching and the context window is true?

- **A.** Cached tokens do not count toward the context window
- **B.** Cached tokens still take room in the window; caching saves money and time
- **C.** Caching doubles the window size
- **D.** Cached tokens count only on the first request

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Cache থেকে পড়া অংশও Claude দেখে, তাই window-এর ভেতরে। A উল্টো কথা বলে। C বানানো দাবি। D ভুল, প্রতি request-এ গোনা হয়।

</details>

**MCQ ৪.** Which of these is NOT counted in the context window of a request to `claude-sonnet-5-5`?

- **A.** Tool definitions
- **B.** Thinking blocks kept from earlier turns
- **C.** An image sent three turns ago and still in the history
- **D.** A message from a different customer's chat that is not in this request

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** শুধু এই request-এ যা পাঠানো হয়েছে তা-ই গোনা হয়। API আগের কিছু মনে রাখে না, অন্য chat তো দূরের কথা। A গোনা হয়। B এখনকার model-এ default-এ রাখা হয়, তাই গোনা হয়। C history-তে থাকা পর্যন্ত প্রতিবার গোনা হয়।

</details>

**MCQ ৫.** Why should HaatBot track its own context size every turn?

- **A.** Current models such as Sonnet 5.5 are not told their remaining token budget
- **B.** The API rejects any request over 150,000 tokens
- **C.** `count_tokens` is not available for Sonnet 5.5
- **D.** `usage` is returned only when streaming

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** বাকি বাজেটের খবর শুধু Sonnet 4.5 আর Haiku 4.5 পেত, এখনকার model পায় না। B ভুল, 150,000 HaatBot-এর নিজের ঠিক করা সংখ্যা, API-র সীমা না। C ভুল, সব active model-এ `count_tokens` চলে। D ভুল, `usage` সাধারণ response-এও আসে।

</details>

**MCQ ৬.** HaatBot's chats start to lose early details at about 150,000 tokens, far below the 1M window. What explains this?

- **A.** A bug in the tokenizer
- **B.** Context rot: recall drops as the token count grows
- **C.** The `max_tokens` value is too low
- **D.** The window is really 150,000 tokens

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Docs বলে token বাড়ার সাথে accuracy আর recall কমে। A-র কোনো প্রমাণ নেই। C শুধু উত্তরের দৈর্ঘ্য ঠিক করে, পুরোনো তথ্য মনে রাখা না। D ভুল, Sonnet 5.5-এর window 1M।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - লম্বা agent chat-এ **tool result সবচেয়ে দ্রুত** context ভরে।
> - **আসল input = `input_tokens` + cache creation + cache read।**
> - **Caching টাকা বাঁচায়, জায়গা না।** এখনকার model-এ পুরোনো thinking-ও জায়গা নেয়।
> - **Model নিজের বাকি বাজেট জানে না,** code প্রতি turn-এ মাপে।
> - **Context rot আগেই শুরু হয়:** working budget মেপে ঠিক করুন, সেখানে ব্যবস্থা নিন।

## 2. Compaction · পুরোনো কথার সারাংশ

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** compaction কী, Claude-কে দিয়ে কীভাবে পুরোনো কথার সারাংশ লেখাতে হয়, সারাংশের পরে history কীভাবে সাজাতে হয়, token-এর একটা সীমায় নিজে থেকে compaction কীভাবে চালু করতে হয়, আর সারাংশে কী হারিয়ে যায়।
>
> **In short:** Compaction replaces the older turns of a chat with a summary that Claude writes on the server. Ask for it with `compaction={"type": "summarize"}` under the `compact-2026-09-04` beta; the reply stops with `stop_reason: "compaction"` and holds one signed `compaction` block. Put that block first, drop the messages it summarizes, and send it back unchanged. Say in `instructions` what must survive, because images, documents and details you did not ask for can be lost.

### শিফট বদলের চিরকুট · The handover note

Haat-এর গুদামে দিনের shift চালায় Nusrat। রাত ৮টায় সে বাড়ি যায়, রাতের shift নেয় Jamal। Nusrat সারাদিনের সব রসিদ Jamal-এর হাতে তুলে দেয় না। সে **এক পাতার চিরকুট** লেখে:

- HB-1042 এখনো পৌঁছায়নি, customer দুবার ফোন করেছে।
- Rahim ভাইকে ৳২৫০ ফেরতের কথা দেওয়া হয়েছে।
- কাল সকালে ডিমের নতুন চালান আসবে।

Jamal চিরকুট পড়েই কাজ শুরু করে। রসিদের স্তূপ লাগে না।

**Compaction ঠিক এই চিরকুট।** Chat লম্বা হলে Claude পুরোনো turn-গুলোর **সারাংশ** লেখে। পরের request-এ পুরোনো turn-এর জায়গায় যায় শুধু সারাংশ। Context ছোট হয়, কিন্তু কাজের কথা থাকে।

চিরকুটের ভালো-মন্দ নির্ভর করে **কী লেখা হলো** তার উপর। Nusrat যদি ৳২৫০-এর কথা লিখতে ভুলে যায়, Jamal সেটা জানবেই না। সারাংশেও তাই।

*In English: compaction is a shift handover note: Claude summarizes the older turns, and the next request carries the summary in place of them; the chat shrinks, but only what the summary kept survives.*

### সারাংশ চাওয়া · Ask for a summary

Compaction এখন **beta।** Customer-এর পুরো উত্তর দেওয়া শেষ হলে, পরের প্রশ্নের আগে, HaatBot সারাংশ চায়:

```python
# haatbot/compact.py
import anthropic

client = anthropic.Anthropic()

SUMMARY_RULES = (
    "Haat-এর support chat-এর সারাংশ লেখো। প্রতিটা order নম্বর, "
    "customer-কে দেওয়া প্রতিশ্রুতি (refund, ফেরত, delivery-র সময়), "
    "আর এখনো খোলা প্রশ্ন অবশ্যই রাখো। কোনো tool call করবে না।"
)


def compact(messages):
    response = client.beta.messages.create(
        model="claude-sonnet-5-5",
        max_tokens=16000,
        betas=["compact-2026-09-04"],
        messages=messages,
        compaction={"type": "summarize", "instructions": SUMMARY_RULES},
    )
    if response.stop_reason != "compaction":
        raise RuntimeError(f"No summary: stop_reason={response.stop_reason}")
    return [{"role": "assistant", "content": response.content}]
```

- **`betas=["compact-2026-09-04"]`:** compaction চালু করার beta header। তাই `client.beta.messages`।
- **`compaction={"type": "summarize"}`:** "এই chat-এর সারাংশ লেখো"।
- **`instructions`:** default prompt-এর **পুরো জায়গা নেয়।** এখানে বলে দিন কী কিছুতেই বাদ যাবে না। HaatBot-এর জন্য: order নম্বর, প্রতিশ্রুতি, খোলা প্রশ্ন।
- **`max_tokens`:** পুরো call-এর সীমা, thinking সহ। কম হলে সারাংশ আসে না, তাই জায়গা রাখুন।
- **`stop_reason`:** সফল হলে `"compaction"`। অন্য কিছু (যেমন `"max_tokens"`) মানে সারাংশ নেই।

উত্তরে কোনো text block থাকে না। থাকে **একটাই `compaction` block:**

```json
{
  "content": [
    {"type": "compaction", "content": "Summary of the conversation: ...", "signature": "EuYBCkQY..."}
  ],
  "stop_reason": "compaction",
  "usage": {
    "input_tokens": 0,
    "output_tokens": 0,
    "iterations": [{"type": "compaction", "input_tokens": 144, "output_tokens": 276}]
  }
}
```

খেয়াল করুন, উপরের `input_tokens` আর `output_tokens` **0**। সারাংশ লেখার খরচ থাকে **`usage.iterations`-এ।** মোট খরচ জানতে iterations যোগ করুন।

Chat-এর loop-এ এটা বসাই। Chapter 1-এর `ask` এখন উত্তরের সাথে budget ছাড়িয়েছে কি না সেটাও ফেরত দেয়:

```python
# haatbot/chat.py
from compact import compact
from loop import ask

messages = []
while True:
    reply, over_budget = ask(input("Customer: "), messages)
    print("HaatBot:", reply)
    if over_budget:
        messages[:] = compact(messages)
```

*In English: under the `compact-2026-09-04` beta, send `compaction={"type": "summarize", "instructions": ...}` after a complete reply; success returns `stop_reason: "compaction"` and a single signed `compaction` block, and the cost shows in `usage.iterations`, not the top-level usage.*

### সারাংশের পরে history · Rebuild the history

সারাংশ হাতে পেলে history-র নিয়ম কড়া:

1. **Block-টা `messages`-এর একদম প্রথমে।** উপরের `compact` ঠিক এটাই ফেরত দেয়: assistant-এর একটা message, ভেতরে শুধু block।
2. **সারাংশ করা পুরোনো message বাদ দিন।** রেখে দিলে API `400 compaction_block_misplaced` দেয়।
3. **Block যেমন এসেছে তেমনই পাঠান,** `signature` সহ। Text বদলালে বা ছাঁটলে request বাতিল হয়।
4. **পরের প্রতিটা request-এ ঠিক একটা `compaction` block,** আর একই beta header। তাই HaatBot-এর মূল loop-ও এখন `client.beta.messages.create(..., betas=["compact-2026-09-04"])` ডাকে।
5. **সারাংশের পরের turn-গুলো** block-এর পরে স্বাভাবিকভাবে যোগ হয়।

আবার লম্বা হলে আবার `compaction` পাঠান। নতুন সারাংশ **পুরোনো সারাংশ আর তার পরের সব কথা** মিলিয়ে লেখা হয়।

দুটো জিনিস একসাথে চলে না:

- **একই request-এ `context_management`** (Chapter 3-এর clearing) আর on-demand compaction।
- **Tool call-এর result না দিয়ে compaction।** শেষ assistant turn tool call-এ থামলে আগে result পাঠান। HaatBot পুরো উত্তরের পরে compact করে, তাই এই সমস্যা নেই।

<figure class="diagram">
<svg viewBox="0 0 560 190" role="img" aria-label="Turns 1 to 40 go into compaction, which returns one signed summary block; the new history is the summary block followed by turn 41">
<defs><marker id="cdf06-arrow3" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node skip" x="10" y="20" width="150" height="36" rx="6"/><text x="85" y="38">turn 1</text>
<rect class="node skip" x="10" y="64" width="150" height="36" rx="6"/><text x="85" y="82">...</text>
<rect class="node skip" x="10" y="108" width="150" height="36" rx="6"/><text x="85" y="126">turn 40</text>
<path class="arrow" d="M165 82 L215 82" marker-end="url(#cdf06-arrow3)"/>
<rect class="node down" x="220" y="60" width="130" height="45" rx="8"/><text x="285" y="82">compaction</text>
<text class="note" x="285" y="128">one signed block</text>
<path class="arrow" d="M355 82 L405 82" marker-end="url(#cdf06-arrow3)"/>
<rect class="node up" x="410" y="40" width="140" height="36" rx="6"/><text x="480" y="58">summary</text>
<rect class="node" x="410" y="88" width="140" height="36" rx="6"/><text x="480" y="106">turn 41</text>
<text class="note" x="85" y="170">old history</text>
<text class="note" x="480" y="170">new history</text>
</svg>
<figcaption>Forty old turns become one signed summary block, and the chat continues after it. চল্লিশটা পুরোনো turn একটা signed সারাংশ block হয়ে যায়, আর chat তার পর থেকে চলে।</figcaption>
</figure>

*In English: put the compaction block first, drop the messages it replaced, send it back byte for byte with its signature on every later request under the same beta header, and never mix on-demand compaction with `context_management` in one request.*

### নিজে থেকে compaction · Compaction at a threshold

প্রতিবার নিজে মাপার বদলে API-কে বলতে পারেন: **"input এত token ছাড়ালে নিজেই সারাংশ করো"।** এটা আলাদা একটা beta, আর `context_management`-এর ভেতরে বসে:

```python
# haatbot/loop.py (threshold version)
response = client.beta.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=16000,
    betas=["compact-2026-01-12"],
    system=SYSTEM,
    tools=TOOLS,
    messages=messages,
    context_management={
        "edits": [
            {
                "type": "compact_20260112",
                "trigger": {"type": "input_tokens", "value": 150000},
                "instructions": SUMMARY_RULES,
            }
        ]
    },
)
messages.append({"role": "assistant", "content": response.content})
```

- **`trigger`:** default 150,000 input token, **সর্বনিম্ন 50,000।**
- **উত্তরের প্রথম block হয় `compaction`,** তারপর স্বাভাবিক উত্তর। পরের request-এ block-এর আগের অংশ API নিজেই বাদ দেয়।
- **`pause_after_compaction: true`:** সারাংশের পরে থামে (`stop_reason: "compaction"`), যাতে আপনি নিজে শেষের কয়েকটা turn রেখে history সাজাতে পারেন।

| | On demand | Threshold |
|---|---|---|
| Beta header | `compact-2026-09-04` | `compact-2026-01-12` |
| কোথায় বসে | top-level `compaction` | `context_management.edits` |
| কখন চলে | আপনি চাইলে | input `trigger` ছাড়ালে |
| কে মাপে | আপনার code | API |

Docs বলে, **বেশিরভাগ কাজে on-demand সহজ আর যথেষ্ট।** HaatBot-এর working budget আগে থেকেই আছে (Chapter 1), তাই সে on-demand রাখে।

*In English: threshold compaction (`compact_20260112` in `context_management.edits`, beta `compact-2026-01-12`) lets the API summarize once input passes `trigger`, default 150,000 and at least 50,000; on demand is the simpler default when your code already measures the budget.*

### সারাংশে কী হারায় · What a summary loses

সারাংশ মানেই কিছু বাদ পড়া। Docs অনুযায়ী সারাংশ করা অংশ থেকে:

- **ছবি, PDF আর অন্য document চলে যায়।** Post #05-এর ভাঙা ডিমের ছবি সারাংশের পরে আর থাকে না, শুধু সারাংশে যা লেখা হয়েছে।
- **Custom `instructions` দিলে** Sonnet 5.5-এর মতো model-এ সারাংশ শুধু দৃশ্যমান কথা দেখে। যে তথ্য শুধু আগের thinking-এ ছিল, সেটা হারায়।
- **যা আপনি চাননি,** সেটা থাকবে এমন নিশ্চয়তা নেই।

তাই `instructions`-এ নির্দিষ্ট করে বলুন কী থাকবে: order নম্বর, টাকার অঙ্ক, প্রতিশ্রুতি, খোলা প্রশ্ন। আর যা কোনোভাবেই হারানো যাবে না (যেমন return ticket), সেটা **chat-এর বাইরেও** রাখুন: database-এ, বা Chapter 5-এর memory-তে।

*In English: summarized images, PDFs and documents are gone, custom instructions see only the visible chat on current models, and anything you did not ask the summary to keep may vanish; list the must-keep facts in `instructions` and store critical ones outside the chat.*

> [!WARNING]
> **Exam trap:** compaction block পেয়ে **পুরোনো message-এর শেষে জুড়ে দেওয়া।** নিয়ম উল্টো: **block প্রথমে, সারাংশ করা message বাদ,** নইলে `compaction_block_misplaced`। আরেকটা ফাঁদ: block-এর text "সুন্দর" করতে edit করা। **Signature ভাঙে, request বাতিল হয়।** আর summary call-এ `usage.input_tokens: 0` দেখে "compaction ফ্রি" ভাবা ভুল: **খরচ `usage.iterations`-এ।**

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **লম্বা chat চলতে থাকে:** ঈদের এক ঘণ্টার chat-এও HaatBot শুরুর order নম্বর মনে রাখে, কারণ সারাংশে সেটা আছে।
- **খরচ কমে:** ১৫০K-এর বদলে কয়েক হাজার token-এর সারাংশ প্রতি turn-এ যায়।
- **ভুল সারাংশ = ভুলে যাওয়া প্রতিশ্রুতি:** `instructions` ঠিক না করলে customer-কে দেওয়া refund-এর কথা হারাতে পারে।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. On-demand compaction সফল হলে `stop_reason` কী হয়, আর উত্তরে কী থাকে?</summary>

**`stop_reason: "compaction"`,** আর content-এ **একটাই `compaction` block** (সারাংশ আর `signature`)। কোনো text block থাকে না।

</details>

<details class="quiz">
<summary>২. সারাংশ পাওয়ার পরে পরের request-এর `messages` কীভাবে সাজাবেন?</summary>

**Compaction block প্রথমে,** যেমন এসেছে তেমনই। সারাংশ করা পুরোনো message **বাদ।** তারপর নতুন turn। একই beta header রাখুন।

</details>

<details class="quiz">
<summary>৩. `instructions` কেন দেবেন?</summary>

Default prompt-এর জায়গায় **আপনার নিয়ম** বসাতে, যাতে order নম্বর, প্রতিশ্রুতি আর খোলা প্রশ্নের মতো দরকারি জিনিস সারাংশে **নিশ্চিতভাবে থাকে।**

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. After HaatBot compacts a long Eid chat, the customer asks about "the ৳250 refund you promised earlier". HaatBot has no idea what they mean. The team used `compaction={"type": "summarize"}` with no other options. What went wrong, and how do you fix it?</summary>

**কী হয়েছে:** default সারাংশ নিজের মতো বেছে নিয়েছে কী রাখবে। ৳২৫০ ফেরতের প্রতিশ্রুতি **সারাংশে ওঠেনি,** আর আসল message বাদ পড়ে গেছে। তাই HaatBot আর জানে না।

**সমাধান:**

1. **`instructions` দিন:** "প্রতিটা order নম্বর, টাকার অঙ্ক, refund বা ফেরতের প্রতিশ্রুতি আর খোলা প্রশ্ন অবশ্যই রাখো।"
2. যে প্রতিশ্রুতি টাকার সাথে জড়িত, সেটা **chat-এর বাইরেও** রাখুন: database-এ ticket, বা memory-তে।
3. কয়েকটা লম্বা chat-এ compaction চালিয়ে eval করুন: দরকারি তথ্য সারাংশে থাকছে কি না।

</details>

<details class="quiz">
<summary>Scenario ২. A developer appends the returned compaction block to the end of the existing message list and gets `400 compaction_block_misplaced`. They then copy only the summary text into a new user message, and the API rejects the next request for a different reason. What should they do?</summary>

**প্রথম ভুল:** block **শেষে** জোড়া হয়েছে, আর পুরোনো message রয়ে গেছে। নিয়ম হলো **block প্রথমে, সারাংশ করা message বাদ।**

**দ্বিতীয় ভুল:** শুধু text কপি করা। Block-এর **`signature`** আছে, আর পরের request-এ **ঠিক একটা `compaction` block** লাগে, যেমন এসেছে তেমন।

**ঠিক পথ:** `messages = [{"role": "assistant", "content": response.content}]`, তারপর নতুন turn যোগ। পরের সব request-এ `compact-2026-09-04` beta header রাখুন।

</details>

#### MCQ

**MCQ ১.** A request sends `compaction={"type": "summarize"}` and succeeds. What is `stop_reason`?

- **A.** `"end_turn"`
- **B.** `"compaction"`
- **C.** `"max_tokens"`
- **D.** `"pause_turn"`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** সফল on-demand compaction `"compaction"`-এ থামে, সাথে একটা compaction block। A স্বাভাবিক উত্তরের জন্য। C মানে `max_tokens` কম ছিল, সারাংশ আসেনি। D অন্য কাজের (server tool) থামার কারণ।

</details>

**MCQ ২.** What should the next request's `messages` look like after a successful compaction?

- **A.** The full old history, then the compaction block
- **B.** The compaction block first, unchanged, with the summarized messages removed
- **C.** The summary text pasted into a new user message
- **D.** Only the newest user message, with no summary

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Block প্রথমে, signature সহ, পুরোনো অংশ বাদ। A দিলে `compaction_block_misplaced`। C signature হারায়, block-ও থাকে না। D সারাংশটাই ফেলে দেয়, তাহলে compaction-এর মানে নেই।

</details>

**MCQ ৩.** An invoice PDF was sent at turn 5. After compaction, HaatBot cannot read it any more. Why?

- **A.** A bug in the Files API
- **B.** Images and documents in the summarized messages are gone; only what the summary says remains
- **C.** PDFs never count toward context
- **D.** The cache expired

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** সারাংশ করা অংশের ছবি আর document চলে যায়। দরকার হলে আবার পাঠাতে হয়। A-র প্রমাণ নেই। C ভুল, PDF context-এ গোনা হয়। D cache খরচ ঠিক করে, কী থাকবে তা না।

</details>

**MCQ ৪.** How do you make the API compact automatically once input passes a token count?

- **A.** `compaction={"type": "summarize"}` on every request
- **B.** Add `{"type": "compact_20260112", "trigger": {...}}` to `context_management.edits` with the `compact-2026-01-12` beta
- **C.** Lower `max_tokens`
- **D.** Use `clear_tool_uses_20250919`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Threshold compaction `context_management`-এ বসে, `trigger` ছাড়ালে চলে। A প্রতিবার সারাংশ চায়, সীমা দেখে না। C শুধু উত্তর ছোট করে। D tool result সরায়, সারাংশ লেখে না।

</details>

**MCQ ৫.** A compaction call reports `usage.input_tokens: 0` and `usage.output_tokens: 0`. What is true?

- **A.** Compaction is free
- **B.** The cost of writing the summary is reported in `usage.iterations`
- **C.** The summary failed
- **D.** The tokens are in `cache_read_input_tokens`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** সারাংশের খরচ `type: "compaction"` iteration হিসেবে আসে, মোট পেতে iterations যোগ করুন। A ভুল, খরচ আছে। C ভুল, ব্যর্থতা বোঝা যায় `stop_reason` দেখে। D cache field সারাংশের খরচ দেখায় না।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **Compaction = পুরোনো turn-এর জায়গায় Claude-এর লেখা সারাংশ।**
> - On demand: **`compaction={"type": "summarize"}`,** beta `compact-2026-09-04`, থামে `"compaction"`-এ।
> - **Block প্রথমে, অপরিবর্তিত, পুরোনো অংশ বাদ,** প্রতিটা পরের request-এ।
> - **`instructions`-এ লিখুন কী থাকবে।** ছবি আর document সারাংশে হারায়।
> - Threshold: **`compact_20260112`,** trigger default 150K, সর্বনিম্ন 50K।

## 3. Clearing · পুরোনো tool result সরানো

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** context editing কী, পুরোনো tool result কীভাবে server-এ সরানো যায়, `trigger`, `keep`, `clear_at_least` আর `exclude_tools` কী করে, পুরোনো thinking কীভাবে সরাতে হয়, আর clearing কেন cache ভাঙে।
>
> **In short:** Context editing clears old content on the server before Claude reads the request. `clear_tool_uses_20250919` removes old tool results once input passes `trigger`, keeping the newest `keep` tool uses; `clear_thinking_20251015` removes old thinking. Your own `messages` list is never changed. Clearing breaks the cached prefix, so use `clear_at_least` to make each clear worth it, and `exclude_tools` for results that must stay.

### Rider-এর পকেটের slip · The rider's pocket

Jamal বিকেলে Haat-এর delivery-তে বের হয়। প্রতিটা বাড়ির জন্য একটা **delivery slip।** দশটা delivery শেষে পকেট slip-এ ভরা।

Jamal কী করে? **পৌঁছে দেওয়া slip ফেলে দেয়, শেষের তিনটা রাখে,** কারণ সেগুলো নিয়ে customer এখনো ফোন করতে পারে। আর **return-এর slip কখনো ফেলে না,** কারণ ফেরতের টাকা ওটা দিয়েই মেলানো হয়।

**Clearing ঠিক এই কাজ।** Chat-এর কথাবার্তা ছোট, কিন্তু tool result (Chapter 1-এর কম্বল) জমে গেছে। Compaction পুরো chat-এর সারাংশ লেখে। **Clearing শুধু পুরোনো tool result সরায়,** কথাবার্তা যেমন আছে তেমন রাখে।

*In English: clearing is the rider throwing away old delivery slips while keeping the latest few and every return slip; compaction summarizes the whole chat, clearing only removes old tool results.*

### পুরোনো tool result সরানো · Clear old tool results

Context editing-ও **beta।** HaatBot-এর loop-এ:

```python
# haatbot/loop.py (changed parts)
CLEAR_OLD_RESULTS = {
    "edits": [
        {
            "type": "clear_tool_uses_20250919",
            "trigger": {"type": "input_tokens", "value": 60000},
            "keep": {"type": "tool_uses", "value": 3},
            "clear_at_least": {"type": "input_tokens", "value": 10000},
            "exclude_tools": ["create_return"],
        }
    ]
}

response = client.beta.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=16000,
    betas=["context-management-2025-06-27"],
    system=SYSTEM,
    tools=TOOLS,
    messages=messages,
    context_management=CLEAR_OLD_RESULTS,
)
for edit in response.context_management.applied_edits:
    print(f"{edit.type}: {edit.cleared_input_tokens:,} tokens cleared")
```

| Field | মানে | HaatBot-এর মান |
|---|---|---|
| `trigger` | input এত token ছাড়ালে clearing শুরু | 60,000 (default 100,000) |
| `keep` | **শেষের এতগুলো** tool use রাখো | 3 (default 3) |
| `clear_at_least` | সরালে **অন্তত** এত token সরাও | 10,000 |
| `exclude_tools` | এই tool-এর result **কখনো** সরাবে না | `create_return` |
| `clear_tool_inputs` | `true` হলে tool call-এর input-ও সরায় | default `false` |

- **`exclude_tools: ["create_return"]`:** Jamal-এর return slip। Return ticket নম্বর পুরো chat জুড়ে দরকার।
- **`applied_edits`:** এই request-এ কী সরানো হলো, কত token। কিছু না সরালে তালিকা খালি।

*In English: under the `context-management-2025-06-27` beta, `clear_tool_uses_20250919` clears old tool results once input passes `trigger`, keeps the newest `keep` tool uses, never touches tools in `exclude_tools`, and reports what it did in `context_management.applied_edits`.*

### আপনার history বদলায় না · Your history stays whole

Clearing-এর সবচেয়ে বড় পার্থক্য: **এটা server-এ হয়।** Docs বলে, আপনার app পুরো, অপরিবর্তিত history রাখে।

মানে:

- HaatBot-এর `messages` list-এ **সব tool result থেকেই যায়।**
- প্রতিটা request-এ API **নতুন করে** দেখে `trigger` ছাড়িয়েছে কি না, আর Claude-এর কাছে পাঠানোর আগে সরায়।
- Compaction-এর মতো history নিজে সাজাতে হয় না। কিন্তু **আপনার request-এর আকার ছোট হয় না,** ছোট হয় Claude যা পড়ে।

<figure class="diagram">
<svg viewBox="0 0 560 150" role="img" aria-label="Six tool results in one chat: the first three are cleared on the server, the newest three are kept because keep is 3; the app's own message list stays unchanged">
<text class="start" x="10" y="25">tool results in one chat</text>
<rect class="node skip" x="10" y="40" width="80" height="40" rx="6"/><text x="50" y="60">r1</text>
<rect class="node skip" x="100" y="40" width="80" height="40" rx="6"/><text x="140" y="60">r2</text>
<rect class="node skip" x="190" y="40" width="80" height="40" rx="6"/><text x="230" y="60">r3</text>
<rect class="node up" x="280" y="40" width="80" height="40" rx="6"/><text x="320" y="60">r4</text>
<rect class="node up" x="370" y="40" width="80" height="40" rx="6"/><text x="410" y="60">r5</text>
<rect class="node up" x="460" y="40" width="80" height="40" rx="6"/><text x="500" y="60">r6</text>
<text class="note" x="140" y="102">cleared on the server</text>
<text class="note" x="410" y="102">kept: keep = 3</text>
<text class="note" x="280" y="135">your messages list stays unchanged</text>
</svg>
<figcaption>With keep set to 3, the API clears the older results before Claude reads them, while your app keeps them all. keep 3 হলে API পুরোনো result Claude পড়ার আগেই সরায়, কিন্তু আপনার app সবগুলো রাখে।</figcaption>
</figure>

*In English: clearing happens on the server for each request; your `messages` list keeps every tool result, so you never rebuild history, but your request does not get smaller, only what Claude reads does.*

### Clearing আর cache · Clearing breaks the cache

Prompt caching কাজ করে request-এর **শুরু থেকে একই অংশ (prefix)** বারবার এলে। তখন সেই অংশ cache থেকে সস্তায় পড়া হয়। Clearing মাঝখান থেকে tool result সরায়, ফলে **cache করা prefix আর মেলে না।** পরের request-এ আবার cache লিখতে হয়, যার দাম বেশি।

তাই:

- **`clear_at_least`:** প্রতিবার অল্প অল্প সরিয়ে বারবার cache ভাঙার বদলে **একবারে অনেকটা** সরান। ভাঙার খরচ তখন পোষায়।
- **`trigger` খুব নিচে রাখবেন না:** প্রতি turn-এ clearing মানে প্রতি turn-এ cache ভাঙা।

### পুরোনো thinking সরানো · Clear old thinking

Chapter 1-এ দেখেছি, এখনকার model আগের turn-এর thinking রাখে, আর সেটা জায়গা নেয়। সরাতে চাইলে:

```python
# haatbot/loop.py (thinking version)
context_management = {
    "edits": [
        {"type": "clear_thinking_20251015", "keep": {"type": "thinking_turns", "value": 1}},
        CLEAR_OLD_RESULTS["edits"][0],
    ]
}
```

- **`keep: {"type": "thinking_turns", "value": 1}`:** শুধু শেষ turn-এর thinking রাখো। `"all"` দিলে সব রাখে।
- **দাম:** thinking রাখলে cache ঠিক থাকে। সরালে জায়গা বাঁচে, cache ভাঙে। আবার সেই একই হিসাব।

### Compaction না clearing · Which one

Docs বলে, **বেশিরভাগ কাজে server-side compaction মূল উপায়।** Clearing ভালো যখন:

| অবস্থা | উপায় |
|---|---|
| কথাবার্তা ছোট, কিন্তু বড় tool result জমেছে | **Clearing** |
| পুরো chat লম্বা, কথাবার্তাও অনেক | **Compaction** |
| পুরোনো result কখনো কখনো আবার লাগে | Clearing, তারপর Claude tool আবার call করে নেয় |
| দুটোই চাই | একই request-এ না: on-demand compaction আর `context_management` একসাথে চলে না |

*In English: clearing old tool results or thinking breaks the cached prefix, so set `clear_at_least` and a sensible `trigger`; compaction is the docs' main strategy, clearing fits chats whose bulk is tool results.*

> [!WARNING]
> **Exam trap:** "clearing চালু করলে আমার `messages` list ছোট হবে"। **হবে না,** clearing server-এ হয়, আপনার history অপরিবর্তিত। আরেকটা ফাঁদ: ছোট `trigger` আর `clear_at_least` ছাড়া clearing। **প্রতি turn-এ cache ভাঙে, খরচ বাড়ে।** আর জরুরি tool-এর result (যেমন return ticket) **`exclude_tools`-এ না রাখলে** সেটাও সরে যায়।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **Agent chat-এ সবচেয়ে বড় কম্বল সরে:** order-এর পুরো ইতিহাস একবার লাগে, তারপর শুধু জায়গা খায়।
- **History নিজে সাজাতে হয় না:** API প্রতি request-এ নিজেই সরায়।
- **খরচের ভারসাম্য:** clearing জায়গা বাঁচায় কিন্তু cache ভাঙে। ঠিক `trigger` আর `clear_at_least` সেই ভারসাম্য ঠিক করে।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. `keep: {"type": "tool_uses", "value": 3}` মানে কী?</summary>

Clearing চললেও **শেষের তিনটা tool use আর তাদের result থাকবে।** তার আগের result সরে যাবে (`exclude_tools`-এর গুলো ছাড়া)।

</details>

<details class="quiz">
<summary>২. Clearing-এর পরে HaatBot-এর নিজের `messages` list-এ কী থাকে?</summary>

**সব কিছু, অপরিবর্তিত।** Clearing server-এ হয়, Claude-এর কাছে যাওয়ার আগে। App-এর history বদলায় না।

</details>

<details class="quiz">
<summary>৩. `clear_at_least` কেন দরকার?</summary>

Clearing **cache করা prefix ভাঙে।** একবারে অন্তত এতটা সরালে ভাঙার খরচ পোষায়, বারবার অল্প সরিয়ে বারবার cache ভাঙতে হয় না।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. HaatBot's chats are short in words, but every `get_order_history` call returns a large JSON blob, and context passes 80K tokens after a few orders. The return ticket number from `create_return` must stay visible for the whole chat. What do you configure?</summary>

**সমস্যা:** কথা ছোট, কিন্তু **tool result বড়।** এখানে পুরো chat-এর সারাংশের চেয়ে **clearing** বেশি মানায়।

**Configuration:**

1. Beta `context-management-2025-06-27`, আর `context_management`-এ `clear_tool_uses_20250919`।
2. **`trigger`** working budget-এর নিচে, যেমন 60,000 input token।
3. **`keep`** 3, যাতে সাম্প্রতিক result থাকে।
4. **`exclude_tools: ["create_return"]`,** যাতে return ticket কখনো না সরে।
5. **`clear_at_least`** দিন, যাতে cache বারবার না ভাঙে।

`applied_edits` log করে দেখুন আসলে কত token সরছে।

</details>

<details class="quiz">
<summary>Scenario ২. After turning on tool-result clearing with `trigger` at 5,000 input tokens and no `clear_at_least`, HaatBot's bill goes up instead of down. Explain why and fix it.</summary>

**কেন:** `trigger` এত নিচে যে **প্রায় প্রতি turn-এ** clearing চলে। প্রতিবার অল্প একটু সরে, আর প্রতিবার **cache করা prefix ভাঙে।** ফলে cache read (সস্তা)-এর বদলে বারবার cache write (দামি) হয়।

**সমাধান:**

1. **`trigger` বাড়ান,** যাতে clearing মাঝে মাঝে চলে।
2. **`clear_at_least`** দিন, যাতে একবারে অনেকটা সরে।
3. `usage`-এর cache field দেখে নিশ্চিত হন cache read আবার বাড়ছে।

</details>

#### MCQ

**MCQ ১.** Which beta header turns on context editing?

- **A.** `compact-2026-09-04`
- **B.** `context-management-2025-06-27`
- **C.** `files-api-2025-04-14`
- **D.** No header is needed

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Context editing এখনো beta, এই header লাগে। A on-demand compaction-এর। C পুরোনো Files API-এর header, এখন লাগেই না। D ভুল, beta feature-এ header লাগে।

</details>

**MCQ ২.** What does `exclude_tools: ["create_return"]` do?

- **A.** Stops Claude from calling `create_return`
- **B.** Never clears the results of `create_return`
- **C.** Clears only `create_return` results
- **D.** Removes `create_return` from the tool list

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** এই tool-এর result clearing থেকে বাদ থাকে। A আর D tool ব্যবহারে হাত দেয় না, clearing শুধু result সরায়। C উল্টো কথা।

</details>

**MCQ ৩.** After tool-result clearing runs, what happens to the `messages` list in your app?

- **A.** The SDK deletes the old results from it
- **B.** Nothing; clearing happens on the server and your history stays unchanged
- **C.** It is replaced by a summary block
- **D.** It must be sent without tool results from now on

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Docs বলে app পুরো, অপরিবর্তিত history রাখে। A ভুল, SDK কিছু মোছে না। C compaction-এর কাজ, clearing-এর না। D দরকার নেই, API প্রতিবার নিজেই সরায়।

</details>

**MCQ ৪.** Why can tool-result clearing raise costs?

- **A.** It charges a fixed fee per cleared result
- **B.** It invalidates the cached prefix, so the next request writes the cache again
- **C.** It doubles the output tokens
- **D.** It disables batching

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** মাঝখান থেকে কিছু সরালে prefix বদলায়, cache আর মেলে না। A, C, D-র কোনো ভিত্তি নেই।

</details>

**MCQ ৫.** Which edit removes old thinking blocks but keeps the latest turn's?

- **A.** `{"type": "clear_thinking_20251015", "keep": {"type": "thinking_turns", "value": 1}}`
- **B.** `{"type": "clear_tool_uses_20250919", "keep": {"type": "tool_uses", "value": 1}}`
- **C.** `{"type": "compact_20260112"}`
- **D.** `thinking={"type": "disabled"}`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** `clear_thinking_20251015` আর `thinking_turns` 1 মানে শুধু শেষ turn-এর thinking থাকে। B tool result সরায়। C পুরো chat-এর সারাংশ করে। D নতুন thinking বন্ধ করে, পুরোনোগুলো সরায় না।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **Clearing শুধু পুরোনো tool result (বা thinking) সরায়,** কথাবার্তা রাখে।
> - **Server-এ হয়:** আপনার `messages` অপরিবর্তিত।
> - **`keep`** শেষেরগুলো রাখে, **`exclude_tools`** জরুরিগুলো রক্ষা করে।
> - **Clearing cache ভাঙে:** `clear_at_least` আর যুক্তিসঙ্গত `trigger` দিন।
> - Docs-এর মতে **মূল উপায় compaction,** tool result-ভারী chat-এ clearing।

## 4. Subagent Handoff · কাজ ভাগ করে দেওয়া

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** subagent কী, কোন কাজ subagent-কে দিলে মূল chat ছোট থাকে, Messages API দিয়ে কীভাবে একটা subagent বানানো যায়, subagent-কে কী brief দিতে হয়, আর কখন subagent লাগে না।
>
> **In short:** A subagent is a separate conversation with its own context, prompt, tools and maybe a cheaper model. It does a reading-heavy task and returns only its final message, a short report, as one tool result in the main chat. It sees nothing of the main chat, so the brief must carry every fact it needs. It moves tokens out of the main context; it does not make them free.

### গুদামে পাঠানো · Sending someone to the warehouse

ঈদের আগের রাতে Rahim জানতে চায়, **গুদামে কোন জিনিস কম।** সে নিজে সব তাক ঘুরে দেখতে পারে, কিন্তু তাতে তার মাথা ভরে যাবে তাকের নম্বর, বস্তার হিসাব আর পুরোনো রসিদে।

তার বদলে সে Karim-কে পাঠায়: **"ঈদের list-এর জিনিসগুলো দেখো, কোনগুলো ২০-এর কম, এসে বলো।"** Karim এক ঘণ্টা গুদাম ঘোরে। ফিরে এসে বলে মাত্র দুই লাইন: "চাল ১৮ বস্তা, সেমাই শেষ।"

Rahim-এর মাথায় ঢোকে **শুধু দুই লাইন।** এক ঘণ্টার খোঁজাখুঁজি Karim-এর মাথায় থেকে যায়।

**Subagent এই Karim।**

- **Rahim:** HaatBot-এর মূল chat।
- **Karim:** subagent, আলাদা conversation, **নিজের context।**
- **"ঈদের list... ২০-এর কম":** brief। Karim Rahim-এর মনের কথা জানে না, যা বলা হয়েছে শুধু তা-ই জানে।
- **দুই লাইন:** subagent-এর **শেষ message,** মূল chat-এ একটা tool result হয়ে ফেরে।

*In English: a subagent is the worker sent to the warehouse: it searches in its own context, knows only what the brief told it, and brings back a short report, so the main chat holds two lines instead of an hour of searching.*

### কোন কাজ ভাগ করবেন · What to hand off

ঈদের ভিড়ে Karim (এবার customer) লেখে: **"আমার গত মাসের ৫টা order-এর মধ্যে কোনগুলো দেরিতে এসেছিল, কেন?"**

উত্তর দিতে পাঁচটা order-এর **পুরো delivery ইতিহাস** পড়তে হবে: rider-এর log, প্রতিটা status বদল, সময়। এটা হয়তো ৫০,০০০ token। মূল chat-এ এলে:

- এক প্রশ্নের জন্য **৫০,০০০ token-এর কম্বল,** যা পরে আর লাগবে না।
- পরের প্রতিটা turn-এ সেটা আবার input হয় (বা Chapter 3-এর মতো সরাতে হয়)।
- Context rot বাড়ে।

Subagent-কে দিলে মূল chat-এ আসে **শুধু ৫ লাইনের report।** Subagent-এর মানানসই কাজ:

| ভালো কাজ | কেন |
|---|---|
| অনেক কিছু **পড়ে** ছোট উত্তর | পড়ার স্তূপ মূল chat-এ আসে না |
| **আলাদা, স্পষ্ট** প্রশ্ন | brief-এ পুরোটা বলা যায় |
| সস্তা model-এ চলে এমন কাজ | subagent-এ Haiku, মূল chat-এ Sonnet |
| একে অন্যের উপর নির্ভর করে না এমন কয়েকটা কাজ | একসাথে কয়েকটা subagent চালানো যায় |

*In English: hand off a task that reads a lot to produce a short answer, is clear enough to brief in full, can run on a cheaper model, or can run alongside others; the reading stays out of the main chat.*

### Subagent বানানো · Build one with the Messages API

Messages API-তে subagent আলাদা কিছু না। এটা **আরেকটা loop, নতুন `messages` list নিয়ে।** মূল chat সেটাকে একটা tool হিসেবে দেখে:

```python
# haatbot/late_orders.py
import anthropic
from history_tools import HISTORY_TOOLS, run_history_tool

client = anthropic.Anthropic()

AUDIT_SYSTEM = (
    "তুমি Haat-এর delivery auditor। দেওয়া order-গুলোর পুরো ইতিহাস দেখো। "
    "শেষে শুধু ৫ লাইনের report দাও: কোন order দেরিতে এসেছে, কত দেরি, কেন।"
)
MAX_ROUNDS = 10


def audit_orders(order_ids, question):
    brief = f"Orders: {', '.join(order_ids)}\nQuestion: {question}"
    messages = [{"role": "user", "content": brief}]
    for _ in range(MAX_ROUNDS):
        response = client.messages.create(
            model="claude-haiku-5-5",
            max_tokens=4000,
            system=AUDIT_SYSTEM,
            tools=HISTORY_TOOLS,
            messages=messages,
        )
        messages.append({"role": "assistant", "content": response.content})
        if response.stop_reason != "tool_use":
            return "".join(b.text for b in response.content if b.type == "text")
        results = [run_history_tool(b) for b in response.content if b.type == "tool_use"]
        messages.append({"role": "user", "content": results})
    raise RuntimeError(f"Auditor used all {MAX_ROUNDS} rounds without a report")
```

মূল chat-এর tool list-এ এটা যোগ হয়:

```python
# haatbot/tools.py (new tool)
AUDIT_TOOL = {
    "name": "audit_orders",
    "description": (
        "Check the full delivery history of several Haat orders in a separate worker "
        "and get back a short report of which were late and why. Use it when the "
        "customer asks about more than two orders at once. The worker cannot see this "
        "chat, so pass every order number and the customer's exact question."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "order_ids": {"type": "array", "items": {"type": "string"}},
            "question": {"type": "string"},
        },
        "required": ["order_ids", "question"],
    },
}
```

```python
# haatbot/loop.py (changed parts)
from late_orders import audit_orders

RUNNERS["audit_orders"] = audit_orders
```

- **নতুন `messages` list:** subagent মূল chat-এর **কিছুই দেখে না।** শুধু `brief`।
- **`claude-haiku-5-5`:** পড়ে সারাংশ করা সহজ কাজ, সস্তা model যথেষ্ট।
- **শুধু শেষ text ফেরে:** subagent-এর পুরো loop, সব tool result, তার নিজের `messages`-এ থেকে যায়, তারপর ফেলে দেওয়া হয়।
- **Tool description-এ brief-এর নিয়ম:** "the worker cannot see this chat"। Claude তখন সব order নম্বর input-এ দেয়।
- Post #04-এর `run_tool` `RUNNERS[block.name](**block.input)` ডাকে, তাই নতুন কিছু লাগে না।

<figure class="diagram">
<svg viewBox="0 0 560 200" role="img" aria-label="The main chat sends a brief with order numbers and the question to a subagent; the subagent reads big tool results in its own context and returns only a short report to the main chat">
<defs><marker id="cdf06-arrow4" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node" x="10" y="70" width="170" height="55" rx="8"/><text x="95" y="92">main chat</text><text class="note" x="95" y="113">stays small</text>
<rect class="node down" x="380" y="70" width="170" height="55" rx="8"/><text x="465" y="92">subagent</text><text class="note" x="465" y="113">own context</text>
<path class="arrow" d="M182 85 L376 85" marker-end="url(#cdf06-arrow4)"/>
<text class="note" x="280" y="64">brief: orders + question</text>
<path class="arrow" d="M376 115 L184 115" marker-end="url(#cdf06-arrow4)"/>
<text class="note" x="280" y="138">short report</text>
<path class="edge" d="M465 125 L465 150"/>
<rect class="node skip" x="380" y="150" width="170" height="36" rx="6"/><text x="465" y="168">tool results</text>
</svg>
<figcaption>The subagent reads the big tool results in its own context; the main chat gets only the brief out and the short report back. বড় tool result subagent নিজের context-এ পড়ে; মূল chat থেকে যায় শুধু brief, ফেরে শুধু ছোট report।</figcaption>
</figure>

*In English: with the Messages API a subagent is just another loop with a fresh `messages` list, its own system prompt, tools and a cheaper model; the main chat calls it as a tool and receives only its final text.*

### Agent SDK-তে subagent · Subagents in the Agent SDK

একই ধারণা Claude Agent SDK-তে তৈরি অবস্থায় আছে। Docs অনুযায়ী:

- Subagent চলে **নিজের নতুন conversation-এ।** মূল agent-এর history সে পায় না।
- সে পায় নিজের prompt, মূল agent-এর দেওয়া task-এর prompt, নিজের tool, আর project-এর CLAUDE.md।
- **শুধু শেষ message** মূল agent-এর কাছে ফেরে।
- `AgentDefinition`-এ লিখে দেন `description` (কখন ব্যবহার হবে), `prompt`, `tools`, `model`।

Claude Code-এর subagent-ও এভাবেই কাজ করে। নিয়ম একই: **brief-এ সব দিন, ফেরে শুধু শেষ কথা।**

### Subagent ফ্রি না · Subagents move tokens, not remove them

একটা ভুল ধারণা: "subagent দিলে token কমে"। আসলে:

- **মূল chat-এর context কমে,** কারণ পড়ার স্তূপ সেখানে আসে না।
- **মোট token হয়তো বাড়ে,** কারণ subagent-কে নিজের system prompt, brief আর tool definition আলাদা করে পড়তে হয়।
- **সময়ও বাড়ে** একটা অতিরিক্ত loop-এর জন্য।

তাই **একটা order-এর status-এর মতো ছোট কাজে subagent লাগে না।** সরাসরি `get_order_status` call-ই ভালো।

*In English: a subagent keeps the main context small but may raise total tokens and latency, since it reads its own prompt, brief and tools; small lookups should stay as direct tool calls.*

> [!WARNING]
> **Exam trap:** "subagent মূল chat-এর আগের কথা জানে"। **জানে না,** সে শুধু brief দেখে। Brief-এ order নম্বর না দিলে subagent জিজ্ঞেস করবে "কোন order?"। আরেকটা ফাঁদ: "subagent-এর সব tool result মূল chat-এ ফেরে"। **ফেরে শুধু শেষ message।** আর "subagent মোট খরচ কমায়" **সবসময় সত্যি না,** সে খরচ সরায়, মোছে না।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **মূল chat পরিষ্কার থাকে:** customer-এর সাথে কথা বলার context-এ ৫০K token-এর ইতিহাস ঢোকে না।
- **সস্তা model ঠিক জায়গায়:** পড়ার কাজ Haiku-তে, কথা বলার কাজ Sonnet-এ।
- **ভালো brief লেখার অভ্যাস:** subagent-এর মান নির্ভর করে brief-এর উপর, ঠিক মানুষকে কাজ দেওয়ার মতো।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Subagent মূল chat-এর কী দেখতে পায়?</summary>

**কিছুই না, শুধু brief।** সে নিজের নতুন conversation-এ চলে। দরকারি সব তথ্য brief-এ দিতে হয়।

</details>

<details class="quiz">
<summary>২. Subagent শেষ হলে মূল chat-এ কী ফেরে?</summary>

**শুধু তার শেষ message,** সাধারণত ছোট report। তার নিজের tool result আর loop মূল chat-এ আসে না।

</details>

<details class="quiz">
<summary>৩. একটা order-এর status জানতে subagent ব্যবহার করা কেন ভালো না?</summary>

কাজটা ছোট। Subagent-এর **অতিরিক্ত prompt, brief, loop আর সময়** লাগে, কিন্তু context বাঁচানোর মতো বড় পড়া নেই। সরাসরি tool call যথেষ্ট।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. HaatBot hands a "which of my orders were late?" task to a subagent. The subagent's report says: "Please tell me which orders you mean." The customer had listed five order numbers earlier in the main chat. What went wrong, and how do you fix it?</summary>

**কী হয়েছে:** subagent **মূল chat দেখে না।** Customer order নম্বর মূল chat-এ বলেছিল, কিন্তু brief-এ সেগুলো যায়নি।

**সমাধান:**

1. Tool-এর `input_schema`-তে **`order_ids` required** করুন।
2. **Tool description-এ** লিখুন: "the worker cannot see this chat, so pass every order number and the customer's exact question"।
3. Subagent-এর code-এ brief-এ সেই order নম্বর আর প্রশ্ন বসান।

তাহলে Claude tool call করার সময়ই নম্বরগুলো input-এ দেবে।

</details>

<details class="quiz">
<summary>Scenario ২. A teammate wants every HaatBot tool call, including single `get_order_status` lookups, to run through a subagent "to keep context small". Is this a good idea?</summary>

**না।** Subagent মানে আরেকটা পুরো loop: নিজের system prompt, brief, tool definition, আর অন্তত একটা অতিরিক্ত request। একটা ছোট status lookup-এ:

- **মোট token বাড়ে,** কারণ সেই অতিরিক্ত অংশগুলো পড়তে হয়।
- **সময় বাড়ে,** customer অপেক্ষা করে।
- **Context প্রায় বাঁচে না,** কারণ result এমনিতেই ছোট।

Subagent রাখুন **পড়ার-ভারী কাজে,** যেমন পাঁচটা order-এর পুরো ইতিহাস। ছোট lookup সরাসরি tool call থাকুক। বড় result জমলে Chapter 3-এর clearing আছে।

</details>

#### MCQ

**MCQ ১.** What does a subagent receive from the main chat?

- **A.** The full main conversation history
- **B.** Only the brief it is given, plus its own prompt and tools
- **C.** The main chat's last ten turns
- **D.** The main chat's tool results

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Subagent নতুন conversation-এ চলে, শুধু brief, নিজের prompt আর tool পায়। A, C, D সবই মূল chat-এর history ধরে নেয়, যা সে পায় না।

</details>

**MCQ ২.** What returns to the main chat when a subagent finishes?

- **A.** Its whole message history
- **B.** All its tool results
- **C.** Only its final message
- **D.** Nothing; it writes to a file

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** শুধু শেষ message ফেরে, সাধারণত ছোট report। A আর B ফিরলে subagent-এর লাভই থাকত না। D ভুল, report tool result হয়ে মূল chat-এ আসে।

</details>

**MCQ ৩.** Which statement about subagents and tokens is accurate?

- **A.** Subagents always cut total token usage
- **B.** Subagents keep the main context small but can raise total token usage
- **C.** Subagent tokens are free
- **D.** Subagents share one context window with the main chat

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** মূল context ছোট থাকে, কিন্তু subagent-এর নিজের prompt আর brief-এর খরচ যোগ হয়। A সবসময় সত্যি না। C ভুল, subagent-ও API call। D উল্টো, subagent-এর নিজের context।

</details>

**MCQ ৪.** Which HaatBot task fits a subagent best?

- **A.** Checking the status of one order
- **B.** Saying "ধন্যবাদ" at the end of a chat
- **C.** Reading the full delivery history of five orders and reporting which were late
- **D.** Choosing the next reply's tone

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** অনেক পড়া, ছোট উত্তর, স্পষ্ট brief: subagent-এর আদর্শ কাজ। A ছোট lookup। B আর D মূল chat-এর নিজের কাজ, আলাদা context লাগে না।

</details>

**MCQ ৫.** Why does the `audit_orders` tool description say "the worker cannot see this chat"?

- **A.** To make Claude pass every needed fact in the tool input
- **B.** To stop Claude from calling the tool
- **C.** Because the API requires that sentence
- **D.** To make the subagent use a cheaper model

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** Description পড়ে Claude বোঝে brief-এ সব দিতে হবে। B উল্টো। C ভুল, API এমন কিছু চায় না। D model code-এ ঠিক হয়, description-এ না।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **Subagent = নিজের context-এ আলাদা conversation।**
> - **শুধু brief দেখে,** তাই brief-এ সব তথ্য দিন।
> - **শুধু শেষ message ফেরে,** মূল chat ছোট থাকে।
> - পড়ার-ভারী কাজে **সস্তা model** মানায়।
> - **Token সরায়, মোছে না:** ছোট lookup-এ subagent লাগে না।

## 5. Memory · Customer-কে মনে রাখা

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** memory tool কী, memory কোথায় থাকে, Claude কোন command দিয়ে memory পড়ে আর লেখে, প্রতি customer-এর memory কীভাবে আলাদা রাখতে হয়, path-এর নিরাপত্তা কীভাবে নিশ্চিত করতে হয়, আর কোন তথ্য memory-তে রাখা যাবে না।
>
> **In short:** The memory tool (`memory_20250818`) lets Claude keep files across sessions. It is client-side: Claude asks for `view`, `create`, `str_replace`, `insert`, `delete` or `rename` under `/memories`, and your app runs them on storage you own. Map `/memories` to one folder per customer so memory never leaks between customers, reject any path that escapes it, and keep secrets and personal identifiers out of it.

### মুদি দোকানের খাতা · The shopkeeper's notebook

পাড়ার মুদি দোকানদার প্রতিটা নিয়মিত খদ্দেরের জন্য **খাতায় একটা পাতা** রাখেন:

- **Karim ভাই:** প্রতি শুক্রবার ৫ কেজি মিনিকেট চাল, ২ লিটার সয়াবিন তেল। ডিম লাল হলে নেন না।
- **Nusrat আপা:** দুধ সকাল ৭টার আগে।

Karim ভাই এসে শুধু বলেন, **"সবসময়ের টা দিন।"** দোকানদার মনে করার চেষ্টা করেন না, **খাতা খোলেন।**

এখানে দুটো জিনিস খেয়াল করুন:

1. **খাতা দোকানদারের মাথার বাইরে।** মাথা (context) পরের দিন খালি, খাতা থেকে যায়।
2. **প্রতিটা খদ্দেরের আলাদা পাতা।** Karim ভাইয়ের পাতায় Nusrat আপার কথা লেখা হয় না।

**Memory tool এই খাতা।** Compaction আর clearing একটা chat-এর ভেতরে কাজ করে। **Memory chat শেষ হলেও থাকে।**

*In English: memory is the shopkeeper's notebook: it lives outside the head (the context), survives to the next visit, and has one page per customer.*

### Memory tool কী · What the memory tool is

Tool-টা যোগ করা সহজ। **কোনো beta header লাগে না:**

```python
tools = [{"type": "memory_20250818", "name": "memory"}]
```

`name` অবশ্যই `memory`, আর input schema আপনি লেখেন না। Claude এই command-গুলো চায়:

| Command | কাজ | মূল input |
|---|---|---|
| `view` | folder-এর তালিকা বা file পড়া | `path`, ঐচ্ছিক `view_range` |
| `create` | নতুন file লেখা | `path`, `file_text` |
| `str_replace` | file-এর একটা অংশ বদলানো | `path`, `old_str`, `new_str` |
| `insert` | নির্দিষ্ট লাইনে লেখা যোগ | `path`, `insert_line`, `insert_text` |
| `delete` | file বা folder মোছা | `path` |
| `rename` | নাম বা জায়গা বদলানো | `old_path`, `new_path` |

সবচেয়ে জরুরি কথা: **memory tool client-side।** Claude শুধু বলে "এই file লেখো"। **লেখে আপনার app,** আপনার নিজের storage-এ: disk, database, যেখানে খুশি। Anthropic-এর server-এ memory জমা থাকে না।

সব path শুরু হয় **`/memories`** দিয়ে। এটা আসল folder না, একটা **prefix,** যেটা আপনার code আসল storage-এর সাথে মেলায়। Docs-এর উদাহরণেই আছে: প্রতি user-এর আলাদা folder।

Memory tool থাকলে **Claude কাজ শুরুর আগে নিজেই memory folder দেখে নেয়।**

*In English: add `{"type": "memory_20250818", "name": "memory"}` with no beta header; Claude asks for `view`, `create`, `str_replace`, `insert`, `delete` and `rename` under the `/memories` prefix, your app runs them on storage it owns, and Claude checks the memory folder before starting a task.*

### প্রতি customer-এর আলাদা খাতা · One folder per customer

Python SDK-তে disk-এ memory রাখার তৈরি class আছে: `BetaLocalFilesystemMemoryTool`। HaatBot প্রতিটা customer-এর জন্য **আলাদা `base_path`** দেয়:

```python
# haatbot/usual_order.py
import anthropic
from anthropic.tools import BetaLocalFilesystemMemoryTool

client = anthropic.Anthropic()

SYSTEM = (
    "তুমি Haat-এর support assistant। customer-এর নিয়মিত order, পছন্দের brand "
    "আর delivery-র সময় memory-তে রাখো। ফোন নম্বর, ঠিকানা, NID বা payment-এর "
    "কোনো তথ্য কখনো memory-তে লিখবে না।"
)


def chat(customer_id, text):
    memory = BetaLocalFilesystemMemoryTool(base_path=f"./memory/{customer_id}")
    runner = client.beta.messages.tool_runner(
        model="claude-sonnet-5-5",
        max_tokens=4000,
        system=SYSTEM,
        messages=[{"role": "user", "content": text}],
        tools=[memory],
    )
    final = runner.until_done()
    return "".join(b.text for b in final.content if b.type == "text")
```

- **`base_path=f"./memory/{customer_id}"`:** এই customer-এর `/memories` মানে শুধু তার folder। **Memory scope** এখানেই ঠিক হয়।
- **`customer_id` আসে login থেকে,** chat-এর লেখা থেকে না। Customer "আমি C-2001" লিখলেই অন্যের খাতা খুলবে না।
- **`tool_runner`:** post #04-এর loop-এর কাজ SDK নিজে করে: tool call চালায়, result ফেরত পাঠায়, শেষ উত্তর পর্যন্ত ঘোরে।

দুটো আলাদা দিনের session:

```text
শুক্রবার, customer C-1042:
"প্রতি শুক্রবার ৫ কেজি মিনিকেট চাল আর ২ লিটার সয়াবিন তেল লাগে, মনে রাখবেন"
  memory.view    /memories
  memory.create  /memories/usual_order.md

পরের শুক্রবার, নতুন session, customer C-1042:
"সবসময়ের বাজারটা দিয়ে দিন"
  memory.view    /memories
  memory.view    /memories/usual_order.md
HaatBot: ৫ কেজি মিনিকেট চাল আর ২ লিটার সয়াবিন তেল, order করে দিই?
```

দ্বিতীয় session-এর `messages`-এ আগের chat-এর **কিছুই নেই।** তবু HaatBot জানে, কারণ **খাতা খুলেছে।**

<figure class="diagram">
<svg viewBox="0 0 560 200" role="img" aria-label="On Friday Claude creates usual_order.md in the customer's own memory folder; next Friday, in a new session, Claude views the same folder and finds the usual order">
<defs><marker id="cdf06-arrow5" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node" x="10" y="20" width="160" height="40" rx="8"/><text x="90" y="40">Friday chat</text>
<rect class="node" x="10" y="135" width="160" height="40" rx="8"/><text x="90" y="155">next Friday</text>
<rect class="node down" x="330" y="75" width="220" height="45" rx="8"/><text x="440" y="97">memory/C-1042/</text>
<path class="arrow" d="M172 45 L326 88" marker-end="url(#cdf06-arrow5)"/>
<text class="note" x="235" y="42">create</text>
<path class="arrow" d="M326 108 L172 150" marker-end="url(#cdf06-arrow5)"/>
<text class="note" x="235" y="152">view</text>
<text class="note" x="440" y="145">one folder per customer</text>
</svg>
<figcaption>Two separate sessions share one customer's memory folder, while each chat's own context starts empty. দুটো আলাদা session একই customer-এর memory folder ব্যবহার করে, যদিও প্রতিটা chat-এর context খালি থেকে শুরু হয়।</figcaption>
</figure>

*In English: give each customer their own `base_path`, taken from login rather than chat text, so `/memories` means that customer's folder only; a new session starts with an empty context but reads the same notebook.*

### Path-এর নিরাপত্তা · Keep paths inside `/memories`

Memory নিজের database-এ রাখলে handler নিজে লিখতে হয়। তখন docs-এর কড়া নিয়ম: **`/memories`-এর বাইরের যেকোনো path বাতিল।** নইলে Claude (বা chat-এ চালাকি করা কেউ) চাইতে পারে `/memories/../../secrets.env`।

```python
# haatbot/memory_paths.py
from pathlib import Path

ROOT = Path("./memory").resolve()


def safe_path(customer_id, claude_path):
    if not claude_path.startswith("/memories"):
        raise ValueError(f"{claude_path} is outside /memories")
    base = (ROOT / customer_id).resolve()
    real = (base / claude_path.removeprefix("/memories").lstrip("/")).resolve()
    real.relative_to(base)
    return real
```

- **`resolve()`:** `..` খুলে আসল path বের করে।
- **`relative_to(base)`:** আসল path customer-এর folder-এর বাইরে গেলে `ValueError` দেয়।
- **ভুল হলে** tool result-এ `"is_error": true` দিয়ে কারণ ফেরত পাঠান, post #04-এর মতো। Claude তখন ঠিক path দিয়ে আবার চেষ্টা করে।

*In English: a custom memory handler must reject any path outside `/memories`; resolve the real path and check it stays inside the customer's folder, and return failures as `is_error: true` tool results.*

### কী রাখবেন, কোথায় রাখবেন · Memory scope

সব তথ্য memory-র জন্য না। HaatBot-এর নিয়ম:

| তথ্য | কোথায় |
|---|---|
| Customer-এর নিয়মিত order, পছন্দের brand, delivery-র পছন্দের সময় | **ওই customer-এর memory folder** |
| দোকানের delivery এলাকা, ফেরতের নিয়ম | **System prompt,** সবার জন্য এক |
| এই chat-এর order নম্বর আর প্রশ্ন | **`messages`,** chat শেষে দরকার নেই |
| Return ticket, refund | **Haat-এর database,** memory বা chat-এর উপর ভরসা না |
| ফোন নম্বর, ঠিকানা, NID, card বা bKash-এর তথ্য | **কখনো memory-তে না** |

আরও দুটো কথা:

- **Memory আপনার data।** Customer "আমার তথ্য মুছে দিন" বললে আপনার app ওই folder মোছে। Claude-কে জিজ্ঞেস করতে হয় না।
- **Memory-তে যা লেখা হয়, পরে Claude সেটা বিশ্বাস করে পড়ে।** তাই system prompt-এ বলে দিন কী লেখা যাবে, আর মাঝে মাঝে memory folder দেখে নিন।

*In English: per-customer habits go in that customer's memory folder, shop-wide rules in the system prompt, chat details in `messages`, money records in the database, and personal identifiers or payment details never in memory; the app owns the data and deletes it on request.*

> [!WARNING]
> **Exam trap:** "memory tool-এর file Anthropic-এর server-এ থাকে"। **না, client-side,** আপনার app রাখে আর চালায়। আরেকটা ফাঁদ: সব customer-এর জন্য **একটা memory folder।** তাহলে এক customer-এর পছন্দ আরেকজনের chat-এ চলে আসে। আর `/memories/../` ধরনের path **যাচাই না করে চালানো** নিরাপত্তার বড় ভুল।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **ফেরত আসা customer খুশি হয়:** "সবসময়ের টা" বললেই HaatBot বোঝে।
- **Privacy আপনার দায়িত্ব:** memory আপনার storage-এ, তাই কে কী দেখবে, কী রাখা যাবে, সেটা আপনার code ঠিক করে।
- **Context খালি থেকেও জ্ঞান থাকে:** লম্বা chat-এর দরকারি কথা memory-তে রাখলে compaction বা clearing-এ হারানোর ভয় কমে।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Memory tool-এর file কোথায় থাকে?</summary>

**আপনার app-এর storage-এ।** Tool client-side: Claude command চায়, আপনার code চালায়। `/memories` শুধু একটা prefix।

</details>

<details class="quiz">
<summary>২. প্রতিটা customer-এর memory আলাদা রাখবেন কীভাবে?</summary>

**`/memories`-কে প্রতি customer-এর আলাদা folder-এর সাথে মেলান,** যেমন `base_path=f"./memory/{customer_id}"`। `customer_id` login থেকে নিন, chat-এর লেখা থেকে না।

</details>

<details class="quiz">
<summary>৩. Claude `/memories/../../secrets.env` চাইলে handler কী করবে?</summary>

**বাতিল করবে।** আসল path resolve করে দেখবে customer-এর folder-এর বাইরে কি না। বাইরে হলে `is_error: true` দিয়ে error ফেরত।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. HaatBot stores all memory in one `./memory` folder. Nusrat asks for "my usual order" and HaatBot suggests Karim's rice and oil. What is wrong, and how do you fix it?</summary>

**কী ভুল:** সব customer-এর memory **এক folder-এ।** Claude `/memories` দেখে সবার file পায়, আর ভুল জনের পছন্দ পড়ে। এটা শুধু ভুল উত্তর না, **একজনের তথ্য আরেকজনকে দেখানো।**

**সমাধান:**

1. **প্রতি customer-এর আলাদা folder:** `base_path=f"./memory/{customer_id}"`।
2. `customer_id` আসবে **login বা session থেকে,** chat-এর লেখা থেকে না।
3. Custom handler হলে **path যাচাই** করুন, যাতে `..` দিয়ে অন্য folder-এ যাওয়া না যায়।
4. পুরোনো এক-folder-এর data customer অনুযায়ী ভাগ করুন, বা মুছে নতুন করে শুরু করুন।

</details>

<details class="quiz">
<summary>Scenario ২. While chatting, Karim types his bKash number and says "save this so I don't have to type it again". What should HaatBot do, and how do you enforce it?</summary>

**কী করবে:** নম্বর **memory-তে লিখবে না।** ভদ্রভাবে জানাবে, নিরাপত্তার জন্য payment-এর তথ্য সংরক্ষণ করা হয় না, আর payment হয় Haat-এর নিজের নিরাপদ পথে।

**কীভাবে নিশ্চিত করবেন:**

1. **System prompt-এ নিয়ম:** ফোন, ঠিকানা, NID, card বা bKash-এর তথ্য কখনো memory-তে না।
2. **Handler-এও পাহারা:** `create` আর `str_replace`-এর লেখায় নম্বরের মতো pattern পেলে বাতিল, `is_error: true`। Prompt-এর নিয়ম ভাঙলেও code আটকায়।
3. মাঝে মাঝে memory folder **পরীক্ষা** করুন।

</details>

#### MCQ

**MCQ ১.** Where does the memory tool keep its files?

- **A.** On Anthropic's servers, tied to the API key
- **B.** In storage your application owns and controls
- **C.** Inside the context window
- **D.** In the prompt cache

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Memory tool client-side, আপনার app command চালায় আর data রাখে। A ভুল, Anthropic জমা রাখে না। C ভুল, context session শেষে হারায়, memory থাকে। D cache অল্প সময়ের, memory না।

</details>

**MCQ ২.** What do you need to enable the memory tool?

- **A.** The `context-management-2025-06-27` beta header
- **B.** `{"type": "memory_20250818", "name": "memory"}` in `tools`, with no beta header
- **C.** A custom input schema for the `memory` tool
- **D.** The Files API

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** শুধু tool যোগ করলেই হয়, beta header লাগে না। A context editing-এর header। C ভুল, schema আপনি লেখেন না। D-র সাথে memory-র সম্পর্ক নেই।

</details>

**MCQ ৩.** Claude asks the memory tool to `view` `/memories/../../secrets.env`. What should the handler do?

- **A.** Read the file, since Claude asked for it
- **B.** Reject it because it resolves outside `/memories`, and return an error result
- **C.** Strip the `..` and read `/memories/secrets.env`
- **D.** Stop the whole chat

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** `/memories`-এর বাইরের path বাতিল, `is_error: true` দিয়ে জানান। A নিরাপত্তার বড় ছিদ্র। C অনুমান করে path বদলানো ঝুঁকির, বাতিল করাই ঠিক। D দরকার নেই, error ফেরত দিলেই Claude ঠিক path দেয়।

</details>

**MCQ ৪.** How should HaatBot keep one customer's memory away from another's?

- **A.** Ask Claude in the system prompt not to mix customers
- **B.** Map `/memories` to a separate folder per customer, chosen from the logged-in customer id
- **C.** Delete all memory every night
- **D.** Let the customer type their id in the chat

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** আলাদা folder হলে Claude অন্যের file দেখতেই পায় না। A শুধু অনুরোধ, code-এর পাহারা না। C memory-র উদ্দেশ্যই নষ্ট করে। D ভুল, chat-এর লেখা দিয়ে কেউ অন্যের id দিতে পারে।

</details>

**MCQ ৫.** Which item belongs in a customer's memory folder?

- **A.** Their usual Friday order
- **B.** Their bKash number
- **C.** Haat's delivery areas
- **D.** Today's return ticket, as the only record

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** নিয়মিত order ঠিক memory-র জিনিস। B payment-এর তথ্য, কখনো memory-তে না। C সবার জন্য এক, system prompt-এ। D টাকার রেকর্ড database-এ, memory একমাত্র জায়গা হতে পারে না।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **Memory tool `memory_20250818`,** beta header লাগে না।
> - **Client-side:** Claude চায়, আপনার app `/memories`-এ লেখে আর পড়ে।
> - **প্রতি customer-এর আলাদা folder,** id আসে login থেকে।
> - **`/memories`-এর বাইরের path বাতিল,** error `is_error: true`।
> - **ব্যক্তিগত আর payment-এর তথ্য কখনো memory-তে না।**

## এরপর কী · What's next

HaatBot এখন প্রতি turn-এ নিজের context মাপে, লম্বা chat-এর পুরোনো অংশের সারাংশ রাখে, পুরোনো tool result সরায়, পড়ার-ভারী কাজ subagent-কে দেয়, আর প্রতিটা customer-এর নিয়মিত order নিজের খাতায় মনে রাখে। কিন্তু এখন পর্যন্ত সে শুধু তথ্য দেয়। Refund-এর মতো টাকার কাজ, যেটা ফেরানো যায় না, সে কি নিজে করবে? পরের post **[Claude Dev Foundations #07: A Production Agent](/blog/claude-dev-foundations-07-production-agent)**-এ HaatBot একটা refund agent হবে, যে bKash refund-এর আগে মানুষের অনুমতির জন্য থামে।

*In English: HaatBot now measures its context every turn, compacts long chats, clears old tool results, hands reading-heavy work to subagents, and remembers each customer's usual order; post #07 builds a production refund agent that stops for human approval before a bKash refund.*

## References

- [Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows), Claude Docs
- [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), Claude Docs
- [Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction), Claude Docs
- [Compaction on demand](https://platform.claude.com/docs/en/build-with-claude/compaction-on-demand), Claude Docs
- [Compaction at a token threshold](https://platform.claude.com/docs/en/build-with-claude/compaction-threshold), Claude Docs
- [Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing), Claude Docs
- [Memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool), Claude Docs
- [Subagents in the SDK](https://code.claude.com/docs/en/agent-sdk/subagents), Claude Agent SDK Docs
- [Claude Certified Developer - Foundations Prep Course](https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations), Anthropic Academy
