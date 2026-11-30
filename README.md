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
