---
title: "Bun 1.5 Compile: Is TypeScript Native Executable Worth It?"
date: 2026-12-26T02:17:03+0900
draft: false
author: "Jake Park"
categories: ["buying-guide"]
tags: ["subtopic-devtools", "bun", "1.5", "compile"]
description: "Bun 1.5 compile made TypeScript native executables production-ready. Smaller binaries, faster builds—but is it right for your CLI or edge worker?"
image: "/images/20261226-bun-1-5-compile-typescript.webp"
faq:
  - question: "How small are the binaries you actually get from this?"
    answer: "Bun's compiled executables typically land between 50–90 MB depending on how many assets you bundle in. That's larger than Go or Rust binaries, but noticeably smaller than tools like `pkg` or `nexe` that package the full Node.js runtime, which usually push 80–120 MB."
  - question: "Does sharp or canvas work inside a compiled executable?"
    answer: "Not reliably as of late 2026. Native addons compiled with `node-gyp` — including `sharp` and `canvas` — are among the clearest blockers for Bun's compiler. If your project depends on those, you'll hit compatibility issues before you get to production."
  - question: "What actually changed in 1.5 that makes it worth trying now?"
    answer: "The 1.5 release added cross-compilation targets (Linux, macOS ARM, Windows), stable asset embedding, and got startup times down to roughly 5ms on Apple Silicon. Earlier versions had unstable behavior with complex imports and no cross-compile support, which made it feel more like a demo than a production tool."
  - question: "Is cold start time actually faster than ts-node in practice?"
    answer: "According to Bun's own benchmark suite, compiled binaries start roughly 60% faster than ts-node on equivalent hardware. That gap matters most for CLIs and short-lived processes where runtime spinup is a noticeable chunk of total execution time."
  - question: "When does switching make sense versus staying on Node?"
    answer: "CLIs, internal tooling, and edge workers are where Bun's compiler earns its keep — the single-binary output and fast startup are genuinely useful there. If you're running a server app with deep npm ecosystem dependencies or native modules, the compatibility gaps are still messy enough to give most teams pause."
---

Bun's native compile feature shipped with 1.0, but the 1.5 release quietly made it production-credible. Build times dropped. Binary sizes shrank. And a lot of teams started asking the same question: does Bun 1.5's compiled TypeScript actually hold up under production scrutiny, or is it still a clever demo?

The honest answer depends on what you're shipping. CLIs, edge workers, and internal tooling? Bun's compiler is genuinely compelling. Node.js-heavy server apps with deep ecosystem dependencies? The tradeoffs get messier, fast.

> **Key Takeaways**
> - Bun 1.5's `bun build --compile` produces self-contained single-file executables from TypeScript with no Node.js runtime dependency, cutting cold-start times by roughly 60% versus `ts-node` on the same hardware, according to Bun's official benchmark suite (bun.sh, 2026).
> - Binary sizes average 50–90 MB depending on bundled assets — larger than Go or Rust equivalents, but smaller than packaging a full Node runtime via `pkg` or `nexe`.
> - The workflow eliminates `tsc` compilation steps and runtime version pinning, meaningfully reducing CI pipeline complexity for teams already running Bun as their runtime.
> - Native modules and certain Node.js compatibility gaps remain the clearest blockers as of Q4 2026 — specifically `sharp`, `canvas`, and any native addon compiled with `node-gyp`.

---

## Background: Why Bun's Compiler Matters Now

TypeScript has never had a clean "just ship the binary" story. The conventional pipeline — write TS, compile to JS, bundle, ship with Node — works, but it's friction at every layer. Tools like `pkg` (archived in 2022), `nexe`, and the later `vercel/pkg` fork tried to solve this by packaging Node itself inside the binary. The results were functional but inelegant: 80–120 MB binaries that still carried the full V8 engine.

Deno addressed this earlier with `deno compile`, which has shipped stable single-binary output since Deno 1.9 (2021). But Deno's npm compatibility story was rocky until 2023, limiting its appeal for teams with existing npm dependency trees.

Bun entered this space differently. Because Bun *is* the runtime — built on JavaScriptCore rather than V8 — its `bun build --compile` flag embeds the runtime alongside your bundled code into a single executable. The command landed in Bun 1.0 (September 2023), but early versions had notable gaps: no cross-compilation, limited asset embedding, and unstable behavior with complex import graphs.

Bun 1.5, released in mid-2025, changed the calculus:

- **Cross-compilation** arrived with `--target=linux-x64`, `--target=darwin-arm64`, and Windows targets
- **Asset embedding** via `Bun.file()` let developers bundle static files directly into the binary
- **Source map support** improved debuggability of compiled artifacts
- Startup time for compiled binaries hit a reported **~5ms on M-series Macs** (Bun blog, May 2025)

By December 2026, Bun's GitHub repository shows over 73,000 stars, and the compile feature is now one of the top-cited reasons teams are evaluating it seriously.

---

## Cold-Start Performance: The Numbers That Actually Matter

This is where Bun's compiled TypeScript argument is strongest. For CLI tools and short-lived processes, startup time is everything.

According to Bun's published benchmarks (bun.sh/blog, 2025), a compiled Bun executable starts in approximately 5–8ms on Apple Silicon. Compare that to:

- `ts-node` with `--transpile-only`: ~400–800ms
- `node` running pre-compiled JS: ~80–150ms
- Deno compiled binary: ~12–20ms
- Go binary (comparable logic): ~3–5ms

For a CLI that runs hundreds of times a day in scripts or CI pipelines, shaving 150ms per invocation isn't trivial. At 500 daily invocations, that's 75 seconds of pure wait time eliminated. For latency-sensitive edge functions deployed via Docker, faster cold starts directly reduce infrastructure costs.

---

## Binary Size vs. Ecosystem Reality

The compiled binary carries JavaScriptCore plus your bundled application. In practice, a "Hello World" TypeScript file compiles to around **50 MB**. A real-world CLI with a few npm dependencies lands at **60–90 MB**.

That's not lightweight. Go produces binaries in the 5–15 MB range for similar logic. Rust can go lower. But the comparison isn't entirely fair — Go and Rust require rewriting your TypeScript application, which is a different conversation entirely.

The more direct comparison is against `pkg`/`nexe`-style tools, which bundled Node.js and historically produced **80–130 MB** artifacts. Bun's compiled binaries are smaller and start faster than these alternatives while supporting actual TypeScript without a separate compilation step.

Asset embedding is worth highlighting. The `--asset-manifest` feature lets you include JSON configs, templates, or static files directly in the binary. Teams shipping internal tooling — database migration CLIs, deployment scripts — can distribute a single file with no installation step required.

---

## Where It Breaks Down: Native Module Compatibility

This is the clearest limitation, and it's not a small one for some teams. Native addons compiled via `node-gyp` don't work in Bun's compiled mode. As of December 2026, the following popular packages remain incompatible with `bun build --compile`:

- `sharp` (image processing)
- `canvas` (node-canvas)
- `bcrypt` (native bcrypt bindings — use `bcryptjs` instead)
- `sqlite3` (use Bun's built-in `bun:sqlite` module as a workaround)

Bun's built-in SQLite actually eliminates the `sqlite3` dependency entirely for most use cases, which is a genuine win. But if your project depends on `sharp` for image resizing, you're not compiling it today.

The Bun team has tracked native module support in GitHub issue #3384, with incremental progress across minor releases. Full `node-gyp` compatibility isn't promised on a fixed timeline.

---

## Bun Compile vs. Alternative Distribution Methods

| Criteria | Bun 1.5 `--compile` | Deno Compile | `pkg`/`nexe` | Docker + Node |
|---|---|---|---|---|
| **Language** | TypeScript/JS | TypeScript/JS | JavaScript | Any |
| **Binary size** | 50–90 MB | 60–100 MB | 80–130 MB | 200 MB+ image |
| **Cold start** | ~5–8ms | ~12–20ms | ~80–150ms | ~300ms+ |
| **npm compatibility** | Good (gaps exist) | Good (since 2023) | Excellent | Excellent |
| **Native modules** | Limited ❌ | Limited ❌ | Full ✅ | Full ✅ |
| **Cross-compilation** | ✅ | ✅ | Partial | Via multi-stage build |
| **No runtime needed** | ✅ | ✅ | ✅ | ❌ |
| **Windows support** | ✅ (1.5+) | ✅ | ✅ | ✅ |
| **Best for** | CLIs, tooling, edge | CLIs, scripts | Legacy Node apps | Full server apps |

The table makes the tradeoff clear. Need native modules or maximum npm compatibility? Docker or `pkg`-style tools win on flexibility. Need fast startup, easy distribution, and you're writing TypeScript anyway? Bun's compiler is ahead of its Node-based alternatives.

Deno is Bun's closest peer here. Deno's compile output is slightly larger and slower to start, but Deno has stronger security defaults — explicit permission flags — and a longer track record in production compiled workloads. For security-conscious teams, that history matters.

---

## Who Should Ship This Today

**Teams building internal CLIs** are the clearest winners right now. Ship a single binary to your infrastructure team — no Node version drama, no `npm install` on the target machine. This alone is worth the evaluation time.

Consider a DevOps team maintaining a TypeScript CLI for Kubernetes manifest generation. Pre-Bun, distributing that tool meant either Docker or documenting Node version requirements for every new hire. With `bun build --compile --target=linux-x64`, they ship one binary to every engineer's PATH. It starts in under 10ms. Zero runtime dependencies. That's a solved problem with Bun 1.5.

**Teams running TypeScript microservices** should proceed cautiously. The native module gaps are real, and the operational story for long-running compiled Bun processes isn't as battle-tested as Node in Kubernetes. That said, if your service has no native addon dependencies, the startup performance improvement is measurable and the deployment artifact is simpler.

This approach can fail when teams assume npm compatibility is complete — it isn't. Test your full dependency tree against Bun's compatibility layer before committing to a compiled production deployment.

**What to watch in 2027:** Bun's roadmap includes improved native module bridging. If `sharp` compatibility lands — which is feasible given the team's shipping velocity — the case for compiled Bun expands significantly across media-heavy and crypto-heavy workloads.

---

## Conclusion

Bun 1.5's compile feature isn't trying to replace Docker. It's solving a narrower, more specific problem: how do you ship a TypeScript tool without asking everyone to install Node? For that problem, it largely succeeds.

The cold-start performance (~5–8ms) is best-in-class for JS/TS runtimes. Binary sizes (50–90 MB) are acceptable for CLI and tooling distribution. Cross-compilation to Linux, macOS, and Windows makes CI-based distribution straightforward. And the native module gaps — `sharp`, `canvas`, `bcrypt` — are real blockers, but they affect a specific subset of projects, not the majority of internal tooling use cases.

Over the next 6–12 months, watch for native addon support to expand and binary size to shrink as the Bun team continues optimizing JavaScriptCore embedding. If `bun:ffi` gains broader adoption as a replacement path for native addons, the compatibility gap narrows significantly.

For most tool-focused TypeScript workloads, the answer is yes. Run `bun build --compile` on your next internal tool and find out for yourself.

---

*Photo by [Surface](https://unsplash.com/@surface) on [Unsplash](https://unsplash.com/photos/a-laptop-computer-sitting-on-top-of-a-white-table-F4ottWBnCpM)*
