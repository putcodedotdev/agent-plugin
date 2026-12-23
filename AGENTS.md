# AGENTS.md

This repo is the Putcode agent plugin: one skill plus an MCP config pointing at `https://putcode.dev/mcp`, with a manifest for each app. The MCP server lives in the main Putcode app (`workers/mcp.ts`).

## Layout

| Path                                 | What it is                                                                           |
| ------------------------------------ | ------------------------------------------------------------------------------------ |
| `plugin.json`                        | Portable Agent Plugins manifest; OpenAI listing and review fields under `extensions.com.openai` |
| `mcp.json`                           | MCP server for OpenAI (`streamable-http`, OAuth with DCR)                            |
| `claude/`                            | The Claude plugin, submitted to Claude's directory: its own `.claude-plugin/plugin.json` and icon, `.mcp.json` (`type: http`), and a copy of the skill. Claude's directory refuses the rest of this repo, so only this folder is submitted |
| `.claude-plugin/marketplace.json`    | Claude Code marketplace; installs `./claude`                                          |
| `skills/putcode/SKILL.md`            | The workflow: find and reuse, save, edit, publish and organize snippets              |
| `skills/putcode/agents/openai.yaml`  | Skill interface and its MCP dependency                                               |
| `server.json`                        | Official MCP Registry entry (`dev.putcode/putcode`), published with `mcp-publisher`  |
| `assets/icon.png`                    | 512×512 listing and composer icon (OpenAI manifest only)                             |

## Rules

- The product is written **Putcode**. It's a library, never a marketplace or store.
- No secrets, hooks, commands, agents or `userConfig`. OpenAI's directory rejects them.
- No `.DS_Store` files, symlinks or submodules.
- The tools describe themselves. The skill teaches the workflow, not tool parameters. When a tool changes on the server, check the skill still matches.
- Keep `SKILL.md` under 300 lines and app-neutral.
- Bump `version` in `plugin.json`, `claude/.claude-plugin/plugin.json` and `metadata.version` in `SKILL.md` together. CI checks they match.
- `claude/skills/putcode/SKILL.md` is a copy of `skills/putcode/SKILL.md` (no symlinks allowed). Copy it after every skill edit; CI checks they're identical.
- Changing the manifest, skill or MCP config needs a new ZIP and another OpenAI review, and a new submission in Claude's developer portal (claude.ai/directory/manage). Tool changes on the server go live after OpenAI's automatic rescan.
- Run `claude plugin validate claude` before submitting to Claude, and submit the `claude` folder.
- OpenAI reads the review test cases (exactly 5 positive, 3 negative), the demo video and the release notes from `plugin.json`. The reviewer account must already hold a snippet called **Primary button** and a collection called **UI kit**, as the test cases expect.
- Reviewer credentials never go in the ZIP; enter them in the OpenAI dashboard's review form. The reviewer account must sign in without an emailed code or MFA.
- Commits are authored only by the maintainer (no AI co-author trailers). This is a public repo.

## MCP Registry

`server.json` is the listing at registry.modelcontextprotocol.io under the namespace `dev.putcode`. The namespace is proved over HTTP: putcode.dev serves the public key at `/.well-known/mcp-registry-auth`. The private key lives outside every repo (for example `~/.config/putcode/mcp-registry-key.pem`); never commit it.

To publish or republish after changing `server.json`, raise its `version` (published versions can't change), then:

```
PK=$(/opt/homebrew/opt/openssl@3/bin/openssl pkey -in ~/.config/putcode/mcp-registry-key.pem -noout -text | grep -A3 "priv:" | tail -n +2 | tr -d ' :\n')
mcp-publisher login http --domain putcode.dev --private-key "$PK"
mcp-publisher publish
```

Tool changes on the server need no republish; the entry only points at the URL. Keep `description` at 100 characters or fewer.

## Package for submission

From a clean checkout of the version you're submitting:

```
git archive --format=zip -o ../putcode-plugin.zip HEAD -- . ':!.github' ':!.claude-plugin' ':!claude' ':!AGENTS.md' ':!LICENSE' ':!README.md' ':!.gitignore' ':!server.json'
```
