# Habidu for AI assistants

Habidu is an AI day planner and coach for iPhone, Android and the web. This repo connects it to your AI assistant through Habidu's hosted MCP server, `https://mcp.habidu.com/mcp`, so you can see and change your real plan without switching apps.

## What you can do

- See any day's schedule, your inbox, your routines, your streak and your journal.
- Add, move, rename or delete tasks, capture ideas to your inbox, and create or edit routines.
- Write journal entries and ask your Habidu coach for help planning a hard day.

You sign in with your own Habidu account (OAuth). Read access is separate from write access. A change that touches more than one task or routine is shown as a preview first and applied only after you confirm.

Requires a Habidu account with an active trial or subscription. Get the app at [habidu.com](https://www.habidu.com).

## Install

**Claude Code**

```
/plugin marketplace add Rynova-Labs/habidu-mcp
/plugin install habidu@habidu
```

**Claude (claude.ai, desktop, mobile):** Settings > Connectors > Add custom connector > `https://mcp.habidu.com/mcp`. Full guide: https://www.habidu.com/connect-claude/

**Gemini CLI**

```
gemini extensions install https://github.com/Rynova-Labs/habidu-mcp
```

**Any MCP client:** add a remote (Streamable HTTP) server with the URL `https://mcp.habidu.com/mcp`.

## Links

- Privacy: https://www.habidu.com/privacy.html
- Terms: https://www.habidu.com/terms.html
- Support: support@habidu.com
