# rockhopper: metapackage generator

[![Docker Pulls](https://badgen.net/docker/pulls/n4jm4/rockhopper?icon=docker)](https://hub.docker.com/r/n4jm4/rockhopper) [![Crate Downloads](https://badgen.net/crates/d/rockhopper?label=crate+downloads&icon=rust)](https://crates.io/crates/rockhopper) [![API Docs](https://badgen.net/static/docs/API/3eca2a?icon=docs.rs)](https://docs.rs/rockhopper/latest/rockhopper/) [![CI/CD](https://badgen.net/github/checks/mcandre/rockhopper?icon=github)](https://github.com/mcandre/rockhopper/actions) [![License](https://badgen.net/static/license/BSD/ab2b29?icon=freebsd)](LICENSE.md) [![AI](https://badgen.net/static/ai/Gemini|hint?color=886fbf&icon=google-gemini)](AI-DECLARATION.md)

```text
  o<  gak! gak!
-/)
 ^^
```

# WARNING

Fragility in the Docker ecosystem has resulted in many basic Linux commands failing. Consequently, this breaks rockhopper package builds.

Recommend switching to [chiri](https://github.com/mcandre/chiri), a pure Rust package builder.

# ABOUT

rockhopper builds packages for a wide variety of platforms.

BYOB (Bring Your Own Binaries).

# EXAMPLES

```console
% cd examples/go

% rockhopper

% tree .rockhopper/artifacts
.rockhopper/artifacts
├── alpine-linux
│   ├── raygun-0.0.1-r1.aarch64.apk
│   └── raygun-0.0.1-r1.x86_64.apk
├── appimage
│   ├── raygun-0.0.1-1-aarch64.AppImage
│   └── raygun-0.0.1-1-x86_64.AppImage
├── fedora
│   ├── raygun-0.0.1-1.aarch64.rpm
│   └── raygun-0.0.1-1.x86_64.rpm
...
```

rockhopper is programming language agnostic. For more programming language samples, see [examples](examples).

# DOWNLOAD

```sh
cargo install rockhopper
```

## Prerequisites

* [cargo](https://doc.rust-lang.org/cargo/)
* [Docker](https://www.docker.com/)

## Postinstall

Register `~/.cargo/bin` to `PATH` environment variable.

For details on tuning rockhopper, see [CONFIGURATION](CONFIGURATION.md).

For details on building from source, see [DEVELOPMENT](DEVELOPMENT.md).

# DOCKER IMAGES

rockhopper delegates package generation to a series of curated Docker images. Each image is provisioned with the essential tools needed to build your packages.

## Stock Images

[Docker Hub](https://hub.docker.com/r/n4jm4/rockhopper)

| Docker Tag   | Package  |
| ------------ | -------- |
| alpine-linux | apk      |
| appimage     | appimage |
| fedora       | rpm      |
| freebsd      | pkg      |
| gentoo       | gpkg.tar |
| macos        | pkg      |
| netbsd       | tgz      |
| openbsd      | tgz      |
| tarball      | tgz      |
| ubuntu       | deb      |
| windows      | msi      |

Image Pattern: `n4jm4/rockhopper:<tag>`

Multiplatform images also available. Supported platforms may vary by distro. Version pin tag aliases are also available, of the form:

`[<rockhopper-version>-]<distro>[-<release-nickname]`

We target one predominant operating system (e.g. Ubuntu) for a package manager type (e.g. apt). Some packages may interoperate with similar operating systems (e.g. Debian, Linux Mint, Pop!_OS, Raspberry Pi OS, WSL, et. al.) When in doubt, create a custom image for your specific platform.

For information on developing custom rockhopper images, see the [rocklets interface](ROCKLETS.md).

# TIPS

Fully static [Go](https://go.dev/)/[musl](https://musl.libc.org/) binaries tend to improve portability for compiled applications.

Lost? Try [Raspberry Pi for Dummies](https://www.amazon.com/Raspberry-Pi-Dummies-Sean-McManus/dp/1119796822/). *We all gotta start somewhere.*

A dream of impossible colors... Let's make vendor lock a thing of the past.

```text
  -< zzZ... *as if!* zzZ...
,/)
 ^^
```

# RESOURCES

Prior art, personal plugs, and tools for developing portable applications (including non-Rust projects)!

* [alien](https://joeyh.name/code/alien/) - an OS package converter
* [apple-platform-rs](https://github.com/indygreg/apple-platform-rs), [bomutils](https://github.com/hogliux/bomutils), [stuckliste](https://github.com/igankevich/stuckliste) - Apple Bom format research
* [cargo](https://doc.rust-lang.org/cargo/) - a crossplatform package manager for Rust projects
* [Docker](https://www.docker.com/) - a package manager for containers
* [fpm](https://github.com/jordansissel/fpm) - an older, host native package generator
* [go mod](https://go.dev/doc/modules/gomod-ref) - a crossplatform package manager for Go applications
* [goreleaser](https://goreleaser.com/) - a crossplatform binary & package generator
* [mcandre/chiri](https://github.com/mcandre/chiri) - a pure Rust package generator
* [mcandre/crit](https://github.com/mcandre/crit) - an automated Rust multiplatform compiler
* [mcandre/curlgen](https://mcandre.github.io/curlgen/) - a curl install command generator
* [mcandre/tuco](https://github.com/mcandre/tuco) - an automated Go multiplatform compiler
* [n4jm4/raspberry-pi-os](https://hub.docker.com/r/n4jm4/raspberry-pi-os) - a Docker base image for Raspberry Pi OS
* [msitools](https://gitlab.gnome.org/GNOME/msitools) - a Linux framework for generating Windows MSI packages
* [tree](https://en.wikipedia.org/wiki/Tree_(command)) - recursive directory browser
* [UTM](https://mac.getutm.app/) - a macOS emulator with support for NetBSD and other operating systems
* [xgo](https://github.com/techknowlogick/xgo) - an automated cGo multiplatform compiler

🐧
