# Horizon Server

A standalone **Minecraft: Java Edition 26.4.1** server written in Rust. Download it here if you only want an optimized dedicated server — both vanilla Java clients and [Horizon](https://github.com/horizon-rust/horizon) clients can join. Gameplay follows vanilla 26.4.1, verified against the real game by more than 300 parity tests.

[Website](https://playhorizon.dev) · [Docs](https://playhorizon.dev/docs/) · [Horizon](https://github.com/horizon-rust/horizon) · [Mods](https://playhorizon.dev/mods) · [Hosting Guide](https://github.com/horizon-rust/horizon/blob/main/docs/hosting.md)

## Quick install

**Linux / macOS:**

```sh
curl -fsSL https://raw.githubusercontent.com/horizon-rust/horizon/main/packaging/server/install.sh | sh
```

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/horizon-rust/horizon/main/packaging/server/install.ps1 | iex
```

## Where it comes from

This repository holds no source code. The server is built from [horizon-rust/horizon](https://github.com/horizon-rust/horizon) — the same codebase that powers Horizon's singleplayer and LAN worlds:

- **Engine (`horizon-engine`)** — the game run headless (`horizon-client --dedicated`), built without audio or controller support.
- **Supervisor (`horizon-server`)** — the binary you run. Handles `server.toml`, the interactive console, web panel, backups, updates, crash restarts, and a local control API on `127.0.0.1`.

Report bugs and send pull requests to [horizon-rust/horizon](https://github.com/horizon-rust/horizon/issues). For performance work and benchmarks against vanilla and Pumpkin, see [docs/server-next.md](https://github.com/horizon-rust/horizon/blob/main/docs/server-next.md).

## Downloads & releases

**Current downloads:** use the [Horizon releases](https://github.com/horizon-rust/horizon/releases) page:
- **Linux:** `horizon-server-linux-x86_64.tar.gz`
- **macOS & Windows:** the game archive, which also includes `horizon-server`

**Planned:** per-OS server releases published directly on this repository from each Horizon release tag ([horizon#3974](https://github.com/horizon-rust/horizon/issues/3974)). The release workflow will:

1. trigger when `horizon-rust/horizon` publishes a release;
2. download that release's server archives and verify them against its signed `SHA256SUMS`;
3. publish them here unchanged, under the same tag, with the same checksums.

Nothing is rebuilt here, so downloads from either repository are byte-for-byte identical.

## Game files

The server requires vanilla 26.4.1 data prepared from **your own** copy of Minecraft. No Mojang files are redistributed here or downloaded for you. Follow the setup steps in [docs/hosting.md](https://github.com/horizon-rust/horizon/blob/main/docs/hosting.md).

## Accounts

`online_mode = true` is enabled by default, matching vanilla: every player's account is verified with Mojang's services. You can disable it just like on the vanilla server, but an offline server checks no accounts and anyone who can reach it can join under any username — keep offline servers strictly on a LAN or tailnet. See [docs/hosting.md](https://github.com/horizon-rust/horizon/blob/main/docs/hosting.md) ("Before you start") for details.

## License

[MIT](LICENSE), like Horizon.

> Minecraft is a trademark of Mojang Studios. This project is not affiliated with Mojang or Microsoft.
