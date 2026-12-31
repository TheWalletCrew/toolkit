# The Wallet Crew: Apple Wallet and Google Wallet passes from your AI assistant

Create loyalty cards, event tickets and gift cards for Apple Wallet and Google Wallet, and update them on people's phones, by asking Claude, ChatGPT, Copilot, Cursor, VS Code or any other client that supports remote MCP.

This repository holds the public tools of [The Wallet Crew](https://www.thewalletcrew.io/en), a wallet pass platform for retailers, venues and software vendors. The platform connects to the CRM, till, e-commerce or ticketing system already in place.

[Documentation](https://docs.thewalletcrew.io) | [MCP guide](https://docs.thewalletcrew.io/connectors/model-context-protocol-mcp) | [API reference](https://docs.thewalletcrew.io/api-reference) | [Contact](https://www.thewalletcrew.io/en/contact)

## Two MCP servers

| Server | Address | Account needed | What it does |
| --- | --- | --- | --- |
| The Wallet Crew | `https://api.thewalletcrew.io/api/mcp` | Yes | Design pass templates, issue passes, preview them in both wallets, update them, follow activity |
| Documentation | `https://docs.thewalletcrew.io/~gitbook/mcp` | No | Search the public documentation |

No account yet? Start with the documentation server. It is enough for your assistant to answer questions about wallet passes and our API.

## What you can ask

- "Create a loyalty card template with points and a tier, and show me how it looks in both wallets."
- "Add the gate number to this event ticket."
- "Which passes were installed last month?"
- "How do I issue a pass from my own backend with the API?"

Every change is shown as a preview first, and needs your confirmation.

## Install

### Claude Code

The `twc` plugin adds both servers and a set of skills to check a tenant: overview, configuration, access, imports and runtime errors.

```
/plugin marketplace add thewalletcrew/toolkit
/plugin install twc@thewalletcrew
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "thewalletcrew": {
      "type": "http",
      "url": "https://api.thewalletcrew.io/api/mcp"
    },
    "thewalletcrew-docs": {
      "type": "http",
      "url": "https://docs.thewalletcrew.io/~gitbook/mcp"
    }
  }
}
```

### Cursor

Add this to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "thewalletcrew": {
      "url": "https://api.thewalletcrew.io/api/mcp"
    },
    "thewalletcrew-docs": {
      "url": "https://docs.thewalletcrew.io/~gitbook/mcp"
    }
  }
}
```

The first server opens a sign-in page in your browser. The second one needs no account.

### Claude, ChatGPT, Microsoft Copilot and others

Follow the [MCP guide](https://docs.thewalletcrew.io/connectors/model-context-protocol-mcp). You sign in with your admin console account. There is no API key to copy.

The skills are plain `SKILL.md` files. To use them in another tool, copy `plugins/twc/skills/` into the folder that tool reads skills from.

## What is in this repository

| Folder | Contents |
| --- | --- |
| `plugins/twc/` | The `twc` plugin: MCP servers and skills |
| `.cursor-plugin/`, `mcp.json` | The same servers and skills, packaged for Cursor |

## Data and privacy

The plugin runs no code on your machine and stores nothing itself. What it sends and what is kept is described in [`plugins/twc/README.md`](plugins/twc/README.md). See also our [privacy policy](https://www.thewalletcrew.io/en/legales/politique-de-confidentialite), or write to privacy@thewalletcrew.com.

## Contributing

Questions and bug reports are welcome as issues. To test a change locally:

```
claude --plugin-dir ./plugins/twc
```

Each plugin has its own version, following [semantic versioning](https://semver.org). Releases are tagged `<plugin>-v<version>`, with notes from the plugin's `CHANGELOG.md`.

## Support and license

Customers can get help at [support.thewalletcrew.io](https://support.thewalletcrew.io).

[MIT](LICENSE). The licence covers the files in this repository, not the name and logo of The Wallet Crew. It does not give access to the platform.
