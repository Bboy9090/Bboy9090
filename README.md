# Bobby Blanco

**Builder of operating systems, recovery tools, creative platforms, and story worlds.**

I build software under **Bobby’s Workshop** and **Blue Phoenix Studios**, with one rule running through the entire portfolio:

> **Evidence before adjectives.** A product earns words like secure, reliable, compatible, polished, and production-ready through working code, retained tests, and honest limitations.

## How to read status on this page

Every project below carries one label from this ladder, and nothing on this page claims more than its label:

`source baseline only` → `build qualified` → `runtime qualified (environment named)` → `signed release candidate` → `submitted` → `accepted` → `released`

As of 2026-12-05, **no project listed here is labelled `released`.** Several have build-qualified branches or pull requests that are still open or in draft. Hardware, store, and production-efficacy claims are not made unless a retained receipt exists.

## Flagship systems

### [ARCWYRE Native](https://github.com/Bboy9090/bluephoenix-native)
A from-scratch x86_64 operating-system research program built around the Phoenix Prime Kernel, protected userspace, and recovery goals.

**Status: source baseline only.** Earlier QEMU boot and ring-3 milestones are historical; no runtime receipt for the current candidate has been verified, and GitHub Actions is not treated as authoritative for this repository. ARCWYRE is active systems research, not a release.

### [PhoenixCore](https://github.com/Bboy9090/PhoenixCore-)
Device intelligence, diagnostics, repair planning, and the Phoenix Key app lane for the Bobby’s Workshop ecosystem.

**Status: source baseline; selected checks passed on recent heads.** Phoenix Key is read-only: it inspects and plans, and it does not create boot media. Physical boot and recovery on real hardware have **not** been proven. Some Windows-related work exists only on unmerged backup branches.

### [Boot It Back / BootForge engine](https://github.com/Bboy9090/Bootforge-usb)
Rust USB discovery and boot-readiness primitives. BootForge is the internal engine name; Boot It Back is the public-facing app name.

**Status: build qualified (default-branch Rust, core, and compliance checks passed).** Physical writes and recovery are not verified.

### [Bobby’s Workshop](https://github.com/Bboy9090/Bobbys-Workshop-)
A repair and recovery workspace concept: diagnostics, guided workflows, case records, and evidence in one interface.

**Status: under active remediation; not release-ready.** A Mac build workflow passes on an open draft branch, but the installed app’s source lineage is still being reconciled, and wording and licensing issues are under review. Do not treat any download or screenshot as a supported release.

## Flagship apps and worlds

### [Soul Codex](https://github.com/Bboy9090/Ultimate-SoulCodex)
A personal insight platform combining astrology, numerology, Human Design, compatibility, and daily guidance across web and mobile.

**Status: signed Android candidate built in CI (not uploaded or submitted to any store).** Store review, purchase, and privacy-declaration checks are still open.

### [Legends of Kai-Jax: The Memory Hero](https://github.com/Bboy9090/Legends-of-Kai-Jax-The-memory-Hero)
A mythic platform-fighter and story universe centered on memory, identity, transformation, and original beast-hybrid heroes.

**Status: in development; Android debug build and core checks pass.** Combat feel and a playable vertical slice are still being proven.

### [Phoenix Creator Studio](https://github.com/Bboy9090/SagaArchitect)
A production and canon platform for characters, factions, timelines, scenes, and storyboards.

**Status: early; source baseline with an open draft data-integrity PR.**

### [Ghost Writer](https://github.com/Bboy9090/GhostWriter-)
An AI-assisted writing, OCR, research, and editing studio with unit and end-to-end test harnesses.

**Status: source baseline only; end-to-end user path not yet proven.**

### [Rainstorms](https://github.com/Bboy9090/Rainstorms)
A story-generation tool for structured children’s-book drafts.

**Status: early; source baseline with an open draft PR.**

## Cybersecurity & Defensive Engineering

Defensive learning and research labs. These are offline, synthetic-fixture projects; none is a production security product, and no malware-detection or removal efficacy is claimed.

- **Focus areas:** Sigma-style detection rules, offline PCAP / Suricata EVE analysis, read-only forensic triage with chain of custody, and security-posture checklists.
- **Languages:** Python, Rust, Swift/SwiftUI.
- **Public labs** (default-branch CI passed; scope limited to what each README states):
  - [Ghostwire Detection Lab](https://github.com/Bboy9090/ghostwire-detection-lab) — offline Sigma-style detection lab with deterministic replay
  - [Ghostwire DFIR Toolkit](https://github.com/Bboy9090/ghostwire-dfir-toolkit) — read-only file triage with SHA-256 chain-of-custody exports
  - [Ghostwire Network Defense Lab](https://github.com/Bboy9090/ghostwire-network-defense-lab) — passive offline PCAP and Suricata EVE analysis
- [Bag of OS X and iOS Security Tools](https://github.com/Bboy9090/Bag-of-osx-and-ios-security--tools) — a fork of a third-party tool collection, listed for reference; not original work.

## Tools, games, and laboratories

- [Atlas Verify](https://github.com/Bboy9090/atlas-verify) — case-based verification and research tooling
- [REFORGE OS](https://github.com/Bboy9090/REFORGE-OS) — repair and restoration experience research
- [Super Bobby’s World of Secret Rooms](https://github.com/Bboy9090/Super_Bobbys_World_of_Secret_Rooms) — interactive game and world experimentation (CI recently repaired; browser slice tested headless)
- [Velocity Systems](https://github.com/Bboy9090/VelocitySystems) — performance and systems experiments
- [Put Together](https://github.com/Bboy9090/Puttogether) — early product exploration

Other experiments are kept private.

## How the ecosystem fits together

```text
Blue Phoenix Studios
└── Bobby’s Workshop
    ├── ARCWYRE Native        from-scratch operating system research
    ├── PhoenixCore           diagnostics, planning, and the Phoenix Key app lane
    ├── Boot It Back          app built on the BootForge engine
    ├── BootForge             reusable USB and boot primitives
    ├── Soul Codex            personal insight platform
    ├── Phoenix Creator Studio creative production and canon platform
    ├── Ghost Writer          writing and publishing studio
    └── Original worlds       Kai-Jax, Rainstorms, and future franchises
```

Each flagship remains a separate product and repository. Shared low-level components use versioned contracts instead of being silently copied into whichever repository last declared itself the center of the universe.

## Fan-favorite product standard

Every flagship is being developed toward the same long-term standard. These are goals, not claims of what exists today:

- a memorable identity and unmistakable purpose
- a fast, accessible, delightful first-run experience
- stable builds and reproducible release evidence
- strong onboarding, screenshots, demos, and documentation
- tests for happy paths, failures, recovery, and data safety
- consistent design language without making every product look identical
- community-ready issue templates, contribution paths, changelogs, and roadmaps
- honest status labels and no fictional completion percentages

See the [Fan-Favorite Product Standard](docs/FAN_FAVORITE_PRODUCT_STANDARD.md) for the portfolio-wide quality gates.

## Current focus

1. Qualifying real builds and retaining exact-source evidence, starting with ARCWYRE, Phoenix Key, and Bobby’s Workshop
2. Data-safety and security fixes (CloudSpaceGuard, GhostWire local API authorization)
3. Soul Codex store-candidate evidence
4. Kai-Jax playable vertical slice and combat feel
5. Portfolio-wide README, CI, security, accessibility, and release hygiene

## Philosophy

**Build tools that empower people.**  
**Make complexity understandable.**  
**Design recovery before failure arrives.**  
**Treat polish as engineering, not decoration.**  
**Let the code, tests, users, and evidence decide when something is ready.**
