---
title: "Claude Dev Foundations #02: Talking to Claude"
excerpt: "Your first Claude API call, shot prompting, streaming and async calls at volume, in Bangla and English, with diagrams, HaatBot code and quick quizzes."
date: "2026-11-27"
category: "Guide"
tags: ["Claude Dev Foundations","Claude","CCDV-F","API","Bangla","Applications and Integration","Prompt and Context Engineering"]
published: true
---
This is post #02 of **Claude Dev Foundations**, a series that follows Anthropic's Claude Certified Developer Foundations prep path. It finishes Course 1, MSO Foundations. **Talking to Claude comes down to four choices: how you send the request, how many examples you give, whether the reply streams, and how many calls run at once.** Post #01 explained what happens inside a call; this post makes the calls.

এটা **Claude Dev Foundations** series-এর দ্বিতীয় post, Course 1 (MSO Foundations)-এর শেষ অংশ। **Claude-এর সাথে কথা বলা মানে চারটা সিদ্ধান্ত: request কীভাবে পাঠাবেন, কয়টা উদাহরণ দেবেন, উত্তর stream হবে কি না, আর একসাথে কয়টা call চলবে।** আগের post [How Claude Works](/blog/claude-dev-foundations-01-how-claude-works)-এ দেখেছি একটা call-এর ভেতরে কী ঘটে। এবার আমরা call করব।

Token, context window, sampling আর model বাছাই আগের post-এ আছে। এখানে সেগুলো আবার বোঝাব না, দরকার হলে link দেব।

<div class="roadmap">
<a href="#1-first-api-call--প্রথম-api-call"><b>01</b>First API Call<small>প্রথম API call</small></a>
<a href="#2-shot-prompting--উদাহরণ-দিয়ে-শেখানো"><b>02</b>Shot Prompting<small>উদাহরণ দিয়ে শেখানো</small></a>
<a href="#3-streaming--লেখা-আসতে-আসতে"><b>03</b>Streaming<small>লেখা আসতে আসতে</small></a>
<a href="#4-async-at-volume--একসাথে-অনেক-request"><b>04</b>Async at Volume<small>একসাথে অনেক request</small></a>
</div>

<figure class="diagram">
<svg viewBox="0 0 560 200" role="img" aria-label="The four chapters as one flow: a customer question plus examples becomes an API call, many chats can call at once, and the reply comes back as a stream">
<defs><marker id="cdf02-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node skip" x="20" y="20" width="130" height="50" rx="10"/><text x="85" y="45">question</text>
<rect class="node down" x="195" y="20" width="145" height="50" rx="10"/><text x="267" y="45">2 examples</text>
<rect class="node" x="380" y="20" width="160" height="50" rx="10"/><text x="460" y="45">1 API call</text>
<rect class="node down" x="20" y="130" width="170" height="50" rx="10"/><text x="105" y="155">4 many at once</text>
<rect class="node up" x="370" y="130" width="170" height="50" rx="10"/><text x="455" y="155">3 streamed reply</text>
<path class="arrow" d="M150 45 L193 45" marker-end="url(#cdf02-arrow)"/>
<path class="arrow" d="M340 45 L378 45" marker-end="url(#cdf02-arrow)"/>
<path class="arrow" d="M190 140 L378 70" marker-end="url(#cdf02-arrow)"/>
<path class="arrow" d="M460 70 L460 128" marker-end="url(#cdf02-arrow)"/>
</svg>
<figcaption>A question, shaped by examples, becomes an API call; the reply streams back, and many chats can call at once. উদাহরণসহ প্রশ্ন API call হয়, উত্তর stream হয়ে ফেরে, আর অনেক chat একসাথে call করতে পারে।</figcaption>
</figure>

> [!NOTE]
> **কীভাবে পড়বেন:** প্রতিটা chapter বাংলায় বোঝানো। প্রতিটা অংশের শেষে এক লাইনের *In English* সারাংশ আছে। Chapter-এর শেষে ছোট quiz আর পরীক্ষার মতো প্রশ্ন আছে, উত্তর দেখতে click করুন।

> [!IMPORTANT]
> **HaatBot এই post-এ প্রথমবার সত্যিকারের প্রশ্নের উত্তর দেবে:** "আমার order কোথায়?" আগের post-এ আমরা শুধু token গুনেছিলাম। এবার message পাঠাব, উত্তর পড়ব, আর উত্তর stream করব।

## 1. First API Call · প্রথম API call

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** একটা Messages API request-এ কী কী লাগে, response-এর কোন অংশ কী বলে, আর SDK দিয়ে call করা আর সরাসরি REST (HTTP) দিয়ে call করার পার্থক্য।
>
> **In short:** A request needs three fields: `model`, `max_tokens` and `messages`. The response is a list of content blocks plus `stop_reason` and `usage`. The SDK adds retries, timeouts and typed errors that raw HTTP leaves to you.

### Courier-এর রসিদ · A request goes out, a response comes back

ঢাকা থেকে চট্টগ্রামে parcel পাঠাচ্ছেন। Counter-এ একটা form পূরণ করেন: **কোন service** (regular না express), **ওজনের সীমা**, আর **ভেতরে কী আছে।** Parcel পৌঁছালে একটা রসিদ পান: tracking number, কী অবস্থায় পৌঁছেছে, আর কত টাকা কাটল।

Claude-এর Messages API ঠিক এমন। **Request-এ তিনটা জিনিস বাধ্যতামূলক:**

1. **`model`:** কোন model উত্তর দেবে, যেমন `"claude-sonnet-5-5"`। এটা courier-এর service বাছাই।
2. **`max_tokens`:** উত্তরে সর্বোচ্চ কয়টা output token। এটা ওজনের সীমা। Thinking-ও এর ভেতরে পড়ে।
3. **`messages`:** কথোপকথন, `{"role": "user", "content": "..."}` আকারে। এটা parcel-এর ভেতরের জিনিস।

উত্তরে আসে **response**, মানে রসিদ। এর মূল অংশ তিনটা:

<figure class="diagram">
<svg viewBox="0 0 560 210" role="img" aria-label="A request with model, max_tokens and messages goes to the Messages API; the response comes back with content blocks, stop_reason and usage">
<rect class="node down" x="20" y="20" width="150" height="40" rx="8"/><text x="95" y="40">model</text>
<rect class="node down" x="20" y="80" width="150" height="40" rx="8"/><text x="95" y="100">max_tokens</text>
<rect class="node down" x="20" y="140" width="150" height="40" rx="8"/><text x="95" y="160">messages</text>
<rect class="node" x="215" y="75" width="130" height="50" rx="10"/><text x="280" y="100">Messages API</text>
<rect class="node up" x="390" y="20" width="150" height="40" rx="8"/><text x="465" y="40">content</text>
<rect class="node up" x="390" y="80" width="150" height="40" rx="8"/><text x="465" y="100">stop_reason</text>
<rect class="node up" x="390" y="140" width="150" height="40" rx="8"/><text x="465" y="160">usage</text>
<path class="arrow" d="M170 40 L213 90" marker-end="url(#cdf02-arrow)"/>
<path class="arrow" d="M170 100 L213 100" marker-end="url(#cdf02-arrow)"/>
<path class="arrow" d="M170 160 L213 110" marker-end="url(#cdf02-arrow)"/>
<path class="arrow" d="M345 90 L388 40" marker-end="url(#cdf02-arrow)"/>
<path class="arrow" d="M345 100 L388 100" marker-end="url(#cdf02-arrow)"/>
<path class="arrow" d="M345 110 L388 160" marker-end="url(#cdf02-arrow)"/>
<text class="note" x="280" y="202">three required fields in, three key fields out</text>
</svg>
<figcaption>Three required fields go in; the reply, the reason it stopped and the token bill come out. তিনটা বাধ্যতামূলক field যায়, আর আসে উত্তর, থামার কারণ আর token-এর হিসাব।</figcaption>
</figure>

- **`content`:** উত্তরটা, কিন্তু **একটা list of block**, একটা string না। প্রতিটা block-এর একটা `type` আছে: `"text"`, `"thinking"`, `"tool_use"` ইত্যাদি। Thinking চালু থাকলে প্রথম block thinking হতে পারে। তাই **`.text` পড়ার আগে `type` দেখুন।**
- **`stop_reason`:** কেন থামল। স্বাভাবিকভাবে শেষ হলে `"end_turn"`, সীমায় পৌঁছালে `"max_tokens"`। বাকিগুলো (`tool_use`, `refusal` ইত্যাদি) পরের post-গুলোতে আসবে।
- **`usage`:** `input_tokens` আর `output_tokens`, মানে **এই call-এর বিল।**

তুলনাটা এক জায়গায় থেমে যায়। Courier আপনার আগের parcel মনে রাখে। **API কিছু মনে রাখে না**, তাই পরের turn-এ পুরো ইতিহাস আবার পাঠাতে হয় ([post #01, chapter 2](/blog/claude-dev-foundations-01-how-claude-works#2-context-window--নির্দিষ্ট-বাজেট))।

*In English: a request needs `model`, `max_tokens` and `messages`; the response gives a list of typed content blocks, a `stop_reason` and `usage`.*

### HaatBot-এর প্রথম উত্তর · HaatBot answers for the first time

আগের post-এর `pip install anthropic` আর `ANTHROPIC_API_KEY` environment variable থাকলেই চলবে। Key কখনো code-এ লিখবেন না।

```python
# haatbot/first_call.py
import anthropic

client = anthropic.Anthropic()  # ANTHROPIC_API_KEY environment variable থেকে key নেয়

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    system="তুমি Haat-এর support assistant। বাংলায়, ছোট করে, ভদ্রভাবে উত্তর দাও।",
    messages=[{"role": "user", "content": "আমার order কোথায়? Order no. HB-1042"}],
)

for block in response.content:
    if block.type == "text":
        print(block.text)

print("stop_reason:", response.stop_reason)
print("tokens:", response.usage.input_tokens, "in,", response.usage.output_tokens, "out")
print("request id:", response._request_id)
```

চালালে HaatBot একটা ভদ্র উত্তর দেবে। তবে খেয়াল করুন, **HaatBot এখনো আসল order দেখতে পায় না।** তাই সে হয়তো order number চাইবে বা অপেক্ষা করতে বলবে। আসল order data দেখার জন্য tool লাগবে, সেটা post 04-এ।

শেষ লাইনের **`_request_id`** প্রতিটা response-এ থাকে। কোনো গোলমাল হলে Anthropic-কে জানানোর সময় এই id দিন। নামের শুরুতে `_` থাকলেও এটা ব্যবহারের জন্যই।

*In English: one `client.messages.create(...)` call is HaatBot's first answer; read only `text` blocks, and log `stop_reason`, `usage` and `_request_id`.*

### SDK না REST · SDK vs raw HTTP

একই call SDK ছাড়া, সরাসরি HTTP দিয়েও করা যায়। তখন তিনটা header নিজে বসাতে হয়:

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-sonnet-5-5",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "আমার order কোথায়? Order no. HB-1042"}]
  }'
```

- **`x-api-key`:** আপনার API key।
- **`anthropic-version`:** কোন API version-এর নিয়মে চলবে। Breaking change আসে নতুন version-এ, তাই এটা নিজে ঠিক করে দিতে হয়। SDK নিজের version নিজেই পাঠায়।
- **`Content-Type: application/json`:** body JSON।

তাহলে কোনটা বাছবেন? Courier-এর counter-এ নিজে লাইনে দাঁড়ানো আর একজন অভিজ্ঞ agent পাঠানোর মতো:

<div class="versus">
<div><b>SDK · অভিজ্ঞ agent</b>

- Connection error, 408, 409, 429 আর 5xx-এ **নিজেই আবার চেষ্টা করে** (default 2 বার, ধীরে ধীরে বিরতি বাড়িয়ে)
- Default timeout আছে (10 মিনিট)
- **Typed error:** `RateLimitError`, `AuthenticationError` ইত্যাদি
- Header আর version নিজেই বসায়

</div>
<div><b>REST · নিজে counter-এ</b>

- Retry, timeout, error-এর ধরন **সব নিজে লিখতে হয়**
- Header নিজে বসাতে হয়
- যেকোনো ভাষা বা tool থেকে চলে
- Shell script, বা যে ভাষার official SDK নেই, সেখানে কাজের

</div>
</div>

Python, TypeScript-এর মতো যে ভাষার official SDK আছে, সেখানে **SDK-ই default পছন্দ।** REST রাখুন তখনই, যখন SDK ব্যবহার করা যায় না।

```python
# haatbot/safe_call.py
import anthropic

client = anthropic.Anthropic(max_retries=3)  # default 2, এখানে একটু বাড়ালাম

try:
    response = client.messages.create(
        model="claude-sonnet-5-5",
        max_tokens=1024,
        messages=[{"role": "user", "content": "আমার order কোথায়?"}],
    )
except anthropic.RateLimitError:
    print("এখন অনেক ভিড়, একটু পরে আবার চেষ্টা করুন")
except anthropic.AuthenticationError:
    print("API key ভুল বা নেই")
except anthropic.APIConnectionError:
    print("Network সমস্যা")
```

এখানে `RateLimitError` আসে **SDK নিজের retry শেষ করার পরেও** সমস্যা থাকলে। তাই আলাদা retry loop লেখার আগে দেখুন SDK-র retry যথেষ্ট কি না।

*In English: raw HTTP needs the `x-api-key`, `anthropic-version` and `Content-Type` headers; the SDK sets them for you and adds automatic retries, a default timeout and typed errors, so prefer it wherever an official SDK exists.*

> [!WARNING]
> **Exam trap:** `response.content[0].text` লিখে ধরে নেওয়া যে প্রথম block-ই উত্তর। Thinking চালু থাকলে প্রথম block thinking হতে পারে। **সঠিক পথ: `type == "text"` দেখে block বাছুন।** আরেকটা ফাঁদ: REST দিয়ে call করে `anthropic-version` header ভুলে যাওয়া।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **ঠিক উত্তর পড়া:** Content block-এর ধরন না দেখলে কোনো কোনো model-এ উত্তরের জায়গায় খালি বা ভুল লেখা পড়বেন।
- **নির্ভরযোগ্যতা:** SDK-র retry আর typed error ছাড়া ভিড়ের সময় app সহজেই ভেঙে পড়ে।
- **Debugging:** `stop_reason`, `usage` আর `_request_id` log করলে সমস্যা খোঁজা সহজ হয়।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. `client.messages.create(...)`-এ কোন তিনটা field বাধ্যতামূলক?</summary>

**`model`, `max_tokens` আর `messages`।** `system` ঐচ্ছিক, তবে HaatBot-এর মতো app-এ প্রায় সবসময় দেওয়া হয়।

</details>

<details class="quiz">
<summary>২. `response.content` কি একটা string?</summary>

**না, এটা একটা list of block।** প্রতিটা block-এর `type` আছে, যেমন `"text"` বা `"thinking"`। উত্তর পড়তে `type == "text"` block-গুলো নিন।

</details>

<details class="quiz">
<summary>৩. REST দিয়ে call করলে কোন header API version ঠিক করে?</summary>

**`anthropic-version`**, যেমন `anthropic-version: 2026-10-21`। Key যায় `x-api-key`-এ, আর body-র জন্য `Content-Type: application/json`।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

পরীক্ষার প্রশ্ন ইংরেজিতে আসে, তাই নিচের প্রশ্ন আর option ইংরেজিতে। **আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. HaatBot prints `response.content[0].text` as the reply. It worked on an older model, but after switching to a model with thinking on, some replies print empty text or fail. Explain why, and fix the code.</summary>

**কারণ:** `response.content` একটা list of block। Thinking চালু থাকলে **প্রথম block thinking হতে পারে**, text না। তখন `content[0]`-এ উত্তর থাকে না। (নতুন model-এ thinking-এর লেখা default-এ লুকানো থাকে, তাই সেটা খালিও আসতে পারে।)

**সমাধান:** শুধু text block নিন:

```python
reply = "".join(block.text for block in response.content if block.type == "text")
```

</details>

<details class="quiz">
<summary>Scenario ২. A teammate calls the Claude API from HaatBot's Python service with a plain HTTP library. During the Eid rush, some calls fail with 429 and 529 errors and the app shows errors to customers. What would you change, and why?</summary>

**পরিবর্তন:** Python-এর official SDK (`anthropic`) ব্যবহার করুন।

**কেন:**

1. SDK **connection error, 408, 409, 429 আর 5xx-এ নিজেই retry করে**, বিরতি ধীরে ধীরে বাড়িয়ে। 529 একটা 5xx, তাই সেটাও এর ভেতরে।
2. Default timeout আর **typed error** (`RateLimitError` ইত্যাদি) পাওয়া যায়, তাই retry শেষেও ব্যর্থ হলে customer-কে ভদ্র বার্তা দেখানো সহজ।
3. দরকার হলে `max_retries` বাড়ানো যায়। নিজে retry loop লেখার ঝামেলা কমে।

</details>

#### MCQ

**MCQ ১.** Which three fields are required in a Messages API request?

- **A.** `model`, `system`, `messages`
- **B.** `model`, `max_tokens`, `messages`
- **C.** `messages`, `temperature`, `max_tokens`
- **D.** `model`, `messages`, `stream`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** এই তিনটা ছাড়া request চলে না। A-তে `system` ঐচ্ছিক, আর `max_tokens` নেই। C-তে `temperature` নতুন model-এ 400 দেয় ([post #01](/blog/claude-dev-foundations-01-how-claude-works#3-sampling--একই-প্রশ্ন-ভিন্ন-উত্তর)), আর `model` নেই। D-তে `stream` ঐচ্ছিক।

</details>

**MCQ ২.** In a raw HTTP request, which header sets the API version?

- **A.** `x-api-key`
- **B.** `anthropic-version`
- **C.** `Content-Type`
- **D.** `anthropic-model`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** `anthropic-version` ঠিক করে request কোন API version-এর নিয়মে চলবে। A-তে key যায়। C body-র format বলে। D নামে কোনো header নেই, model যায় body-তে।

</details>

**MCQ ৩.** Why should code check each content block's `type` before reading `.text`?

- **A.** Text blocks are always last
- **B.** The response can contain other block types, such as thinking or tool use, and they may come first
- **C.** `.text` costs extra tokens to read
- **D.** The API returns text only when `type` is requested

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** `content` একটা list, আর সেখানে thinking বা tool use block-ও থাকতে পারে। A-এর কোনো নিশ্চয়তা নেই। C ভুল, response পড়ায় টাকা লাগে না। D-এর কোনো ভিত্তি নেই।

</details>

**MCQ ৪.** Which errors does the Python SDK retry automatically by default?

- **A.** None; retries must be written by hand
- **B.** Only 400 errors
- **C.** Connection errors, 408, 409, 429 and 5xx errors, twice by default
- **D.** Every error, forever, until it succeeds

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** SDK এই ক্ষেত্রগুলোতে বিরতি বাড়িয়ে বাড়িয়ে আবার চেষ্টা করে, default 2 বার। A হলো raw HTTP-এর অবস্থা। B উল্টো: 400 মানে request-এই ভুল, retry করে লাভ নেই। D ঘটে না, retry-এর সীমা আছে।

</details>

**MCQ ৫.** A customer reports a wrong reply, and you want Anthropic's help to investigate that exact call. What should you have logged?

- **A.** The API key
- **B.** The response's request id (`_request_id` in the Python SDK)
- **C.** The model's context window size
- **D.** The `anthropic-version` header only

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Request id দিয়ে নির্দিষ্ট call-টা খুঁজে পাওয়া যায়। A কখনো log বা কাউকে দেওয়া উচিত না। C আর D সব call-এ একই, তাই কোনো নির্দিষ্ট call চেনায় না।

</details>

**MCQ ৬.** A response has `stop_reason: "end_turn"`. What does it mean?

- **A.** The reply hit the `max_tokens` limit
- **B.** Claude wants to call a tool
- **C.** Claude finished its reply normally
- **D.** The request was refused

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** `end_turn` মানে স্বাভাবিকভাবে শেষ। A হলো `"max_tokens"`, B হলো `"tool_use"`, D হলো `"refusal"`।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - Request-এ বাধ্যতামূলক **`model`, `max_tokens`, `messages`।**
> - `response.content` একটা **list of block**, তাই **`type == "text"`** দেখে উত্তর পড়ুন।
> - **`stop_reason`, `usage` আর `_request_id`** log করুন।
> - REST-এ লাগে **`x-api-key`, `anthropic-version`, `Content-Type`।**
> - **SDK নিজেই retry করে** (connection error, 408, 409, 429, 5xx; default 2 বার), তাই official SDK থাকলে সেটাই নিন।

## 2. Shot Prompting · উদাহরণ দিয়ে শেখানো

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** zero-shot, one-shot আর multishot prompt কী, উদাহরণ কেন Claude-এর উত্তরের format আর ধরন সবচেয়ে ভালোভাবে বেঁধে দেয়, আর ভালো উদাহরণ কীভাবে বাছতে ও সাজাতে হয়।
>
> **In short:** Zero-shot gives only instructions, one-shot adds one example, and multishot adds several. Examples are one of the most reliable ways to steer format, tone and structure; use 3 to 5 that mirror real traffic, vary them, and wrap them in `<example>` tags.

### দোকানের নতুন কর্মচারী · Zero, one and many examples

Haat-এর গুদামে নতুন কর্মচারী Karim এসেছে। তাকে বললেন, "অভিযোগগুলো ভাগ করে খাতায় লিখে রাখো।" Karim নিজের মতো লিখল: কোথাও "ফেরত চায়", কোথাও "refund", কোথাও পুরো বাক্য। **নির্দেশ ঠিক ছিল, কিন্তু format বোঝানো হয়নি।**

পরদিন একটা লেখা খাতা দেখালেন। এবার Karim সেটা হুবহু নকল করল, এমনকি যেখানে মেলে না সেখানেও। তৃতীয় দিন **নানা রকম কয়েকটা উদাহরণ** দেখালেন: বাংলা, Banglish, দুই সমস্যা একসাথে। এবার Karim **নিয়মটা ধরে ফেলল।**

Prompt-এও এই তিন ধাপ:

- **Zero-shot:** শুধু নির্দেশ, কোনো উদাহরণ নেই।
- **One-shot:** নির্দেশ আর একটা উদাহরণ।
- **Multishot (few-shot):** নির্দেশ আর কয়েকটা উদাহরণ।

<figure class="diagram">
<svg viewBox="0 0 560 210" role="img" aria-label="Zero-shot leaves Claude to guess the format, one-shot tends to copy the single example, and multishot with varied examples lets Claude learn the pattern">
<rect class="node skip" x="20" y="20" width="150" height="40" rx="8"/><text x="95" y="40">zero-shot</text>
<rect class="node down" x="20" y="80" width="150" height="40" rx="8"/><text x="95" y="100">one-shot</text>
<rect class="node down" x="20" y="140" width="150" height="40" rx="8"/><text x="95" y="160">multishot</text>
<rect class="node skip" x="240" y="20" width="300" height="40" rx="8"/><text x="390" y="40">guesses the format</text>
<rect class="node up" x="240" y="80" width="300" height="40" rx="8"/><text x="390" y="100">leans on the one example</text>
<rect class="node up" x="240" y="140" width="300" height="40" rx="8"/><text x="390" y="160">learns the pattern</text>
<path class="arrow" d="M170 40 L238 40" marker-end="url(#cdf02-arrow)"/>
<path class="arrow" d="M170 100 L238 100" marker-end="url(#cdf02-arrow)"/>
<path class="arrow" d="M170 160 L238 160" marker-end="url(#cdf02-arrow)"/>
<text class="note" x="280" y="203">varied examples give steadier output</text>
</svg>
<figcaption>More varied examples move Claude from guessing to following a pattern. যত বৈচিত্র্যময় উদাহরণ, Claude তত আন্দাজ ছেড়ে নিয়ম মানে।</figcaption>
</figure>

তুলনাটা এক জায়গায় থেমে যায়। Karim একটা উদাহরণ পেলেই অন্ধভাবে নকল করে। Claude একটা উদাহরণ থেকেও অনেক কিছু বোঝে, কিন্তু **উদাহরণ একরকম হলে সেই একরকম ভাবটাও শিখে ফেলে**, যেটা আপনি চাননি।

*In English: zero-shot is instructions only, one-shot adds one example, and multishot adds several; varied examples teach the pattern instead of one instance.*

### ভালো উদাহরণের নিয়ম · What makes a good example

Anthropic-এর prompting guide অনুযায়ী উদাহরণ হলো **Claude-এর উত্তরের format, tone আর structure ঠিক করার সবচেয়ে নির্ভরযোগ্য উপায়গুলোর একটা**, আর এতে accuracy ও consistency দুটোই বাড়ে। ভালো উদাহরণের চারটা নিয়ম:

1. **প্রাসঙ্গিক:** আসল ব্যবহারের সাথে মিল রাখুন। HaatBot-এর উদাহরণ হবে আসল customer-এর মতো বাংলা, Banglish আর English message।
2. **বৈচিত্র্যময়:** **Edge case রাখুন, আর উদাহরণগুলো যথেষ্ট আলাদা রাখুন**, যাতে Claude অনিচ্ছাকৃত কোনো pattern না শেখে।
3. **আলাদা করে মোড়ানো:** প্রতিটা উদাহরণ `<example>` tag-এ, সবগুলো একসাথে `<examples>` tag-এ। এতে Claude **নির্দেশ আর উদাহরণ আলাদা করে চিনতে পারে।**
4. **সংখ্যা:** ভালো ফলের জন্য **৩ থেকে ৫টা উদাহরণ।**

এবার HaatBot-এর complaint label করার কাজে চারটা উদাহরণ দিই। একটায় দুই সমস্যা একসাথে, যেটা edge case:

```python
# haatbot/label_complaint.py
import anthropic

client = anthropic.Anthropic()

SYSTEM = """তুমি Haat-এর complaint sorter। প্রতিটা message-এর জন্য ঠিক একটা label লেখো:
refund, delivery, product, অথবা other। শুধু label লেখো, আর কিছু না।

<examples>
<example>
message: ভাই, আমার আমের box ভাঙা এসেছে, টাকা ফেরত চাই
label: refund
</example>
<example>
message: Order dilam 3 din age, ekhono ashe nai
label: delivery
</example>
<example>
message: The rice smells strange, is it old stock?
label: product
</example>
<example>
message: delivery দেরিতে এসেছে আর ডিমও ভাঙা, পুরো টাকা ফেরত দিন
label: refund
</example>
</examples>"""

for text in ["Amar bKash e taka kobe ferot asbe?", "তোমাদের দোকান কয়টায় খোলে?"]:
    response = client.messages.create(
        model="claude-haiku-5-5",
        max_tokens=200,
        output_config={"effort": "low"},
        system=SYSTEM,
        messages=[{"role": "user", "content": f"message: {text}"}],
    )
    label = "".join(block.text for block in response.content if block.type == "text")
    print(text, "->", label.strip())
```

শেষ উদাহরণটা খেয়াল করুন। Delivery-ও দেরি, ডিমও ভাঙা, কিন্তু customer **টাকা ফেরত চাইছে**, তাই label `refund`। এমন edge case উদাহরণে না থাকলে Claude নিজের মতো সিদ্ধান্ত নেবে।

*In English: use 3 to 5 examples that mirror real messages, include edge cases, vary them, and wrap them in `<example>` tags inside `<examples>`.*

> [!WARNING]
> **Exam trap:** সব উদাহরণ একই রকম রাখা, যেমন সবই ইংরেজিতে, সবই delivery নিয়ে। Claude তখন সেই **অনিচ্ছাকৃত pattern** শিখে ফেলে: বাংলা message-এও ইংরেজিতে উত্তর দেয়, বা সব কিছুকে delivery ভাবে। আরেকটা ফাঁদ: উদাহরণ আর নির্দেশ মিশিয়ে লেখা। **উদাহরণ `<example>` tag-এ আলাদা রাখুন।**

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **Format:** Code যখন Claude-এর উত্তর পড়ে (যেমন label), তখন format একদম স্থির হতে হয়। উদাহরণ এখানে সবচেয়ে কাজের।
- **ভাষা:** বাংলা, Banglish আর English মেশানো customer-এর জন্য তিন ভাষার উদাহরণই দরকার।
- **খরচ:** উদাহরণও input token। ৩ থেকে ৫টা ভালো উদাহরণ ২০টা এলোমেলো উদাহরণের চেয়ে কাজের, আর সস্তাও।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Prompt-এ একটা উদাহরণ দিলে সেটা কোন ধরনের prompting?</summary>

**One-shot।** কোনো উদাহরণ না থাকলে zero-shot, কয়েকটা থাকলে multishot বা few-shot।

</details>

<details class="quiz">
<summary>২. ভালো ফলের জন্য কয়টা উদাহরণ দেওয়ার পরামর্শ?</summary>

**৩ থেকে ৫টা**, আসল ব্যবহারের সাথে মিল রেখে আর নানা রকম করে।

</details>

<details class="quiz">
<summary>৩. উদাহরণকে নির্দেশ থেকে আলাদা করতে কী ব্যবহার করবেন?</summary>

**`<example>` tag**, আর কয়েকটা উদাহরণ একসাথে `<examples>` tag-এর ভেতরে।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. HaatBot labels complaints with a zero-shot prompt. The code expects one word, but Claude sometimes writes "Refund", sometimes "refund request", and sometimes a full sentence, so the code breaks. How would you fix the prompt?</summary>

**কারণ:** Zero-shot prompt-এ শুধু নির্দেশ আছে, **format-এর কোনো নমুনা নেই।** তাই Claude নিজের মতো লেখে।

**সমাধান:**

1. **৩ থেকে ৫টা উদাহরণ যোগ করুন**, যেখানে প্রতিটা উত্তর হুবহু কাঙ্ক্ষিত format-এ: এক শব্দ, ছোট হাতের অক্ষরে।
2. উদাহরণ **`<example>` tag-এ, সবগুলো `<examples>`-এর ভেতরে** রাখুন।
3. উদাহরণে বাংলা, Banglish, English আর একটা edge case রাখুন।
4. তবু code-এ উত্তর যাচাই করুন (post #01-এর sampling chapter মনে রাখুন)।

</details>

<details class="quiz">
<summary>Scenario ২. The team added three examples, all short English messages about late deliveries. Now HaatBot often labels Bangla refund complaints as "delivery". Explain what went wrong and how to fix it.</summary>

**কী ভুল হয়েছে:** উদাহরণগুলো **একরকম**: সব ইংরেজি, সব delivery। Claude এখান থেকে একটা **অনিচ্ছাকৃত pattern** শিখেছে, আর উদাহরণগুলো আসল traffic-এর মতোও না।

**সমাধান:** উদাহরণ **আসল ব্যবহারের মতো আর বৈচিত্র্যময়** করুন। প্রতিটা label-এর অন্তত একটা উদাহরণ দিন। বাংলা আর Banglish রাখুন। আর একটা edge case রাখুন, যেমন delivery দেরি কিন্তু customer refund চাইছে।

</details>

#### MCQ

**MCQ ১.** What is a one-shot prompt?

- **A.** A prompt sent only once
- **B.** A prompt with instructions and exactly one example
- **C.** A prompt with no instructions
- **D.** A prompt that must be answered in one sentence

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** "Shot" মানে উদাহরণ। One-shot মানে একটা উদাহরণ। A, C আর D নামের সাথে মেলানো ভুল ব্যাখ্যা।

</details>

**MCQ ২.** How many examples does Anthropic's prompting guide suggest for best results?

- **A.** 1
- **B.** 3 to 5
- **C.** 20 to 30
- **D.** As many as fit in the context window

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Guide-এ ৩ থেকে ৫টা বলা আছে। A দিয়ে Claude একটা উদাহরণের উপর বেশি ভর করতে পারে। C আর D খরচ বাড়ায়, আর বেশি context মানেই ভালো না (post #01, chapter 2)।

</details>

**MCQ ৩.** How should examples be separated from instructions in a prompt?

- **A.** Put them in a separate API call
- **B.** Write them in capital letters
- **C.** Wrap each in `<example>` tags, and all of them in `<examples>` tags
- **D.** Put them after the reply

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** XML tag দিয়ে মোড়ালে Claude উদাহরণ আর নির্দেশ আলাদা করে চেনে। A-তে আলাদা call-এ উদাহরণ এই call-এ পৌঁছায় না। B-এর কোনো ভিত্তি নেই। D অর্থহীন, উত্তর Claude লেখে।

</details>

**MCQ ৪.** Why should examples be varied and include edge cases?

- **A.** So Claude does not pick up unintended patterns
- **B.** Because identical examples are rejected by the API
- **C.** To reduce the number of output tokens
- **D.** Because Claude ignores examples that look alike

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** একরকম উদাহরণ থেকে Claude অনিচ্ছাকৃত pattern শিখে ফেলে। B ভুল, API উদাহরণ যাচাই করে না। C-এর সাথে বৈচিত্র্যের সম্পর্ক নেই। D উল্টো: একরকম উদাহরণকে Claude বরং বেশি অনুসরণ করে।

</details>

**MCQ ৫.** According to Anthropic's prompting guide, examples are one of the most reliable ways to steer which aspects of Claude's output?

- **A.** Price and latency
- **B.** Format, tone and structure
- **C.** The context window size
- **D.** The model's knowledge cutoff

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** উদাহরণ উত্তরের format, tone আর structure বেঁধে দেয়, আর accuracy ও consistency বাড়ায়। A-তে উল্টো প্রভাব পড়তে পারে, কারণ উদাহরণও input token। C আর D model-এর স্থির বৈশিষ্ট্য, prompt দিয়ে বদলায় না।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **Zero-shot** শুধু নির্দেশ, **one-shot** একটা উদাহরণ, **multishot** কয়েকটা।
> - উদাহরণ **format, tone আর structure** বাঁধার সবচেয়ে নির্ভরযোগ্য উপায়গুলোর একটা।
> - **৩ থেকে ৫টা**, আসল ব্যবহারের মতো, **বৈচিত্র্যময়, edge case সহ।**
> - উদাহরণ **`<example>` tag-এ, সবগুলো `<examples>`-এ।**
> - একরকম উদাহরণ **অনিচ্ছাকৃত pattern** শেখায়।

## 3. Streaming · লেখা আসতে আসতে

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** sync আর streaming call-এর পার্থক্য, stream-এ কোন event কী নিয়ে আসে, Python SDK-তে কীভাবে stream করতে হয়, আর কখন streaming বাধ্যতামূলক হয়ে যায়।
>
> **In short:** A sync call returns the whole reply at the end; a streaming call sends it piece by piece as server-sent events. Stream whenever someone is watching or the output is long, and use `get_final_message()` when you still need the whole reply.

### রেডিওর ধারাভাষ্য বনাম পরদিনের পত্রিকা · Sync vs streaming

বাংলাদেশের খেলা চলছে। একজন **রেডিওতে বল বাই বল ধারাভাষ্য** শুনছেন। আরেকজন **পরদিনের পত্রিকায়** পুরো খবর একবারে পড়বেন। খবর একই, কিন্তু প্রথমজন **সাথে সাথে** জানছেন।

- **Sync call** পত্রিকার মতো: Claude পুরো উত্তর লিখে শেষ করলে তবেই একবারে সব আসে। ততক্ষণ customer ফাঁকা screen দেখে।
- **Streaming call** ধারাভাষ্যের মতো: Claude যা লিখছে, **টুকরো টুকরো করে সাথে সাথে** আসে। Customer প্রথম শব্দগুলো প্রায় সাথে সাথেই দেখে।

<figure class="diagram">
<svg viewBox="0 0 560 200" role="img" aria-label="A sync call shows nothing until the whole reply arrives at the end; a streaming call delivers the reply in small pieces from early on">
<text class="start" x="20" y="60">sync</text>
<rect class="node skip" x="100" y="35" width="330" height="40" rx="6"/><text x="265" y="55">waiting</text>
<rect class="node up" x="430" y="35" width="110" height="40" rx="6"/><text x="485" y="55">reply</text>
<text class="start" x="20" y="135">stream</text>
<rect class="node up" x="100" y="115" width="50" height="40" rx="6"/>
<rect class="node up" x="158" y="115" width="50" height="40" rx="6"/>
<rect class="node up" x="216" y="115" width="50" height="40" rx="6"/>
<rect class="node up" x="274" y="115" width="50" height="40" rx="6"/>
<rect class="node up" x="332" y="115" width="50" height="40" rx="6"/>
<rect class="node up" x="390" y="115" width="50" height="40" rx="6"/>
<rect class="node up" x="448" y="115" width="50" height="40" rx="6"/>
<path class="arrow" d="M100 175 L538 175" marker-end="url(#cdf02-arrow)"/>
<text class="note" x="320" y="195">time</text>
</svg>
<figcaption>Both calls finish at about the same time, but streaming shows words from the start. দুটো call প্রায় একই সময়ে শেষ হয়, কিন্তু streaming শুরু থেকেই লেখা দেখায়।</figcaption>
</figure>

তুলনাটা এক জায়গায় থেমে যায়। ধারাভাষ্যকার আগে থেকে জানেন না খেলা কোথায় যাবে। Claude-ও জানে না, কিন্তু **শেষে মোট সময় প্রায় একই থাকে।** Streaming উত্তর দ্রুত বানায় না, **প্রথম শব্দ দ্রুত দেখায়।**

*In English: a sync call returns the whole reply at the end, while streaming sends pieces as they are written, so the user sees text early even though the total time is about the same.*

### Stream-এর event · What a stream is made of

Stream আসে **server-sent events** হিসেবে, একটার পর একটা event। ক্রম মোটামুটি এমন:

| Event | কী নিয়ে আসে |
|---|---|
| `message_start` | Message শুরু, id সহ |
| `content_block_start` | একটা block শুরু (text, thinking বা tool use) |
| `content_block_delta` | Block-এর পরের টুকরো, যেমন `text_delta` হিসেবে কয়েকটা শব্দ |
| `content_block_stop` | Block শেষ |
| `message_delta` | **`stop_reason` আর `usage`** |
| `message_stop` | পুরো message শেষ |

খেয়াল করুন, **`stop_reason` আর `usage` আসে শেষের দিকে, `message_delta`-তে।** শুরুতে এগুলো জানা যায় না, কারণ Claude তখনো লিখছে।

Python SDK-তে এসব event নিজে ধরতে হয় না। **`client.messages.stream(...)` helper** টুকরোগুলো জুড়ে দেয়:

```python
# haatbot/stream_reply.py
import anthropic

client = anthropic.Anthropic()

with client.messages.stream(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    system="তুমি Haat-এর support assistant। বাংলায়, ভদ্রভাবে উত্তর দাও।",
    messages=[{"role": "user", "content": "Eid-এর আগে কি delivery দেরি হবে? কী কী order করা ভালো?"}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)

    final = stream.get_final_message()

print("\nstop_reason:", final.stop_reason, "| output tokens:", final.usage.output_tokens)
```

- **`stream.text_stream`** শুধু text-এর টুকরো দেয়, তাই customer-কে দেখানো সহজ।
- **`stream.get_final_message()`** শেষে পুরো message দেয়, `stop_reason` আর `usage` সহ। Non-streaming call-এর response-এর মতোই।
- এর নিচের স্তরে আছে `client.messages.create(..., stream=True)`। এটা শুধু কাঁচা event দেয়, **টুকরো জুড়ে দেয় না।** সব নিজে সামলাতে চাইলে তবেই এটা।

*In English: a stream is a series of events, with `stop_reason` and `usage` arriving near the end in `message_delta`; the SDK's `messages.stream()` helper gives `text_stream` and `get_final_message()`.*

### কখন stream করবেন · When to stream

- **কেউ উত্তরের জন্য অপেক্ষা করছে:** chat-এ streaming প্রায় সবসময় ভালো। Customer ফাঁকা screen দেখে চলে যায় না।
- **উত্তর লম্বা বা `max_tokens` বড়:** এখানে streaming প্রায় বাধ্যতামূলক। Python SDK এমন non-streaming request **নিজেই আটকে দেয় (`ValueError`)**, যেটা প্রায় ১০ মিনিটের বেশি চলবে বলে মনে করে, কারণ এত লম্বা নিষ্ক্রিয় connection কেটে যায়। সমাধান: stream করুন, আর পুরো উত্তর দরকার হলে `get_final_message()` নিন।
- **ছোট উত্তর, কেউ দেখছে না:** যেমন Chapter 2-এর এক শব্দের label। এখানে sync call-ই সহজ।

আরেকটা কথা: stream মাঝপথে কেটে গেলে **অর্ধেক উত্তর** হাতে থাকতে পারে। কাটা stream থেকে কীভাবে উদ্ধার করতে হয়, সেটা post 05-এ।

*In English: stream when a person is waiting or the output is long (the Python SDK refuses non-streaming requests it expects to run past about 10 minutes); short machine-read replies can stay sync.*

> [!WARNING]
> **Exam trap:** "Streaming উত্তর দ্রুত তৈরি করে।" না, **মোট সময় প্রায় একই, প্রথম শব্দ আগে দেখা যায়।** আরেকটা ফাঁদ: stream শুরুর সময়েই `stop_reason` বা `usage` খোঁজা। এগুলো আসে **শেষের দিকে, `message_delta` event-এ।**

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **Customer-এর অভিজ্ঞতা:** কয়েক সেকেন্ড ফাঁকা screen মানে অনেকে chat বন্ধ করে দেয়। Streaming এই অপেক্ষা ঢেকে দেয়।
- **লম্বা কাজ:** বড় report বা লম্বা উত্তর stream ছাড়া SDK চালাতেই দেয় না।
- **হিসাব:** `usage` শেষে আসে, তাই খরচ log করতে `get_final_message()` বা `message_delta` ধরতে হয়।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Streaming কি পুরো উত্তর তৈরির মোট সময় কমায়?</summary>

**না।** মোট সময় প্রায় একই। Streaming-এ **প্রথম শব্দগুলো আগে দেখা যায়**, তাই অপেক্ষা কম মনে হয়।

</details>

<details class="quiz">
<summary>২. Stream-এর কোন event-এ `stop_reason` আর `usage` আসে?</summary>

**`message_delta`**, stream-এর শেষের দিকে। তার পরে আসে `message_stop`।

</details>

<details class="quiz">
<summary>৩. Stream করার পর পুরো message (stop_reason, usage সহ) কীভাবে পাবেন?</summary>

**`stream.get_final_message()`** দিয়ে। এটা non-streaming call-এর response-এর মতোই পুরো message দেয়।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. HaatBot's chat widget shows nothing for several seconds, then the whole reply appears at once. Many customers close the chat before the reply arrives. What would you change, and why does it help?</summary>

**পরিবর্তন:** Sync call-এর বদলে **streaming** ব্যবহার করুন। Python-এ `client.messages.stream(...)`, আর `stream.text_stream`-এর প্রতিটা টুকরো সাথে সাথে widget-এ দেখান।

**কেন কাজ করে:** Claude-এর মোট সময় একই থাকে, কিন্তু **customer প্রথম শব্দ প্রায় সাথে সাথে দেখে।** ফাঁকা screen-এর অপেক্ষা থাকে না, তাই chat বন্ধ করার সম্ভাবনা কমে। শেষে `get_final_message()` থেকে `usage` log করুন।

</details>

<details class="quiz">
<summary>Scenario ২. A nightly HaatBot job writes a long sales summary with `max_tokens=64000` using a plain `client.messages.create(...)` call. The Python SDK raises a `ValueError` before sending the request. Why, and what is the fix?</summary>

**কারণ:** এত বড় `max_tokens`-এ request প্রায় ১০ মিনিটের বেশি চলতে পারে। **Python SDK এমন non-streaming request নিজেই আটকে দেয়**, কারণ এত লম্বা নিষ্ক্রিয় connection কেটে যায়।

**সমাধান:** কেউ দেখছে না, তবু **stream করুন:** `client.messages.stream(...)` ব্যবহার করে শেষে `stream.get_final_message()` থেকে পুরো summary নিন। Event একটা একটা সামলানোর দরকার নেই।

</details>

#### MCQ

**MCQ ১.** What is the main benefit of streaming in a chat interface?

- **A.** The total generation time drops by half
- **B.** The user sees the first words early instead of waiting for the whole reply
- **C.** Streaming replies cost fewer tokens
- **D.** Streaming removes the `max_tokens` limit

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** প্রথম শব্দ আগে দেখা যায়। A ভুল, মোট সময় প্রায় একই। C ভুল, token একই, দামও একই। D ভুল, `max_tokens` stream-এও খাটে।

</details>

**MCQ ২.** Which streaming event carries the `stop_reason` and the `usage`?

- **A.** `message_start`
- **B.** `content_block_start`
- **C.** `content_block_delta`
- **D.** `message_delta`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** `message_delta` আসে শেষের দিকে, `stop_reason` আর `usage` নিয়ে। A শুরুতে আসে, তখনো এগুলো জানা নেই। B একটা block শুরু বোঝায়। C লেখার টুকরো আনে।

</details>

**MCQ ৩.** In which event do the pieces of reply text arrive?

- **A.** `content_block_delta`, as `text_delta`
- **B.** `message_stop`
- **C.** `message_start`
- **D.** `content_block_stop`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** লেখার প্রতিটা টুকরো `content_block_delta` event-এ `text_delta` হিসেবে আসে। B আর D কিছু শেষ হওয়ার সংকেত। C শুরুর সংকেত, তখনো কোনো লেখা নেই।

</details>

**MCQ ৪.** A Python app sends a non-streaming request with a very large `max_tokens`, and the SDK raises a `ValueError`. What is the recommended fix?

- **A.** Lower the context window
- **B.** Use streaming, for example `messages.stream()` with `get_final_message()`
- **C.** Add `temperature=0`
- **D.** Retry the same request in a loop

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** SDK প্রায় ১০ মিনিটের বেশি চলবে এমন non-streaming request আটকায়। Stream করলেই চলে, আর `get_final_message()` পুরো উত্তর দেয়। A context window বদলানো যায় না। C নতুন model-এ 400 দেয়। D একই error বারবার আনবে।

</details>

**MCQ ৫.** What is the difference between `client.messages.stream(...)` and `client.messages.create(..., stream=True)` in the Python SDK?

- **A.** There is no difference
- **B.** `stream()` is a helper that accumulates the message and offers `text_stream` and `get_final_message()`; `stream=True` gives raw events only
- **C.** `stream=True` is cheaper
- **D.** `stream()` works only for thinking models

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Helper টুকরো জুড়ে পুরো message বানায়। `stream=True` শুধু কাঁচা event দেয়, জোড়ার কাজ আপনার। A ভুল। C ভুল, দাম token-এ, পদ্ধতিতে না। D-এর কোনো ভিত্তি নেই।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **Sync** পুরো উত্তর শেষে দেয়। **Streaming** টুকরো টুকরো করে, server-sent events হিসেবে।
> - Streaming **মোট সময় কমায় না, প্রথম শব্দ আগে দেখায়।**
> - Event-এর ক্রম: `message_start`, `content_block_*`, **`message_delta` (stop_reason, usage)**, `message_stop`।
> - Python-এ **`messages.stream()`**, `text_stream` আর **`get_final_message()`**।
> - **লম্বা উত্তরে stream করুন।** SDK প্রায় ১০ মিনিটের বেশি চলা non-streaming request আটকে দেয়।

## 4. Async at Volume · একসাথে অনেক request

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** অনেক call একসাথে চালাতে async client কীভাবে কাজ করে, একসাথে কয়টা call চলবে তার সীমা কেন দিতে হয়, আর rate limit-এ পড়লে API কী বলে।
>
> **In short:** `AsyncAnthropic` lets one program keep many calls in flight at once instead of waiting for each in turn. Cap how many run together to stay inside your rate limits (requests, input tokens and output tokens per minute), and let the SDK retry the 429s.

### এক counter না অনেক counter · One at a time vs many at once

বৈশাখী মেলার টিকিট counter-এ একজনই লোক থাকলে লাইন অনেক লম্বা হয়। প্রত্যেকে আগের জনের শেষ হওয়ার অপেক্ষা করে। **কয়েকটা counter খুললে** একই লোক অনেক কম সময়ে টিকিট পায়।

Sync code এক counter-এর মতো: একটা call পাঠায়, **উত্তর না আসা পর্যন্ত বসে থাকে**, তারপর পরেরটা। অথচ সেই সময়ের বেশিরভাগটা Claude-এর উত্তরের অপেক্ষা, আপনার program কিছুই করছে না। **Async code** অপেক্ষার সময়ে পরের call-গুলোও পাঠিয়ে দেয়, তাই কয়েকটা call **একসাথে চলে।**

<figure class="diagram">
<svg viewBox="0 0 560 205" role="img" aria-label="Three calls one after another take three times as long as the same three calls running at once with async">
<text class="start" x="20" y="50">one by one</text>
<rect class="node down" x="150" y="30" width="120" height="30" rx="6"/><text x="210" y="45">call 1</text>
<rect class="node down" x="275" y="30" width="120" height="30" rx="6"/><text x="335" y="45">call 2</text>
<rect class="node down" x="400" y="30" width="120" height="30" rx="6"/><text x="460" y="45">call 3</text>
<text class="start" x="20" y="130">async</text>
<rect class="node up" x="150" y="90" width="120" height="28" rx="6"/><text x="210" y="104">call 1</text>
<rect class="node up" x="150" y="124" width="120" height="28" rx="6"/><text x="210" y="138">call 2</text>
<rect class="node up" x="150" y="158" width="120" height="28" rx="6"/><text x="210" y="172">call 3</text>
<path class="edge" d="M270 75 L270 190"/>
<text class="note" x="400" y="140">same work, done much sooner</text>
</svg>
<figcaption>Async keeps several calls in flight, so the batch finishes sooner. Async কয়েকটা call একসাথে চালায়, তাই কাজ আগে শেষ হয়।</figcaption>
</figure>

তুলনাটা এক জায়গায় থেমে যায়। মেলায় যত খুশি counter খোলা যায় না, জায়গা আর লোকের সীমা আছে। **API-তেও সীমা আছে**, তার নাম **rate limit**। তাই "যত খুশি একসাথে" না, **"একটা সীমা পর্যন্ত একসাথে"।**

*In English: sync code waits for each call before sending the next; async code keeps several calls in flight, so a batch of work finishes much sooner.*

### AsyncAnthropic দিয়ে HaatBot · Async calls with a concurrency cap

Eid-এর রাতে HaatBot-এর inbox-এ শত শত message জমে গেছে। সেগুলোর উত্তর async-এ তৈরি করি, কিন্তু **একসাথে সর্বোচ্চ ৫টা call**:

```python
# haatbot/async_replies.py
import asyncio

import anthropic

client = anthropic.AsyncAnthropic()
limit = asyncio.Semaphore(5)  # একসাথে সর্বোচ্চ ৫টা call

SYSTEM = "তুমি Haat-এর support assistant। বাংলায়, দুই বাক্যে উত্তর দাও।"


async def reply(question):
    async with limit:
        response = await client.messages.create(
            model="claude-haiku-5-5",
            max_tokens=500,
            system=SYSTEM,
            messages=[{"role": "user", "content": question}],
        )
    return "".join(block.text for block in response.content if block.type == "text")


async def main():
    questions = [
        "আমার order কোথায়? HB-1042",
        "Eid er age delivery hobe?",
        "Can I pay with Nagad?",
        "ডিম ভাঙা এসেছে, কী করব?",
    ]
    answers = await asyncio.gather(*(reply(q) for q in questions))
    for question, answer in zip(questions, answers):
        print(question, "->", answer)


asyncio.run(main())
```

- **`anthropic.AsyncAnthropic()`** হলো async client। Method-গুলো একই, শুধু সামনে **`await`**।
- **`asyncio.gather(...)`** সব কাজ একসাথে শুরু করে, সব শেষ হলে উত্তর দেয়।
- **`asyncio.Semaphore(5)`** নিশ্চিত করে **একসাথে ৫টার বেশি call চলবে না।** এই সীমা না দিলে ৩,০০০ message-এর জন্য ৩,০০০ call একসাথে ছুটবে।

*In English: `AsyncAnthropic` with `await`, `asyncio.gather` to run calls together, and an `asyncio.Semaphore` to cap how many are in flight.*

### Rate limit আর 429 · Staying inside the limits

প্রতিটা account-এর **rate limit** আছে, তিন রকম মাপে:

- **RPM:** প্রতি মিনিটে কয়টা request।
- **ITPM:** প্রতি মিনিটে কয়টা input token।
- **OTPM:** প্রতি মিনিটে কয়টা output token।

যেকোনো একটা ছাড়ালে API **429 `rate_limit_error`** দেয়। (মাসিক খরচের সীমা ছুঁলেও 429 আসে।) Response-এর header-এ থাকে কাজের তথ্য:

| Header | কী বলে |
|---|---|
| `retry-after` | কত সেকেন্ড পরে আবার চেষ্টা করবেন |
| `x-ratelimit-limit-*` | আপনার সীমা কত |
| `x-ratelimit-remaining-*` | এখন কতটা বাকি |

**SDK 429 পেলে নিজেই অপেক্ষা করে আবার চেষ্টা করে** (default 2 বার, chapter 1 মনে করুন)। তবু concurrency-র সীমা দেওয়া দরকার। নইলে একসাথে এত call যায় যে retry-গুলোও আবার 429 খায়।

আর যে কাজে **কেউ সাথে সাথে উত্তরের অপেক্ষা করছে না**, যেমন রাতের সব review একবারে label করা, সেখানে async-এর চেয়েও ভালো পথ আছে: **Message Batches API**। এতে অনেক request একসাথে জমা দিয়ে পরে ফল নেওয়া যায়, আর দাম সাধারণ দামের অর্ধেক। এটা post 05-এ বিস্তারিত।

*In English: rate limits cap requests, input tokens and output tokens per minute; going over returns a 429 with a `retry-after` header, which the SDK retries, but you should still cap concurrency, and use Message Batches when nobody is waiting.*

> [!WARNING]
> **Exam trap:** "Async মানে যত বেশি call একসাথে, তত ভালো।" সীমা ছাড়া async **rate limit-এ গিয়ে 429-এর ঝড়** তোলে। **সঠিক উত্তর: concurrency-র সীমা দিন, SDK-র retry কাজে লাগান, আর অপেক্ষা ছাড়া কাজে Message Batches নিন।**

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **গতি:** Eid-এর ভিড়ে একটা একটা করে উত্তর দিলে কাজ ঘণ্টার পর ঘণ্টা লাগে। Async সেটা অনেক কমায়।
- **নির্ভরযোগ্যতা:** Concurrency-র সীমা না দিলে ভিড়ের সময়েই সবচেয়ে বেশি 429 আসে।
- **খরচ:** যে কাজে কেউ অপেক্ষা করছে না, সেখানে Message Batches অর্ধেক দামে করে।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Python SDK-র async client-এর নাম কী?</summary>

**`anthropic.AsyncAnthropic()`**। Method একই, শুধু call-এর সামনে `await` দিতে হয়।

</details>

<details class="quiz">
<summary>২. Rate limit কোন তিনটা মাপে হয়?</summary>

**RPM** (প্রতি মিনিটে request), **ITPM** (প্রতি মিনিটে input token) আর **OTPM** (প্রতি মিনিটে output token)।

</details>

<details class="quiz">
<summary>৩. 429 পেলে কোন header বলে কত সেকেন্ড অপেক্ষা করতে হবে?</summary>

**`retry-after`**। SDK এই header পড়ে নিজেই অপেক্ষা করে retry করে।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. On Eid night, a HaatBot script answers 3,000 queued messages with a sync client, one call at a time. It takes hours, and most of that time the program just waits. How would you speed it up safely?</summary>

**কারণ:** Sync code প্রতিটা call-এর উত্তরের জন্য **বসে থাকে।** সময়ের বেশিরভাগটাই অপেক্ষা।

**সমাধান:**

1. **`AsyncAnthropic`** ব্যবহার করুন, আর `asyncio.gather` দিয়ে call-গুলো একসাথে চালান।
2. **`asyncio.Semaphore`** দিয়ে একসাথে কয়টা call চলবে তার সীমা দিন, যাতে rate limit না ছাড়ায়।
3. যদি এই উত্তরগুলোর জন্য কেউ সাথে সাথে অপেক্ষা না করে, তাহলে **Message Batches** আরও সস্তা পথ (post 05)।

</details>

<details class="quiz">
<summary>Scenario ২. After switching to async, the team sends all 3,000 calls at once with `asyncio.gather` and no cap. Many calls now fail with 429 errors, even after the SDK's retries. Explain why, and what to change.</summary>

**কারণ:** একসাথে ৩,০০০ call যাওয়ায় **rate limit (RPM, ITPM বা OTPM) ছাড়িয়ে গেছে।** SDK retry করে, কিন্তু retry-গুলোও একই ভিড়ে পড়ে আবার 429 খায়, আর retry-এর সংখ্যাও সীমিত।

**কী বদলাবেন:**

1. **Concurrency-র সীমা দিন** (`asyncio.Semaphore`), যাতে একসাথে অল্প কয়টা call চলে।
2. `x-ratelimit-remaining-*` header দেখে নিজের সীমা বুঝুন, আর `retry-after` মানুন।
3. দরকার হলে `max_retries` একটু বাড়ান, তবে সীমা না দিয়ে শুধু retry বাড়ালে সমস্যা মেটে না।

</details>

#### MCQ

**MCQ ১.** Which client should a Python app use to keep many Claude calls in flight at once?

- **A.** `anthropic.Anthropic()` in a for loop
- **B.** `anthropic.AsyncAnthropic()` with `await`
- **C.** `anthropic.Batch()`
- **D.** `requests.post()` with threads disabled

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Async client দিয়ে অপেক্ষার সময়ে আরও call পাঠানো যায়। A একটা একটা করে চলে। C নামে কোনো client নেই। D SDK-র retry আর typed error হারায়, আর একসাথেও চালায় না।

</details>

**MCQ ২.** Which of these can cause a 429 `rate_limit_error`?

- **A.** A wrong API key
- **B.** Exceeding requests, input tokens or output tokens per minute
- **C.** A prompt longer than the context window
- **D.** A missing `max_tokens` field

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** RPM, ITPM বা OTPM ছাড়ালে 429 আসে (মাসিক খরচের সীমা ছুঁলেও)। A হলো authentication error (401)। C আর D হলো 400 `invalid_request_error`।

</details>

**MCQ ৩.** After a 429, which response header tells you how long to wait before retrying?

- **A.** `retry-after`
- **B.** `anthropic-version`
- **C.** `x-api-key`
- **D.** `content-type`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** `retry-after` বলে কত সেকেন্ড পরে চেষ্টা করবেন। B আর C আপনি request-এ পাঠান। D body-র format বলে।

</details>

**MCQ ৪.** Why should async code cap how many calls run at the same time?

- **A.** The SDK allows only one async call at a time
- **B.** To stay inside the rate limits and avoid a flood of 429 errors
- **C.** Because concurrent calls cost more per token
- **D.** Because the API rejects calls from the same program

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** সীমা ছাড়া async rate limit ছাড়িয়ে যায়। A ভুল, async-এর মূল কাজই একসাথে অনেক call। C ভুল, দাম token-এ, একসাথে চালানোয় বদলায় না। D-এর কোনো ভিত্তি নেই।

</details>

**MCQ ৫.** HaatBot must label 20,000 product reviews, and the results are needed only by tomorrow morning. Nobody is waiting for any single reply. What is the best fit?

- **A.** A sync loop, one call at a time
- **B.** Streaming every call
- **C.** The Message Batches API
- **D.** The most capable model at `max` effort

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** কেউ অপেক্ষা করছে না, তাই Message Batches সবচেয়ে ভালো: একসাথে জমা দিন, পরে ফল নিন, অর্ধেক দামে (post 05)। A খুব ধীর। B-এর সুবিধা হলো মানুষকে আগে শব্দ দেখানো, এখানে কেউ দেখছে না। D অকারণে দামি, label করা সহজ কাজ (post #01, chapter 4)।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **`AsyncAnthropic`** আর `await` দিয়ে অনেক call **একসাথে** চলে।
> - **`asyncio.Semaphore`** দিয়ে concurrency-র **সীমা দিন।**
> - Rate limit তিন মাপে: **RPM, ITPM, OTPM।** ছাড়ালে **429**, সাথে **`retry-after`** header।
> - **SDK 429 নিজেই retry করে**, কিন্তু সীমা ছাড়া retry-ও ব্যর্থ হয়।
> - কেউ অপেক্ষা না করলে **Message Batches**, অর্ধেক দামে।

## এরপর কী · What's next

Course 1 এখানে শেষ। HaatBot এখন উত্তর দেয়, উদাহরণ থেকে format শেখে, উত্তর stream করে, আর ভিড়ের সময় অনেক call একসাথে সামলায়। পরের post **[Claude Dev Foundations #03: Production Prompts](/blog/claude-dev-foundations-03-production-prompts)**-এ Course 2 শুরু: HaatBot-এর আসল system prompt, XML tag, output-এর সীমা, আর একটা দুর্বল prompt ধাপে ধাপে ঠিক করা।

*In English: Course 1 is done; post #03 starts Course 2 with HaatBot's real system prompt, XML tags, output limits, and fixing a weak prompt.*

## References

- [Claude Python SDK](https://github.com/anthropics/anthropic-sdk-python), GitHub
- [API versions](https://platform.claude.com/docs/en/api/versioning), Claude Docs
- [Create a Message](https://platform.claude.com/docs/en/api/messages/create), Claude Docs
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), Claude Docs
- [Streaming](https://platform.claude.com/docs/en/build-with-claude/streaming), Claude Docs
- [Rate limits](https://platform.claude.com/docs/en/api/rate-limits), Claude Docs
- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing), Claude Docs
- [Claude Certified Developer Foundations prep path](https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations), Anthropic Academy
