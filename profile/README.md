<div align="center">
  <h1>Remade With Rust</h1>
  <p>Built by <a href="https://mata.network">@matanetwork</a> to power an internet owned by you</p>
</div>

<p align="center">
  <a href="https://github.com/Remade-With-Rust"><img src="https://img.shields.io/badge/Organization-Remade--With--Rust-orange?style=for-the-badge&logo=github" alt="Org Badge"></a>
  <img src="https://img.shields.io/badge/Built%20With-Rust-black?style=for-the-badge&logo=rust" alt="Built with Rust">
  <img src="https://img.shields.io/badge/Ecosystem-Local--First-blue?style=for-the-badge" alt="Local-First Focus">
</p>

---

## Core Mission

Remake the internet in Rust and eliminate an entire network attack surface.

Media. Mind. Memory. Identity. Edge. Trust. AI. Robotics. Everything.

<a href="https://remadewithrust.com">remadewithrust.com</a>

---

## In The Wild with 1,594,308 Active Installs

> [MATA Network](https://mata.network) runs Disco Party, a sovereign distributed cloud and digital freedom
> toolkit that gives people ownership of, and access to, their own data.

> [DLDeploy.com](https://DLDEPLOY.COM) uses over a dozen Remade With Rust tools to provide browser-based
> AI, and deploys the full rusty_esp portfolio for C-free Espressif firmware on ESP32.

> [RAG Converter](https://ragconverter.com) is a browser-based, fully local AI tool that uses Mercury and Carmenta to convert
> business documents to RAG data in real time. Its API makes email, PDFs, images and video available to AI.

> Your AI can build the new internet with our <a href="https://github.com/Remade-With-Rust/building-the-new-internet">AI skills for Rust</a>: the same playbook our own codebases follow.

---

## Key Projects

### [FFmpeg_rs](https://github.com/Remade-With-Rust/remade_ffmpeg_rs)
> **A memory-safe, ground-up Rust rebuild of FFmpeg: the same `ffmpeg` / `ffprobe` commands, or the same engine as a library.**

* **Coverage:** decode, encode, transcode, mux and probe audio, video and images. A reimplementation, not a fork; none of FFmpeg's code is used.
* **Conformance:** VP9 315/315 libvpx vectors and HEVC 147/147 JCT-VC streams bit-exact; H.264 35/35 bit-exact; MP3 bit-exact against FFmpeg; AAC within 1 LSB on all 83 non-USAC ISO streams. Decoders are fuzzed and fed damaged files in CI.
* **Speed:** AAC encode 3.2–7.9× and PNG decode 2.6–2.9× faster than FFmpeg; Opus encode 1.5–1.6× faster than libopus at quality parity. Every speed-up is gated against the code it replaces.
* **Codecs on crates.io:** [`rusty_h265`](https://crates.io/crates/rusty_h265), [`rusty_vp9`](https://crates.io/crates/rusty_vp9), [`rusty_aac`](https://crates.io/crates/rusty_aac), [`rusty_mp3`](https://crates.io/crates/rusty_mp3), [`rusty-opus`](https://crates.io/crates/rusty-opus), [`rusty_flac`](https://crates.io/crates/rusty_flac), [`rusty_webp`](https://crates.io/crates/rusty_webp), [`rusty_gif`](https://crates.io/crates/rusty_gif) and more.
* **License:** Apache-2.0, no copyleft anywhere in the tree.

### [rusty_nvenc](https://github.com/Remade-With-Rust/remade_ffmpeg_rs/tree/main/crates/rusty_nvenc) (GPU encoding)
> **NVIDIA NVENC hardware encoding from pure Rust: no C headers, no `bindgen`, no `-sys` crate, no C toolchain.**

* **Codecs:** H.264, HEVC (Main and Main 10) and AV1 (8- and 10-bit), on Linux.
* **Compliance:** byte-identical to FFmpeg's `h264_nvenc`, `hevc_nvenc` and `av1_nvenc` on 42/42, 46/46 and 53/53 streams. Every driver failure is a typed error, never a panic.
* **Speed:** 1.27–1.41× faster than FFmpeg at 1080p with 34–45% less CPU, from the same NVIDIA silicon.
* **License:** Apache-2.0. On [crates.io](https://crates.io/crates/rusty_nvenc).

### [FFAI](https://github.com/Remade-With-Rust/ffai)
> **A pure-Rust, local-first equivalent of FFmpeg built for AI media pipelines.**

* **Focus:** encoding, decoding and transforming media for AI workloads, memory-safe and free of C dependencies. Pre-release.

### [Janus: rusty_esp, ESP32 remade in Rust](https://github.com/Remade-With-Rust/rusty_esp_arduino)
> **The Espressif ESP32 / Arduino portfolio remade as memory-safe Rust packages, so a home's devices belong to its home computer, not to a vendor cloud.**

* **Packages:** nine, with one dependency direction: [`core`](https://github.com/Remade-With-Rust/rusty_esp_core), [`dsp`](https://github.com/Remade-With-Rust/rusty_esp_dsp), [`image`](https://github.com/Remade-With-Rust/rusty_esp_image), [`video`](https://github.com/Remade-With-Rust/rusty_esp_video), [`audio`](https://github.com/Remade-With-Rust/rusty_esp_audio), [`signal`](https://github.com/Remade-With-Rust/rusty_esp_signal), [`mid`](https://github.com/Remade-With-Rust/rusty_esp_mid), [`iroh`](https://github.com/Remade-With-Rust/rusty_esp_iroh) and [`arduino`](https://github.com/Remade-With-Rust/rusty_esp_arduino). Pure Rust, no C in the application image.
* **MATA Home Computer:** a device mints its own `did:mata`, keeps the key in encrypted NVS, and is adopted by a signed grant. No vendor cloud, no claiming service, no account.
* **License:** MIT / Apache-2.0. Version 0.1 is on [crates.io](https://crates.io/search?q=rusty_esp).

### [Kairos: rusty_rtos, FreeRTOS remade in Rust](https://github.com/Remade-With-Rust/kairos)
> **FreeRTOS remade in Rust, proved line by line against the C kernel's own execution trace.**

* **Scope:** the scheduler and its IPC (tasks, queues, semaphores, priority-inheriting mutexes, timers, event groups, stream buffers) as a pure state machine over a `Port` seam. Generational handles, never pointers.
* **MATA Home Computer:** the bare-metal half. A sensor too small for ESP-IDF runs the Janus `no_std` packages on Kairos behind an iroh bridge, and still has a DID, signed frames and an owner.
* **License:** MIT / Apache-2.0. On [crates.io](https://crates.io/search?q=rusty_rtos).

### [MID: MATA sovereign identity](https://github.com/Remade-With-Rust/mid)
> **Permissionless, self-issued digital identity and single sign-on for Rust.**

* **Focus:** sign-in tokens are verified locally, with no infrastructure calls.
* **License:** MIT / Apache-2.0.

### [SpaceDB: MATA distributed database](https://github.com/Remade-With-Rust/spacedb)
> **A local-first, CRDT-native, mesh-replicated database built for a world without data centers.**

* **Focus:** concurrent, distributed storage that runs on the edge or locally, with or without a cloud connection.
* **License:** Apache-2.0.

### [Starfire](https://github.com/Remade-With-Rust/starfire) and [Comet](https://github.com/Remade-With-Rust/comet): local game streaming
> **A native Rust GameStream client, compatible with Sunshine.**

* **Focus:** low-latency PC game streaming on Windows and macOS.

---

## How we build

* **Rust throughout**, with `unsafe` fenced behind safe APIs and every SIMD kernel checked against a scalar twin.
* **Local-first:** CRDTs, mesh replication and zero-trust identity instead of central servers.
* **Gated releases:** our codecs ship only after conformance against an external oracle, fuzzing, `cargo-deny`, `cargo-audit`, `cargo-vet` and a CycloneDX SBOM.

---

<div align="center">
  <sub>Remade With Rust is built by <a href="https://mata.network">MATA Network</a>.</sub>
</div>
