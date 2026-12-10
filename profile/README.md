![poster](https://github.com/tik-choco/.github-private/assets/38463346/e5dd50b9-a776-49ef-aefa-dea80025f84c)

# tik-choco

Serverless peer-to-peer apps and tools built on [MistLib](https://github.com/tik-choco-lab/mistlib). Everything here is open source and **beta or experimental**. Check the README of each repository before you depend on it.

English · [日本語](#日本語)

**Two organizations, one family:**

| Organization | Holds | Start with |
| --- | --- | --- |
| [tik-choco-lab](https://github.com/tik-choco-lab) | Libraries for developers: the MistLib P2P engine and its SDKs (`mistlib`, `mistlib-web`, `mistai`, `mistlib-mcp`, `mistvault`, `mistsign`, Unity) | [tik-choco-lab profile](https://github.com/tik-choco-lab): which library to use, tutorial, test results |
| **tik-choco** (this one) | The `mistl` daemon and CLI, the `mistseed` app foundation, and the TC apps built on them | The tables below |

Articles about P2P and AI agents: [tik-choco.com](https://tik-choco.com/en/) ([llms.txt](https://tik-choco.com/llms.txt)).

## Which one do I need?

| You want to… | Use |
| --- | --- |
| Add P2P messaging, storage or media to your own app | [mistlib](https://github.com/tik-choco-lab/mistlib) (tik-choco-lab) |
| Build a browser app that shares identity, rooms and AI settings with the TC apps | [mistseed](https://github.com/tik-choco/mistseed) + mistlib-web |
| Keep files, chat history, tunnels, screen shares and AI models online without running a server, from a CLI | [mistl](https://github.com/tik-choco/mistl) |
| Let an AI agent call tools in a browser app, or share LLMs between devices | [mistl](https://github.com/tik-choco/mistl) MCP gateway and AI network |
| Sign files with the same `did:key` identity | [mistsign](https://github.com/tik-choco/tc-sign) (repository `tc-sign`), or `mistl sign` if mistl is installed |
| Just use an app | [TC Home](https://tik-choco.github.io/tc-home/) lists them; see [Apps](#apps) |

## Foundation and tools

| Repository | Role | Built on | Release |
| --- | --- | --- | --- |
| [mistl](https://github.com/tik-choco/mistl) | One Rust daemon + CLI for the ecosystem: identity, content-addressed storage, chat relay, tunnels, screen share, AI network, MCP gateway, web dashboard | mistlib (native) | [![mistl](https://img.shields.io/github/v/release/tik-choco/mistl?include_prereleases&label=)](https://github.com/tik-choco/mistl/releases) |
| [mistseed](https://github.com/tik-choco/mistseed) | Headless TypeScript foundation for TC browser apps: one shared node per page, shared discovery, same-origin bus, `did:key` identity, peer proofs | mistlib-web, mistai | [![npm](https://img.shields.io/npm/v/@tik-choco/mistseed?label=)](https://www.npmjs.com/package/@tik-choco/mistseed) |
| [tc-sign (mistsign)](https://github.com/tik-choco/tc-sign) | Go CLI for detached Ed25519 file signatures (`.tcsig`), with mistl DID delegation | — | source |
| [mistan](https://github.com/tik-choco/mistan) | Terminal AI agent that runs `mistl` commands from natural language | mistl | source |
| [tc-registry](https://github.com/tik-choco/tc-registry) | JSON app catalog ([`apps.json`](https://github.com/tik-choco/tc-registry/blob/main/apps.json)) read by TC Home; add apps through an issue | — | — |
| [furu](https://github.com/tik-choco/furu) | Go CLI that runs a coding agent as orchestrator and delegates work to other agent CLIs over MCP (development tooling, not P2P) | — | source |

## Use it from an AI agent or a script

No UI clicks are needed for these:

| Task | How | Docs |
| --- | --- | --- |
| Run and control the daemon, store and fetch files by CID, open tunnels, relay streams | `mistl` CLI (`mistl status`, `mistl store put`, `mistl tunnel serve`, …) | [CLI reference](https://github.com/tik-choco/mistl/blob/develop/docs/cli.md) |
| Call tools exposed by a paired TC browser app | `mistl mcp` — stdio MCP gateway. Pairing and tool approval are done once with `mistl mcp pair`; grants are read-only unless you pass `--write` | [MCP gateway](https://github.com/tik-choco/mistl/blob/develop/docs/mcp.md) |
| Use LLMs shared on the P2P AI network | `mistl ai serve start` → OpenAI-compatible API on `http://127.0.0.1:6478/v1` | [AI configuration](https://github.com/tik-choco/mistl/blob/develop/docs/ai-config.md) |
| Integrate membership, billing or grants over HTTP | mistl Service API | [Service API](https://github.com/tik-choco/mistl/blob/develop/docs/service-api.md) |
| Sign and verify files | `mistsign sign` / `mistsign verify`, or `mistl sign` | [tc-sign README](https://github.com/tik-choco/tc-sign) |
| Stream a JSONL log to paired browsers | `tc-livetail` Rust CLI | [tc-livetail](https://github.com/tik-choco/tc-livetail) |
| Keep a tc-chat room archived while no browser is open | tc-chat Rust bot CLI | [tc-chat cli/](https://github.com/tik-choco/tc-chat/tree/main/cli) |

Apps marked **MCP** below register their tools with [mistlib-mcp](https://github.com/tik-choco-lab/mistlib-mcp), so an agent can reach them through `mistl mcp` once the app is open and paired. To expose your own browser app the same way, see mistlib-mcp.

## Apps

All are browser apps (Preact + TypeScript) that keep data in the browser and connect peers with mistlib, unless noted. Most AI features use your own OpenAI-compatible endpoint or the mistl AI network.

| App | What it does | Agent access | Open |
| --- | --- | --- | --- |
| [TC Home](https://github.com/tik-choco/tc-home) | Start page and app launcher | | [open](https://tik-choco.github.io/tc-home/) |
| [TC Chat](https://github.com/tik-choco/tc-chat) | P2P chat with signed messages | CLI bot | [open](https://tik-choco.github.io/tc-chat/) |
| [TC Storage](https://github.com/tik-choco/tc-storage) | Local-first file drive with P2P sharing and sync | mistl storage (compatible CIDs) | [open](https://tik-choco.github.io/tc-storage/) |
| [TC Note](https://github.com/tik-choco/tc-note) | Notes | MCP | [open](https://tik-choco.github.io/tc-note/) |
| [TC Books](https://github.com/tik-choco/tc-books) | Double-entry household bookkeeping | MCP | [open](https://tik-choco.github.io/tc-books/) |
| [TC Translate](https://github.com/tik-choco/tc-translate) | Translation with an LLM | MCP | [open](https://tik-choco.github.io/tc-translate/) |
| [TC Lingo](https://github.com/tik-choco/tc-lingo) | Language practice: write, get AI feedback, retry | MCP | [open](https://tik-choco.github.io/tc-lingo/) |
| [TC News](https://github.com/tik-choco/tc-news) | RSS → LLM-written articles shared in P2P rooms | MCP | [open](https://tik-choco.github.io/tc-news/) |
| [TC Guild](https://github.com/tik-choco/tc-guild) | P2P marketplace for AI models with signed agreements | MCP | [open](https://app.tik-choco.com/guild/) |
| [TC Presenter](https://github.com/tik-choco/tc-presenter) | Generate and auto-narrate slide decks | | [open](https://tik-choco.github.io/tc-presenter/) |
| [TC Meeting](https://github.com/tik-choco/tc-meeting) | Record, transcribe and summarize meetings | | [open](https://tik-choco.github.io/tc-meeting/) |
| [TC Papers](https://github.com/tik-choco/tc-papers) | Read and review research papers | | [open](https://tik-choco.github.io/tc-papers/) |
| [TC PDF Viewer](https://github.com/tik-choco/tc-pdf-viewer) | PDF viewer with AI explanation and translation | | [open](https://tik-choco.github.io/tc-pdf-viewer/) |
| [TC Town](https://github.com/tik-choco/tc-town) | Talk with VRM characters | | [open](https://tik-choco.github.io/tc-town/) |
| [TC Space](https://github.com/tik-choco/tc-space) | P2P metaverse | | [open](https://tik-choco.github.io/tc-space/) |
| [tc-travel](https://github.com/tik-choco/tc-travel) | Record meetups and travels, share photos P2P | | [open](https://tik-choco.github.io/tc-travel/) |
| [TC Avatar](https://github.com/tik-choco/tc-vrm-viewer) | VRM / VRMA viewer | | [open](https://tik-choco.github.io/tc-vrm-viewer/) |
| [TC DB](https://github.com/tik-choco/tc-web-db) | Browse and edit SQL, CSV and SQLite data | | [open](https://tik-choco.github.io/tc-web-db/) |
| [tc-livetail](https://github.com/tik-choco/tc-livetail) | Live, end-to-end encrypted view of JSONL event logs | CLI | [open](https://tik-choco.github.io/tc-livetail/) |
| [TC Jukebox](https://github.com/tik-choco/tc-jukebox) | Chromium extension: swap music recommendations with similar peers | | [releases](https://github.com/tik-choco/tc-jukebox/releases) |
| [tc-mocap](https://github.com/tik-choco/tc-mocap) | Camera motion capture for VR (Rust desktop + phone web) | | [sample](https://tik-choco.github.io/tc-mocap/) |
| [tc-npc](https://github.com/tik-choco/tc-npc) | Single-binary AI NPC (chat, memory, speech, VRChat avatar) | CLI / local web UI | source |
| [tc-minecraft](https://github.com/tik-choco/tc-minecraft) | Play on your own Minecraft Java server without opening ports, via the mistl tunnel (unofficial, untested end to end) | CLI | source |

**Versions:** apps pin their own mistlib version, and peers on different mistlib versions cannot talk to each other. Check `package.json` in each repository before connecting apps across devices.

Questions and bug reports: open an issue in the repository concerned.

## 日本語

[MistLib](https://github.com/tik-choco-lab/mistlib) 上に作った、サーバー不要の P2P アプリとツールです。すべてオープンソースで、**ベータ版または試験版**です。

- **開発者向けライブラリ**（mistlib、mistlib-web、mistai、mistlib-mcp、mistvault、mistsign、Unity）は [tik-choco-lab](https://github.com/tik-choco-lab) にあります。
- **このOrganization** には、常駐デーモンと CLI の [mistl](https://github.com/tik-choco/mistl)、ブラウザアプリの基盤 [mistseed](https://github.com/tik-choco/mistseed)、それらを使った TC アプリがあります。

AI エージェントやスクリプトから UI を操作せずに使うには:

- **mistl CLI**: デーモン、CID によるファイル保存、トンネル、配信を操作します（[CLI リファレンス](https://github.com/tik-choco/mistl/blob/develop/docs/cli.md)）。
- **`mistl mcp`**: ペアリングした TC ブラウザアプリのツールを MCP（stdio）で呼び出します。上の表で **MCP** と書いたアプリが対応しています。初回だけ `mistl mcp pair` でペアリングとツールの承認をします。既定は読み取り専用です（[MCP ゲートウェイ](https://github.com/tik-choco/mistl/blob/develop/docs/mcp.md)）。
- **`mistl ai serve start`**: P2P の AI ネットワークで共有された LLM を、OpenAI 互換 API（`http://127.0.0.1:6478/v1`）として使えます。
- **mistsign**（リポジトリ `tc-sign`）: ファイルに署名し、検証します。

アプリはそれぞれ mistlib の版を固定しています。版の違うピア同士は通信できません。アプリ一覧は [TC Home](https://tik-choco.github.io/tc-home/) で見られます。
