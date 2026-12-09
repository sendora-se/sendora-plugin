# Sendora for coding agents

Sendora's plugin helps your coding agent build and debug your Sendora email
integration. It works in Claude Code, Codex, Cursor and Gemini CLI.

It gives your agent two things:

- A skill for each of Sendora's SDKs: TypeScript, Python, PHP, Java, .NET
  and Go. Each skill carries its SDK's complete reference.
- Sendora's hosted MCP server. Through it, your agent reads Sendora's docs,
  sends test mail, follows each message and checks your domains' DNS
  records.

## Install

Claude Code:

```
/plugin marketplace add sendora-se/sendora-plugin
/plugin install sendora@sendora
```

Codex:

```
codex plugin marketplace add sendora-se/sendora-plugin
codex plugin add sendora@sendora
```

Gemini CLI:

```
gemini extensions install https://github.com/sendora-se/sendora-plugin
```

Cursor: clone this repository into Cursor's folder of local plugins, then
run **Developer: Reload Window**.

```
git clone https://github.com/sendora-se/sendora-plugin ~/.cursor/plugins/local/sendora
```

The skills alone, for any agent that reads skills:

```
npx skills add sendora-se/sendora-plugin
```

## Connect

The skills work as soon as they are installed. The MCP server answers once
you approve your agent in Sendora. Start the approval in your agent:

| Agent       | Start the approval                                                   |
| ----------- | -------------------------------------------------------------------- |
| Claude Code | Run `/mcp`, select `plugin:sendora:sendora`, then **Authenticate**.  |
| Codex       | Run `codex mcp login sendora`.                                       |
| Cursor      | Open **Customize** in the sidebar, and connect Sendora's MCP server. |
| Gemini CLI  | Run `/mcp auth sendora`.                                             |

Your browser opens Sendora's approval page. Sign in, tick the servers that
your agent may reach, and approve. A test server allows everything, since it
delivers nothing. On a live server your agent only reads, unless you also
tick the box for changes. [Sendora's MCP guide](https://sendora.se/docs/mcp)
says more.

## Support

Write to support@sendora.se. Sendora writes this repository from its own
sources at each release, so it takes no pull requests.

- [Docs](https://sendora.se/docs)
- [Privacy policy](https://sendorahq.com/privacy)
- [Terms](https://sendorahq.com/terms)

## Licence

MIT, as [LICENSE](LICENSE) says.
