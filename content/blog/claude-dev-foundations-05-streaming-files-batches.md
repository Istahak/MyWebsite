---
title: "Claude Dev Foundations #05: Streaming, Files and Batches"
excerpt: "How to build a message from stream events, recover a cut stream, send images and PDFs, reuse uploads with the Files API, and run cheap overnight work with Message Batches, in Bangla and English, with diagrams, HaatBot code and quick quizzes."
date: "2026-12-20"
category: "Guide"
tags: ["Claude Dev Foundations","Claude","CCDV-F","Streaming","Bangla","Applications and Integration","Model Selection and Optimization"]
published: true
---
This is post #05 of **Claude Dev Foundations**, a series that follows Anthropic's Claude Certified Developer Foundations prep path. It continues Course 2, Production-Grade Prompting, Agents & Tool Use. **A production app does not just send text and wait: it builds replies from stream events, recovers when a stream breaks, reads photos and PDFs, and moves work that can wait into cheap overnight batches.** Post #04 gave HaatBot tools; this post gives it eyes and a night shift.

এটা **Claude Dev Foundations** series-এর পঞ্চম post, Course 2 (Production-Grade Prompting, Agents & Tool Use)-এর তৃতীয় ধাপ। **Production app শুধু লেখা পাঠিয়ে অপেক্ষা করে না: stream-এর event জুড়ে উত্তর বানায়, stream ভাঙলে সামলায়, ছবি আর PDF পড়ে, আর যে কাজ অপেক্ষা করতে পারে সেটা রাতের সস্তা batch-এ পাঠায়।** আগের post [The Tool-Use Loop](/blog/claude-dev-foundations-04-tool-use-loop)-এ HaatBot হাত পেয়েছে। এবার সে চোখ পাবে, আর রাতের shift।

Streaming-এর মূল কথা (sync বনাম stream, `text_stream`, `get_final_message()`) post [#02](/blog/claude-dev-foundations-02-talking-to-claude)-এ আছে। এখানে আমরা তার নিচের স্তরে নামব।

<div class="roadmap">
<a href="#1-stream-events--event-জুড়ে-block"><b>01</b>Stream Events<small>Event জুড়ে block</small></a>
<a href="#2-cut-streams--ভাঙা-stream-সামলানো"><b>02</b>Cut Streams<small>ভাঙা stream সামলানো</small></a>
<a href="#3-images-and-pdfs--ছবি-আর-pdf-পড়া"><b>03</b>Images and PDFs<small>ছবি আর PDF পড়া</small></a>
<a href="#4-files-api--একবার-upload-বারবার-ব্যবহার"><b>04</b>Files API<small>একবার upload, বারবার ব্যবহার</small></a>
<a href="#5-message-batches--রাতের-courier-van"><b>05</b>Message Batches<small>রাতের courier van</small></a>
</div>

<figure class="diagram">
<svg viewBox="0 0 560 200" role="img" aria-label="The five chapters around Claude: photos, PDFs, uploaded file ids and batches of reviews go in; stream events, resumed streams and batch results come out">
<defs><marker id="cdf05-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node down" x="10" y="20" width="180" height="40" rx="8"/><text x="100" y="40">3 photo or PDF</text>
<rect class="node down" x="10" y="80" width="180" height="40" rx="8"/><text x="100" y="100">4 file_id</text>
<rect class="node down" x="10" y="140" width="180" height="40" rx="8"/><text x="100" y="160">5 night's reviews</text>
<rect class="node" x="230" y="70" width="110" height="60" rx="10"/><text x="285" y="100">Claude</text>
<rect class="node up" x="380" y="20" width="170" height="40" rx="8"/><text x="465" y="40">1 stream events</text>
<rect class="node skip" x="380" y="80" width="170" height="40" rx="8"/><text x="465" y="100">2 resume a cut</text>
<rect class="node up" x="380" y="140" width="170" height="40" rx="8"/><text x="465" y="160">5 batch results</text>
<path class="arrow" d="M190 40 L228 82" marker-end="url(#cdf05-arrow)"/>
<path class="arrow" d="M190 100 L228 100" marker-end="url(#cdf05-arrow)"/>
<path class="arrow" d="M190 160 L228 118" marker-end="url(#cdf05-arrow)"/>
<path class="arrow" d="M340 82 L378 40" marker-end="url(#cdf05-arrow)"/>
<path class="arrow" d="M340 100 L378 100" marker-end="url(#cdf05-arrow)"/>
<path class="arrow" d="M340 118 L378 160" marker-end="url(#cdf05-arrow)"/>
</svg>
<figcaption>Photos, PDFs, uploaded files and batches go in; stream events, resumed streams and batch results come out. ছবি, PDF, upload করা file আর batch ঢোকে; stream-এর event, আবার চালু করা stream আর batch-এর ফলাফল বের হয়।</figcaption>
</figure>

> [!NOTE]
> **কীভাবে পড়বেন:** প্রতিটা chapter বাংলায় বোঝানো। প্রতিটা অংশের শেষে এক লাইনের *In English* সারাংশ আছে। Chapter-এর শেষে ছোট quiz আর পরীক্ষার মতো প্রশ্ন আছে, উত্তর দেখতে click করুন।

> [!IMPORTANT]
> **HaatBot এই post-এ দুটো নতুন কাজ শিখবে।** Customer ভাঙা আমের box-এর ছবি পাঠালে HaatBot **ছবি দেখে** বুঝবে কী হয়েছে। আর দিনের সব product review রাতে **একটা batch-এ** পাঠিয়ে সকালে ফলাফল নেবে, কম খরচে।

## 1. Stream Events · Event জুড়ে block

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** stream-এর event থেকে পুরো message কীভাবে জোড়া লাগে, `index` কী বোঝায়, কোন delta কোন block-এর টুকরো আনে, tool-এর input কখন parse করতে হয়, আর `ping` আর `error` event কী।
>
> **In short:** Each content block streams as start, deltas, stop, and its `index` is its position in the final `content` array. Text arrives as `text_delta`, tool input as `input_json_delta` strings you join and parse at `content_block_stop`, thinking as `thinking_delta` plus a `signature_delta`. The SDK's `get_final_message()` does all of this for you.

### টুকরো টুকরো খাট · Blocks arrive in pieces

Nusrat একটা খাট order করেছে। দোকান সেটা **টুকরো করে** পাঠায়। প্রতিটা বাক্সে লেখা: "বাক্স ০", "বাক্স ১", "বাক্স ২"। প্রথমে একটা কাগজ আসে, "খাট আসছে"। তারপর প্রতিটা বাক্সের জিনিস কয়েক কিস্তিতে আসে। একটা বাক্সের শেষ কিস্তি এলে লেখা থাকে "এই বাক্স শেষ"। সবার শেষে আসে বিল আর "delivery শেষ"।

Stream ঠিক এভাবে আসে। Post #02-এ event-এর নাম দেখেছি। এবার দেখি **কীভাবে সেগুলো জুড়ে পুরো message হয়:**

- **`message_start`:** খালি `content` সহ message, আর শুরুর `usage`। "খাট আসছে"-র কাগজ।
- **প্রতিটা content block:** `content_block_start`, তারপর শূন্য বা বেশি `content_block_delta`, তারপর `content_block_stop`।
- **`index`:** প্রতিটা block event-এ একটা `index` থাকে। **এটা শেষের `content` list-এ ওই block-এর জায়গা।** বাক্সের নম্বরের মতো।
- **`message_delta`:** `stop_reason` আর `usage`। বিল।
- **`message_stop`:** সব শেষ।

<figure class="diagram">
<svg viewBox="0 0 560 255" role="img" aria-label="Stream events for one message with three blocks: message_start, then block 0 thinking, block 1 text and block 2 tool_use, each as start, deltas and stop; tool input is parsed at its stop; then message_delta and message_stop">
<defs><marker id="cdf05-arrow2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node" x="150" y="8" width="355" height="32" rx="8"/><text x="327" y="24">message_start</text>
<text class="start" x="10" y="71">0 thinking</text>
<rect class="node" x="150" y="54" width="65" height="34" rx="8"/><text x="182" y="71">start</text>
<rect class="node up" x="230" y="54" width="200" height="34" rx="8"/><text x="330" y="71">thinking, signature</text>
<rect class="node" x="445" y="54" width="60" height="34" rx="8"/><text x="475" y="71">stop</text>
<text class="start" x="10" y="117">1 text</text>
<rect class="node" x="150" y="100" width="65" height="34" rx="8"/><text x="182" y="117">start</text>
<rect class="node up" x="230" y="100" width="200" height="34" rx="8"/><text x="330" y="117">text_delta</text>
<rect class="node" x="445" y="100" width="60" height="34" rx="8"/><text x="475" y="117">stop</text>
<text class="start" x="10" y="163">2 tool_use</text>
<rect class="node" x="150" y="146" width="65" height="34" rx="8"/><text x="182" y="163">start</text>
<rect class="node up" x="230" y="146" width="200" height="34" rx="8"/><text x="330" y="163">partial_json</text>
<rect class="node down" x="445" y="146" width="60" height="34" rx="8"/><text x="475" y="163">stop</text>
<path class="arrow" d="M215 71 L228 71" marker-end="url(#cdf05-arrow2)"/>
<path class="arrow" d="M430 71 L443 71" marker-end="url(#cdf05-arrow2)"/>
<path class="arrow" d="M215 117 L228 117" marker-end="url(#cdf05-arrow2)"/>
<path class="arrow" d="M430 117 L443 117" marker-end="url(#cdf05-arrow2)"/>
<path class="arrow" d="M215 163 L228 163" marker-end="url(#cdf05-arrow2)"/>
<path class="arrow" d="M430 163 L443 163" marker-end="url(#cdf05-arrow2)"/>
<text class="note" x="327" y="198">tool input is parsed only at its stop</text>
<rect class="node" x="150" y="214" width="355" height="32" rx="8"/><text x="327" y="230">message_delta, message_stop</text>
</svg>
<figcaption>Each block streams as start, deltas and stop, and its index is its place in the final content list. প্রতিটা block আসে start, delta আর stop হিসেবে, আর তার index হলো শেষের content list-এ তার জায়গা।</figcaption>
</figure>

তুলনাটা এক জায়গায় থেমে যায়। খাটের বাক্স যেকোনো ক্রমে আসতে পারে। **Stream-এ এক block শেষ হলে তবেই পরের block শুরু হয়,** তাই `index` ০, ১, ২ ক্রমেই আসে। তবু জোড়ার সময় `index` দিয়েই জায়গা ঠিক করুন, ক্রম ধরে নেবেন না।

*In English: a stream is `message_start`, then each content block as start, deltas and stop, then `message_delta` and `message_stop`; every block event carries an `index`, which is the block's position in the final `content` array.*

### কোন delta কী আনে · Each block type has its own delta

| Block | Delta | কী আসে | কখন ব্যবহারযোগ্য |
|---|---|---|---|
| `text` | `text_delta` | `text`: কয়েকটা শব্দ | সাথে সাথে, customer-কে দেখান |
| `tool_use` | `input_json_delta` | `partial_json`: **JSON-এর অসম্পূর্ণ টুকরো, string হিসেবে** | **শুধু `content_block_stop`-এর পর,** সব জুড়ে parse করে |
| `thinking` | `thinking_delta`, তারপর `signature_delta` | ভাবনার লেখা, শেষে `signature` | Block শেষ হলে, signature সহ |

তিনটা জিনিস খেয়াল করুন:

1. **`tool_use`-এর `content_block_start`-এ `input: {}` থাকে।** এটা শুধু জায়গা রাখা। আসল input আসে `partial_json` টুকরোয়, যেমন `{"order_id": "HB`, তারপর `-1042"}`। **প্রথম টুকরো একা parse করলে error,** কারণ সেটা অর্ধেক JSON।
2. **Thinking-এর `signature` আসে একদম শেষে,** `content_block_stop`-এর ঠিক আগে, `signature_delta`-তে। Sonnet 5.5-এর default `display: "omitted"`-এ ভাবনার লেখা খালি আসে, কিন্তু signature আসেই। Post #04-এর নিয়ম মনে আছে: এই block হুবহু ফেরত পাঠাতে হয়।
3. কিছু block **delta ছাড়া, একবারে পুরো** আসে, যেমন `redacted_thinking`।

*In English: `text_delta` carries text you can show at once; `input_json_delta` carries partial JSON strings that you join and parse only at `content_block_stop` (the start event's `input` is an empty placeholder); a thinking block streams `thinking_delta` and then its `signature_delta` just before it stops.*

### HaatBot-এর হাতে জোড়া · Building the blocks yourself

Post #04-এর `get_order_status` tool দিয়ে একটা stream চালাই, আর **SDK-এর helper ছাড়া, নিজের হাতে** block জুড়ি। শুধু বোঝার জন্য:

```python
# haatbot/build_blocks.py
import json
import anthropic
from tools import TOOLS

client = anthropic.Anthropic()

blocks = {}
tool_json = {}

events = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=16000,
    system="তুমি Haat-এর support assistant। Order-এর খবর জানতে get_order_status tool ব্যবহার করো।",
    tools=TOOLS,
    messages=[{"role": "user", "content": "Bhai HB-1042 order ta kothay?"}],
    stream=True,
)

for event in events:
    if event.type == "content_block_start":
        blocks[event.index] = event.content_block.model_dump()
        tool_json[event.index] = ""
    elif event.type == "content_block_delta":
        block = blocks[event.index]
        delta = event.delta
        if delta.type == "text_delta":
            block["text"] += delta.text
            print(delta.text, end="", flush=True)
        elif delta.type == "input_json_delta":
            tool_json[event.index] += delta.partial_json
        elif delta.type == "thinking_delta":
            block["thinking"] += delta.thinking
        elif delta.type == "signature_delta":
            block["signature"] += delta.signature
    elif event.type == "content_block_stop":
        block = blocks[event.index]
        if block["type"] == "tool_use":
            block["input"] = json.loads(tool_json[event.index] or "{}")
    elif event.type == "message_delta":
        print("\nstop_reason:", event.delta.stop_reason, "| output tokens:", event.usage.output_tokens)

content = [blocks[i] for i in sorted(blocks)]
for block in content:
    print(block["type"], block.get("input", ""))
```

এরকম কিছু আসবে:

```text
HB-1042 order-টা দেখে দিচ্ছি।
stop_reason: tool_use | output tokens: 87
thinking 
text 
tool_use {'order_id': 'HB-1042'}
```

- **`blocks[event.index]`:** প্রতিটা block তার `index`-এর জায়গায় বসে। শেষে `sorted` করে `content` list বানাই।
- **`tool_json`:** `partial_json` টুকরো শুধু জমাই। **`json.loads` হয় `content_block_stop`-এ,** একবার।
- **`message_delta`-র `usage` cumulative:** এখানে যে `output_tokens` আসে, সেটা এই message-এর এখন পর্যন্ত মোট, শুধু শেষ টুকরোর না।

এই সব কাজ SDK নিজেই করে। Post #02-এর **`client.messages.stream(...)` আর `stream.get_final_message()`** ঠিক এই জোড়া দেয়, আর `client.messages.create()`-এর মতোই একটা পুরো `Message` ফেরত দেয়। **Production-এ helper ব্যবহার করুন।** হাতে লেখা কোডটা শুধু এটা বোঝার জন্য যে ভেতরে কী হয়, আর পরীক্ষায় event-এর প্রশ্ন এলে উত্তর দিতে পারার জন্য।

*In English: to build the message yourself, store each block at its `index`, append text, thinking and signature deltas, join `partial_json` and parse it at `content_block_stop`; `message_delta` usage is cumulative; in production let `messages.stream()` and `get_final_message()` do this.*

### বড় input, ping আর error · Eager input, ping and error events

তিনটা ছোট কিন্তু জরুরি কথা:

- **`eager_input_streaming`:** Default-এ API tool-এর প্রতিটা parameter **জমিয়ে, যাচাই করে** তারপর পাঠায়। ছোট `order_id`-এ এটা টের পাওয়া যায় না, কিন্তু বড় parameter (যেমন পুরো একটা চিঠি) হলে অনেকক্ষণ কিছুই আসে না। Tool definition-এ **`"eager_input_streaming": True`** দিলে input লেখার সাথে সাথে আসে, **কিন্তু যাচাই ছাড়া।** তখন JSON অসম্পূর্ণ বা ভুল হতে পারে, তাই parse-এর আগে পাহারা দিন, আর না মিললে `is_error: true` দিয়ে Claude-কে জানান।
- **`ping`:** মাঝে মাঝে আসে, যতবার খুশি। কিছু বহন করে না। **উপেক্ষা করুন।**
- **`error`:** Stream শুরু হয়েছিল HTTP 200 দিয়ে, তবু মাঝপথে একটা `error` event আসতে পারে, যেমন `overloaded_error`। Non-streaming call-এ এটা HTTP 529 হতো। **SDK এটা পেলে stream বন্ধ করে exception ছোড়ে।** তখন আপনার হাতে থাকে অর্ধেক উত্তর। কী করবেন, সেটা Chapter 2।

নতুন event type-ও ভবিষ্যতে আসতে পারে, তাই **অচেনা event পেলে crash না করে এড়িয়ে যান।**

*In English: `eager_input_streaming: true` streams tool input as it is written but without server-side validation, so guard the parse; ignore `ping`; an `error` event such as `overloaded_error` can arrive inside a 200 stream, and the SDK raises it as an exception; skip unknown event types.*

> [!WARNING]
> **Exam trap:** প্রতিটা `input_json_delta` আসার সাথে সাথে `json.loads(partial_json)` করা। **`partial_json` অসম্পূর্ণ string,** জুড়ে `content_block_stop`-এ parse করতে হয়। আরেকটা ফাঁদ: `message_start`-এ `stop_reason` খোঁজা। তখনো Claude লিখছে, **`stop_reason` আসে `message_delta`-তে।** আর `message_delta`-র `usage` cumulative, যোগ করলে দ্বিগুণ গোনা হয়।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **Live UI:** Stream থেকে text দেখাতে, আর একই সাথে tool call ধরতে হলে event বুঝতেই হবে।
- **Crash এড়ানো:** অর্ধেক JSON parse করা, বা অচেনা event-এ crash করা, পরীক্ষায় চলে কিন্তু ভিড়ের দিনে ভাঙে।
- **ঠিক বিল:** Cumulative `usage` যোগ করলে খরচের হিসাব কয়েকগুণ বেশি দেখায়।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Stream-এর block event-এ `index` কী বোঝায়?</summary>

**শেষের message-এর `content` list-এ ওই block-এর জায়গা।** `index` ২ মানে `content[2]`।

</details>

<details class="quiz">
<summary>২. Tool-এর input কখন parse করবেন?</summary>

**সেই block-এর `content_block_stop` এলে,** সব `partial_json` টুকরো জুড়ে একবার। মাঝের টুকরো অসম্পূর্ণ JSON।

</details>

<details class="quiz">
<summary>৩. HTTP 200 দিয়ে শুরু হওয়া stream-এ কি error আসতে পারে?</summary>

**হ্যাঁ।** মাঝপথে একটা `error` event আসতে পারে, যেমন `overloaded_error`। SDK তখন exception ছোড়ে।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. HaatBot's streaming code calls `json.loads(event.delta.partial_json)` on every `input_json_delta` so it can show "Checking order HB-1042..." as early as possible. It crashes with a `JSONDecodeError` on almost every tool call. Why, and how would you fix it?</summary>

**কারণ:** **`partial_json` একটা অসম্পূর্ণ JSON string,** যেমন `{"order_id": "HB`। একা এটা বৈধ JSON না, তাই parse ব্যর্থ হয়।

**সমাধান:**

1. প্রতিটা block-এর `partial_json` টুকরো **একটা string-এ জুড়ুন,** আর সেই block-এর **`content_block_stop`-এ একবার parse** করুন।
2. আগে আগে কিছু দেখাতে চাইলে partial-JSON parser ব্যবহার করুন, বা SDK-এর helper, যেটা input ধাপে ধাপে parse করে দেখাতে পারে।
3. আরও সহজ: `messages.stream()` আর `get_final_message()` থেকে পুরো `tool_use` নিন।

</details>

<details class="quiz">
<summary>Scenario ২. A developer reads `stop_reason` from the `message_start` event to decide whether to run HaatBot's tool loop. The loop never runs a tool, even when Claude clearly asks for one. What is wrong, and where should the code read `stop_reason`?</summary>

**কী ভুল:** `message_start` আসে **Claude লেখা শুরুর আগে।** তখন `stop_reason` জানা যায় না, তাই সেটা খালি (`None`)। Code তাই ভাবে tool লাগবে না।

**ঠিক জায়গা:** **`message_delta` event-এ,** যেটা সব block-এর পরে আসে। আরও সহজ: stream শেষে **`get_final_message()`-এর `stop_reason`** পড়ুন, তারপর post #04-এর loop-এর নিয়ম চালান।

</details>

#### MCQ

**MCQ ১.** A `content_block_delta` event has `index: 2`. What does the index tell you?

- **A.** It is the third delta of the stream
- **B.** The delta belongs to the block at position 2 in the final `content` array
- **C.** It is the second tool call of the conversation
- **D.** Two blocks are still left to stream

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** `index` হলো শেষের `content` list-এ block-এর জায়গা, তাই `content[2]`। A ভুল, delta-র গণনা না, block-এর। C ভুল, এর সাথে tool-এর গণনার সম্পর্ক নেই। D ভুল, কতগুলো block বাকি তা `index` বলে না।

</details>

**MCQ ২.** Which delta type carries a tool's input?

- **A.** `text_delta`
- **B.** `input_json_delta`
- **C.** `signature_delta`
- **D.** `message_delta`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Tool-এর input আসে `input_json_delta`-র `partial_json`-এ। A text block-এর। C thinking block-এর signature। D block-এর delta না, message-এর `stop_reason` আর `usage` আনে।

</details>

**MCQ ৩.** Which statement about stream events is NOT true?

- **A.** `ping` events can appear any number of times
- **B.** An `error` event can arrive in a stream that started with HTTP 200
- **C.** The `usage` in `message_delta` is cumulative
- **D.** The `tool_use` `content_block_start` event carries the complete tool input

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** `content_block_start`-এ `input: {}`, শুধু জায়গা রাখা। আসল input আসে পরের `input_json_delta` টুকরোয়। A, B আর C তিনটাই docs অনুযায়ী সত্য।

</details>

**MCQ ৪.** During one stream, three `message_delta` events report `output_tokens` of 40, 95 and 130. How many output tokens did the message use?

- **A.** 40
- **B.** 130
- **C.** 225
- **D.** 265

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** `message_delta`-র `usage` **cumulative,** তাই শেষের মানটাই মোট: **130।** A প্রথম মান। C শেষ দুটো যোগ করে (95 + 130)। D তিনটা যোগ করে (40 + 95 + 130), cumulative মান যোগ করলে একই token বারবার গোনা হয়।

</details>

**MCQ ৫.** What does `"eager_input_streaming": True` on a tool definition change?

- **A.** Claude calls the tool more often
- **B.** Tool input streams as Claude writes it, without server-side buffering or validation, so it may be partial or invalid JSON
- **C.** The API validates the input twice
- **D.** The tool runs on Anthropic's servers

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Input জমানো আর যাচাই ছাড়াই সাথে সাথে আসে, তাই বড় parameter দ্রুত শুরু হয়, কিন্তু JSON ভুল হতে পারে। A ভুল, Claude কখন tool চায় তা বদলায় না। C উল্টো, যাচাই বাদ যায়। D ভুল, client tool আপনার code-এই চলে।

</details>

**MCQ ৬.** In production, what is the simplest way to get the complete message from a stream?

- **A.** Concatenate every event's JSON as text
- **B.** Read only the `message_stop` event
- **C.** Use `client.messages.stream(...)` and call `get_final_message()`
- **D.** Send the same request again without streaming

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Helper সব event জুড়ে `create()`-এর মতোই পুরো `Message` দেয়। A-তে block আলাদা হয় না, অর্থহীন লেখা হয়। B-তে কোনো content নেই, `message_stop` শুধু শেষের সংকেত। D দ্বিগুণ খরচ, আর লম্বা উত্তরে non-streaming call timeout হতে পারে।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - প্রতিটা block: **start, delta, stop।** `index` = শেষের `content`-এ জায়গা।
> - **`partial_json` জুড়ে `content_block_stop`-এ parse করুন,** মাঝপথে না।
> - Thinking-এর **`signature` আসে শেষে,** `signature_delta`-তে।
> - **`stop_reason` আর cumulative `usage` আসে `message_delta`-তে।**
> - `ping` উপেক্ষা করুন। **200 stream-এও `error` আসতে পারে।** Production-এ `get_final_message()`।

## 2. Cut Streams · ভাঙা stream সামলানো

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** stream কেন মাঝপথে ভাঙে, ভাঙলে কী হাতে থাকে, কোন অংশ বাঁচানো যায় আর কোনটা ফেলে দিতে হয়, নতুন model-এ continuation request কীভাবে বানাতে হয়, আর কখন পুরো request আবার পাঠানোই ভালো।
>
> **In short:** When a stream breaks, keep what arrived and send a continuation request. On Claude 4.6 and later models, put the partial reply in a user message and ask Claude to continue from where it stopped; on 4.5 and earlier, the partial reply was the start of a new assistant message. Only complete text can be resumed: a half-streamed `tool_use` or thinking block is thrown away.

### মাঝপথে কেটে যাওয়া কল · Why a stream breaks

Jamal ফোনে Rahim-কে একটা লম্বা ঠিকানা বলছে। মাঝপথে network চলে গেল। Rahim-এর খাতায় অর্ধেক ঠিকানা লেখা। আবার ফোন করে Jamal দুটো কাজ করতে পারে: **শুরু থেকে আবার বলা,** অথবা **"'মিরপুর ১০, রোড ৪' পর্যন্ত লিখেছ, এরপর থেকে বলছি"।** লম্বা ঠিকানায় দ্বিতীয়টা ভালো।

Stream-ও এভাবে কাটে। তিনটা সাধারণ কারণ:

- **Network:** customer-এর বা আপনার server-এর সংযোগ মাঝপথে চলে যায়। SDK তখন **`anthropic.APIConnectionError`** ছোড়ে।
- **Timeout:** অনেকক্ষণ কিছু আসে না, তাই সংযোগ বন্ধ হয়।
- **মাঝপথের `error` event:** Chapter 1-এর `overloaded_error`। SDK এটাকে **exception** বানিয়ে ছোড়ে।

তিন ক্ষেত্রেই **আপনার হাতে থাকে অর্ধেক উত্তর।** Docs স্পষ্ট বলে: stream ভাঙলে content অসম্পূর্ণ থাকতে পারে। তাই code-কে আগে থেকেই ঠিক করে রাখতে হয়, অর্ধেক উত্তর নিয়ে কী করবে।

*In English: a stream can break from a network drop, a timeout or a mid-stream `error` event, and in each case the SDK raises an exception while your code holds an incomplete reply.*

### কী বাঁচে, কী যায় · What you can resume

সব block সমান না। **Docs অনুযায়ী `tool_use` আর thinking block আংশিক অবস্থা থেকে উদ্ধার করা যায় না।** উদ্ধার শুরু হয় **সবশেষ text block** থেকে।

| ভাঙার সময় কোন block চলছিল | কী করবেন |
|---|---|
| `text` | **যতটুকু এসেছে রাখুন,** continuation request পাঠান |
| `tool_use` | **অর্ধেক block ফেলে দিন।** অর্ধেক JSON দিয়ে tool চালানো যায় না |
| thinking | **ফেলে দিন।** Signature শেষে আসে, তাই অর্ধেক thinking-এর signature নেই |
| কিছুই আসেনি | **একই request আবার পাঠান** |

Thinking-এর কথাটা Chapter 1-এর সাথে মিলিয়ে দেখুন: **`signature_delta` আসে block-এর একদম শেষে।** তাই অর্ধেক thinking block-এ signature থাকে না, আর signature ছাড়া সেটা ফেরত পাঠানো যায় না।

<figure class="diagram">
<svg viewBox="0 0 560 250" role="img" aria-label="When a stream breaks: if nothing arrived, resend the same request; if a tool_use or thinking block was cut, drop it; keep the complete text, then send a continuation request with the partial reply inside a user message, and join the two parts">
<defs><marker id="cdf05-arrow3" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node" x="200" y="10" width="160" height="40" rx="8"/><text x="280" y="30">stream breaks</text>
<rect class="node skip" x="10" y="90" width="160" height="45" rx="8"/><text x="90" y="112">nothing arrived</text>
<rect class="node skip" x="200" y="90" width="160" height="45" rx="8"/><text x="280" y="112">tool, thinking</text>
<rect class="node down" x="390" y="90" width="160" height="45" rx="8"/><text x="470" y="112">text arrived</text>
<rect class="node" x="10" y="190" width="160" height="45" rx="8"/><text x="90" y="212">resend request</text>
<rect class="node" x="200" y="190" width="160" height="45" rx="8"/><text x="280" y="212">drop that block</text>
<rect class="node up" x="390" y="190" width="160" height="45" rx="8"/><text x="470" y="212">continue, join</text>
<path class="arrow" d="M220 50 L110 88" marker-end="url(#cdf05-arrow3)"/>
<path class="arrow" d="M280 50 L280 88" marker-end="url(#cdf05-arrow3)"/>
<path class="arrow" d="M340 50 L450 88" marker-end="url(#cdf05-arrow3)"/>
<path class="arrow" d="M90 135 L90 188" marker-end="url(#cdf05-arrow3)"/>
<path class="arrow" d="M280 135 L280 188" marker-end="url(#cdf05-arrow3)"/>
<path class="arrow" d="M470 135 L470 188" marker-end="url(#cdf05-arrow3)"/>
<path class="arrow" d="M360 212 L388 212" marker-end="url(#cdf05-arrow3)"/>
<text class="note" x="465" y="165">partial in user turn</text>
</svg>
<figcaption>Keep complete text, drop a half tool_use or thinking block, and resend only when nothing arrived. পুরো text রাখুন, অর্ধেক tool_use বা thinking ফেলে দিন, আর কিছুই না এলে request আবার পাঠান।</figcaption>
</figure>

*In English: tool_use and thinking blocks cannot be partly recovered, so drop a half one; resume from the most recent text block; if nothing arrived, resend the same request.*

### Model অনুযায়ী continuation · How the continuation request differs by model

এখানেই পরীক্ষার আসল প্রশ্ন। **অর্ধেক উত্তর কোথায় বসাবেন, সেটা model-এর উপর নির্ভর করে:**

| Model | অর্ধেক উত্তর কোথায় যায় |
|---|---|
| Claude 4.5 এবং আগের | **নতুন assistant message-এর শুরু হিসেবে।** Claude সেখান থেকে লেখা চালিয়ে যায় |
| **Claude 4.6 এবং পরের** | **একটা user message-এর ভেতরে,** সাথে নির্দেশ: আগের উত্তর এখানে থেমেছিল, এরপর থেকে লেখো |

HaatBot `claude-sonnet-5-5` চালায়, তাই দ্বিতীয় নিয়ম। Jamal-এর ফোনের মতো: **"এই পর্যন্ত লিখেছ, এরপর থেকে বলো"।**

```python
# haatbot/resume.py
import anthropic

client = anthropic.Anthropic()
SYSTEM = "তুমি Haat-এর support assistant। ছোট, ভদ্র উত্তর দাও।"
MAX_TRIES = 3


def stream_text(messages):
    received = ""
    try:
        with client.messages.stream(
            model="claude-sonnet-5-5",
            max_tokens=16000,
            system=SYSTEM,
            messages=messages,
        ) as stream:
            for text in stream.text_stream:
                received += text
                print(text, end="", flush=True)
        return received, True
    except anthropic.APIError as err:
        print(f"\n[stream cut: {type(err).__name__}]")
        return received, False


def continuation(question, partial):
    note = (
        "Your previous reply was interrupted. It ended with:\n"
        f"<previous_reply>{partial}</previous_reply>\n"
        "Continue from exactly where it stopped. Do not repeat any of it."
    )
    return [{"role": "user", "content": [
        {"type": "text", "text": question},
        {"type": "text", "text": note},
    ]}]


def reply(question):
    first = [{"role": "user", "content": question}]
    answer, done = stream_text(first)
    tries = 1
    while not done and tries < MAX_TRIES:
        tries += 1
        if answer:
            more, done = stream_text(continuation(question, answer))
            answer += more
        else:
            answer, done = stream_text(first)
    return answer, done
```

- **`anthropic.APIError`:** connection error আর status error দুটোরই parent। তাই network-এর কাটা আর মাঝপথের `error` event, দুটোই এখানে ধরা পড়ে।
- **`received` আগে থেকে জমে:** exception এলেও এতক্ষণে যা এসেছে সেটা হারায় না।
- **`continuation`:** প্রশ্ন আর অর্ধেক উত্তর **একই user message-এ।** Claude-কে বলা হয় ঠিক কোথায় থেমেছিল, আর আগের অংশ আবার না লিখতে।
- **কিছুই না এলে** (`answer` খালি) একই request আবার যায়।
- **`MAX_TRIES`:** চেষ্টা সীমিত। Server সত্যিই বিপদে থাকলে অসীম loop শুধু চাপ বাড়ায়।

এই code-এ tool নেই, শুধু text। HaatBot-এর post #04-এর loop-এ stream ভাঙলে নিয়মটা একই থাকে: **শেষ পুরো block পর্যন্ত রাখুন, অর্ধেক `tool_use` ফেলে দিন।** তারপর সেই turn আবার চালান। অর্ধেক JSON দিয়ে কখনো `create_return` চালাবেন না।

*In English: on Claude 4.6 and later, send a continuation request that puts the question and the partial reply in one user message and asks Claude to continue without repeating; catch `anthropic.APIError`, keep what arrived, resend when nothing did, and cap the retries.*

### দুটো সাবধানতা · Two cautions

- **জোড়া লাগানো উত্তর একটু অসমান হতে পারে।** Continuation-এ Claude নতুন করে লেখে, তাই জোড়ার জায়গায় একটা শব্দ দুবার আসতে পারে, বা বাক্য একটু বদলাতে পারে। Customer-এর chat-এ এটা চলে। **Structured output বা JSON-এ এটা চলে না:** সেখানে পুরো request আবার পাঠানোই নিরাপদ।
- **আগে কম খরচের পথ ভাবুন।** উত্তর ছোট হলে (কয়েক লাইন), continuation-এর জটিলতা লাভ দেয় না। **আবার পাঠানো সহজ আর পরিষ্কার।** Continuation-এর লাভ লম্বা উত্তরে, যেখানে অনেকটা আবার লেখানো সময় আর token দুটোই নষ্ট করে।

*In English: a joined reply can have a small seam, so for JSON or structured output resend the whole request; for short replies a plain resend is simpler, and continuation pays off on long ones.*

> [!WARNING]
> **Exam trap:** Claude 4.6 বা পরের model-এ অর্ধেক উত্তর **assistant message-এর শুরু হিসেবে** বসানো। এটা পুরোনো model-এর পথ। **নতুন model-এ অর্ধেক উত্তর যায় user message-এ।** আরেকটা ফাঁদ: অর্ধেক `tool_use` বা thinking block বাঁচিয়ে পাঠানো। **এই দুটো আংশিক উদ্ধার হয় না,** ফেলে দিতে হয়।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **Customer-এর অভিজ্ঞতা:** লম্বা উত্তরের অর্ধেক দেখিয়ে "error" দেখানো সবচেয়ে খারাপ। Continuation বাকিটা জুড়ে দেয়।
- **নিরাপত্তা:** অর্ধেক `tool_use` দিয়ে tool চালালে ভুল order-এ return খুলতে পারে।
- **খরচ:** লম্বা উত্তর শুরু থেকে আবার লেখানো মানে একই output token দুবার।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Claude 4.6 বা পরের model-এ অর্ধেক উত্তর continuation-এ কোথায় বসে?</summary>

**একটা user message-এর ভেতরে,** সাথে নির্দেশ যে আগের উত্তর এখানে থেমেছিল আর এরপর থেকে লিখতে হবে। Assistant message-এর শুরুতে বসানো ছিল 4.5 আর আগের model-এর পথ।

</details>

<details class="quiz">
<summary>২. Stream ভাঙার সময় একটা `tool_use` block অর্ধেক এসেছিল। কী করবেন?</summary>

**ফেলে দিন।** `tool_use` আংশিক উদ্ধার হয় না। শেষ পুরো block পর্যন্ত রেখে সেই turn আবার চালান। অর্ধেক JSON দিয়ে tool চালাবেন না।

</details>

<details class="quiz">
<summary>৩. Stream ভাঙল, কিন্তু কোনো text আসেনি। কী করবেন?</summary>

**একই request আবার পাঠান।** জোড়ার মতো কিছু নেই, তাই continuation-এর দরকার নেই।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. HaatBot on `claude-sonnet-5-5` is streaming a long delivery-policy answer. At about 70% the connection drops. The developer resends the whole request from scratch every time, so customers wait twice as long and the bill shows the same output twice. What should the code do instead?</summary>

**সমাধান:**

1. Stream চলার সময় **আসা text জমিয়ে রাখুন,** যাতে exception এলেও সেটা না হারায়।
2. ভাঙলে **continuation request** পাঠান। Claude 4.6 বা পরের model-এ প্রশ্ন আর অর্ধেক উত্তর **একটা user message-এ** দিন, আর বলুন ঠিক যেখানে থেমেছিল সেখান থেকে লিখতে, কিছু আবার না লিখে।
3. নতুন অংশ পুরোনো অংশের সাথে জুড়ুন।
4. **চেষ্টার সংখ্যা সীমিত রাখুন।** কিছুই না এলে তখনই পুরো request আবার পাঠান।

এতে বাকি ৩০%-ই শুধু নতুন করে লেখা হয়।

</details>

<details class="quiz">
<summary>Scenario ২. With adaptive thinking on, HaatBot's stream breaks in the middle of a thinking block. The developer saves the partial thinking text and sends it back in the next request. The request fails. Why, and what should the code do?</summary>

**কেন ব্যর্থ:** thinking block-এর **`signature` আসে block-এর একদম শেষে,** `content_block_stop`-এর ঠিক আগে। অর্ধেক block-এ signature নেই। Docs বলে thinking block আংশিক উদ্ধার হয় না।

**কী করবেন:** অর্ধেক thinking block **ফেলে দিন।** তার আগে কোনো পুরো text থাকলে সেখান থেকে continuation করুন। না থাকলে request আবার পাঠান।

</details>

#### MCQ

**MCQ ১.** On Claude 4.6 and later, how do you build a continuation request after a cut stream?

- **A.** Put the partial reply at the start of a new assistant message
- **B.** Put the partial reply in a user message and ask Claude to continue from where it stopped
- **C.** Send the same request with `stream=False`
- **D.** Raise `max_tokens` and resend

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** নতুন model-এ অর্ধেক উত্তর user message-এ, সাথে নির্দেশ। A পুরোনো (4.5 আর আগের) model-এর পথ। C পুরো উত্তর আবার লেখায়, আর লম্বা উত্তরে timeout-এর ঝুঁকি। D-র সাথে কাটা stream-এর সম্পর্ক নেই, কারণ উত্তর `max_tokens`-এ থামেনি।

</details>

**MCQ ২.** Which block types cannot be partly recovered after a cut stream?

- **A.** `text` only
- **B.** `tool_use` and thinking
- **C.** All block types can be recovered
- **D.** None, as long as the SDK is used

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Docs অনুযায়ী `tool_use` আর thinking আংশিক উদ্ধার হয় না, তাই সবশেষ text block থেকে শুরু করতে হয়। A উল্টো: text-ই উদ্ধার করা যায়। C আর D ভুল, SDK থাকলেও অর্ধেক `tool_use` বা thinking কাজে লাগে না।

</details>

**MCQ ৩.** In Python, which exception class catches both a dropped connection and an `error` event raised from inside a stream?

- **A.** `anthropic.APIError`
- **B.** `ValueError`
- **C.** `json.JSONDecodeError`
- **D.** `KeyboardInterrupt`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** `APIError` হলো `APIConnectionError` আর `APIStatusError` দুটোরই parent। B SDK-র অন্য কাজে আসে, যেমন খুব লম্বা non-streaming request আটকাতে। C আসে ভুল JSON parse করলে। D আসে ব্যবহারকারী program থামালে।

</details>

**MCQ ৪.** A stream breaks and no text has arrived yet. What is the best next step?

- **A.** Send a continuation request with an empty partial reply
- **B.** Resend the same request
- **C.** Show the customer an error and stop
- **D.** Switch to a Message Batch

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** জোড়ার মতো কিছু নেই, তাই একই request আবার পাঠানোই সহজ। A খালি জিনিস জুড়তে বলে, অর্থহীন। C এক চেষ্টায় হাল ছাড়ে, অথচ এক-দুবার আবার চেষ্টা চলে। D-তে উত্তর কয়েক ঘণ্টা পর্যন্ত লাগতে পারে, live chat-এ চলে না।

</details>

**MCQ ৫.** HaatBot streams a JSON object for the order dashboard and the stream breaks halfway. What should it do?

- **A.** Continue from the partial JSON and join the two parts
- **B.** Resend the whole request
- **C.** Parse the partial JSON and fill missing fields with null
- **D.** Keep the partial JSON as the final answer

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** জোড়া উত্তরে জোড়ার জায়গায় একটা শব্দ দুবার আসতে পারে, যা JSON ভেঙে দেয়। তাই structured output-এ **পুরো request আবার পাঠানো নিরাপদ।** A সেই ঝুঁকি নেয়। C ভুল data বানায়। D অর্ধেক JSON parse-ই হয় না।

</details>

**MCQ ৬.** Why does HaatBot's resume code limit retries with `MAX_TRIES`?

- **A.** The API allows only three continuation requests
- **B.** If the server is overloaded, endless retries only add load and keep the customer waiting
- **C.** Each retry costs a fixed fee
- **D.** The SDK blocks a fourth stream

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** সীমা না থাকলে বিপদের সময় অসীম loop চাপ বাড়ায়, আর customer অপেক্ষাতেই থাকে। A, C আর D বানানো নিয়ম: API এমন কোনো সংখ্যা বা আলাদা fee ঠিক করে না, আর SDK stream আটকায় না।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - Stream ভাঙে network, timeout বা মাঝপথের `error`-এ। **আসা text জমিয়ে রাখুন।**
> - **Claude 4.6 ও পরে:** অর্ধেক উত্তর **user message-এ,** "এরপর থেকে লেখো"।
> - Claude 4.5 ও আগে: অর্ধেক উত্তর assistant message-এর শুরুতে।
> - **`tool_use` আর thinking আংশিক উদ্ধার হয় না।** কিছু না এলে আবার পাঠান।
> - **JSON-এ জোড়া নয়, পুরো request আবার।** চেষ্টা সীমিত রাখুন।

## 3. Images and PDFs · ছবি আর PDF পড়া

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** Claude-কে ছবি কীভাবে পাঠাতে হয়, কোন format চলে, ছবির token কীভাবে গোনা হয়, ছবি আর লেখা কোন ক্রমে দিতে হয়, ছবিতে Claude কোথায় দুর্বল, আর PDF কীভাবে পাঠাতে হয় ও তার সীমা কী।
>
> **In short:** Send an image as an `image` content block (base64, URL or file id) in JPEG, PNG, GIF or WebP. Each 28 by 28 pixel patch costs about one token, and large images are scaled down. Put images and PDFs before your text, and label several images. A PDF goes in a `document` block; Claude reads each page as text plus a page image.

### ভাঙা আমের বাক্স · The damaged mango box

Nusrat Haat থেকে রাজশাহীর আমের একটা box কিনেছে। Box এসেছে চ্যাপ্টা হয়ে, কয়েকটা আম ফাটা। সে HaatBot-কে ছবি পাঠায়: **"Bhai dekhen, box ta puro bhanga."**

আগে HaatBot শুধু লেখা পড়ত, তাই বলত "ছবি দেখতে পারছি না"। এবার সে ছবি দেখবে। Claude-এর কাছে ছবি **আরেকটা content block,** text-এর পাশে:

- **`type: "image"`,** আর একটা `source`।
- **Source তিন রকম:** `base64` (ছবির bytes সরাসরি), `url` (ছবির public link), আর `file` (Chapter 4-এর Files API-এর `file_id`)।
- **Format:** JPEG, PNG, GIF, WebP।

```python
# haatbot/photo.py
import base64
import anthropic

client = anthropic.Anthropic()

with open("nusrat_box.jpg", "rb") as f:
    photo = base64.standard_b64encode(f.read()).decode("utf-8")

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=16000,
    system=(
        "তুমি Haat-এর support assistant। Customer-এর ছবি দেখে ক্ষতির বর্ণনা দাও। "
        "Return-এর সিদ্ধান্ত তুমি দেবে না, শুধু যা দেখছ তা লেখো।"
    ),
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "Image 1:"},
            {"type": "image", "source": {
                "type": "base64",
                "media_type": "image/jpeg",
                "data": photo,
            }},
            {"type": "text", "text": "Order HB-2207. Bhai dekhen, box ta puro bhanga."},
        ],
    }],
)

print(response.content[-1].text)
```

এরকম কিছু আসবে:

```text
ছবিতে box-এর এক কোণা ভেতরে চেপে গেছে, আর উপরের ঢাকনা ছেঁড়া।
অন্তত ৩টা আমের গায়ে ফাটল দেখা যাচ্ছে, একটা থেকে রস বেরিয়েছে।
বাকি আমগুলো বাইরে থেকে ঠিক মনে হচ্ছে।
```

- **ছবি আগে, প্রশ্ন পরে।** Docs বলে Claude সবচেয়ে ভালো কাজ করে যখন ছবি লেখার আগে থাকে।
- **`"Image 1:"` লেবেল।** একাধিক ছবি পাঠালে প্রতিটার আগে এমন ছোট লেবেল দিন, যাতে "দ্বিতীয় ছবিতে" বললে Claude ঠিক ছবি বোঝে।
- **System prompt-এ সীমা টানা:** Claude বর্ণনা দেবে, **return-এর সিদ্ধান্ত নেবে আপনার code বা একজন মানুষ।** ছবি বানানো বা পুরোনো হতে পারে।

*In English: an image is a content block with a base64, URL or file source in JPEG, PNG, GIF or WebP; put images before the text, label several images as "Image 1:", "Image 2:", and let Claude describe the damage while your code or a person makes the refund decision.*

<figure class="diagram">
<svg viewBox="0 0 560 150" role="img" aria-label="One user message with three content blocks in order: a text label Image 1, the image block, then the customer's text question; Claude reads them in that order">
<defs><marker id="cdf05-arrow4" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<text class="start" x="10" y="20">one user message</text>
<rect class="node skip" x="10" y="40" width="120" height="50" rx="8"/><text x="70" y="65">"Image 1:"</text>
<rect class="node down" x="150" y="40" width="140" height="50" rx="8"/><text x="220" y="65">image block</text>
<rect class="node" x="310" y="40" width="120" height="50" rx="8"/><text x="370" y="65">question</text>
<rect class="node up" x="460" y="40" width="90" height="50" rx="10"/><text x="505" y="65">Claude</text>
<path class="arrow" d="M130 65 L148 65" marker-end="url(#cdf05-arrow4)"/>
<path class="arrow" d="M290 65 L308 65" marker-end="url(#cdf05-arrow4)"/>
<path class="arrow" d="M430 65 L458 65" marker-end="url(#cdf05-arrow4)"/>
<text class="note" x="220" y="120">images first, then the text</text>
</svg>
<figcaption>A label, the image, then the question, all in one user message. একই user message-এ লেবেল, ছবি, তারপর প্রশ্ন।</figcaption>
</figure>

### ছবির token · How images are counted

ছবিও token খরচ করে। **Docs অনুযায়ী ছবিকে 28 × 28 pixel-এর টুকরোয় ভাগ করা হয়, প্রতিটা টুকরো মোটামুটি একটা token:**

> **token ≈ ⌈width ÷ 28⌉ × ⌈height ÷ 28⌉**

| ছবির মাপ | হিসাব | Token |
|---|---|---|
| 200 × 200 | 8 × 8 | **64** |
| 1000 × 1000 | 36 × 36 | **1,296** |
| 1000 × 750 | 36 × 27 | **972** |

- **বড় ছবি API নিজে ছোট করে,** aspect ratio ঠিক রেখে। তাই ফোনের 4000 × 3000 ছবি পাঠালে token অসীম হয় না, কিন্তু upload-এ সময় আর bandwidth নষ্ট হয়।
- **ভালো অভ্যাস:** কাজের জন্য যতটুকু দরকার, পাঠানোর আগে নিজেই ছবি ততটুকু ছোট করুন। ভাঙা box দেখতে 1000 pixel যথেষ্ট।

*In English: image tokens are about ⌈width/28⌉ × ⌈height/28⌉, so 1000 × 1000 is about 1,296 tokens; the API scales large images down, but resizing to what the task needs before sending saves upload time.*

### Claude কোথায় দুর্বল · Where vision falls short

Docs কয়েকটা সীমা স্পষ্ট বলে। HaatBot-এর জন্য জরুরিগুলো:

- **গোনা আর মাপ আনুমানিক।** "৩টা আম ফাটা" ঠিক নাও হতে পারে। টাকার হিসাব গোনার উপর রাখবেন না।
- **খারাপ ছবিতে ভুল বাড়ে:** ঝাপসা, উল্টো, বা খুব ছোট (200 pixel-এর কম) ছবি।
- **মানুষ চেনে না।** ছবি দেখে "এটা কে" বলবে না।
- **AI-এ বানানো ছবি নির্ভরযোগ্যভাবে ধরতে পারে না।** তাই বড় টাকার return-এ ছবি একা প্রমাণ না।

*In English: vision counts and measures only approximately, struggles with blurry, rotated or very small images, does not identify people, and cannot reliably spot AI-made images, so a photo alone should not approve a large refund.*

### PDF পড়া · Reading PDFs

Haat-এর আম আসে রাজশাহীর এক supplier থেকে। প্রতি মাসে সে একটা invoice PDF পাঠায়। Karim চায় HaatBot সেটা পড়ে ঠিক করুক, ক্ষতিগ্রস্ত box-এর দাম কার ঘাড়ে।

PDF যায় **`document` block-এ:**

```python
# haatbot/invoice.py
import base64
import anthropic

client = anthropic.Anthropic()

with open("supplier_invoice_dec.pdf", "rb") as f:
    pdf = base64.standard_b64encode(f.read()).decode("utf-8")

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=16000,
    messages=[{
        "role": "user",
        "content": [
            {"type": "document", "source": {
                "type": "base64",
                "media_type": "application/pdf",
                "data": pdf,
            }},
            {"type": "text", "text": "এই invoice-এ পথে ভাঙা box-এর দায় নিয়ে কোনো শর্ত আছে? পাতা নম্বর সহ বলো।"},
        ],
    }],
)

print(response.content[-1].text)
```

- **Source:** `base64`, `url`, বা `file` (Files API)।
- **ভেতরে কী হয়:** **প্রতিটা পাতা একটা ছবিতে বদলানো হয়, আর পাতার লেখা আলাদা করে তুলে পাশে দেওয়া হয়।** তাই Claude লেখা আর পাতার ছবি দুটোই দেখে, table, chart আর stamp সহ।
- **খরচ:** প্রতি পাতায় সাধারণত **1,500 থেকে 3,000 text token,** লেখা কতটা ঘন তার উপর। সাথে পাতার ছবির token। আলাদা কোনো PDF fee নেই।
- **সীমা:** একটা request-এ সর্বোচ্চ **600 পাতা** (request-এর context window 1M-এর কম হলে 100 পাতা), আর request-এর মোট মাপ **128 MB।** Password বা encryption দেওয়া PDF চলে না।
- **`.docx` বা `.xlsx` document block-এ চলে না।** আগে PDF বা text-এ বদলে নিন।
- **ক্রম:** ছবির মতোই, **PDF আগে, প্রশ্ন পরে।**

*In English: a PDF goes in a `document` block; each page becomes an image plus its extracted text, costing about 1,500 to 3,000 text tokens a page plus image tokens; a request holds up to 600 pages (100 under a 1M context window) and 128 MB; encrypted PDFs and Office formats are not accepted; put the PDF before the question.*

> [!WARNING]
> **Exam trap:** ধরে নেওয়া যে PDF থেকে Claude শুধু লেখা পায়। **প্রতিটা পাতা ছবি হিসেবেও যায়,** তাই chart আর scan করা পাতাও পড়া যায়, আর খরচ শুধু লেখার token না। আরেকটা ফাঁদ: ছবি বা PDF প্রশ্নের **পরে** বসানো। Docs বলে **আগে** দিন।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **কম প্রশ্ন, দ্রুত সমাধান:** ছবি দেখলে HaatBot-কে "কী হয়েছে বলুন" জিজ্ঞেস করতে হয় না।
- **খরচ বোঝা:** 50 পাতার PDF মানে প্রতি প্রশ্নে লাখখানেক token হতে পারে। হিসাব জানলে আগেই ছোট করবেন।
- **সঠিক দায়িত্ব ভাগ:** ছবি বর্ণনা Claude-এর, টাকার সিদ্ধান্ত code বা মানুষের।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Claude-কে ছবি পাঠানোর তিনটা source type কী?</summary>

**`base64`, `url` আর `file`।** File মানে Files API-এর `file_id`।

</details>

<details class="quiz">
<summary>২. একটা 560 × 280 pixel ছবিতে মোটামুটি কত token?</summary>

**⌈560 ÷ 28⌉ × ⌈280 ÷ 28⌉ = 20 × 10 = 200 token।**

</details>

<details class="quiz">
<summary>৩. PDF-এর প্রতিটা পাতা Claude কীভাবে দেখে?</summary>

**পাতার ছবি আর পাতা থেকে তোলা লেখা, দুটোই।** তাই table, chart আর stamp-ও পড়তে পারে।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. Customers send up to four photos of a damaged order. HaatBot puts the customer's question first, then the four images with no labels. Claude often mixes up "the second photo" and "the last photo". How would you restructure the request?</summary>

**সমাধান:**

1. **ছবিগুলো আগে, প্রশ্ন পরে।** Docs বলে ছবি লেখার আগে থাকলে Claude ভালো কাজ করে।
2. প্রতিটা ছবির আগে **ছোট text লেবেল** দিন: `"Image 1:"`, `"Image 2:"`, এভাবে।
3. প্রশ্নে সেই লেবেল ব্যবহার করুন, যেমন "Image 2-তে কী ভাঙা?"।
4. প্রতিটা ছবি পাঠানোর আগে দরকার মতো ছোট করুন, যাতে token আর upload দুটোই কমে।

</details>

<details class="quiz">
<summary>Scenario ২. A customer uploads a photo of a cracked mango box and asks for a full refund of ৳4,800. The team wants HaatBot to approve refunds automatically whenever Claude says the box looks damaged. What is the risk, and what design would you suggest?</summary>

**ঝুঁকি:** Claude ছবি বর্ণনা ভালো করে, কিন্তু **AI-এ বানানো বা পুরোনো ছবি নির্ভরযোগ্যভাবে ধরতে পারে না,** আর গোনাও আনুমানিক। শুধু ছবির উপর বড় টাকা ছেড়ে দিলে প্রতারণার সুযোগ তৈরি হয়।

**ভালো নকশা:**

1. Claude **শুধু বর্ণনা দেবে,** সিদ্ধান্ত না।
2. **Code নিয়ম চালাবে:** order-এর তারিখ, আগের return-এর ইতিহাস, টাকার পরিমাণ।
3. একটা সীমার বেশি টাকা হলে **একজন মানুষ অনুমোদন দেবে।** (মানুষের অনুমোদনের পুরো নকশা post #07-এ।)

</details>

#### MCQ

**MCQ ১.** Which image formats can you send to Claude?

- **A.** JPEG, PNG, GIF, WebP
- **B.** JPEG and PNG only
- **C.** Any format, including HEIC and TIFF
- **D.** Only images inside a PDF

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** Docs-এর তালিকায় এই চারটা। B অসম্পূর্ণ। C ভুল, এর বাইরের format আগে বদলে নিতে হয়। D ভুল, ছবি সরাসরি `image` block-এ যায়।

</details>

**MCQ ২.** About how many tokens does a 1000 × 1000 pixel image use?

- **A.** About 750
- **B.** About 1,296
- **C.** About 1,000,000
- **D.** Images are free

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** ⌈1000 ÷ 28⌉ = 36, আর 36 × 36 = **1,296।** A ভুল সূত্র থেকে আসে। C pixel-এর সংখ্যা, token না। D ভুল, ছবি input token হিসেবে বিল হয়।

</details>

**MCQ ৩.** Where should images and PDFs go in a user message?

- **A.** After the question
- **B.** Before the question
- **C.** In the system prompt only
- **D.** In a separate request

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Docs বলে ছবি আর PDF লেখার আগে দিলে Claude ভালো কাজ করে। A কাজ করে, কিন্তু সুপারিশ না। C ভুল, ছবি আর document যায় message-এর content-এ। D ভুল, আলাদা request-এ Claude প্রশ্ন আর ছবি একসাথে দেখে না।

</details>

**MCQ ৪.** How does Claude read a PDF page?

- **A.** As extracted text only
- **B.** As a page image only
- **C.** As a page image plus the text extracted from that page
- **D.** As OCR output that you must run first

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** প্রতিটা পাতা ছবিতে বদলায়, আর তোলা লেখা পাশে দেওয়া হয়। A আর B অর্ধেক সত্য। D ভুল, আপনাকে আগে কিছু চালাতে হয় না।

</details>

**MCQ ৫.** A 40-page PDF has dense text. Roughly how many text tokens should you budget for its pages, before image tokens?

- **A.** 400 to 800
- **B.** 6,000 to 12,000
- **C.** 60,000 to 120,000
- **D.** 600,000 to 1,200,000

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** প্রতি পাতায় 1,500 থেকে 3,000 text token, তাই 40 × 1,500 = 60,000 থেকে 40 × 3,000 = 120,000। A আর B দশ বা একশো গুণ কম ধরে। D দশ গুণ বেশি ধরে।

</details>

**MCQ ৬.** Which file can you NOT send in a `document` block?

- **A.** A standard PDF
- **B.** A plain text file
- **C.** A password-protected PDF
- **D.** A scanned PDF with no text layer

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Password বা encryption দেওয়া PDF চলে না। A আর B চলে। D-ও চলে, কারণ প্রতিটা পাতা ছবি হিসেবেও যায়, তাই Claude scan করা লেখা পড়তে পারে।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - ছবি: **`image` block,** source `base64`, `url` বা `file`। JPEG, PNG, GIF, WebP।
> - **token ≈ ⌈w ÷ 28⌉ × ⌈h ÷ 28⌉।** বড় ছবি API ছোট করে, আপনি আগেই ছোট করুন।
> - **ছবি আর PDF আগে, প্রশ্ন পরে।** একাধিক ছবিতে `"Image 1:"` লেবেল।
> - PDF: **`document` block,** প্রতিটা পাতা **ছবি আর লেখা।** 600 পাতা, 128 MB।
> - **Claude বর্ণনা দেয়, টাকার সিদ্ধান্ত code বা মানুষ।**

## 4. Files API · একবার upload, বারবার ব্যবহার

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** Files API কী সমস্যা মেটায়, file কীভাবে upload করে `file_id` পেতে হয়, message-এ কীভাবে ব্যবহার করতে হয়, কোন file কোন block-এ যায়, সীমা আর খরচ কত, আর কোন ভুল ধারণা পরীক্ষায় আসে।
>
> **In short:** Upload a file once with `client.files.upload` and get a `file_id`, then reference it in `document` or `image` blocks with `{"type": "file", "file_id": ...}` instead of re-sending bytes. The API is out of beta. Upload, list and delete are free, but the file's content is billed as input tokens on every request that uses it. Files belong to a workspace, and uploaded files cannot be downloaded back.

### Locker-এর টোকেন · Upload once, keep the receipt

Haat-এর return policy একটা 12 পাতার PDF। HaatBot প্রতিটা return-এর প্রশ্নে সেটা Claude-কে দেখায়। Chapter 3-এর পথে **প্রতিবার পুরো PDF base64 করে পাঠাতে হয়।** দিনে কয়েক হাজার chat মানে একই bytes কয়েক হাজার বার upload।

বাজারের মালপত্র রাখার locker-এর কথা ভাবুন। একবার ব্যাগ রাখলে একটা **টোকেন** দেয়। এরপর শুধু টোকেন দেখালেই চলে, ব্যাগ আবার বয়ে আনতে হয় না।

**Files API ঠিক এই টোকেন দেয়: `file_id`।**

```python
# haatbot/upload_policy.py
import anthropic

client = anthropic.Anthropic()

with open("haat_return_policy.pdf", "rb") as f:
    uploaded = client.files.upload(
        file=("haat_return_policy.pdf", f, "application/pdf"),
    )

print(uploaded.id)
```

```text
file_011CNha8iCJcU1wXNR6q4V8w
```

এই id রেখে দিন (config বা database-এ)। এরপর প্রতিটা message-এ:

```python
# haatbot/policy_answer.py
import anthropic

client = anthropic.Anthropic()
POLICY_FILE_ID = "file_011CNha8iCJcU1wXNR6q4V8w"

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=16000,
    messages=[{
        "role": "user",
        "content": [
            {"type": "document", "source": {"type": "file", "file_id": POLICY_FILE_ID}},
            {"type": "text", "text": "Aam er box 5 din por return kora jabe?"},
        ],
    }],
)

print(response.content[-1].text)
```

- **`client.files.upload`:** Files API এখন **beta-র বাইরে।** কোনো beta header লাগে না। পুরোনো লেখায় `client.beta.files` আর `files-api-2025-04-14` header দেখবেন, সেটা পুরোনো পথ।
- **`{"type": "file", "file_id": ...}`:** Chapter 3-এর `base64` source-এর জায়গায় বসে। বাকি block একই।

*In English: upload once with `client.files.upload` to get a `file_id`, store it, and reference it with a `file` source in later requests; the Files API is out of beta and needs no beta header.*

<figure class="diagram">
<svg viewBox="0 0 560 175" role="img" aria-label="Upload the policy PDF once and get a file_id; then many requests reference the same file_id instead of sending the bytes again; each request is still billed for the file's content as input tokens">
<defs><marker id="cdf05-arrow5" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node down" x="10" y="60" width="130" height="50" rx="8"/><text x="75" y="85">policy PDF</text>
<rect class="node" x="180" y="60" width="140" height="50" rx="10"/><text x="250" y="85">file_id</text>
<rect class="node up" x="380" y="10" width="170" height="40" rx="8"/><text x="465" y="30">chat 1</text>
<rect class="node up" x="380" y="65" width="170" height="40" rx="8"/><text x="465" y="85">chat 2</text>
<rect class="node up" x="380" y="120" width="170" height="40" rx="8"/><text x="465" y="140">chat 3000</text>
<path class="arrow" d="M140 85 L178 85" marker-end="url(#cdf05-arrow5)"/>
<path class="arrow" d="M320 75 L378 32" marker-end="url(#cdf05-arrow5)"/>
<path class="arrow" d="M320 85 L378 85" marker-end="url(#cdf05-arrow5)"/>
<path class="arrow" d="M320 95 L378 138" marker-end="url(#cdf05-arrow5)"/>
<text class="note" x="160" y="40">upload once</text>
<text class="note" x="250" y="150">still billed as input</text>
</svg>
<figcaption>Upload once, then every chat points at the same file_id; the content is still billed as input tokens each time. একবার upload, তারপর প্রতিটা chat একই file_id দেখায়; তবু প্রতিবার content input token হিসেবে বিল হয়।</figcaption>
</figure>

### কোন file কোথায় · Which file goes in which block

| File | Block |
|---|---|
| PDF, plain text | **`document`** |
| JPEG, PNG, GIF, WebP | **`image`** |
| Dataset বা অন্য file, code execution tool-এর জন্য | **`container_upload`** |

*In English: PDFs and plain text go in `document` blocks, images in `image` blocks, and other files for the code execution tool in `container_upload` blocks.*

### সীমা, খরচ আর নিয়ম · Limits, cost and rules

- **মাপ:** একটা file সর্বোচ্চ **500 MB।** Organization-এর মোট জায়গা 1 TB।
- **কতদিন থাকে:** **মুছে না ফেলা পর্যন্ত।** চাইলে upload-এর সময় মেয়াদ দিতে পারেন (1 ঘণ্টা থেকে 90 দিন), পরে বদলানো যায় না। File upload-এর পর বদলানো বা নাম পাল্টানো যায় না।
- **খরচ:** upload, list, metadata পড়া আর delete **বিনামূল্যে।** কিন্তু **message-এ ব্যবহার করা file-এর content প্রতিবার input token হিসেবে বিল হয়।**
- **Download:** **নিজের upload করা file ফেরত download করা যায় না।** শুধু code execution tool বা skill-এর বানানো file download হয়।
- **Workspace:** file যে workspace-এ upload হয়েছে, **সেই workspace-এর মধ্যেই** ব্যবহার করা যায়।
- **নিরাপত্তা:** Docs সতর্ক করে, **customer-এর পাঠানো `file_id` কখনো সরাসরি ব্যবহার করবেন না।** একই workspace-এর অন্য কারো file হতে পারে।
- **Platform:** Claude API-তে আছে। Amazon Bedrock আর Google-এর নিজের চালানো Vertex AI-তে Files API নেই, সেখানে base64-ই পথ।

*In English: files up to 500 MB persist until deleted or until an optional expiry, file operations are free but content is billed as input tokens on every use, uploaded files cannot be downloaded, files are scoped to their workspace, and you should never trust a `file_id` that comes from an end user.*

> [!WARNING]
> **Exam trap:** ধরে নেওয়া যে Files API token বাঁচায়। **বাঁচায় upload-এর bandwidth আর code-এর ঝামেলা,** token না: file-এর content প্রতিটা request-এ আবার input token হিসেবে গোনা হয়। একই content বারবার পাঠানোর খরচ কমাতে **prompt caching** লাগে, Files API না। আরেকটা ফাঁদ: upload করা file পরে download করার পরিকল্পনা। **নিজের upload করা file download হয় না।**

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **ছোট request:** কয়েক MB-এর PDF বারবার base64 করে পাঠানো ধীর। `file_id` কয়েক byte।
- **সঠিক খরচের হিসাব:** "Files API দিয়ে token কমবে" ভাবলে বাজেট ভুল হবে।
- **নিরাপত্তা:** বাইরে থেকে আসা `file_id` বিশ্বাস করলে অন্যের file Claude-এর সামনে চলে যেতে পারে।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Upload করা file message-এ কীভাবে দেখাবেন?</summary>

**`document` বা `image` block-এর source-এ `{"type": "file", "file_id": "..."}`।**

</details>

<details class="quiz">
<summary>২. Files API ব্যবহার করলে কি file-এর content-এর token খরচ বন্ধ হয়?</summary>

**না।** Upload আর file-এর কাজ বিনামূল্যে, কিন্তু প্রতিটা request-এ content input token হিসেবে বিল হয়।

</details>

<details class="quiz">
<summary>৩. নিজের upload করা PDF কি পরে download করা যায়?</summary>

**না।** শুধু code execution tool বা skill-এর বানানো file download হয়।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. HaatBot sends the same 12-page return-policy PDF as base64 in every chat. A teammate moves it to the Files API and promises the token bill will drop sharply. A month later the token bill is almost unchanged. Explain why, and what would actually reduce the bill.</summary>

**কেন বদলায়নি:** Files API **upload বাঁচায়, token না।** `file_id` দিয়ে দেখানো file-এর content প্রতিটা request-এ আগের মতোই **input token হিসেবে বিল হয়।**

**যা আসলে খরচ কমায়:**

1. **Prompt caching:** policy-টা request-এর শুরুর দিকে একই জায়গায় রাখুন আর cache করুন, যাতে বারবার পড়া অংশ কম দামে যায়।
2. **ছোট করা:** 12 পাতার মধ্যে প্রশ্নের জন্য যে অংশ লাগে শুধু সেটা পাঠান, বা policy-র একটা ছোট text সারাংশ বানান।

Files API রাখুন: request ছোট আর code পরিষ্কার হয়েছে। শুধু খরচের প্রতিশ্রুতিটা ভুল ছিল।

</details>

<details class="quiz">
<summary>Scenario ২. HaatBot's web form lets customers upload a receipt, and the browser sends back the `file_id` in later chat messages. A security review flags this. What is the problem, and how would you fix it?</summary>

**সমস্যা:** file workspace-এর সবার কাছে দৃশ্যমান। Customer যদি অন্য কোনো `file_id` বসিয়ে দেয়, HaatBot **অন্য কারো file Claude-কে দেখাতে পারে।** Docs স্পষ্ট বলে, end user-এর দেওয়া `file_id` কখনো গ্রহণ করবেন না।

**সমাধান:**

1. `file_id` **server-এ রাখুন,** customer-এর order বা session-এর সাথে বাঁধা।
2. Browser পায় শুধু আপনার নিজের receipt নম্বর। Server সেটা থেকে `file_id` খুঁজে নেয়, আর দেখে সেটা এই customer-এর কি না।

</details>

#### MCQ

**MCQ ১.** Which call uploads a file in the current Python SDK?

- **A.** `client.files.upload(...)` with no beta header
- **B.** `client.beta.files.upload(...)` with the `files-api-2025-04-14` header, always required
- **C.** `client.messages.upload(...)`
- **D.** `client.uploads.create(...)`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** Files API beta-র বাইরে, তাই `client.files`। B পুরোনো beta পথ, এখন বাধ্যতামূলক না। C আর D এমন কোনো method নেই।

</details>

**MCQ ২.** A request references a PDF by `file_id`. How is the PDF's content billed?

- **A.** Not at all, because file operations are free
- **B.** Once, at upload time
- **C.** As input tokens on every request that uses it
- **D.** As output tokens

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Upload আর ব্যবস্থাপনা বিনামূল্যে, কিন্তু content প্রতিটা ব্যবহারে input token। A আর B এই দুটো জিনিস গুলিয়ে ফেলে। D ভুল, পাঠানো জিনিস input।

</details>

**MCQ ৩.** In which content block does an uploaded PNG go?

- **A.** `document`
- **B.** `image`
- **C.** `container_upload`
- **D.** `tool_result` only

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** ছবি যায় `image` block-এ। A PDF আর text-এর জন্য। C code execution tool-এর file-এর জন্য। D ভুল, ছবির জন্য `tool_result` বাধ্যতামূলক না।

</details>

**MCQ ৪.** HaatBot uploaded a supplier invoice last month and lost the original. Can it download the file back from the Files API?

- **A.** Yes, any file can be downloaded
- **B.** No, files you upload cannot be downloaded; only files made by code execution or skills can
- **C.** Yes, but only within 24 hours
- **D.** Yes, with the beta header

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** নিজের upload করা file download হয় না। তাই মূল file নিজের storage-এ রাখুন। A, C আর D এমন সুবিধা ধরে নেয় যা নেই।

</details>

**MCQ ৫.** Which statement about file scope is true?

- **A.** A `file_id` works in every workspace of every organization
- **B.** Files are scoped to the workspace where they were uploaded
- **C.** Each API key sees only the files it uploaded itself
- **D.** Files are deleted automatically after 24 hours

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** File তার workspace-এর ভেতরে থাকে, আর সেই workspace-এর যেকোনো key সেটা পড়তে পারে। তাই C ভুল। A বেশি বড় করে ধরে। D ভুল, file মুছে না ফেলা বা নিজের দেওয়া মেয়াদ শেষ না হওয়া পর্যন্ত থাকে।

</details>

**MCQ ৬.** HaatBot runs on Amazon Bedrock. How should it send the return-policy PDF?

- **A.** With a Files API `file_id`
- **B.** As base64 in a `document` block
- **C.** As a URL inside the system prompt text
- **D.** PDFs are not supported on Bedrock

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Bedrock-এ Files API নেই, আর PDF-এর জন্য base64-ই পথ। A সেখানে চলে না। C-তে link শুধু লেখা, Claude সেটা খুলে পড়ে না। D ভুল, PDF চলে, base64 দিয়ে।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **একবার upload, `file_id` রাখুন,** source-এ `{"type": "file", "file_id": ...}`।
> - Files API **beta-র বাইরে:** `client.files`, কোনো header নেই।
> - **File-এর কাজ বিনামূল্যে, content প্রতিবার input token।** Token কমাতে caching।
> - **নিজের upload করা file download হয় না।** File থাকে নিজের workspace-এ।
> - **Customer-এর দেওয়া `file_id` বিশ্বাস করবেন না।**

## 5. Message Batches · রাতের courier van

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** Message Batches কখন ঠিক আর কখন ভুল পছন্দ, batch কীভাবে বানাতে আর তার অবস্থা দেখতে হয়, ফলাফল কীভাবে `custom_id` দিয়ে মেলাতে হয়, চার রকম ফলাফলে কী করতে হয়, আর সীমা ও খরচ কত।
>
> **In short:** Message Batches run many Messages API requests asynchronously at 50% of the normal price. A batch holds up to 100,000 requests or 256 MB; most finish within an hour, and any not done in 24 hours expire. Results come in any order, so match them by `custom_id`. Only succeeded requests are billed. Batches do not stream, so they suit work that can wait, never a live chat.

### রাতের courier van · Work that can wait

দিনে Haat-এর দোকানে কয়েকটা জিনিস **এখনই** লাগে: customer-এর প্রশ্নের উত্তর, order-এর খবর। সেগুলো যায় motorbike-এ, দ্রুত, কিন্তু দামি।

আরেক রকম কাজ আছে যেটা **সকালের মধ্যে হলেই চলে।** দিনের সব product review পড়ে ঠিক করা: কোনটা খুশি, কোনটা রাগ, আর সমস্যা কোথায় (delivery, প্যাকিং, মান)। Karim সকালে এগুলো dashboard-এ দেখতে চায়। এগুলো যায় **রাতের courier van-এ:** সব মাল একসাথে, ধীরে, **অর্ধেক ভাড়ায়।**

**Message Batches হলো সেই van:**

- **অর্ধেক দাম:** batch-এর সব token-এর বিল **সাধারণ দামের 50%।**
- **ধীর:** বেশিরভাগ batch **এক ঘণ্টার মধ্যে** শেষ হয়। **24 ঘণ্টার মধ্যে** যা শেষ হয় না, সেগুলো expire হয়।
- **বড়:** এক batch-এ সর্বোচ্চ **100,000 request বা 256 MB,** যেটা আগে আসে।
- **Stream নেই:** batch-এর request-এ `stream` দেওয়া যায় না।

তাই প্রথম প্রশ্ন সবসময়: **কাজটা কি অপেক্ষা করতে পারে?** পারলে van। না পারলে motorbike, মানে সাধারণ Messages API।

*In English: Message Batches cost 50% of normal prices, hold up to 100,000 requests or 256 MB, usually finish within an hour and expire after 24 hours, and cannot stream; use them only for work that can wait.*

<figure class="diagram">
<svg viewBox="0 0 560 225" role="img" aria-label="The night batch: the day's reviews become requests with custom_ids, the batch is created, it stays in_progress until it ends within 24 hours, and the results come back in any order to be matched by custom_id for the morning dashboard">
<defs><marker id="cdf05-arrow6" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node down" x="10" y="20" width="160" height="50" rx="8"/><text x="90" y="45">day's reviews</text>
<rect class="node" x="200" y="20" width="160" height="50" rx="8"/><text x="280" y="45">batch create</text>
<rect class="node skip" x="390" y="20" width="160" height="50" rx="8"/><text x="470" y="45">in_progress</text>
<rect class="node" x="390" y="140" width="160" height="50" rx="8"/><text x="470" y="165">ended</text>
<rect class="node" x="200" y="140" width="160" height="50" rx="8"/><text x="280" y="165">match custom_id</text>
<rect class="node up" x="10" y="140" width="160" height="50" rx="8"/><text x="90" y="165">morning board</text>
<path class="arrow" d="M170 45 L198 45" marker-end="url(#cdf05-arrow6)"/>
<path class="arrow" d="M360 45 L388 45" marker-end="url(#cdf05-arrow6)"/>
<path class="arrow" d="M470 70 L470 138" marker-end="url(#cdf05-arrow6)"/>
<path class="arrow" d="M390 165 L362 165" marker-end="url(#cdf05-arrow6)"/>
<path class="arrow" d="M200 165 L172 165" marker-end="url(#cdf05-arrow6)"/>
<text class="note" x="470" y="108">most within 1 hour</text>
<text class="note" x="280" y="210">results come in any order</text>
<text class="note" x="90" y="95">custom_id on each</text>
</svg>
<figcaption>Reviews go in at night with a custom_id each; when the batch ends, results come back in any order and are matched by custom_id. রাতে প্রতিটা review নিজের custom_id নিয়ে যায়; batch শেষ হলে ফলাফল যেকোনো ক্রমে আসে, মেলাতে হয় custom_id দিয়ে।</figcaption>
</figure>

### Van-এ মাল তোলা · Creating the batch

রাত ১১টায় HaatBot দিনের review জোগাড় করে batch পাঠায়। প্রতিটা request-এ দুটো জিনিস: **`custom_id`** (আপনার নিজের নাম, ফলাফল মেলানোর জন্য) আর **`params`** (সাধারণ Messages API request, `stream` ছাড়া)।

```python
# haatbot/night_batch.py
import anthropic
from anthropic.types.message_create_params import MessageCreateParamsNonStreaming
from anthropic.types.messages.batch_create_params import Request

client = anthropic.Anthropic()

reviews = {
    "rev-20261219-0001": "Aam gula khub mishti, abar nibo!",
    "rev-20261219-0002": "Box bhanga chilo, 3 ta aam nosto.",
    "rev-20261219-0003": "Delivery 2 din late, kintu maal valo.",
}

INSTRUCTION = (
    "Classify this Haat product review. Reply with exactly two words: "
    "sentiment (positive, negative or mixed) and problem "
    "(none, delivery, packing or quality).\n\nReview: "
)

batch = client.messages.batches.create(
    requests=[
        Request(
            custom_id=review_id,
            params=MessageCreateParamsNonStreaming(
                model="claude-haiku-5-5",
                max_tokens=1024,
                messages=[{"role": "user", "content": INSTRUCTION + text}],
            ),
        )
        for review_id, text in reviews.items()
    ]
)

print(batch.id, batch.processing_status)
```

```text
msgbatch_01HkcTjaV5uDC8jWR4ZsDV8d in_progress
```

- **`custom_id`:** 1 থেকে 64 অক্ষর, শুধু অক্ষর, সংখ্যা, `-` আর `_`। **Batch-এর মধ্যে আলাদা।** Review-এর নিজের id ব্যবহার করলে মেলানো সহজ।
- **`MessageCreateParamsNonStreaming`:** নামেই বলা, stream ছাড়া।
- **`claude-haiku-5-5`:** ছোট, সোজা কাজ, তাই ছোট model। Batch-এর 50% ছাড় তার উপরে আরও বাঁচায়।
- **আগে একটা পরীক্ষা:** batch-এর request-এর ভুল ধরা পড়ে **পুরো batch শেষ হওয়ার পরে।** তাই একই `params` দিয়ে আগে **একটা সাধারণ Messages API call** চালিয়ে দেখে নিন।

*In English: each batch request has your own `custom_id` (1 to 64 letters, digits, `-` or `_`, unique in the batch) and normal non-streaming `params`; try one request on the Messages API first, because batch validation errors only show up after the whole batch ends.*

### সকালে মাল নামানো · Polling and reading results

Batch-এর `processing_status` তিন রকম: **`in_progress`** (চলছে), **`canceling`** (বাতিল করতে বলেছেন), **`ended`** (সব request শেষ)। শেষ হলে ফলাফল পড়ুন:

```python
# haatbot/morning_results.py
import time
import anthropic

client = anthropic.Anthropic()
BATCH_ID = "msgbatch_01HkcTjaV5uDC8jWR4ZsDV8d"

while client.messages.batches.retrieve(BATCH_ID).processing_status != "ended":
    time.sleep(300)

labels, retry, fix = {}, [], []

for result in client.messages.batches.results(BATCH_ID):
    kind = result.result.type
    if kind == "succeeded":
        message = result.result.message
        labels[result.custom_id] = message.content[-1].text.strip()
    elif kind == "errored" and result.result.error.type == "invalid_request":
        fix.append(result.custom_id)
    else:
        retry.append(result.custom_id)

print(labels)
print("fix:", fix, "| retry:", retry)
```

```text
{'rev-20261219-0002': 'negative packing', 'rev-20261219-0001': 'positive none', 'rev-20261219-0003': 'mixed delivery'}
fix: [] | retry: []
```

লক্ষ করুন, **ফলাফল 0002, 0001, 0003 ক্রমে এসেছে।** Docs বলে ফলাফল যেকোনো ক্রমে আসতে পারে। **তাই list-এর জায়গা দিয়ে না, `custom_id` দিয়ে মেলান।**

চার রকম ফলাফল:

| `result.type` | মানে | কী করবেন | বিল? |
|---|---|---|---|
| `succeeded` | উত্তর এসেছে | `message` পড়ুন | **হ্যাঁ, 50% দামে** |
| `errored` | ভুল হয়েছে | `invalid_request` হলে **request ঠিক করুন,** অন্য error হলে আবার পাঠান | না |
| `canceled` | আপনি বাতিল করেছেন | দরকার হলে আবার পাঠান | না |
| `expired` | 24 ঘণ্টায় শেষ হয়নি | **আবার পাঠান** | না |

আরও দুটো তথ্য:

- **ফলাফল 29 দিন থাকে।** এরপর batch দেখা যায়, কিন্তু ফলাফল download হয় না। তাই সকালেই নিজের database-এ রাখুন।
- **Prompt caching batch-এর সাথেও চলে,** ছাড় দুটো একসাথে পাওয়া যায়। তবে batch-এ cache hit নিশ্চিত না, সর্বোচ্চ চেষ্টা মাত্র।

*In English: poll `processing_status` until `ended`, then read results and match them by `custom_id` because they come in any order; only `succeeded` is billed, fix `invalid_request` errors, resend other errors and expired requests, and save results within 29 days.*

> [!WARNING]
> **Exam trap:** ফলাফল request-এর ক্রমে আসবে ধরে নিয়ে list-এর index দিয়ে মেলানো। **ক্রম নিশ্চিত না, `custom_id` দিয়ে মেলান।** আরেকটা ফাঁদ: live chat-এ খরচ কমাতে batch ব্যবহার। **Batch stream করে না, আর ফলাফল আসতে 24 ঘণ্টা পর্যন্ত লাগতে পারে।** যে customer এখন অপেক্ষা করছে, তার জন্য batch না।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **অর্ধেক খরচ:** রাতের review, পুরোনো product-এর বর্ণনা, মাসের report: এমন কাজে batch সরাসরি বিল অর্ধেক করে।
- **ঠিক জায়গায় ঠিক যন্ত্র:** পরীক্ষায় প্রায়ই প্রশ্ন আসে, কোন কাজ batch-এ যাবে আর কোনটা না।
- **ভুল ফলাফল এড়ানো:** ক্রম ধরে মেলালে এক review-এর লেবেল অন্য review-এ বসে যায়, আর dashboard চুপচাপ ভুল দেখায়।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Batch-এ কত ছাড়, আর সর্বোচ্চ কতক্ষণ লাগতে পারে?</summary>

**50% ছাড়।** বেশিরভাগ এক ঘণ্টায় শেষ হয়, আর **24 ঘণ্টায়** যা শেষ হয় না তা expire হয়।

</details>

<details class="quiz">
<summary>২. ফলাফল request-এর সাথে কীভাবে মেলাবেন?</summary>

**`custom_id` দিয়ে।** ফলাফল যেকোনো ক্রমে আসতে পারে।

</details>

<details class="quiz">
<summary>৩. কোন ফলাফলের বিল হয়?</summary>

**শুধু `succeeded`।** `errored`, `canceled` আর `expired`-এর বিল হয় না।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. To cut costs during the Eid rush, a manager asks the team to send all of HaatBot's live customer chats through Message Batches. Which parts of HaatBot's work should move to batches, and which should not? Explain why.</summary>

**Batch-এ যাবে না:** **live chat।** Batch stream করে না, আর ফলাফল আসতে এক ঘণ্টা থেকে 24 ঘণ্টা পর্যন্ত লাগতে পারে। Customer উত্তরের জন্য অপেক্ষা করছে।

**Batch-এ যাবে:** যে কাজ সকালের মধ্যে হলেই চলে:

1. রাতের **review classify** করা।
2. Product-এর **বর্ণনা** নতুন করে লেখা।
3. দিনের chat-এর **সারাংশ** বানিয়ে Karim-এর report।

এভাবে খরচ কমে, কিন্তু customer-এর অভিজ্ঞতা নষ্ট হয় না।

</details>

<details class="quiz">
<summary>Scenario ২. HaatBot's morning job reads batch results into a list and assigns the label at position i to review i. The dashboard starts showing happy reviews tagged "packing" and angry ones tagged "none". What went wrong, and how do you fix it?</summary>

**কী ভুল:** **batch-এর ফলাফল যেকোনো ক্রমে আসতে পারে।** Index দিয়ে মেলালে এক review-এর লেবেল আরেক review-এ বসে।

**সমাধান:**

1. প্রতিটা request-এ একটা অর্থপূর্ণ, আলাদা **`custom_id`** দিন, যেমন review-এর নিজের id।
2. ফলাফল পড়ার সময় **`result.custom_id` দিয়ে** dictionary-তে রাখুন, আর সেখান থেকে review-এর সাথে মেলান।
3. ভুল করে বসানো পুরোনো লেবেলগুলো এভাবে আবার হিসাব করুন।

</details>

#### MCQ

**MCQ ১.** What discount do Message Batches give?

- **A.** 10%
- **B.** 25%
- **C.** 50%
- **D.** 90%

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Batch-এর সব token সাধারণ দামের 50%-এ বিল হয়। A আর B কম ধরে। D-র মতো বড় ছাড় prompt caching-এর cache read-এর সাথে গুলিয়ে ফেলা।

</details>

**MCQ ২.** What happens to batch requests that are not processed within 24 hours?

- **A.** They keep running until done
- **B.** They expire and are not billed
- **C.** They are billed at the full price
- **D.** They are moved to a new batch automatically

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** 24 ঘণ্টায় শেষ না হলে `expired`, আর তার বিল হয় না। আবার পাঠাতে হয় নিজে। A ভুল, সময়সীমা আছে। C ভুল, expired-এর বিল নেই। D ভুল, নিজে থেকে কিছু হয় না।

</details>

**MCQ ৩.** Which parameter can a batch request NOT use?

- **A.** `tools`
- **B.** `system`
- **C.** `stream: true`
- **D.** `max_tokens: 1024`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Batch-এ stream চলে না। A, B আর D সাধারণ Messages API-এর মতোই চলে।

</details>

**MCQ ৪.** Which of these is a valid `custom_id`?

- **A.** `rev 2026/12/19 #1`
- **B.** `rev-20261219-0001`
- **C.** An empty string
- **D.** A 100-character string

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** শুধু অক্ষর, সংখ্যা আর `-`, দৈর্ঘ্য 1 থেকে 64-এর মধ্যে। A-তে space, `/` আর `#` চলে না। C খুব ছোট, D খুব লম্বা।

</details>

**MCQ ৫.** A batch of 1,000 reviews ends with 990 `succeeded`, 6 `errored` and 4 `expired`. How many requests are billed?

- **A.** 1,000
- **B.** 996
- **C.** 990
- **D.** 994

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** শুধু `succeeded`-এর বিল হয়, তাই **990।** A সবগুলো ধরে। B errored-ও ধরে (990 + 6)। D expired-ও ধরে (990 + 4)।

</details>

**MCQ ৬.** A batch request has a typo in a parameter name. When does HaatBot find out?

- **A.** Immediately, when the batch is created
- **B.** After the whole batch has ended, as an `errored` result
- **C.** Never, the parameter is ignored
- **D.** When the stream starts

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Batch-এর request-এর যাচাই পরে হয়, আর ভুল আসে batch শেষ হলে `errored` ফলাফল হিসেবে। তাই আগে একটা সাধারণ call দিয়ে পরীক্ষা করুন। A ধরে নেয় সাথে সাথে যাচাই হয়। C ভুল, ভুল ধরা পড়ে। D ভুল, batch stream করে না।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **Batch = 50% দাম, stream নেই।** বেশিরভাগ এক ঘণ্টায়, সর্বোচ্চ 24 ঘণ্টা।
> - সর্বোচ্চ **100,000 request বা 256 MB।** ফলাফল থাকে **29 দিন।**
> - **ফলাফল যেকোনো ক্রমে, মেলান `custom_id` দিয়ে।**
> - **শুধু `succeeded`-এর বিল।** `invalid_request` ঠিক করুন, expired আবার পাঠান।
> - **আগে একটা সাধারণ call দিয়ে পরীক্ষা।** Live chat কখনো batch-এ না।

## এরপর কী · What's next

HaatBot এখন stream-এর event জুড়ে উত্তর বানায়, ভাঙা stream সামলায়, ছবি আর PDF পড়ে, একবার upload করা file বারবার ব্যবহার করে, আর রাতের কাজ অর্ধেক দামে batch-এ পাঠায়। কিন্তু ঈদের ভিড়ে একটা chat অনেক লম্বা হয়ে যায়, আর পরের দিন HaatBot ভুলে যায় customer কী চেয়েছিল। পরের post **[Claude Dev Foundations #06: Context and Memory](/blog/claude-dev-foundations-06-context-memory)**-এ HaatBot লম্বা chat-এর context সামলাবে, আর একজন customer-এর নিয়মিত order মনে রাখবে।

*In English: HaatBot can now build replies from stream events, recover cut streams, read photos and PDFs, reuse uploaded files, and batch night work at half price; post #06 covers managing context in long Eid-rush chats and remembering a customer's usual order.*

## References

- [Streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming), Claude Docs
- [Fine-grained tool streaming](https://platform.claude.com/docs/en/agents-and-tools/tool-use/fine-grained-tool-streaming), Claude Docs
- [Vision](https://platform.claude.com/docs/en/build-with-claude/vision), Claude Docs
- [PDF support](https://platform.claude.com/docs/en/build-with-claude/pdf-support), Claude Docs
- [Files API](https://platform.claude.com/docs/en/build-with-claude/files), Claude Docs
- [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing), Claude Docs
- [Claude Certified Developer - Foundations Prep Course](https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations), Anthropic Academy
