<div align="center">
  <h1>Remade With Rust</h1>
  <p>In Rust We Trust</p>
  <p>Built by <a href="https://mata.network">@matanetwork</a> to power an internet owned by you</p>
</div>

<p align="center">
  <a href="https://github.com/Remade-With-Rust"><img src="https://img.shields.io/badge/Organization-Remade--With--Rust-orange?style=for-the-badge&logo=github" alt="Org Badge"></a>
  <img src="https://img.shields.io/badge/Built%20With-Rust-black?style=for-the-badge&logo=rust" alt="Built with Rust">
  <img src="https://img.shields.io/badge/Ecosystem-Local--First-blue?style=for-the-badge" alt="Local-First Focus">
</p>

---

## Core Mission

Remake the internet with people in mind. A ground up overhaul of the internet to be human centric.

Media. Mind. Memory. Identity. Edge. Trust. AI. Robotics. Everything.

<a href="https://remadewithrust.com">remadewithrust.com</a>

---

## In The Wild with 3,321,275 Active Installs

> [MATA Network](https://mata.network) runs Disco Party, a sovereign distributed cloud and digital freedom
> toolkit that gives people ownership of, and access to, their own data.

> [DLDeploy.com](https://DLDEPLOY.COM) uses over a dozen Remade With Rust tools to provide browser-based
> AI, and deploys the full rusty_esp portfolio for C-free Espressif firmware on ESP32.

> [RAG Converter](https://ragconverter.com) is a browser-based, fully local AI tool that uses Mercury and Carmenta to convert
> business documents to RAG data in real time. Its API makes email, PDFs, images and video available to AI.

> Your AI can build the new internet with our <a href="https://github.com/Remade-With-Rust/building-the-new-internet">AI skills for Rust</a>: the same playbook our own codebases follow.

---

## Key Projects

### Media - Fastest encoders and decoders on Earth

#### [FFmpeg_rs](https://github.com/Remade-With-Rust/remade_ffmpeg_rs)
> **A memory-safe, ground-up Rust rebuild of FFmpeg: the same `ffmpeg` / `ffprobe` commands, or the same engine as a library.**

* **Coverage:** decode, encode, transcode, mux and probe audio, video and images. A reimplementation, not a fork; none of FFmpeg's code is used.
* **Speed:** AAC encode 3.2–7.9× and PNG decode 2.6–2.9× faster than FFmpeg; Opus encode 1.5–1.6× faster than libopus at quality parity. Every speed-up is gated against the code it replaces.
* **Codecs on crates.io:** `rusty_h265`, `rusty_vp9`, `rusty_aac`, `rusty_mp3`, `rusty-opus`, `rusty_flac`, `rusty_webp`, `rusty_gif` and more.
* **License:** Apache-2.0, no copyleft anywhere in the tree.

#### [rusty_nvenc](https://github.com/Remade-With-Rust/remade_ffmpeg_rs/tree/main/crates/rusty_nvenc) (GPU encoding)
> **NVIDIA NVENC hardware encoding from pure Rust: no C headers, no `bindgen`, no `-sys` crate, no C toolchain.**

* **Codecs:** H.264, HEVC (Main and Main 10) and AV1 (8- and 10-bit), on Linux.
* **Compliance:** byte-identical to FFmpeg's `h264_nvenc`, `hevc_nvenc` and `av1_nvenc` on 42/42, 46/46 and 53/53 streams. Every driver failure is a typed error, never a panic.
* **Speed:** 1.27–1.41× faster than FFmpeg at 1080p with 34–45% less CPU, from the same NVIDIA silicon.
* **License:** Apache-2.0. On [crates.io](https://crates.io/crates/rusty_nvenc).

### AI - We don't make AI, we make AI better

#### [FFAI](https://github.com/Remade-With-Rust/ffai)
> **A pure-Rust, local-first equivalent of FFmpeg built for AI media pipelines.**

* **Focus:** encoding, decoding and transforming media for AI workloads, memory-safe and free of C dependencies. Pre-release.
* Speech recognition (ASR), text-to-speech (TTS), OCR, vision-language models, ternary LLMs, and object detection — libraries first, one binary on top, engines swappable by name. Compiles to WebAssembly.

#### [rusty_ternary](https://github.com/Remade-With-Rust/rusty_ternary)
> **Ternary (BitNet b1.58) model weights in pure Rust: quantise, pack, read and multiply.**

* The format crate under FFAI's Minerva engine: absmean quantisation, `I2_S` packing, a strict GGUF reader, and the integer kernels every faster SIMD or GPU kernel is checked against. Unpacking and repacking Microsoft's `bitnet-b1.58-2B-4T-gguf` reproduces its bytes. No dependencies, no `unsafe`.
* **License:** MIT / Apache-2.0. On [crates.io](https://crates.io/crates/rusty_ternary).

#### [rusty_csv](https://github.com/Remade-With-Rust/rusty_csv)
> **Byte-level RFC 4180 CSV reader: borrowed fields, bounded on hostile input, 1.3–2× the `csv` crate.**

* Encoding detection, delimiter sniffing, field quoting and optional gzip / Zstandard input. No `unsafe`, no C, builds for wasm32.
* **License:** MIT / Apache-2.0. On [crates.io](https://crates.io/crates/rusty_csv).

#### Harness + Inference + Model + Distributed Cloud = Sovereignty

#### [Emptyhand](https://github.com/Remade-With-Rust/emptyhand)
> **The last AI harness you will ever need.**

* One bash tool (timeout set by the model), one short system prompt, one binary. The model manages its own context via a transcript file. Pure Rust, MIT, no sandbox by design.

#### [Mylodon](https://github.com/Remade-With-Rust/mylodon)
> **Slowest Sloth on Earth. A GGUF inference model server for NVIDIA/Vulkan GPUs.**

* One binary, OpenAI's chat-completions API, your GGUF file. Streaming, tool calls that cannot be malformed, JSON-schema output, many chats at once, and every batched reply identical to the same reply generated alone. No C toolchain, no Python, no CUDA toolkit: the GPU driver is loaded at run time and the kernels are compiled in.

#### BYOM (Bring Your Own Model)
> **Run any model locally, Emptyhand gives the model control and Mylodon runs on CUDA/VULKAN**

* Its a simple description

#### [Disco Party (distributed cloud)](https://mata.network/disco-party)
> **The most trusted distributed cloud on earth**

* MATA built a distributed cloud around digital freedom tools that provide trust, incentive, and security by default.

### Smart Home - Devices that don't send data to strangers

#### [Janus: rusty_esp, ESP32 remade in Rust](https://github.com/Remade-With-Rust/rusty_esp_arduino)
> **The Espressif ESP32 / Arduino portfolio remade as memory-safe Rust packages, so a home's devices belong to its home computer, not to a vendor cloud.**

* **Packages:** nine, with one dependency direction: `core`, `dsp`, `image`, `video`, `audio`, `signal`, `mid`, `iroh` and `arduino`. Pure Rust, no C in the application image.
* **MATA Home Computer:** a device mints its own `did:mata`, keeps the key in encrypted NVS, and is adopted by a signed grant. No vendor cloud, no claiming service, no account.
* **License:** MIT / Apache-2.0. Version 0.1 is on [crates.io](https://crates.io/search?q=rusty_esp).

### Gaming - Entire studio for better gaming

#### [Starfire](https://github.com/Remade-With-Rust/starfire) and [Comet](https://github.com/Remade-With-Rust/comet): local game streaming
> **A native Rust GameStream client, compatible with Sunshine.**

* **Focus:** low-latency PC game streaming on Windows and macOS.
* Comet is the pure-Rust Sunshine host implementation; together they deliver sub-ms capture/encode and decode performance.

#### [rusty_dds](https://github.com/Remade-With-Rust/rusty_dds)
> **Pure-Rust DDS texture toolkit — container, decode, encode, and GPU upload plans.**

* Built for game asset pipelines. No C/C++ DirectXTex stack. MIT.

#### [rusty_zlib](https://github.com/Remade-With-Rust/rusty_zlib)
> **Pure-Rust alternative to zlib, designed for edge and constrained environments.**

* Lightweight compression for game assets and streaming with no C dependencies.

#### [rusty_raster](https://lib.rs/crates/rusty_raster)
> **Pure-Rust 2D rasteriser with a tiny-skia-shaped API.**

* Anti-aliased fill/stroke, gradients, blend modes, masks, and pixmap drawing. Hardened, dependency-free fork of tiny-skia.

#### [rusty_mp3](https://crates.io/crates/rusty_mp3) / [rusty-opus](https://github.com/Remade-With-Rust/rusty-opus)
> **Pure-Rust MP3 and Opus codecs.**

* Fast, conformant audio encode/decode for games and streaming. No C, no FFI. Part of the remade_ffmpeg ecosystem.

#### [rusty_alloc](https://github.com/Remade-With-Rust/rusty_alloc)
> **Pure-Rust unified allocator (mimalloc remake) for hitch reduction.**

* Consistent, low-latency allocations across Linux, Windows, macOS, wasm, and bare-metal. Reduces frame-time spikes in games and real-time workloads. MIT.

### Robotics - Own your robotics

#### [Kairos: rusty_rtos, FreeRTOS remade in Rust](https://github.com/Remade-With-Rust/kairos)
> **FreeRTOS remade in Rust, proved line by line against the C kernel's own execution trace.**

* **Scope:** the scheduler and its IPC (tasks, queues, semaphores, priority-inheriting mutexes, timers, event groups, stream buffers) as a pure state machine over a `Port` seam. Generational handles, never pointers.
* **MATA Home Computer:** the bare-metal half. A sensor too small for ESP-IDF runs the Janus `no_std` packages on Kairos behind an iroh bridge, and still has a DID, signed frames and an owner.
* **License:** MIT / Apache-2.0. On [crates.io](https://crates.io/search?q=rusty_rtos).

### Identity & Memory - Post-Quantum Ready

#### [MID: MATA sovereign identity](https://github.com/Remade-With-Rust/mid)
> **Permissionless, self-issued digital identity and single sign-on for Rust.**

* **Focus:** sign-in tokens are verified locally, with no infrastructure calls.
* **License:** MIT / Apache-2.0.

#### [SpaceDB: MATA distributed database](https://github.com/Remade-With-Rust/spacedb)
> **A local-first, CRDT-native, mesh-replicated database built for a world without data centers.**

* **Focus:** concurrent, distributed storage that runs on the edge or locally, with or without a cloud connection.
* **License:** Apache-2.0.

#### [rusty_wires: WireGuard in pure Rust](https://github.com/Remade-With-Rust/rusty_wires)
> **WireGuard with post-quantum keys on by default, and no C in the build.**

* **Status:** experimental. Byte-exact with wireguard-go on handshakes, cookies and packets, and live against the Linux kernel's WireGuard on x86-64 and two Arm routers. Being validated as the connection tool for the MATA WiFi ISP network.
* **License:** MIT / Apache-2.0. On [crates.io](https://crates.io/crates/rusty_wires).

---

## How we build

* **Rust throughout**, with `unsafe` fenced behind safe APIs and every SIMD kernel checked against a scalar twin.
* **Local-first:** CRDTs, mesh replication and zero-trust identity instead of central servers.
* **Gated releases:** our codecs ship only after conformance against an external oracle, fuzzing, `cargo-deny`, `cargo-audit`, `cargo-vet` and a CycloneDX SBOM.

---

<div align="center">
  <sub>Remade With Rust is built by <a href="https://mata.network">MATA Network</a>.</sub>
</div>
