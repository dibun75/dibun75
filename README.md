# Hi, I'm Arunav

I build developer tools, security tools, mobile apps and games from Norway, under my company [Norevo](https://norevo.io).

## Main product

**[Twinlane](https://twinlane.dev)** runs macOS CI for GitHub Actions on your own Apple silicon, with a fresh virtual machine for each Xcode job. It is in early access.

## Open source

| Project | What it does |
|---|---|
| **[Unworm](https://github.com/dibun75/unworm)** | Shows which developer credentials a package worm could have taken, looks for traces of known worms, and guides you through a safe response. Runs locally on macOS and Linux. [unworm.dev](https://unworm.dev) |
| **[V.I.S.O.R.](https://github.com/dibun75/visor)** | Gives coding agents a local map of your repository, so they open the right files first. Works with Claude Code, Codex, Cursor and other MCP clients. [PyPI](https://pypi.org/project/visor-mcp/) |
| **[ThreatSight](https://github.com/dibun75/threatsight)** | Attacks an AI agent through its real tools and judges it on what it did, not on what it said. |
| **[noresidue](https://github.com/dibun75/noresidue)** | A snapshot-and-reset microVM for Apple silicon that checks its own reset, with a fuzzer built in. [Website](https://dibun75.github.io/noresidue/) |

Try Unworm:

```sh
cargo install unworm
unworm inventory    # lists credential locations, never opens the files
```

## Apps and games

- **[FitFjord](https://fitfjord.com)**: plan gym sessions, log sets and track personal records. [App Store](https://apps.apple.com/app/id6772367814), [Google Play](https://play.google.com/store/apps/details?id=com.mandalsoftware.fitfjord)
- **[Samveis](https://samveis.com)**: a live group map for riders, hikers and cyclists. [App Store](https://apps.apple.com/app/id6768281409), [Google Play](https://play.google.com/store/apps/details?id=com.mandalsoftware.samveis)
- **[Fogline Rally](https://fogline.oddbit.games)**: a new rally stage every day, driven by pace notes. [App Store](https://apps.apple.com/app/id6826381693), [Google Play](https://play.google.com/store/apps/details?id=io.norevo.foglinerally)
- **[Moatlings](https://moatlings.oddbit.games)**: raid toy castles, then build your own. [App Store](https://apps.apple.com/app/id6826543140), [Google Play](https://play.google.com/store/apps/details?id=io.norevo.moatlings)
- **Coldline Ops**: a first-person shooter with offline missions and online play. [App Store](https://apps.apple.com/no/app/coldline-ops-fps-shooter/id6833108068), [Google Play](https://play.google.com/store/apps/details?id=io.norevo.coldlineops)
- **[Oddbit Games](https://oddbit.games)**: my collection of small browser and mobile games.

## Tech stack

| Area | What I use |
|---|---|
| Languages | Rust, Python, TypeScript, Dart, Kotlin, GDScript, C#, C |
| Mobile and web | Flutter, React, React Native, Next.js, Tailwind CSS |
| Backend | Hono, FastAPI, Node.js |
| Data | Cloudflare D1 and R2, SQLite, PostgreSQL |
| Games | Godot, Unity |
| Cloud and delivery | Cloudflare Workers, Pages and Durable Objects, Docker, GitHub Actions, Codemagic |
| AI and developer tools | MCP, Tree-sitter |

Everything else is at [norevo.io](https://norevo.io).
