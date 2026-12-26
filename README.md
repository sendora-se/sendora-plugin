# Sendora for coding agents

Sendora's plugin helps your coding agent build and debug your Sendora email
integration. It works in Claude Code, Codex, Cursor, Gemini CLI, GitHub
Copilot CLI and Grok Build.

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

GitHub Copilot CLI:

```
copilot plugin marketplace add sendora-se/sendora-plugin
copilot plugin install sendora@sendora
```

Grok Build:

```
grok plugin install sendora-se/sendora-plugin --trust
```

Cursor: clone this repository, `sendora-se/sendora-plugin`, into the folder
`~/.cursor/plugins/local/sendora`, then run **Developer: Reload Window**.

The skills alone, for any agent that reads skills: add them from this
repository, `sendora-se/sendora-plugin`, with the command-line tool from
skills.sh.

## Connect

The skills work as soon as they are installed. The MCP server answers once
you approve your agent in Sendora. Start the approval in your agent:

| Agent              | Start the approval                                                                                             |
| ------------------ | -------------------------------------------------------------------------------------------------------------- |
| Claude Code        | Run `/mcp`, select `plugin:sendora:sendora`, then **Authenticate**.                                            |
| Codex              | Run `codex mcp login sendora`.                                                                                 |
| Cursor             | Open **Customize** in the sidebar, and connect Sendora's MCP server.                                           |
| Gemini CLI         | Run `/mcp auth sendora`.                                                                                       |
| GitHub Copilot CLI | Start `copilot`, and your browser opens.                                                                       |
| Grok Build         | Run `/mcps`, select sendora and press `i`. The approval page then says Cursor, the name that Grok Build gives. |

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
