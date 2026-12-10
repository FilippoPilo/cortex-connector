# Cortex Semantic Memory

A persistent memory for Claude that also works with other AI assistants. Cortex keeps the
decisions, preferences and project facts that come up in your conversations, and gives them back
when they are needed, with their source. Sign in with the same email in Claude, ChatGPT or another
MCP-compatible assistant and they share the same memory: what you save from one, you find again
from the other.

## What the plugin contains

- **A skill, `cortex-memory`**: the memory protocol. It teaches Claude to look in memory before
  answering questions about your work, to save durable facts as the conversation goes and tell
  you what it saved, to ask when it is unsure, to surface contradictions instead of overwriting,
  and never to save passwords, credentials or sensitive personal data.
- **A connection to the Cortex server** at
  `https://skynetlab-cortex-saas-mcp.cortex-320.workers.dev/mcp`, the same server listed as the
  Cortex Semantic Memory connector. Its tools: `search`, `fetch`, `cortex_recall`,
  `cortex_write`, `cortex_write_status`, `cortex_conflicts`, `cortex_forget`.

The plugin contains no code and runs nothing on your computer.

## How to use it

1. Install the plugin and connect Cortex.
2. Sign in with Google or with your email. Your personal memory space is created at the first
   sign-in; to use it, start the 15-day free trial of Cortex Pro (a card is required), and plans are described at
   https://skynetlab-cortex.com.
3. Work as usual. You can also ask directly: "Remember that I prefer short answers", or "What did
   we decide about the supplier?"

In Claude Code you can also install it from this repository:

```
/plugin install cortex-semantic-memory --marketplace FilippoPilo/cortex-connector
```

## What is sent, and where

When Claude calls a tool, the text of a search or of a memory to save goes over HTTPS to the
Cortex service operated by SKYNETLAB, which runs on Cloudflare infrastructure. Saved memories are
kept in your personal space with derived metadata (title, summary, entities, claims, vector
representations). Before saving, the service checks the text and refuses credentials, payment
card numbers, government identifiers and other excluded data; the check reduces the risk but
cannot recognise every case, so the skill also tells Claude not to send such data. Memories are
deleted on your request, one by one or with the whole account from the account page. Details are
in the privacy policy.

## Links

- Privacy policy: https://skynetlab-cortex.com/privacy-servizio
- Terms: https://skynetlab-cortex.com/termini
- Guide: https://skynetlab-cortex.com/claude
- Support: https://skynetlab-cortex.com/contatti or info@skynetlab.net

## License

The files of this plugin (skill text, manifest and README) are released under the MIT license.
The Cortex memory engine is a hosted service of SKYNETLAB, is not part of this repository and is
the subject of a pending Italian patent application.
