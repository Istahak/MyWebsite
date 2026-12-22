---
title: "Claude Dev Foundations #08: Working with Claude Code"
excerpt: "How to work with Claude Code on a real repo: explore, plan and code in that order, pick a permission mode, write project rules, and review what the AI wrote, in Bangla and English, with diagrams, HaatBot code and quick quizzes."
date: "2026-12-22"
category: "Guide"
tags: ["Claude Dev Foundations","Claude","CCDV-F","AI Coding","Bangla","Claude Code"]
published: true
---
This is post #08 of **Claude Dev Foundations**, a series that follows Anthropic's Claude Certified Developer Foundations prep path. It starts Course 3, Claude Code, MCP & Integration. **Working well with Claude Code means four habits: let it read before it writes, approve a plan before a large change, give it only the freedom the task needs, and never accept code without a check that ran.** Until post #07 we wrote HaatBot's code by hand; from here Claude Code works in the HaatBot repo with us.

এটা **Claude Dev Foundations** series-এর অষ্টম post, আর Course 3 (Claude Code, MCP & Integration)-এর প্রথম ধাপ। **Claude Code দিয়ে ভালো কাজ করা মানে চারটা অভ্যাস: লেখার আগে তাকে পড়তে দিন, বড় বদলের আগে plan অনুমোদন করুন, কাজে যতটুকু লাগে ততটুকু স্বাধীনতা দিন, আর যাচাই না চালিয়ে কোনো code নেবেন না।** আগের post [A Production Agent](/blog/claude-dev-foundations-07-production-agent) পর্যন্ত HaatBot-এর code আমরা হাতে লিখেছি। এবার HaatBot-এর repo-তে আমাদের সাথে কাজ করবে Claude Code।

<div class="roadmap">
<a href="#1-explore-plan-code--দেখা-পরিকল্পনা-code"><b>01</b>Explore, Plan, Code<small>দেখা, পরিকল্পনা, code</small></a>
<a href="#2-permission-modes--কতটা-স্বাধীনতা"><b>02</b>Permission Modes<small>কতটা স্বাধীনতা</small></a>
<a href="#3-project-rules--project-এর-নিয়ম"><b>03</b>Project Rules<small>Project-এর নিয়ম</small></a>
<a href="#4-subagents-and-review--subagent-আর-review"><b>04</b>Subagents and Review<small>Subagent আর review</small></a>
</div>

<figure class="diagram">
<svg viewBox="0 0 560 230" role="img" aria-label="Your task goes to Claude Code, which explores, plans and codes, then the change is reviewed; the permission mode and the project rules shape everything Claude Code does">
<defs><marker id="cdf08-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node down" x="10" y="90" width="100" height="44" rx="8"/><text x="60" y="112">your task</text>
<path class="arrow" d="M112 112 L138 112" marker-end="url(#cdf08-arrow)"/>
<rect class="node" x="140" y="90" width="230" height="44" rx="8"/><text x="255" y="112">1 explore, plan, code</text>
<path class="arrow" d="M372 112 L398 112" marker-end="url(#cdf08-arrow)"/>
<rect class="node up" x="400" y="90" width="150" height="44" rx="8"/><text x="475" y="112">4 review</text>
<rect class="node skip" x="140" y="15" width="230" height="40" rx="8"/><text x="255" y="35">2 permission mode</text>
<path class="arrow" d="M255 57 L255 88" marker-end="url(#cdf08-arrow)"/>
<rect class="node skip" x="120" y="170" width="270" height="40" rx="8"/><text x="255" y="190">3 CLAUDE.md, rules, hooks</text>
<path class="arrow" d="M255 168 L255 136" marker-end="url(#cdf08-arrow)"/>
</svg>
<figcaption>Claude Code explores, plans and codes inside the limits you set, and a review ends the job. আপনার বেঁধে দেওয়া সীমার ভেতরে Claude Code দেখে, plan করে, code লেখে, আর কাজ শেষ হয় review দিয়ে।</figcaption>
</figure>

> [!NOTE]
> **কীভাবে পড়বেন:** প্রতিটা chapter বাংলায় বোঝানো। প্রতিটা অংশের শেষে এক লাইনের *In English* সারাংশ আছে। Chapter-এর শেষে ছোট quiz আর পরীক্ষার মতো প্রশ্ন আছে, উত্তর দেখতে click করুন।

> [!IMPORTANT]
> **HaatBot-এ একটা bug এসেছে।** Nusrat লিখেছেন "hb ১০৪২-এর ডিম ভাঙা", আর HaatBot বলছে এমন order নেই। কারণ code শুধু `HB-1042` চেনে। এই post-এ **Claude Code দিয়ে bug-টা ঠিক করব,** আর repo-টা এমনভাবে সাজাব যাতে পরের কাজগুলোও নিরাপদে হয়।

## 1. Explore, Plan, Code · দেখা, পরিকল্পনা, code

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** Claude Code কী, কেন সে আগে পড়বে আর পরে লিখবে, plan mode কীভাবে চালু করে, plan পড়ার সময় কী খুঁজবেন, আর Claude-কে নিজের কাজ যাচাই করার উপায় কীভাবে দেবেন।
>
> **In short:** Claude Code is an agent that reads your repo, edits files and runs commands. For a change that touches more than one place, let it explore first, make it write a plan in plan mode, correct the plan while it is still cheap, then let it code against a check that returns pass or fail. Go straight to the change when it is small and obvious.

### Claude Code কী · An agent in your repo

**Claude Code** হলো একটা coding agent। সে আপনার project-এর file পড়ে, file বদলায়, command চালায়। ভেতরে সেই পরিচিত জিনিস: [post #04](/blog/claude-dev-foundations-04-tool-use-loop)-এর **tool loop,** শুধু tool-গুলো এখানে file আর terminal-এর।

চলে terminal, VS Code, JetBrains, desktop app আর web-এ। Terminal-এ install:

```bash
# macOS, Linux, WSL
curl -fsSL https://claude.ai/install.sh | bash
```

```powershell
# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
```

তারপর project-এর folder থেকে চালু করুন:

```bash
cd haat-support
claude
```

Folder-টা গুরুত্বপূর্ণ: Claude Code **যেখানে চালু হয়, সেই project নিয়েই কাজ করে।**

*In English: Claude Code is a coding agent built on the same tool loop as post #04, with tools for files and commands; it runs in the terminal, VS Code, JetBrains, the desktop app and the web, and you start it from the project folder.*

### মাপো, দাগ দাও, তারপর কাটো · Measure, mark, cut

ঈদের আগে Karim নতুন পাঞ্জাবির কাপড় নিয়ে দর্জির কাছে গেলেন। ভালো দর্জি তিন ধাপে কাজ করেন:

1. **মাপেন:** কাঁধ, বুক, হাতা। কাপড়ে এখনো হাত পড়েনি।
2. **চক দিয়ে দাগ দেন:** Karim দেখে বলেন, "হাতা আরেকটু লম্বা হবে।" দাগ মুছে নতুন দাগ দিতে **কয়েক সেকেন্ড লাগে।**
3. **কাটেন:** দাগ ধরে।

মাপ না নিয়ে কাঁচি চালালে কাপড় নষ্ট। Claude Code-এও একই তিন ধাপ:

| দর্জি | Claude Code | আপনি কী পান |
|---|---|---|
| মাপ নেওয়া | **Explore:** file পড়ে, খোঁজে, কিছু বদলায় না | code এখন কীভাবে চলে, তার ছবি |
| চকের দাগ | **Plan:** কোন file-এ কী বদলাবে, কীভাবে যাচাই হবে | একটা লেখা, যা ভুল হলে **সহজে বদলানো যায়** |
| কাটা | **Code:** plan ধরে বদলায়, check চালায় | পরীক্ষিত বদল |

**ভুল ধরার সবচেয়ে সস্তা সময় হলো plan-এ।** Plan-এর এক লাইন বদলানো সহজ। আট file-এ ছড়ানো ভুল code খুঁজে বদলানো কঠিন।

তুলনা এক জায়গায় থামে: কাটা কাপড় জোড়া লাগে না, কিন্তু code ফেরানো যায় (git আছে)। তবু ভুল code পড়তে, বুঝতে আর ফেরাতে **আপনার সময় যায়।**

<figure class="diagram">
<svg viewBox="0 0 560 210" role="img" aria-label="Explore leads to plan; you read the plan and either send it back or approve it; then Claude codes and runs a check; a failing check sends it back to code; a passing check ends the task">
<defs><marker id="cdf08-arrow2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node" x="10" y="20" width="110" height="44" rx="8"/><text x="65" y="42">explore</text>
<path class="arrow" d="M122 42 L168 42" marker-end="url(#cdf08-arrow2)"/>
<rect class="node" x="170" y="20" width="110" height="44" rx="8"/><text x="225" y="42">plan</text>
<path class="arrow" d="M282 34 L378 34" marker-end="url(#cdf08-arrow2)"/>
<path class="arrow" d="M378 52 L282 52" marker-end="url(#cdf08-arrow2)"/>
<text class="note" x="330" y="76">fix the plan</text>
<rect class="node down" x="380" y="20" width="160" height="44" rx="8"/><text x="460" y="42">you read it</text>
<path class="arrow" d="M460 66 L460 128" marker-end="url(#cdf08-arrow2)"/>
<text class="note" x="505" y="98">approve</text>
<rect class="node" x="380" y="130" width="160" height="44" rx="8"/><text x="460" y="152">code</text>
<path class="arrow" d="M378 144 L282 144" marker-end="url(#cdf08-arrow2)"/>
<path class="arrow" d="M282 162 L378 162" marker-end="url(#cdf08-arrow2)"/>
<text class="note" x="330" y="188">fail: fix it</text>
<rect class="node" x="170" y="130" width="110" height="44" rx="8"/><text x="225" y="152">check</text>
<path class="arrow" d="M168 152 L122 152" marker-end="url(#cdf08-arrow2)"/>
<rect class="node up" x="10" y="130" width="110" height="44" rx="8"/><text x="65" y="152">done</text>
</svg>
<figcaption>You correct the plan before any code exists, and the check corrects the code. Code লেখার আগে আপনি plan ঠিক করেন, আর code ঠিক করে check।</figcaption>
</figure>

*In English: like a tailor who measures, marks with chalk and only then cuts, let Claude Code explore, then plan, then code; a wrong plan costs one line to fix, while wrong code across many files costs you reading, understanding and undoing.*

### ধাপ ১: আগে পড়তে দিন · Explore first

Bug-টা দেখে মনে হয় এক লাইনের কাজ। আগে Claude-কে **শুধু পড়তে** বলি:

```text
Customers type order numbers as "hb 1042", "HB1042" or "hb ১০৪২", and
HaatBot answers that the order does not exist.

Read @haatbot/refund_tools.py and find every place that uses an order
number as a key. Tell me what happens in each one with "hb ১০৪২".
Do not change anything yet.
```

এই prompt-এ চারটা ভালো জিনিস আছে:

- **লক্ষণ:** customer কী লেখে, HaatBot কী বলে। "Order-এর bug ঠিক করো" না।
- **কোথায় দেখবে:** `@haatbot/refund_tools.py`। **`@` দিলে file-এর লেখা সরাসরি message-এর সাথে যায়** (খুব বড় file হলে না)। Folder দিলে যায় শুধু file-এর তালিকা।
- **কী জানতে চাই:** order নম্বর **key** হিসেবে কোথায় কোথায় ব্যবহার হয়।
- **সীমা:** এখনো কিছু বদলাবে না।

Error-এর screenshot থাকলে সেটাও দিতে পারেন: `Ctrl+V` দিয়ে paste, Windows আর WSL-এ `Alt+V`।

এই খোঁজে তিনটা জায়গা বেরোয়, একটা না:

| কোথায় | `hb ১০৪২` দিলে কী হয় |
|---|---|
| `find_order` | `ORDERS`-এ নেই, তাই error। **এটাই Nusrat দেখেছেন** |
| `get_delivery_log` | `DELIVERY_LOG.get(order_id, [])`, না পেলে **চুপচাপ খালি তালিকা** |
| `propose_refund` | `PENDING`-এর key, যা একই order-এ **দ্বিতীয় refund** আটকায় |

Explore না করলে শুধু প্রথমটা চোখে পড়ত।

Repo বড় হলে অনেক file পড়তে গিয়ে context ভরে যায় ([post #06](/blog/claude-dev-foundations-06-context-memory))। তখন খোঁজার কাজটা **subagent-কে দিন:** সে আলাদা context-এ পড়ে, শুধু ফলাফল ফেরত দেয়। Chapter 4-এ বিস্তারিত।

*In English: a good explore prompt gives the symptom, points at the file with `@`, says what you want to learn and forbids edits; here it shows that the order number is a key in three places, not one, and in a large repo a subagent can do the reading so only the findings enter your context.*

### ধাপ ২: plan mode · Plan before you cut

**Plan mode**-এ Claude file পড়ে, খোঁজার জন্য command চালায়, তারপর একটা plan লেখে। **আপনি অনুমোদন না দেওয়া পর্যন্ত সে সাধারণত file বদলায় না।**

চালু করার উপায়:

- **`Shift+Tab`** চাপতে থাকুন, যতক্ষণ না নিচে `⏸ plan mode on` দেখায়।
- একটা prompt-এর আগে **`/plan`** লিখুন।
- শুরু থেকেই চাইলে: `claude --permission-mode plan`।

```text
/plan Make HaatBot accept "hb 1042", "HB1042" and "hb ১০৪২" as HB-1042.
Only the refund tools. Start with failing tests, then fix them.
```

Claude-এর প্রথম plan ধরুন এমন এল:

```text
1. Add haatbot/order_id.py with normalize_order_id(text).
2. Call it at the top of find_order in refund_tools.py.
3. Add tests for the four ways customers type an order number.
4. Run: python -m pytest test_order_id.py
```

দেখতে ভালো। কিন্তু explore-এর ফল মনে আছে? **`find_order` মাত্র একটা জায়গা।** এই plan চললে HaatBot order খুঁজে পাবে, আর তাতেই নতুন বিপদ:

- `get_delivery_log("hb ১০৪২")` খালি log দেবে, তাই agent ভাববে rider ব্যাগ ছেঁড়ার কথা লেখেননি।
- `PENDING`-এ `HB-1042` আর `hb ১০৪২` **দুটো আলাদা key,** তাই একই ডিমের জন্য **দুটো refund-এর অনুরোধ** যাবে।

Plan তৈরি হলে Claude Code সাধারণত তিনটা পথ দেয়:

| পথ | কখন |
|---|---|
| **Yes, and use auto mode** | plan ঠিক, কাজ চলুক |
| **Yes, manually approve edits** | plan ঠিক, কিন্তু প্রতিটা বদল নিজে দেখব |
| **No, keep planning** | plan-এ কিছু ঠিক নেই, কী বদলাবে সেটা লিখি |

প্রথমটার লেখা আপনার setup অনুযায়ী আলাদা হতে পারে। Plan নিজের হাতে বদলাতে চাইলে **`Ctrl+G`** সেটা আপনার text editor-এ খোলে।

আমরা **No, keep planning** নিয়ে লিখি:

```text
Step 2 is not enough. get_delivery_log and propose_refund also use the raw
order number as a key. Normalize there too, and add a test that a second
refund request typed as "hb ১০৪২" is refused.
```

**Plan পড়ার সময় তিনটা প্রশ্ন করুন:**

1. **সব জায়গা ধরেছে?** Explore-এর তালিকার সাথে মেলান।
2. **বাড়তি কিছু করছে?** যা চাননি, তা plan থেকেই বাদ দিন।
3. **কীভাবে প্রমাণ হবে?** এমন একটা check আছে, যা ভুল হলে fail করবে?

*In English: in plan mode Claude reads and proposes but normally does not edit until you approve; enter it with Shift+Tab, `/plan` or `--permission-mode plan`, then check that the plan covers every place, adds nothing extra and names a check, and choose "No, keep planning" or press Ctrl+G to correct it.*

### ধাপ ৩: check সহ code · Code against a check

Claude থামে যখন কাজ **শেষ দেখায়।** কোনো check না থাকলে "শেষ দেখায়" ছাড়া তার হাতে আর কিছু নেই। তাই এমন কিছু দিন যা **pass বা fail** বলে: test, build, linter, বা design-এর সাথে মেলানোর screenshot।

Test আগে:

```python
# haatbot/test_order_id.py
import pytest

import refund_tools


@pytest.fixture(autouse=True)
def empty_pending():
    refund_tools.PENDING.clear()


@pytest.mark.parametrize("typed", ["HB-1042", "hb 1042", "HB1042", "hb-১০৪২"])
def test_finds_the_order(typed):
    assert refund_tools.find_order(typed)["customer"] == "Nusrat"


def test_delivery_log_is_not_empty():
    assert "bag torn" in refund_tools.get_delivery_log("hb ১০৪২")


def test_one_refund_request_per_order():
    refund_tools.propose_refund("HB-1042", 160, "eggs broken")
    with pytest.raises(ValueError):
        refund_tools.propose_refund("hb ১০৪২", 160, "eggs broken")


def test_unknown_order_still_fails():
    with pytest.raises(ValueError):
        refund_tools.find_order("HB-9999")
```

তারপর সমাধান:

```python
# haatbot/order_id.py
import re


def normalize_order_id(text):
    match = re.fullmatch(r"hb[\s-]*(\d{4})", text.strip(), re.IGNORECASE)
    return f"HB-{int(match[1]):04d}" if match else text
```

Python-এর `\d` আর `int()` **বাংলা অঙ্কও চেনে,** তাই `১০৪২` থেকে `1042` পেতে আলাদা কিছু লাগে না। নম্বরের মতো না হলে লেখাটা যেমন ছিল তেমনই ফেরে, আর `find_order` আগের মতো error দেয়।

`refund_tools.py`-তে একটা import, আর তিনটা function-এর শুরুতে একই লাইন:

```python
# haatbot/refund_tools.py (only the changed lines)
from order_id import normalize_order_id


def find_order(order_id):
    order_id = normalize_order_id(order_id)
    ...


def get_delivery_log(order_id):
    order_id = normalize_order_id(order_id)
    ...


def propose_refund(order_id, amount_taka, reason):
    order_id = normalize_order_id(order_id)
    ...
```

`haatbot` folder থেকে `python -m pytest test_order_id.py` চালিয়ে আমরা এই ফল পেয়েছি:

| Code-এর অবস্থা | ফল |
|---|---|
| কোনো বদল নেই | **4 failed,** 3 passed |
| শুধু `find_order` (প্রথম plan) | **2 failed,** 5 passed |
| তিন জায়গায় (ঠিক করা plan) | **7 passed** |

মাঝের সারিটা দেখুন। Nusrat-এর অভিযোগ মিটে গেছে, তবু **দুটো test লাল:** খালি delivery log, আর দ্বিতীয় refund। Plan না পড়লে আর এই দুটো test না থাকলে এই ভুল production-এ যেত।

শেষে Claude-এর কাছে **প্রমাণ চান:** কোন command চালিয়েছে, আর তার output কী। "সব test pass করেছে", শুধু এই কথাটা প্রমাণ না।

*In English: Claude stops when the work looks done, so give it something that returns pass or fail; here the tests were red before the change, still showed two failures with the first plan, and passed only when all three functions normalized the number, and the proof to ask for is the command and its output.*

### ভুল পথে গেলে · When it goes the wrong way

- **`Esc`:** চলতি কাজ থামায়, এ পর্যন্ত যা হয়েছে থাকে। ভুল দিকে যাচ্ছে দেখলেই চাপুন, শেষ হওয়ার অপেক্ষা করবেন না।
- **`/rewind`,** বা খালি prompt-এ দুবার `Esc`: code, কথোপকথন, বা দুটোই আগের একটা জায়গায় ফেরায়। **সীমা:** Claude নিজের file tool দিয়ে যা বদলেছে শুধু তা ফেরে, Bash command-এর বদল ফেরে না। তাই এটা **git-এর বিকল্প না।**
- **দুবার শুধরেও ঠিক না হলে `/clear`:** তৃতীয়বার শুধরাবেন না। Context-এ তখন দুটো ভুল চেষ্টা জমে আছে। নতুন করে শুরু করুন, আর যা শিখলেন তা **প্রথম prompt-এই** লিখুন।

*In English: press Esc as soon as it drifts, use `/rewind` to go back but keep git because rewind does not restore changes made by Bash commands, and after two failed corrections run `/clear` and write one better prompt.*

### কখন plan লাগে না · When to skip the plan

সব কাজে তিন ধাপ লাগে না। দর্জি বোতাম লাগাতে মাপ নেন না। আমাদের নিয়ম:

<div class="versus">
<div><b>সোজা CODE · Just do it</b>একটা বানান ঠিক করা, একটা log লাইন যোগ করা, একটা নাম বদলানো। <strong>বদলটা এক বাক্যে বলা যায়,</strong> আর ভুল হলে সাথে সাথে চোখে পড়ে।</div>
<div><b>আগে PLAN · Plan first</b>একাধিক file, অচেনা code, টাকা বা customer-এর data, বা একাধিক সমাধান সম্ভব। <strong>ভুল হলে দেরিতে ধরা পড়ে।</strong></div>
</div>

HaatBot-এর bug দেখতে ছোট ছিল, কিন্তু **টাকা ছুঁয়েছিল।** তাই plan লেগেছে।

*In English: our rule of thumb is to go straight to code when one sentence describes the change and a mistake shows at once, and to plan when it spans files, unfamiliar code, money or customer data, or has more than one reasonable solution.*

> [!WARNING]
> **Exam trap:** "Plan mode-এ কিছুই বদলাতে পারে না, তাই পুরোপুরি নিরাপদ"। **ঠিক না।** File tool-এর edit সাধারণত আটকানো থাকে, কিন্তু plan-এর সময় Claude **shell command চালাতে পারে,** আর command file বদলাতে পারে। আরেকটা ফাঁদ: plan অনুমোদন মানেই কাজ ঠিক, এটা ভাবা। **Plan ভুল দিক আটকায়, check ভুল code ধরে।** দুটোই লাগে।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **সময় বাঁচে:** ভুল plan ঠিক করতে এক মিনিট, ভুল code ফেরাতে অনেক বেশি।
- **লুকানো ভুল ধরা পড়ে:** customer-এর অভিযোগ মিটলেই কাজ শেষ না। দ্বিতীয় refund-এর পথটা explore আর test ছাড়া দেখা যেত না।
- **পরীক্ষা:** কখন plan mode, কীভাবে verify, আর ভুল পথে গেলে কী করবেন, এগুলো Course 3-এর scenario প্রশ্নের ভালো বিষয়।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Explore ধাপে Claude-কে কী করতে মানা করবেন, আর কেন?</summary>

**File বদলাতে।** আগে জানা দরকার code এখন কীভাবে চলে আর বদলটা কোথায় কোথায় লাগবে। HaatBot-এ এভাবেই এক জায়গার বদলে তিন জায়গা বেরিয়েছে।

</details>

<details class="quiz">
<summary>২. Plan পড়ার সময় কোন তিনটা প্রশ্ন করবেন?</summary>

**সব জায়গা ধরেছে? বাড়তি কিছু করছে? কীভাবে প্রমাণ হবে?** শেষ প্রশ্নের উত্তর হবে এমন একটা check, যা ভুল হলে fail করে।

</details>

<details class="quiz">
<summary>৩. দুবার শুধরানোর পরেও Claude একই ভুল করছে। কী করবেন?</summary>

**`/clear`,** তারপর যা শিখেছেন তা সহ একটা ভালো prompt। তৃতীয়বার শুধরালে context-এ ভুল চেষ্টাই বাড়ে।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. Rahim asks Claude Code to "fix the order number bug". It edits find_order, says it is done, and the customer's message now works. A week later Haat finds two refund requests for the same broken eggs. Why did this happen, and how should Rahim have worked?</summary>

**কেন হলো:**

- Prompt-এ শুধু লক্ষণের কথা ছিল, তাই Claude **প্রথম জায়গাটাই** ঠিক করেছে।
- `propose_refund` তখনও কাঁচা নম্বর key হিসেবে রাখে। `HB-1042` আর `hb ১০৪২` আলাদা key, তাই "এক order-এ এক অনুরোধ" নিয়মটা ফসকে গেছে।
- কোনো check ছিল না, তাই **"শেষ দেখায়" মানেই শেষ** ধরা হয়েছে।

**কীভাবে করা উচিত ছিল:**

1. **Explore:** order নম্বর key হিসেবে কোথায় কোথায় আছে, বের করতে বলা।
2. **Plan mode:** plan-কে সেই তালিকার সাথে মেলানো, বাদ পড়লে **No, keep planning।**
3. **Check:** দ্বিতীয় অনুরোধ বাতিল হয় কি না, তার test আগে লেখা।
4. শেষে command আর output **দেখতে চাওয়া।**

</details>

<details class="quiz">
<summary>Scenario ২. Nusrat's team corrects Claude Code four times on the same function. Each answer mixes old and new ideas and gets worse. They also ran a Bash script during the session that rewrote a config file, and /rewind did not bring it back. Explain both problems and the fix for each.</summary>

**উত্তর খারাপ হচ্ছে কেন:** প্রতিটা ভুল চেষ্টা আর সংশোধন context-এ থেকে যায়, তাই Claude পুরোনো ভুলের সাথে নতুন কথা মেলায়।

- **সমাধান:** দুবার ব্যর্থ হলেই `/clear`। তারপর একটা prompt-এ লক্ষণ, file, কী কাজ করেনি, আর কোন check pass করতে হবে।

**Config ফেরেনি কেন:** `/rewind` শুধু সেই file ফেরায় যা Claude **নিজের file tool** দিয়ে বদলেছে। Bash script-এর বদল তার হিসাবে নেই।

- **সমাধান:** কাজ শুরুর আগে **git commit,** আর config ফেরাতে git। `/rewind` git-এর পাশে চলে, git-এর বদলে না।

</details>

#### MCQ

**MCQ ১.** What is the main benefit of approving a plan before Claude Code edits files?

- **A.** It makes the model cheaper per token
- **B.** A wrong direction is found while it is still only text and easy to change
- **C.** It guarantees that the code has no bugs
- **D.** It removes the need for tests

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Plan-এর এক লাইন বদলানো সহজ, ছড়িয়ে পড়া code বদলানো কঠিন। A ভুল, token-এর দাম বদলায় না। C ভুল, plan ভালো হলেও code-এ ভুল হতে পারে। D ভুল, সেই ভুল ধরতেই test লাগে।

</details>

**MCQ ২.** Which statement about plan mode is correct?

- **A.** Claude cannot run any command in plan mode
- **B.** Claude can read files and run shell commands to explore, and its file edits are usually blocked until you approve
- **C.** Claude edits files and asks for approval afterwards
- **D.** Plan mode only works on an empty repo

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Plan mode-এ পড়া আর খোঁজা চলে, file tool-এর edit সাধারণত আটকানো। A ভুল, shell command চলতে পারে, আর সেটা file বদলাতেও পারে। C উল্টো, অনুমোদন আগে। D-র ভিত্তি নেই, চলমান repo-তেই এটা বেশি কাজে লাগে।

</details>

**MCQ ৩.** HaatBot's first plan fixed only `find_order`. The tests then showed 2 failed and 5 passed. What does this tell you?

- **A.** The tests are wrong, because the customer's message now works
- **B.** The change is incomplete: other functions still use the raw order number as a key
- **C.** Claude Code must be reinstalled
- **D.** Five passing tests are enough to ship

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** `get_delivery_log` আর `propose_refund` তখনও কাঁচা নম্বর ব্যবহার করে। A ভুল, লক্ষণ মিটলেও ভুল রয়ে গেছে, test সেটাই ধরেছে। C-র সাথে সম্পর্ক নেই। D ভুল, লাল দুটোর একটা দ্বিতীয় refund-এর।

</details>

**MCQ ৪.** Why should you give Claude Code a check that returns pass or fail?

- **A.** Without one, it can only judge that the work looks done
- **B.** Claude Code refuses to start without a test file
- **C.** It turns off permission prompts
- **D.** It stops the context window from filling

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** Check থাকলে Claude output পড়ে নিজের ভুল ঠিক করতে পারে। B ভুল, test ছাড়াও চলে, শুধু প্রমাণ থাকে না। C ভুল, অনুমতির হিসাব আলাদা (Chapter 2)। D ভুল, check-এর output-ও context-এ যায়।

</details>

**MCQ ৫.** Which of these is NOT restored by `/rewind`?

- **A.** A file Claude changed with its own edit tool
- **B.** The conversation, back to an earlier prompt
- **C.** A file that only a Bash command changed
- **D.** Both code and conversation together

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** `/rewind` শুধু Claude-এর file tool-এর বদলের হিসাব রাখে, তাই git দরকার। A, B আর D তিনটাই `/rewind` পারে।

</details>

**MCQ ৬.** Which prompt is the best start for the order number bug?

- **A.** "Fix the bug."
- **B.** "Make HaatBot better at orders. Be very thorough."
- **C.** "Customers type 'hb ১০৪২' and get 'no such order'. Read @haatbot/refund_tools.py and list every place that uses the order number as a key. Do not edit yet."
- **D.** "Rewrite refund_tools.py from scratch."

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** লক্ষণ, file, কী জানতে চান আর সীমা, চারটাই আছে। A-তে কোনো তথ্য নেই। B-তে লক্ষ্য অস্পষ্ট, আর "thorough" বললে তথ্যের অভাব মেটে না। D অকারণে বড় বদল, চলা code ভাঙার ঝুঁকি।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **Explore, plan, code:** মাপো, দাগ দাও, তারপর কাটো।
> - Plan mode: **`Shift+Tab`,** **`/plan`,** বা `--permission-mode plan`। Plan বদলাতে **`Ctrl+G`** বা **No, keep planning।**
> - Plan-এ তিন প্রশ্ন: **সব জায়গা? বাড়তি কিছু? প্রমাণ কী?**
> - **Pass বা fail বলে এমন check দিন,** শেষে command আর output দেখুন।
> - **`Esc`** থামায়, **`/rewind`** ফেরায় (Bash-এর বদল বাদে), দুবার ব্যর্থ হলে **`/clear`।**

## 2. Permission Modes · কতটা স্বাধীনতা

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** ছয়টা permission mode কোনটা কী চালাতে দেয়, কোন কাজে কোনটা মানায়, allow, ask আর deny rule কোন ক্রমে দেখা হয়, আর HaatBot-এর repo-তে কোন rule বসাবেন।
>
> **In short:** A permission mode sets how much Claude Code may do without asking; permission rules set what is always allowed, always asked or always refused. Rules are checked in the order deny, ask, allow, and a deny rule holds in every mode. Pick the mode by how closely you are watching and how bad a mistake would be, and put limits that must hold into deny rules, not into chat.

### Building-এর darowan · The guard at the gate

Jamal Bashundhara-র এক building-এর darowan। বাড়িওয়ালা তাঁকে একটা খাতা দিয়েছেন:

- **ঢুকতে দেবেন:** বাসার লোক, রোজকার দুধওয়ালা।
- **আগে ফোন করবেন:** অচেনা courier।
- **কখনো ঢুকতে দেবেন না:** খাতায় যাদের নাম লাল কালিতে।

খাতায় যার নাম নেই, তার বেলায় কী হবে? সেটা নির্ভর করে **বাড়িওয়ালার সেদিনের নির্দেশে।** "আজ সবাইকে জিজ্ঞেস করে ঢোকাবেন", বা "আজ বিয়ে, চেনা মনে হলে ঢুকতে দিন"।

Claude Code-এও দুটো আলাদা জিনিস:

- **Permission rule = খাতা।** নির্দিষ্ট কাজের জন্য স্থায়ী নিয়ম।
- **Permission mode = সেদিনের নির্দেশ।** খাতায় যা নেই, তার বেলায় কী হবে।

**লাল কালির নাম বিয়ের দিনেও ঢোকে না।** Deny rule-ও তাই: সব mode-এ খাটে।

তুলনা এক জায়গায় থামে: darowan মুখ দেখে চেনেন। Bash-এর rule শুধু **command-এর লেখা** মেলায়। একই কাজ অন্যভাবে লিখলে rule চিনতে না-ও পারে।

*In English: a permission rule is the guard's written list, a permission mode is the day's standing order for everyone not on the list, and names in red (deny rules) stay out in every mode; unlike a guard, a Bash rule only matches the text of the command.*

### ছয়টা mode · The six modes

| Mode | না জিজ্ঞেস করে কী চলে | কখন |
|---|---|---|
| **`default`** (Manual) | project-এর file পড়া | টাকা, customer-এর data, অচেনা code |
| **`acceptEdits`** | পড়া, file edit, আর `mkdir`, `mv`, `cp`, `rm`, `sed`-এর মতো command, **project folder-এর ভেতরে** | বদলগুলো আপনি পরপর দেখছেন |
| **`plan`** | পড়া আর খোঁজা; edit সাধারণত আটকানো | বদলের আগে বোঝা (Chapter 1) |
| **`auto`** | প্রায় সব, তবে **একটা আলাদা classifier model** ঝুঁকির কাজ যাচাই করে | লম্বা কাজ, বারবার "OK" চাপা কমাতে |
| **`dontAsk`** | পড়া আর আগে থেকে allow করা কাজ; **যা জিজ্ঞেস করত, তা সরাসরি বাতিল** | CI, script, যেখানে উত্তর দেওয়ার কেউ নেই |
| **`bypassPermissions`** | প্রায় সবকিছু, যাচাই ছাড়া | **শুধু আলাদা container বা VM** |

চলার মধ্যে **`Shift+Tab`** দিয়ে mode বদলান: `default`, `acceptEdits`, `plan` ঘুরে আসে, চালু থাকলে `auto`-ও। এখন কোনটা চলছে, নিচের status bar-এ দেখায়। `dontAsk` এই চক্রে আসে না, দিতে হয় `--permission-mode dontAsk` দিয়ে।

নতুন version-এ terminal-এর session সাধারণত **`auto`** দিয়ে শুরু হয়, পুরোনো version বা কিছু setup-এ Manual দিয়ে। তাই **ধরে নেবেন না, status bar দেখুন।**

<figure class="diagram">
<svg viewBox="0 0 560 270" role="img" aria-label="A tool call is checked against deny rules, then ask rules, then allow rules; if no rule matches, the permission mode decides">
<defs><marker id="cdf08-arrow3" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node down" x="10" y="15" width="110" height="44" rx="8"/><text x="65" y="37">tool call</text>
<path class="arrow" d="M122 37 L168 37" marker-end="url(#cdf08-arrow3)"/>
<rect class="node" x="170" y="15" width="150" height="44" rx="8"/><text x="245" y="37">deny rule?</text>
<path class="arrow" d="M322 37 L378 37" marker-end="url(#cdf08-arrow3)"/><text class="note" x="350" y="24">yes</text>
<rect class="node up" x="380" y="15" width="170" height="44" rx="8"/><text x="465" y="37">refused</text>
<path class="arrow" d="M245 61 L245 78" marker-end="url(#cdf08-arrow3)"/>
<rect class="node" x="170" y="80" width="150" height="44" rx="8"/><text x="245" y="102">ask rule?</text>
<path class="arrow" d="M322 102 L378 102" marker-end="url(#cdf08-arrow3)"/><text class="note" x="350" y="89">yes</text>
<rect class="node" x="380" y="80" width="170" height="44" rx="8"/><text x="465" y="102">asks you</text>
<path class="arrow" d="M245 126 L245 143" marker-end="url(#cdf08-arrow3)"/>
<rect class="node" x="170" y="145" width="150" height="44" rx="8"/><text x="245" y="167">allow rule?</text>
<path class="arrow" d="M322 167 L378 167" marker-end="url(#cdf08-arrow3)"/><text class="note" x="350" y="154">yes</text>
<rect class="node" x="380" y="145" width="170" height="44" rx="8"/><text x="465" y="167">runs</text>
<path class="arrow" d="M245 191 L245 208" marker-end="url(#cdf08-arrow3)"/>
<rect class="node skip" x="130" y="210" width="230" height="44" rx="8"/><text x="245" y="232">the mode decides</text>
</svg>
<figcaption>Rules are checked first, in the order deny, ask, allow; the mode only decides what is left. আগে rule দেখা হয়: deny, ask, allow; বাকিটা ঠিক করে mode।</figcaption>
</figure>

*In English: `default` asks for most things, `acceptEdits` runs edits and simple file commands inside the project, `plan` explores, `auto` runs almost everything behind a classifier, `dontAsk` refuses whatever would have asked, and `bypassPermissions` belongs only in an isolated container or VM; check the status bar for the current mode.*

### Auto mode-এর সীমা · What auto mode does and does not stop

`auto`-তে একটা classifier ঝুঁকির কাজ চলার আগে দেখে। **শুরু থেকেই আটকায়** যেমন:

- internet থেকে script নামিয়ে সরাসরি চালানো (`curl ... | bash`)
- `git push --force`, `git reset --hard`

আটকালে Claude কারণটা পায় আর অন্য পথ খোঁজে। **পরপর ৩ বার বা মোট ২০ বার** আটকালে auto mode থামে, আর আপনাকে জিজ্ঞেস করা শুরু হয়।

দুটো জিনিস মনে রাখুন:

1. **নিজের repo-র branch-এ সাধারণ `git push` auto mode সাধারণত আটকায় না।** HaatBot-এ push-এর আগে মানুষ চাইলে সেটা rule-এ লিখতে হবে।
2. **Chat-এ বলা সীমা হারাতে পারে।** "Push করবে না" বললে classifier সেটা মানে, কিন্তু সে সেটা পড়ে কথোপকথন থেকে। Context compact হলে কথাটা বাদ পড়তে পারে ([post #06](/blog/claude-dev-foundations-06-context-memory))। **যে সীমা থাকতেই হবে, সেটা deny rule।**

*In English: auto mode's classifier blocks things like `curl | bash`, force pushes and hard resets, and hands control back after 3 blocks in a row or 20 in total, but it normally lets plain pushes to your repo through, and a limit you only said in chat can be lost to compaction, so write lasting limits as rules.*

### HaatBot-এর খাতা · HaatBot's rules

Project-এর rule থাকে `.claude/settings.json`-এ। এটা git-এ রাখুন, তাহলে পুরো team একই খাতা পায়:

```json
{
  "permissions": {
    "defaultMode": "default",
    "allow": ["Bash(python -m pytest *)"],
    "ask": ["Bash(git push *)"],
    "deny": ["Read(.env)", "Edit(/haatbot/payments.py)"]
  }
}
```

- **`defaultMode: "default"`:** HaatBot টাকা ছোঁয়, তাই terminal-এর session Manual-এ শুরু। দরকার হলে `Shift+Tab`-এ বদলান। **Project-এর এই file থেকে `auto` বা `bypassPermissions` চালু করা যায় না,** লিখলেও কাজ করে না।
- **`allow`:** test বারবার চলবে, প্রতিবার জিজ্ঞেস করার মানে নেই। `*`-এর আগে ফাঁকা জায়গাটা জরুরি: `Bash(ls *)` শুধু `ls` মেলায়, `Bash(ls*)` `lsof`-ও মেলায়।
- **`ask`:** push-এর আগে সবসময় মানুষ, auto mode-এও।
- **`deny`, `Read(.env)`:** bKash-এর key এখানে। যেকোনো folder-এর `.env` ধরে।
- **`deny`, `Edit(/haatbot/payments.py)`:** টাকা পাঠানোর code শুধু মানুষ বদলাবে। শুরুর `/` মানে **project-এর folder,** disk-এর root না।

নিজের একার নিয়ম রাখুন `.claude/settings.local.json`-এ, আর সব project-এর জন্য `~/.claude/settings.json`-এ। সব জায়গার rule একসাথে জোড়ে, আর **যেকোনো জায়গার deny জেতে।**

CI-তে, যেখানে কেউ "OK" চাপার নেই:

```bash
claude -p "Run the tests and explain any failure" \
  --permission-mode dontAsk \
  --allowedTools "Bash(python -m pytest *)"
```

**Rule-এরও সীমা আছে।** `Read(.env)` deny করলে Claude Code-এর Read tool আর `cat`, `head`-এর মতো চেনা command আটকায়। কিন্তু একটা Python script নিজে `.env` খুললে rule সেটা দেখে না। তাই **আসল production key developer-এর machine-এর repo-তে রাখবেনই না।** Test key রাখুন।

*In English: commit `.claude/settings.json` so the team shares one list: allow the tests, always ask before a push, deny reading `.env` and editing the payment code; rules from every settings file combine and any deny wins, but a script can still open a denied file, so keep production secrets out of the repo.*

> [!WARNING]
> **Exam trap:** "`Bash(git *)` allow করেছি, তাই `git push`-এর ask rule আর লাগবে না, কারণ allow বেশি নির্দিষ্ট বা আগে লেখা"। **ভুল।** ক্রম সবসময় **deny, ask, allow।** কে বেশি নির্দিষ্ট বা কোনটা আগে লেখা, তাতে কিছু যায় আসে না। আরেকটা ফাঁদ: `dontAsk` মানে "না জিজ্ঞেস করে সব চালাও"। **উল্টো:** যা জিজ্ঞেস করত, তা বাতিল হয়। সব চালায় `bypassPermissions`।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **ক্লান্তি কমে:** দিনে একশবার "OK" চাপলে মানুষ না পড়েই চাপে। নিরাপদ কাজ allow করলে বাকি প্রশ্নগুলো চোখে পড়ে।
- **ক্ষতি সীমিত থাকে:** Claude ভুল করলেও `payments.py` আর `.env` হাতের বাইরে।
- **পরীক্ষা:** কোন কাজে কোন mode, আর rule-এর ক্রম, scenario প্রশ্নের সোজা বিষয়।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Rule কোন ক্রমে দেখা হয়?</summary>

**Deny, তারপর ask, তারপর allow।** কোনোটাই না মিললে permission mode ঠিক করে।

</details>

<details class="quiz">
<summary>২. <code>acceptEdits</code> কি সব Bash command না জিজ্ঞেস করে চালায়?</summary>

**না।** File edit, আর project folder-এর ভেতরে `mkdir`, `mv`, `cp`, `rm`, `sed`-এর মতো কয়েকটা file-এর command। বাকি বেশির ভাগ command-এ জিজ্ঞেস করে।

</details>

<details class="quiz">
<summary>৩. "Production-এ কখনো push করবে না", এই সীমাটা chat-এ না লিখে কোথায় লিখবেন?</summary>

**Deny rule-এ,** `.claude/settings.json`-এ। Chat-এর কথা compact-এ হারাতে পারে, deny rule সব mode-এ খাটে।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. Karim runs Claude Code on his own laptop with bypassPermissions because he is tired of prompts. The repo holds HaatBot's .env and payment code. Why is this a bad choice, and what setup would remove most prompts safely?</summary>

**কেন খারাপ:** `bypassPermissions` প্রায় সব যাচাই তুলে দেয়। এটা **আলাদা container বা VM**-এর জন্য, যেখানে ভুল হলেও হারানোর কিছু নেই। Karim-এর laptop-এ আছে key, টাকার code আর নিজের file।

**ভালো setup:**

1. বারবার চলা নিরাপদ command **allow** করা: `Bash(python -m pytest *)`।
2. বদল নিজে পরপর দেখলে **`acceptEdits`,** লম্বা কাজে **`auto`।**
3. **Deny:** `Read(.env)`, `Edit(/haatbot/payments.py)`। **Ask:** `Bash(git push *)`।

তাতে বেশির ভাগ prompt যায়, কিন্তু বিপদের দরজাগুলো বন্ধ থাকে।

</details>

<details class="quiz">
<summary>Scenario ২. In a long auto mode session, Nusrat types "do not push anything today". Two hours later, after the context was compacted, Claude Code pushes a branch. What went wrong, and how do you make the limit hold?</summary>

**কী হলো:** classifier chat-এর সীমাটা পড়ে **কথোপকথন থেকে।** Compact-এর পরে সেই লাইন সারাংশে না থাকলে সীমাও থাকে না। আর নিজের repo-র branch-এ সাধারণ push auto mode শুরু থেকে আটকায় না।

**সমাধান:** সীমাটা **rule** করুন:

- একেবারে না চাইলে `deny`-তে `Bash(git push *)`।
- মানুষের অনুমতি নিয়ে চাইলে `ask`-এ।

Rule settings file-এ থাকে, context-এ না। তাই compact-এ হারায় না।

</details>

#### MCQ

**MCQ ১.** In which order does Claude Code evaluate permission rules?

- **A.** Allow, ask, deny
- **B.** Deny, ask, allow
- **C.** The most specific rule first
- **D.** The order they are written in the file

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Deny আগে, তারপর ask, শেষে allow। A উল্টো। C আর D ভুল: নির্দিষ্টতা বা লেখার ক্রম এই ধারা বদলায় না।

</details>

**MCQ ২.** Which mode fits a CI job where nobody can answer a prompt, and only pre-approved commands may run?

- **A.** `default`
- **B.** `acceptEdits`
- **C.** `dontAsk`
- **D.** `bypassPermissions`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** যা জিজ্ঞেস করত তা বাতিল হয়, আগে allow করা কাজ চলে। A মানুষের উত্তর চায়। B file edit নিজে থেকেই চালায়, আর বাকিতে জিজ্ঞেস করে। D প্রায় সব চালায়, "শুধু অনুমোদিত" না।

</details>

**MCQ ৩.** A project has `Bash(git push *)` in `deny`. Which mode lets Claude Code push?

- **A.** `auto`
- **B.** `acceptEdits`
- **C.** `bypassPermissions`
- **D.** None of them

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** Deny rule সব mode-এ খাটে, `bypassPermissions`-এও। A, B আর C mode বদলায়, খাতার লাল কালি মোছে না।

</details>

**MCQ ৪.** What does auto mode do after its classifier blocks 3 actions in a row?

- **A.** It switches to `bypassPermissions`
- **B.** It pauses, and Claude Code goes back to asking you
- **C.** It deletes the session
- **D.** It ignores the classifier from then on

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** পরপর ৩ বার বা মোট ২০ বারে auto mode থামে, মানুষ সিদ্ধান্ত নেয়। A আর D নিরাপত্তা কমাত, উল্টোটা হয়। C-র ভিত্তি নেই।

</details>

**MCQ ৫.** Which statement about `Read(.env)` in `deny` is correct?

- **A.** It makes it impossible for any program to read the file
- **B.** It blocks the Read tool and recognized commands such as `cat`, but a script that opens the file itself can still read it
- **C.** It only works in `plan` mode
- **D.** It encrypts the file

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Rule Claude Code-এর tool আর চেনা command দেখে, অন্য program-এর ভেতরটা না। A তাই ভুল, আর এজন্যই production key repo-তে রাখা ঠিক না। C ভুল, সব mode-এ খাটে। D ভুল, file বদলায় না।

</details>

**MCQ ৬.** A teammate sets `"defaultMode": "auto"` in the project's `.claude/settings.json`. What happens in the terminal?

- **A.** Everyone on the team starts in auto mode
- **B.** The value does not take effect, because project settings cannot turn on `auto` or `bypassPermissions`
- **C.** Claude Code deletes the settings file
- **D.** All deny rules are switched off

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** একটা repo যেন clone করা মানুষের machine-এ নিজে থেকে বেশি স্বাধীনতা চালু করতে না পারে। A তাই হয় না। C আর D-র ভিত্তি নেই; deny rule সবসময় থাকে।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **Rule = খাতা, mode = সেদিনের নির্দেশ।** ক্রম: **deny, ask, allow,** তারপর mode।
> - **Deny সব mode-এ খাটে,** `bypassPermissions`-এও।
> - **`dontAsk`** বাতিল করে, **`bypassPermissions`** চালায়। দ্বিতীয়টা শুধু container বা VM-এ।
> - যে সীমা থাকতেই হবে, **chat-এ না, rule-এ।**
> - টাকার code আর secret: **`deny`।** Push: **`ask`।** Test: **`allow`।**

## 3. Project Rules · Project-এর নিয়ম

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** CLAUDE.md-তে কী লিখবেন আর কী বাদ দেবেন, কখন আলাদা rule file লাগে, hook কী আর কখন দরকার, আর একটা নিয়ম CLAUDE.md, hook না permission rule, কোথায় বসবে।
>
> **In short:** CLAUDE.md and `.claude/rules/` files are context: they guide Claude, but nothing enforces them. A hook is a command that Claude Code itself runs at a fixed moment, so it always happens; a `PreToolUse` hook that exits with code 2 blocks the call. Write short facts in CLAUDE.md, area rules in path-scoped rule files, and rules with zero exceptions as hooks or deny rules.

### নতুন কর্মীর প্রথম দিন · The new hire's first day

Haat-এর গুদামে নতুন কর্মী এসেছেন। তাঁকে তিনভাবে নিয়ম জানানো হয়:

- **দেয়ালের নোটিশ:** "ডিমের ব্যাগ সবার উপরে রাখবেন।" সবাই পড়েন, বেশির ভাগ সময় মানেন। ভিড়ের দিনে কেউ ভুলেও যান।
- **ফ্রিজের দরজায় লেখা কাগজ:** "মাছ নিচের তাকে।" ফ্রিজের কাছে গেলেই চোখে পড়ে, অন্য সময় লাগে না।
- **ওজনের মেশিন:** ৩০ কেজির বেশি হলে belt **নিজেই থেমে যায়।** এখানে মনে রাখার কিছু নেই।

| গুদাম | Claude Code | মানা হয় |
|---|---|---|
| দেয়ালের নোটিশ | **CLAUDE.md** | সাধারণত |
| ফ্রিজের কাগজ | **`.claude/rules/`,** নির্দিষ্ট file-এর জন্য | সাধারণত, দরকারের সময় |
| থেমে যাওয়া belt | **Hook** বা **deny rule** | সবসময় |

তুলনা এক জায়গায় থামে: belt নিজে থেকে ঠিক থাকে। Hook একটা **program,** আর program-এ bug থাকতে পারে। নিচে এমন একটা দেখব।

*In English: CLAUDE.md is the notice on the wall that people usually follow, a path-scoped rule is the note on the fridge that appears where it matters, and a hook or deny rule is the belt that stops by itself; but a hook is code, so it needs testing too.*

### CLAUDE.md · What Claude should always know

**CLAUDE.md** একটা সাধারণ Markdown file। Session শুরুতেই এটা Claude-এর context-এ ঢোকে। তাই **প্রতিটা লাইনের দাম আছে:** প্রতিটা session-এ token খায়।

নিয়ম একটাই: **code পড়ে যা জানা যায় না, শুধু সেটা লিখুন।** HaatBot-এর জন্য:

```markdown
# HaatBot

Support bot for Haat, an online grocery shop in Dhaka.

## Commands
- Tests: `python -m pytest haatbot`

## Conventions
- Money is whole taka, as `int`. Never float.
- Customers write Bangla, English and Banglish. Every text rule needs a
  test with Bangla digits.

## Gotchas
- The agent never pays. It calls `propose_refund`; staff approve in the
  dashboard.
- Call `normalize_order_id` before using an order number as a key.
```

শেষ লাইনটা এসেছে Chapter 1-এর bug থেকে। **একই ভুল দুবার হলে সেটা CLAUDE.md-তে লেখার সময়।**

কী বাদ দেবেন:

- Folder-এর তালিকা, function-এর বর্ণনা: Claude নিজেই পড়ে নেয়।
- "সুন্দর code লিখবে", "সাবধানে কাজ করবে": এতে কিছু বদলায় না।
- লম্বা কাজের ধাপ: এগুলোর জায়গা **skill** (post #09)।

Docs-এর পরামর্শ: প্রতিটা file **২০০ লাইনের নিচে।** লম্বা file বেশি context নেয়, আর Claude নিয়মও কম মানে। কোনো নিয়ম না মানলে `IMPORTANT` যোগ করে সাধারণত লাভ হয় না। হয় file ছোট করুন, নয় নিয়মটা hook-এ নিন।

| File | কার জন্য |
|---|---|
| `./CLAUDE.md` | পুরো team, git-এ থাকে |
| `./CLAUDE.local.md` | এই project-এ শুধু আপনি, `.gitignore`-এ রাখুন |
| `~/.claude/CLAUDE.md` | আপনার সব project |
| `haatbot/CLAUDE.md` (ভেতরের folder) | Claude ওই folder-এর file ধরলে তখন ঢোকে |

সবগুলো **একসাথে জোড়ে,** একটা আরেকটাকে মুছে দেয় না। শুরু করতে **`/init`** চালান: Claude repo দেখে একটা খসড়া লেখে। সেটা কেটে ছোট করা আপনার কাজ।

*In English: CLAUDE.md loads into every session, so write only what Claude cannot learn from the code (commands, conventions, gotchas), keep it under 200 lines, share the project file in git, and remember that files from different levels are joined, not replaced.*

### Path-এর rule · Rules that load when needed

Refund-এর নিয়ম শুধু refund-এর code-এ লাগে। Router-এর কাজ করার সময় সেগুলো context-এ থাকার দরকার নেই। তাই আলাদা file, `.claude/rules/refunds.md`:

```markdown
---
paths:
  - "haatbot/refund_*.py"
  - "haatbot/approvals.py"
  - "haatbot/auto_approve.py"
---

# Refund rules

- Under ৳200 with no refund in the last 30 days: code may approve.
  Exactly ৳200 needs staff.
- If the refund history cannot be read, send the case to staff.
- Every change here needs a test for the limit itself and for a repeat
  customer.
```

- Claude **মেলে এমন file পড়লে বা বদলালে** তখন এই rule ঢোকে।
- `paths` না দিলে rule-টা শুরুতেই ঢোকে, CLAUDE.md-র মতো।
- Claude `sed`-এর মতো shell command দিয়ে file বদলালে path-এর rule **না-ও ঢুকতে পারে।** তাই এটাও পরামর্শ, পাহারা না।

*In English: a file in `.claude/rules/` with a `paths` list loads only when Claude reads or edits a matching file, which keeps refund rules out of unrelated work; without `paths` it loads at launch like CLAUDE.md.*

### Hook · Rules that always run

**Hook** হলো একটা command, যা Claude Code নির্দিষ্ট মুহূর্তে **নিজেই চালায়।** Claude-এর মনে রাখার উপর নির্ভর করে না। তিনটা মুহূর্ত বেশি কাজে লাগে:

| Event | কখন | HaatBot-এ |
|---|---|---|
| **`PreToolUse`** | tool চলার **আগে,** আটকাতে পারে | code-এ আসল phone নম্বর লেখা বন্ধ |
| **`PostToolUse`** | tool সফল হওয়ার **পরে** | file বদলালে formatter চালানো |
| **`Stop`** | Claude উত্তর শেষ করার সময় | test fail করলে কাজে ফেরত পাঠানো |

<figure class="diagram">
<svg viewBox="0 0 560 220" role="img" aria-label="CLAUDE.md and rules advise Claude; Claude makes a tool call; the PreToolUse hook and the deny rules check it; it is either blocked with a reason sent back to Claude, or the tool runs">
<defs><marker id="cdf08-arrow4" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node skip" x="10" y="15" width="190" height="44" rx="8"/><text x="105" y="37">CLAUDE.md, rules</text>
<path class="arrow" d="M105 61 L105 108" marker-end="url(#cdf08-arrow4)"/><text class="note" x="150" y="85">advise</text>
<rect class="node down" x="40" y="110" width="130" height="44" rx="8"/><text x="105" y="132">Claude</text>
<path class="arrow" d="M172 124 L238 124" marker-end="url(#cdf08-arrow4)"/>
<path class="arrow" d="M238 142 L172 142" marker-end="url(#cdf08-arrow4)"/>
<text class="note" x="205" y="172">blocked, why</text>
<rect class="node" x="240" y="110" width="160" height="44" rx="8"/><text x="320" y="132">hook, deny</text>
<text class="note" x="320" y="95">enforce</text>
<path class="arrow" d="M402 132 L438 132" marker-end="url(#cdf08-arrow4)"/>
<rect class="node up" x="440" y="110" width="110" height="44" rx="8"/><text x="495" y="132">tool runs</text>
</svg>
<figcaption>CLAUDE.md and rules advise Claude before it acts; hooks and deny rules check the action itself. CLAUDE.md আর rule আগে পরামর্শ দেয়; hook আর deny rule আসল কাজটা যাচাই করে।</figcaption>
</figure>

HaatBot-এর নিয়ম: **customer-এর আসল phone নম্বর code বা test-এ থাকবে না,** শুধু `01700000000`। Permission rule দিয়ে এটা হয় না, কারণ rule দেখে **file-এর path,** ভেতরের লেখা না। তাই hook:

```python
# .claude/hooks/no_real_numbers.py
import json
import re
import sys

TEST_NUMBER = "01700000000"
BANGLA_TO_ENGLISH = str.maketrans("০১২৩৪৫৬৭৮৯", "0123456789")

# Read bytes: Windows Python may read text stdin as cp1252, and Bangla digits slip through.
tool_input = json.load(sys.stdin.buffer)["tool_input"]
text = tool_input.get("content") or tool_input.get("new_string", "")
numbers = set(re.findall(r"(?<!\d)01[3-9]\d{8}(?!\d)", text.translate(BANGLA_TO_ENGLISH)))

if numbers - {TEST_NUMBER}:
    print(f"Real-looking phone number in the code. Use {TEST_NUMBER} instead.", file=sys.stderr)
    sys.exit(2)
```

- **Input আসে stdin-এ, JSON হয়ে।** `Write`-এ নতুন লেখা থাকে `content`-এ, `Edit`-এ `new_string`-এ।
- **`exit 2` মানে আটকাও,** আর stderr-এর লেখা Claude-এর কাছে কারণ হিসেবে যায়। তাই সে নিজেই ঠিক নম্বর বসাতে পারে।
- **`exit 0` মানে "আমার আপত্তি নেই"।** অনুমতি না: permission rule আর mode তবু দেখা হয়।
- **`exit 1` আটকায় না।** Hook crash করলে Python `1` দেয়, আর edit **চলে যায়।**

`.claude/settings.json`-এ যোগ করুন, `permissions`-এর পাশে:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "python",
            "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/no_real_numbers.py"]
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "cd \"$CLAUDE_PROJECT_DIR\" && python -m pytest -q haatbot 1>&2 || exit 2" }
        ]
      }
    ]
  }
}
```

আপনার machine-এ command-টা `python3` হলে সেটাই লিখুন। `Stop`-এর command Bash-এর ভাষায় লেখা: Windows-এ Git Bash না থাকলে hook PowerShell-এ চলে, তখন সেভাবে লিখতে হবে।

**`Stop` hook:** test fail করলে Claude থামতে পারে না, output পড়ে কাজে ফেরে। অন্তহীন ঘোরার ভয় নেই: মাঝে কোনো tool call ছাড়া **পরপর ৮ বার** আটকালে Claude Code নিজেই turn শেষ করে।

*In English: a hook is a command that Claude Code runs itself at a fixed moment; a `PreToolUse` hook reads the call as JSON on stdin and exits 2 to block it with a reason, exit 0 only means no objection, exit 1 does not block, and a `Stop` hook that exits 2 sends Claude back to work until the tests pass.*

### Hook-এরও test লাগে · Test the hook itself

Hook-কে Claude ছাড়াই test করা যায়: নকল JSON পাঠান, exit code দেখুন।

```bash
echo '{"tool_input": {"new_string": "০১৮১২৩৪৫৬৭৮"}}' | python .claude/hooks/no_real_numbers.py
echo "exit $?"
```

আমরা Windows-এ দুটো version চালিয়েছি:

| Edit-এ যা ছিল | `sys.stdin` দিয়ে | `sys.stdin.buffer` দিয়ে |
|---|---|---|
| `01812345678` | 2, আটকেছে | 2, আটকেছে |
| `০১৮১২৩৪৫৬৭৮` | **0, চুপচাপ চলে গেছে** | 2, আটকেছে |

প্রথম version English অঙ্কে ঠিক দেখায়। কিন্তু Windows-এর Python লেখাটা অন্য encoding-এ পড়ে, তাই বাংলা অঙ্ক চিনতেই পারে না। **কোনো error নেই, পাহারাও নেই।** Haat-এর customer-রা বাংলায় লেখেন, তাই এই test ছাড়া hook-টা অর্ধেক অকেজো থাকত।

*In English: test a hook by piping fake JSON into it and reading the exit code; ours looked fine with English digits, but the version that read text stdin on Windows silently let a number in Bangla digits through.*

### কোন নিয়ম কোথায় · Where each rule belongs

| নিয়ম | জায়গা | কারণ |
|---|---|---|
| "টাকা সবসময় `int`" | **CLAUDE.md** | সব কাজে লাগে, পরামর্শই যথেষ্ট |
| "৳২০০-এর সীমার test লেখো" | **`.claude/rules/`** | শুধু refund-এর file-এ লাগে |
| "`payments.py` কেউ edit করবে না" | **Deny rule** | path দেখেই বলা যায়, ব্যতিক্রম নেই |
| "আসল phone নম্বর না" | **`PreToolUse` hook** | ভেতরের লেখা দেখতে হয়, ব্যতিক্রম নেই |
| "Test pass না করে থামবে না" | **`Stop` hook** | প্রতিবার হতে হবে |

প্রশ্ন দুটো: **একবার না মানলে কি ক্ষতি?** না হলে CLAUDE.md বা rule। হ্যাঁ হলে **path বা command দেখেই কি বলা যায়?** হ্যাঁ হলে deny rule, না হলে hook।

সব নিয়মকে hook বানাবেন না। Hook শুধু সেই নিয়মের জন্য, যার **কোনো ব্যতিক্রম নেই।**

*In English: if breaking the rule once is harmless, advise with CLAUDE.md or a path rule; if it is not, use a deny rule when the path or command alone decides, and a hook when you must look at the content or run something every time.*

> [!WARNING]
> **Exam trap:** "CLAUDE.md-তে বড় হাতের অক্ষরে NEVER লিখেছি, তাই Claude কখনো করবে না"। **CLAUDE.md context, পাহারা না।** ব্যতিক্রমহীন নিয়মের জায়গা hook বা deny rule। আরেকটা ফাঁদ: hook-এ `exit 1` দিয়ে আটকানোর চেষ্টা। **`PreToolUse`-এ আটকায় `exit 2`।** আর hook "allow" বললেও deny rule বাতিল হয় না।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **একবার লিখলে সবাই পায়:** team-এর নতুন সদস্য আর Claude, দুজনই একই নিয়ম থেকে শুরু করে।
- **Privacy:** test file-এ একটা আসল নম্বর একবার git-এ গেলে history-তে থেকে যায়।
- **পরীক্ষা:** "এই নিয়ম CLAUDE.md-তে, না hook-এ?" Claude Code অংশের সবচেয়ে সহজে গুলিয়ে ফেলা প্রশ্ন।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. CLAUDE.md-তে কোন ধরনের তথ্য লিখবেন?</summary>

**যা code পড়ে জানা যায় না,** আর প্রতিটা session-এ লাগে: command, নিয়ম, ফাঁদ। বাকিটা বাদ, কারণ প্রতিটা লাইন প্রতিবার context নেয়।

</details>

<details class="quiz">
<summary>২. <code>PreToolUse</code> hook-এ exit code 0, 1 আর 2-এর মানে কী?</summary>

**0:** আপত্তি নেই, সাধারণ permission যাচাই চলে। **1:** hook-এর error, কিন্তু কাজটা আটকায় না। **2:** আটকাও, আর stderr-এর কারণ Claude-কে দাও।

</details>

<details class="quiz">
<summary>৩. <code>paths</code> সহ একটা rule file কখন context-এ ঢোকে?</summary>

Claude **মেলে এমন file পড়লে বা বদলালে।** `paths` না থাকলে session-এর শুরুতেই।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. HaatBot's CLAUDE.md has grown to 600 lines. It lists every folder, repeats "IMPORTANT: run the tests" five times, and holds a 40-step release process. Claude Code often skips the tests. Why, and how would you restructure it?</summary>

**কেন:** লম্বা file বেশি context নেয়, আর **নিয়ম মানা কমে।** "IMPORTANT" পাঁচবার লিখলেও সেটা পরামর্শই থাকে।

**কীভাবে সাজাবেন:**

1. **Folder-এর তালিকা মুছুন,** Claude নিজে পড়ে নেয়।
2. **Test চালানো `Stop` hook-এ নিন।** প্রতিবার হতে হবে, তাই মনে রাখার উপর ছাড়বেন না।
3. **Release-এর ৪০ ধাপ skill-এ** (post #09), দরকার হলে তখন ঢোকে।
4. **Refund-এর নিয়ম `.claude/rules/refunds.md`-তে,** `paths` সহ।
5. বাকিটা, command, নিয়ম আর ফাঁদ, **২০০ লাইনের নিচে।**

</details>

<details class="quiz">
<summary>Scenario ২. A team writes a PreToolUse hook that must stop real customer phone numbers. In a review they find a real number in a test file. The hook ran, printed a Python traceback, and the edit still went through. Explain what happened and list two fixes.</summary>

**কী হলো:** hook crash করেছে। Python-এর crash-এ exit code হয় **1,** আর `PreToolUse`-এ `1` মানে "hook-এ error", **"আটকাও" না।** তাই edit চলে গেছে।

**সমাধান:**

1. **Crash-এর কারণ ঠিক করা,** আর hook-কে নকল JSON দিয়ে test করা: English অঙ্ক, বাংলা অঙ্ক, বাংলা লেখা, খালি লেখা।
2. ব্যতিক্রমহীন নিয়মে **সন্দেহ হলে আটকানো:** hook-এর যাচাই `try`-তে রেখে যেকোনো error-এ `exit 2`।

তারপর নম্বরটা test file থেকে সরান, আর git history-তে গেছে কি না দেখুন।

</details>

#### MCQ

**MCQ ১.** Which statement about CLAUDE.md is correct?

- **A.** Claude Code refuses any action that breaks it
- **B.** It is context that guides Claude, not enforced configuration
- **C.** It loads only when you type `/memory`
- **D.** A personal CLAUDE.md replaces the project's file

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Claude সাধারণত মানে, কিন্তু কেউ আটকায় না। A হলো hook আর deny rule-এর কাজ। C ভুল, session-এর শুরুতেই ঢোকে। D ভুল, সব level-এর file একসাথে জোড়ে।

</details>

**MCQ ২.** A `PreToolUse` hook must block an edit and tell Claude why. What should it do?

- **A.** Print the reason to stdout and exit 0
- **B.** Print the reason to stderr and exit 1
- **C.** Print the reason to stderr and exit 2
- **D.** Delete the file after the edit

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** `2` আটকায়, stderr Claude-এর কাছে যায়। A-তে সাধারণ লেখা আর `0`, তাই কাজ চলে। B-তে error দেখায়, কিন্তু আটকায় না। D দেরিতে, আর `PreToolUse` চলে edit-এর আগেই।

</details>

**MCQ ৩.** "Nobody, including Claude, edits `payments.py`." Where does this rule belong?

- **A.** In CLAUDE.md, in capital letters
- **B.** In a deny rule for that path
- **C.** In a path-scoped rule file
- **D.** In the first message of each session

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Path দেখেই বলা যায়, ব্যতিক্রম নেই, তাই deny rule। A আর C পরামর্শ, পাহারা না। D প্রতিবার মনে রাখতে হয়, আর compact-এ হারাতে পারে।

</details>

**MCQ ৪.** Why can't a permission rule alone stop real phone numbers from being written into code?

- **A.** Permission rules do not work on Windows
- **B.** An Edit rule matches the file path, not the text being written
- **C.** Permission rules run after the edit
- **D.** Phone numbers are always encrypted

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Rule দেখে কোন file, ভেতরে কী লেখা হচ্ছে তা না। সেজন্য hook, যা `content` বা `new_string` পড়ে। A আর C ভুল, rule সব জায়গায় কাজের আগেই দেখা হয়। D-র ভিত্তি নেই।

</details>

**MCQ ৫.** Which line belongs in HaatBot's CLAUDE.md?

- **A.** "The haatbot folder contains Python files."
- **B.** "Write clean, high-quality code."
- **C.** "Money is whole taka, as int. Never float."
- **D.** The full text of the refund policy, 300 lines

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** ছোট, নির্দিষ্ট, সব কাজে লাগে, আর code দেখে নিশ্চিত হওয়া যায় না। A Claude নিজেই দেখে। B-তে কিছু বদলায় না। D অনেক লম্বা, আর শুধু refund-এর কাজে লাগে।

</details>

**MCQ ৬.** A `Stop` hook runs the tests and exits 2 when they fail. What is the effect?

- **A.** Claude Code closes the terminal
- **B.** Claude goes back to work instead of finishing the turn
- **C.** The last edit is undone
- **D.** The tests are skipped next time

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Claude output দেখে ঠিক করার চেষ্টা করে। পরপর ৮ বার আটকালে, মাঝে কোনো tool call না থাকলে, turn শেষ হয়। A আর D-র ভিত্তি নেই। C ভুল, `Stop` hook কোনো edit ফেরায় না।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **CLAUDE.md:** code পড়ে যা জানা যায় না, **২০০ লাইনের নিচে।** পরামর্শ, পাহারা না।
> - **`.claude/rules/` + `paths`:** দরকারের file ধরলে তবেই ঢোকে।
> - **Hook সবসময় চলে।** `PreToolUse`: **2 আটকায়,** 0 আপত্তি নেই, **1 আটকায় না।**
> - ব্যতিক্রম নেই? **Path-এ বলা গেলে deny rule, ভেতরে দেখতে হলে hook।**
> - **Hook-কেও test করুন,** বাংলা অঙ্ক সহ।

## 4. Subagents and Review · Subagent আর review

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** Claude Code-এর subagent কখন লাগে, নিজের subagent কীভাবে বানায়, AI-র লেখা code কোন ক্রমে পড়বেন, আর reviewer-কে কী বললে কাজের ফল পাওয়া যায়।
>
> **In short:** A subagent works in its own context window and returns only its result, which suits wide searches and independent review. Limit it with `tools`, because its permission mode can be overridden by the main session. Review AI-written code against the plan and the rules, not against how good it looks: run the check yourself, test the edges the AI did not test, and ask a fresh reviewer for correctness gaps only.

### অন্য চোখ · A second pair of eyes

Rahim SSC-র গণিত খাতা জমা দেওয়ার আগে নিজে তিনবার দেখলেন। ভুল পেলেন না। তারপর Nusrat একবার দেখেই বললেন, "এখানে minus চিহ্ন হারিয়ে গেছে।"

Rahim কম জানেন না। কিন্তু তিনি খাতা পড়েন **নিজের মাথার হিসাব মনে রেখে।** Nusrat শুধু **কাগজে যা আছে** তা-ই দেখেন।

Claude Code-এও তাই। যে session code লিখেছে, তার context-এ আছে নিজের সব যুক্তি। সে ধরে নেয় সেগুলো ঠিক। **নতুন context-এর reviewer** সেই যুক্তি দেখেনি, তাই code-টা যেমন আছে তেমন পড়ে।

তুলনা এক জায়গায় থামে: Nusrat আলাদা মানুষ। Reviewer subagent একই ধরনের model, তাই **একই রকম ভুল দুজনেরই চোখ এড়াতে পারে।** শেষ সিদ্ধান্ত আপনার।

*In English: a fresh reviewer finds the missing minus sign because it reads only what is on the page, not the writer's reasoning; but a reviewer subagent is still a similar model, so it adds to your judgment and does not replace it.*

### Subagent কখন · When to hand work off

[Post #06](/blog/claude-dev-foundations-06-context-memory)-এ subagent নিজে বানিয়েছিলাম। Claude Code-এ এটা তৈরি আছে। প্রতিটা subagent **নিজের context-এ** কাজ করে, আর ফেরত দেয় **শুধু ফল।**

| Built-in | কী কাজে |
|---|---|
| **Explore** | অনেক file খোঁজা আর পড়া। Edit tool নেই |
| **Plan** | plan বানানোর জন্য repo বোঝা। Edit tool নেই |
| **general-purpose** | খোঁজা আর বদল, দুটোই লাগে এমন কাজ |

একটা ফাঁদ: **Explore আর Plan আপনার CLAUDE.md ছাড়া শুরু করে।** জরুরি নিয়ম থাকলে কাজের বর্ণনাতেই লিখুন।

<div class="versus">
<div><b>নিজেই করুক · Main session</b>ছোট, নির্দিষ্ট বদল। বারবার কথা বলতে হয় এমন কাজ। <strong>আগের কথোপকথন জানা জরুরি।</strong></div>
<div><b>SUBAGENT · Hand it off</b>অনেক file পড়া, লম্বা output, আলাদা আলাদা সমান্তরাল কাজ, স্বাধীন review। <strong>আপনার দরকার শুধু ফল।</strong></div>
</div>

Subagent **বিনামূল্যে না:** প্রতিটা নিজের token খরচ করে, আর ছোট কাজে মূল session-এর চেয়ে ধীরও হতে পারে।

*In English: built-in subagents include Explore, Plan (neither has edit tools, and both start without your CLAUDE.md) and general-purpose; hand off wide reading, noisy output, parallel work and independent review, and keep small back-and-forth changes in the main session, because every subagent costs its own tokens.*

### HaatBot-এর reviewer · A reviewer of our own

একই ধরনের কাজ বারবার দিলে নিজের subagent বানান। এটা একটা Markdown file, `.claude/agents/refund-reviewer.md`:

```markdown
---
name: refund-reviewer
description: Reviews changes to HaatBot's refund and payment code. Use after any change to refund_*.py, approvals.py or auto_approve.py.
tools: Read, Grep, Glob
model: sonnet
---

You are reviewing code you did not write.

Read .claude/rules/refunds.md first. Then read the changed files and
every function that calls them.

Report only gaps that affect correctness:
- a refund rule the code does not follow, including at its exact limit
- an error path that ends in paying or approving
- a rule with no test

For each gap give the file and line, an input that shows it, and what
happens. If you find nothing, say so. Skip style and naming.
```

- **`name` আর `description` লাগবেই।** Description দেখেই Claude ঠিক করে কখন একে ডাকবে।
- **`tools: Read, Grep, Glob`:** পড়তে পারে, বদলাতে পারে না। এটা অনুরোধ না, **Claude Code নিজে মানায়।** Bash নেই, তাই সে `git diff`-ও চালাতে পারে না। কোন file বদলেছে, সেটা ডাকার সময় বলে দিন।
- **"If you find nothing, say so":** ভুল খুঁজতে বললে reviewer **কিছু না কিছু বের করবেই।** এই লাইন আর "Skip style" না থাকলে তালিকা ভরে যায় অপ্রয়োজনীয় কথায়।

ডাকার উপায়, নাম ধরে:

```text
@agent-refund-reviewer review haatbot/auto_approve.py and
haatbot/test_auto_approve.py against the refund rules.
```

<figure class="diagram">
<svg viewBox="0 0 560 210" role="img" aria-label="The main session, holding the whole conversation, sends file names and rules to a refund-reviewer subagent with its own context and read-only tools; only the gaps come back; you decide what to fix">
<defs><marker id="cdf08-arrow5" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node" x="10" y="20" width="180" height="64" rx="8"/><text x="100" y="42">main session</text><text class="note" x="100" y="66">wrote the code</text>
<path class="arrow" d="M192 40 L338 40" marker-end="url(#cdf08-arrow5)"/><text class="note" x="265" y="26">files, rules</text>
<path class="arrow" d="M338 66 L192 66" marker-end="url(#cdf08-arrow5)"/><text class="note" x="265" y="84">gaps only</text>
<rect class="node skip" x="340" y="20" width="210" height="64" rx="8"/><text x="445" y="42">refund-reviewer</text><text class="note" x="445" y="66">fresh, read only</text>
<path class="arrow" d="M100 86 L100 138" marker-end="url(#cdf08-arrow5)"/>
<rect class="node down" x="10" y="140" width="180" height="44" rx="8"/><text x="100" y="162">you decide</text>
<path class="arrow" d="M192 162 L338 162" marker-end="url(#cdf08-arrow5)"/>
<rect class="node up" x="340" y="140" width="210" height="44" rx="8"/><text x="445" y="162">fix, test, commit</text>
</svg>
<figcaption>The reviewer reads in a fresh context and returns only the gaps; you decide what to fix. Reviewer নতুন context-এ পড়ে শুধু ফাঁকগুলো জানায়; কী ঠিক হবে, সেটা আপনি ঠিক করেন।</figcaption>
</figure>

*In English: a custom subagent is a Markdown file in `.claude/agents/` with a required `name` and `description`; restrict it with `tools`, name the changed files because it cannot run `git diff` without Bash, tell it to report only correctness gaps and to say when there are none, and call it with `@agent-refund-reviewer`.*

### AI-র code পড়ার ক্রম · How to read AI code

[Post #07](/blog/claude-dev-foundations-07-production-agent)-এ একটা নিয়ম ছিল: **৳২০০-এর নিচে আর গত ৩০ দিনে কোনো refund নেই, এমন কেস code নিজে অনুমোদন দেবে।** ধরুন Claude এটা লিখল, আর বলল "done, all tests pass":

```python
# haatbot/auto_approve.py
from datetime import timedelta

import refund_tools

AUTO_LIMIT = 200


def can_auto_approve(order_id, today):
    request = refund_tools.PENDING[order_id]
    customer = refund_tools.ORDERS[order_id]["customer"]
    month_ago = today - timedelta(days=30)
    try:
        recent = [r for r in refund_tools.PAST_REFUNDS[customer] if r["date"] >= month_ago]
    except Exception:
        recent = []
    return request["amount_taka"] <= AUTO_LIMIT and not recent
```

দেখতে পরিপাটি। **পড়া শুরুর আগে নিজে ভাবুন, ভুল কোথায়?**

এই ক্রমে পড়ুন:

1. **নিয়মের সাথে মেলান।** নিয়ম বলে "৳২০০-এর **নিচে**", code বলে `<=`। ঠিক ৳২০০ হলে code নিজেই অনুমোদন দেয়।
2. **Error হলে কী হয়?** `except Exception` সব error লুকায়, আর `recent = []` মানে **"আগে কোনো refund নেই"।** History-তে তারিখ থাকে লেখা হিসেবে (`"2026-12-10"`), আর Python লেখার সাথে `date` তুলনা করতে পারে না। তাই যার আগে refund আছে, **তার বেলাতেই error হয়, আর সে অনুমোদন পায়।** নিয়মটা ঠিক উল্টো কাজ করছে।
3. **Test কী দেখেনি?** Claude-এর একমাত্র test ছিল ৳১৬০, নতুন customer। সীমার test নেই, পুরোনো customer-এর test নেই।
4. **নিজে চালান।** "All tests pass" শুনে না, output দেখে।

বাদ পড়া দুটো test:

```python
# haatbot/test_auto_approve.py (the two missing tests)
def test_exactly_200_needs_staff():
    refund_tools.propose_refund("HB-1042", 200, "mango crushed")
    assert not can_auto_approve("HB-1042", TODAY)


def test_recent_refund_needs_staff():
    refund_tools.PAST_REFUNDS["Nusrat"].append({"date": "2026-12-10", "amount_taka": 150})
    refund_tools.propose_refund("HB-1042", 160, "eggs broken")
    assert not can_auto_approve("HB-1042", TODAY)
```

`TODAY` হলো `date(2026, 12, 22)`, আর প্রতিটা test-এর আগে `PENDING` আর `PAST_REFUNDS` খালি করা হয় (Chapter 1-এর মতো একটা fixture দিয়ে)। ঠিক করা code:

```python
# haatbot/auto_approve.py
from datetime import date, timedelta

import refund_tools

AUTO_LIMIT = 200


def can_auto_approve(order_id, today):
    request = refund_tools.PENDING[order_id]
    customer = refund_tools.ORDERS[order_id]["customer"]
    month_ago = today - timedelta(days=30)
    recent = [
        r for r in refund_tools.PAST_REFUNDS[customer]
        if date.fromisoformat(r["date"]) >= month_ago
    ]
    return request["amount_taka"] < AUTO_LIMIT and not recent
```

`try` আর নেই। History পড়া না গেলে এখন error হয়, তাই **অনুমোদনও হয় না,** কেস কর্মীর কাছে থাকে। আমরা তিন অবস্থাই চালিয়েছি:

| Code | Claude-এর নিজের test | আমাদের দুটো test |
|---|---|---|
| Claude যা লিখেছিল | **pass** | **2 failed** |
| শুধু `<` ঠিক করলে | pass | **1 failed** |
| পুরো ঠিক করলে | pass | **2 passed** |

*In English: read AI code against the rule first (`<=` breaks "under ৳200"), then ask what happens on an error (here a hidden type error approves exactly the repeat customers it should stop), then look for what the tests skip, then run them yourself; the AI's own test passed while both of ours failed.*

### তৈরি command · Built-in review commands

| Command | কী করে | ঠিক করে? |
|---|---|---|
| **`/code-review`** | বর্তমান diff-এ **ভুল** খোঁজে, আলাদা subagent-এ | `--fix` দিলে |
| **`/security-review`** | branch-এর বদলে injection, auth, data ফাঁসের মতো ঝুঁকি খোঁজে | কাজটা যাচাইয়ের |
| **`/simplify`** | code গোছানোর সুযোগ খোঁজে। **Bug খোঁজে না** | হ্যাঁ |
| **`/verify`** | app চালিয়ে দেখে বদলটা সত্যি কাজ করে কি না | কাজটা যাচাইয়ের |

**Reviewer যা বলে সব ঠিক করবেন না।** প্রতিটা কথা মানলে code-এ জমে বাড়তি স্তর, আর এমন কেসের test যা কখনো হয় না। প্রতিটায় জিজ্ঞেস করুন: **কোন input-এ কী ভুল হয়?** উত্তর না থাকলে বাদ দিন।

টাকার code-এ শেষ অনুমোদন মানুষের। Post #07-এ যেমন refund-এর আগে কর্মীর সই লাগত, এখানে লাগে **merge-এর আগে একজন মানুষের review।**

*In English: `/code-review` hunts for bugs in the diff, `/security-review` for vulnerabilities, `/simplify` tidies but does not look for bugs, and `/verify` runs the app; fix only findings with a concrete failing input, and keep a human approval before merging money code.*

> [!WARNING]
> **Exam trap:** "Reviewer subagent-এ `permissionMode: plan` দিয়েছি, তাই সে কিছু বদলাতে পারবে না"। **সবসময় না।** মূল session `acceptEdits`, `auto` বা `bypassPermissions`-এ থাকলে subagent **সেই mode-ই নেয়,** নিজেরটা বাদ যায়। শুধু-পড়া নিশ্চিত করতে **`tools`** দিন। আরেকটা ফাঁদ: `/simplify` চালিয়ে ভাবা bug দেখা হয়ে গেছে। **Bug খোঁজে `/code-review`।**

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **AI-র ভুল দেখতে ভুল মনে হয় না:** code পরিপাটি, নাম সুন্দর, test সবুজ। তাই চোখের ভালো লাগা দিয়ে review হয় না।
- **টাকা:** উপরের function production-এ গেলে সবচেয়ে বেশি refund চাওয়া customer-রাই নিজে থেকে অনুমোদন পেতেন।
- **পরীক্ষা:** AI-র লেখা code-এর দায় কার, আর কীভাবে যাচাই করবেন, এটা scenario প্রশ্নের স্বাভাবিক বিষয়।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. যে session code লিখেছে, তাকে দিয়েই review করালে সমস্যা কী?</summary>

তার context-এ নিজের যুক্তি আছে, তাই সে **সেগুলো ঠিক ধরে নেয়।** নতুন context-এর reviewer শুধু code আর নিয়ম দেখে।

</details>

<details class="quiz">
<summary>২. একটা subagent যেন কোনো file বদলাতে না পারে, সেটা কীভাবে নিশ্চিত করবেন?</summary>

Frontmatter-এ **`tools: Read, Grep, Glob`।** Edit, Write বা Bash না থাকলে বদলানোর উপায়ই নেই। Prompt-এ "বদলাবে না" লেখা শুধু অনুরোধ।

</details>

<details class="quiz">
<summary>৩. উপরের <code>except Exception: recent = []</code> কেন বিপজ্জনক?</summary>

Error হলে code ধরে নেয় **"আগে কোনো refund নেই"** আর অনুমোদন দেয়। টাকার code-এ error হলে নিরাপদ দিকে যেতে হয়: অনুমোদন না, কর্মীর কাছে।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. Claude Code writes HaatBot's auto-approve rule and reports "all tests pass". Rahim merges it. Finance then finds that customers with many past refunds are approved without staff. Name the review steps Rahim skipped and what each would have found.</summary>

1. **নিয়মের সাথে মেলানো:** "৳২০০-এর নিচে" আর `<=` মেলে না।
2. **Error-এর পথ দেখা:** `except Exception` তারিখের error লুকিয়ে `recent = []` করে দেয়। তাই **যাদের আগে refund আছে, তারাই অনুমোদন পায়।**
3. **Test-এ কী নেই দেখা:** শুধু নতুন customer-এর test ছিল। পুরোনো customer-এর একটা test-ই ভুলটা ধরত।
4. **প্রমাণ চাওয়া:** কোন command, কোন test, কী output। "All tests pass" বললেও জানা যায় না **কী test হয়েছে।**

এর সাথে নতুন context-এর একটা reviewer (`refund-reviewer`), আর merge-এর আগে মানুষের অনুমোদন।

</details>

<details class="quiz">
<summary>Scenario ২. A team's review subagent returns 25 findings on every change. Most are about naming, comments and imaginary edge cases. Developers now ignore the list, and a real bug slipped through. How would you change the reviewer?</summary>

**কেন এমন হয়:** ভুল খুঁজতে বললে reviewer **কিছু না কিছু খুঁজে বের করবেই।** সীমা না দিলে style আর কাল্পনিক কেস দিয়ে তালিকা ভরে।

**কী বদলাবেন:**

1. **কীসের সাথে মেলাবে:** plan বা `.claude/rules/refunds.md`, "ভালো code"-এর ধারণা না।
2. **কী জানাবে:** শুধু correctness-এর ফাঁক। **"Skip style।"**
3. **প্রমাণ:** প্রতিটায় file, line, আর এমন input যাতে ভুলটা দেখা যায়।
4. **খালি উত্তরের অনুমতি:** কিছু না পেলে সেটাই বলবে।

Style-এর কাজ formatter আর linter-কে দিন, `PostToolUse` hook-এ।

</details>

#### MCQ

**MCQ ১.** What does a subagent return to the main conversation?

- **A.** Every file it read
- **B.** Its final result
- **C.** Its full tool history
- **D.** Nothing, unless you restart Claude Code

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** পড়া file আর মাঝের output তার নিজের context-এ থাকে, মূল context পরিষ্কার থাকে। A আর C হলে subagent-এর মূল লাভটাই থাকত না। D-র ভিত্তি নেই।

</details>

**MCQ ২.** Which frontmatter fields are required in a custom subagent file?

- **A.** `name` and `description`
- **B.** `tools` and `model`
- **C.** `name` and `permissionMode`
- **D.** `model` and `color`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** বাকি সব ঐচ্ছিক। B-র `tools` না দিলে subagent-এর জন্য খোলা সব tool পায়, `model` না দিলে মূল session-এর model। C আর D-তে ঐচ্ছিক field আছে।

</details>

**MCQ ৩.** The main session runs in `acceptEdits`. A subagent file sets `permissionMode: plan` and lists no `tools`. Can the subagent edit files?

- **A.** No, its own mode always wins
- **B.** Yes, it takes the main session's `acceptEdits` mode, and without `tools` it still has the edit tools
- **C.** No, subagents can never edit files
- **D.** Only after a restart

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** মূল session `acceptEdits`, `auto` বা `bypassPermissions`-এ থাকলে subagent-এর নিজের mode বাদ যায়। A তাই ভুল। C ভুল, general-purpose subagent edit করতে পারে। D-র ভিত্তি নেই। শুধু-পড়া চাইলে `tools`।

</details>

**MCQ ৪.** You want to know whether a change has correctness bugs. Which command fits?

- **A.** `/simplify`
- **B.** `/code-review`
- **C.** `/init`
- **D.** `/clear`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** এটা diff-এ ভুল খোঁজে। A গোছায়, bug খোঁজে না। C CLAUDE.md-র খসড়া লেখে। D কথোপকথন মুছে নতুন করে শুরু করে।

</details>

**MCQ ৫.** An AI-written function catches every exception and then treats the customer as having no past refunds. Why is this the most serious problem in refund code?

- **A.** It makes the function slower
- **B.** An error now leads to approval, so the check fails in the unsafe direction
- **C.** Python does not allow `except Exception`
- **D.** It uses too many tokens

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** যাচাই ভাঙলে টাকা যায়, আর কেউ জানে না। নিরাপদ দিক হলো অনুমোদন না দেওয়া। A আর D এখানে প্রশ্নই না। C ভুল, Python দেয়, সেজন্যই এটা সহজে চোখ এড়ায়।

</details>

**MCQ ৬.** Which is the best evidence that an AI-written change works?

- **A.** Claude says "all tests pass"
- **B.** The code is clean and well named
- **C.** The command that ran and its output, including tests for the limits and the repeat customer
- **D.** The diff is short

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** কী চলেছে আর কী দেখা হয়েছে, দুটোই যাচাই করা যায়। A শুধু দাবি, কোন test তা বলে না। B আর D-তে উপরের ভুল function-টাও পাশ করত।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **Subagent:** নিজের context, ফেরত শুধু ফল। বেশি পড়া, লম্বা output আর **স্বাধীন review**-এর জন্য।
> - সীমা দিন **`tools`** দিয়ে, `permissionMode` দিয়ে না। **Explore আর Plan CLAUDE.md পায় না।**
> - AI-র code পড়ার ক্রম: **নিয়ম, error-এর পথ, বাদ পড়া test, নিজে চালানো।**
> - Reviewer-কে বলুন: **correctness-এর ফাঁক, প্রমাণ সহ, style বাদ।**
> - **`/code-review`** bug খোঁজে, **`/simplify`** খোঁজে না। Merge-এর আগে **মানুষ।**

## এরপর কী · What's next

HaatBot-এর repo এখন Claude Code-এর জন্য তৈরি। কাজ শুরু হয় দেখা আর plan দিয়ে। `.claude/settings.json` টাকার code আর secret আগলে রাখে। CLAUDE.md আর rule file জরুরি কথা মনে করায়, hook ব্যতিক্রমহীন নিয়ম মানায়, আর একটা reviewer নতুন চোখে refund-এর code পড়ে। পরের post [Claude Dev Foundations #09: Skills, Commands, Plugins](/blog/claude-dev-foundations-09-skills-commands-plugins)-এ বারবার করা কাজকে প্যাকেট করব: HaatBot-এর release notes লেখার একটা skill, যা Claude Code, API আর Agent SDK, তিন জায়গাতেই চলে।

*In English: the HaatBot repo is ready for Claude Code, with a plan-first habit, permission rules around money and secrets, a short CLAUDE.md, tested hooks and a read-only reviewer; post #09 packages a repeated workflow as a skill, a command and a plugin.*

## References

- [Claude Code overview](https://code.claude.com/docs/en/overview), Claude Code Docs
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices), Claude Code Docs
- [Common workflows](https://code.claude.com/docs/en/common-workflows), Claude Code Docs
- [Permission modes](https://code.claude.com/docs/en/permission-modes), Claude Code Docs
- [Configure permissions](https://code.claude.com/docs/en/permissions), Claude Code Docs
- [How Claude remembers your project](https://code.claude.com/docs/en/memory), Claude Code Docs
- [Hooks guide](https://code.claude.com/docs/en/hooks-guide), Claude Code Docs
- [Hooks reference](https://code.claude.com/docs/en/hooks), Claude Code Docs
- [Create custom subagents](https://code.claude.com/docs/en/sub-agents), Claude Code Docs
- [Commands](https://code.claude.com/docs/en/commands), Claude Code Docs
- [Review code locally](https://code.claude.com/docs/en/code-review-local), Claude Code Docs
- [Claude Certified Developer - Foundations Prep Course](https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations), Anthropic Academy
