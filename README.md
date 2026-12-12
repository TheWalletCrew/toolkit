# The Wallet Crew toolkit

Public tools for building on and operating The Wallet Crew.

| Folder          | Contents                                                      |
| --------------- | ------------------------------------------------------------- |
| `plugins/twc/`  | Skills and MCP servers for working on a tenant        |

SDK and component samples will be added here.

## Install the `twc` plugin

In Claude:

```
/plugin marketplace add thewalletcrew/toolkit
/plugin install twc@thewalletcrew
```

The MCP servers work with any client that supports remote MCP over HTTP. The skills are plain
`SKILL.md` files: copy `plugins/twc/skills/` into the folder your tool reads skills from.

### Work on qa (optional)

The plugin connects to production only. If your tenant also lives on the qa environment, add the qa
server yourself; the skills then default to it. It receives and returns the same data as the
production server, for qa, and installing the plugin never contacts it.

```
claude mcp add --transport http twc-mcp-qa https://api-qa.thewalletcrew.io/api/mcp
```

### Test a change locally

```
claude --plugin-dir ./plugins/twc
```

### Data and privacy

Privacy policy: [thewalletcrew.io](https://www.thewalletcrew.io/en/legales/politique-de-confidentialite),
questions to privacy@thewalletcrew.com. What the plugin sends and keeps is described in
`plugins/twc/README.md`.

## Versions

Each plugin is versioned on its own with [semantic versioning](https://semver.org). A release is
tagged `<plugin>-v<version>` (for example `twc-v1.1.0`) and published under Releases, with the
notes from the plugin's `CHANGELOG.md`. Installed copies update only when the version changes.

Questions and bug reports are welcome as issues.

## License

[MIT](LICENSE). The licence covers the files in this repository, not the name and logo of The
Wallet Crew, and it does not give access to the platform: the MCP servers require an account.

## Support

[support.thewalletcrew.io](https://support.thewalletcrew.io).
