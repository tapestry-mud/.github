<p align="center">
  <img src="https://raw.githubusercontent.com/tapestry-mud/.github/master/assets/logo.png" width="200" alt="Tapestry logo">
</p>

<h3 align="center">A modular MUD engine where the engine provides the platform and content packs provide the game.</h3>

<p align="center">
  Think Minecraft's relationship to mods: the engine is the canvas, packs are the paint.<br>
  A server operator loads the packs they want and gets a unique MUD.<br>
  A content creator builds a pack and shares it with the community.
</p>

---

## Repositories

| Repo | Description |
|------|-------------|
| [tapestry](https://github.com/tapestry-mud/tapestry) | The engine -- C#/.NET 10, telnet + WebSocket server, GMCP, OpenTelemetry, React web client |
| [tapestry-cli](https://github.com/tapestry-mud/tapestry-cli) | CLI tool -- create, manage, and publish content packs |
| [tapestry-registry](https://github.com/tapestry-mud/tapestry-registry) | Package registry server at registry.tapestryengine.com |

## Tech Stack

![C#](https://img.shields.io/badge/c%23-%23239120.svg?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Node.js](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white)

## Quick Start

```bash
# Install the CLI
npm install -g @tapestry-mud/cli

# Create a new game project
mkdir my-game && cd my-game
tapestry init

# Install packs and start the engine
tapestry install
tapestry engine install
tapestry start
```

Then connect with any telnet client to `localhost:4000`, or open the web client in your browser.

## What Makes Tapestry Different

- **Zero hardcoded game logic** -- the engine provides systems (entities, rooms, combat, progression, events), packs provide the game
- **YAML + JavaScript** -- build an entire game without touching C#
- **Stackable packs** -- your cyberpunk pack and someone's fantasy pack can coexist on the same server
- **Override anything** -- a pack can replace commands, redefine equipment slots, or add new stat types
- **37 scripting API modules** with full engine access from JavaScript
- **Modern tooling** -- OpenTelemetry observability, browser client with GMCP, package registry

## Contributing

Every repo accepts pull requests against `master`. See each repo's CONTRIBUTING.md for setup instructions.

## License

All public repositories are licensed under [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.en.html).
