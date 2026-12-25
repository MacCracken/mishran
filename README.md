# mishran

**मिश्रण — mixing / mixture**

Version: 0.6.0

Sovereign software **audio mixer + routing daemon** for AGNOS, written in
pure Cyrius. mishran is the multi-stream fan-in layer the agnostic audio
graph lacks: many per-app PCM streams flow in, get mixed / resampled /
routed, and leave through a **single** output writer to
[`vani`](../vani) — Linux ALSA/OSS or the agnos `snd` syscalls (#64-69).

It is PulseAudio / PipeWire's job done sovereignly, with **no daemon
bloat** and no C.

## Why it exists

The agnos `snd` surface is **single-writer** — there is exactly one
`snd_id` slot, and a second `snd_appl` writer was deliberately rejected.
So a desktop with more than one sounding app cannot just have each app
open the device. mishran **owns that single hardware writer** and fans
every app's stream in behind it: each application talks to mishran, and
mishran talks to the device. That is the whole point of the mixer.

## Scope

A working mixer and routing server. mishran fans many per-app S16 streams
into one mixed writer to a real `vani` sink, with per-stream and master
gain, linear resampling, and a routing server so that separate app
processes can share the one hardware writer.

What has been run:

- **Linux**: the test suites below, over a real loopback socket and a
  stand-in sound device. The programs that need a sound card (`mishtone`,
  `pump_probe`) are only built.
- **agnos 1.58.2 in QEMU**: the mixer in one process (`mishtone`), and two
  ordinary processes, server and client (`mishduplex` + `mishclient`), with
  the tone captured from the emulated sound card, on one CPU and on four.
  The daemon was run with two clients playing at once. Not on hardware.

> ⛔ An earlier claim that two processes had been proven on agnos is
> **retracted (2026-08-03)**: it rested on a kernel hook that forged the
> machine's network address. The hook and its smoke are deleted. See the
> notice at the top of `CHANGELOG.md`, and do not re-add the hook under any
> name. The QEMU runs above use no such hook.

The apps reach the server over TCP on the loopback address. On agnos that is
not the transport meant for local traffic. The channel calls (`chan_op`,
#97) are, but they cannot yet connect an app that the mixer did not start:
the operations for that (`CH_HANDOFF`, `CH_DIAL`) are reserved and not
implemented.

- `src/error.cyr` — `MishranErr` codes + `mishran_err_*` helpers.
- `src/stream.cyr` — `MshStream`: id, `MshFormat` (S16/F32), sample rate,
  channels, per-stream Q8 gain, and a single-producer/single-consumer
  sample ring (`msh_stream_new` / `msh_stream_write` / `msh_stream_read`).
  `msh_stream_release` gives a stream back.
- `src/mix.cyr` — `msh_mix`: integer fan-in over N S16 streams with
  per-stream gain, clamped once after the last stream.
  `msh_stream_read_rate` is the linear resampler the mixer uses; it carries
  its position from block to block. `msh_resample` converts one buffer.
- `src/route.cyr` — `MshRouter`: the **single-writer** owner of the one
  vani sink plus the registered stream table. `msh_router_pump` (blocking,
  for a program that feeds its own streams) and `msh_router_pump_nb` (for a
  daemon; it does not wait on agnos) mix + write to the device.
- `src/proto.cyr` / `transport.cyr` / `server.cyr` / `shm.cyr` — the TCP
  routing server and the `msh_client_*` app API. The samples travel in a
  shared buffer, the messages on the socket. `msh_server_tick` is the body of
  a daemon's loop.
- `programs/mishrand.cyr` — the daemon.

An app's side is short:

```
var c = msh_client_connect(48000, 2);   # 0 = no server
msh_client_write(c, pcm, frames);       # waits while the server is full; 256 frames or more
msh_client_drain(c);                    # waits until all of it has been mixed
msh_client_close(c);                    # without the drain, cuts off the rest
```

Not built:

- The F32 mix path. S16 is the working path, and `MSH_FMT_F32` is only a name.
- A pump on its own thread. On agnos this toolchain runs a thread's body
  inside `thread_create`, so the daemon's loop does both jobs.
- The local channel transport on agnos, described above.

## Place in the stack

```
  app  app  app  app          (per-app PCM producers)
   \    |    |    /
    v   v    v   v
   MshStream ring buffers      (src/stream.cyr)
        |
        v
     msh_mix  ── fan-in: sum + clamp + (resample) ──  (src/mix.cyr)
        |
        v
   MshRouter  ── owns THE single writer ──            (src/route.cyr)
        |
        v
      vani  ── ALSA/OSS (Linux) | snd #64-69 (agnos) ──
        |
        v
    hardware audio device
```

mishran sits **above** vani (it is a vani consumer) and **below** every
sounding application. It is a system library in the Sanskrit/Hindi naming
lane, a sibling of the other AGNOS audio pieces (`vani`, `shravan`,
`naad`).

## Consumers

- The AGNOS desktop / compositor (`aethersafha`) and any client that wants
  more than one app to make sound at once — they open an `MshStream`
  against a running `MshRouter` instead of the device directly.
- `jalwa` plays through `msh_client_*`.

A consumer pulls `dist/mishran.cyr` with a `[deps.mishran]` entry that names
a git tag. The stdlib modules it needs are listed in `dist/mishran.deps`. The
consumer's own `cyrius` pin must be 6.7.22 or later to build for agnos. On
Linux and Windows a program that calls `msh_client_connect` needs 6.7.9 or
later, and one that only mixes or serves needs 6.7.2 or later.

The sink, `vani`, is vendored: `vendor/vani-core.cyr` is a byte copy of
vani 1.3.2's `dist/vani-core.cyr`. The bundle does not carry it, and a
consumer gets the `audio_*` calls from the stdlib's `vani`.

## Build

```sh
cyrius deps                                        # vendor stdlib into lib/
cyrius build programs/smoke.cyr build/mishran-smoke
./build/mishran-smoke
```

## Test

```sh
cyrius test                                        # every tests/tcyr/*.tcyr
```

`mix` and `stream` cover the arithmetic and the ring, `sink` drives the pumps
and the daemon's loop against a stand-in device, `server` talks to a real
server over loopback, and `wait` covers interrupted writes. What is compiled
for agnos only, the way both sides wait there for a message, no suite covers:
it was measured on the kernel in QEMU (`CHANGELOG.md`, 0.6.0). CI also builds and
runs the self-checking programs in `programs/` that need no sound card.

## License: GPL-3.0-only
