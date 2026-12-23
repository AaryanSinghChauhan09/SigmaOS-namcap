# SigmaOS-namcap

Package checker for SigmaOS, inspired by Arch Linux `namcap`.

## Overview

`sigmaos-namcap` analyzes built packages for common mistakes and policy violations. It checks dependencies, file permissions, scriptlets, and metadata compliance.

## Features

- **Dependency checking**: Verify dependencies are correct and complete
- **File permission checking**: Check for proper file ownership and permissions
- **Scriptlet validation**: Validate install/remove scripts
- **Policy compliance**: Check against packaging policies

## Installation

```bash
./tools-sigmaos.sh install
```

## Commands

`sigmaos-namcap` — Package checker.

- `lint/check/validate`

## What's next

- Declared next milestone: Integration with sigmaos-makepkg
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector & registry
- [SigmaOS-meta](https://github.com/AaryanSinghChauhan09/SigmaOS-meta) — fleet status & agent guide
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — bootable images + installers
- [SigmaOS-makepkg](https://github.com/AaryanSinghChauhan09/SigmaOS-makepkg) — Arch PKGBUILD parser and package-build model — parses PKGBUILD bash-assignment syntax into a validated Pkgbuild struct and renders back deterministically
