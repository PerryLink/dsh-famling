# dsh-famling

[![npm version](https://img.shields.io/npm/v/dsh-famling?style=flat-square&labelColor=2B3245&color=CB3837)](https://www.npmjs.com/package/dsh-famling)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-3366CC?style=flat-square&labelColor=2B3245)](LICENSE)
[![dshfind downloads](https://dshfind.com/api/badge/PerryLink/dsh-famling?metric=downloads)](https://dshfind.com/plugins/PerryLink/dsh-famling?ref=badge)

[简体中文](README.md) · [English](README-en.md)

**Famling sidebar mini pet for DSH: pixel animations (Tinglan/cat/dog), zero-button UI, context menu, chat personas, role content center, low-disturb settings, and third-party pack contract (research-only usage declaration).**

<!-- automd:compat -->
> Compatibility: DSH `>=0.3.0-rc.4 <0.4.0-0 || >=0.4.0-alpha.1 <0.5.0-0` · Node `>=24.9.0 <25 || >=26.13.1` · License `Apache-2.0`
<!-- /automd:compat -->

> Community plugin maintained by PerryLink (not affiliated with DeepSeek).

## Quick Start

1. Install in your DSH profile:

```bash
dsh plugin --profile <name> add dsh-famling
```

2. Verify the plugin is mounted:

```bash
# macOS / Linux
dsh --profile <name> --dump-config | grep -A4 'perrylink-famling'
# Windows PowerShell
dsh --profile <name> --dump-config | Select-String 'perrylink-famling' -Context 0,4
```

3. Uninstall anytime:

```bash
dsh plugin --profile <name> remove dsh-famling
```

### Try this first after install

> Use dsh-famling to run a quick dry-run check on my current workspace and summarize the results.

### Install from DSH Desktop Marketplace

Browse all PerryLink plugins inside DSH Desktop: **Marketplace -> Sources -> Add Source -> paste** `https://perrylink-dsh-catalog.perrylink.workers.dev/catalog-source.json` **-> Select**. Installation still goes through npm identity verification and your confirmation.

## Capabilities

- **Declared Capabilities**: `tools:register`
- **DSH 0.4.0-rc.1 Ready**: Uses Cordis 4.x lifecycle management, cancellation propagation, and strict schema validation.

## Permissions & Security Boundary

- **Declared Capabilities**: `tools:register`
- **Local-First Execution**: Runs inside your local DeepSeek Harness runtime with zero telemetry sent to PerryLink.
- **Compatibility**: DeepSeek Harness `>=0.3.0-rc.4 <0.4.0-0 || >=0.4.0-alpha.1 <0.5.0-0`, Node.js `>=24.9.0 <25 || >=26.13.1`.

## Development & License

```bash
pnpm install
pnpm test
```

Released under the Apache-2.0 License.
