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

## Usage

```bash
# Check a package
sigmaos-namcap /path/to/package.pkg.tar.zst

# Check with verbose output
sigmaos-namcap -v /path/to/package.pkg.tar.zst

# Check specific rules
sigmaos-namcap --rules deps,scripts /path/to/package.pkg.tar.zst
```

## Checks Performed

- **Dependencies**: Missing or unnecessary dependencies
- **Permissions**: Incorrect file ownership or permissions
- **Scripts**: Invalid install/remove scriptlets
- **Files**: Forbidden files or directories
- **Metadata**: Missing or incorrect package metadata

## See Also

- [SigmaOS-makepkg](https://github.com/AaryanSinghChauhan09/SigmaOS-makepkg) - Package builder
- [SigmaOS-pacman-contrib](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman-contrib) - pacman-contrib utilities
- [SigmaOS-pkg-solver](https://github.com/AaryanSinghChauhan09/SigmaOS-pkg-solver) - Package solver
