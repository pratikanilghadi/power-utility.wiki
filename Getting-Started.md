# Getting Started

## Prerequisites

- Linux-based OS (Ubuntu, Arch, Fedora, etc.)
- Rust (latest stable version)
- Cargo

Install Rust:
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```
Verify installation:
```
rustc --version
cargo --version
```
---

## Build From Source
```
git clone https://github.com/pratikanilghadi/power-utility
cd <project-folder>
cargo build --release
```
The binary will be located at:

target/release/<binary-name>