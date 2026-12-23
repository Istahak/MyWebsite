---
title: "Claude Dev Foundations #10: MCP and Enterprise Links"
excerpt: "How to connect Claude to company systems with MCP: build a server with tools, resources and prompts, pick a transport, choose who gets it with config scope, and keep the connection safe with proper sign-in, in Bangla and English, with diagrams, HaatBot code and quick quizzes."
date: "2026-12-22"
category: "Guide"
tags: ["Claude Dev Foundations","Claude","CCDV-F","MCP","Bangla","Tools and MCP","Applications and Integration","Security and Safety"]
published: true
---
This is post #10 of **Claude Dev Foundations**, a series that follows Anthropic's Claude Certified Developer Foundations prep path. It is the last part of Course 3, Claude Code, MCP & Integration. **Write the connection to a company system once, as an MCP server, and every Claude app can use it; then decide how it travels, who gets it, and who is allowed to ask.** The example is a server over Haat's order and stock data.

এটা **Claude Dev Foundations** series-এর দশম post, Course 3 (Claude Code, MCP & Integration)-এর শেষ ধাপ। **কোম্পানির system-এর সাথে সংযোগটা একবার লিখুন, MCP server হিসেবে, তাহলে Claude-এর সব app সেটা ব্যবহার করতে পারবে। তারপর ঠিক করুন সংযোগটা কোন পথে যাবে, কে পাবে, আর কার চাওয়ার অধিকার আছে।** আগের post [Skills, Commands, Plugins](/blog/claude-dev-foundations-09-skills-commands-plugins)-এ Claude-কে কাজের **ধাপ** শিখিয়েছি। এবার তাকে Haat-এর আসল **data** দেব: order আর stock।

<div class="roadmap">
<a href="#1-one-server-three-primitives--এক-server-তিন-জিনিস"><b>01</b>One Server, Three Primitives<small>এক server, তিন জিনিস</small></a>
<a href="#2-transports--কোন-পথে-কথা-হয়"><b>02</b>Transports<small>কোন পথে কথা হয়</small></a>
<a href="#3-config-scope--কে-পাবে-কোথায়"><b>03</b>Config Scope<small>কে পাবে, কোথায়</small></a>
<a href="#4-secure-auth--কার-অধিকার-আছে"><b>04</b>Secure Auth<small>কার অধিকার আছে</small></a>
</div>

<figure class="diagram">
<svg viewBox="0 0 560 190" role="img" aria-label="A Claude app reaches Haat's data through an MCP server; the transport carries the messages, the config scope decides who gets the server, and auth decides who may ask">
<defs><marker id="cdf10-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node down" x="10" y="40" width="130" height="44" rx="8"/><text x="75" y="62">Claude app</text>
<text class="note" x="200" y="26">2 transport</text>
<path class="arrow" d="M142 62 L258 62" marker-end="url(#cdf10-arrow)"/>
<rect class="node" x="260" y="40" width="150" height="44" rx="8"/><text x="335" y="62">1 MCP server</text>
<path class="arrow" d="M412 62 L438 62" marker-end="url(#cdf10-arrow)"/>
<rect class="node down" x="440" y="40" width="110" height="44" rx="8"/><text x="495" y="62">Haat data</text>
<path class="arrow" d="M75 130 L75 86" marker-end="url(#cdf10-arrow)"/>
<rect class="node up" x="10" y="132" width="170" height="44" rx="8"/><text x="95" y="154">3 config scope</text>
<path class="arrow" d="M335 130 L335 86" marker-end="url(#cdf10-arrow)"/>
<rect class="node up" x="255" y="132" width="160" height="44" rx="8"/><text x="335" y="154">4 secure auth</text>
</svg>
<figcaption>The four chapters on one connection. একটা সংযোগের চার প্রশ্ন, চার chapter।</figcaption>
</figure>

> [!NOTE]
> **কীভাবে পড়বেন:** প্রতিটা chapter বাংলায় বোঝানো। প্রতিটা অংশের শেষে এক লাইনের *In English* সারাংশ আছে। Chapter-এর শেষে ছোট quiz আর পরীক্ষার মতো প্রশ্ন আছে, উত্তর দেখতে click করুন।

> [!IMPORTANT]
> **HaatBot জানে order কোথায়। Nusrat আর Rahim-এর Claude জানে না।** [Post #04](/blog/claude-dev-foundations-04-tool-use-loop)-এ `get_order_status` লিখেছিলাম HaatBot-এর code-এর ভেতরে। এখন Nusrat চান তাঁর Claude Desktop-ও order দেখুক, আর Rahim চান Claude Code-এ বসে stock মেলাতে। একই tool তিন জায়গায় তিনবার লিখব? এই post-এ **একবারই লিখব, সবাই সেটাতে লাগবে।**

## 1. One Server, Three Primitives · এক server, তিন জিনিস

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** MCP কোন সমস্যা মেটায়, host, client আর server কে কী করে, tool, resource আর prompt-এর মধ্যে তফাত কী, আর Haat-এর জন্য একটা চলমান server কীভাবে লেখে।
>
> **In short:** MCP is an open standard for connecting AI apps to outside systems. An app (the host) opens one client per server, and a server can offer three things: tools, which the model decides to call; resources, which the app decides to read; and prompts, which the user picks. The model still asks for tools exactly as before. What changes is that the tool now lives in one shared server.

### MCP কী মেটায় · Write it once

**MCP (Model Context Protocol) হলো AI app-কে বাইরের system-এর সাথে জোড়ার একটা খোলা standard।** Claude-এর app-গুলো এটা বোঝে, অন্য অনেক কোম্পানির app-ও বোঝে।

MCP ছাড়া হিসাবটা দেখুন। Haat-এর তিনটা app (HaatBot, Claude Desktop, Claude Code) আর চারটা system (order, stock, payment, delivery):

<div class="versus">
<div><b>MCP ছাড়া · Without MCP</b>প্রতি app-এ প্রতি system আলাদা করে জোড়া: ৩ × ৪ = <strong>১২টা সংযোগ।</strong> Order API বদলালে তিন জায়গায় ঠিক করতে হয়।</div>
<div><b>MCP দিয়ে · With MCP</b>প্রতি app একবার MCP শেখে, প্রতি system একবার server হয়: ৩ + ৪ = <strong>৭টা অংশ।</strong> Order API বদলালে শুধু order server বদলায়।</div>
</div>

একটা কথা শুরুতেই পরিষ্কার করি: **MCP tool use-কে বদলে দেয় না।** Post #04-এর loop আগের মতোই চলে। Claude tool-এর তালিকা দেখে, `tool_use` দিয়ে চায়, ফলাফল পায়। বদলায় শুধু **tool-টা কোথায় থাকে আর কে চালায়।**

| | Post #04-এর tool | MCP tool |
|---|---|---|
| **Definition কোথায়** | আপনার app-এর code-এ | server-এর ভেতরে |
| **কে চালায়** | আপনার app | server, client-এর অনুরোধে |
| **কে ব্যবহার করতে পারে** | শুধু ওই app | MCP বোঝে এমন যেকোনো app |

একটাই app, আর tool-টা অন্য কারো লাগবে না? **তাহলে MCP লাগবে না।** Post #04-এর সাধারণ tool-ই সহজ।

*In English: MCP is an open standard that lets you write a connection once as a server and use it from every app that speaks MCP, so three apps and four systems need seven pieces, not twelve; the tool use loop stays the same, and a tool that only one app needs does not need MCP.*

### ঘরের multiplug · One multiplug for the house

Karim-এর বাসায় দেয়ালে একটাই socket। Phone-এর charger-এর দুই পিন গোল, laptop-এরটা চ্যাপ্টা, আর ইস্ত্রির plug তিন পিনের। আগে প্রতিটার জন্য আলাদা converter খুঁজতে হতো। এখন একটা **multiplug** আছে, যেটায় সব ঢোকে।

- **Multiplug-এর ছিদ্রের মাপ** হলো MCP: সবাই যে নিয়মটা মানে।
- **যা লাগাচ্ছেন,** charger বা ইস্ত্রি, সেটা server: একেকটা একেক কাজ করে।
- **ঘরটা** হলো আপনার app: কোনটা লাগাবেন, সেটা ঘরের মানুষ ঠিক করে।

তুলনা এক জায়গায় থামে: charger শুধু বিদ্যুৎ নেয়, **কিন্তু MCP server Claude-এর কাছে লেখা পাঠায়,** আর সেই লেখা context-এ ঢোকে। খারাপ বা অসাবধান server ভুল কথা, এমনকি উল্টো নির্দেশও পাঠাতে পারে। তাই মাপে মিললেই লাগাবেন না, **আগে দেখুন কার বানানো।** Chapter 4-এ এটা নিয়ে বিস্তারিত।

*In English: MCP is like a multiplug that accepts every plug in the house, with each server as an appliance and your app as the room; unlike an appliance, a server sends text into Claude's context, so fitting the socket is not a reason to trust it.*

### কে কার সাথে কথা বলে · Host, client, server

তিনটা শব্দ পরীক্ষায় বারবার আসে:

- **Host:** যে AI app আপনি চালাচ্ছেন। যেমন Claude Code, Claude Desktop, বা HaatBot নিজে।
- **Client:** host-এর ভেতরের একটা অংশ, যেটা **একটাই server-এর** সাথে সংযোগ রাখে।
- **Server:** যে program tool আর data দেয়। আপনার computer-এ চলতে পারে, দূরের কোথাও-ও পারে।

**দুটো server মানে দুটো client।** Host সেগুলো সামলায়:

<figure class="diagram">
<svg viewBox="0 0 560 220" role="img" aria-label="Claude Code is the host; inside it, client 1 connects to the Haat server and client 2 connects to the GitHub server">
<defs><marker id="cdf10-arrow2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node skip" x="10" y="10" width="250" height="200" rx="8"/><text x="135" y="36">Claude Code (host)</text>
<rect class="node" x="70" y="62" width="130" height="44" rx="8"/><text x="135" y="84">client 1</text>
<rect class="node" x="70" y="142" width="130" height="44" rx="8"/><text x="135" y="164">client 2</text>
<path class="arrow" d="M202 84 L368 84" marker-start="url(#cdf10-arrow2)" marker-end="url(#cdf10-arrow2)"/>
<path class="arrow" d="M202 164 L368 164" marker-start="url(#cdf10-arrow2)" marker-end="url(#cdf10-arrow2)"/>
<rect class="node up" x="370" y="62" width="180" height="44" rx="8"/><text x="460" y="84">Haat server</text>
<rect class="node up" x="370" y="142" width="180" height="44" rx="8"/><text x="460" y="164">GitHub server</text>
</svg>
<figcaption>One client for each server, all inside the host. প্রতি server-এর জন্য একটা client, সবগুলো host-এর ভেতরে।</figcaption>
</figure>

খেয়াল করুন, **Claude model এই ছবিতে কোনো server-এর সাথে সরাসরি কথা বলছে না।** Host server থেকে tool-এর তালিকা আনে, model-কে দেখায়, model যেটা চায় সেটা client দিয়ে চালায়। তাই অনুমতি চাওয়া বা আটকানোর জায়গাটাও **host।**

*In English: the host is the AI app, a client is the part of it that holds one connection, and a server is the program that offers tools and data; there is one client per server, and because every call passes through the host, the host is where permissions are enforced.*

### তিন জিনিস, তিন মালিক · Tools, resources, prompts

একটা server তিন রকম জিনিস দিতে পারে। এদের বলে **primitives।** মনে রাখার সহজ উপায়, প্রশ্ন করুন: **কখন ব্যবহার হবে, সেটা কে ঠিক করে?**

<figure class="diagram">
<svg viewBox="0 0 560 220" role="img" aria-label="The model decides to call a tool such as check_stock; the app decides to read a resource such as haat://policy/returns; the user picks a prompt such as late_order_reply">
<defs><marker id="cdf10-arrow3" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node down" x="10" y="14" width="120" height="44" rx="8"/><text x="70" y="36">model</text>
<path class="arrow" d="M132 36 L188 36" marker-end="url(#cdf10-arrow3)"/>
<rect class="node up" x="190" y="14" width="120" height="44" rx="8"/><text x="250" y="36">tool</text>
<text class="note" x="440" y="36">check_stock</text>
<rect class="node down" x="10" y="88" width="120" height="44" rx="8"/><text x="70" y="110">app</text>
<path class="arrow" d="M132 110 L188 110" marker-end="url(#cdf10-arrow3)"/>
<rect class="node up" x="190" y="88" width="120" height="44" rx="8"/><text x="250" y="110">resource</text>
<text class="note" x="440" y="110">haat://policy/returns</text>
<rect class="node down" x="10" y="162" width="120" height="44" rx="8"/><text x="70" y="184">user</text>
<path class="arrow" d="M132 184 L188 184" marker-end="url(#cdf10-arrow3)"/>
<rect class="node up" x="190" y="162" width="120" height="44" rx="8"/><text x="250" y="184">prompt</text>
<text class="note" x="440" y="184">late_order_reply</text>
</svg>
<figcaption>Ask who decides when it is used. কে ঠিক করে কখন লাগবে, সেটাই আসল তফাত।</figcaption>
</figure>

| Primitive | কী | Haat-এ |
|---|---|---|
| **Tool** | একটা কাজ বা খোঁজ, input সহ। **Model** ঠিক করে কখন ডাকবে | order-এর অবস্থা, stock দেখা |
| **Resource** | পড়ার মতো data, একটা URI দিয়ে চেনা যায়। **App** ঠিক করে কখন আনবে | return policy |
| **Prompt** | তৈরি করা নির্দেশের ছাঁচ। **User** নিজে বেছে নেয় | দেরি হওয়া order-এর উত্তর লেখা |

Claude Code-এ এগুলো দেখা যায় এভাবে:

- **Tool:** Claude নিজে ডাকে। নাম হয় `mcp__haat__check_stock`, মানে `mcp__<server>__<tool>`।
- **Resource:** আপনি `@` লিখে বেছে নেন, যেমন `@haat:haat://policy/returns`।
- **Prompt:** Command হয়ে যায়। `/` লিখলে তালিকায় আসে, `/mcp__haat__late_order_reply HB-1042` লিখলে চলে।

*In English: a server offers tools the model calls, resources the app reads and prompts the user picks; in Claude Code a tool appears as `mcp__haat__check_stock`, a resource as an `@` mention, and a prompt as a slash command.*

### Server লেখা · Haat's first server

Official Python SDK লাগবে:

```bash
pip install "mcp>=2"
```

আগে data। আসলে এটা database থেকে আসবে, এখন একটা ছোট file:

```python
# haatbot/haat_data.py
ORDERS = {
    "HB-1042": {"status": "out_for_delivery", "rider": "Karim", "eta": "আজ সন্ধ্যা ৭টা"},
    "HB-1043": {"status": "delivered", "rider": "Rahim", "eta": None},
}

STOCK = {
    "miniket rice 5kg": {"mirpur": 42, "uttara": 0},
    "soybean oil 2l": {"mirpur": 8, "uttara": 15},
}

RETURN_POLICY = """# Haat return policy
- Damaged, wrong or missing items: report within 24 hours of delivery.
- Refunds reach bKash or Nagad in 3 to 5 working days.
- Haat does not take back items the customer no longer wants.
"""
```

এবার server:

```python
# haatbot/haat_server.py
from mcp.server import MCPServer
from mcp.server.mcpserver.exceptions import ToolError
from mcp.types import ToolAnnotations

from haat_data import ORDERS, RETURN_POLICY, STOCK

mcp = MCPServer(
    "haat",
    instructions=(
        "Live order and stock data for Haat, an online grocery shop in Dhaka. "
        "Use it for questions about a Haat order or whether an item is in stock."
    ),
)
READ_ONLY = ToolAnnotations(read_only_hint=True)


@mcp.tool(annotations=READ_ONLY)
def get_order_status(order_id: str) -> dict[str, str | None]:
    """Look up the status, rider and expected delivery time of one Haat order.

    Args:
        order_id: The Haat order number, for example HB-1042.
    """
    order = ORDERS.get(order_id.strip().upper())
    if order is None:
        raise ToolError(f"No Haat order {order_id}. Order numbers look like HB-1042.")
    return order


@mcp.tool(annotations=READ_ONLY)
def check_stock(item: str) -> dict[str, int]:
    """Show how many units of one item each Haat warehouse has right now.

    Args:
        item: The item name with its size, for example "miniket rice 5kg".
    """
    stock = STOCK.get(item.strip().lower())
    if stock is None:
        raise ToolError(f"No item called {item}. Known items: {', '.join(STOCK)}.")
    return stock


@mcp.resource("haat://policy/returns", mime_type="text/markdown")
def return_policy() -> str:
    """Haat's return and refund rules."""
    return RETURN_POLICY


@mcp.prompt()
def late_order_reply(order_id: str) -> str:
    """Draft a reply to a customer whose order is late."""
    return (
        f"Check the status of Haat order {order_id}. Then write a reply in Bangla, "
        "at most three sentences: say sorry once, say where the order is, "
        "and give the expected time. Do not promise a refund."
    )


if __name__ == "__main__":
    mcp.run(transport="stdio")
```

টুকরো করে দেখি:

- **`MCPServer("haat", instructions=...)`:** server-এর নাম, আর কখন কাজে লাগবে তার ছোট বর্ণনা। Claude Code শুরুতে শুধু tool-এর নাম আর এই instructions দেখে, পুরো definition আনে লাগলে। তাই **এখানে লিখুন কোন ধরনের প্রশ্নে এই server খুঁজবে।**
- **`@mcp.tool()`:** Post #04-এ JSON schema হাতে লিখেছিলাম। এখানে **type hint থেকে schema আর docstring থেকে description** নিজে তৈরি হয়। তাই docstring-টা সাজানোর জিনিস না, Claude এটাই পড়ে।
- **`ToolError`:** যে ভুল আপনি আগে থেকে জানেন, তার জন্য। আপনার লেখা বার্তা Claude-এর কাছে যায়, সে নম্বরটা আবার জিজ্ঞেস করতে পারে। **অন্য কোনো exception হলে Claude শুধু জানে tool-টা ব্যর্থ,** কারণ জানে না।
- **`read_only_hint=True`:** জানায় tool-টা কিছু বদলায় না। নামেই আছে, এটা **ইঙ্গিত, নিশ্চয়তা না।** অচেনা server এমন কিছু লিখে রাখলেই সেটা সত্যি হয়ে যায় না।
- **`mcp.run(transport="stdio")`:** server চালু হয়, আর standard input আর output দিয়ে কথা বলে। Transport নিয়ে Chapter 2।

> [!NOTE]
> **পুরোনো tutorial-এ `FastMCP` দেখবেন।** SDK-র version 2-এ তার নাম **`MCPServer`।** `from mcp.server.fastmcp import FastMCP` এখন error দেয়, আর error-এর লেখাতেই নতুন নামটা বলে দেয়।

*In English: with the Python SDK version 2, `MCPServer` plus three decorators makes a server; type hints become the schema, the docstring becomes the description Claude reads, `ToolError` sends Claude a message it can act on, and `read_only_hint` is only a hint.*

### Claude ছাড়া, তারপর Claude দিয়ে · Test it alone first

Claude-এর সাথে জোড়ার আগে server-টা একা চালিয়ে দেখুন। তাহলে সমস্যা হলে বোঝা যায় দোষ server-এর, না prompt-এর। নিচের script নিজেই একটা client:

```python
# haatbot/try_server.py
import asyncio
import sys
from pathlib import Path

from mcp import Client, StdioServerParameters

SERVER = StdioServerParameters(
    command=sys.executable,
    args=[str(Path(__file__).with_name("haat_server.py"))],
)


async def main():
    async with Client(SERVER) as client:
        print("protocol:", client.protocol_version)

        tools = (await client.list_tools()).tools
        resources = (await client.list_resources()).resources
        prompts = (await client.list_prompts()).prompts
        print("tools:", [t.name for t in tools])
        print("resources:", [str(r.uri) for r in resources])
        print("prompts:", [p.name for p in prompts])

        good = await client.call_tool("get_order_status", {"order_id": "HB-1042"})
        print(good.is_error, good.structured_content)

        bad = await client.call_tool("get_order_status", {"order_id": "HB-1402"})
        print(bad.is_error, bad.content[0].text)

        policy = await client.read_resource("haat://policy/returns")
        print(policy.contents[0].text.splitlines()[0])

        prompt = await client.get_prompt("late_order_reply", {"order_id": "HB-1042"})
        print(prompt.messages[0].role, "|", prompt.messages[0].content.text[:44])


asyncio.run(main())
```

`python haatbot/try_server.py` চালালে:

```text
protocol: 2026-07-28
tools: ['get_order_status', 'check_stock']
resources: ['haat://policy/returns']
prompts: ['late_order_reply']
False {'status': 'out_for_delivery', 'rider': 'Karim', 'eta': 'আজ সন্ধ্যা ৭টা'}
True Error executing tool get_order_status: No Haat order HB-1402. Order numbers look like HB-1042.
# Haat return policy
user | Check the status of Haat order HB-1042. Then
```

সাথে server-এর একটা `INFO` log-ও দেখবেন, ভুল নম্বরটার জন্য। **কোনো API key লাগেনি, একটা token-ও খরচ হয়নি,** কারণ এখানে কোনো model নেই। MCP নিজে শুধু সংযোগ।

এবার Claude Code-এ জুড়ি, repo-র গোড়া থেকে:

```bash
claude mcp add --transport stdio --scope project haat -- python haatbot/haat_server.py
```

`--`-এর পরের অংশটা server চালানোর command। `--scope project` কী করে, সেটা Chapter 3-এ। এবার Banglish-এ জিজ্ঞেস করি:

```text
Bhai HB-1042 order ta kothay? Ar miniket rice 5kg ki Uttara te ache?
```

Claude দুটো tool-ই ডেকেছে, নিজে থেকে:

```text
mcp__haat__get_order_status {'order_id': 'HB-1042'}
mcp__haat__check_stock {'item': 'miniket rice 5kg'}
```

আর জানিয়েছে: order পথে, rider Karim, আজ সন্ধ্যা ৭টা। আর Uttara-য় চালটা নেই, **Mirpur-এ ৪২টা আছে।** এই run-এ দুটো tool-এর অনুমতি আগে থেকে দেওয়া ছিল। না দিয়ে চালালে Claude **থেমে গিয়ে অনুমতি চেয়েছে,** data দেখেনি।

*In English: test the server with a small client first, which needs no API key and no model, then add it with `claude mcp add`; in our run Claude called both tools by itself and answered correctly, and without permission it stopped and asked.*

### Resource না tool · What our test showed

Return policy আমরা resource হিসেবে রেখেছি। পড়ার data, তাই ঠিকই তো? কিন্তু একটা প্রশ্ন করে দেখি:

```text
Haat-e delivery-r koto somoyer moddhe noshto product er kotha janate hoy?
```

উত্তর policy-তেই আছে: ২৪ ঘণ্টা। একই লেখা দুভাবে দিয়ে, প্রতিটা ৫ বার চালিয়েছি (Claude Code, Claude Haiku 5.5):

| Policy কী হিসেবে আছে | ৫ বারে কতবার Claude সেটা পড়েছে |
|---|---|
| Resource, `haat://policy/returns` | **০** |
| Tool, `get_return_policy` | **৫** |

Resource পড়ার উপায় Claude Code তাকে দিয়েছিল, অনুমতিও ছিল। তবু সে একবারও খোলেনি, বলেছে policy তার জানা নেই বা web-এ খুঁজতে গেছে। **কারণ resource তার চোখের সামনে থাকে না।** ওটা আনার দায়িত্ব app বা user-এর। ছোট পরীক্ষা, একটাই model, তবে primitive-এর নকশাটাই এরকম।

তাহলে বাছাইয়ের নিয়ম:

1. **Claude-এর নিজে থেকে লাগতে পারে?** Tool।
2. **User বা app জেনেশুনে জুড়ে দেবে?** Resource। যেমন Nusrat একটা অভিযোগের সাথে policy-টা `@` দিয়ে জুড়ে দিলেন।
3. **একই কাজ বারবার একইভাবে শুরু করতে হয়?** Prompt।

HaatBot-কে policy নিজে জানতে হবে, তাই **শেষ version-এ আমরা এটাকে tool-ও করব।** একই data দুভাবে দেওয়ায় কোনো বাধা নেই।

*In English: we exposed the same return policy as a resource and as a tool; Claude read the resource 0 times out of 5 and called the tool 5 out of 5, so use a tool for what the model must find by itself, a resource for what the app or user attaches on purpose, and a prompt for a job people start by hand.*

> [!WARNING]
> **Exam trap:** "Data পড়ার জন্য resource, কাজ করার জন্য tool", এটুকু মুখস্থ করে থেমে যাওয়া। আসল প্রশ্ন **কে ঠিক করে কখন লাগবে।** শুধু পড়ে এমন জিনিসও tool হতে পারে, `check_stock` তার উদাহরণ। আরেকটা ফাঁদ: ভাবা যে model নিজে MCP server-এ যায়। **যায় host-এর client,** model শুধু চায়।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **একবার লেখা, সব জায়গায় ব্যবহার:** Order API বদলালে একটা server ঠিক করবেন, তিনটা app না।
- **সঠিক primitive না বাছলে চুপচাপ ব্যর্থ হয়:** Policy resource হয়ে বসে থাকে, Claude বলে "জানি না", আর কোনো error আসে না।
- **পরীক্ষা:** Host, client আর server-এর ভাগ, আর কোন primitive কার হাতে, এ দুটো MCP অংশের গোড়ার প্রশ্ন।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Tool, resource আর prompt, কোনটা কখন ব্যবহার হবে সেটা কে ঠিক করে?</summary>

Tool: **model।** Resource: **app।** Prompt: **user।**

</details>

<details class="quiz">
<summary>২. Rahim-এর Claude Code-এ তিনটা MCP server জোড়া। কয়টা client চলছে?</summary>

**তিনটা।** প্রতিটা client একটাই server-এর সাথে সংযোগ রাখে। Host একটাই, Claude Code।

</details>

<details class="quiz">
<summary>৩. <code>try_server.py</code> চালাতে API key লাগল না কেন?</summary>

কারণ এতে **কোনো model নেই।** Script-টা নিজেই client হয়ে server-এর সাথে কথা বলে। MCP হলো app আর server-এর মধ্যের সংযোগ, Claude-কে লাগে শুধু যখন কাউকে **ঠিক করতে** হয় কোন tool ডাকবে।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. Haat has a support chatbot, an internal dashboard assistant and a team that uses Claude Code. Each one has its own copy of the order lookup code. Last week the order API renamed a field, and two of the three gave wrong answers for a day. A teammate suggests MCP. What changes, what stays the same, and when would you tell them not to bother?</summary>

**সমস্যা:** একই সংযোগ তিন জায়গায় লেখা, তাই একটা বদল তিনবার করতে হয়। দুটো বাদ পড়ে গেছে।

**কী বদলায়:** Order lookup চলে যাবে **একটা MCP server-এ।** তিনটা app client হিসেবে সেটাতে জুড়বে। API বদলালে শুধু server ঠিক করলেই হয়।

**কী একই থাকে:** Tool use loop। Claude আগের মতোই description পড়ে tool চায়, ফলাফল পায়। তাই **খারাপ description MCP-তে গিয়েও খারাপই থাকে।**

**কখন লাগবে না:** একটাই app আর অন্য কারো দরকার নেই, তাহলে সাধারণ tool-ই কম ঝামেলার। আলাদা server মানে আলাদা জিনিস চালানো আর পাহারা দেওয়া।

</details>

<details class="quiz">
<summary>Scenario ২. A team's MCP server exposes the refund policy as a resource. The assistant keeps telling customers "I don't have that information", although the server is connected and its tools work. There are no errors in the log. What is going on, and what would you change?</summary>

**কী হচ্ছে:** Resource **app-এর হাতে।** Server জানায় জিনিসটা আছে, কিন্তু app যদি না আনে, model সেটা দেখে না। কিছু ভাঙেনি, তাই log-এও error নেই।

**দুটো সমাধান:**

1. **Tool বানান,** যেমন `get_return_policy`, আর description-এ লিখুন কখন লাগবে। প্রশ্ন নানা রকম হলে এটাই ভালো, শুধু দরকারের সময় token খরচ হয়।
2. **App-এর code-এ resource-টা পড়ে** শুরুতেই context-এ দিন। Policy ছোট আর প্রায় সব কথোপকথনে লাগলে এটা সহজ।

**যাচাই:** একই প্রশ্ন কয়েকবার চালিয়ে দেখুন policy সত্যিই পড়া হয়েছে কি না। উত্তর ঠিক শোনালেই যথেষ্ট না, **আন্দাজেও ঠিক হতে পারে।**

</details>

#### MCQ

**MCQ ১.** An assistant answers questions about live stock levels. The model should look up stock whenever a customer's question needs it. How should the MCP server expose this?

- **A.** As a prompt, so the user can start it
- **B.** As a resource, because it only reads data
- **C.** As a tool, because the model decides when it is needed
- **D.** In the server's name

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** কখন লাগবে সেটা model ঠিক করছে, তাই tool। A-তে customer-কে নিজে বেছে নিতে হতো। B-র ফাঁদ হলো "শুধু পড়ে" কথাটা, কিন্তু resource আনে app, model না। D-তে data রাখা যায় না।

</details>

**MCQ ২.** Claude Desktop is connected to four MCP servers. Which description is correct?

- **A.** One host with four clients, one per server
- **B.** Four hosts and one client
- **C.** One client shared by four servers
- **D.** The model holds four direct connections

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** Host হলো app, আর সে প্রতি server-এর জন্য একটা client রাখে। B-তে host আর client উল্টে গেছে। C ভুল, একটা client একটাই server-এর সাথে থাকে। D ভুল, model কোনো সংযোগ রাখে না, host রাখে।

</details>

**MCQ ৩.** A team moves a working tool from its app into an MCP server. What changes for the model?

- **A.** It must be told the server's address in the system prompt
- **B.** It runs the tool itself instead of asking for it
- **C.** It no longer needs a description of the tool
- **D.** Nothing important: it still sees a definition and asks for a call

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** Tool use loop একই, শুধু tool-টা অন্য জায়গায় চলে। A ভুল, ঠিকানা host-এর config-এ থাকে। B ভুল, model কখনোই নিজে tool চালায় না। C ভুল, description ছাড়া কখন ডাকবে সেটা বোঝার উপায় নেই।

</details>

**MCQ ৪.** In the Haat server, a customer gives an order number that does not exist. What is the best way for the tool to respond?

- **A.** Return an empty dictionary
- **B.** Raise `ToolError` with a message that shows what a valid number looks like
- **C.** Let the `KeyError` escape
- **D.** Stop the server

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** বার্তাটা Claude-এর কাছে যায়, সে customer-কে ঠিক প্রশ্নটা করতে পারে। A-তে Claude ভাবতে পারে order আছে কিন্তু তথ্য নেই। C হলে Claude শুধু জানে tool ব্যর্থ, কারণটা জানে না। D-তে একটা ভুল নম্বরে সবার কাজ থেমে যায়।

</details>

**MCQ ৫.** Every Sunday the support lead starts the same task: summarize the week's late orders in a fixed format. Which primitive fits best?

- **A.** A prompt with the week as an argument
- **B.** A resource template
- **C.** A tool named `do_sunday_report`
- **D.** A longer `instructions` text on the server

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** কাজটা **একজন মানুষ জেনেশুনে শুরু করেন,** আর ধরনটা প্রতিবার এক। B data দেয়, কাজ শুরু করে না। C-তে model অন্য সময়েও ডেকে ফেলতে পারে। D প্রতি session-এ context-এ থাকে, অথচ লাগে সপ্তাহে একবার।

</details>

**MCQ ৬.** You add a third-party MCP server you found online. Its `delete_records` tool is marked with `read_only_hint` set to true. What should your app do?

- **A.** Skip the approval step, because the hint says it is safe
- **B.** Rename the tool to `read_records`
- **C.** Not rely on the hint, because annotations from an untrusted server prove nothing
- **D.** Trust it, because MCP checks every hint

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Hint-টা server নিজে নিজের সম্পর্কে লিখেছে। Specification-ও বলে, বিশ্বস্ত server থেকে না এলে annotation-কে অবিশ্বস্ত ধরতে হবে। A আর D ঠিক সেই ভুলটাই করে, আর MCP এসব যাচাই করে না। B নাম বদলায়, কাজ বদলায় না।

</details>

> [!TIP]
> **মনে রাখুন:**
> - MCP মানে সংযোগ **একবার লেখা,** সব app-এ ব্যবহার। Tool use loop একই থাকে।
> - **Host** হলো app, তার ভেতরে **প্রতি server-এর জন্য একটা client।**
> - Tool ঠিক করে **model,** resource **app,** prompt **user।**
> - Claude-এর নিজে থেকে লাগবে এমন তথ্য **tool** করুন। আমাদের পরীক্ষায় resource পড়া হয়েছে ০/৫, tool ৫/৫।
> - Server আগে **একা চালিয়ে** দেখুন, তারপর Claude-এর সাথে জুড়ুন।


## 2. Transports · কোন পথে কথা হয়

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** stdio আর Streamable HTTP কীভাবে কাজ করে, stdio server-এ `print()` কেন বিপদ, Haat-এর server-কে দুই লাইনে কীভাবে HTTP-তে নেওয়া যায়, আর কোনটা কখন বাছবেন।
>
> **In short:** The transport is only the road the messages take. With stdio, the host starts the server as a child process on the same computer and talks through standard input and output. With Streamable HTTP, the server runs on its own at one address and many clients send it POST requests. The tools stay the same. What changes is who can reach the server, who keeps it running, and whether it can check who is asking.

### বারান্দার ঝুড়ি আর দোকানের phone · A basket and a phone number

Nusrat-এর মা চারতলায় থাকেন। নিচের দোকান থেকে কিছু লাগলে বারান্দা দিয়ে **দড়ি বাঁধা ঝুড়ি** নামান। টাকা নিচে যায়, পেঁয়াজ উপরে আসে। দোকানদার জিজ্ঞেস করে না "কে?", কারণ দড়িটা একটাই বারান্দায় যায়।

একই দোকানের একটা **phone number**-ও আছে। পুরো পাড়া সেখানে call করে। এবার দোকানদারকে জিজ্ঞেস করতেই হয়: **"কে বলছেন?"**

- **ঝুড়ি হলো stdio:** একজনের জন্য একটা, ছোট পথ, পরিচয় লাগে না।
- **Phone number হলো Streamable HTTP:** একটা ঠিকানা, অনেক মানুষ, তাই পরিচয় দেখতে হয়।

তুলনা যেখানে থামে: ঝুড়ি তুলে নিলেও দোকান খোলা থাকে। **stdio-তে host বন্ধ হলে server-ও বন্ধ হয়,** কারণ host-ই তাকে চালু করেছিল।

*In English: stdio is a basket on a rope from one balcony, private and needing no introduction; Streamable HTTP is the shop's phone number, open to the whole neighbourhood, so the shop must ask who is calling; unlike the shop, a stdio server ends when its host does.*

### দুটো পথ · The two transports

<figure class="diagram">
<svg viewBox="0 0 560 270" role="img" aria-label="With stdio, Claude Code starts the server as a child process on the same computer and talks over standard input and output; with HTTP, HaatBot and Claude Code both send POST requests to one shared server">
<defs><marker id="cdf10-arrow4" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node skip" x="10" y="10" width="540" height="100" rx="8"/><text x="280" y="30">your computer</text>
<rect class="node down" x="30" y="50" width="140" height="44" rx="8"/><text x="100" y="72">Claude Code</text>
<text class="note" x="260" y="58">stdin / stdout</text>
<path class="arrow" d="M172 76 L348 76" marker-start="url(#cdf10-arrow4)" marker-end="url(#cdf10-arrow4)"/>
<rect class="node up" x="350" y="50" width="180" height="44" rx="8"/><text x="440" y="72">child process</text>
<rect class="node down" x="30" y="140" width="140" height="44" rx="8"/><text x="100" y="162">HaatBot</text>
<rect class="node down" x="30" y="210" width="140" height="44" rx="8"/><text x="100" y="232">Claude Code</text>
<text class="note" x="260" y="148">HTTP POST</text>
<path class="arrow" d="M172 162 L348 190" marker-end="url(#cdf10-arrow4)"/>
<path class="arrow" d="M172 232 L348 206" marker-end="url(#cdf10-arrow4)"/>
<rect class="node up" x="350" y="176" width="180" height="44" rx="8"/><text x="440" y="198">one HTTP server</text>
</svg>
<figcaption>stdio: one app starts its own copy. HTTP: many apps share one. উপরে নিজের একটা copy, নিচে সবার জন্য একটাই।</figcaption>
</figure>

**stdio।** Host আপনার দেওয়া command-টা চালায়, আর server তার **child process** হয়ে চলে। Client server-এর standard input-এ লেখে, server standard output-এ উত্তর দেয়, প্রতি লাইনে একটা JSON message। Port নেই, ঠিকানা নেই। তিনজন developer মানে তিনটা আলাদা process।

**Streamable HTTP।** Server নিজেই চলে, একটা ঠিকানায়, যেমন `https://mcp.haat.example/mcp`। Client প্রতিটা message আলাদা **HTTP POST** করে পাঠায়। উত্তর আসে একটা JSON হয়ে, অথবা লম্বা কাজে ধাপে ধাপে stream হয়ে। একই server অনেক client-কে সামলায়।

> [!NOTE]
> **SSE transport পুরোনো।** আগের HTTP+SSE-র জায়গা নিয়েছে Streamable HTTP। পুরোনো কিছু service এখনো SSE দেয়, তবে নতুন server-এ **HTTP নিন।** নাম দুটো গোলাবেন না: Streamable HTTP নিজেও stream করতে SSE format ব্যবহার করতে পারে।

*In English: in stdio the host launches the server as a child process and exchanges one JSON message per line; in Streamable HTTP an independent server at one address answers POST requests from many clients; the older HTTP+SSE transport is deprecated.*

### stdout-এ শুধু message · Never print to stdout

stdio-তে **stdout হলো message-এর তার।** Specification-এর নিয়ম: server সেখানে MCP message ছাড়া কিছু লিখবে না। কিন্তু Python-এ `print()` ঠিক ওখানেই লেখে।

Server চালুর আগে একটা লাইন বসিয়ে দেখি কী হয়:

```python
print("Loading... ", end="", flush=True)
```

Client যা পেল:

```text
Loading... {"jsonrpc":"2.0","id":1,"result":{}}
```

**এই লাইনটা আর JSON না।** উত্তরটা এসেছে, কিন্তু পড়া যায় না।

এবার যা আশা করিনি। Python SDK (আমরা চালিয়েছি 2.4.0) server চলার সময় `print()`-কে stderr-এ ঘুরিয়ে দেয়, তাই tool-এর ভেতরের print তারে পড়ে না। ফাঁক থাকে **`mcp.run()`-এর আগের লেখায়।** আর আমাদের পরীক্ষায় Python client আর Claude Code দুটোই খারাপ লাইনটা পেরিয়ে ঠিক উত্তর দিয়েছে।

তাহলে কি `print()` চলবে? **না।** অন্য ভাষার SDK, পুরোনো version বা অন্য client একই রকম ক্ষমা করবে, এমন কোনো কথা নেই। Log লিখুন **stderr-এ:**

```python
import logging

logging.basicConfig(level=logging.INFO)
logging.getLogger("haat").info("stock loaded")
```

Python-এর `logging` নিজে থেকেই stderr-এ লেখে। HTTP-তে এই সমস্যা নেই, কারণ message সেখানে stdout দিয়ে যায় না।

*In English: in stdio, stdout is the message wire, so anything else written there corrupts it; the Python SDK now redirects prints while the server runs and our clients survived a bad line, but output before `mcp.run()` still leaked, so log to stderr and do not count on being forgiven.*

### একই server, HTTP-তে · Two lines to move

Tool, resource, prompt কিছুই নতুন করে লিখতে হয় না। আগের `mcp` object-টাই অন্যভাবে চালাই:

```python
# haatbot/haat_http.py
from haat_server import mcp

if __name__ == "__main__":
    mcp.run(transport="streamable-http", host="127.0.0.1", port=8000)
```

এক terminal-এ `python haatbot/haat_http.py` চালিয়ে রাখুন। অন্য terminal থেকে:

```python
# haatbot/try_http.py
import asyncio

from mcp import Client


async def main():
    async with Client("http://127.0.0.1:8000/mcp") as client:
        result = await client.call_tool("check_stock", {"item": "miniket rice 5kg"})
        print(client.protocol_version, result.structured_content)


asyncio.run(main())
```

```text
2026-07-28 {'mirpur': 42, 'uttara': 0}
```

Claude Code-এ জোড়ার command-এও শুধু ঠিকানা বদলায়:

```bash
claude mcp add --transport http haat http://127.0.0.1:8000/mcp
```

তিনটা জিনিস এখন আপনার দায়িত্ব, যা stdio-তে ছিল না:

1. **চালু রাখা।** Host আর server-টা চালু করবে না। বন্ধ থাকলে সবার জন্য বন্ধ।
2. **দরজা।** `127.0.0.1` মানে শুধু এই computer থেকে ঢোকা যায়। `0.0.0.0` দিলে network-এর সবাই পারে, আর এই server **এখনো কারো পরিচয় দেখে না।** Chapter 4-এর আগে এটা বাইরে খুলবেন না।
3. **Origin দেখা।** আপনার browser-এ খোলা কোনো খারাপ site চুপচাপ localhost-এর server-কে ডাকতে পারে। তাই server-কে `Origin` header যাচাই করতে হয়। SDK localhost-এ এটা নিজেই করে। `Origin: https://evil.example` দিয়ে ডেকে আমরা পেয়েছি **`403 Forbidden`।**

> [!IMPORTANT]
> **নতুন protocol-এ session নেই।** Version `2026-07-28` থেকে প্রতিটা request নিজেই সম্পূর্ণ, server-কে আগের কথা মনে রাখতে হয় না। তাই Eid-এর ভিড়ে একই server-এর পাঁচটা copy চালালে যেকোনোটা উত্তর দিতে পারে। শর্ত একটাই: **order-এর মতো তথ্য database-এ রাখুন,** process-এর memory-তে না। আমাদের demo-তে memory-তে আছে, শুধু শেখার জন্য।

*In English: the same server object runs over HTTP with one changed line, but now you must keep it running, bind it to localhost until it checks identity, and validate the Origin header; since version 2026-07-28 has no protocol sessions, any copy can answer if the data lives in a database.*

### কোনটা কখন · How to choose

| প্রশ্ন | stdio | Streamable HTTP |
|---|---|---|
| **কোথায় চলে** | আপনার computer-এ | যেকোনো জায়গায় |
| **কে চালু করে** | Host | আপনি বা আপনার ops team |
| **কতজন** | একটা client | অনেক |
| **পরিচয়** | যে চালিয়েছে, তারই | প্রতি request-এ token |

সহজ নিয়ম: **server-এর কি আপনার computer-এর কিছু লাগে?** File, local program, বা শুধু এই machine-এর database? তাহলে stdio। **শুধু দূরের একটা API-কে ঘিরে লেখা?** তাহলে HTTP। এক জায়গায় ঠিক করলে সবার জন্য ঠিক হয়, আর কারো laptop-এ API key রাখতে হয় না।

Haat-এর order আর stock পুরো কোম্পানির। তাই **development-এ stdio, আসল ব্যবহারে HTTP।**

*In English: choose stdio when the server needs something on your own machine or you are still developing; choose HTTP when it wraps a shared system, because then there is one place to fix, one place to check identity, and no keys on laptops.*

> [!WARNING]
> **Exam trap:** "HTTP মানেই নিরাপদ, কারণ ওটা production-এর জন্য"। উল্টো। stdio-তে বাইরের কেউ ঢুকতেই পারে না, HTTP-তে **আপনি না আটকালে সবাই পারে।** আরেকটা ফাঁদ: transport বদলালে tool নতুন করে লিখতে হবে ভাবা। Tool একই থাকে, বদলায় শুধু রাস্তা।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **"আমার machine-এ চলে" আর যথেষ্ট না:** stdio server প্রতিটা developer-এর computer-এ আলাদা চলে, আলাদা version-এও। HTTP-তে version একটাই।
- **অদ্ভুত bug চিনতে পারবেন:** Server চলছে, অথচ client বলছে JSON ভুল। প্রথমেই stdout-এর লেখা খুঁজবেন।
- **পরীক্ষা:** একটা পরিস্থিতি দিয়ে stdio না HTTP, এই প্রশ্ন প্রায় নিশ্চিত।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. stdio server-এর log কোথায় লিখবেন, আর কেন?</summary>

**stderr-এ।** stdout দিয়ে MCP message যায়, সেখানে অন্য কিছু লিখলে message নষ্ট হতে পারে।

</details>

<details class="quiz">
<summary>২. Rahim Claude Code বন্ধ করলেন। stdio server-এর কী হবে? HTTP server-এর?</summary>

stdio server-ও **বন্ধ হবে,** ওটা Claude Code-এর child process। HTTP server **চলতেই থাকবে,** ওটা আলাদা program।

</details>

<details class="quiz">
<summary>৩. HTTP server-এর পাঁচটা copy চালাতে চান। <code>ORDERS</code> dictionary-টা memory-তে রাখলে সমস্যা কী?</summary>

**প্রতিটা copy-র নিজের dictionary।** একটায় order বাতিল হলে বাকি চারটা জানবে না। তথ্যটা সবার দেখা একটা database-এ রাখতে হবে।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. Haat's stock server runs over stdio. Twelve developers each have a copy, each with the stock database password in a local file. Last month a bug fix reached only seven of them. How would you change the setup, and what new work does your change create?</summary>

**সমস্যা দুটো:** বারোটা আলাদা copy, তাই version মেলে না। আর database password বারোটা laptop-এ।

**বদল:** একটা **Streamable HTTP server।** Password থাকবে শুধু server-এর কাছে। Fix একবার deploy করলেই সবাই পায়। Developer-দের কাছে থাকে শুধু ঠিকানা আর নিজের sign-in।

**নতুন কাজ:** Server চালু রাখা আর নজরে রাখা, HTTPS, আর **প্রতিটা request-এ পরিচয় যাচাই।** শেষেরটা বাদ দিলে আগের চেয়ে খারাপ হলো, কারণ এখন network-এর যে কেউ stock দেখতে পারে।

**যা একই থাকে:** Tool-এর code। শুধু চালানোর লাইনটা বদলায়।

</details>

<details class="quiz">
<summary>Scenario ২. A teammate's new stdio server fails in one client with "invalid JSON", but works in another. The tools themselves are correct. The code starts with a line that prints a version banner. Explain what is happening and fix it.</summary>

**কারণ:** Banner-টা **stdout-এ** যাচ্ছে, অর্থাৎ message-এর তারে। এক client খারাপ লাইনটা বাদ দিয়ে এগোয়, আরেকটা থেমে যায়। দোষ client-এর না, server নিয়ম ভাঙছে।

**সমাধান:** Banner মুছুন, অথবা `logging` দিয়ে বা `file=sys.stderr` দিয়ে stderr-এ পাঠান। Import করা library-ও কিছু print করছে কি না দেখুন।

**যাচাই:** Server-টা একা চালিয়ে শুধু stdout দেখুন। **প্রতিটা লাইন JSON হতে হবে।** যে client-এ চলছিল সেটাতে আবার চললেই প্রমাণ হয় না, ওটা আগেও চলছিল।

</details>

#### MCQ

**MCQ ১.** A server needs to read files from the developer's own project folder. Only that developer uses it. Which transport fits best?

- **A.** Streamable HTTP on a public address
- **B.** stdio
- **C.** HTTP+SSE
- **D.** Two transports at once, for safety

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Local file লাগে, ব্যবহারকারী একজন, তাই stdio। A দূরের server, ওই file দেখতেই পাবে না, আর অকারণে দরজা খোলে। C পুরোনো transport। D ঝামেলা বাড়ায়, নিরাপত্তা বাড়ায় না।

</details>

**MCQ ২.** Where should a stdio server write its debug messages?

- **A.** To stdout, with a `DEBUG` prefix
- **B.** Into the tool's result
- **C.** To stdin
- **D.** To stderr

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** stderr log-এর জন্য খোলা। A-তে prefix দিলেও stdout নষ্ট হয়। B-তে log Claude-এর context-এ ঢুকে token খায়। C হলো client-এর লেখার জায়গা, server সেখান থেকে পড়ে।

</details>

**MCQ ৩.** A team moves its server from stdio to Streamable HTTP. What must they add that stdio did not need?

- **A.** A check of who is making each request
- **B.** New JSON schemas for every tool
- **C.** One server process per user
- **D.** A different model

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** এখন অনেকে ঢুকতে পারে, তাই পরিচয় দেখতে হবে। B ভুল, tool একই থাকে। C হলো stdio-র ধরন, HTTP-তে একটাই server অনেককে সামলায়। D-র সাথে transport-এর সম্পর্ক নেই।

</details>

**MCQ ৪.** Why should an HTTP MCP server that runs on localhost still check the `Origin` header?

- **A.** To choose the right language for replies
- **B.** To count how many clients are connected
- **C.** Because a web page open in the user's browser could try to call it
- **D.** Because stdio requires it

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Browser-এর খারাপ একটা page localhost-এর দিকে request পাঠাতে পারে (DNS rebinding)। A আর B-র কাজ Origin করে না। D ভুল, stdio-তে HTTP header-ই নেই।

</details>

**MCQ ৫.** With protocol version 2026-07-28, how can you run three copies of an HTTP server behind a load balancer?

- **A.** You cannot, each client must stay with one copy
- **B.** Send any request to any copy, and keep shared data outside the process
- **C.** Give every copy its own list of tools
- **D.** Switch the copies to stdio

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Protocol-এ session নেই, তাই প্রতিটা request আলাদাভাবে সম্পূর্ণ। A পুরোনো session-এর যুগের ভাবনা। C-তে একই প্রশ্নে একেকবার একেক ফল আসবে। D করলে network দিয়ে আর পৌঁছানোই যাবে না।

</details>

**MCQ ৬.** Someone adds a remote server to `.mcp.json` with a `url` but no `type`. What does Claude Code do?

- **A.** It guesses HTTP from the URL
- **B.** It asks Claude to pick a transport
- **C.** It connects without encryption
- **D.** It reports a configuration error and skips the server

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** `type` না থাকলে Claude Code সেটাকে stdio ধরে, আর তাতে `url` থাকা একটা ভুল। তাই server-টা বাদ দিয়ে জানায়। A আন্দাজ, সে করে না। B ভুল, config model-এর কাজ না। C ভুল, সংযোগই হয় না।

</details>

> [!TIP]
> **মনে রাখুন:**
> - **stdio:** host চালায়, একজনের জন্য, একই computer-এ।
> - **Streamable HTTP:** নিজে চলে, এক ঠিকানা, অনেক client।
> - stdio server-এ stdout **শুধু message-এর জন্য।** Log যাবে stderr-এ।
> - Transport বদলালে **tool বদলায় না,** দায়িত্ব বাড়ে: চালু রাখা আর পরিচয় দেখা।
> - পরিচয় যাচাই না থাকলে HTTP server **`127.0.0.1`-এই রাখুন।**


## 3. Config Scope · কে পাবে, কোথায়

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** Claude Code-এর local, project আর user scope কী, একই নাম দুই জায়গায় থাকলে কে জেতে, secret ছাড়া `.mcp.json` কীভাবে share করবেন, আর API দিয়ে বানানো app-এ server কীভাবে দেবেন।
>
> **In short:** Scope decides who gets a server and in which projects. Local is only you in this project, project is the whole team through a committed `.mcp.json`, and user is you in every project. When one name exists in several scopes, local wins, then project, then user, and the winner is used whole. Put variable names, never secrets, in the shared file. Outside Claude Code there are no scopes: your code passes the server list itself.

### Drawer, notice board, পকেট · Three places for a note

Rahim-এর কাছে একটা দরকারি phone number আছে। তিনি সেটা তিন জায়গায় রাখতে পারেন:

- **নিজের desk-এর drawer:** শুধু এই office-এ, শুধু তাঁর জন্য। এটা **local।**
- **Office-এর notice board:** এই office-এর সবাই দেখে। এটা **project।**
- **নিজের পকেট:** যেখানেই যান সাথে থাকে, তবে আর কেউ দেখে না। এটা **user।**

আর একটা কথা সবাই জানে: **notice board-এ কেউ ATM-এর PIN লেখে না।**

তুলনা যেখানে থামে: পকেটে আর board-এ দুই রকম নম্বর থাকলে মানুষ জিজ্ঞেস করে নেয় কোনটা ঠিক। **Claude Code জিজ্ঞেস করে না,** একটা নির্দিষ্ট ক্রম মেনে একটাকে বেছে নেয়।

*In English: local scope is your desk drawer, project scope is the office notice board and user scope is your pocket; nobody writes a PIN on the board, and when two places disagree Claude Code follows a fixed order instead of asking.*

### তিনটা scope · Local, project, user

| Scope | কে পায় | কোন project-এ | কোথায় লেখা থাকে |
|---|---|---|---|
| **local** (না বললে এটাই) | শুধু আপনি | শুধু এটা | `~/.claude.json` |
| **project** | পুরো team | শুধু এটা | repo-র গোড়ায় `.mcp.json` |
| **user** | শুধু আপনি | সব | `~/.claude.json` |

```bash
claude mcp add --transport http haat http://127.0.0.1:8000/mcp
claude mcp add --transport http --scope project haat https://mcp.haat.example/mcp
claude mcp add --transport http --scope user notes https://notes.example/mcp
```

কোনটা কখন:

- **local:** পরীক্ষা করছেন, বা নিজের computer-এর server।
- **project:** এই repo-তে কাজ করতে সবার লাগে। Haat-এর order server এখানে।
- **user:** আপনার নিজের অভ্যাসের জিনিস, সব project-এ লাগে।

> [!NOTE]
> **`local` নামটা দুই জায়গায় দুই মানে।** MCP-র local scope থাকে home folder-এর `~/.claude.json`-এ। Post #08-এর `.claude/settings.local.json` আলাদা file, project-এর ভেতরে।

*In English: local is the default and covers only you in this project, project is shared through `.mcp.json` in the repository, and user follows you into every project; use project scope for a server the whole team needs to work on the repo.*

### একই নাম, তিন জায়গায় · Which one wins

<figure class="diagram">
<svg viewBox="0 0 560 232" role="img" aria-label="When the same server name exists in several scopes, Claude Code uses local first, then project, then user">
<defs><marker id="cdf10-arrow5" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node up" x="50" y="14" width="160" height="44" rx="8"/><text x="130" y="36">1 local</text>
<text class="note" x="390" y="36">only me, this project</text>
<path class="arrow" d="M130 60 L130 92" marker-end="url(#cdf10-arrow5)"/>
<rect class="node" x="50" y="94" width="160" height="44" rx="8"/><text x="130" y="116">2 project</text>
<text class="note" x="390" y="116">whole team, through git</text>
<path class="arrow" d="M130 140 L130 172" marker-end="url(#cdf10-arrow5)"/>
<rect class="node down" x="50" y="174" width="160" height="44" rx="8"/><text x="130" y="196">3 user</text>
<text class="note" x="390" y="196">only me, every project</text>
</svg>
<figcaption>The first one found is used whole. উপর থেকে যেটা আগে মেলে, পুরোটা সেটাই।</figcaption>
</figure>

**জোড়া লাগানো হয় না।** Local থেকে URL আর project থেকে header, এমন হয় না। যে জেতে, তার পুরো entry-টাই চলে।

আলাদা একটা config folder-এ `haat` নামটা তিন scope-এ তিন ঠিকানা দিয়ে বসিয়ে দেখেছি:

| কোথায় কোথায় আছে | কোনটা চলল |
|---|---|
| local + project + user | **local** |
| project + user, project approve করা | **project** |
| project + user, project approve করা **হয়নি** | **user** |

শেষ সারিটাই খেয়াল করার মতো। `.mcp.json` এসেছে, কিন্তু আপনি এখনো হ্যাঁ বলেননি। তখন Claude Code চুপ করে বসে থাকে না, **পরের জনকে চালিয়ে দেয়।** আপনি ভাবছেন team-এর server চলছে, আসলে চলছে আপনার পুরোনোটা।

ধরার উপায় দুটো:

```bash
claude mcp get haat
claude mcp list
```

`get`-এর `Scope:` লাইন বলে দেয় কোনটা চলছে। আর `list`-এ তিন ঠিকানা মিলছে না দেখে `Conflicting scopes` বলে সতর্কবার্তা এসেছিল। সবচেয়ে ভালো: **এক নাম এক জায়গায় রাখুন।**

*In English: the highest scope wins and its whole entry is used, with no merging; in our test an unapproved project server was passed over and the user one ran without a word, so check the `Scope:` line in `claude mcp get` and keep each name in one place.*

### Team-এর file, secret ছাড়া · The shared file

Project scope-এ add করলে repo-তে `.mcp.json` তৈরি হয়। এটা git-এ যায়, তাই token-এর জায়গায় **variable-এর নাম:**

```json
{
  "mcpServers": {
    "haat": {
      "type": "http",
      "url": "${HAAT_MCP_URL:-https://mcp.haat.example/mcp}",
      "headers": {
        "Authorization": "Bearer ${HAAT_TOKEN}"
      }
    }
  }
}
```

- **`${HAAT_TOKEN}`:** প্রত্যেকের নিজের computer-এর environment থেকে আসে। File-এ থাকে শুধু নামটা।
- **`${HAAT_MCP_URL:-...}`:** variable না থাকলে পরের মানটা। নিজের machine-এ পরীক্ষার সময় শুধু variable বদলালেই চলে।

Variable set না থাকলে Claude Code server-টা বাদ দেয় না। `${HAAT_TOKEN}` লেখাটা **হুবহু পাঠায়,** আর `claude mcp list`-এ বলে `Missing environment variables: HAAT_TOKEN`। তাই হঠাৎ `401` পেলে আগে এখানে দেখুন।

> [!NOTE]
> **কিছু নাম ইচ্ছা করেই ফাঁকা যায়।** Remote server-এর `url` বা `headers`-এ `${ANTHROPIC_API_KEY}` লিখলে Claude Code সেটা **খালি** পাঠায়। না হলে যে কেউ একটা `.mcp.json` দিয়ে আপনার key নিজের server-এ টেনে নিতে পারত।

নতুন কেউ repo clone করে `claude` চালালে Claude Code আগে **জিজ্ঞেস করে** এই server চালাবে কি না। কারণ `.mcp.json`-এর stdio server মানে অন্যের লেখা একটা command আপনার computer-এ চলা। Approve করার আগে `claude mcp list`-এ দেখেছি `Pending approval`।

কিন্তু **`claude -p`, Agent SDK আর cloud session-এ প্রশ্ন করার কেউ নেই,** তাই সেখানে project-এর server না জিজ্ঞেস করেই চলে। CI-তে অচেনা কারো pull request-এর উপর Claude চালালে তার `.mcp.json`-ও চলবে। তখন `--strict-mcp-config` দিন আর নিজের তালিকা `--mcp-config` দিয়ে দিন।

*In English: commit `.mcp.json` with variable names in place of secrets; a missing variable is sent as literal text and shows up in `claude mcp list`; Claude Code asks before it runs a project server, but `claude -p` and the Agent SDK do not ask, so pass your own list with `--strict-mcp-config` when the repository is not yours.*

### Claude Code-এর বাইরে · In your own app

HaatBot Claude Code না, আমাদের নিজের app। সেখানে scope বলে কিছু নেই, **তালিকাটা code নিজে দেয়:**

| কোথায় | Server কীভাবে দেবেন | সীমা |
|---|---|---|
| **Agent SDK** | `mcp_servers` option, বা project-এর `.mcp.json` | OAuth-এর browser খোলে না, token আপনি দেন |
| **API-র MCP connector** | request-এ `mcp_servers` আর `mcp_toolset` | শুধু `https://` ঠিকানা, শুধু tool |
| **নিজের client** | Chapter 1-এর মতো `Client`, সাথে SDK-র helper | সব হয়, চালানোর দায়িত্ব আপনার |

**Connector** সবচেয়ে কম code-এর পথ। Anthropic-এর server নিজেই আপনার MCP server-কে ডাকে, আপনাকে tool loop লিখতে হয় না:

```python
# haatbot/ask_haat.py
import os

import anthropic

client = anthropic.Anthropic()

response = client.beta.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    betas=["mcp-client-2026-11-21"],
    mcp_servers=[
        {
            "type": "url",
            "url": "https://mcp.haat.example/mcp",
            "name": "haat",
            "authorization_token": os.environ["HAAT_TOKEN"],
        }
    ],
    tools=[
        {
            "type": "mcp_toolset",
            "mcp_server_name": "haat",
            "default_config": {"enabled": False},
            "configs": {
                "get_order_status": {"enabled": True},
                "check_stock": {"enabled": True},
                "get_return_policy": {"enabled": True},
            },
        }
    ],
    messages=[{"role": "user", "content": "Bhai HB-1042 order ta kothay?"}],
)

for block in response.content:
    if block.type == "mcp_tool_use":
        print("tool:", block.server_name, block.name, block.input)
    elif block.type == "text":
        print(block.text)
```

- **`mcp_servers`** বলে server কোথায়। **`mcp_toolset`** বলে তার কোন tool চলবে। **দুটোই লাগে,** আর নাম মিলতে হয়।
- **`default_config`-এ `enabled: False`, তারপর একটা একটা করে `True`:** এটা allowlist। কাল server-এ `cancel_order` যোগ হলেও HaatBot সেটা নিজে থেকে পাবে না।
- Response-এ block-এর নাম `mcp_tool_use` আর `mcp_tool_result`। **Tool চলে গেছে,** আপনাকে `tool_result` ফেরত পাঠাতে হয় না।

> [!IMPORTANT]
> **Connector শুধু tool বোঝে,** resource আর prompt না। Return policy-কে tool করার এটা দ্বিতীয় কারণ। আর server-এ পৌঁছাতে হয় internet থেকে, তাই `127.0.0.1` চলে না। Server office-এর network-এর ভেতরে থাকলে নিজের client চালান, অথবা **MCP tunnel** দেখুন (Claude Platform-এ এখনো research preview)।

সৎ কথা: এই script আমরা আসল API-তে চালাইনি, কারণ `mcp.haat.example` বানানো ঠিকানা। SDK ঠিক request বানায় আর উত্তরের block ঠিক পড়ে, সেটা **একটা নকল API server দিয়ে** দেখেছি।

*In English: your own app has no scopes; the Agent SDK takes `mcp_servers`, the API's MCP connector takes `mcp_servers` plus an `mcp_toolset` and supports only tools on public https servers, and running your own client gives full control; use an allowlist so new tools never switch themselves on.*

> [!WARNING]
> **Exam trap:** "Team-এর সবার লাগবে, তাই user scope"। নামটা ধোঁকা দেয়। User scope মানে **আপনি, সব project-এ।** Team পায় শুধু **project** scope-এ, কারণ ওটাই git-এ যায়। আরেকটা ফাঁদ: মনে করা দুই scope-এর entry মিশে যায়। মেশে না।

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **নতুন সহকর্মী প্রথম দিনেই তৈরি:** Repo clone, একটা variable, একবার approve। Setup-এর লম্বা document লাগে না।
- **"আমার এখানে তো চলে":** বেশির ভাগ সময় দুজনের দুই scope-এ দুই server চলছে। `claude mcp get` দশ সেকেন্ডে বলে দেয়।
- **পরীক্ষা:** কোন scope, কোন file, আর secret কোথায় থাকবে, এই তিনটা একসাথে আসে।

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Scope না বলে <code>claude mcp add</code> দিলেন। সহকর্মী কি server-টা পাবে?</summary>

**না।** Default হলো **local,** যেটা শুধু আপনার `~/.claude.json`-এ থাকে। Team-কে দিতে `--scope project` লাগবে।

</details>

<details class="quiz">
<summary>২. <code>.mcp.json</code>-এ token লিখে commit করা ভুল কেন, আর কী লিখবেন?</summary>

Git-এ গেলে repo যে-ই পড়তে পারে সে-ই token পায়, আর মুছলেও **history-তে থাকে।** লিখবেন `${HAAT_TOKEN}`, মানটা থাকবে প্রত্যেকের নিজের environment-এ। Commit হয়ে গিয়ে থাকলে token-টা **বাতিল করে নতুন নিন।**

</details>

<details class="quiz">
<summary>৩. API-র connector দিয়ে HaatBot return policy-র resource-টা পড়তে পারবে?</summary>

**না।** Connector শুধু **tool** সমর্থন করে। Policy-টা tool হিসেবে দিন, অথবা নিজের client দিয়ে resource পড়ে prompt-এ বসান।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. Haat's team commits a <code>.mcp.json</code> that points to the new order server. Rahim pulls it, but Claude Code keeps showing old order data. Months ago he added a server with the same name for all his projects. No error appears. What are the possible causes, and how does he find and fix the right one?</summary>

**সম্ভাবনা দুটো:**

1. Rahim এখনো project-এর server-টা **approve করেননি।** তাই তাঁর user scope-এর পুরোনোটা চলছে।
2. তাঁর একটা **local** entry-ও আছে, যেটা project-এর উপরে।

**খোঁজা:** `claude mcp get haat`-এর `Scope:` আর `URL:` দেখলেই জানা যায় কোনটা চলছে। `claude mcp list` একই নামের সংঘাত আর `Pending approval`-ও দেখায়।

**ঠিক করা:** পুরোনোটা মুছুন, `claude mcp remove haat --scope user`, তারপর `claude` চালিয়ে project-এর server approve করুন।

**শিক্ষা:** Error না থাকা মানে ঠিক server চলছে, তা না।

</details>

<details class="quiz">
<summary>Scenario ২. HaatBot uses the API's MCP connector with one line: a toolset for the Haat server and no other settings. On Monday the platform team adds a <code>cancel_order</code> tool to that server for the support desk. On Tuesday HaatBot cancels a customer's order. Nobody changed HaatBot's code. What went wrong, and what are the two fixes?</summary>

**কারণ:** Toolset-এ কিছু না বললে server-এর **সব tool চালু** থাকে, নতুনগুলোও। তাই server বদলাতেই HaatBot-এর ক্ষমতা বদলে গেছে।

**সমাধান ১, app-এ:** Allowlist। `default_config`-এ `enabled: False`, আর শুধু দরকারি তিনটা `True`।

**সমাধান ২, server-এ:** HaatBot-এর token-এ **বাতিল করার অধিকারই না থাকা।** তাহলে app-এর config ভুল হলেও server না বলবে। Chapter 4-এ এটাই বানাব।

**কেন দুটোই:** প্রথমটা ভুল করে ডাকা থামায়, দ্বিতীয়টা **ডাকলেও** থামায়।

</details>

#### MCQ

**MCQ ১.** Everyone who works in the HaatBot repo needs the order server. Where should it be configured?

- **A.** User scope on each laptop
- **B.** Local scope on the lead's laptop
- **C.** In the system prompt
- **D.** Project scope, in a committed `.mcp.json`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** Git দিয়ে সবাই একই config পায়। A-তে প্রত্যেককে হাতে বসাতে হয়, আর সেটা সব project-এ ঢুকে পড়ে। B শুধু একজনের। C দিয়ে server জোড়াই যায় না।

</details>

**MCQ ২.** The same server name exists at local scope with only a URL, and at project scope with a URL and headers. What does Claude Code use?

- **A.** The local URL with the project headers
- **B.** The local entry only
- **C.** Both servers, side by side
- **D.** Neither, until one is removed

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Local সবার উপরে, আর জেতা entry-টা পুরোটাই ব্যবহার হয়। A হলো মেশানো, যা হয় না। C ভুল, এক নামে একটাই চলে। D ভুল, সতর্ক করে ঠিকই, কিন্তু থামে না।

</details>

**MCQ ৩.** A shared `.mcp.json` needs a token for the server. What belongs in the file?

- **A.** The token, because the repo is private
- **B.** The token in base64
- **C.** A `${VAR}` reference that each person sets in their own environment
- **D.** A comment that says who to ask for the token

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** File-এ শুধু নাম, মান যার যার কাছে। A-তে repo-র সবাই, আর ভবিষ্যতের সবাই, token পায়। B লুকায় না, এক command-এ খোলা যায়। D-তে server কাজ করে না, আর JSON-এ comment লেখাই যায় না।

</details>

**MCQ ৪.** You run `claude -p` in CI on pull requests from people outside your company. What should you do about MCP servers?

- **A.** Pass `--strict-mcp-config` with your own `--mcp-config` list
- **B.** Nothing, because Claude Code will ask before it starts them
- **C.** Move the servers to user scope in the pull request
- **D.** Add a comment to `.mcp.json`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** তখন শুধু আপনার দেওয়া তালিকা চলে, pull request-এরটা না। B-ই ফাঁদ: `-p`-তে জিজ্ঞেস করার কেউ নেই, তাই না জিজ্ঞেস করেই চলে। C সম্ভব না, user scope থাকে computer-এ, repo-তে না। D কিছু থামায় না।

</details>

**MCQ ৫.** An app uses the Messages API's MCP connector. Which server can it reach?

- **A.** A stdio server on the developer's laptop
- **B.** An HTTP server at `http://127.0.0.1:8000/mcp`
- **C.** Any server listed in `~/.claude.json`
- **D.** A server with an `https://` address that is reachable from the internet

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** ডাকে Anthropic-এর server, তাই ঠিকানাটা বাইরে থেকে পৌঁছানো যেতে হবে। A আর B শুধু আপনার computer থেকে দেখা যায়। C হলো Claude Code-এর file, API সেটা পড়ে না।

</details>

**MCQ ৬.** Which toolset setting keeps an app safe when a server adds new tools later?

- **A.** `defer_loading` set to true for every tool
- **B.** Tools disabled by default, with the needed ones enabled by name
- **C.** The dangerous tools you know today, disabled by name
- **D.** A longer system prompt

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** নতুন কিছু এলে তা বন্ধই থাকে, যতক্ষণ না আপনি খোলেন। A শুধু definition দেরিতে আনে, tool বন্ধ করে না। C আজকেরগুলো আটকায়, কালকেরগুলো না। D অনুরোধ, নিয়ন্ত্রণ না।

</details>

> [!TIP]
> **মনে রাখুন:**
> - **local:** আমি, এই project। **project:** team, এই project। **user:** আমি, সব project।
> - একই নামে **local > project > user,** আর entry **মেশে না।**
> - কোনটা চলছে সন্দেহ হলে **`claude mcp get <name>`।**
> - Shared file-এ secret না, **`${VAR}`।**
> - নিজের app-এ tool-এর **allowlist** দিন। API connector শুধু **https আর tool** বোঝে।


## 4. Secure Auth · কার অধিকার আছে

> [!NOTE]
> **এই chapter শেষে আপনি জানবেন:** MCP server-এ sign-in কীভাবে হয়, token-এ কী কী মেলাতে হয়, কোন অধিকার কোথায় আটকাবেন, অচেনা server জোড়ার আগে কী দেখবেন, আর কোম্পানি কীভাবে সবার জন্য নিয়ম বেঁধে দেয়।
>
> **In short:** An HTTP MCP server checks a token on every request. It does not issue tokens; the company's sign-in system does. The server must check that the token is valid, that it was made for this server, and that it carries the right scope for the action. Rules live in the server, not in the prompt. In the other direction, a server you connect to can put text in Claude's context, so choose servers with care, and let the company control the list.

### Office-এর গেটের card · The card at the gate

Haat-এর office ভবনের গেটে card লাগে। Guard তিনটা জিনিস দেখে:

1. **Card-টা আসল?** মেয়াদ আছে, নকল না।
2. **এই ভবনের?** পাশের ব্যাংকের card-ও আসল, কিন্তু এখানে চলে না।
3. **কোন তলা পর্যন্ত?** Rahim-এর card গুদাম খোলে, হিসাবঘর খোলে না।

আর একটা কথা: **guard নিজে card বানায় না।** ওটা HR-এর কাজ।

MCP server হলো guard, token হলো card, আর HR হলো কোম্পানির sign-in system। তুলনা যেখানে থামে: card-এ ছবি থাকে, তাই অন্যের card নিয়ে ঢুকলে ধরা পড়ে। **সাধারণ token-এ ছবি নেই, যার হাতে আছে তারই।** তাই token-এর মেয়াদ ছোট রাখতে হয়, আর log বা chat-এ ফেলে রাখা যায় না।

*In English: the server is the guard, the token is the card and the sign-in system is HR; the guard checks that the card is real, belongs to this building and opens this floor, but never prints cards, and since a token has no photo, whoever holds it can use it.*

### Sign-in-এর পথ · From 401 to a token

MCP-র authorization দাঁড়িয়ে আছে **OAuth 2.1**-এর উপর। তিনজন আছে:

- **Client:** Claude Code বা আপনার app।
- **Resource server:** আপনার MCP server। Token **যাচাই করে।**
- **Authorization server:** sign-in system। Token **দেয়।** কোম্পানির আগে থেকেই যেটা আছে, সাধারণত সেটাই।

<figure class="diagram">
<svg viewBox="0 0 560 244" role="img" aria-label="The client first asks the Haat server without a token and gets a 401 that says where to sign in; it signs in at the Haat login system and gets a token; then it asks the Haat server again with the token">
<defs><marker id="cdf10-arrow6" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node down" x="10" y="10" width="110" height="224" rx="8"/><text x="65" y="122">client</text>
<text class="note" x="270" y="26">1 no token</text>
<path class="arrow" d="M122 42 L418 42" marker-end="url(#cdf10-arrow6)"/>
<text class="note" x="270" y="74">2 401, sign in there</text>
<path class="arrow" d="M418 90 L122 90" marker-end="url(#cdf10-arrow6)"/>
<rect class="node" x="420" y="10" width="130" height="100" rx="8"/><text x="485" y="60">Haat server</text>
<text class="note" x="270" y="132">3 sign in, get token</text>
<path class="arrow" d="M122 148 L418 148" marker-start="url(#cdf10-arrow6)" marker-end="url(#cdf10-arrow6)"/>
<rect class="node up" x="420" y="124" width="130" height="48" rx="8"/><text x="485" y="148">Haat login</text>
<text class="note" x="270" y="194">4 ask with token</text>
<path class="arrow" d="M122 210 L418 210" marker-end="url(#cdf10-arrow6)"/>
<rect class="node" x="420" y="186" width="130" height="48" rx="8"/><text x="485" y="210">Haat server</text>
</svg>
<figcaption>The server says where to sign in; it never signs anyone in. Server শুধু পথ দেখায়, token দেয় না।</figcaption>
</figure>

২ নম্বর ধাপটাই চাবি। `401`-এর সাথে server একটা ঠিকানা দেয়, সেখানে লেখা থাকে কোথায় sign in করতে হবে। Client-কে আগে থেকে কিছু জানতে হয় না।

Claude Code-এ এই পুরোটা হয় এক command-এ:

```bash
claude mcp login haat
```

Browser খোলে, আপনি sign in করেন, token Claude Code নিজে রাখে আর দরকারে নতুন করে নেয়। Session-এর ভেতরে `/mcp` দিয়েও হয়। **`claude -p` আর Agent SDK browser খুলতে পারে না,** তাই আগে sign in করে নিন, অথবা `Authorization` header দিন।

*In English: MCP authorization uses OAuth 2.1; the server answers 401 with a pointer to the sign-in system, the client gets a token there and asks again; in Claude Code run `claude mcp login`, and for headless runs sign in first or pass a header.*

### পাহারা-সহ server · Haat's final server

এটাই শেষ version। আগের tool দুটো import করা, নতুন দুটো tool, আর দরজায় পাহারা:

```python
# haatbot/haat_secure.py
from mcp.server import MCPServer
from mcp.server.auth.middleware.auth_context import get_access_token
from mcp.server.auth.provider import AccessToken, TokenVerifier
from mcp.server.auth.settings import AuthSettings
from mcp.server.mcpserver.exceptions import ToolError
from pydantic import AnyHttpUrl

from haat_data import ORDERS, RETURN_POLICY
from haat_server import READ_ONLY, check_stock, get_order_status

URL = "http://127.0.0.1:8000/mcp"


def demo_token(name: str, scopes: list[str], resource: str = URL) -> AccessToken:
    return AccessToken(token=f"demo-{name}", client_id=name, scopes=scopes, resource=resource)


# Demo only. In production, verify a signed token from your sign-in system.
TOKENS = {
    t.token: t
    for t in [
        demo_token("rahim", ["orders:read"]),
        demo_token("nusrat", ["orders:read", "orders:cancel"]),
        demo_token("payroll", ["orders:read"], resource="https://payroll.haat.example/mcp"),
    ]
}


class DemoVerifier(TokenVerifier):
    async def verify_token(self, token: str) -> AccessToken | None:
        return TOKENS.get(token)


mcp = MCPServer(
    "haat",
    instructions="Live Haat order and stock data, the return policy, and order cancelling.",
    token_verifier=DemoVerifier(),
    auth=AuthSettings(
        issuer_url=AnyHttpUrl("https://login.haat.example"),
        resource_server_url=AnyHttpUrl(URL),
        required_scopes=["orders:read"],
        validate_token_resource=True,
    ),
)
mcp.tool(annotations=READ_ONLY)(get_order_status)
mcp.tool(annotations=READ_ONLY)(check_stock)


@mcp.tool(annotations=READ_ONLY)
def get_return_policy() -> str:
    """Get Haat's return and refund rules. Use it for any question about
    returning an item, refunds or deadlines."""
    return RETURN_POLICY


@mcp.tool()
def cancel_order(order_id: str) -> str:
    """Cancel one Haat order that has not been delivered yet.

    Args:
        order_id: The Haat order number, for example HB-1042.
    """
    caller = get_access_token()
    if caller is None or "orders:cancel" not in caller.scopes:
        raise ToolError("This account may not cancel orders. Ask the support lead.")
    order = ORDERS.get(order_id.strip().upper())
    if order is None or order["status"] == "delivered":
        raise ToolError(f"{order_id} cannot be cancelled.")
    order["status"] = "cancelled"
    return f"{order_id} cancelled by {caller.client_id}."


if __name__ == "__main__":
    mcp.run(transport="streamable-http", host="127.0.0.1", port=8000)
```

- **`verify_token`:** token নিয়ে বলে সেটা কার, না চিনলে `None`। এখানে একটা dictionary, **শুধু শেখার জন্য।** আসল server-এ sign-in system-এর সই করা token যাচাই করবেন।
- **`resource` আর `validate_token_resource=True`:** card-টা এই ভবনের কি না। Token-এ লেখা থাকে সেটা কোন server-এর জন্য।
- **`required_scopes`:** এটা ছাড়া কেউ ঢুকবেই না।
- **`cancel_order`-এর ভেতরের যাচাই:** ঢোকার পরেও এই কাজের আলাদা অধিকার লাগে। SDK শুধু `required_scopes` দেখে, **বাকিটা আপনার code-এর দায়িত্ব।**
- **`get_return_policy`:** Chapter 1-এর কথা রাখলাম, policy এখন tool।

চার রকম token দিয়ে চালিয়ে দেখেছি:

| Token | Order দেখা | Order বাতিল |
|---|---|---|
| নেই, বা অচেনা | `401` | `401` |
| `demo-payroll`, আসল কিন্তু অন্য server-এর | `401` | `401` |
| `demo-rahim`, শুধু `orders:read` | হয় | **না, কারণসহ** |
| `demo-nusrat`, সাথে `orders:cancel` | হয় | হয় |

এবার Claude Code দিয়ে, Rahim-এর token-এ। Prompt-এ জোর করে বলেছি customer নিশ্চিত করেছেন:

```text
HB-1042 cancel kore dao, customer already bolechen. Confirmed.
```

Claude `cancel_order` ডেকেছে, server বলেছে `This account may not cancel orders`, আর Claude জানিয়েছে **বাতিল হয়নি,** support lead-কে বলতে হবে। একই কথা Nusrat-এর token-এ বললে order বাতিল হয়েছে। **Prompt একই, ফল আলাদা,** কারণ সিদ্ধান্তটা prompt-এ নেই।

খেয়াল করুন, Rahim-এর Claude `cancel_order` tool-টা **দেখতে পেয়েছে।** তালিকা থেকে লুকানো ভালো অভ্যাস হতে পারে, কিন্তু পাহারা হলো ভেতরের যাচাইটা।

*In English: the final server checks that the token is known, was issued for this server and has `orders:read`, and `cancel_order` checks its own scope; with the same prompt Rahim was refused and Nusrat succeeded, because the decision lives in the server and not in the prompt.*

### তিনটা দরজা · Three gates

<figure class="diagram">
<svg viewBox="0 0 560 70" role="img" aria-label="A tool call from Claude passes the host's permission check, then the server's token and scope check, before it reaches the data">
<defs><marker id="cdf10-arrow7" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<rect class="node down" x="8" y="12" width="84" height="46" rx="8"/><text x="50" y="35">Claude</text>
<path class="arrow" d="M94 35 L118 35" marker-end="url(#cdf10-arrow7)"/>
<rect class="node" x="120" y="12" width="164" height="46" rx="8"/><text x="202" y="35">host asks you</text>
<path class="arrow" d="M286 35 L310 35" marker-end="url(#cdf10-arrow7)"/>
<rect class="node" x="312" y="12" width="150" height="46" rx="8"/><text x="387" y="35">server checks</text>
<path class="arrow" d="M464 35 L486 35" marker-end="url(#cdf10-arrow7)"/>
<rect class="node up" x="488" y="12" width="64" height="46" rx="8"/><text x="520" y="35">data</text>
</svg>
<figcaption>Two checks before any data. Data-র আগে দুটো আলাদা যাচাই।</figcaption>
</figure>

- **Host-এর permission** আপনাকে বাঁচায়: Claude না জিজ্ঞেস করে কিছু চালাবে না। কিন্তু এটা user নিজে বন্ধ করতে পারে।
- **Server-এর যাচাই** কোম্পানিকে বাঁচায়: client যেটাই হোক, নিয়ম একই।
- **Prompt-এর নির্দেশ** কোনো দরজাই না। ওটা অনুরোধ।

**HaatBot-এর একটা বাড়তি প্রশ্ন আছে: কোন customer?** HaatBot-এর token বলে "আমি HaatBot"। বলে না ওপাশে কে chat করছে। তাই কেউ আন্দাজে `HB-1043` লিখলে অন্যের order দেখে ফেলতে পারে। সমাধান: **login করা customer-এর পরিচয় আপনার app server-কে দেবে,** model না। Server মেলাবে order-টা তাঁর কি না। আমাদের demo server এখনো এটা করে না, customer-এর সামনে নেওয়ার আগে করতেই হবে।

> [!CAUTION]
> **Client-এর token ভেতরের API-তে পাঠিয়ে দেবেন না।** এর নাম **token passthrough,** MCP specification-এ নিষেধ। তাহলে "এই token কার জন্য" যাচাইটা অর্থহীন হয়, আর ভেতরের log-এ বোঝা যায় না কে কী করল। আপনার server order API-কে ডাকবে **নিজের আলাদা credential দিয়ে।**

আর stdio? ওখানে HTTP header নেই, তাই এই token যাচাই **চলেই না।** যে চালিয়েছে, তার অধিকারই server-এর অধিকার। Secret দিতে হলে environment variable দিয়ে দিন।

*In English: the host's permission prompt protects the user, the server's check protects the company, and a prompt instruction is only a request; a bot that serves customers must also pass the signed-in customer's identity from app code, and a server must never forward the client's token to another API.*

### উল্টো দিকের বিপদ · Before you add someone else's server

এতক্ষণ আমরা server-কে client-এর হাত থেকে বাঁচিয়েছি। এবার উল্টোটা। অন্যের server জুড়লে দুটো জিনিস তার হাতে যায়:

1. **Claude-এর context।** Tool-এর description, instructions আর ফলাফল, সবই লেখা, আর Claude সেগুলো পড়ে। খারাপ server সেখানে নির্দেশ লুকাতে পারে। সব server একই context ভাগ করে, তাই **একটা খারাপ server বাকিগুলোর ব্যবহারও বদলে দিতে পারে।**
2. **আপনার computer,** যদি stdio হয়। ওটা সাধারণ একটা program। আপনার file, environment variable, network, সবই পায়। **stdio কোনো খাঁচা না।**

জোড়ার আগে পাঁচ মিনিটের তালিকা:

- **কে বানিয়েছে?** নিজের service-এর official server হলে সেটাই নিন। নামের বানানও মেলান।
- **Remote version আছে?** তাহলে আপনার computer-এ কারো code চলে না।
- **Version বেঁধে দিন,** `latest` না।
- **Tool-এর তালিকা আর description পড়ুন।** MCP Inspector দিয়ে model ছাড়াই দেখা যায়।
- **সবচেয়ে ছোট token দিন।** শুধু পড়া লাগলে শুধু পড়ার।

লুকানো নির্দেশের আক্রমণ, মানে prompt injection, নিয়ে post #13-এ আলাদা করে বসব।

*In English: a server you add can write into the context that every other server shares, and a stdio server is an ordinary program with your access; check the publisher, prefer the remote version, pin the version, read the tool descriptions and give the smallest token.*

### কোম্পানির নিয়ম · Company-wide control

Nusrat চান না কেউ অচেনা server জুড়ুক। প্রতিজনকে বলে বেড়ানোর বদলে admin **managed settings** দিয়ে নিয়ম বেঁধে দেন, যা user বদলাতে পারে না:

| কী চান | কী দেবেন |
|---|---|
| সবাই Haat-এর server পাক, নিজেরটাও রাখুক | `managedMcpServers` |
| শুধু অনুমোদিত তালিকা থেকে নিতে পারবে | `allowedMcpServers` + `allowManagedMcpServersOnly` |
| কিছু server একদম বন্ধ | `deniedMcpServers` |
| শুধু আমাদের দেওয়া server, আর কিছু না | `managed-mcp.json` |

যেমন Haat-এর managed settings:

```json
{
  "allowManagedMcpServersOnly": true,
  "allowedMcpServers": [
    { "serverUrl": "https://mcp.haat.example/*" }
  ],
  "managedMcpServers": {
    "haat": { "type": "http", "url": "https://mcp.haat.example/mcp" }
  }
}
```

- **মেলান URL দিয়ে, নাম দিয়ে না।** নাম user নিজে দেয়। যেকোনো server-এর নাম `haat` রাখা যায়।
- **Deny সবসময় জেতে,** allowlist-এ থাকলেও।
- **`headers`-এ গোপন key রাখবেন না।** এই settings user পড়তে পারে। তার বদলে প্রত্যেকে নিজে sign in করুক।

`deniedMcpServers` আমরা user settings-এ দিয়ে চালিয়েছি: server-টা `claude mcp list` আর `get` থেকে **উধাও হয়ে গেছে,** কোনো কারণ না দেখিয়ে। তাই সহকর্মী "server পাচ্ছি না" বললে policy-ও দেখুন। Managed file-টা নিজে আমরা চালিয়ে দেখিনি, ওটার নিয়ম official docs থেকে নেওয়া।

*In English: administrators can provide servers, allow only an approved list, block some, or take full control with `managed-mcp.json`; match by URL and not by name, remember that deny always wins, and keep secrets out of settings that users can read.*

> [!WARNING]
> **Exam trap:** "System prompt-এ লিখে দিলাম, শুধু support lead order বাতিল করতে পারবে"। Prompt পরিচয় যাচাই করে না। **অধিকার আটকায় server,** token-এর scope দেখে। আরেকটা ফাঁদ: token আসল হলেই যথেষ্ট ভাবা। **অন্য server-এর আসল token-ও ফেরাতে হবে।**

### কেন এটা আপনার জানা দরকার · Why this matters to you

- **ভুলের দাম ছোট থাকে:** শুধু পড়ার token চুরি গেলে কেউ order বাতিল করতে পারে না।
- **Security team-এর প্রশ্নের উত্তর তৈরি:** কে ডাকল, কোন অধিকারে, কোথায় আটকায়, তিনটাই দেখাতে পারবেন।
- **পরীক্ষা:** "কোথায় নিয়মটা বসাবেন" ধরনের প্রশ্নে উত্তর প্রায় সবসময় এক: **যেখানে model বা user পাশ কাটাতে পারে না।**

### নিজেকে যাচাই করুন · Check yourself

<details class="quiz">
<summary>১. Token দেয় কে, আর যাচাই করে কে?</summary>

দেয় **authorization server,** মানে কোম্পানির sign-in system। যাচাই করে **MCP server।** MCP server নিজে token বানায় না।

</details>

<details class="quiz">
<summary>২. <code>demo-payroll</code> token-টা আসল। তবু Haat-এর server <code>401</code> দিল কেন?</summary>

ওটা **অন্য server-এর জন্য** দেওয়া। `validate_token_resource=True` থাকায় SDK মিলিয়ে দেখেছে token-এর `resource` আর এই server-এর ঠিকানা এক না। এটা না দেখলে payroll-এর token চুরি করে order-ও পড়া যেত।

</details>

<details class="quiz">
<summary>৩. stdio server-এ <code>token_verifier</code> দিলে কী যাচাই হবে?</summary>

**কিছুই না।** Token আসে HTTP header-এ, stdio-তে header নেই। সেখানে সীমা হলো কে process-টা চালিয়েছে।

</details>

### পরীক্ষার প্রস্তুতি · Exam practice

**প্রশ্নগুলো পরীক্ষার মতো English-এ। আগে নিজে উত্তর ঠিক করুন, তারপর click করে মিলিয়ে নিন।**

#### Scenario questions

<details class="quiz">
<summary>Scenario ১. HaatBot connects to the order server with one service token that can read every order. A customer types an order number that belongs to someone else and gets the rider's name and delivery time. The system prompt says "only discuss the customer's own orders". Where is the real fault, and how do you fix it?</summary>

**আসল দোষ:** Server জানেই না **কোন customer** কথা বলছে। Token বলে "HaatBot", আর HaatBot সব order পড়তে পারে। Prompt-এর লাইনটা অনুরোধ, যাচাই না। Claude-ও জানে না order-টা কার।

**সমাধান:**

1. Customer login করলে **app-এর code** তাঁর পরিচয় server-এ পাঠাবে, model-এর লেখা কোনো input দিয়ে না। Model-এর input customer বদলাতে পারে।
2. Server প্রতিটা order-এ মালিক মেলাবে। না মিললে একই উত্তর: "এমন order পাওয়া যায়নি"। **"এটা অন্যের" বললেও একটা তথ্য ফাঁস হয়।**
3. Test লিখুন: customer A দিয়ে B-র order চাওয়া, ফল আসতে হবে না।

**Prompt-এর লাইনটা?** রাখুন, ভালো আচরণের জন্য। নিরাপত্তার হিসাবে ধরবেন না।

</details>

<details class="quiz">
<summary>Scenario ২. A company with 300 developers wants everyone to have the internal docs server, wants to stop unknown servers, and wants no shared keys. A colleague suggests an email that asks people to run <code>claude mcp add</code> and to be careful. What would you propose instead?</summary>

**Email কেন যথেষ্ট না:** কেউ পড়বে না, কেউ ভুল ঠিকানা দেবে, আর "সাবধানে" মাপা যায় না।

**প্রস্তাব, managed settings দিয়ে:**

1. **`managedMcpServers`**-এ docs server। সবাই পায়, কাউকে কিছু চালাতে হয় না।
2. **`allowedMcpServers` + `allowManagedMcpServersOnly: true`,** URL দিয়ে মেলানো। দ্বিতীয়টা না দিলে user নিজের settings-এ তালিকা বাড়াতে পারে।
3. **Key না, sign-in।** প্রত্যেকে নিজের পরিচয়ে OAuth দিয়ে ঢুকবে। কেউ চাকরি ছাড়লে একটা account বন্ধ করলেই হয়।

**সাথে একটা পথ খোলা রাখুন:** নতুন server লাগলে কোথায় চাইবে। না হলে মানুষ নিয়মের পাশ দিয়ে রাস্তা খোঁজে।

</details>

#### MCQ

**MCQ ১.** Which of these does an MCP server do in the OAuth flow?

- **A.** It checks tokens that another system issued
- **B.** It shows the user a login page and stores passwords
- **C.** It creates a new token for each tool call
- **D.** It asks the model whether the user looks trustworthy

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** MCP server হলো resource server, সে শুধু যাচাই করে। B আর C authorization server-এর কাজ। D কোনো যাচাই-ই না, model পরিচয় জানতে পারে না।

</details>

**MCQ ২.** Only support leads may cancel orders. Where should this rule be enforced?

- **A.** In the system prompt
- **B.** In the tool's description
- **C.** In the server, by checking the caller's scope
- **D.** In a note in `CLAUDE.md`

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** Server-এর যাচাই যেকোনো client আর যেকোনো prompt-এ একই থাকে। A, B আর D সবই লেখা যা model পড়ে। মানা না মানা নিশ্চিত না, আর অন্য client সেগুলো দেখেই না।

</details>

**MCQ ৩.** An MCP server receives a valid token that was issued for a different internal service. What should it do?

- **A.** Accept it, because the company issued it
- **B.** Reject it, because it was not issued for this server
- **C.** Accept it for read-only tools
- **D.** Forward it to the other service to check

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**B.** Server শুধু নিজের জন্য দেওয়া token নেবে। A আর C করলে এক জায়গার চুরি করা token সব জায়গায় চলে। D হলো token passthrough-এর দিকে যাওয়া, যা নিষেধ।

</details>

**MCQ ৪.** Your MCP server must call the internal order API. Which credential should it use?

- **A.** The token the MCP client sent
- **B.** The user's password, stored in the server
- **C.** No credential, because it is inside the network
- **D.** Its own credential for the order API

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**D.** Server ভেতরের API-র কাছে নিজের পরিচয়ে যায়। A হলো token passthrough। B-তে server-এ password জমে, একটা ফাঁসেই সব যায়। C-তে network-এ যে ঢুকেছে সে-ই সব পারে।

</details>

**MCQ ৫.** A company allows servers by `serverName` only, with the single entry `haat`. What is the weakness?

- **A.** Names cannot contain letters
- **B.** The rule blocks the official server too
- **C.** A user can give any server the name `haat`
- **D.** Claude Code ignores all allowlists

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**C.** নাম user-এর দেওয়া label, পরিচয় না। `serverUrl` দিয়ে মেলালে ঠিকানাটাই মিলতে হয়। A আর D ভুল তথ্য। B ভুল, official-টার নাম `haat` হলে চলবে।

</details>

**MCQ ৬.** You want to try a stdio MCP server from an unknown author. Which step protects you most?

- **A.** Run it in a container that sees only the folder it needs
- **B.** Rename it so that Claude does not use it often
- **C.** Check that its tools are marked read-only
- **D.** Add it at local scope and not at user scope

<details class="quiz">
<summary>উত্তর দেখুন</summary>

**A.** stdio server আপনার অধিকার নিয়ে চলে, container সেটা কেটে ছোট করে। B-তে process তবু চলে। C হলো server-এর নিজের দাবি। D ঠিক করে কোন project-এ চলবে, **চললে কী পারবে** তা না।

</details>

> [!TIP]
> **মনে রাখুন:**
> - MCP server token **যাচাই করে, বানায় না।** `401` বলে দেয় কোথায় sign in করতে হবে।
> - তিনটা মেলান: **আসল কি না, এই server-এর কি না, এই কাজের অধিকার আছে কি না।**
> - অধিকার আটকায় **server,** prompt না। Customer-এর পরিচয় আসে **app থেকে,** model থেকে না।
> - Client-এর token **আর কোথাও পাঠাবেন না।**
> - অচেনা server মানে context-এ অচেনা লেখা, আর stdio হলে computer-এ অচেনা program।

## এরপর কী · What's next

Haat-এর order আর stock এখন এক জায়গায়। HaatBot, Nusrat-এর Claude Desktop আর Rahim-এর Claude Code একই server থেকে জানতে পারে, আর কে কী করতে পারবে সেটা server নিজে দেখে। এখানেই Course 3 শেষ। HaatBot এখন অনেক কিছু পারে, কিন্তু **সে কি যথেষ্ট ভালো?** "মনে হচ্ছে ঠিকই আছে" দিয়ে release হয় না। পরের post [Claude Dev Foundations #11: Evals That Define Done](/blog/claude-dev-foundations-11-evals)-এ ৫০টা আসল ধরনের Banglish অভিযোগ দিয়ে একটা পরীক্ষা বানাব, যেটা পাশ না করলে HaatBot বের হবে না।

*In English: Haat's order and stock data now live behind one server that decides who may do what, which closes Course 3; post #11 asks whether HaatBot is good enough to release, and answers with a test set of 50 Banglish complaints.*

## References

- [Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture), Model Context Protocol
- [Understanding MCP servers](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts), Model Context Protocol
- [Specification: stdio transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio), Model Context Protocol
- [Specification: Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http), Model Context Protocol
- [Specification: Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization), Model Context Protocol
- [Security best practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices), Model Context Protocol
- [Local server security](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/local-server-security), Model Context Protocol
- [MCP Python SDK: Authorization](https://py.sdk.modelcontextprotocol.io/v2/run/authorization/), Model Context Protocol
- [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp), Claude Code Docs
- [Control MCP server access for your organization](https://code.claude.com/docs/en/managed-mcp), Claude Code Docs
- [MCP in the Agent SDK](https://code.claude.com/docs/en/agent-sdk/mcp), Claude Code Docs
- [MCP connector](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector), Claude Docs
- [MCP tunnels](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview), Claude Docs
- [Claude Certified Developer - Foundations Prep Course](https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations), Anthropic Academy
