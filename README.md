# homebrew-tap

Homebrew casks that allow installation of galaxy tools through the [Homebrew](https://brew.sh/) package manager.

## Installation

Install a single tool, using any cask name from the table below:

```sh
brew install --cask galaxy-io/tap/filament
```

Or install all of them at once:

```sh
brew install --cask galaxy-io/tap/{filament,alchemy,tempo,gnat,sparktop}
```

## Casks

| Repository | Cask | Description |
| ---------- | ---- | ----------- |
| [filament](https://github.com/galaxy-io/filament) | [cask](Casks/filament.rb) | Pluggable data replication with checkpointing, batching, and integrity events |
| [alchemy](https://github.com/galaxy-io/alchemy) | [cask](Casks/alchemy.rb) | Runtime for fast, isolated, strongly typed compute functions |
| [latchkey](https://github.com/galaxy-io/latchkey) | [cask](Casks/latchkey.rb) | Plug-and-play roles, groups and bindings for ConnectRPC services |
| [tempo](https://github.com/galaxy-io/tempo) | [cask](Casks/tempo.rb) | Keyboard-driven terminal client for inspecting and controlling Temporal workflows |
| [gnat](https://github.com/galaxy-io/gnat) | [cask](Casks/gnat.rb) | Keyboard-driven terminal client for managing and monitoring NATS JetStream |
| [sparktop](https://github.com/galaxy-io/sparktop) | [cask](Casks/sparktop.rb) | Live per-node GPU, host, and vLLM stats for DGX Spark clusters, in your terminal |

## Documentation

`brew help`, `man brew` or check [Homebrew's documentation](https://docs.brew.sh/).
