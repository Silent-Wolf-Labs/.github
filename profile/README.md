# Silent Wolf Labs

> Quietly building sharp tools.

Silent Wolf Labs is an independent software lab focused on practical open-source tools for developers, systems, networking, automation, and agent workflows.

The projects here may span different problem spaces, but they share the same goal: build focused tools that are useful, understandable, and easy to work with.

## Projects

### Proved network code in Rattle

Experimental projects in [Anthropic's Rattle](https://github.com/anthropics/rattle), a language whose programs build only if they are proved to do what they say. They are unofficial, and not for production use.

- [rattle-gtpu-comparison](https://github.com/Silent-Wolf-Labs/rattle-gtpu-comparison): wraps and unwraps GTP-U, the tunnel that carries user data in 4G and 5G networks.
- [rattle-pcap](https://github.com/Silent-Wolf-Labs/rattle-pcap): reads classic pcap files.
- [swl-rattle](https://github.com/Silent-Wolf-Labs/swl-rattle): a ready-built Rattle compiler for x86-64 Linux, so that you don't have to build it for hours.

### [dependency-upgrade-audit](https://github.com/Silent-Wolf-Labs/dependency-upgrade-audit)

Tools for auditing dependencies and planning safe upgrades.

### [gsmtap-rs](https://github.com/Silent-Wolf-Labs/gsmtap-rs)

A Rust GSMTAP parser and encoder, with a web workbench for watching, relaying and modifying live GSMTAP traffic. It also holds the libosmocore reference harnesses whose recorded C outputs osmocore-rs is tested against. Available on [crates.io](https://crates.io/crates/gsmtap-rs).

### [osmocore-rs](https://github.com/Silent-Wolf-Labs/osmocore-rs)

Idiomatic Rust implementations of selected [libosmocore](https://gitea.osmocom.org/osmocom/libosmocore) functionality: message buffers, bit and encoding utilities, CRC and convolutional coding, timers, finite state machines, rate counters and GSMTAP. Behavior is checked against recorded outputs from the C library. Available on [crates.io](https://crates.io/crates/osmocore-rs).

### [codex-plugins](https://github.com/Silent-Wolf-Labs/codex-plugins)

Plugins and skills for coding-agent workflows. The skills use [Codex](https://github.com/openai/codex) and [Claude Code](https://github.com/anthropics/claude-code), which can be installed from GitHub.

## Follow Along

Watch updates and project videos on the [Silent Wolf Labs YouTube channel](https://www.youtube.com/@SilentWolfLabs).

## Status

Silent Wolf Labs is growing.

Projects range from active development to experiments and early-stage ideas. Expect the organization and repository structure to evolve as new tools are added.

---

**Silent Wolf Labs**
*Quietly building sharp tools.*
