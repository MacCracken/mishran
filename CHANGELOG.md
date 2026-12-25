# Changelog

All notable changes to **mishran** are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> ⛔ **RETRACTION NOTICE — 2026-08-03. Every "validated on agnos" claim in this file that cites
> `mishran-duplex-audio-smoke.sh` is a FALSE GREEN.** That smoke built its kernel with the
> `MISHRAN_DUPLEX_SELFTEST` hook, which assigned `net_ip = 0x7F000001` in the kernel before
> launching the peer. agnos puts `net_ip` in an outbound SYN's SOURCE, so a client dialling
> `127.0.0.1` normally gets a SYN-ACK that `tcp_find_conn` can never match; the hook forced
> src == dst so the handshake closed **only under the hook**. On an ordinary boot mishran's
> two-proc loopback path could not connect at all. The hook, its `build.sh` define and the
> smoke script were all **deleted 2026-08-03**. TCP-on-loopback is not the local IPC transport —
> the replacement is agnos's channel calls (`chan_op` #97; "`anu`" was a working name for them and
> survives in entries below), agnos `docs/development/planning/ipc.md` §9-§10.
> Individual claims below carry inline markers. History is preserved deliberately; do not cite it
> as proof, and do not re-add the hook under any name.

## [Unreleased]

## [0.6.0] - 2026-12-24

Seven of the eight faults 0.5.6 filed are fixed, and so are others found on the way. The eighth
was the two divides per output sample of the resampler: one is gone, and one stays because taking
it out gained nothing (under "Changed"). The figures marked "before" are 0.5.8 built with its own
6.7.18.

### Added

- `msh_server_tick(s)`: one round of a mixing daemon's loop, waiting included. `mishrand` is
  now a loop around it.
- `msh_client_drain(c)` and the message `MSH_DRAIN`: wait until everything written has been
  mixed. `msh_client_close` is a stop and always was: what the server still holds is not
  played. With two processes and a stand-in device on Linux, a client that wrote 73,728 frames
  and closed lost the last 1,024. With the drain none are lost. A server before 0.6.0 does not
  know the message and disconnects, which the client sees as -6.
- `msh_stream_release(s)`: give a stream and its ring back.
- `msh_stream_read_rate(s, out, frames, out_cap, out_rate)`: read a stream at another rate, with
  the position kept in the stream.
- `msh_router_blocks(r)`: how many blocks the device has taken.
- `msh_read_nb`, `msh_read_frame_nb`, `msh_write_now`: the socket calls of a server that does not
  wait.
- Test suites in `tests/tcyr/`: `mix`, `stream`, `sink`, `server` and `wait`, 497 assertions.
  Before, the repo had three self-checking programs in CI. CI now also runs the five probes
  that need no sound card.

### Fixed

- **One client could hold up all the others.** The server waited for the rest of a message or of
  an inline block. Half a header stopped it for 1.4 to 1.7 seconds, and an ordinary small inline
  block for 41 ms. It now takes what has arrived and goes on: both cost under a millisecond.
- **On agnos a silent client stopped the server for 30 seconds and was then thrown out.** The
  read there waits for the socket's timeout, and the old code took "nothing yet" for the end of
  the connection, and the end for "nothing yet". Measured on agnos 1.58.2 in QEMU: 30.0 seconds
  before, none now, and the client stays.
- **On agnos the end of the last sound was repeated for as long as nothing else played.** The
  sound card plays its ring round and round, and the daemon stopped writing when its last client
  left. It now keeps a little silence queued.
- **A client that writes less than a block at a time was full of holes.** The server took one
  message from each client and then mixed 1,024 frames, whatever had arrived. Two processes and a
  stand-in device on Linux, 48 kHz: a client writing 512 frames at a time was heard as half
  silence, one writing 256 as three quarters silence, and a 96 kHz client writing 1,024 as half
  silence. On Linux `msh_server_tick` now waits up to about 5 ms for a stream that is late, and in
  the same tests none of these clients has a hole. On agnos the pump holds the block back while
  the device has enough queued. A paused stream is not waited for.
- **On agnos with more than one CPU, a client got only one block across every 10 to 20 ms.** A
  block is one message and one answer, and both sides looked for them once per timer interrupt. A
  client that writes 256 frames, 5 ms of sound, at a time could not keep up. Both sides now wait
  with calls that end when the message arrives, and the server waits for all its clients at once.
  One second of sound in such writes took the client 2.1 s to hand over on two CPUs and 3.7 s on
  four, and now takes 0.45 s on either. That is agnos 1.58.2 in QEMU with the emulator's clock tied
  to the instructions it runs (`-icount`), so that the load of the host does not count. Under
  "Verified" is what was heard, and under "Still open" what is left for smaller writes.
  `programs/mishclient.cyr` no longer gives up its CPU after each block.
- **A mix that fits was clipped anyway.** Every stream was clamped as it was added, so
  20000 + 20000 - 25000 gave 7767 and the result depended on the order. The sum is clamped once
  and gives 15000.
- **44.1 kHz streams lost the last frame of every block and ran 0.085 % slow.** Ten blocks held
  ten silent frames, and now none.
- **A full stereo ring could swap left and right.** It ended on half a frame. A stream now takes
  whole frames only.
- **A stream was never given back.** The server lost 65,656 bytes per client that came and went.
  It now loses none.
- **An idle daemon on Linux held a core.** It went round 65,000 to 94,000 times in an idle second.
  Now it is 190 times.
- `msh_router_pump_nb` reports a sink that answers with an error. It took the error for "no room
  yet", so the sound stopped and every call still said `MISHRAN_OK`.
- `msh_write_all` waits for room on every target, and goes on after a signal.
- A stereo stream mixed into more than two channels no longer makes the mixer read past a frame.
  The channels past the second got samples of the next frames. The router's own sink is stereo, so
  only a program that calls `msh_mix` or `msh_mix_ws` itself could meet it.
- `msh_shm_create` answers -1 when the file cannot be given its size, and leaves no file behind.
- `MSH_WRITE_SHM` with a buffer id of 0 or less is refused. 0 would have been taken for "the
  samples follow on the socket".
- `mishrand` ends with 3 when the device has failed 50 times in a row. Before, it went on in
  silence.
- `programs/mishclient.cyr` prints nothing while it streams: a line on the agnos console can take
  longer than the server has sound queued.
- Every program ends through `SYS_EXIT`. Nine of the fourteen used the number 60, which on agnos is
  another call.
- `README.md` said that vani was not wired. It has been since 0.3.0.

### Changed

- **Toolchain `6.7.18` → `6.7.24`.**
- **`dist/mishran.cyr` needs a newer toolchain than 0.5.8's, which cyrius 6.6.19 could build.** For
  agnos it needs 6.7.22 or later, the first whose stdlib has `sys_epoll_set`: an older one refuses
  every program that includes the bundle. On Linux and Windows a program that calls
  `msh_client_connect` needs 6.7.9 or later, for `sock_set_nodelay`, and one that only mixes or
  serves needs 6.7.2 or later, for `const`. An app moves its own `cyrius` pin before its mishran
  tag.
- **`vendor/vani-core.cyr` is vani 1.3.2's**, a byte copy of its `dist/vani-core.cyr`.
- **On agnos `msh_router_pump_nb` writes silence as late as it can.** The server no longer waits
  for a client, so the pump comes round while a client is still a moment late, and silence written
  then is a hole in its sound. A block that some stream cannot fill now goes out only when fewer
  than 2,048 frames are left on the device, and a sound that follows silence starts with at least
  that much queued. If its first block is still arriving when the device needs one, silence goes
  in once more and the sound starts a block later. A daemon with its own loop should call it
  without streams too, or the end of the last sound repeats.
- `dist/mishran.deps` names one more stdlib module, `freelist`.
- A client that stops in the middle of a message keeps its place. Before, it was dropped after
  the wait described above, and the wait was the problem.
- The client's socket sends small messages at once (`TCP_NODELAY`).
- `msh_mix` and `msh_mix_ws` refuse a sink of more than 512 channels with
  `MISHRAN_ERR_FORMAT`. `msh_mix_ws` no longer needs its `inbuf`: the parameters stay, and 0 is
  fine.
- Mixing is faster. A block of 1,024 frames, the median of twelve alternating runs that each take
  the fastest of 400, on a busy machine, before → now: one 48 kHz stream 71 → 48 µs, eight
  503 → 243 µs, one 44.1 kHz stream 122 → 80 µs, eight 932 → 488 µs. In an earlier measurement
  the new compiler alone took about 15 % off.
- The resampler divides once per output sample and no longer once more per frame. An exact
  multiply in place of the last divide was tried and is not in: eight 44.1 kHz streams took
  542 µs a block with it and 518 µs with the divide, the medians of 24 alternating runs on x86-64.
  A rounded multiply took 504 µs and gave samples that are off by one. `msh_resample`, which the
  mixer no longer calls, is as it was.
- CI and the release workflow download the toolchain installer before they run it. Piped into
  `sh`, a failed download is an empty script that succeeds.

### Verified

- Two ordinary processes on agnos 1.58.2 in QEMU, `mishduplex` and `mishclient`, with no hook that
  touches the network. The emulated sound card captured the whole 440 Hz tone in eight runs of
  eight, four with one CPU and four with four.
- The daemon's loop on the same kernel with one, two and four CPUs, and a client that plays one
  second of sound in writes of 256 frames. The host was busy, with a load of 24 to 39 on its 16
  CPUs. Of 269 such sounds 265 came through whole. One had a hole of 5 ms, one had three of 5 ms,
  and two lacked 2,048 frames at one place. Those last are probably the emulator's, whose own sound
  buffer has that size. With the emulator's clock tied to its instructions 57 of 57 were whole.
- Two clients that play at the same time, each one second in writes of 256 frames, one on the left
  channel and one on the right. With the emulator's clock tied to its instructions 24 of 24 sounds
  were whole on two and four CPUs. On the busy host, now with a load of 50 to 85, 135 of 144 were
  whole: one lacked 2,048 frames, and eight, in three of twelve runs, had 5 to 28 holes each. On
  one CPU it depends on when the second program is started, see "Still open".
- In six runs two clients that never play were connected too, one that said hello and nothing else
  and one that had stopped in the middle of a header. The daemon served the others, and in the five seconds after
  the last of them nothing more was heard.
- Not run on agnos hardware, and on Linux not with a sound card.

### Still open

- The channel transport on agnos. An app that the mixer did not start cannot be given a channel:
  `CH_HANDOFF` and `CH_DIAL` are reserved and not implemented in agnos 1.58.2.
- Very small writes on agnos with more than one CPU. A client has one block under way at a time, so
  every write waits for an answer. On the busy host described above that took 0.7 to 1.8 ms for
  writes of 64 frames, which last 1.3 ms, and 5 sounds of 10 had holes. Writes of 128 frames were
  whole in 10 of 10. In an earlier round, under a higher load, writes of 128 were whole in 7 of 10
  and writes of 64 in none. With one CPU, or with the emulator's clock tied to its instructions,
  neither ever had a hole. An app should write 256 frames or more at a time.
- On agnos with one CPU, a program that is started in the first moments of a sound can put holes in
  it. In 36 pairs of clients started right after each other, ten of the first sounds had one to
  three holes, all of which began in the first 130 ms. Loading such a program, 225 KB, took 74 to
  103 ms with the emulator's clock tied, and at its start a sound has little queued. When the second program had been loaded
  before, or was started 0.2 to 0.45 s into the sound, none of 42 had a hole and one lacked 2,048
  frames.
- On agnos a piece of the last sound can be heard again when the daemon does not get to run for
  longer than the silence it keeps queued, 85 ms without a client. The sound card then goes on
  round its ring, which holds a third of a second. On the busy host a client started 0.4 s after
  the one before had ended was preceded by such a piece 56 times in 170, up to 170 ms long. When
  it was started 0.9 s after, by when the ring holds only silence, that happened in none of 80.
  With the emulator's clock tied to its instructions it never happened.
- The F32 mix path, and a pump on its own thread. agnos has threads since 1.58.0, but this
  toolchain's `lib/thread.cyr` runs a thread's body inside `thread_create` there.

## [0.5.8] - 2026-12-10

### Changed

- **Toolchain `6.6.2` → `6.7.18`.** No source file changed. mishran has no external `[deps.X]`,
  so the pin was the only manifest edit. Nothing in `src/`, `programs/` or `vendor/vani-core.cyr`
  uses a word 6.7.x reserved (`trait`, `const`, `true`, `false`, `do`, `dyn` appear only in
  comments). There is no `!` operator anywhere, so the 6.7.3 change that made a lone `!` a real
  operator changes nothing. There are no structs, narrow typed pointers, `f32` values or
  duplicate functions for the 6.6.16, 6.6.20, 6.7.6, 6.7.8 or 6.7.10 changes to reach.
- **`lib/` re-vendored from the 6.7.18 stdlib.** The closure is 38 files, and every one is
  byte-identical to the snapshot. The resolve now also writes a `cyrius.lock` (38 rows, the
  `cyrius 6.7.18` trailer), which mishran did not have under 6.6.2. Commit it: CI's
  `cyrius deps` writes the same file.
- **`dist/mishran.cyr` and `dist/mishran.deps` regenerated.** The bundle now opens with the
  compile-verified Requires block, so `include "dist/mishran.cyr"` compiles on its own. The
  sidecar lists 7 leaves (`syscalls alloc string vani fmt net result`), down from 23. Since cyrius
  6.6.18 it records only what compiling the bundle proves it needs: vani's transitive set (yukti,
  sakshi, patra, freelist, chrono, fs, hashmap, process) now comes in through `lib/vani.cyr`'s own
  Requires block. The test-only leaves (`assert`, `bench`) and the leaves the bundle's compile
  does not name directly (`thread`, `fnptr`, `vec`, `str`, `io`, `args`) no longer reach
  consumers. The verify reports no symbol
  undefined on any of its six targets. The manifest comment above the `[lib]` section that
  narrates the 14 → 23 sidecar history is left as written; the sidecar itself stays the
  authority.

### Verified (6.6.2 → 6.7.18)

- The `[build].entry` smoke builds and prints its banner. With `CYRIUS_DCE=1` it builds too.
  `cyrius vet` is clean, lint has 0 warnings and fmt shows no drift. `cyrius distlib --check`
  passes after the regenerate.
- Every `programs/*.cyr` builds for `--agnos`, all 14, before and after.
- Host builds: 13 of 14, up from 12. `programs/mishclient.cyr` now builds for the host because
  the 6.7.18 Linux stdlib defines `sys_sched_yield`; under 6.6.2 only agnos had it.
  `programs/mishduplex.cyr` still does not build for the host. It calls the agnos-only
  `sys_spawn_path`, which is expected for an agnos channel-band program.
- The RUN suites `mixwidth_test`, `pumpleak_test` and `readbudget_test` pass, and so does
  `smoke`. The host probes `gain_probe`, `resample_probe`, `serve_probe`, `shm_probe` and
  `client_leak_probe` also pass, and each writes byte-identical output before and after the
  move. `pump_probe`, `mishtone` and `mishrand` need audio hardware or run as daemons, so they
  were built but not run.
- No new compiler warning in any build.

## [0.5.7] - 2026-09-11

### Changed

- **Toolchain `6.5.36` → `6.6.2`.** Migrated to the `Result` value form:
  1 first-party file(s) changed. Every surface re-verified — build, tests, and any
  bench/fuzz/distlib target the repo ships.


### Fixed — `msh_router_pump` silently destroyed audio on any short sink write

`audio_write(dev, buf, frames)` returns the **frame count accepted**, or negative on error
(`vendor/vani-core.cyr:1051`; its agnos branch says so outright — "returns frames actually
accepted (may short if interrupted) — the same contract the Linux WRITEI path exposes, **so
callers loop**"). `route.cyr`'s own comment above the call site stated the contract correctly.
The code then ignored it:

```
var w = audio_write(sink, mixbuf, MSH_PUMP_FRAMES);
if (w == 0 - 32) { audio_prepare(sink); w = audio_write(sink, mixbuf, MSH_PUMP_FRAMES); }
if (w < 0) { return MISHRAN_ERR_SINK_WRITE; }
return MISHRAN_OK;
```

Only the sign was checked. Any `0 <= w < MSH_PUMP_FRAMES` returned `MISHRAN_OK` while
`MSH_PUMP_FRAMES - w` frames were discarded — and they were **unrecoverable**, because `msh_mix`
had already *consumed* those frames out of every registered stream's ring and `mixbuf` is a
per-tick allocation nothing revisits. Dropped audio, no error to the caller.

(The old XRUN retry itself was *sound*: it fired only when the **first** write returned exactly
`-EPIPE`, in which case nothing had been accepted, so replaying the whole block was correct. The
single defect is the unchecked short write.)

**This is PRE-EXISTING, not introduced by the 0.5.5 toolchain bump.** All eight `audio_*` entry
points were byte-identical in signature across vani 1.1.0 -> 1.2.2 (0.5.5 verified exactly that);
the defect is mishran's, and predates the bump. It was found *during* that bump and deliberately
left out of it as out of scope.

Upstream vani hit this same bug shape in `vani_play_from_ring` and fixed it at **1.2.0**
("destroyed audio on any short write", MEDIUM). Its remedy — peek the ring, write, then consume
only what the device accepted — **does not transfer**: a mixdown has no ring to un-consume, and the
`core` profile mishran vendors carries no `_vani_recovery_for` helper, so mishran owns this policy
itself. The policy adopted here is to **drain the remainder in-call**:

- loop while frames remain, writing `mixbuf + done * bpf` for `MSH_PUMP_FRAMES - done`, advancing
  `done` by the count actually accepted (`bpf = channels * 2`, S16_LE interleaved);
- `-EPIPE` re-prepares and replays **the remainder only**, not the whole block. This generalises
  the old once-only retry, and is load-bearing now that an underrun can arrive **mid-drain** with
  `done > 0`: replaying from the start there would re-send frames the device already took;
- a budget of `MSH_PUMP_WRITE_TRIES` (16) bounds **no-progress** attempts only — a zero-frame write
  or an XRUN. Attempts that accept frames are free, so a slow-but-draining sink is never failed,
  while a wedged one still terminates;
- exhausting that budget returns the new **`MISHRAN_ERR_SINK_SHORT`** (8, "sink short write"),
  distinct from `MISHRAN_ERR_SINK_WRITE` (7) so a caller can tell "the device rejected this" from
  "the device took part of it and stalled".

`msh_router_pump_nb` had a **related but different** flaw, and takes a **different** fix. It gates
on `audio_avail(sink) >= MSH_PUMP_FRAMES` first, so a short write there is anomalous rather than
routine — but it was still discarded silently by the same `if (wn < 0)`-only check. It must **not**
grow a drain loop: a loop-until-whole-block write is precisely what would hog the pump, stop
draining the concurrent client proc and starve the mix into silence (the serial-kstack invariant —
the kernel cannot preempt a blocking syscall). So it reports `MISHRAN_ERR_SINK_SHORT` and returns,
preserving the non-blocking contract. Carrying the remainder across ticks would need a router-owned
mixbuf with a pending offset — that is the existing `TODO(v0.2)` in the file, not this fix.

⚠ **Not verified against real hardware.** This host has no PCM playback node (`/dev/snd` has
`controlC0`/`controlC1` only), so `pump_probe`, `mishtone` and `mishrand` self-skip with
"no audio device" exactly as in 0.5.5 — `pump_probe` exits 2, its documented degrade-clean path.
**The fixed write path has therefore NOT been exercised against a real DAC**, and a short write is
by nature a hardware/timing event. What *was* verified is the loop itself, offline: the body was
transcribed verbatim against a scriptable fake sink, asserting on every call that it is handed
exactly `mixbuf + accepted * bpf` for exactly the remainder (no gap, no overlap, no re-send).
Cases: ideal one-shot drain; a 300-frames-per-call sink (the regression — pre-fix this returned
`OK` having emitted 300 of 1024) draining all 1024; a 1-frame-per-call sink draining all 1024
without tripping the budget; XRUN-then-drain replaying only the remainder; a wedged sink
terminating with `SINK_SHORT`; a hard error surfacing `SINK_WRITE`. All pass. That validates the
arithmetic and the termination bound — it does not substitute for a device.

RUN suites on this host: `gain_probe`, `resample_probe`, `shm_probe` (A/B/C), `client_leak_probe`
(0 bytes steady-state growth on both hot paths) and `serve_probe` all **PASS**. `cyrius build`,
`cyrius lint src/route.cyr` (2 untracked deferrals, both pre-existing — unchanged in count and
kind), `cyrius fmt src/route.cyr --check` (clean, no rewrite) and `cyrius distlib --check` green.
`dist/mishran.cyr` and `dist/mishran.deps` regenerated and committed together; the sidecar's 14
leaves are unchanged by this fix.

## [0.5.6] - 2026-09-01

A P-1 audit sweep of the whole codebase — memory safety, wire-protocol validation,
arithmetic, concurrency, resource lifecycle, audio correctness, refactor and performance —
and the repairs it justified. 51 raw findings collapsed to 18 distinct defects after
adversarial verification; **9 are repaired here**, the rest are filed below.

⚠ **Read this if you consume `dist/mishran.cyr`.** Three signatures changed and one struct
grew. See "Consumer-visible changes" at the end of this entry.

### Security — the wire is now validated. It was not before.

Every field `msh_server_service` reads off the socket was attacker-controlled and
**none of them were range-checked**. A malicious *or merely buggy* client process could:

- **Crash the mixer with one 32-byte message.** `MSH_HELLO` passed `rate` and `channels`
  straight into `msh_stream_new`. A negative channel count made `alloc(16384 * ch * 2)`
  return 0 (`lib/alloc.cyr` rejects size <= 0), `msh_stream_new` returned 0 unchecked, and
  the following `msh_router_add` stored an id through the null pointer. **Reproduced: exit
  139, SIGSEGV.** Now `rate` must be 8000..192000 and `channels` 1..2, checked *before*
  anything is allocated, and both `msh_stream_new` and `msh_router_add` are null-guarded.
- **Lock every future app out of the mixer, permanently, with 32 messages on one socket.**
  The `MSH_HELLO` branch was the only one with no state guard. A second HELLO built a
  second stream and overwrote the slot pointer, orphaning the first in the router table
  where no drop path could reach it — `msh_server_drop` only removes the id currently in
  the slot. 32 HELLOs filled all `MSH_MAX_STREAMS` slots for the life of the daemon. A
  re-HELLO is now refused with `MSH_ERR` and the client dropped.
- **Reach a null/undersized PCM buffer via `nframes`.** `nframes * channels * 2` overflowed
  i64 to a *negative* byte count, which sailed past the backpressure test (a negative is
  never >= a positive free count) and hit `msh_server_pcm`, whose `capacity >= need` test
  is satisfied by `0 >= negative` — so it returned the current scratch pointer *without
  allocating*, which on the first call is the initial 0. Both `MSH_WRITE` and
  `MSH_WRITE_SHM` now clamp `nframes` to 1..`MSH_SHM_BLOCK_FRAMES` **before the multiply**,
  `msh_server_pcm` rejects a non-positive `need`, and its documented `0`-on-OOM return is
  now checked at **all four** call sites (it was checked at none).
- **Act on another client's shm buffer.** The server used whatever `buf_id` a client named:
  it read that buffer into the caller's stream, ACKed it (releasing a credit its real owner
  never spent), and on abnormal drop **unlinked it**, breaking the owner's next write with
  ENOENT. The id is now **bound to the slot on first use** and a later mismatch is refused.
  ⚠ Scoped honestly: on Linux these are mode-0600 tmpfs files under one uid, so this is a
  confused-deputy robustness fix, **not a privilege boundary**. It matters more on agnos,
  where ids index a *global* kernel table of only 16 slots.
- **Inherit another client's arguments.** The server decodes every client into ONE reused
  `MshMsg` and no branch checked `argc`, so a short frame read whatever the previous decode
  left in the arg words. `msh_decode` now zero-fills unused args, and each opcode requires
  its exact arity. An unknown opcode is refused instead of silently ignored.
- **Pin the master gain.** `MSH_GAIN` was a bare `store64` of a wire value, and `sample * gain`
  is a plain i64 multiply evaluated *before* the S16 clamp — so a gain past ~2^48 wrapped
  and the clamp then saturated an already-garbage value, often to the **wrong rail**. Clamped
  to 0..4096 (+24 dB) on ingest, and defensively inside `msh_mix`.

### Fixed — a normally-exiting client killed the entire mixer (SIGPIPE)

The daemon writes to client sockets it does not control (an ACK on every consumed block).
SIGPIPE's default disposition is **terminate**, and the cyrius runtime installs no prologue
that changes it — so **a client exiting normally with a block unacked killed the mixer and
took every other app's audio with it.** Measured: a write to a pipe whose read end is closed
exits 141 (128+13); with `signal_ignore(SIGPIPE)` the write returns -EPIPE and the process
lives. The guard now lives in `msh_listen`/`msh_connect`, so every program gets it by
construction rather than by remembering, and the write errors it exposes are acted on.

### Fixed — 🔴 the mixer read streams at one channel width into a buffer sized at another

The highest-agreement finding in the sweep (7 independent lenses). `msh_mix` took the mix
width from **stream slot 0's client-supplied channel count** while `msh_router_pump` had
already sized `mixbuf` from the **sink's**. They disagreed in both directions:

- **Slot 0 narrower than the sink** — a mono client, which is jalwa's default whenever a
  file carries no channel count: `total` was half of `mixbuf`, so the mixer wrote only the
  first half of every block and **the DAC played uninitialised heap for the second half**.
- **Slot 0 wider than another stream** — `msh_stream_read` writes at the *stream's* own
  width into a scratch sized from slot 0's, **overrunning it by that ratio**.

`msh_mix` now takes `sink_ch` explicitly — the width is a property of the sink and the
caller already knows it. A narrower stream is **up-mixed** (mono broadcast to every output
channel) rather than refused; `msh_stream_read_cap` lets a caller state its buffer's real
capacity; and a per-stream failure now **skips that stream** instead of returning
`MISHRAN_ERR_OOM` out of the whole mixdown, which previously let one stream's bad luck
silence every app.

⚠ **Mono is accepted, not rejected.** Refusing non-stereo was the safer-looking option and
it is what the audit proposed. It was rejected on evidence: jalwa (`[deps.mishran]`,
`src/playback/audio.cyr`) passes the decoded file's channel count straight through and
**defaults to 1**, so refusing mono would break the primary consumer for a defect that is
mishran's, not its.

### Fixed — the audio hot loop leaked ~1.35 GB/hour

`msh_router_pump` allocated `mixbuf` every tick and `msh_mix` allocated a scratch (and, for
a rate-mismatched stream, an inbuf) on top of it — against a stdlib allocator that **has no
`free()` at all**. Measured **8192 bytes per tick**; at `MSH_PUMP_FRAMES=1024` and 48 kHz
that is ~47 permanently-retained buffers a second. **The daemon grew without bound for as
long as it played audio.** Both files' own TODOs already called for this fix.

All three buffers are now allocated **once** in `msh_router_new` and reused, the same
discipline `msh_server_new` already applied to the serving half. The resample buffer's
worst case is static *because* of the new HELLO rate validation — the two repairs depend on
each other. A new `msh_router_mixtick` seam holds the mix+gain stage so it is testable
without audio hardware.

⚠ **Sequencing mattered and is worth recording.** The width bug (above) had to be fixed
*first*. While the pump allocated fresh each tick, its overrun landed in virgin bump space
and corrupted nothing; hoisting the buffers to long-lived storage first would have converted
a garbage-audio bug into corruption of live objects.

### Mitigated — a partial message pinned the daemon (NOT a full fix)

`msh_try_read_msg` reads a 16-byte header non-blocking, but the moment one byte arrives it
finishes the frame with the **blocking** `msh_read_exact`. On the host that loop re-issued
`read()` on EAGAIN with **no wait at all**, and the retry budget was per-*call* while
`msh_read_exact` calls it afresh per chunk — so the budget reset on every byte received.
**8 bytes from an un-HELLO'd socket, then silence, pinned the single-threaded daemon on a
pegged core while the pump never ran and all audio stopped.**

Now: a short `nanosleep` after a hot-spin window, and a budget threaded through
`msh_read_exact` so it spans the whole logical message. Measured on the same stall that
previously burned ~2M syscalls at ~100% CPU: **1.27 s wall, 2% CPU**, then a clean drop.

⚠ **This bounds the damage; it does not cure it.** An attacker can re-trigger it on each
reconnect, so the daemon degrades from an indefinite hang to a repeatable stutter. The real
fix is a per-slot partial-message state machine so the poll path never blocks — filed below.

### Added — the CI test gate is no longer vacuous

CI globbed `programs/*_test.cyr` and `tests/tcyr/*.tcyr`; **neither matched anything**, so
the step exited 0 having run nothing (flagged in 0.5.5). Three real regression tests now
match that glob, and each is **mutation-proven** — deliberately reintroducing the defect
makes it fail:

- `programs/mixwidth_test.cyr` — mono in slot 0 must fill the whole stereo block (no stale
  heap) and be broadcast to both channels. Fails against the 0.5.5 width inference.
- `programs/pumpleak_test.cyr` — 0 bytes of heap growth across 200 pump mix ticks. Fails
  when a per-tick `alloc` is reintroduced.
- `programs/readbudget_test.cyr` — a partial message must return within budget, not spin.

### Verification

Clean gate at pin 6.5.36: `cyrius lint` clean over `src/` + `programs/`; `cyrius fmt --check`
clean; `cyrius vet` `0 untrusted, 0 missing`; `cyrius distlib --check` current; `CYRIUS_DCE=1`
build green with a valid ELF. Every program builds host + `--agnos` (`mishclient`/`mishduplex`
remain `--agnos`-only, unchanged since 0.5.3). An undefined-symbol sweep over every program x
{host, agnos, aarch64, win} is clean apart from those two.

RUN suites: `gain_probe`, `resample_probe`, `shm_probe`, `client_leak_probe`, `serve_probe`,
plus the three new tests — **all PASS**.

⚠ **What is NOT verified.** This host has no audio device, so `pump_probe`, `mishtone` and
`mishrand` self-skip and **the entire sink-write path is unexercised**: `audio_write`'s
short-write and XRUN handling, `audio_avail`'s real returns, and actual DAC pacing. The
8192 B/tick leak figure is measured; the ~47 ticks/s and ~1.35 GB/hour that follow from it
assume the DAC paces the loop as designed. **The agnos target is static-read only.** No
protocol fuzzing was done — specific hostile values were tested, not a generated corpus.

### Consumer-visible changes

- `msh_mix` takes a new final `sink_ch` argument. The allocating form is unchanged
  otherwise; the per-tick path should use the new `msh_mix_ws` workspace variant.
- `msh_router_add` returns a **negative** error instead of `MISHRAN_ERR_OOM`. The old value
  is literally `1` while `next_id` starts at `1`, so "table full" was bit-identical to
  "here is stream id 1" — a caller could not tell them apart. Test `id < 0`.
- `MshRouter` grew from **56 to 80 bytes** (three router-owned buffers). Every field is
  reached through an accessor; only code that hand-allocated or introspected a router by
  byte offset is affected. jalwa, the only in-tree consumer, uses the API and is unaffected.
- `msh_stream_read` and `msh_read_exact` keep their signatures; `msh_stream_read_cap`,
  `msh_read_exact_bud` and `msh_mix_ws` are additive.
- Clients sending `rate` outside 8000..192000, `channels` outside 1..2, `nframes` outside
  1..2048, a wrong `argc`, a second HELLO, or a shm id they did not bind are now **refused
  and dropped** where they were previously served.

### Filed, not fixed — the rest of the sweep

> The first seven are fixed in 0.6.0. Of the two divides in the last one, one is gone and one
> stays: see "Changed" there.

- **P1 `nonblocking-slot-read-state-machine`** — the real cure for the read stall above.
  Per-slot accumulation buffer, byte-offset/expected-length pair, resume path. 0.6.0.
- **P2 `mix-clamp-per-stream-not-post-sum`** — fan-in accumulates in S16 and clamps after
  *every* stream, so an in-range mix still clips and the output depends on connection order
  (20000 + 20000 - 25000 yields 7767, not 15000). Needs a wide accumulator.
- **P2 `resample-block-truncation-and-phase-reset`** — double integer truncation drops the
  last output frame of every tick for 44.1 kHz sources and runs them ~0.085% slow; the phase
  accumulator also resets per block. **This is jalwa's most common path.** Needs per-stream
  resampler state.
- **P2 `stream-never-reclaimed-on-drop`** — `msh_server_drop` reclaims fd, router slot and
  shm buffer but never the `MshStream` or its ring. There is no `free()` to call: the fix is
  a fixed pool of pre-allocated streams, not a missing call.
- **P2 `mishrand-idle-spin-host`** — the daemon loop's only wait is a `sys_sched_yield` that
  compiles out on the host, so an idle daemon with no client pins a core.
- **P2 `pump-nb-swallows-avail-error`** — `audio_avail` returning -1 takes the "no room yet"
  path forever, stalling the mix silently. agnos-only; cannot fire on the host.
- **P2 `write-all-agnos-only-wouldblock`** — `msh_write_all` encodes only the agnos
  would-block convention while both sibling read paths carry matched `#ifdef` pairs.
- **P3 `resample-div-per-sample`** — two integer divides per output sample where a Q32 phase
  step would do. ~0.15% of a core per resampling stream; no glitch today.

## [0.5.5] - 2026-08-31

### Changed — cyrius pin 6.5.5 -> 6.5.36

Thirty-one releases of catch-up.

⚠ **0.5.3 said "the pin was documentation, not enforcement". That is only half true, and the
half that is false matters.** Tested directly by pointing a scratch manifest at an uninstalled
`6.5.99`:

- **Verb dispatch IS enforced.** The `cyrius` wrapper re-execs into
  `~/.cyrius/versions/<pin>/bin/cyrius`, and on a missing pin it prints
  `error: cyrius.cyml pins version 6.5.99 but cyrius binary is not installed at ...` and stops.
  So **6.5.36 must be installed before this bump lands**, or every `cyrius` verb in this tree
  hard-fails. (The error advises `cyrius install <ver>`, which prints "Package registry not yet
  available" and does nothing — the working path is the curl installer CI already uses. Release
  `6.5.36` does carry `cyrius-6.5.36-x86_64-linux.tar.gz` **and** its required `.sha256`, verified
  against the GitHub API, so the CI install step is good.)
- **The COMPILER is not pinned.** `cycc` resolves through the `~/.cyrius/bin` symlink, not the
  versioned directory — so a pinned-6.5.5 tree really was being compiled by 6.5.36, exactly as
  0.5.3 warned. That half stands.

This bump closes the gap either way: before it, every build printed
`cyrius.cyml pins 6.5.5 but cycc is 6.5.36 — toolchain drift`, plus a warning that `./lib/`
shadowed the pinned snapshot with two stale bundles (`sandhi 1.9.8` vs pinned 1.9.9,
`vani 1.1.2` vs pinned 1.1.3). Both warnings are gone; `lib/` is now a clean `cyrius deps` resolve
against 6.5.36 (35 files, no subdirectories — `mkdir lib` in CI remains sufficient).

⭐ What the gap contained that a mishran reader should care about:
- **6.5.28** ⚠ **BREAKING for scripts:** `cyrius fmt` now **REWRITES FILES IN PLACE**. `--dry` is
  the old stdout-only behaviour. CI's `cyrius fmt "$f" --check` still does **not** write — verified
  by running the full `--check` sweep over `src/` + `programs/` and confirming `git status` stayed
  clean. The same release taught `cyrfmt` to track parentheses (canonical is 2 spaces per open-paren
  level, 4 accepted); mishran's existing files pass unchanged, so there is **no fmt churn** here.
- **6.5.28** `cyrius deps` read only the first **4095 bytes** of a manifest. `cyrius.cyml` is 2.2 KB
  so mishran was always under the cliff — but worth knowing before the manifest grows.
- **6.5.30** `cyrius distlib` emitted **no sidecar at all**, silently, when a manifest mentioned
  "stdlib" in prose. mishran's `[package] description` does not, and its prose mentions are on
  `#` comment lines, so the bundle was never affected — `dist/mishran.deps` has been emitted
  correctly throughout.
- **6.5.36** 🔴 enum constants ≥ 2^62 were silently corrupted in **6.5.31–6.5.35**. mishran declares
  no such constants, but anything in the stack built by those five releases should be rebuilt.
- **6.5.36** 🔴 on ELF-aarch64, `sys_pause()` issued `flock` and `sys_signalfd()` issued `fsync`.
  mishran calls neither; relevant to the aarch64 desktop target.
- **6.5.21 / 6.5.34** `CYRIUS_PKG_VERSION`, and then made to resolve from included files.

### Changed — vendored vani 1.1.0 -> 1.2.2

`vendor/vani-core.cyr` re-copied from vani's `dist/vani-core.cyr`. Still **vendored, not a git
`[deps.vani]`** — the 0.9.9-era reasoning in `src/lib.cyr` is unchanged.

The 1.1.0 -> 1.2.2 delta is **purely additive**: `audio_set_params_fmt` plus internal `_hwp_*`
interval helpers and `_alsa_phys_bytes_for_bits`. **Zero** public functions were removed, and all
eight `audio_*` entry points `route.cyr` calls — `audio_open_playback`, `audio_set_params`,
`audio_write`, `audio_prepare`, `audio_drain`, `audio_close`, `audio_write_nb`, `audio_avail` —
are **byte-identical in signature**. No call site changed.

⚠ vani's own `dist/vani-core.deps` declares a `tagged` leaf. Grepping every symbol
`lib/tagged.cyr` defines against the bundle finds **zero** references, so the sidecar over-declares
for the `core` profile. `tagged` is deliberately **not** added to `[deps].stdlib`.

### Fixed — `args` was a missing dependency, and every `--agnos` build had been warning about it

`lib/io.cyr`'s `getenv` delegates to `args_agnos.cyr`'s `_agnos_getenv` under
`#ifdef CYRIUS_TARGET_AGNOS` (the agnos ABI hands env on the stack, not via `envp`). `io.cyr` does
**not** include `args` itself, and mishran declared neither the leaf nor the include — so
**every** program in `programs/` emitted `undefined function '_agnos_getenv'` on `--agnos`.

**This was not introduced by the bump.** 6.5.5's `io.cyr` has the identical call at the identical
line. Two things hid it:
- **Locally**, `lib/` was a `cyrius lib sync --full` snapshot (99 files) that happened to contain
  `args_agnos.cyr`. The bump's `rm -rf lib && cyrius deps` resolve (31 files, now 35) drops
  anything undeclared — which is what made the gap visible.
- **In CI**, the resolve is already correct, but the only target built is the **linux** smoke
  program, and `_agnos_getenv` is unreachable there.

⚠ **And the root reason it could hide at all: `cyrius build` exits 0 on
`warning: undefined function`** — verified, including under `--strict`. An `--agnos` build with the
`args` dep deleted still prints `OK` and returns 0. Nothing in CI inspects build output, so CI
cannot catch the next one of these either. Worth a gate; not added here.

Fixed by declaring the leaf in `cyrius.cyml` `[deps].stdlib` and adding `include "lib/args.cyr"` to
`src/lib.cyr` (args.cyr is the public include point — it selects `args_agnos`/`args_macos`/`args_win`
by target itself). A full undefined-symbol sweep — every program in `programs/` x
{linux-x86_64, `--agnos`, `--aarch64`, `--win`} — now reports **zero** undefined symbols except the
known-and-documented `sys_sched_yield` / `sys_spawn_path` in `mishclient` / `mishduplex` on
non-agnos targets, which are agnos-only by design and unchanged since 0.5.3.

⚠ **Consumers must add `args` to their own `[deps].stdlib`.** `dist/mishran.deps` now declares
**14** leaves, up from 13.

### Changed — the dist gate now checks the sidecar it always should have

CI's dist staleness gate ran `cyrius distlib` then `git diff --quiet dist/mishran.cyr`, which gates
**only** the bundle. `dist/mishran.deps` is equally git-tracked, is what `cyrius deps` reads to
check a *consumer's* `[deps].stdlib`, and **drifted this very release** (13 -> 14 leaves) — a
sidecar-only drift passed that gate silently, and per cyrius 6.5.10 a wrong sidecar switches the
consumer-side check OFF. Replaced with `cyrius distlib --check` (6.5.36), which compares bytes,
covers both files, and writes nothing. Verified: exits 0 clean, 1 on a doctored `.cyr`, **and** 1
on a `.deps` with `args` removed — the exact case the old gate missed.

`release.yml` gets the same call, but as a **refusal** rather than a regeneration: `git archive HEAD`
packages the committed tree while the `cp dist/mishran.cyr` beside it copies the working tree, so a
bare `cyrius distlib` there could ship two different bundles under one tag, both attested by
`SHA256SUMS`.

### Verification

Clean-tree gate at the new pin, matching CI step for step: `cyrius lint` clean over `src/` +
`programs/`; `cyrius fmt --check` clean with no file rewritten; `cyrius vet programs/smoke.cyr`
`1 deps, 0 untrusted, 0 missing`; `cyrius distlib --check` current; `CYRIUS_DCE=1 cyrius build`
green with a valid ELF; `cyrius audit` reports fmt + lint clean.

Every program in `programs/` builds — `mishclient` / `mishduplex` on `--agnos` only, as ever.
RUN suites: `gain_probe` PASS, `resample_probe` PASS, `shm_probe` PASS (A/B/C),
`client_leak_probe` PASS (0 bytes steady-state growth on both hot paths), `serve_probe` PASS.
`pump_probe`, `mishtone` and `mishrand` self-skip with "no audio device" on this host — **the vani
sink path is therefore NOT re-verified against hardware by this release**, and 1.2.2's ALSA
hw-params changes are the part of the vani bump that most deserves a real device. Not a regression
claim either way; simply untested here.

### Known gate gaps — flagged, not fixed

- **The "Test (RUN suites)" step is vacuous.** It globs `programs/*_test.cyr` (none exist) and
  `tests/tcyr/*.tcyr` (no such directory), and both loops are `[ -e ] || continue`, so the step
  exits 0 having run nothing. The probes listed above are real and passing — but by hand.
- **The Lint step cannot see deferrals**, despite its own comment claiming "any `warn` line
  (warning or untracked-deferral) fails CI". Deferrals print as
  `  deferral line N: untracked ...`, which its `^[[:space:]]*warn ` grep never matches. There are
  **12** untracked deferrals in `src/` right now (mix 2, route 2, server 6, stream 2). Note
  `cyrius lint --strict-deferrals` is not plumbed through the wrapper; the raw `cyrlint` takes it.
- **`cyrius deps` prints nothing on success** at 6.5.36, so a partial resolve reads identically to
  a good one in the CI log.

## [0.5.4] - 2026-08-03

### Fixed — the transport retraction over-reached and claimed more than the evidence supports

0.5.3 retired the loopback:7701 transport correctly, but its retraction text in `src/transport.cyr`,
`README.md` and this file stated the handshake **"could never match"** / **"was FALSE for agnos"** as
unbounded facts. Those absolutes are not supported, and `dist/mishran.cyr` ships them to consumers.

**The corrected, scoped statement:**

- **Before `net_src_for` (agnos 1.56.34)** the handshake could not close on an ordinary boot: every
  outbound segment claimed `net_ip` as its source, so a SYN to 127.0.0.1 was answered on a 4-tuple the
  client's own conn could not match. Every agnos green from that era came off the `MISHRAN_DUPLEX_SELFTEST`
  kernel hook's `net_ip = 0x7F000001` assignment and **remains retracted** — the two-proc audio results
  included.
- **`net_src_for` fixed the source-selection mechanism**, and setu's equivalent path did connect un-rigged
  afterwards (`aethersafha-clients-test.py`, `connected: 2, presented: 2`, QEMU `-smp 1`, 2026-08-02).
  **mishran's own 7701 wire was never re-tested post-fix.** So the honest statement is that it was
  **never honestly demonstrated on agnos** — not that it could not work. Neither claim should be made.
- **The transport is retired as the WRONG PRIMITIVE for local IPC, not because it was broken.**
  Replacement is the agnos socket (`anu`), agnos `docs/development/planning/ipc.md` §9; the removal
  inventory is §10 of the same doc.

Changed: `src/transport.cyr` (file banner), `README.md`, this file, and `dist/mishran.cyr` regenerated
from source. **No code change** — comments, docs and the regenerated bundle only.

## [0.5.3] - 2026-08-02

### Changed — cyrius pin 6.4.61 -> 6.5.5

Toolchain catch-up across the whole desktop stack, cut together so the next burn runs binaries built
by ONE compiler rather than 6 different ones.

⚠ **The pin was documentation, not enforcement.** `cyrius build` compiles with the INSTALLED `cycc`,
prints a `toolchain drift` warning, and carries on — so this project was already being built by 6.5.5
before this bump. Verify provenance with `~/.cyrius/versions/<pin>/bin/cyrius` when it matters.

⭐ What the gap actually contained, for a reader deciding whether to care:
- **6.5.1** made overload-suffix arity a hard **error** where it used to warn. Latent arity
  mismatches are now build failures instead of silently-wrong code — good, and the reason this
  sweep surfaced real defects elsewhere in the stack.
- **6.4.75** fixed `fn_table` growth past 8192 silently corrupting six fn-indexed side tables.
- **6.5.0** added file-scoped `private` / per-item `public` — the first real answer to this
  ecosystem's duplicate-`fn`-silently-shadows hazard.
- **6.4.82** completed the agnos GPU syscall wrapper band to `#82`-`#95`, so `sys_gpu_shader_op`
  (#92) and `sys_gpu_modeset_op` (#93) no longer need a raw `syscall()` behind an `#ifdef`.

### Verification

Host + `--agnos` builds green; `gain_probe`, `resample_probe`, `shm_probe`, `client_leak_probe` all pass; every program in `programs/` builds. ⚠ `mishclient`/`mishduplex` build `--agnos` only, and always did — they call `sys_sched_yield`, which is agnos-only; this is unchanged by the bump (verified against the old 6.4.61 pin).

## [0.5.2] - 2026-07-12 — repin to cyrius 6.4.61 (the daemon is now leak-free end-to-end)

0.5.0/0.5.1 made mishran's own serving loop + client hot path alloc-free, but the
`client_leak_probe` still measured a non-zero `msh_server_poll` residual — the daemon's
accept loop dripping through **`net.cyr`'s `sock_accept`**, which allocated on every
would-block poll (a consumer-filed cyrius issue). **cyrius 6.4.61** fixes it
(`accept(NULL, NULL)` — the peer address was never read — plus a shared `_net_eagain()`
`Err` singleton for the would-block path, regression-gated by cyrius's
`tests/net_accept_no_leak.sh`). This patch repins mishran to receive it: the
`mishrand` mixer daemon that serves concurrent apps is now leak-free end-to-end.

### Changed

- **cyrius pin 6.4.49 → 6.4.61** — picks up the `net.cyr` `sock_accept` per-poll
  alloc-leak fix. With it, `programs/client_leak_probe.cyr` now measures
  **`msh_server_poll growth = 0 bytes`** over 20 000 blocks (was non-zero at 6.4.49) —
  the accept loop no longer drips. Probe labels + comments updated from
  "pre-existing residual" to "fixed in cyrius 6.4.61". All host probes
  (`serve_probe` / `shm_probe` / `client_leak_probe`) + the three `--agnos` daemon
  builds re-verified green.

## [0.5.1] - 2026-07-12 — the app-facing client's hot-path leak (mirror of 0.5.0)

0.5.0 closed the routing **server**'s per-poll / per-block heap leak; this patch closes
its exact **mirror on the app-facing `MshClient` API**. The client hot path allocated
from the bump allocator (which has no per-object free) on every audio block and every
ACK wait, so a long-running player — jalwa streaming a full playlist through the
two-proc mixer — slowly leaked the heap the same way the daemon did. Pure userland; the
wire and behaviour are unchanged (identical messages, identical flow) — only *where* the
message + wire buffers come from moved from a per-call `alloc` to client-owned reusable
buffers.

### Fixed

- **Unbounded client-side heap leak on the `MshClient` hot path (mirror of the 0.5.0
  serving-loop fix).** Every `msh_client_write` allocated a `MshMsg` (`msh_msg_new`,
  48 B) + a wire encode buffer (`msh_send` → `alloc(MSH_MSG_SZ)`, 48 B) per block, and
  every `msh_client_wait_ack` allocated a `MshMsg` + a wire read buffer (`msh_read_msg`,
  48 B) per ACK read — **~192 B/block** on a bump allocator that never frees (≈ 2 MB per
  4-min song; a full playlist accumulates on the agnos arena and eventually OOMs). Fixed
  with **client-owned reusable buffers** on `MshClient` (`MSH_CL_SZ` 48 → 64 B): one
  reused `MshMsg` (`MSH_CL_MSG`) + one reused wire scratch (`MSH_CL_WBUF`, `MSH_MSG_SZ`),
  both set once in `msh_client_connect` (the WELCOME message is repurposed as the reused
  `MshMsg`). New **alloc-free transport variants** `msh_send_buf` / `msh_read_msg_buf`
  take a caller-supplied wire buffer; `msh_send` / `msh_read_msg` stay as allocating
  wrappers for the one-shot connect handshake. The whole hot client path
  (`msh_client_write`, `msh_client_wait_ack`, and `msh_client_gain` / `_close`) now
  allocates **nothing** per block. A host leak probe (`programs/client_leak_probe.cyr`)
  measuring `alloc_used()` across **20 000 blocks**: `msh_client_write` growth **0 bytes**
  in steady state, versus ~192 B/block before. ~~Re-validated end-to-end on agnos
  (`mishran-duplex-audio-smoke.sh`: two concurrent procs, sustained tone to the DAC,
  RMS 2229 / PEAK 4448, no deadlock/regression).~~
  ⛔ **RETRACTED 2026-08-03 — this "re-validated on agnos" was a FALSE GREEN** produced by the
  `MISHRAN_DUPLEX_SELFTEST` kernel hook's `net_ip = 0x7F000001` assignment (see the notice at the
  top of this file). The **host** `client_leak_probe` result above stands; only the agnos leg is
  void. TCP-on-loopback is retired as a local transport — agnos `planning/ipc.md` §10.

### Added

- **`programs/client_leak_probe.cyr`** — host proof that the `MshClient` hot path is
  alloc-free. Single-process (no fork), it drives the real `msh_client_write` /
  `msh_client_wait_ack` against an in-process server, splitting the per-block
  `alloc_used()` delta into the client write (**must be 0**) vs the `msh_server_poll`
  residual. The poll residual is non-zero and **out of scope**: net.cyr's `sock_accept`
  allocs ~40 B on every EAGAIN poll (a `client_addr` + `addrlen` + `Err` Result) — a
  pre-existing per-poll leak in the materialized stdlib that also affects the `mishrand`
  daemon's accept loop, to be addressed in cyrius, not here.

## [0.5.0] - 2026-07-11 — PCM over shared memory + the serving-loop leak fix

The two-proc audio path now moves the PCM payload **off the TCP wire and onto a
shared-memory buffer** — the audio counterpart of setu's framebuffer present. Only a
tiny control message rides TCP; the samples travel through `sys_shm`. This lifts the
old inline-`MSH_WRITE` block ceiling (256 frames / 1024 B, forced under the ~2 KB agnos
loopback recv window): a client can now hand off blocks bounded by the shm buffer, not
the window. ~~Validated on agnos with 1024-frame (4096 B) blocks — larger than the whole
TCP window — reaching the DAC (`mishran-duplex-audio-smoke.sh`, RMS 2269 / PEAK 4448, no
deadlock).~~ Pure userland; no kernel change (the `sys_shm_*` syscalls #71-74 already ship,
the same ones setu's present uses).

> ⛔ **RETRACTED 2026-08-03 — the agnos validation above was a FALSE GREEN.**
> `mishran-duplex-audio-smoke.sh` passed only because the `MISHRAN_DUPLEX_SELFTEST` kernel hook
> assigned `net_ip = 0x7F000001`; without it the two procs could not complete a loopback
> handshake at all *in that era* (before `net_src_for`, agnos 1.56.34), so nothing was proven about block ceilings on agnos. Note also that "only a
> tiny control message rides TCP" is **not** the design going forward: local control messages
> move to the agnos socket (`anu`). The shm PCM payload path is unaffected by this retraction.
> See agnos `docs/development/planning/ipc.md` §9-§10.

This cut also **closes the serving-loop heap leak** the shm bite's adversarial-verify
pass surfaced (the `### Known` item that was pending): the routing server no longer
allocates in its per-poll / per-block hot path, so a genuinely long-running mixer daemon
(`mishrand` — e.g. jalwa streaming a full song) no longer OOMs mid-stream. See **Fixed**.

### Added

- **`src/shm.cyr` — out-of-band PCM buffers (`msh_shm_create/write/read/free`).** COPY-
  based, kernel/OS-owned, keyed by an integer id sent over the wire (no fd passing).
  `#ifdef CYRIUS_TARGET_AGNOS` → the kernel shm syscalls; Linux → a tmpfs file
  `/dev/shm/mishran-pcm-<id>`, so the whole path is Linux-first testable. Mirrors setu's
  `src/buf.cyr` 1:1.
- **`MSH_WRITE_SHM` (7) + `MSH_ACK` (8) opcodes** (`src/proto.cyr`). `MSH_WRITE_SHM`
  carries `[nframes, buf_id]` — the PCM is in the shm buffer, not on the wire; the server
  replies `MSH_ACK(buf_id)` once it has copied the block into the stream ring, releasing
  the buffer for reuse.
- **Single-buffer credit/ACK flow control** (`src/server.cyr` `MshClient`). The client
  owns one shm buffer (`MSH_SHM_BLOCK_FRAMES = 2048`) and reuses it only after the ACK
  (`msh_client_wait_ack`), so the reuse is race-free (the server copies out *before*
  acking) and a full server ring simply defers the ack — automatic real-time pacing with
  no socket-desync risk. `msh_client_write` splits large writes into ≤ block-size shm
  handoffs. `MshClient` grew to 48 B (buf id + in-flight flag); `msh_client_close` frees
  the buffer.
- **Server-side shm consume + latch** (`src/server.cyr` `msh_server_service`,
  `msh_srv_ack`). `MSH_WRITE_SHM` copies the block out of shm into the ring and ACKs; if
  the ring is full it **latches** the block (frame count + shm buf id in the client slot,
  no ack) and the PCM stays safe in the client-owned buffer until a later tick drains the
  ring and the pending-retry consumes + ACKs it. The per-client slot grew 24 → 32 B
  (`MSH_SLOT_SZ`, `pending_buf` at +24).
- **`programs/shm_probe.cyr`** — host proof: shm round-trip · client write → `WRITE_SHM`
  → ring + ACK (reuse-guarded) · backpressure latch → pending-retry → ACK. All PASS.

### Changed

- **`programs/mishclient.cyr`** streams **1024-frame** blocks (was 256) over the shm path
  — deliberately above the TCP window, to exercise the ceiling lift.
- **cyrius pin 6.4.10 → 6.4.49** — the `sys_shm_*` floor is 6.4.33; 6.4.49 matches vani
  (mishran's vendored sink source). Feature-floor bump, not chasing.
- The legacy inline `MSH_WRITE` path is **unchanged** (`serve_probe` still PASS) — the
  server still handles it; only the client API (`msh_client_write`) moved to shm.

### Fixed

- **Unbounded serving-loop heap leak (the pending `### Known` item, now closed).** The
  bump allocator has no per-object free, and nothing in the serving path called
  `alloc_reset`, so **every poll of an active slot leaked** a message struct
  (`msh_server_service`) + a 48 B wire read buffer (`msh_try_read_msg`, allocated even
  when nothing was pending) and **every consumed block leaked** a PCM copy-out (~4 KB /
  1024-frame stereo block) + the ACK's two structs (`msh_srv_ack` → `msh_msg_new` +
  `msh_send`). A forever-running `mishrand` daemon would OOM mid-stream; the bounded
  smokes (which exit in ~1.5 s) masked it. Fixed with **server-owned reusable buffers** on
  `MshServer` (`alloc(24) → alloc(56)`): one reused `MshMsg` for the poll/decode/reply
  path, one reused wire read buffer (`msh_try_read_msg` now takes it as a parameter), and
  a **grow-on-demand PCM copy-out scratch** (`msh_server_pcm` — alloc'd once, reused across
  blocks). `msh_srv_ack` is now **alloc-free**, encoding the fixed 3-word ACK straight into
  a caller-supplied buffer (the server's read buffer, free by the time an ACK is sent). A
  host leak probe measuring `alloc_used()` across **20 000 blocks**: server heap growth
  **0 bytes in steady state** (a one-time 1 KB scratch warmup), versus ~1.2 KB/block
  (≈ 24 MB) before. Deliberately **no per-tick `alloc_reset`**: `HELLO` allocates persistent
  stream/ring state (`msh_stream_new`) inside the loop, which a blanket reset would
  reclaim out from under live streams. ~~Re-validated end-to-end on agnos
  (`mishran-duplex-audio-smoke.sh`, incl. a ~10 s long-run variant, sustained tone to the
  DAC, no deadlock/OOM).~~
  ⛔ **RETRACTED 2026-08-03 — FALSE GREEN** (`MISHRAN_DUPLEX_SELFTEST` `net_ip = 0x7F000001`
  rigging; see the notice at the top of this file). The 20 000-block **host** leak measurement
  above stands — only the agnos long-run leg is void.
- **Orphaned client shm buffer on abnormal client drop.** A client that vanished without a
  `BYE` (crash) left its one out-of-band shm buffer unreclaimed for the daemon's lifetime.
  Low-severity on Linux (a stray tmpfs file), but a real hazard on agnos, whose kernel has
  only `SHM_MAX = 16` shm slots — 16 crashed clients would exhaust them and refuse all new
  connections. The server now tracks each client's last-announced buffer (`last_buf`; the
  per-client slot grew 32 → 40 B) and frees it on an **abnormal** drop; a clean `BYE` zeros
  it first so the client's own `msh_client_close` free stays authoritative (avoids a
  double-free that could hit a since-reused slot id).

## [0.4.1] - 2026-07-10 — two-proc audio on agnos (cooperative yield) ⛔ agnos claim RETRACTED

> ⛔ **RETRACTED 2026-08-03 — the headline claim of this version is a FALSE GREEN.** "Two
> concurrent processes share the hardware writer **on agnos**" was demonstrated exclusively by
> `mishran-duplex-audio-smoke.sh` under the `MISHRAN_DUPLEX_SELFTEST` kernel hook, which assigned
> `net_ip = 0x7F000001` so the client's loopback connect could match a 4-tuple it otherwise never
> could. Hook, define and smoke were deleted 2026-08-03. What **survives**: the cooperative-yield
> mechanism itself (`msh_router_pump_nb`, the `sched_yield` backoffs) is sound engineering and is
> unchanged — it simply has no valid agnos demonstration and must be re-proven over the agnos
> socket (`anu`). What **dies**: the TCP-loopback wire as mishran's local transport, and the
> sub-window chunking workaround built to accommodate it. See agnos
> `docs/development/planning/ipc.md` §9-§10 and `planning/blocking-syscall-concurrency.md`.

Two concurrent processes can now share the one hardware writer through the mixer on
agnos — an app streams to the daemon over the loopback wire while the daemon mixes to
vani, with no deadlock. The fix is pure userland (no kernel-logic change); see the
agnos planning note `docs/development/planning/blocking-syscall-concurrency.md`.

### Added

- **Two concurrent procs play through the mixer on agnos — the cooperative-yield fix.**
  The two-proc audio path (a separate app streaming to the mixer daemon over the
  loopback wire) deadlocked on agnos: a blocking `audio_write` in the pump — and the
  client's blocking `sleep_ms` send-backoff — held the CPU with preemption disabled,
  and the kernel *cannot* preempt a blocking syscall (the shared per-CPU syscall kstack,
  the serial-kstack invariant), so whichever proc blocked starved the other. Fixed
  entirely in userland (no kernel-logic change) with the proven cooperative-yield
  pattern (`sched_yield` #44, the 1.53.9 setu-present cure):
  - `src/route.cyr` — new **`msh_router_pump_nb`** for multi-proc daemons: on agnos,
    emit a block **only when the DAC ring has room for a whole block** (`audio_avail`
    #69), write it NONBLOCK (`audio_write_nb` #66), else return without mixing so the
    daemon stays responsive to its clients; never a blocking, pump-hogging write (Linux
    delegates to the blocking pump). The original `msh_router_pump` stays **blocking** —
    single-proc feed loops (mishtone) rely on it to pace to real time. `mishrand` +
    `mishduplex` now pump via `_nb`; mishtone (single-proc, RMS 3700) is unchanged.
  - `src/transport.cyr` — the agnos send/recv would-block backoffs (`msh_write_all`,
    `msh_read_blk`) now `sys_sched_yield` instead of `sys_sleep_ms`, so a stalled proc
    donates its slice to the peer that must drain it instead of spin-sleeping preempt-off.
- **Server-side flow control — WRITE-payload backpressure latch.** `src/server.cyr`
  `msh_server_service` now defers a WRITE payload when the target stream ring can't hold
  it: it latches the frame count (`pending_frames` in the client slot) and leaves the
  bytes in the socket so TCP backs up and the client's write blocks — real-time pacing
  without dropping audio or desyncing the frame stream (the latched count gives the
  payload's exact length when the ring drains). A chunk larger than the whole ring is
  read lossily rather than deadlocking. Pairs with the client's `sched_yield` send
  backoff so the two procs stay in lockstep.
- **Two-proc audio proof — `programs/mishduplex.cyr` (server) + `programs/mishclient.cyr`
  (client).** The mixer server binds loopback:7701 + opens the vani sink, then
  `spawn_path`'s the client (the desktop server-first ordering — bind before the client
  connects); the client streams a square-wave tone over the real TCP wire; the server
  mixes it to vani. ~~Driven on agnos by a `MISHRAN_DUPLEX_SELFTEST` kernel hook (agnos
  `kernel/core/main.cyr`, **post-`sched_active`** so two procs actually run concurrently)
  and captured by `agnos scripts/mishran-duplex-audio-smoke.sh`: **RMS 2116, PEAK 4448**
  (thresholds 800/3000), `hda: stream running`. PCM is chunked below the 2 KB agnos TCP
  loopback window (256 frames/write) + `sched_yield`-paced so `sock_send` #48 fits the
  recv buffer instead of blocking preempt-held — a wire constraint, not a mixer one (see
  Notes). Proves: two concurrent ring-3 procs, real loopback handshake, cooperative
  mix-to-DAC, no deadlock, no starvation.~~

  ⛔ **RETRACTED 2026-08-03 — THIS PROOF PROVED THE HOOK, NOT THE PATH.** The
  `MISHRAN_DUPLEX_SELFTEST` hook assigned `net_ip = 0x7F000001` in the kernel, which is the only
  reason "real loopback handshake" ever closed; on an ordinary boot it could not. The hook, its
  `build.sh` define and `mishran-duplex-audio-smoke.sh` are **deleted** — do not look for the
  script and do not re-add the define under any name. The RMS/PEAK numbers are not evidence of a
  working two-proc path on agnos. `mishduplex.cyr` / `mishclient.cyr` remain in `programs/` as
  the shape to re-target onto the agnos socket (`anu`); the sub-window chunking note above is
  a retired accommodation to a transport that is itself retired. See agnos
  `docs/development/planning/ipc.md` §9-§10.
- **Agnos audio proof — the mixer plays on the sovereign kernel.** `programs/mishtone.cyr`
  opens the vani sink via an `MshRouter`, registers two app streams at different Q8 gains
  (440 Hz @ unity + 660 Hz @ -6 dB), and mixes them frame-by-frame down to the sink. Driven
  on agnos by a `MISHRAN_AUDIO_SELFTEST` kernel hook (agnos `kernel/core/main.cyr` +
  `scripts/build.sh`) and captured by `agnos scripts/mishran-audio-smoke.sh`: the mixed tone
  reaches the HDA DAC — **RMS 3684, PEAK 6671** (thresholds 800/3000), `hda: stream running`.
  Proves the whole path — fan-in + gain + `msh_router_pump` → vani `audio_*` → kernel
  `snd_*` #64-69 — on-device, not just numerically.

## [0.4.0] - 2026-07-10 — the routing server

Apps can now route audio THROUGH mishran instead of grabbing the single hardware writer:
a TCP-loopback server + the app client library + a runnable daemon.

### Added

- **`mishrand` — the runnable mixing daemon** (`programs/mishrand.cyr`). Opens the vani sink,
  listens on loopback:7701, and runs the real-time loop: `msh_server_poll` (accept + drain each
  client's PCM into its ring) + `msh_router_pump` (mix every stream → the sink; `audio_write`
  paces the loop to real time). Composes the two proven halves — serve_probe (serving) and
  pump_probe (pumping). No audio device → a clean degrade (reports + exits 2, no busy-spin).
  Builds `--agnos`.
- **Routing server + app client — apps route THROUGH the mixer.** mishran gains a TCP-loopback
  server (port 7701) so many apps share the one vani writer instead of each grabbing it — the
  reason the mixer exists. New modules: **`proto.cyr`** (wire messages — `HELLO`/`WELCOME`/
  `WRITE`/`GAIN`/`BYE`, 8-byte words plus a raw S16 PCM payload after `WRITE`), **`transport.cyr`**
  (listen/accept/connect/send/recv over cyrius `net.cyr` — cross-platform: Linux BSD sockets +
  agnos TCP band #47/#56/#57, modeled 1:1 on setu's transport), and **`server.cyr`** — an
  `MshServer` that accepts clients, maps each to one `MshStream`, and dispatches
  `HELLO`→register / `WRITE`→ring / `GAIN`→volume / `BYE`→drop, plus the app-facing
  `msh_client_connect`/`_write`/`_gain`/`_close` library a player like jalwa links.
  `msh_server_poll` services every client non-blocking alongside `msh_router_pump`. Verified by
  `programs/serve_probe.cyr` over real loopback (single-process, no fork): connect → HELLO/WELCOME,
  a WRITE + PCM payload lands in the router's stream ring (samples = 1234), and GAIN is applied
  (= 128) — all green; builds `--agnos`. Added `result` + `net` to the stdlib set.

## [0.3.0] - 2026-07-10

First tagged release — the pre-1.0 mixing kernel. Rolls up the previously-unreleased
0.1.0 scaffold and 0.2.0 sink/gain work plus the resampler below.

### Added

- **Linear resampler + per-stream rate reconciliation.** `msh_resample` is now a real
  per-channel linear interpolator (integer phase accumulator, no float): it up/downsamples
  an S16 block from any input rate to the sink rate. `msh_mix` gained a `sink_rate` argument
  and reconciles each stream to it — a stream at 44.1k (or any rate) is resampled to the
  router's 48k before the gain-scaled sum, so heterogeneous app streams fan in correctly
  (what a player like jalwa needs). Verified by `programs/resample_probe.cyr`: 2× upsample
  interpolates exactly, 2× downsample decimates, and a 24k stream through a 48k sink stays
  constant. Anti-alias filtering on downsample + an F32 path remain TODO.
- **Per-stream + master gain — "control outputs."** Each `MshStream` now carries a
  Q8 fixed-point gain (`+64`; 256 = unity, 128 = -6 dB, 512 = +6 dB, 0 = mute), and
  `msh_mix` scales every stream by its gain during fan-in. The `MshRouter` carries a
  **master** output gain (`+48`) applied to the mixed block in `msh_router_pump` via the
  reusable, sink-free `msh_apply_gain`. `msh_stream_set_gain` / `msh_router_set_gain` are
  the control surface — so a desktop can set each app's level and a master level before
  the single hardware write. Integer-only (matches the S16 mixing ethos; no float).
  Verified by `programs/gain_probe.cyr`: per-stream gain, master gain, the S16 clamp on a
  boosted overlap, and mute are all numerically exact; builds `--agnos` (the gain math is
  platform-identical, so the host proof carries).
- **vani output sink wired — first real device write.** The `MshRouter`'s
  single-writer sink slot now opens and drives a real `vani` PCM device:
  `msh_router_open(r, card, device)` (`audio_open_playback` → `audio_set_params`
  at the router's rate/channels/S16_LE → `audio_prepare`), `msh_router_pump`
  streams the mixed block through `audio_write` with `-EPIPE` XRUN recovery
  (re-prepare + replay once — the cyrius-doom / dhvani idiom, since the core
  `audio_*` shim leaves recovery to the caller), and `msh_router_close`
  drains + closes. `MISHRAN_ERR_SINK_WRITE` distinguishes a hard write failure
  from `MISHRAN_ERR_NO_SINK`.
- **`vendor/vani-core.cyr`** — vani's `dist/vani-core.cyr` core profile
  (`audio_*` PCM shim) vendored as a single committed file, compiled against
  mishran's own stdlib list. Not a git `[deps.vani]` (that drags in vani's full
  `[deps].stdlib` — yukti/patra/chrono — the shim never needs). Mirrors
  cyrius-doom / -polyomino / -bb. Provenance: vani 1.0.0.
- **`programs/pump_probe.cyr`** — a silent real-hardware probe: router +
  one silent stream → open sink → pump N ticks → drain + close. **Confirmed
  working on real hardware** (2026-07-06): sink open → pump → drain clean.
  Degrades clean (exit 2) when no audio hardware / `audio`-group access.

### Changed

- **cyrius pin `6.4.7` → `6.4.10`** (ecosystem parity with vani 1.0.0).

## [0.1.0] - unreleased

### Added

- Repo scaffolded: pure-Cyrius software audio mixer + routing server that
  fans many per-app PCM streams into one mixed/resampled writer to vani —
  buildable skeleton with `MshStream` ring buffers (S16), a real
  sum-and-clamp `msh_mix` fan-in, and the single-writer `MshRouter`
  (`error.cyr` / `stream.cyr` / `mix.cyr` / `route.cyr`; `smoke.cyr` links
  the full include chain green). Real resampling, per-stream gain, the F32
  path, and the `vani` sink are deferred to later cycles.
