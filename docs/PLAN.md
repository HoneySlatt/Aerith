# Plan

This file says what is being worked on now: the milestones of the current stage, their status, how
each one is checked, and the known debt. Direction beyond this stage is in
[`ROADMAP.md`](ROADMAP.md); decisions are in [`adr/`](adr/README.md). A *stage* is a step of the
roadmap; a *milestone* is a small, verifiable step of a stage.

Every milestone ends with the definition of done in [`AGENTS.md`](../AGENTS.md#definition-of-done).

## Current

- **Design**: done on 2026-11-11, ADRs 0001 to 0010. The facts behind it, with their sources, are
  in [`survey.md`](survey.md); what Aerith asks of uwui is in [`uwui-needs.md`](uwui-needs.md). A
  session in uwui's repository is deciding uwui's platform targets (macOS, iOS, tvOS, Android TV),
  HDR and the video element; its answers are recorded in `uwui-needs.md` when they come.
- **Stage 1, the player on the desktop**
  ([ADR-0003](adr/0003-mpv-in-its-own-process.md)): under way. M1.1 done on 2026-11-11: the Cargo
  workspace, the toolchain pinned ([ADR-0011](adr/0011-a-pinned-stable-toolchain.md)), every check
  in CI on Linux, and the Rust checks on Windows. M1.2 under way: the corpus
  ([ADR-0012](adr/0012-the-test-corpus.md)) and the bench ([ADR-0013](adr/0013-the-bench.md)) are
  built and run; mpv alone and part of Kodi are measured on the high tier. Waiting on the owner:
  the rest of the rivals on the desktop, the lowest laptop, and the bar's figures. By the owner's
  choice (2026-11-11), M1.3 went ahead meanwhile. The owner says when the machine is free for
  M1.2's runs. M1.3 done on 2026-11-11
  ([ADR-0014](adr/0014-the-player-interface-and-mpvs-connection.md)), its first frame measured on
  the desktop. That measure found that the bench's first frame for mpv alone includes part of
  mpv's start: M1.2's figures for it are to be taken again once the bench waits. M1.4 designed on
  2026-11-11 ([ADR-0015](adr/0015-a-relay-for-mpvs-wayland-surface.md),
  [ADR-0016](adr/0016-the-clock-carries-the-engines-rate.md),
  [ADR-0017](adr/0017-a-test-interface-on-winit-and-wgpu.md)) and split in two by the owner. M1.4a
  done on 2026-11-12 ([ADR-0018](adr/0018-what-building-the-relay-changed.md)). M1.4b done on
  2026-11-12 ([ADR-0019](adr/0019-the-video-above-a-black-root.md) to
  [ADR-0021](adr/0021-display-sync-at-a-fixed-rate-audio-sync-under-vrr.md)). M1.4c done on
  2026-11-14 ([ADR-0022](adr/0022-the-relay-tells-the-display-s-rate-when-the-player-asks.md),
  [ADR-0023](adr/0023-the-bench-measures-aerith-through-its-test-window.md)), its floors measured
  under other sessions' load; to measure again on a quiet machine before Stage 1's audit. M1.5
  designed on 2026-11-14 ([ADR-0024](adr/0024-the-relay-passes-mpvs-colour-description.md),
  [ADR-0025](adr/0025-passthrough-off-by-default-display-vdrop-checked-on-a-file.md)) and split in
  three by the owner; M1.5a built and checked without a screen. On 2026-11-16 the owner's desktop
  moved from Umbriel to niri; an architecture audit of 2026-11-17 and the owner's decisions that
  day ([ADR-0026](adr/0026-stage-1-measured-on-niri-and-kwin-the-full-series-on-yuna.md),
  [ADR-0027](adr/0027-the-relay-passes-mpvs-colour-description-checked-under-kwin.md)) set the
  order: M1.4d (robustness, and niri), M1.4e (following the field, added by the owner on
  2026-12-13), M1.5a's sessions under KWin, the Windows exploration, M1.5b,
  M1.5c, then M1.7 before the core calls the player. On 2026-12-18 the owner's desktop, the high
  tier, became a new machine ([ROADMAP](ROADMAP.md#hardware)); the figures taken so far are the
  old machine's, and the high tier's are taken again on the new one, starting with M1.4d's
  sessions under niri. Next: M1.4d, on the owner's go.
- **Rust toolchain**: keep 1.99.1 through Stage 1. Review the stable version at the stage's close
  and validate the upgrade on Linux and Windows in its own commit
  ([ADR-0011](adr/0011-a-pinned-stable-toolchain.md)).

## Status

| Milestone | Goal | Status |
|---|---|---|
| [M1.1](#m11--the-workspace-and-its-checks) | The workspace exists and every check runs in CI | Done |
| [M1.2](#m12--the-rivals-measured-and-the-corpus) | The rivals are measured and the bar's figures set | In progress |
| [M1.3](#m13--mpv-driven-through-aerith-player) | Aerith plays a file through mpv in its own process | Done |
| [M1.4a](#m14a--the-relay-and-the-test-interface) | mpv's picture plays inside Aerith's test window on Linux, through the relay | Done |
| [M1.4b](#m14b--inside-the-window-measured) | The floors measured inside the window; the plane's order and display sync decided | Done |
| [M1.4c](#m14c--display-sync-by-the-displays-rate) | The cadence floor holds inside the window, display sync chosen by the display's rate | Done |
| [M1.4d](#m14d--the-relays-robustness-and-niri) | A failure of the relay or of mpv is always reported, and the window holds under niri | Planned, next |
| [M1.4e](#m14e--following-the-field) | A new release of mpv, FFmpeg, Mesa or Rust, or a protocol the relay does not pass, is seen without anyone looking | Planned, after M1.4d |
| [M1.5a](#m15a--hdr-and-dolby-vision-through-the-relay) | HDR and Dolby Vision reach the display as mpv alone shows them | In progress: its sessions under KWin wait for M1.4d |
| [M1.5w](#m15w--the-windows-exploration) | ADR-0003's hypothesis tried on Windows, by the owner | Planned |
| [M1.5b](#m15b--passthrough) | The bitstream sent is the source's, and the cadence holds under it | Planned |
| [M1.5c](#m15c--the-lowest-laptop) | The lowest laptop measured, display sync at 60 Hz and a stream through Aerith included | Planned |
| [M1.6](#m16--windows) | The same on Windows | Planned |
| [M1.7](#m17--the-player-ready-for-the-core) | The player gives the core what it will need, and holds over thousands of films | Planned |

## Stage 1 — The player on the desktop

Aerith plays any file or stream on Linux and Windows with mpv's image and sound, its picture inside
Aerith's window under a test interface, measured against the rivals. Planned by
[ADR-0003](adr/0003-mpv-in-its-own-process.md) and [ADR-0009](adr/0009-the-order-of-the-stages.md).

### M1.1 — The workspace and its checks

- **Goal.** Any agent can build, check and test Aerith with one command, and CI runs it.
- **Delivers.** A Cargo workspace with one crate, `aerith-player`, holding only its documentation;
  the toolchain pinned; `flake.nix` with every tool the checks use; `scripts/check.sh` (format,
  lints as errors, tests, documentation, `cargo deny` with `deny.toml` allowing only licences
  compatible with MPL-2.0, links); CI on GitHub running it; `CONTRIBUTING.md`.
- **Done when.** `nix develop -c scripts/check.sh` passes locally and CI is green.
- **How to test.** `nix develop -c scripts/check.sh`.
- **Measured.** The check's time, warm and cold; CI's job time (under 20 min).
- **Result.** Done on 2026-11-11, CI green; with it a check of every file's MPL-2.0 header, of
  `AGENTS.md`'s length, `scripts/test-check.sh` proving that each check fails when it should, and
  a Windows job ([figures](measurements.md#m11--the-workspace-and-its-checks)).

### M1.2 — The rivals measured and the corpus

- **Goal.** Each budget of the quality bar has a figure, set from the rivals.
- **Delivers.** The test corpus decided (an ADR): clips Aerith generates where possible (SDR,
  HDR10, HLG, HDR10+ and Dolby Vision profiles 5, 7 and 8 metadata, 23.976 to 60 fps, E-AC3,
  TrueHD, DTS, DTS-HD), each with its source and licence. A bench script that plays the corpus in
  mpv alone, Kodi, Stremio and Jellyfin Desktop on the high tier and the lowest laptop, and records
  cadence, sync, press-to-first-frame, memory and power. The figures in `docs/measurements.md`; the
  ROADMAP's budgets updated.
- **Done when.** Each budget of the ROADMAP has its figure, and the owner has seen them.
- **How to test.** The bench script, documented in `CONTRIBUTING.md`.
- **Measured.** Every rival figure, with its version, settings and date.
- **By hand.** The owner runs the lowest laptop's measures if the agent cannot reach it.
- **Where it stands** (2026-11-11). Built and run: `scripts/corpus.sh`, whose corpus passes its own
  checks; `aerith-bench` and `scripts/bench-rivals.sh`, tried on every rival in
  `agent-headless` and on the owner's desktop. Measured on the high tier, by the `short` set: mpv
  alone's 25 runs and Kodi's first 7, beside other sessions' builds
  ([figures](measurements.md#m12--the-rivals-on-the-high-tier)). The owner then needed the machine
  and the set was stopped. Left, each on the owner's go:
  1. on the desktop, with nothing else running:
     `owner-desktop -- nix develop .#bench -c scripts/bench-rivals.sh short ~/.cache/aerith-bench/corpus "<screen>" kodi stremio jellyfin`,
     then the `desktop` set (10 minutes of cadence per rate; the floor's 30 minutes is the
     owner's call), and mpv's three HDR10 first-frame runs again on an idle machine;
  2. cadence at 60 Hz, and with VRR if the owner wants it: the owner switches the monitor's mode;
  3. the lowest laptop, by the owner ([CONTRIBUTING](../CONTRIBUTING.md#on-the-lowest-laptop));
  4. the bar's figures, set from all of these with the owner: the power margin, the image
     tolerance, the first frame's lead.

### M1.3 — mpv driven through `aerith-player`

- **Goal.** Aerith opens, plays, pauses, seeks and stops a file or a stream through mpv, and reports
  what mpv actually did.
- **Delivers.** mpv started as a program apart, without the person's configuration or scripts,
  driven over its IPC; the `aerith-player` interface ([ADR-0004](adr/0004-a-player-engine-per-platform.md));
  headers for streams kept out of the command line; tests against null outputs.
- **Done when.** The tests pass on the corpus with null audio and video; a crash of mpv is reported,
  never a crash of Aerith.
- **How to test.** `cargo test -p aerith-player`.
- **Measured.** Press-to-first-frame against M1.2's figure; at rest, no wake-up of Aerith's own.
- **Result.** Done on 2026-11-11 ([ADR-0014](adr/0014-the-player-interface-and-mpvs-connection.md),
  [figures](measurements.md#m13--mpv-driven-through-aerith-player)): files and `http(s)` streams
  played, paused, sought and stopped, no secret on a command line, 0 wake-ups at rest, asserted.
  Its first frame was slower than mpv alone's; M1.4a's window ready before Play brought it to
  about 70 ms.

### M1.4a — The relay and the test interface

- **Goal.** mpv's picture plays inside Aerith's test window on Linux, through Aerith's relay, with
  mpv's window and video output ready before Play.
- **Delivers.**
  - The relay in `aerith-player` ([ADR-0015](adr/0015-a-relay-for-mpvs-wayland-surface.md)): mpv's
    requests checked and issued again on the interface's connection, a plane the interface places,
    sizes and hides, mpv started with its window ready.
  - The clock with its rate, read again every 10 s while playing
    ([ADR-0016](adr/0016-the-clock-carries-the-engines-rate.md)).
  - `aerith-testbed` ([ADR-0017](adr/0017-a-test-interface-on-winit-and-wgpu.md)): controls and a
    translucent panel over the video, in either order of the surfaces.
  - The relay counts what the compositor presented of mpv's frames, for M1.4b's cadence.
- **Done when.** The tests pass: the relay against a fake mpv, where a bad request ends mpv's
  connection and never the window's; mpv through the relay in `agent-headless`; the fuzz target.
  The corpus's SDR clips play inside the testbed on the owner's desktop. The first frame is
  measured against mpv alone settled.
- **How to test.** `cargo test`; the testbed in `agent-headless --sway`, with lavapipe; on the
  owner's display, briefly, on the owner's go.
- **Measured.** The first frame; at rest, 0 wake-ups of the player's and the relay's threads; the
  interface thread's and the relay's wake-ups a second while a film plays; mpv's memory while idle
  with its window ready; the check's and CI's time before and after.
- **Result.** Done on 2026-11-12: the clock
  ([ADR-0016](adr/0016-the-clock-carries-the-engines-rate.md)); the relay, reviewed, corrected and
  fuzzed ([ADR-0018](adr/0018-what-building-the-relay-changed.md)); the testbed
  ([ADR-0017](adr/0017-a-test-interface-on-winit-and-wgpu.md)). On the owner's display, the
  corpus's SDR clips played inside the testbed, the first frame in about 70 ms with caches kept
  ([figures](measurements.md#inside-the-testbed-on-the-desktop)).

### M1.4b — Inside the window, measured

- **Goal.** The cadence and sync floors hold inside the window; the order of the surfaces and
  display sync are decided with figures.
- **Delivers.**
  - The bench measuring Aerith through the testbed.
  - Before the orders are compared: the relay passes mpv's opaque region, or the reason Umbriel
    never scanned the video out is found (mpv's buffer format on RADV first).
  - The image floor: Aerith's frames compared with mpv alone's.
  - The two orders of the surfaces, the video above a black root with the interface above it, or
    under a transparent root: GPU power against mpv alone, whether Umbriel scans the video out,
    hitches over 60 toggles of the controls. The owner decides with these and a uwui session.
  - Display sync, mpv's default audio sync against `display-resample`, at 240 Hz and with VRR, on
    23.976, 25 and 59.94 fps: presents a second, corrections, power. The owner decides the rule
    with these.
- **Done when.** The floors are measured at 240 Hz and VRR on the high tier, inside the window,
  against mpv alone; the two decisions are ADRs. By the owner's choices of 2026-11-12: 60 Hz moved
  to M1.5, on the lowest laptop, as the desktop's mode comes from its NixOS configuration, which
  Umbriel cannot change while it runs; meeting the cadence floor moved to M1.4c, which builds the
  rule of display sync decided here.
- **How to test.** The bench, on the owner's display.
- **Measured.** Cadence, sync, power and memory against mpv alone.
- **By hand.** The owner watches the clips, and switches the monitor to 60 Hz and to VRR.
- **Result.** Done on 2026-11-12, all at 240 Hz and under VRR on the high tier
  ([figures](measurements.md#m14b--inside-the-window-measured)):
  - the relay passes mpv's opaque region, so the compositor can scan the video out, and offers
    mpv the compositor's fifo ([ADR-0020](adr/0020-what-measuring-the-relay-changed.md)); it tells
    mpv its outputs only after its scale and first commit, which KWin needed;
  - the bench measures Aerith through the testbed, and reads the compositor's presentation
    feedback for mpv alone and Aerith alike (`scripts/bench-window.sh`);
  - Aerith about matches mpv alone in cadence, sync and power, on Umbriel and KWin, its tree 5 to
    7 MiB larger; its picture differs by one step of 8-bit dithering, until the relay offers
    colour management (M1.5);
  - the cadence floor is not met under mpv's default audio sync at a fixed rate, in mpv alone as
    in Aerith; display sync meets it there and defeats VRR;
  - the owner's decisions: the video above a black root
    ([ADR-0019](adr/0019-the-video-above-a-black-root.md)), to be confirmed in a uwui session;
    display sync at a fixed rate and audio sync under VRR
    ([ADR-0021](adr/0021-display-sync-at-a-fixed-rate-audio-sync-under-vrr.md)), built at M1.4c;
  - M1.4a's open questions answered: ADR-0018 validated; `rustix` kept as a direct dependency of
    the player; a minute of fuzzing in CI; the window thread's wake-ups kept until Stage 3;
  - the closing review's findings fixed, or recorded below.

### M1.4c — Display sync by the display's rate

- **Goal.** The cadence floor holds inside the window, at a fixed rate and under VRR, by the rule
  of [ADR-0021](adr/0021-display-sync-at-a-fixed-rate-audio-sync-under-vrr.md).
- **Delivers.** The relay telling a fixed rate from VRR by the presentation times of mpv's frames;
  the player switching mpv's `video-sync` when the answer changes, under audio sync until it is
  known; tests against a fake compositor that presents at whole refreshes and between them.
- **Done when.** The corpus's SDR clips meet the cadence and sync floors at 240 Hz and under VRR
  on the high tier, inside the window, on a quiet machine.
- **How to test.** `cargo test`; `scripts/bench-window.sh` on the owner's display.
- **Measured.** Cadence, sync, power and wake-ups against mpv alone under each sync; how long the
  detection takes; the floor's 30 minutes, if the owner wants them.
- **By hand.** The owner turns VRR on and off.
- **Result.** Done on 2026-11-14, by the owner's choice, on figures taken mostly under other
  sessions' load ([figures](measurements.md#m14c--display-sync-by-the-displays-rate)):
  - the relay's probe (`src/relay/rate.rs`,
    [ADR-0022](adr/0022-the-relay-tells-the-display-s-rate-when-the-player-asks.md)): 8 frames and
    100 ms let go by, then 24 intervals, half within 50 µs of a whole number of refreshes for a
    fixed rate; its thresholds set from M1.4b's logs; the engine thread switching `video-sync`;
    tests against the fake compositor at whole refreshes, between them, without hardware times,
    and with VRR turning on at fullscreen;
  - on the owner's desktop, every run told its display right: a fixed rate at 240 Hz in 0.52 to
    1.30 s, then display sync; VRR in 0.52 to 1.35 s, then audio sync;
  - on the quiet runs, the floors hold: at 240 Hz, 0 frames delayed and sync within 2.85 ms at
    23.976 fps, better than mpv alone under display sync; under VRR, 0.2 % to 2.4 % of spans off
    and sync within 0.03 ms at 24 to 50 fps, a little behind mpv alone at 25 and 50 fps. Under
    load, Aerith and mpv alone alike delay frames, and display sync's sync reaches up to 26 ms;
  - the bench reads mpv's `display-sync-active`; its `rule` part measures the rule; by the owner's
    go, [ADR-0023](adr/0023-the-bench-measures-aerith-through-its-test-window.md) amends ADR-0013;
  - the closing review's findings fixed, first among them the probe's settle by time: mpv's
    presents under display sync outlast a switch to audio sync by up to a film frame.

### M1.4d — The relay's robustness, and niri

- **Goal.** A failure of the relay's thread or of mpv always reaches the player's events, never
  hangs the interface, and the window holds under niri, the owner's compositor since 2026-11-16
  ([ADR-0026](adr/0026-stage-1-measured-on-niri-and-kwin-the-full-series-on-yuna.md)).
- **Delivers.** From the architecture audit of 2026-11-17:
  - a guard on the relay's serving loop that, if its thread panics, ends mpv's connection and
    calls `failed`, so that the player reports `EngineFailed`; a test that panics the thread;
  - a test that settles whether mpv quits when its Wayland connection ends, and the documents
    made to agree (ADR-0018 and `ARCHITECTURE.md` say it does, `mpv.rs` says it may not);
  - the wayland-backend panic as an output goes away ("NULL user data on object wl_output"),
    reproduced, its cause found and fixed;
  - a bound on the start's round trip with the compositor, which has no timeout today;
  - `tls-verify=yes` and a network timeout set on each load, so that no build of mpv sends a
    stream's headers to a server it did not verify;
  - niri's compatibility pass: the relay never closes the window under niri, mpv is told its
    outputs (`fractional_scale_owed`), and the probe tells a fixed rate from VRR right.
- **Done when.** The tests pass, each item with its failing test first; the testbed plays the
  corpus's SDR clips under niri on the owner's display without an error on the window's
  connection, mpv told its outputs, the probe right at a fixed rate and under VRR.
- **How to test.** `cargo test`; the testbed under niri, briefly, on the owner's go.
- **Measured.** Under niri, provisional: the probe's verdict and time, scanout, the window's errors.

### M1.4e — Following the field

- **Goal.** What moves around Aerith is seen as it moves, so that a new feature of mpv, of
  FFmpeg or of the compositors reaches Aerith, and a break reaches no one by surprise. Added by
  the owner on 2026-12-13, after a review of how Aerith evolves: nothing told when the field
  moved, and the relay withholds from mpv, unseen, what it does not know.
- **Delivers.**
  - CI's weekly run (`ci.yml`) made to tell, and to look ahead. Today it runs the pinned checks
    only, and tells no one: it caught serde_json's advisories on 2026-12-08, and `main` stayed
    red until 2026-12-13. A failure of the weekly run opens an issue. A job beside it builds and
    tests Aerith against the newest mpv, FFmpeg, Mesa and wayland-protocols of nixpkgs-unstable,
    and the newest stable Rust; it never blocks `main`, and its failure opens an issue that names
    the versions.
  - A test that lists each global, and each version, the compositor offers and the relay does
    not pass on to mpv (`src/relay/host.rs` caps each version); run by that job against the fake
    compositor and in the testbed's log, so that a new protocol or version is a line to read,
    not a silence.
  - A check of mpv's version at `Player::start`: below the lowest version the player supports,
    the start fails with an error that names both.
  - A rule in `AGENTS.md`: each stage's design session reads `survey.md` again and brings it up
    to date, and its new findings go to the *Ideas*.
- **Open, for the owner.** Whether the job also tests mpv's development branch, which adds an
  input to the flake.
- **Done when.** Each item with its test; the job run once by hand, its report read.
- **How to test.** `cargo test`; the job started by hand in CI.

### M1.5 — HDR, Dolby Vision and passthrough on Linux

Designed on 2026-11-14 ([ADR-0024](adr/0024-the-relay-passes-mpvs-colour-description.md),
[ADR-0025](adr/0025-passthrough-off-by-default-display-vdrop-checked-on-a-file.md)); split in
three by the owner. Together they meet M1.5's goal: HDR and Dolby Vision clips reach the owner's
monitor as mpv alone shows them, audio passes through intact, and every floor of the bench holds
on both tiers on Linux.

### M1.5a — HDR and Dolby Vision through the relay

- **Goal.** The corpus's HDR and Dolby Vision clips reach the display with the colour description
  mpv alone gives them; mpv inside Aerith no longer dithers to 8 bits.
- **Delivers.**
  - The relay offering mpv `wp_color_manager_v1`, listed, checked against the union of wlroots
    0.20's, Umbriel's, KWin 6.8's and Yuna's refusals, translated per version, fuzzed
    ([ADR-0027](adr/0027-the-relay-passes-mpvs-colour-description-checked-under-kwin.md)).
  - The fake compositor with a colour manager and SDR and PQ preferred descriptions; the real mpv
    playing each HDR and Dolby Vision clip against it.
  - The player's report: Dolby Vision as mpv applies it, the container's claim apart.
  - The bench reading the description set on each plane, and the descriptions refused.
- **Done when.** The tests pass; on the owner's display under KWin with HDR on, the HDR clips'
  descriptions match mpv alone's and the frames match; the owner has compared them by eye;
  `set_luminances` is decided on its figures, in an ADR that supersedes ADR-0027 ([ADR-0026](adr/0026-stage-1-measured-on-niri-and-kwin-the-full-series-on-yuna.md)).
- **How to test.** `cargo test`; `scripts/bench-window.sh` on the owner's display.
- **Measured.** Under KWin at 240 Hz under display sync, VRR off, with and without
  `set_luminances`: scanout, GPU power, frames against mpv alone (about 20 min). Then the HDR and
  Dolby Vision clips under KWin with HDR on (`bench-window.sh … hdr`, about 25 min), and the
  owner's look (about 15 min). Each session on the owner's go.
- **By hand.** The owner starts a Plasma session, turns HDR on, and compares the clips by eye.
- **Where it stands** (2026-11-14). Built and tested without a screen: the relay's colour
  management, checked by a fresh reader and corrected (luminances compared in `f32`, as Umbriel
  and wlroots compare them); the report's Dolby Vision; the bench's `colour` figures and
  `bench-window.sh`'s `hdr` part. Under KWin's virtual backend, Aerith's mpv sets mpv alone's
  description and draws the same frames
  ([figures](measurements.md#m15a--hdr-and-dolby-vision-through-the-relay)). Left, after M1.4d:
  the sessions under KWin, then `set_luminances` decided. The sessions planned under Umbriel were
  dropped when the owner moved to niri (2026-11-16), which has no colour management.

### M1.5w — The Windows exploration

- **Goal.** Before M1.5b, a first look at whether ADR-0003's montage holds on Windows: mpv's child
  window under a composed surface of the interface's, its picture, and a rough look at HDR and
  cadence.
- **Delivers.** A short procedure for the owner, and what the owner saw, in `measurements.md`.
- **Done when.** The owner has run it on Windows and the findings are written; M1.6's design
  starts from them.
- **By hand.** The owner runs Windows; agents never start the virtual machines.

### M1.5b — Passthrough

- **Goal.** The bitstream Aerith sends is the source's, for E-AC3, TrueHD, DTS and DTS-HD, and the
  cadence holds under passthrough.
- **Delivers** ([ADR-0025](adr/0025-passthrough-off-by-default-display-vdrop-checked-on-a-file.md)).
  The player's passthrough setting, off by default, and its report of what was sent;
  `display-vdrop` under passthrough at a fixed rate; the capture through ALSA's `file` device and
  through the bench's PipeWire into a device named `hdmi`; the bench's IEC 61937 parser, fuzzed.
- **Done when.** Every passthrough clip's payload matches the source's packets, both ways; the
  cadence and sync under passthrough are measured.
- **How to test.** `cargo test`; the bench's passthrough check, without a window and inside it.
- **Measured.** Frames dropped or repeated under `display-vdrop`, sync, at 240 Hz.

### M1.5c — The lowest laptop

- **Goal.** The lowest laptop measured: the rule of display sync at 60 Hz, the 4K remux, the
  first frame, the memory, against mpv alone and the rivals; and whether a stream's bytes can pass
  through Aerith on it.
- **Delivers.** The bench reading swap, the lowest `MemAvailable`, and the APU's GTT and VRAM; one
  script for the owner, resumable, that checks the machine first (power sensor, 60 Hz, mains,
  corpus, quiet), alternates mpv alone and Aerith clip by clip, then runs M1.2's laptop set of the
  rivals; its procedure in `CONTRIBUTING.md`. With it, the measure that decides the path of a
  stream's bytes at Stage 2 ([ROADMAP](ROADMAP.md#open)): a 4K remux served to mpv by a local
  relay, its throughput and CPU, the first frame and seeks, against mpv fetching it itself.
- **Done when.** The owner has run it on the HP Laptop 17-ca2xxx (NixOS, niri) and brought the
  results back; the figures are in `docs/measurements.md`.
- **How to test.** The script tried in `agent-headless`; then by the owner.
- **Measured.** Cadence and display sync at 60 Hz on every cadence clip, the 4K HDR10 remux's
  memory and power, the first frame, mpv's idle window, the stream through a local relay. Runs of 2 to 5 minutes stand in for the
  floors' 30 minutes, which stay debt.
- **By hand.** The owner runs the laptop, about 2 hours, in one sitting or several.

### M1.6 — Windows

- **Goal.** The same on Windows.
- **Delivers.** The Windows montage decided (an ADR) and built; the bench on Windows installed on a
  disk of its own.
- **Done when.** Every floor of the bench holds on Windows on the high tier.
- **How to test.** The bench on Windows, run by the owner or with the owner's go.
- **Measured.** All of Stage 1's budgets on Windows.
- **By hand.** The owner runs Windows; agents never start the virtual machines.

### M1.7 — The player ready for the core

- **Goal.** Before Stage 2's core calls the player, the player gives what it will need, and holds
  over thousands of films.
- **Delivers.** From the architecture audit of 2026-11-17: typed error kinds, mapped from mpv's
  fixed list of `file_error` values; a start position given with `open` (open, then seek, is a
  race today); a query of what the device decodes; the report's codecs, formats and colours
  in Aerith's own types rather than mpv's names, so that the core and the interface bind to no
  engine's vocabulary before Media3 and AVFoundation join (from the review of 2026-12-13); a watchdog on mpv, a deadline on the oldest
  unanswered command through the engine thread's `recv_timeout`, with no timer at rest; a bound on
  the blocking write to mpv; a soak test of thousands of opens and stops, its descriptors and
  threads constant.
- **Done when.** Each with its test; the soak test runs in CI or, if too long, by hand with its
  figures kept.
- **How to test.** `cargo test`; the soak test.

### Stage 1's audit

Besides `audits.md`'s scope, from the architecture audit of 2026-11-17: the ADRs that amend one
another (0015 with 0018, 0020 and 0027; 0013 with 0023; 0014 with 0016; 0021 with 0025; 0002 with
0010) consolidated, one ADR stating each rule whole, as the method asks since 2026-11-16; the notes
on how things were measured moved from this file to `measurements.md`; a table of stability
scenarios in the ROADMAP's quality bar; a short `SECURITY.md`.

## Ideas

- Measure sync for real: capture the screen's beat with a photodiode or a camera, and the sound
  through a loopback, against the corpus's 20 ms beeps.

- Contribute to mpv the Vulkan render API its maintainers described, so that the video becomes a
  texture of the interface ([ADR-0003](adr/0003-mpv-in-its-own-process.md)).
- The player screen as uwui's screen of reference for glass over moving content.
- The logo drawn again as a true vector, the same flower, without the raster's stray specks: crisp
  at every size and a fraction of its 765 KB ([ADR-0010](adr/0010-the-logo.md)).

## Known debt

The known debt is in [`debt.md`](debt.md): it outgrew a page of this file. M1.4d pays the items of
the relay's robustness; Stage 1's audit triages the rest.

Finished stages move to `docs/history.md`, in a few lines each, so that this file holds the current
stage only, under about 2,000 words.
