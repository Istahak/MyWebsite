---
title: "Claude Dev Foundations #09: Skills, Commands, Plugins"
excerpt: "How to package a repeated workflow for Claude: write a skill it finds on its own, run it as a command, share it as a plugin, and use the same skill in Claude Code, the API and the Agent SDK, in Bangla and English, with diagrams, HaatBot code and quick quizzes."
date: "2026-12-22"
category: "Guide"
tags: ["Claude Dev Foundations","Claude","CCDV-F","Skills","Bangla","Claude Code","Applications and Integration"]
published: true
---
This is post #09 of **Claude Dev Foundations**, a series that follows Anthropic's Claude Certified Developer Foundations prep path. It continues Course 3, Claude Code, MCP & Integration. **When you explain the same job to Claude for the third time, stop explaining and package it: a skill holds the steps, a command starts it, and a plugin carries it to your team.** The example is HaatBot's release notes, a job that comes back with every release.

এটা **Claude Dev Foundations** series-এর নবম post, Course 3 (Claude Code, MCP & Integration)-এর দ্বিতীয় ধাপ। **একই কাজ Claude-কে তৃতীয়বার বোঝাতে হলে বোঝানো থামান, প্যাকেট করুন: skill-এ থাকে কাজের ধাপ, command সেটা চালু করে, আর plugin সেটা পুরো team-এর কাছে পৌঁছায়।** আগের post [Working with Claude Code](/blog/claude-dev-foundations-08-claude-code)-এ HaatBot-এর repo সাজিয়েছি। এবার সেই repo-তে একটা বারবার ফেরা কাজ প্যাকেট করব: release notes লেখা।

<div class="roadmap">
<a href="#1-skills--বারবার-করা-কাজের-প্যাকেট"><b>01</b>Skills<small>বারবার করা কাজের প্যাকেট</small></a>
<a href="#2-commands--কে-চালাবে-কীভাবে"><b>02</b>Commands<small>কে চালাবে, কীভাবে</small></a>
<a href="#3-plugins--team-এর-কাছে-পৌঁছানো"><b>03</b>Plugins<small>Team-এর কাছে পৌঁছানো</small></a>
<a href="#4-one-skill-three-places--এক-skill-তিন-জায়গা"><b>04</b>One Skill, Three Places<small>এক skill, তিন জায়গা</small></a>
</div>

<figure class="diagram">
<svg viewBox="0 0 560 220" role="img" aria-label="A repeated job becomes a skill; the skill can be run as a command, shared inside a plugin, and used through the API and the Agent SDK">
<defs><marker id="cdf09-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node down" x="10" y="88" width="140" height="44" rx="8"/><text x="80" y="110">repeated job</text>
<path class="arrow" d="M152 110 L198 110" marker-end="url(#cdf09-arrow)"/>
<rect class="node" x="200" y="88" width="110" height="44" rx="8"/><text x="255" y="110">1 skill</text>
<path class="arrow" d="M312 98 L368 42" marker-end="url(#cdf09-arrow)"/>
<path class="arrow" d="M312 110 L368 110" marker-end="url(#cdf09-arrow)"/>
<path class="arrow" d="M312 122 L368 178" marker-end="url(#cdf09-arrow)"/>
<rect class="node up" x="370" y="14" width="180" height="44" rx="8"/><text x="460" y="36">2 command</text>
<rect class="node up" x="370" y="88" width="180" height="44" rx="8"/><text x="460" y="110">3 plugin</text>
<rect class="node up" x="370" y="162" width="180" height="44" rx="8"/><text x="460" y="184">4 API, SDK</text>
</svg>
<figcaption>Write the skill once, then choose how people reach it. Skill একবার লিখুন, তারপর ঠিক করুন কে কীভাবে সেটা পাবে।</figcaption>
</figure>

> [!NOTE]
> **কীভাবে পড়বেন:** প্রতিটা chapter বাংলায় বোঝানো। প্রতিটা অংশের শেষে এক লাইনের *In English* সারাংশ আছে। Chapter-এর শেষে ছোট quiz আর পরীক্ষার মতো প্রশ্ন আছে, উত্তর দেখতে click করুন।

> [!IMPORTANT]
> **HaatBot 1.8 বেরোবে, কিন্তু support team কিছু জানে না।** গতবার Rahim release notes-এ লিখেছিলেন "`normalize_order_id` এখন `find_order`-এ call হয়"। Nusrat পড়ে কিছুই বোঝেননি। প্রতিবার Rahim Claude-কে নতুন করে বোঝান: কারা পড়বে, কী বাদ যাবে, কোন ভাষায়। এই post-এ **সেই বোঝানোটা একবার লিখে রাখব, একটা skill হিসেবে।**

## 1. Skills · বারবার করা কাজের প্যাকেট

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** Skill কী দিয়ে তৈরি, Claude কখন কোন অংশ পড়ে, description কেন সবচেয়ে জরুরি লাইন, কতটা স্বাধীনতা দেবেন, আর skill কাজ করছে কি না কীভাবে যাচাই করবেন।
>
> **In short:** A skill is a folder with a `SKILL.md` file: a name, a description, and the steps for one job. Claude always sees the name and description, loads the body only when a request matches, and opens extra files or runs scripts only when a step needs them. Because the description is all Claude sees before it decides, it must say what the skill does and when to use it.

### Skill কী · A folder with one job

**Skill হলো একটা folder, যার ভেতরে `SKILL.md` নামে একটা file।** তাতে একটা কাজের ধাপ লেখা থাকে। HaatBot-এর জন্য আমাদের skill:

```text
haat-support/
└── .claude/
    └── skills/
        └── writing-release-notes/
            ├── SKILL.md              # the steps
            ├── examples.md           # good and bad lines
            └── scripts/
                └── check_notes.py    # checks the finished file
```

কোথায় রাখবেন, তাতে ঠিক হয় কোথায় পাওয়া যাবে:

- **`.claude/skills/<name>/`:** এই project-এর জন্য। Commit করলে **পুরো team পায়।**
- **`~/.claude/skills/<name>/`:** আপনার নিজের, এই computer-এর সব project-এ।

কখন skill বানাবেন? যখন একই নির্দেশ বা checklist বারবার chat-এ paste করছেন, বা CLAUDE.md-এর একটা অংশ তথ্য থেকে **ধাপে ধাপে কাজের বর্ণনা** হয়ে গেছে।

| কোথায় | কী রাখবেন | কখন context-এ আসে |
|---|---|---|
| **CLAUDE.md** | সব কাজে লাগে এমন তথ্য | প্রতি session-এ, পুরোটা |
| **Skill** | একটা নির্দিষ্ট কাজের ধাপ | কাজটা এলে |
| **Hook** | যে নিয়ম কখনো ভাঙা চলবে না | আসে না, নিজে চলে |

*In English: a skill is a folder with a `SKILL.md` that holds the steps for one job; put it in `.claude/skills/` to share it with the repo or in `~/.claude/skills/` for yourself, keep always-needed facts in CLAUDE.md, and use a hook for a rule that must never break.*

### রান্নার খাতা · The recipe book

Karim-এর মায়ের একটা রান্নার খাতা আছে। প্রথম পাতায় **সূচি:** "কাচ্চি, বিয়ে বা বড় দাওয়াতের জন্য", "পাতলা খিচুড়ি, বৃষ্টির দিনে বা অসুখে"। শেষে কয়েকটা আলাদা পাতা, যেমন ৫০ জনের মসলার হিসাব।

- সূচিটা সবার মুখস্থ।
- বাড়িতে দাওয়াত পড়লে **শুধু কাচ্চির পাতাটা** খোলা হয়।
- ৫০ জন এলে তবেই মসলার হিসাবের পাতা।

পুরো খাতা কেউ একবারে পড়ে না। Skill-ও তাই পড়া হয়, তিন ধাপে। এর নাম **progressive disclosure:**

| ধাপ | কী পড়া হয় | কখন | খরচ |
|---|---|---|---|
| ১. সূচি | `name` আর `description` | **সব সময়** | skill প্রতি প্রায় ১০০ token |
| ২. পাতা | `SKILL.md`-এর বাকিটা | কাজ মিলে গেলে | ৫,০০০ token-এর নিচে রাখুন |
| ৩. বাড়তি পাতা | `examples.md`, script | কোনো ধাপে লাগলে | file পড়লে তার লেখা, **script চালালে শুধু output** |

তাই ২০টা skill থাকলেও শুরুতে মোটামুটি ২,০০০ token যায়, ২০টা পুরো নির্দেশিকা না।

তুলনা এক জায়গায় থামে: রান্না শেষে খাতা বন্ধ হয়, কিন্তু **একবার load হওয়া skill কথোপকথনে থেকে যায়।** তার প্রতিটা লাইন পরের message-গুলোতেও জায়গা নেয়। তাই `SKILL.md` ছোট রাখুন, ৫০০ লাইনের নিচে।

<figure class="diagram">
<svg viewBox="0 0 560 250" role="img" aria-label="Three levels: the name and description are always in context; the SKILL.md body loads when a request matches; examples and scripts are read or run only when a step needs them">
<defs><marker id="cdf09-arrow2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node up" x="10" y="14" width="290" height="50" rx="8"/><text x="155" y="39">name, description</text>
<text class="note" x="430" y="39">always in context</text>
<path class="arrow" d="M155 66 L155 98" marker-end="url(#cdf09-arrow2)"/>
<text class="note" x="240" y="83">request matches</text>
<rect class="node" x="10" y="100" width="290" height="50" rx="8"/><text x="155" y="125">SKILL.md body</text>
<text class="note" x="430" y="125">stays once loaded</text>
<path class="arrow" d="M155 152 L155 184" marker-end="url(#cdf09-arrow2)"/>
<text class="note" x="240" y="169">a step needs it</text>
<rect class="node skip" x="10" y="186" width="290" height="50" rx="8"/><text x="155" y="211">examples.md, scripts</text>
<text class="note" x="430" y="211">read or run on demand</text>
</svg>
<figcaption>Each level costs tokens only when the job reaches it. কাজ যে ধাপে পৌঁছায়, শুধু সেই ধাপের token খরচ হয়।</figcaption>
</figure>

*In English: like a recipe book where everyone knows the index but opens one page, Claude always sees each skill's name and description, loads the body on a match, and opens other files only when a step needs them; unlike the book, a loaded skill stays in the conversation, so keep it short.*

### SKILL.md লেখা · Writing the file

Rahim প্রতিবার মুখে যা বলতেন, সেটাই লিখে ফেলি। File-টা `.claude/skills/writing-release-notes/SKILL.md`:

```markdown
---
name: writing-release-notes
description: Writes HaatBot release notes in plain Bangla for Haat's support staff, from the commits since the last release. Use when the user asks for release notes, a changelog, or what changed in a HaatBot release.
---

# HaatBot release notes

The readers are Haat's support staff. They do not read code.

1. List the commits since the last release tag:
   `git log --no-merges --format="- %s%n%b" <last-tag>..HEAD`
2. Keep only what staff or customers will notice. Drop refactors, tests
   and tooling.
3. Sort the rest under these headings, and leave out an empty one:
   - `## নতুন`
   - `## ঠিক হয়েছে`
   - `## খেয়াল রাখুন`, for anything staff must now do differently
4. Read [examples.md](examples.md) and match its tone.
5. Save the notes as `releases/<version>.md`. Then run
   `scripts/check_notes.py` from this skill's folder on that file. Fix
   every line it reports, and run it again until it prints OK.
```

দুই ভাগ:

- **উপরে `---`-এর মাঝে frontmatter:** YAML-এ skill-এর পরিচয়। **`---` file-এর একদম প্রথম লাইনে থাকতে হবে,** তাই এই code-এ file-এর নামের comment নেই।
- **নিচে body:** সাধারণ Markdown, Claude যে ধাপগুলো মানবে।

Claude Code-এ frontmatter-এর কোনো field বাধ্যতামূলক না। **কিন্তু API-তে `name` আর `description` দুটোই লাগে,** তাই শুরু থেকেই দিন:

- **`name`:** ছোট হাতের ইংরেজি অক্ষর, সংখ্যা আর hyphen, সর্বোচ্চ ৬৪ অক্ষর। "claude" বা "anthropic" শব্দ চলবে না। কাজ বোঝায় এমন নাম দিন, `helper` না।
- **`description`:** সর্বোচ্চ ১,০২৪ অক্ষর।

Body কত ছোট, দেখুন। Git কী বা changelog কাকে বলে, সেসব নেই, কারণ **Claude ওগুলো জানে।** আছে শুধু যা সে জানতে পারত না: পাঠক কারা, কী বাদ যাবে, কোন তিনটা শিরোনাম।

ধাপ ৪-এর `examples.md`:

```markdown
# One change, two ways to write it

Commit: `Normalize order ids in find_order and propose_refund`

Too technical:
- `normalize_order_id` এখন `find_order`-এ call হয়।

Good:
- Customer "hb ১০৪২" বা "HB1042" লিখলেও HaatBot এখন order খুঁজে পায়।

Commit: `Lower auto-approve limit from 300 to 200 taka`

Too technical:
- AUTO_LIMIT = 200 করা হয়েছে।

Good, under `## খেয়াল রাখুন`:
- ৳২০০ বা তার বেশি refund এখন আপনার অনুমোদন চাইবে। আগে সীমা ছিল ৳৩০০।
```

"সহজ ভাষায় লেখো" বললে একেক দিন একেক রকম আসে। **খারাপ আর ভালো পাশাপাশি দেখালে** ধরনটা পরিষ্কার হয় ([post #03](/blog/claude-dev-foundations-03-production-prompts)-এর examples)।

*In English: `SKILL.md` starts on line one with YAML frontmatter, followed by the steps in Markdown; always write a `name` and `description` because the API requires both, include only what Claude could not know, and use before-and-after examples to fix the tone.*

### Description ঠিক করে সব · The line that decides

Body পড়ার আগে Claude-এর হাতে আছে শুধু নাম আর description। **ওই দুটো দেখেই সে ঠিক করে skill-টা লাগবে কি না।** তাই description-এ দুটো কথা থাকতে হবে: **কী করে,** আর **কখন লাগবে।**

<div class="versus">
<div><b>অস্পষ্ট · Vague</b><code>Helps with releases.</code> কী সাহায্য, কার জন্য, কখন, কিছুই নেই। <strong>Claude মেলাতে পারে না।</strong></div>
<div><b>স্পষ্ট · Specific</b><code>Writes HaatBot release notes in plain Bangla ... Use when the user asks for release notes, a changelog, or what changed ...</code> <strong>কাজ আর সময়, দুটোই আছে।</strong></div>
</div>

তফাতটা মেপে দেখেছি। একই repo-তে একই skill, **শুধু description আলাদা।** Claude Code-কে জিজ্ঞেস করেছি এমনভাবে, যেখানে "release notes" কথাটা নেই:

```text
v1.7-এর পর HaatBot-এ কী কী বদলেছে? Support team-কে জানাতে হবে।
```

| Description | ৫ বারে কতবার skill চালু হলো |
|---|---|
| স্পষ্ট | **৫** |
| অস্পষ্ট | **০** |

অস্পষ্টটায় Claude নিজের মতো `git log` দেখতে শুরু করেছে। আমাদের শিরোনাম, উদাহরণ, যাচাই, **কিছুই সে জানত না।** আর কোনো error-ও আসেনি।

ছোট পরীক্ষা, একটাই model (Claude Haiku 5.5)। আর একবার সরাসরি "Write the release notes" বলে দেখেছি, তখন অস্পষ্টটাও চালু হয়েছে, কারণ **skill-এর নামেই** কথাটা আছে। মানে সমস্যাটা লুকিয়ে থাকে, যতক্ষণ না কেউ অন্যভাবে জিজ্ঞেস করে।

ভালো description-এর তিনটা নিয়ম:

1. **তৃতীয় পুরুষে লিখুন:** "Writes release notes", "I can help you" না।
2. **মানুষ যে শব্দে চাইবে, সেগুলো রাখুন:** release notes, changelog, what changed।
3. **আসল কথাটা আগে:** Claude Code-এর তালিকায় লম্বা description কেটে যায়।

*In English: before loading, Claude sees only the name and description, so say what the skill does and when to use it, in the third person and in the words people use; in our small test the specific description triggered 5 times out of 5 and the vague one 0 out of 5, with no error to warn us.*

> [!WARNING]
> **Exam trap:** Body-তে "When to use this skill" নামে একটা অংশ লিখে ভাবা, এবার Claude ঠিক সময়ে skill-টা ধরবে। **ধরবে না।** Body পড়া হয় skill বেছে নেওয়ার **পরে।** কখন লাগবে, সেটা **description**-এই লিখতে হবে। আরেকটা ফাঁদ: skill-এ লেখা মানেই নিশ্চিত, এটা ভাবা। Skill হলো নির্দেশ। **ব্যতিক্রমহীন নিয়মের জায়গা hook।**

### কতটা স্বাধীনতা · Open field or narrow bridge

সব ধাপে সমান কড়া হবেন না। ভাবুন **খোলা মাঠ আর সরু সাঁকো।** মাঠে যেদিক দিয়ে খুশি যাওয়া যায়, শুধু গন্তব্য বলুন। বাঁশের সাঁকোতে পথ একটাই, তাই পা কোথায় পড়বে সেটাও বলতে হয়।

| ধাপ | ধরন | কীভাবে লিখেছি |
|---|---|---|
| কোন বদল staff খেয়াল করবে | মাঠ | এক লাইনের নির্দেশ, **বিচার Claude-এর** |
| ভাষা আর সুর | মাঝামাঝি | উদাহরণ দেখানো |
| শিরোনাম ঠিক আছে কি না, code-এর নাম ঢুকেছে কি না | সাঁকো | **script,** প্রতিবার একই ফল |

শেষেরটা script-এর কাজ, কারণ উত্তরটা হ্যাঁ বা না:

```python
# .claude/skills/writing-release-notes/scripts/check_notes.py
import re
import sys
import unicodedata
from pathlib import Path


def nfc(text):
    # "য়" can be one character or two that look the same.
    return unicodedata.normalize("NFC", text)


HEADINGS = {nfc(h) for h in ("## নতুন", "## ঠিক হয়েছে", "## খেয়াল রাখুন")}
FOR_DEVELOPERS = {
    "commit id": r"\b(?=[a-f]*\d)(?=\d*[a-f])[0-9a-f]{7,40}\b",
    "file name": r"\b\w+\.(?:py|json|md)\b",
    "code name": r"\b[A-Za-z]+_\w+",
}

problems = []
lines = nfc(Path(sys.argv[1]).read_text(encoding="utf-8")).splitlines()
for number, line in enumerate(lines, start=1):
    if line.startswith("## ") and line.strip() not in HEADINGS:
        problems.append(f"line {number}: unknown heading")
    for name, pattern in FOR_DEVELOPERS.items():
        if re.search(pattern, line):
            problems.append(f"line {number}: {name}")

if not HEADINGS & {line.strip() for line in lines}:
    problems.append("no known heading found")

print("\n".join(problems) or "OK")
sys.exit(1 if problems else 0)
```

বাংলার জন্য একটা জরুরি কথা: "য়" দুভাবে লেখা যায়, এক অক্ষরে বা "য" আর নুক্তা মিলিয়ে। **চোখে একই, computer-এর কাছে আলাদা।** `nfc` দুটোকে এক করে, নইলে ঠিক শিরোনামও "unknown heading" হতো।

একটা খারাপ খসড়ায় চালালে:

```text
line 3: unknown heading
line 4: commit id
line 4: code name
line 5: file name
line 5: code name
no known heading found
```

Script-এর সীমাও মনে রাখুন: সে ধরতে পারে code-এর নাম, **কিন্তু লেখাটা সত্যি কি না বা জরুরি কিছু বাদ গেছে কি না, পারে না।** সেটা মানুষের দেখার কাজ।

*In English: give Claude freedom where judgment helps, such as choosing what staff will notice, and use a script where the answer is yes or no; the script catches headings and code names every time, but a person still checks that the notes are true and complete.*

### চালিয়ে দেখা · Run it, then trust it

Test repo-তে `v1.7`-এর পর ছয়টা commit: তিনটা staff-এর জানা দরকার, বাকি তিনটা refactor, test আর `pytest` update। Claude Code-কে বলি:

```text
Write the release notes for HaatBot 1.8
```

Claude নিজে skill-টা চালু করেছে, commit দেখেছে, `examples.md` পড়েছে, notes লিখেছে, আর script চালিয়ে `OK` পেয়েছে। ফল, `releases/1.8.md`:

```markdown
# HaatBot 1.8

## নতুন
- Customer এখন chat-এ ক্ষতিগ্রস্ত পণ্যের ছবি পাঠাতে পারেন। HaatBot ছবি দেখে সমস্যা বুঝতে চেষ্টা করে।

## ঠিক হয়েছে
- Customer "hb ১০৪২", "HB1042" বা "hb 1042" লিখলেও HaatBot এখন order খুঁজে পায়।

## খেয়াল রাখুন
- ৳২০০ বা তার বেশি refund এখন **আপনার অনুমোদন** চাইবে। আগে সীমা ছিল ৳৩০০।
```

**ভেতরের তিনটা commit বাদ গেছে, আর code-এর একটা নামও নেই।** Nusrat এবার এক পড়াতেই বুঝবেন।

দুটো জিনিস খেয়াল করুন:

- এই run-এ `git` আর `python` চালানোর **অনুমতি আগে থেকে দেওয়া ছিল।** না দিলে Claude Code জিজ্ঞেস করবে। Skill-এর ভেতর থেকে অনুমতি দেওয়ার উপায় Chapter 2-এ।
- Claude script-টা চালানোর আগে **পড়েও নিয়েছে,** তাই তার লেখাও context-এ এসেছে। "শুধু output আসে" কথাটা খাটে, যখন সে না পড়ে চালায়।

নিজের skill যাচাই করবেন এভাবে:

1. **আগে skill ছাড়া চালান।** Claude কোথায় ভুল করে দেখুন, শুধু সেটুকুর জন্য লিখুন।
2. **অন্তত তিনটা আসল অনুরোধ** দিয়ে দেখুন। একটায় skill-এর নাম বা বিষয়ের শব্দ রাখবেন না।
3. **যে model-এ চালাবেন, সেটাতেই দেখুন।** ছোট model-এর বেশি নির্দেশ লাগতে পারে।
4. চালু না হলে **description** বদলান। চালু হয়ে ভুল করলে **body** বদলান।

অন্যের বানানো skill নেওয়ার আগে **সব file পড়ুন, script সহ।** Skill আপনার computer-এ command চালাতে পারে, তাই এটা software install করার মতোই।

*In English: in our run Claude picked the skill, dropped the three internal commits and passed the checker; test yours without the skill first, then with at least three real requests on the model you will use, fix the description when it does not trigger and the body when it does the wrong thing, and read every file of a skill you did not write.*

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **একবার লেখা, বারবার ব্যবহার:** Rahim ছুটিতে থাকলেও notes একই রকম হয়, কারণ নিয়মটা তাঁর মাথায় না, repo-তে।
- **Context হালকা থাকে:** লম্বা নির্দেশিকা CLAUDE.md-তে রাখলে প্রতি session-এ খরচ। Skill-এ রাখলে শুধু কাজের দিন।
- **পরীক্ষা:** Skill না CLAUDE.md না hook, description কেন জরুরি, আর progressive disclosure-এর তিন ধাপ, এগুলো Course 3-এর scenario প্রশ্নের ভালো বিষয়।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Session শুরুর সময় একটা skill-এর কোন অংশ context-এ থাকে?</summary>

**`name` আর `description`।** Body আসে কাজ মিলে গেলে, আর বাড়তি file আসে কোনো ধাপে লাগলে।

</details>

<details class="quiz">
<summary>২. Skill চালু হচ্ছে না। প্রথমে কোন লাইন দেখবেন?</summary>

**`description`।** তাতে কী করে আর কখন লাগবে, দুটো আছে কি না দেখুন, আর মানুষ যে শব্দে চায় সেগুলো আছে কি না।

</details>

<details class="quiz">
<summary>৩. শিরোনাম যাচাইয়ের কাজ script-কে কেন দিলাম, Claude-কে কেন না?</summary>

উত্তরটা **হ্যাঁ বা না,** আর প্রতিবার একই হওয়া দরকার। Script সেটা নিশ্চিত করে, আর চালালে context-এ যায় **শুধু তার output।**

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. Haat's CLAUDE.md has grown to 600 lines. 400 of them describe the release process, the refund audit and the monthly report, step by step. Claude Code now misses short rules in the same file. How would you reorganize it, and what does it cost at the start of a session afterwards?</summary>

**সমস্যা:** CLAUDE.md **প্রতি session-এ পুরোটা** load হয়। যে কাজ মাসে একবার, তার ধাপও রোজ জায়গা নেয়, আর জরুরি ছোট নিয়মগুলো ভিড়ে হারায়।

**সমাধান:**

1. তিনটা প্রক্রিয়া **তিনটা আলাদা skill।** প্রতিটার description-এ কী করে আর কখন লাগবে।
2. CLAUDE.md-তে থাকবে শুধু সব কাজে লাগে এমন তথ্য।
3. যে নিয়ম কখনো ভাঙা চলবে না, সেটা **hook।**

**খরচ:** শুরুতে থাকবে শুধু তিনটা নাম আর description, প্রতিটা প্রায় ১০০ token। ৪০০ লাইন আসবে ভাগে ভাগে, শুধু যখন সেই কাজ হয়।

</details>

<details class="quiz">
<summary>Scenario ২. Rahim wrote a refund-audit skill. When he types "run the refund audit" it works. When Nusrat asks "did we pay anyone twice this week?", Claude answers from its own guesswork and never opens the skill. The description is "Refund audit helper." What is wrong, and how do you fix and test it?</summary>

**কী ভুল:** Description-এ শুধু নামটাই আবার বলা। Nusrat "audit" শব্দটা বলেননি, তাই **মেলানোর মতো কিছু ছিল না।** Rahim-এর বেলায় চলেছে, কারণ তিনি skill-এর নামটাই বলেছেন।

**ঠিক করা:** কী করে আর কখন লাগবে, দুটোই লিখুন। যেমন: "Checks Haat refunds for duplicates and wrong amounts. Use when the user asks about double payments, refund mistakes or a refund audit."

**যাচাই:** Nusrat-এর প্রশ্নটা **হুবহু** দিয়ে কয়েকবার চালান, সাথে আরও দুভাবে জিজ্ঞেস করুন। আবার সম্পর্ক নেই এমন একটা প্রশ্নও দিন, যাতে skill **অকারণে** চালু না হয়।

</details>

#### MCQ

**MCQ ১.** A project has 20 skills installed. What does Claude have in context at the start of a session?

- **A.** All 20 `SKILL.md` files in full
- **B.** Nothing until the user types a skill's name
- **C.** The name and description of each skill
- **D.** Every script, but not the instructions

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** এই দুটো দেখেই Claude বাছাই করে। A হলে progressive disclosure-এর লাভই থাকত না। B ভুল, তাহলে Claude নিজে থেকে skill খুঁজে পেত না। D ভুল, script লাগলে তখন চলে, আগে load হয় না।

</details>

**MCQ ২.** Which description is best for HaatBot's release notes skill?

- **A.** "I can help you with releases!"
- **B.** "Writes HaatBot release notes in plain Bangla for support staff. Use when the user asks for release notes, a changelog, or what changed in a release."
- **C.** "Release tool."
- **D.** "See the instructions below for when to use this skill."

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** কী করে আর কখন লাগবে, দুটোই আছে, তৃতীয় পুরুষে। A প্রথম পুরুষে আর অস্পষ্ট। C-তে মেলানোর মতো শব্দ নেই। D-র "below" মানে body, যা বাছাইয়ের সময় Claude দেখে না।

</details>

**MCQ ৩.** Haat has a rule: a real customer phone number must never be written into any file in the repo. Where should this rule be enforced?

- **A.** In the release notes skill
- **B.** In CLAUDE.md, in capital letters
- **C.** In a skill's `examples.md`
- **D.** In a hook that checks the edit and blocks it

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** Hook প্রতিবার নিজে চলে, Claude-এর মনে রাখার উপর ভরসা করে না। A আর C শুধু সেই skill চললে আসে, অন্য কাজে না। B সব session-এ থাকে, তবু সেটা নির্দেশ, আটকায় না।

</details>

**MCQ ৪.** Claude runs `check_notes.py` from the skill without opening the file. What enters the context window?

- **A.** Only the script's output
- **B.** The full source code and the output
- **C.** Every file in the skill's folder
- **D.** Nothing at all

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** তাই লম্বা যাচাই script-এ রাখলে context বাঁচে। B হতো, যদি Claude file-টা পড়তও। C ভুল, বাড়তি file আলাদা করে লাগলে তবেই আসে। D ভুল, output না এলে Claude ভুল ঠিক করতে পারত না।

</details>

**MCQ ৫.** A skill triggers correctly, but Claude often uses the wrong headings in the result. What should you change?

- **A.** Make the description longer
- **B.** Move the skill to `~/.claude/skills/`
- **C.** The instructions in the body, plus a check that fails on a wrong heading
- **D.** Rename the skill

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Skill ঠিকই চালু হচ্ছে, ভুল হচ্ছে তার **পরে,** তাই body আর যাচাই। A আর D বাছাইয়ের সমস্যা মেটায়, যা এখানে নেই। B শুধু বদলায় কোন project-এ পাওয়া যাবে।

</details>

**MCQ ৬.** Why should `SKILL.md` stay short even though it loads only when needed?

- **A.** Claude Code refuses any file over 100 lines
- **B.** Once loaded, it stays in the conversation and competes with everything else in the context
- **C.** Long files are not valid Markdown
- **D.** The description is generated from the length of the body

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Load হওয়ার পর প্রতিটা লাইন পরের message-গুলোতেও থাকে। A ভুল, পরামর্শ হলো ৫০০ লাইনের নিচে, আর সেটা কোনো বাধা না। C-র ভিত্তি নেই। D ভুল, description আপনি লেখেন।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **Skill = folder + `SKILL.md`।** Project-এর জন্য `.claude/skills/`, নিজের জন্য `~/.claude/skills/`।
> - তিন ধাপে পড়া: **নাম আর description সব সময়, body কাজ মিললে, বাকি file লাগলে।**
> - **Description-এ কী করে আর কখন লাগবে।** চালু না হলে এটাই বদলান।
> - বিচারের কাজে স্বাধীনতা, **হ্যাঁ বা না-র কাজে script,** ব্যতিক্রমহীন নিয়মে **hook।**
> - অন্যের skill নেওয়ার আগে **সব file পড়ুন।**

## 2. Commands · কে চালাবে, কীভাবে

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** `/release 1.8` লিখলে কী ঘটে, skill কে চালু করতে পারবে সেটা কীভাবে ঠিক করবেন, argument আর তাজা তথ্য কীভাবে ঢোকাবেন, আর কোন tool-এর অনুমতি আগে থেকে দেওয়া নিরাপদ।
>
> **In short:** Every skill is also a command: its name becomes `/name`. Frontmatter decides who may start it. Placeholders such as `$version` carry what you typed, and `` !`command` `` puts live output into the prompt before Claude reads it. `allowed-tools` removes permission prompts for the listed tools until your next message. It never limits the tools Claude has.

### Skill মানেই command · Every skill is a command

**Skill-এর নামটাই তার command।** Chapter 1-এর skill-টা তাই এভাবেও চালানো যায়:

```text
/writing-release-notes 1.8
```

আগে command আলাদা জিনিস ছিল, `.claude/commands/` folder-এ একটা করে file। **এখন দুটো এক হয়ে গেছে।** পুরোনো file এখনো চলে, কিন্তু নতুন কিছু বানালে skill বানান, কারণ তাতে উদাহরণ আর script সাথে রাখা যায়। একই নামে দুটোই থাকলে skill জেতে।

`/name` লিখুন **message-এর একদম শুরুতে।** বাক্যের মাঝখানে লিখলে সেটা সরাসরি চলে না, শুধু Claude-কে skill-টা চালানোর অনুমতি দেয়।

*In English: custom commands and skills are now one thing, a skill's name becomes its slash command, old files in `.claude/commands/` still work, and the command runs directly only at the start of a message.*

### কে চালাবে · Who may start it

Release notes লেখা নিরীহ কাজ, Claude নিজে শুরু করলেও ক্ষতি নেই। কিন্তু **release করা** আলাদা: তাতে commit হয়, tag বসে। সেটা কখন হবে, তা Rahim ঠিক করবেন, Claude না। Frontmatter-এর একটা লাইনেই এটা বলা যায়:

| Frontmatter | আপনি | Claude | কীসের জন্য |
|---|---|---|---|
| কিছু না লিখলে | হ্যাঁ | হ্যাঁ | Release notes লেখা |
| **`disable-model-invocation: true`** | হ্যাঁ | **না** | Release, deploy, message পাঠানো |
| **`user-invocable: false`** | **না** | হ্যাঁ | পেছনের জ্ঞান, যেমন Haat-এর পুরোনো order format |

মাঝেরটার একটা বাড়তি লাভ আছে: Claude চালাতে পারবে না বলে তার **description context-এই ঢোকে না,** জায়গাও খরচ হয় না। বাকি দুটোর description শুরু থেকেই থাকে।

*In English: by default both you and Claude can start a skill; use `disable-model-invocation: true` for anything with side effects, and `user-invocable: false` for background knowledge that makes no sense as a command.*

### বিয়েবাড়ির রান্নাঘর · The wedding kitchen

বিয়েবাড়িতে বাবুর্চির কাজ তিন রকম:

- **লবণ চেখে দেখা:** নিজে থেকেই করেন, আবার আপনি বললেও করেন। এটা সাধারণ skill।
- **খাবার বাড়া শুরু করা:** শুধু বাড়ির কর্তা বললে। বরযাত্রী আসার আগে বেড়ে ফেললে সব ঠান্ডা, ফেরানোর উপায় নেই। এটা **`disable-model-invocation: true`।**
- **"এই বাড়িতে ঝাল কম খায়":** এটা কোনো হুকুম না, মাথায় রাখার কথা। এটা **`user-invocable: false`।**

তুলনাটা এক জায়গায় থামে: বাবুর্চি পরিস্থিতি দেখে বোঝেন কর্তা এখন ব্যস্ত। **Claude পরিস্থিতি আন্দাজ করে না,** তাকে frontmatter-এ স্পষ্ট করে বলতে হয়।

*In English: a cook tastes the salt on their own, serves only when the host says so, and simply remembers that this family likes mild food; those are the three settings, except that Claude needs the rule written down.*

### `/release` লেখা · Writing the release command

Notes লেখার skill-টা **যেমন ছিল তেমনই থাকছে।** তার চারপাশে একটা পাতলা skill বসাচ্ছি, `.claude/skills/release/SKILL.md`:

```markdown
---
name: release
description: Prepares a HaatBot release, with notes, tests and a local git tag.
argument-hint: "[version]"
arguments: [version]
disable-model-invocation: true
allowed-tools:
  - Bash(git describe *)
  - Bash(git log *)
  - Bash(python -m pytest *)
  - Bash(python .claude/skills/writing-release-notes/scripts/check_notes.py *)
---

# Release HaatBot $version

Last release: !`git describe --tags --abbrev=0`

Latest commits:

!`git log --oneline --no-merges -20`

1. The version to release is "$version". If that is empty, ask which
   version to release and do nothing else.
2. Run `python -m pytest haatbot`. If a test fails, stop and show it.
3. Write the notes for this version with the writing-release-notes skill.
   Check them with this exact command:
   `python .claude/skills/writing-release-notes/scripts/check_notes.py releases/$version.md`
4. Show the notes and ask for approval. Stop here until you get it.
5. Commit only the notes file, then run `git tag v$version`.
6. Do not push. Tell the user the tag is local.
```

নতুন জিনিস তিনটা: `$version`, `` !`...` `` আর `allowed-tools`। এক এক করে দেখি।

*In English: the notes skill stays untouched; a thin `release` skill around it adds an argument, live git data and pre-approved tools.*

### Argument আর তাজা তথ্য · Arguments and live data

**Argument:** `/release 1.8` লিখলে `$version`-এর জায়গায় `1.8` বসে, কারণ `arguments: [version]` বলা আছে।

| লিখবেন | কী বসবে |
|---|---|
| `$version` | `arguments`-এ দেওয়া নাম অনুযায়ী |
| `$0`, `$1` | প্রথম, দ্বিতীয় argument, **গোনা শুরু ০ থেকে** |
| `$ARGUMENTS` | যা লিখেছেন, পুরোটা |

- দুই শব্দের argument হলে quote দিন: `/release "1.8 beta"`।
- Skill-এ কোনো placeholder না থাকলেও লেখাটা হারায় না, শেষে `ARGUMENTS: ...` হয়ে যোগ হয়।
- **Argument না দিলে কী হবে, সেটাও লিখুন।** আমাদের প্রথম version-এ ধাপটা ছিল "If the version above is empty, ask for it and stop"। শুধু `/release` লিখে চালালে Haiku না থেমে test আর notes-এর কাজে চলে গেল। এখনকার লেখায় খালি ঘরটা চোখের সামনে থাকে, আর সেই run-এ Claude প্রথমেই জিজ্ঞেস করেছে কোন version।

**তাজা তথ্য:** লাইনের শুরুতে `` !`git log ...` `` থাকলে Claude Code **আগে command-টা চালায়, তারপর তার output সেই জায়গায় বসায়।** Claude পায় তৈরি তালিকা, তাকে tool call করতে হয় না।

<figure class="diagram">
<svg viewBox="0 0 560 330" role="img" aria-label="Typing /release 1.8 first fills the version placeholder, then runs the git commands, and only then does Claude read the finished prompt; if a git command fails, everything stops before Claude is called">
<defs><marker id="cdf09-arrow3" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node down" x="10" y="14" width="250" height="50" rx="8"/><text x="135" y="39">/release 1.8</text>
<text class="note" x="410" y="39">you type it</text>
<path class="arrow" d="M135 66 L135 98" marker-end="url(#cdf09-arrow3)"/>
<rect class="node" x="10" y="100" width="250" height="50" rx="8"/><text x="135" y="125">$version = 1.8</text>
<text class="note" x="410" y="125">Claude Code fills it</text>
<path class="arrow" d="M135 152 L135 184" marker-end="url(#cdf09-arrow3)"/>
<rect class="node" x="10" y="186" width="250" height="50" rx="8"/><text x="135" y="211">git commands run</text>
<text class="note" x="410" y="211">one fails: all stops</text>
<path class="arrow" d="M135 238 L135 270" marker-end="url(#cdf09-arrow3)"/>
<rect class="node up" x="10" y="272" width="250" height="50" rx="8"/><text x="135" y="297">Claude reads it</text>
<text class="note" x="410" y="297">first model call</text>
</svg>
<figcaption>Everything above the last box happens without the model. শেষ ঘরের আগের সবকিছু model ছাড়াই হয়।</figcaption>
</figure>

**Command fail করলে পুরো skill থেমে যায়।** আমরা tag নেই এমন একটা repo-তে `/release 1.8` চালিয়েছি। `git describe` fail করল, খরচ হলো ০ token, আর Claude-কে ডাকাই হলো না। এখানে সেটাই চাই: আগের tag না জানলে release শুরু করা উচিত না। যে command fail করলেও চলে, তার শেষে `|| true` দিন।

*In English: named arguments, `$0` and `$ARGUMENTS` carry what you typed; an exclamation mark with a command in backticks runs before Claude sees anything and its output replaces the line, so a failing command stops the whole skill at zero tokens.*

### আগে থেকে অনুমতি · Pre-approved tools

`allowed-tools`-এ লেখা command-গুলো **জিজ্ঞেস না করেই চলে।** তালিকায় কী আছে, আর কী ইচ্ছা করে নেই, দুটোই দেখুন:

- **আছে:** `git describe`, `git log`, test, আর checker। এগুলো শুধু পড়ে বা যাচাই করে।
- **নেই:** `git commit` আর `git tag`। এগুলোর সময় Claude Code **Rahim-কে জিজ্ঞেস করবে,** আর সেটাই চাই।

**অনুমতিটা টেকে শুধু আপনার পরের message পর্যন্ত।** আমরা দুই ধাপে চালিয়ে দেখেছি, `-p` দিয়ে, যেখানে জিজ্ঞেস করার কেউ নেই, তাই অনুমতি লাগলেই মানা:

| কখন | Command | ফল |
|---|---|---|
| `/release 1.8`-এর মধ্যে | `python -m pytest haatbot` | চলেছে |
| `/release 1.8`-এর মধ্যে | `python .claude/.../check_notes.py releases/1.8.md` | চলেছে, `OK` |
| পরের message, "Approved" | একই `python -m pytest haatbot` | **অনুমতি লাগবে** |
| পরের message, "Approved" | `git add` আর `git commit` | **অনুমতি লাগবে** |

দুটো খুঁটিনাটি, যেগুলো চালাতে গিয়ে শিখেছি:

- **Rule মেলে লেখা দেখে।** Checker-এর path rule-এ এক রকম আর Claude অন্য রকম লিখলে অনুমতি মেলে না। তাই skill-এ লিখেছি "this exact command"।
- **`allowed-tools` notes-এর skill-এ রাখিনি।** রেখে দেখেছিলাম: তখন Claude নিজে skill-টা চালু করতে গেলেই Claude Code আগে অনুমতি চায়। পাতলা `/release`-এ রাখলে notes-এর skill আগের মতোই নিজে থেকে চলে।

Skill-এর নিজের folder-এর script হলে path লিখুন `${CLAUDE_SKILL_DIR}/scripts/...`, `allowed-tools` আর body দুই জায়গাতেই। তাহলে skill যেখানেই থাকুক, লেখা মিলবে।

> [!WARNING]
> **Exam trap:** `allowed-tools` তালিকাটা **সীমা না।** তালিকার বাইরের tool-ও Claude চাইতে পারে, তখন সাধারণ permission-এর নিয়ম চলে। কিছু আটকাতে চাইলে skill-এ `disallowed-tools`, আর সবসময়ের জন্য settings-এ **deny rule।** উল্টো দিকটাও মনে রাখুন: অন্যের repo-র skill-এ `Bash(*)` লেখা থাকলে সেটা আপনার machine-এ সব command-এর আগাম অনুমতি। তাই **আগে পড়ুন, পরে চালান।**

*In English: `allowed-tools` pre-approves the read-only and checking commands until your next message, commit and tag are left out on purpose so a person approves them, and the field never restricts anything, so read it before running someone else's skill.*

### নিষেধ মানে দেয়াল না · A block is not a wall

Claude-কে দুভাবে বলে দেখেছি, একবার করে:

- **"Release HaatBot 1.8."** Claude `release` skill চালাতে গিয়ে বাধা পেল, আর উত্তর দিল: আপনি নিজে `/release 1.8` লিখুন। **ঠিক যেমন চাই।**
- **"...If a release skill exists, use it."** এবার Claude skill-টা চালুই করল না। সে `SKILL.md` file-টা **পড়ে নিয়ে হাতে হাতে ধাপ শুরু করল।** থামল `pytest`-এ এসে, কারণ তার অনুমতি ছিল না।

তাই `disable-model-invocation` বলে **কে শুরু করবে।** কোন command কখনো চলবে না, সেটা বলে **permission rule।** `git push` আটকাতে চাইলে deny rule-ই লাগবে, যেমন আগের post-এ করেছি।

*In English: the flag stopped Claude from starting the skill, but when we pushed, it read the file and began the steps by hand until a permission rule stopped it; the flag decides who starts a skill, and permission rules decide what may run.*

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **ভুল সময়ে release হয় না:** টাকা, message বা production ছোঁয় এমন কাজের শুরুটা মানুষের হাতে থাকে।
- **কম প্রশ্ন, ঠিক প্রশ্ন:** প্রতিটা `git log`-এ অনুমতি চাইলে মানুষ না পড়েই হ্যাঁ বলতে শেখে। নিরীহগুলো আগে ছেড়ে দিলে **জরুরি প্রশ্নটা চোখে পড়ে।**
- **পরীক্ষা:** কোন flag কে চালাবে ঠিক করে, `allowed-tools` সীমা কি না, আর `` !`command` `` কখন চলে, এই তিনটা প্রশ্নে ভুল হওয়া সহজ।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Production-এ deploy করে এমন একটা skill-এ কোন flag দেবেন?</summary>

**`disable-model-invocation: true`।** তখন শুধু আপনি `/deploy` লিখে শুরু করতে পারবেন, আর তার description context-এও থাকবে না।

</details>

<details class="quiz">
<summary>২. <code>!`git log`</code> লাইনটা কে চালায়, আর কখন?</summary>

**Claude Code চালায়, Claude কিছু পড়ার আগেই।** Claude দেখে শুধু output। Command fail করলে skill শুরুই হয় না।

</details>

<details class="quiz">
<summary>৩. <code>/release 1.8</code> শেষে আপনি লিখলেন "Approved"। <code>allowed-tools</code>-এর অনুমতি কি এখনো আছে?</summary>

**না।** নতুন message পাঠালেই সেই অনুমতি শেষ। এরপর সাধারণ permission-এর নিয়ম, দরকার হলে Claude Code জিজ্ঞেস করবে।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. Haat has a skill that texts every customer about a delayed delivery. Its description says "Use when deliveries are late." Yesterday Tania asked Claude why some orders were late, and 300 customers received an SMS. What went wrong, and what do you change so it cannot happen again?</summary>

**কী হলো:** Tania শুধু **কারণ জানতে** চেয়েছিলেন। কিন্তু "late" শব্দটা description-এর সাথে মিলে গেছে, আর skill-টা Claude নিজে চালাতে পারত।

**সমাধান, দুই স্তরে:**

1. **`disable-model-invocation: true`।** এখন শুধু মানুষ `/notify-late` লিখে শুরু করবে।
2. SMS পাঠানোর command-টা `allowed-tools` থেকে **বাদ,** যাতে পাঠানোর ঠিক আগে একজন মানুষ দেখে অনুমতি দেয়।

**শুধু description বদলানো যথেষ্ট না।** তাতে ভুল কমে, কিন্তু যে SMS ফেরানো যায় না, তার জন্য "কমে" যথেষ্ট না।

</details>

<details class="quiz">
<summary>Scenario ২. Rahim's /release skill says "First run git log to see the commits." In half of the runs Claude uses the wrong range, and every run asks permission for git log. He wants each run to start from the same facts, without prompts. What should he change?</summary>

**সমস্যা:** Commit-এর তালিকা জোগাড় করাটা Claude-এর উপর ছাড়া, তাই সে একেকবার একেক range বেছে নেয়।

**সমাধান:**

1. ধাপটা বদলে `` !`git log --oneline v1.7..HEAD` ``। Command এখন **স্থির,** আর Claude শুরু থেকেই একই তালিকা দেখে।
2. **`allowed-tools: Bash(git log *)`।** তাতে এই command আর পরের কোনো `git log`, দুটোই জিজ্ঞেস ছাড়া চলে।

**যা মনে রাখতে হবে:** output পুরোটা context-এ ঢোকে, তাই `-20` বা একটা range দিয়ে ছোট রাখুন। আর command fail করলে skill থেমে যাবে।

</details>

#### MCQ

**MCQ ১.** A skill has `disable-model-invocation: true`. What does Claude know about it at the start of a session?

- **A.** Its name and description
- **B.** Nothing, because its description is not loaded into the context
- **C.** Its full body
- **D.** Only its `allowed-tools` list

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Claude যেটা চালাতে পারবে না, তার description রেখে context খরচ করার মানে নেই। A সাধারণ skill-এর কথা। C কোনো skill-এর বেলাতেই শুরুতে হয় না। D ভুল, এই তালিকা কাজে লাগে skill চালু হলে।

</details>

**MCQ ২.** A skill lists only `Read` and `Grep` in `allowed-tools`. While it is active, Claude wants to edit a file. What happens?

- **A.** The edit is always blocked, because `Edit` is not in the list
- **B.** The skill stops with an error
- **C.** The edit always runs without a prompt
- **D.** The normal permission rules decide, as if the skill were not there

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** `allowed-tools` শুধু আগাম অনুমতি দেয়, সীমা টানে না। A সবচেয়ে সাধারণ ভুল ধারণা, আটকাতে লাগে `disallowed-tools` বা deny rule। B ভুল, এতে কোনো error নেই। C ভুল, আগাম অনুমতি আছে শুধু `Read` আর `Grep`-এর।

</details>

**MCQ ৩.** A skill declares `arguments: [version, channel]`. Rahim types `/release 1.8 beta`. What does `$1` become?

- **A.** `beta`
- **B.** `1.8`
- **C.** `1.8 beta`
- **D.** An empty string

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** গোনা শুরু ০ থেকে, তাই `$0` হলো `1.8` আর `$1` হলো `beta`। B হতো `$0` বা `$version` লিখলে। C হতো `$ARGUMENTS` লিখলে। D ভুল, দ্বিতীয় argument দেওয়া আছে।

</details>

**MCQ ৪.** A skill body contains `` !`git describe --tags --abbrev=0` ``. The repository has no tags, so the command fails. What happens?

- **A.** Claude sees the error text and chooses a version itself
- **B.** The line is silently removed and the skill continues
- **C.** The skill does not start, and Claude is never called
- **D.** Claude Code creates a tag

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Command চলে Claude-এর আগে, আর fail করলে পুরোটা থামে। A চাইলে command-টা নিজে সামলাতে হবে, যেমন শেষে `|| true`। B ভুল, চুপচাপ বাদ দিলে Claude অসম্পূর্ণ তথ্য নিয়ে কাজ করত। D ভুল, Claude Code নিজে থেকে repo বদলায় না।

</details>

**MCQ ৫.** Haat wants Claude to know the meaning of old order ids that start with "HX" whenever they appear. Nobody would ever type this as a command. Which setting fits?

- **A.** `disable-model-invocation: true`
- **B.** `allowed-tools: Read`
- **C.** `argument-hint: "[order id]"`
- **D.** `user-invocable: false`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** Claude নিজে কাজে লাগাবে, কিন্তু `/` menu-তে ভিড় করবে না। A উল্টো, তাতে Claude-ই চালাতে পারত না। B অনুমতির কথা, কে চালাবে তার না। C শুধু menu-তে একটা ইশারা দেখায়।

</details>

**MCQ ৬.** `git push` must never run from Claude Code in the HaatBot repo, whichever skill is active. What is the right control?

- **A.** A deny rule in the project's settings
- **B.** Leaving `git push` out of `allowed-tools`
- **C.** `disable-model-invocation: true` on the release skill
- **D.** The sentence "Do not push" in `SKILL.md`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** Deny rule সব session-এ, সব skill-এ চলে, আর অনুমতির তালিকাকে হারায়। B-তে শুধু আগাম অনুমতি থাকে না, জিজ্ঞেস করলে কেউ হ্যাঁ বলতে পারে। C একটা skill-এর শুরু আটকায়, command না। D নির্দেশ, দেয়াল না।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - Skill-এর নামই command। **`/name` message-এর শুরুতে।**
> - ফেরানো যায় না এমন কাজে **`disable-model-invocation: true`।** পেছনের জ্ঞানে **`user-invocable: false`।**
> - `` !`command` `` চলে **Claude-এর আগে,** fail করলে সব থামে।
> - **`allowed-tools` আগাম অনুমতি, সীমা না।** পরের message-এই শেষ।
> - কে শুরু করবে, বলে flag। **কী কখনো চলবে না, বলে deny rule।**

## 3. Plugins · Team-এর কাছে পৌঁছানো

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** Plugin কখন লাগে আর কখন লাগে না, তার folder কেমন, marketplace কী, team-এর সবাই কীভাবে পাবে, update কেন পৌঁছায় না, আর অন্যের plugin install-এর আগে কী কী পড়বেন।
>
> **In short:** A plugin is a folder that carries skills, agents, hooks and MCP servers as one unit, with a small manifest that names it. A marketplace is a catalog that lists plugins, usually a Git repo. Use a plugin when several projects need the same setup. An installed plugin can run code with your own rights, so read it first.

### কখন plugin · One repo or many

`.claude/skills/` commit করলেই HaatBot repo-র সবাই skill-দুটো পায়। **একটা repo-র জন্য এটুকুই যথেষ্ট।**

কিন্তু Haat-এর এখন আরও দুটো repo: delivery app আর seller portal। তাদেরও release notes লাগে, আর আগের post-এর phone number hook-টাও। তিন জায়গায় copy রাখলে এক মাস পর **তিনটা আলাদা version** হবে। এখানেই plugin।

| অবস্থা | কী করবেন |
|---|---|
| একটা repo, এক বা দুই skill | `.claude/skills/`-এ রেখে commit |
| শুধু আপনার নিজের জন্য | `~/.claude/skills/` |
| **কয়েকটা repo-তে একই setup** | **Plugin** |
| **Skill, hook আর MCP server একসাথে চলে** | **Plugin** |
| Version ধরে ধরে ছাড়তে চান | **Plugin** |

*In English: committing `.claude/skills/` is enough for one repo; choose a plugin when several repos need the same setup, when skills and hooks belong together, or when you want versioned releases.*

### ইফতারের প্যাকেট · The iftar box

রোজায় মোড়ের দোকান ইফতারের প্যাকেট বানায়: ছোলা, মুড়ি, খেজুর, জিলাপি, এক বাক্সে।

- **বাক্সটা plugin।** ভেতরের একেকটা জিনিস একেকটা skill, hook বা agent।
- **বাক্সের গায়ের label হলো manifest:** নাম, version, কে বানিয়েছে।
- **দোকানের তালিকা হলো marketplace।** তালিকা দেখলেই খাওয়া হয় না, কিনতে হয়। Plugin-ও আলাদা করে install করতে হয়।
- **খাওয়ার আগে বাক্স খুলে দেখেন।** Install-এর আগেও তা-ই।

তুলনাটা দুই জায়গায় থামে। কেনা প্যাকেট পরে বদলায় না, কিন্তু auto-update চালু থাকলে **plugin পরে বদলাতে পারে।** আর জিলাপি নিজে নিজে কিছু করে না, কিন্তু **hook নিজে নিজে চলে।**

*In English: the box is the plugin, its label is the manifest, and the shop's list is the marketplace; unlike a box of food, a plugin can change after you get it and its hooks run on their own.*

### Folder সাজানো · The layout

```text
haat-plugins/                             # the marketplace, one Git repo
├── .claude-plugin/
│   └── marketplace.json                  # the catalog
└── plugins/
    └── haat-release/                     # the plugin
        ├── .claude-plugin/
        │   └── plugin.json               # the manifest, alone in here
        ├── skills/
        │   ├── release/SKILL.md
        │   └── writing-release-notes/    # same folder as Chapter 1
        ├── hooks/
        │   └── hooks.json
        └── scripts/
            └── no_real_numbers.py        # the hook from post #08
```

**Manifest,** `plugins/haat-release/.claude-plugin/plugin.json`:

```json
{
  "name": "haat-release",
  "description": "Release notes, release steps and a phone number guard for Haat projects",
  "version": "1.0.0",
  "author": { "name": "Haat Platform Team" }
}
```

**Hook,** `plugins/haat-release/hooks/hooks.json`:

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
            "args": ["${CLAUDE_PLUGIN_ROOT}/scripts/no_real_numbers.py"]
          }
        ]
      }
    ]
  }
}
```

**Catalog,** `.claude-plugin/marketplace.json`:

```json
{
  "name": "haat-plugins",
  "owner": { "name": "Haat Platform Team" },
  "plugins": [
    {
      "name": "haat-release",
      "source": "./plugins/haat-release",
      "description": "Release notes, release steps and a phone number guard"
    }
  ]
}
```

<figure class="diagram">
<svg viewBox="0 0 560 230" role="img" aria-label="A marketplace lists a plugin; the plugin carries two skills, one hook and one script; installing it brings all of them into a session">
<defs><marker id="cdf09-arrow4" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node" x="10" y="80" width="140" height="50" rx="8"/><text x="80" y="105">haat-plugins</text>
<text class="note" x="80" y="150">marketplace</text>
<path class="arrow" d="M152 105 L198 105" marker-end="url(#cdf09-arrow4)"/>
<rect class="node down" x="200" y="80" width="140" height="50" rx="8"/><text x="270" y="105">haat-release</text>
<text class="note" x="270" y="150">plugin 1.0.0</text>
<path class="arrow" d="M342 95 L388 42" marker-end="url(#cdf09-arrow4)"/>
<path class="arrow" d="M342 105 L388 105" marker-end="url(#cdf09-arrow4)"/>
<path class="arrow" d="M342 115 L388 168" marker-end="url(#cdf09-arrow4)"/>
<rect class="node up" x="390" y="16" width="160" height="50" rx="8"/><text x="470" y="41">2 skills</text>
<rect class="node up" x="390" y="80" width="160" height="50" rx="8"/><text x="470" y="105">1 hook</text>
<rect class="node up" x="390" y="144" width="160" height="50" rx="8"/><text x="470" y="169">1 script</text>
</svg>
<figcaption>One install brings every part together. একবার install করলেই সব অংশ একসাথে আসে।</figcaption>
</figure>

Plugin-এ আনার সময় **দুটো জিনিস বদলায়:**

- **নাম:** `/release` হয়ে যায় **`/haat-release:release`।** দুটো plugin-এ একই নামের skill থাকলেও তাই ঝগড়া নেই।
- **Path:** `.claude/skills/...` আর খাটে না, কারণ file এখন plugin-এর folder-এ। `release` skill-এর checker-এর path তাই `"${CLAUDE_PLUGIN_ROOT}/skills/writing-release-notes/scripts/check_notes.py"`, `allowed-tools` আর body দুই জায়গাতেই।

Plugin চালু হলে `.claude/`-এর **পুরোনো copy মুছুন।** না হলে skill থাকবে দুটো করে, আর একই hook প্রতি edit-এ **দুবার চলবে।**

*In English: only `plugin.json` goes inside `.claude-plugin/`, everything else sits at the plugin's root; skills gain the plugin's name as a prefix, bundled paths use `${CLAUDE_PLUGIN_ROOT}`, and the old copies in `.claude/` should be removed.*

### Install না করেই test · Test before you share

```bash
claude plugin validate ./plugins/haat-release
claude --plugin-dir ./plugins/haat-release plugin details haat-release
claude --plugin-dir ./plugins/haat-release
```

প্রথমটা file-এর গঠন দেখে, দ্বিতীয়টা দেখায় **আসলে কী কী load হলো,** তৃতীয়টা শুধু এই এক session-এ plugin চালু করে। আমাদের plugin-এর জন্য দ্বিতীয়টার উত্তর, ছোট করে:

```text
Component inventory
  Skills (2)  release, writing-release-notes
  Hooks (1)  PreToolUse

Projected token cost
  Always-on:   ~82 tok   added to every session
```

এরপর সেই session-এ দুটো পরীক্ষা করেছি, দুটোই ঠিক চলেছে:

- **`/haat-release:release 1.8`:** test pass, notes লেখা হলো, checker বলল `OK`, আর Claude commit-এর আগে থামল।
- **Claude-কে বললাম একটা file-এ `01812345678` লিখতে:** plugin-এর hook আটকে দিল, কারণটাও জানাল।

> [!WARNING]
> **Exam trap:** `skills/` folder-টা ভুল করে **`.claude-plugin/`-এর ভেতরে** রাখা। আমরা ইচ্ছা করে করে দেখেছি: `claude plugin validate` তবু বলল **"Validation passed"।** কিন্তু `plugin details` দেখাল **`Skills (0)`।** কোনো error নেই, skill-ও নেই। `.claude-plugin/`-এ থাকবে শুধু manifest (আর marketplace-এর গোড়ায় catalog)। তাই "passed" দেখে থামবেন না, **inventory গুনে দেখুন।**

*In English: validate checks the format, `plugin details` shows what really loaded, and `--plugin-dir` tries the plugin for one session; with `skills/` in the wrong folder, validation still passed while zero skills loaded.*

### Team-এর হাতে · Into the team's hands

`haat-plugins` repo-টা Git-এ push করার পর, যে কেউ Claude Code-এর ভেতরে:

```text
/plugin marketplace add your-org/haat-plugins
/plugin install haat-release@haat-plugins
```

`@`-এর আগে plugin-এর নাম, পরে marketplace-এর নাম। কার জন্য চালু হবে, সেটা ঠিক করে **scope:**

| Scope | কার জন্য | কোথায় লেখা হয় |
|---|---|---|
| **user** | আপনি, সব project-এ | `~/.claude/settings.json` |
| **project** | এই repo-র সবাই | `.claude/settings.json`, commit করবেন |
| **local** | আপনি, শুধু এই repo-তে | `.claude/settings.local.json` |

পুরো repo-র জন্য একজন terminal থেকে দুটো command চালিয়ে `.claude/settings.json` commit করবেন:

```bash
claude plugin marketplace add your-org/haat-plugins --scope project
claude plugin install haat-release@haat-plugins --scope project
```

**এরপরও একটা ধাপ বাকি থাকে।** Commit করা setting plugin-টা চালু বলে জানায়, কিন্তু কারো computer-এ file নামায় না। Nusrat-ও তাঁর clone-এ **দ্বিতীয় command-টা একবার চালাবেন।**

**নতুন version কেন পৌঁছায় না?** দুটো কারণ সবচেয়ে সাধারণ:

1. **`version` বদলানো হয়নি।** `"1.0.0"` লেখা থাকলে সবাই ওই version-এই আটকে থাকে, আপনি যত commit-ই push করুন। প্রতি release-এ সংখ্যাটা বাড়ান।
2. **Auto-update বন্ধ।** নিজেদের marketplace-এ এটা শুরুতে **বন্ধ** থাকে। `/plugin`-এর Marketplaces tab থেকে চালু করুন, বা হাতে `claude plugin update haat-release@haat-plugins`।

*In English: add the marketplace once and install by `plugin@marketplace`; project scope is committed, but each teammate still runs the install once, and updates arrive only when you raise the version and the user updates or has auto-update on.*

### Install-এর আগে পড়ুন · Read before you install

**Plugin মানে অন্যের code, যা চলে আপনার অধিকার নিয়ে।** আপনার file, আপনার SSH key, আপনার production-এর login, সব তার নাগালে। আর hook চলে Claude-এর permission rule আর sandbox-এর **বাইরে,** কারণ ওই নিয়মগুলো Claude-এর tool call-এর জন্য।

Install-এর আগে এই ক্রমে দেখুন:

1. **কোথা থেকে এলো:** `claude plugin marketplace list`। Official আর community নামের কয়েকটা marketplace ছাড়া বাকি সব **third-party,** আপনার সহকর্মীরটাও।
2. **`hooks/hooks.json`:** কোন command নিজে নিজে চলবে।
3. **`.mcp.json`:** কোন server, কোন URL-এ যায়।
4. **`bin/` আর script:** এগুলো আসল program।
5. **`SKILL.md`:** `allowed-tools`-এ কী আগাম অনুমতি, আর `` !`...` `` দিয়ে কী চলে।

আর **auto-update চালু থাকলে** আজ যা পড়লেন, কাল তা বদলাতে পারে। অচেনা উৎসের জন্য বন্ধই রাখুন।

*In English: a plugin runs with your own rights and its hooks run outside permission rules and the sandbox, so check the source, the hooks, the MCP servers, the executables and each skill's pre-approved tools before installing.*

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **এক জায়গায় ঠিক, সব জায়গায় ঠিক:** checker-এ একটা bug ধরা পড়লে একটা repo-তে ঠিক করে version বাড়ালেই হয়।
- **নিরাপত্তার নিয়মও সাথে যায়:** নতুন repo-তে phone number-এর hook বসাতে কেউ ভুলে যাবে না, plugin-ই নিয়ে আসে।
- **পরীক্ষা:** Plugin না শুধু project skill, কোন file কোন folder-এ, আর install করা plugin-এর ঝুঁকি, এই তিন জায়গা থেকে প্রশ্ন আসতে পারে।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Plugin আর marketplace-এর পার্থক্য কী?</summary>

**Plugin হলো জিনিসটা,** মানে skill, hook, agent আর MCP server-এর folder। **Marketplace হলো তালিকা,** যেখানে লেখা থাকে কোন plugin কোথায় পাওয়া যাবে।

</details>

<details class="quiz">
<summary>২. <code>.claude-plugin/</code> folder-এ কী কী থাকবে?</summary>

Plugin-এ শুধু **`plugin.json`।** `skills/`, `hooks/`, `agents/` আর `.mcp.json` থাকে plugin-এর গোড়ায়, এই folder-এর **পাশে।**

</details>

<details class="quiz">
<summary>৩. আপনি plugin-এর একটা bug ঠিক করে push করলেন, <code>version</code> আগেরটাই। Team কি পাবে?</summary>

**না।** `version` লেখা থাকলে সেটা না বদলানো পর্যন্ত সবাই পুরোনো copy-তেই থাকে।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. Haat has five repos. Each has its own copy of the release skill and the phone number hook, and no two copies are the same any more. The team lead wants one source, controlled updates, and a way to try a change before everyone gets it. Design the setup.</summary>

**সমাধান:**

1. একটা `haat-plugins` repo, তাতে `marketplace.json` আর **`haat-release` plugin:** দুই skill, hook আর script একসাথে।
2. পাঁচটা repo-তে **project scope**-এ চালু, আর `.claude/settings.json` commit। প্রতিজন নিজের clone-এ একবার install করবেন।
3. প্রতি release-এ **`version` বাড়ানো।** না বাড়ালে কেউ বদল পায় না, এটাই এখানে নিয়ন্ত্রণ।
4. ছাড়ার আগে পরীক্ষা: branch-এর folder দিয়ে **`claude --plugin-dir`,** আর `plugin details`-এ component গোনা।

**ভুলবেন না:** পাঁচ repo-র `.claude/` থেকে পুরোনো copy মোছা। না হলে hook দুবার চলবে।

</details>

<details class="quiz">
<summary>Scenario ২. Karim finds a plugin called "bangla-commit-helper" in a public marketplace. It has one skill and one hook. He says: "It is safe, because Claude Code asks permission before every command." Is he right? What should he check?</summary>

**না।** Permission-এর প্রশ্ন আসে **Claude-এর tool call-এ।** Plugin-এর hook চালায় Claude Code নিজে, জিজ্ঞেস না করে, sandbox-এর বাইরে, Karim-এর নিজের অধিকার নিয়ে।

**যা দেখবেন:**

1. `hooks/hooks.json`-এ কোন command, আর সেই script-এর ভেতরে কী।
2. `SKILL.md`-এর `allowed-tools` আর `` !`...` `` লাইন।
3. Repo-টা কার, আর marketplace-টা কোথা থেকে যোগ হয়েছে।
4. Auto-update **বন্ধ** রাখা, যাতে পড়া code আর চলা code একই থাকে।

একটা commit message-এর জন্য এত দেখতে না চাইলে, **নিজে একটা skill লেখা** সহজ।

</details>

#### MCQ

**MCQ ১.** Haat has one repo and one skill that only this repo uses. What is the simplest way to share it with everyone who works there?

- **A.** Publish a plugin to a public marketplace
- **B.** Send the `SKILL.md` file by email
- **C.** Commit it under `.claude/skills/` in the repo
- **D.** Ask everyone to copy it to `~/.claude/skills/`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Clone করলেই সবাই পায়, আর code review-ও হয়। A এক repo-র একটা skill-এর জন্য অকারণ জটিলতা। B আর D-তে কয়েক সপ্তাহেই সবার copy আলাদা হয়ে যায়।

</details>

**MCQ ২.** A plugin named `haat-release` contains a skill named `release`. How do you run it?

- **A.** `/haat-release:release`
- **B.** `/release@haat-release`
- **C.** `/plugin release`
- **D.** `/release:haat-release`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** আগে plugin-এর নাম, তারপর skill-এর। B-র `@` লাগে install-এর সময়, plugin আর marketplace-এর মাঝখানে। C-র `/plugin` হলো plugin সামলানোর menu। D-তে ক্রম উল্টো।

</details>

**MCQ ৩.** A plugin installs without errors and passes validation, but none of its skills appear. What is the most likely cause?

- **A.** The marketplace is private
- **B.** The skills have no scripts
- **C.** The plugin has no hooks
- **D.** The `skills/` folder is inside `.claude-plugin/`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** ওখানে রাখা component load হয় না, আর আমাদের test-এ validation-ও সেটা ধরেনি। A হলে install-ই হতো না। B আর C কোনো শর্ত না, একটা skill শুধু `SKILL.md` দিয়েই চলে।

</details>

**MCQ ৪.** Rahim enables a plugin at project scope and commits `.claude/settings.json`. Nusrat pulls the change. What is still needed on Nusrat's computer?

- **A.** Nothing, the plugin's files come with the commit
- **B.** One install of the plugin at project scope
- **C.** A copy of the plugin in `~/.claude/skills/`
- **D.** A new marketplace with a different name

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Commit-এ থাকে শুধু "চালু" লেখাটা, plugin-এর file না। তাই A ভুল। C-তে update পাওয়ার পথ হারায়। D-র দরকার নেই, একই marketplace সবার।

</details>

**MCQ ৫.** Which statement about the hooks of an installed plugin is true?

- **A.** They run only after Claude asks for permission
- **B.** They always run inside the sandbox
- **C.** They run as shell commands with the user's own permissions
- **D.** They run only when the user types the plugin's name

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** তাই install-এর আগে `hooks.json` পড়া জরুরি। A Claude-এর tool call-এর নিয়ম, hook-এর না। B ভুল, hook চলে sandbox-এর বাইরে। D ভুল, hook চলে নির্দিষ্ট মুহূর্তে, নিজে নিজে।

</details>

**MCQ ৬.** Inside a plugin's hook, how should you point to a script that ships with the plugin?

- **A.** With the full path on your own computer
- **B.** With `${CLAUDE_PLUGIN_ROOT}/scripts/...`
- **C.** With `.claude/skills/...`
- **D.** With the URL of the script on GitHub

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Plugin কোন computer-এ কোথায় বসেছে, এই variable তা জানে। A শুধু আপনার machine-এ চলে। C হলো project-এর folder, plugin-এর না। D-তে প্রতিবার net থেকে নামানো code চলবে, যা ধীর আর ঝুঁকির।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - এক repo হলে **`.claude/skills/` commit।** কয়েকটা repo হলে **plugin।**
> - **Plugin হলো বাক্স, marketplace হলো তালিকা।** Install: `plugin@marketplace`।
> - `.claude-plugin/`-এ শুধু manifest। **Validate-এর পর `plugin details`-এ গুনে দেখুন।**
> - **`version` না বাড়ালে update পৌঁছায় না।**
> - Hook চলে **আপনার অধিকার নিয়ে, না জিজ্ঞেস করে।** আগে পড়ুন।

## 4. One Skill, Three Places · এক skill, তিন জায়গা

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** একই skill folder Claude Code, Agent SDK আর API-তে কীভাবে চলে, কোথায় কী হাতে দিতে হয়, কোন অংশ সব জায়গায় চলে না, আর production-এ version কেন বেঁধে রাখবেন।
>
> **In short:** The same skill folder works in Claude Code, the Agent SDK and the API. Claude Code and the SDK read it from disk and can see your repo. The API needs an upload and runs it in a closed container, so you must send the data yourself. Keep the shared skill to standard fields, and pin its version in production.

### তিন জায়গা কেন · Why three places

HaatBot-এর notes এখন তিনজনের তিনভাবে দরকার:

- **Rahim** release-এর দিন terminal-এ বসে `/release 1.8` চালান। এটা **Claude Code।**
- **CI** প্রতি রাতে নিজে থেকে একটা খসড়া বানাবে, কেউ সামনে থাকবে না। এটা **Agent SDK।**
- **Haat-এর admin panel**-এ একটা "Write notes" button। Server-এ repo নেই, আছে শুধু commit-এর তালিকা। এটা **API।**

নিয়ম কিন্তু একটাই: কারা পড়বে, কী বাদ যাবে, কোন শিরোনাম। তাই skill-ও একটাই।

*In English: a developer at the terminal, a nightly CI job and a button in the admin panel all need the same release notes, so they should all use the same skill.*

### এক বাবুর্চি, তিন রান্নাঘর · One recipe, three kitchens

রেসিপি একটাই, কাচ্চি বিরিয়ানি। রান্নাঘর তিনটা:

- **নিজের বাড়ি (Claude Code):** সব হাতের কাছে। কিছু নিয়ে সন্দেহ হলে পাশের ঘরে জিজ্ঞেস করা যায়।
- **ভাড়া করা অনুষ্ঠানের বাড়ি (Agent SDK):** রান্নাঘর তাদের, তাই **আগেই বলে দিতে হয়** কোন আলমারি খোলা যাবে। মাঝরাতে জিজ্ঞেস করার কেউ নেই।
- **Community center-এর তালা দেওয়া রান্নাঘর (API):** চুলা আছে, বাজার নেই, বাইরে যাওয়াও যায় না। **চাল, মাংস, মসলা সব সাথে আনতে হয়।**

তুলনাটা থামে এখানে: বাবুর্চি রেসিপি মাথায় নিয়ে তিন জায়গাতেই যান। **Skill নিজে নিজে যায় না।** এক জায়গায় বদলালে অন্য জায়গায় আপনাকেই পৌঁছে দিতে হবে।

<figure class="diagram">
<svg viewBox="0 0 560 250" role="img" aria-label="One skill folder is used in three places: Claude Code reads it from the repo and asks you; the Agent SDK reads it from the repo and follows your rules; the API gets an uploaded copy and sees only what you send">
<defs><marker id="cdf09-arrow5" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node down" x="10" y="98" width="130" height="50" rx="8"/><text x="75" y="123">skill folder</text>
<path class="arrow" d="M142 112 L198 42" marker-end="url(#cdf09-arrow5)"/>
<path class="arrow" d="M142 123 L198 123" marker-end="url(#cdf09-arrow5)"/>
<path class="arrow" d="M142 134 L198 204" marker-end="url(#cdf09-arrow5)"/>
<rect class="node" x="200" y="14" width="140" height="50" rx="8"/><text x="270" y="39">Claude Code</text>
<text class="note" x="450" y="39">your repo, asks you</text>
<rect class="node" x="200" y="98" width="140" height="50" rx="8"/><text x="270" y="123">Agent SDK</text>
<text class="note" x="450" y="123">your repo, your rules</text>
<rect class="node up" x="200" y="182" width="140" height="50" rx="8"/><text x="270" y="207">API</text>
<text class="note" x="450" y="207">only what you send</text>
</svg>
<figcaption>The recipe is the same. What the kitchen gives you is not. রেসিপি একই, কিন্তু কোন রান্নাঘরে কী পাবেন তা আলাদা।</figcaption>
</figure>

*In English: at home everything is at hand and you can ask, in a rented kitchen you agree the rules first, and in a locked kitchen you bring every ingredient; the recipe is the same, but it does not travel by itself.*

### Agent SDK-তে · In the Agent SDK

Agent SDK হলো Claude Code-এর engine, আপনার program-এর ভেতরে। তাই সে **disk থেকেই skill পড়ে,** আলাদা করে register করার কিছু নেই।

```python
# release_notes.py
import asyncio
import subprocess
import sys

from claude_agent_sdk import ClaudeAgentOptions, ResultMessage, query

REPO = "haat-support"
CHECK = ".claude/skills/writing-release-notes/scripts/check_notes.py"

options = ClaudeAgentOptions(
    cwd=REPO,
    setting_sources=["project"],
    skills=["writing-release-notes"],
    allowed_tools=["Bash(git log *)", "Bash(python *check_notes.py *)"],
    permission_mode="acceptEdits",
    model="claude-haiku-5-5",
    max_turns=20,
)


async def main():
    prompt = "Write the release notes for HaatBot 1.8."
    async for message in query(prompt=prompt, options=options):
        if isinstance(message, ResultMessage):
            print(message.subtype, message.num_turns)


asyncio.run(main())
check = subprocess.run([sys.executable, CHECK, "releases/1.8.md"], cwd=REPO)
sys.exit(check.returncode)
```

- **`cwd` আর `setting_sources`:** এ দুটো মিলে ঠিক করে skill **কোথায় খোঁজা হবে।** `"project"` মানে `cwd`-এর `.claude/`। আমরা খালি list `[]` দিয়ে দেখেছি: Haat-এর একটা skill-ও আসেনি, শুধু Claude Code-এর নিজের সাথে আসাগুলো ছিল।
- **`skills`:** Claude কোনগুলো চালাতে পারবে। `"all"` মানে সব, `[]` মানে একটাও না।
- **`allowed_tools`:** সামনে কেউ নেই, তাই যা লাগবে **আগেই অনুমতি দিন।** এটাও Chapter 2-এর মতো আগাম অনুমতি, সীমা না।
- **শেষের দুই লাইন সবচেয়ে জরুরি:** checker **আমাদের নিজের code** আরেকবার চালায়।

কেন আরেকবার? একই অনুমতি দিয়ে দুবার চালিয়ে দেখেছি Claude কী করে। একবার সে নিজেই checker চালিয়ে `OK` পেয়েছে। **আরেকবার চালাতে পারেনি,** নিয়মগুলো চোখে মিলিয়ে নিয়েছে, আর সেটা সৎভাবে জানিয়েছে। মানুষ সামনে থাকলে সেই লাইনটা পড়ত। CI পড়ে না, CI দেখে **exit code।** শেষের check সহ উপরের script-টা দুবার চালিয়েছি, দুবারই `OK` আর exit code `0`।

`Bash(python *check_notes.py *)`-এ মাঝের `*` একটু ঢিলে, কারণ Claude path-টা একেকবার একেকভাবে লেখে। তাই এমন job চালান **আলাদা clone বা container-এ,** যেখানে secret নেই।

`prompt="/release 1.8"` দিলেও চলে, আমরা চালিয়েছি। তবে ওই skill মাঝপথে থেমে মানুষের অনুমতি চায়, তাই রাতের job-এ notes-এর skill-টাই মানায়।

*In English: the SDK finds skills on disk through `cwd` and `setting_sources`, `skills` picks which ones Claude may use, and since nobody is there to answer prompts, you pre-approve tools and let your own code run the checker again for a real exit code.*

### API-তে · Through the API

API-র কাছে আপনার disk নেই। তাই কাজ দুটো: skill **upload** করা, আর তথ্য **prompt-এ পাঠানো।**

```python
# release_notes_api.py
import subprocess

import anthropic
from anthropic.lib import files_from_dir

client = anthropic.Anthropic()

skill = client.skills.create(
    files=files_from_dir("haat-support/.claude/skills/writing-release-notes")
)

commits = subprocess.run(
    ["git", "-C", "haat-support", "log", "--no-merges", "--format=- %s%n%b", "v1.7..HEAD"],
    capture_output=True, text=True, encoding="utf-8", check=True,
).stdout

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=4096,
    container={
        "skills": [
            {"type": "custom", "skill_id": skill.id, "version": skill.latest_version_id}
        ]
    },
    tools=[{"type": "code_execution_20250825", "name": "code_execution"}],
    messages=[{
        "role": "user",
        "content": f"Write the HaatBot 1.8 release notes. Reply with the notes only.\n\n<commits>\n{commits}</commits>",
    }],
)

print("".join(block.text for block in response.content if block.type == "text"))
```

- **Code execution tool লাগবেই।** Skill চলে সেই tool-এর container-এর ভেতরে, folder-টা বসে `/skills/writing-release-notes/`-এ।
- **Container বন্ধ ঘর:** network নেই, নতুন package install করা যায় না, আপনার repo-ও নেই। তাই **`git log` চালাই আমরা, আর commit-গুলো prompt-এ দিই।** Skill-এর প্রথম ধাপটা তখন আর লাগে না।
- **Upload একবারই।** উপরের code শুরু থেকে শেষ দেখানোর জন্য। আসলে `skill.id` আর version **config-এ রেখে দেবেন,** প্রতি request-এ upload করবেন না।
- এক request-এ সর্বোচ্চ **২০টা** skill। কাজ লম্বা হলে `stop_reason` আসতে পারে `pause_turn`, তখন উত্তরটা ফেরত পাঠিয়ে Claude-কে চালিয়ে যেতে দিন।

সৎ থাকি: এই code **আসল API-তে চালাইনি,** আমাদের হাতে key ছিল না। চালিয়েছি নিজেদের computer-এর একটা নকল server-এ। তাতে দেখেছি upload-এ তিনটা file-ই যায়, আর request-এর গঠন docs-এর সাথে মেলে। Claude কেমন লেখে, সেটা আপনার key দিয়ে দেখে নিন।

*In English: upload the folder once, reference it by id and version together with the code execution tool, and send the commits in the prompt, because the container has no network and no repo; we checked this request against a local fake server, not the live API.*

### কী বদলায় · What changes in each place

| | Claude Code | Agent SDK | API |
|---|---|---|---|
| **Skill আসে** | `.claude/skills/`, plugin | একই, disk থেকে | Upload, `skill_id` |
| **Repo দেখে** | হ্যাঁ | হ্যাঁ, `cwd` | **না** |
| **অনুমতি দেয়** | আপনি, তখনই | আপনার code, আগেই | Container-ই সীমা |
| **`/release 1.8`** | চলে | চলে | **না** |
| **কে পায়** | Repo বা plugin যার আছে | আপনার program | **পুরো workspace** |
| **নতুন version** | `git pull` বা plugin update | `git pull` | নতুন করে upload |

শেষ দুই সারি দুটো কাজের কথা বলে:

- **Workspace-এর যে কোনো API key** দিয়ে আপনার custom skill পড়া, চালানো, এমনকি মোছা যায়। তাই skill-এ **কোনো secret লিখবেন না।** আলাদা customer-এর জন্য আলাদা workspace।
- **`"version": "latest"` লেখা যায়, কিন্তু production-এ না।** কেউ নতুন version upload করলে কোনো deploy ছাড়াই আপনার bot-এর আচরণ বদলে যাবে। **নির্দিষ্ট version লিখুন,** test করে তারপর বদলান।

*In English: only the first two can see the repo and run slash commands, API skills are visible to the whole workspace, and each place gets a new version in its own way, so pin the API version in production.*

### যা সাথে যায় না · What does not travel

একটা skill তিন জায়গায় চালাতে চাইলে **মূল skill-টা সাদামাটা রাখুন:**

- **সব জায়গায় চলে:** `name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`, আর Markdown body, সাথের file, script।
- **শুধু Claude Code আর Agent SDK-তে:** `` !`command` ``, `$version`-এর মতো argument, `${CLAUDE_SKILL_DIR}`, আর `disable-model-invocation`-এর মতো বাড়তি field।

> [!WARNING]
> **Exam trap:** "Skill একবার লিখলেই সব জায়গায় চলে" পুরোটা সত্যি না। আমাদের `release` skill API-তে upload করতে গেলে **ফিরিয়ে দেবে,** কারণ `arguments` আর `disable-model-invocation` সেখানে অচেনা field। আর এক জায়গায় upload বা বদল করলে অন্য জায়গায় **নিজে থেকে পৌঁছায় না।**

এজন্যই Chapter 2-এ notes-এর skill-এ হাত দিইনি। Claude Code-এর বিশেষ জিনিস সব আছে পাতলা `release`-এ, আর আসল নিয়ম আছে `writing-release-notes`-এ, যা **তিন জায়গাতেই একই folder।**

*In English: standard fields, the body and bundled files work everywhere, while arguments, live commands and invocation flags belong to Claude Code and the SDK, so keep the shared skill plain and put the special parts in a thin wrapper.*

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **নিয়ম এক জায়গায়:** support team নতুন শিরোনাম চাইলে একটা file বদলান, তিন জায়গায় আলাদা prompt না।
- **ভুল জায়গা বাছলে সময় নষ্ট:** repo পড়তে হবে এমন কাজ API-তে নিলে অর্ধেক সময় যাবে file পাঠাতে।
- **পরীক্ষা:** Course 3-এ "কোন surface" ধরনের scenario আসে। সূত্র: **কে সামনে আছে, repo লাগবে কি না, তথ্য কোথায়।**

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. API-তে skill চালাতে কোন tool লাগবেই?</summary>

**Code execution tool।** Skill-এর folder তার container-এ বসে, Claude সেখান থেকেই `SKILL.md` পড়ে আর script চালায়।

</details>

<details class="quiz">
<summary>২. Agent SDK-তে আপনার project-এর skill আসছে না। কোন দুটো option আগে দেখবেন?</summary>

**`cwd` আর `setting_sources`।** `cwd` ঠিক repo-তে আছে কি না, আর `setting_sources` দিলে তাতে `"project"` আছে কি না।

</details>

<details class="quiz">
<summary>৩. Production-এ <code>"version": "latest"</code> কেন ঝুঁকির?</summary>

কেউ নতুন version upload করলেই আপনার app-এর আচরণ **বদলে যাবে,** কোনো deploy বা test ছাড়া। নির্দিষ্ট version লিখলে বদলটা আপনি ঠিক করেন।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. Haat wants a "Write notes" button in its admin panel. The panel's server has no copy of the repo and calls the Claude API. A developer uploads the release notes skill, sends "Write the notes for 1.8", and Claude replies that it cannot find any git repository. Explain why, and fix the design.</summary>

**কারণ:** Skill চলে API-র container-এ। সেখানে **repo নেই, network-ও নেই,** তাই `git log` বা `git clone` কোনোটাই সম্ভব না।

**সমাধান:**

1. Server Git host-এর API থেকে v1.7-এর পরের commit-গুলো আনবে, আর সেগুলো **prompt-এ একটা tag-এর ভেতরে** পাঠাবে।
2. Skill upload হবে **একবার।** Server-এর config-এ থাকবে `skill_id` আর নির্দিষ্ট version।
3. উত্তর আসার পর **server নিজে** শিরোনামগুলো যাচাই করবে, তারপর দেখাবে।

**বিকল্প:** repo-র code-ও পড়তে হলে এটা API-র কাজ না। তখন repo-র clone আছে এমন machine-এ **Agent SDK।**

</details>

<details class="quiz">
<summary>Scenario ২. A nightly CI job uses the Agent SDK with the release notes skill. The job is always green. On Sunday the support team finds commit ids and file names in the notes, exactly what check_notes.py should catch. The final message of that run said the checker needed approval and was not run. How do you fix the job?</summary>

**সমস্যা:** Claude সত্যি কথাই লিখেছিল, কিন্তু CI সেই লেখা **পড়ে না।** Program শেষ হয়েছে, তাই job সবুজ।

**সমাধান:**

1. Session শেষে **job নিজে `check_notes.py` চালাবে,** আর তার exit code-ই হবে job-এর ফল।
2. `allowed_tools`-এ checker-এর rule যোগ, যাতে Claude কাজের মাঝেই ভুল ধরে ঠিক করতে পারে।
3. `ResultMessage`-এর `subtype` `success` কি না, সেটাও দেখা।

**মূল কথা:** Claude-এর নিজের যাচাই লেখা **ভালো করে।** আপনার code-এর যাচাই ভুল লেখা **আটকায়।** দুটোই লাগে।

</details>

#### MCQ

**MCQ ১.** Which work fits the API with an uploaded skill better than the Agent SDK?

- **A.** A web server that turns text sent by users into formatted notes, with no repo involved
- **B.** A job that reads a repo, edits files and runs the test suite
- **C.** A developer who wants to approve every command by hand
- **D.** A script that must call Haat's internal order service from inside the skill

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** সব তথ্য request-এর সাথেই আসে, repo লাগে না। B-তে repo আর shell চাই, তাই Agent SDK। C হলো Claude Code-এর কাজ। D সম্ভব না, container-এ network নেই।

</details>

**MCQ ২.** In the Agent SDK, you pass `setting_sources=[]`. What happens to the skills in the project's `.claude/skills/` folder?

- **A.** They load as usual
- **B.** They load, but only when typed as `/name`
- **C.** They are not loaded
- **D.** They are uploaded to the API

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Project-এর setting না পড়লে তার skill-ও পাওয়া যায় না। A হয় option-টা না দিলে, তখন user আর project দুটোই পড়ে। B ভুল, যা load হয়নি তা নামেও চলে না। D ভুল, SDK কখনো নিজে upload করে না।

</details>

**MCQ ৩.** Rahim updates `writing-release-notes` in the repo and pushes it. The admin panel uses the uploaded copy through the API, with a pinned version. What does the panel use now?

- **A.** The new text, because the names match
- **B.** The old version, until someone uploads a new one and changes the pinned version
- **C.** Nothing, the old version is deleted
- **D.** A mix of both versions

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** তিন জায়গার মধ্যে কোনো sync নেই, আর বাঁধা version নিজে বদলায় না। A ভুল, নাম মিললেও copy আলাদা। C ভুল, Git-এ push করলে upload করা copy-তে কিছু হয় না। D ভুল, প্রতিটা version একটা পূর্ণ folder।

</details>

**MCQ ৪.** Which line makes a skill unsuitable for upload to the API as it is?

- **A.** `name: writing-release-notes`
- **B.** `license: MIT`
- **C.** A link to `examples.md` in the body
- **D.** `disable-model-invocation: true`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** এটা Claude Code-এর নিজের field, API অচেনা field পেলে upload ফিরিয়ে দেয়। A বাধ্যতামূলক। B অনুমোদিত field-এর একটা। C ঠিক আছে, সাথের file-ও upload হয়।

</details>

**MCQ ৫.** A company runs one workspace for two different clients. Client A's custom skill contains private pricing rules. What is the risk?

- **A.** None, a skill is private to the API key that uploaded it
- **B.** Any API key in the workspace can use and read the skill, so client B's app could too
- **C.** The skill becomes public on the internet
- **D.** The skill works only for client B

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Custom skill-এর সীমানা হলো workspace। তাই প্রতি client-এর জন্য আলাদা workspace। A ভুল, key ধরে আলাদা করা নেই। C ভুল, workspace-এর বাইরে যায় না। D-র কোনো ভিত্তি নেই।

</details>

**MCQ ৬.** In a nightly SDK job, what is the most reliable proof that the notes follow the rules?

- **A.** Claude's final message says "all checks passed"
- **B.** The session ended without an exception
- **C.** The job runs the checker itself and uses its exit code
- **D.** The prompt says "always run the checker"

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** ফলটা আসে program থেকে, কারো কথার উপর ভরসা নেই। A একটা দাবি, প্রমাণ না। B শুধু বলে session শেষ হয়েছে, লেখা ঠিক কি না বলে না। D নির্দেশ, আর আমাদের এক run-এ সেটা মানা সম্ভবই হয়নি।

</details>

> [!TIP]
> **মনে রাখুন:**
>
> - **Claude Code:** আপনি সামনে। **Agent SDK:** আপনার program, আপনার repo। **API:** শুধু যা পাঠাবেন।
> - SDK-তে skill খোঁজে **`cwd` আর `setting_sources`।** API-তে লাগে **upload আর code execution tool।**
> - API-র container-এ **network নেই, repo নেই।**
> - মূল skill **সাদামাটা,** Claude Code-এর বিশেষ জিনিস পাতলা একটা skill-এ।
> - Production-এ **version বেঁধে রাখুন,** আর checker চালান **নিজের code দিয়ে।**

## এরপর কী · What's next

HaatBot-এর release notes এখন আর কারো মাথায় আটকে নেই। নিয়মটা একটা skill-এ, শুরুটা `/release`-এ, আর পুরো প্যাকেটটা একটা plugin-এ, সাথে phone number-এর hook-ও। একই folder Claude Code, Agent SDK আর API, তিন জায়গাতেই চলে, আর শেষ কথাটা বলে একটা checker। তবে Claude এখনো শুধু repo-র ভেতরটা দেখে। পরের post [Claude Dev Foundations #10: MCP and Enterprise Links](/blog/claude-dev-foundations-10-mcp-enterprise)-এ দরজা খুলব: Haat-এর order আর stock-এর তথ্যের জন্য একটা MCP server বানাব, আর দেখব কোম্পানির system-এ নিরাপদে কীভাবে যুক্ত হতে হয়।

*In English: the release notes job now lives in a skill, starts with a command, travels in a plugin and runs in three places with a checker as the final word; post #10 connects Claude to Haat's order and stock data through an MCP server.*

## References

- [Extend Claude with skills](https://code.claude.com/docs/en/skills), Claude Code Docs
- [Plugins overview](https://code.claude.com/docs/en/plugins/overview), Claude Code Docs
- [Create a Claude Code plugin](https://code.claude.com/docs/en/plugins/create), Claude Code Docs
- [Install and manage plugins](https://code.claude.com/docs/en/plugins/install), Claude Code Docs
- [Host and maintain a marketplace](https://code.claude.com/docs/en/plugins/host-marketplace), Claude Code Docs
- [Plugin manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference), Claude Code Docs
- [Plugin security and trust](https://code.claude.com/docs/en/plugins/security), Claude Code Docs
- [Extend agents with skills](https://code.claude.com/docs/en/agent-sdk/skills), Claude Code Docs
- [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview), Claude Docs
- [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), Claude Docs
- [Using Skills with the API](https://platform.claude.com/docs/en/build-with-claude/skills-guide), Claude Docs
- [Claude Certified Developer - Foundations Prep Course](https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations), Anthropic Academy
