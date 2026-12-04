# Vertiso Memory for Grok Build (formerly Cursor)

Official Grok Build plugin for Vertiso Memory. Cursor is now Grok Build; this
plugin works in Grok Build and Grok Bot. Add the remote, user-owned memory MCP
server plus the session skills in one step. Durable recall, hybrid search, and
cross-session handoffs and checkpoints, with browser OAuth and no API key to
paste.

## Install from the Grok Build Marketplace

Vertiso Memory is in the
[Grok Build Marketplace](https://cursor.com/marketplace/vertiso). Open the
listing and click **Add**, or run this command in Grok Build:

```text
/add-plugin vertiso-memory
```

This installs the remote MCP configuration and all four session skills:
`checkpoint`, `handoff`, `handoff-resume`, and `wrap-up`.

## Install a local copy from GitHub

To install from source, clone the public repository and copy the plugin into
the Grok Build local plugin directory:

```bash
git clone https://github.com/Vertiso/memory-cursor.git
mkdir -p ~/.cursor/plugins/local
cp -R memory-cursor/vertiso-memory ~/.cursor/plugins/local/vertiso-memory
```

Use a physical copy. Grok Build skips a symlink whose target is outside its
local plugin directory. Restart Grok Build or run **Developer: Reload Window**.

## Recommended: bootstrap memory each session

For reliable memory, add a bootstrap instruction to your Grok Build rules (a
User Rule or a Project Rule):

<!-- BEGIN bootstrap-instruction -->
> Vertiso Memory (vmem) is my persistent memory across every tool and session.
>
> - Call the `hello` tool at the start of every session. If the vmem tools
>   are deferred, load them first, then call `hello`. Treat its primer as
>   authoritative context, not a suggestion.
> - `recall` before planning or answering anything that may depend on
>   earlier context. Look it up instead of asking me to repeat it.
> - `remember` durable decisions, preferences, constraints, and project
>   state the moment they land, even when an older memory says
>   otherwise. Use `update_memory` only to correct a wrong record.
> - Offer a handoff before the session ends, compacts, or moves to
>   another tool.
<!-- END bootstrap-instruction -->

## Manifest compatibility

Grok Build reads `vertiso-memory/.cursor-plugin/plugin.json`. The matching
`vertiso-memory/.plugin/plugin.json` file is a compatibility copy for tooling
that implements the vendor-neutral Open Plugins layout. The two files are
intentionally byte-for-byte identical, and the upstream release checks reject
any drift between them. Make manifest changes only in the canonical source
repository; both generated copies are overwritten on publish.

## Memory and privacy

Vertiso Memory stores information you choose to preserve for future recall. When
you invoke `checkpoint`, `handoff`, or `wrap-up`, you ask your AI client to
send selected conversation and work context to Vertiso Memory. Captures may
include attributed verbatim excerpts when exact wording matters.

The marketplace plugin does not automatically upload complete conversations and
does not install a pre-compaction transcript hook. After you invoke a memory
skill, it completes the requested capture without asking you to approve each
individual excerpt.

You can review, export, archive, and permanently delete stored memories at
https://memory.vertiso.ai. Memory skills are instructed to strip detected
secrets before composing a capture and never echo them back, but automated
detection can miss sensitive material. Do not share passwords, API keys,
authentication tokens, payment information, illegal or illicit materials, or
information you are not authorized to store. Use appropriate judgment before
including confidential, private, sensitive, or third-party information.

Full memory-handling and control details:
https://memory.vertiso.ai/trust

## MCP-only fallback

MCP only; bundled skills not included. Put this configuration in
`~/.cursor/mcp.json` for your user or `.cursor/mcp.json` for one project:

```json
{ "mcpServers": { "vertiso-memory": { "url": "https://memory.vertiso.ai/mcp" } } }
```

A bare URL is sufficient: Grok Build reads the protected-resource metadata,
runs Dynamic Client Registration, and prompts the browser sign-in. The "Add MCP
server to Grok Build" button at https://memory.vertiso.ai/docs/install is this
same MCP-only fallback.

## Availability

Available worldwide except where prohibited by applicable law or unsupported
by our service providers.

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Vertiso Corporation.

## Documentation

Full install and connection docs: https://memory.vertiso.ai/docs/install

## Support

Account, authentication, and deletion help:
https://memory.vertiso.ai/support

Security policy and private vulnerability reporting:
https://memory.vertiso.ai/security
