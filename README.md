# app-rust-zephyr

## Overview

The NUCLEO-F767ZI demo application in Rust on Zephyr RTOS, with a thin C layer for drivers the Rust bindings do not cover. It runs under the A/B bootloader.

## How it fits

![How app-rust-zephyr fits in](docs/diagrams/system.drawio.svg)

It runs under `bootloader`, whose tools sign and upload the image, and `bootloader-gui` clones, builds and flashes it. `validation-gui` can also control the demo over HWLINK; the two desktop tool links are not drawn.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
