# CVSet MCP guide

Connect your AI assistant to [CVSet](https://cvset.io) and run your job search from chat.
CVSet scores your CV with fixed rules, tailors it to a job, finds UK roles and tracks your applications.
It never invents skills or experience. Same facts, better visibility.

**Server URL:** `https://mcp.cvset.io/mcp`
**Transport:** Streamable HTTP · **Sign-in:** OAuth with your cvset.io account

## Set up your assistant
| Assistant | Guide | Status |
| :--- | :--- | :--- |
| Claude (web, desktop, mobile) | [docs/claude.md](docs/claude.md) | Supported |
| ChatGPT (web) | [docs/chatgpt.md](docs/chatgpt.md) | Supported |
| Claude Code, Cursor, VS Code | [docs/developer-clients.md](docs/developer-clients.md) | Not tested yet |

## What you can do
- [All 19 tools and what they cost](docs/tools.md)
- [Example prompts to copy](docs/example-prompts.md)
- [Fixes for common problems](docs/troubleshooting.md)
- Want ready-made workflows? See [agent-skills](https://github.com/CVSet/agent-skills).

## Good to know
- Your assistant uses your CVSet account and credits. It cannot buy passes or change account details.
- Paid tools need a pass. A free account includes one CV score and one full tailored application.
- CVSet never applies to jobs or sends emails for you.
- Disconnect at any time in **Settings → AI assistants** on cvset.io.

## Help and feedback
Open an [issue](https://github.com/CVSet/mcp-guide/issues) or [contact us](https://cvset.io/contact).
This repo has guides only. CVSet's own code is not public.
