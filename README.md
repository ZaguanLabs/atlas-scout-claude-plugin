# Bit Lantern for Claude Code

Bit Lantern is a local, read-only MCP server that gives Claude Code indexed definitions, exact
source ranges, references, static call relationships, architecture summaries, and bounded edit
impact for source repositories.

This repository contains the inspectable Claude plugin wrapper. The separately installed Bit Lantern runtime remains proprietary software under the Bit Lantern license. Installing the plugin
does not download or install the runtime, run repository code, or send source code to Zaguán Labs.

## Requirements

- Claude Code with plugin support
- A supported Bit Lantern installation whose `bitlantern` executable is on `PATH`
- An unmanaged or organization-approved workstation that permits the Bit Lantern preview

Bit Lantern previews for macOS and Windows do not yet carry Apple or Microsoft publisher
signatures. Review the [installation and platform-safety documentation](https://bit-lantern.dev/docs)
before installing the runtime. Do not weaken operating-system or organization security controls.

## Setup

Install and verify the Bit Lantern runtime first. The supported installer is published at
<https://bit-lantern.dev/install.sh>; signed release metadata, checksums, provenance, and manual
verification guidance are linked from <https://bit-lantern.dev/docs>.

```bash
bitlantern --version
bitlantern doctor --workspace /absolute/path/to/project
```

To install directly from the Zaguán Labs marketplace while the community-directory review is
pending:

```bash
claude plugin marketplace add ZaguanLabs/atlas-scout-claude-plugin --scope user
claude plugin install bitlantern@bitlantern --scope user
```

After directory publication, users can install from Anthropic's automatically available official
marketplace:

```text
/plugin install bitlantern@claude-plugins-official
```

Start a new Claude Code session after installation. Run `/mcp` to confirm that the plugin-provided
`bitlantern` server is connected. Remove or disable any duplicate manually registered Bit Lantern
MCP server so Claude Code starts only one copy.

See [SETUP.md](SETUP.md) for troubleshooting and removal instructions.

## What the plugin provides

- A local `stdio` MCP connection that runs `bitlantern mcp`
- A concise code-navigation skill describing Scout's capabilities and coverage boundaries
- Advisory `SessionStart`, `SubagentStart`, and bounded `UserPromptSubmit` context
- Bounded advisory `PreToolUse` context when `Grep` or Bash `rg`/`grep` searches target code identifiers
- Eager discovery metadata for the three navigation entry points

The startup hook shows an available Bit Lantern update once per release. The background check
fetches signed release metadata. Set `BITLANTERN_UPDATE_CHECK=0` in the environment that
launches Claude Code to disable checks and notices. Set `BITLANTERN_PRO_NOTICE=0` to disable
one-time Pro/trial lifecycle notices.

The `UserPromptSubmit` reminder appears on
the first prompt and every fifth prompt after, only in indexed workspaces and never twice for a turn
that already received the identifier-search notice. The `PreToolUse` hook locally examines the
current `Grep` pattern or Bash command, stays silent for non-identifier searches and unindexed
workspaces, and has a per-session notice limit. The hooks do not inspect conversation history, deny
or approve tools, modify tool calls, or execute repository code. Temporary reminder counters
contain only the sanitized session identifier and are removed by the operating system's normal
temporary storage lifecycle. Bit Lantern's MCP tools are annotated as read-only, non-destructive,
idempotent, and closed-world.

## Free and Pro

Bit Lantern Free is permanent, local, and accountless, exposing 6 core lookup and one-hop tools
(`symbol_schema`, `symbol_search`, `symbol_outline`, `symbol_resolve`, `symbol_references`, and
`semantic_anchor_search`).

**Bit Lantern Pro** uses the same local index and unlocks 8 connected-understanding tools (14
total):

- **`fast_context`** — one-shot ranked file/test shortlist and exact read ranges for broad tasks
- **`edit_impact`** — bounded incoming change impact and likely affected tests
- **`symbol_trace`**, **`symbol_path`**, **`symbol_graph`** — multi-hop call chains, shortest paths, and dependency neighborhoods
- **`symbol_architecture`** — scoped modules, cross-file edges, hotspots, boundaries, and bounded cycles
- **`symbol_related`**, **`symbol_query`** — explainable structural neighbors and structured symbol filtering

Try all 14 tools free for **14 days with no credit card**—and zero reindexing:

```bash
bitlantern license trial
```

Already have Pro? Run `bitlantern license activate`. Start a new Claude Code session afterward so
all 14 tools load. Plans, offline licensing, and perpetual fallback details are at
<https://bit-lantern.dev/pricing>.

## Example prompts

1. *(Free)* `Find the definition of reconcile_workspace and show me its exact source range.`
2. *(Free)* `Which functions call SymbolStore::replace_snapshot, and where are those calls?`
3. *(Pro)* `Trace the static path from the MCP symbol_search handler to the SQLite query.`
4. *(Pro)* `Summarize the indexed module architecture and the strongest cross-module dependencies.`
5. *(Pro)* `Estimate the bounded edit impact of changing this public function and identify likely tests.`

Results are bounded by the languages and relationships present in the local index. Claude should
check the returned health, coverage, trust, and truncation metadata before treating an empty result
as exhaustive.

## Data access

Bit Lantern reads source files in the workspace selected by Claude Code and writes a disposable
SQLite index beneath that workspace. It sends navigation results to Claude Code because that is the
plugin's requested function. Bit Lantern does not transmit source code, repository paths, symbols,
queries, tool calls, editor state, Git remotes, or index metrics to the Bit Lantern licensing
service.

The runtime does not execute repository code, hooks, package scripts, builds, or tests. A Free
installation that has never been activated makes no licensing request. Previously activated
installations may perform asynchronous license refreshes as described in the privacy notice.

## Privacy Policy

The Bit Lantern privacy policy describes local indexing, data sent to the connected coding agent,
optional account and licensing data, storage, retention, third-party processing, and contact
details: <https://bit-lantern.dev/legal/privacy>.

Privacy questions and requests: <release@atlasscout.dev>.

## Support and security

- Documentation: <https://bit-lantern.dev/docs>
- Support: <support@atlasscout.dev>
- Security reports: <support@atlasscout.dev>
- Security process: [SECURITY.md](SECURITY.md)

Do not include proprietary source code, credentials, license tokens, or private repository details
in a public support request.

## Licensing boundary

The Claude plugin wrapper and the Bit Lantern runtime are separate works. The public repository's
license applies only to the plugin wrapper files. The Bit Lantern executable, product source,
documentation shipped with the runtime, and other product materials remain governed by their
separate proprietary terms and EULA.
