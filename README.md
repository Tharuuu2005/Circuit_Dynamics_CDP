# SDR Link 7 — Encrypted File Transfer over ANTSDR E200 Radios

[![SDR](https://img.shields.io/badge/SDR-ANTSDR%20E200-blue)](#system-specifications)
[![Modulation](https://img.shields.io/badge/PHY-BPSK%20FDD-red)](#system-specifications)
[![Crypto](https://img.shields.io/badge/Security-AES--256--GCM-green)](#security-addressing-and-encryption)
[![ARQ](https://img.shields.io/badge/Transport-Selective%20Repeat%20ARQ-orange)](#transport-protocol-selective-repeat-arq)
[![GNU Radio](https://img.shields.io/badge/DSP-GNU%20Radio-lightgrey)](#radio-layer)
[![Python](https://img.shields.io/badge/App-Python%20%7C%20Qt-yellow)](#repository-structure)
[![Module](https://img.shields.io/badge/UoM%20ENTC-EN2130-lightgrey)](#team)

**SDR Link** is a two-PC, software-defined-radio file transfer system developed for **EN2130: Communication Design Project** at the Department of Electronic & Telecommunication Engineering, University of Moratuwa.

Each PC drives one **ANTSDR E200** and the pair form a full-duplex **BPSK FDD** link (3300 MHz / 3375 MHz). Files and folders are sent over the air **encrypted**, **verified on arrival** with SHA-256, and **resume by themselves** after a link drop. Messages (text, photos, files) and a 4 in a Row game run alongside on the same link.

[![SDR Link overview](media/infographic.png)](media/infographic.png)

**Project Media & Documentation:** [Field Demonstration Video](#) | [Final Technical Report](#) | [Final Presentation](#) | [Project Pitch](#)

> Replace the `#` links above with your Drive / `docs/` links.

---

## Highlights

- **Files and folders over the air.** Drag and drop, any size, folders arrive as a `.zip`.
- **Verified delivery.** SHA-256 per file; the history shows *Delivered, verified* only when the receiver's hash matched.
- **Survives link drops.** The transfer pauses while the link is down and continues with only the missing frames.
- **Everything encrypted.** AES-256-GCM on every frame (data, ACKs, beacons, messages, game moves) with replay protection.
- **Self-healing radio.** A watchdog restarts the radio if the process dies, stops reporting, or the link stays down after it had worked.
- **Double-click app.** `SDR Link.exe` finds the right Python and starts with no console window.
- **Telecom details hidden but complete.** A hidden radio-link panel (`Ctrl+Shift+D`) plus a 1-second telemetry CSV.

---

## System Specifications

| Parameter | Specification |
| --- | --- |
| **SDR Hardware** | 1× ANTSDR E200 per PC, connected by Ethernet (PC adapter `192.168.1.100 / 255.255.255.0`) |
| **Modulation** | BPSK only, 1 Mbit/s on air (`lean` profile: 2 samples/symbol, `robust`: 4 samples/symbol) |
| **Duplex** | Quiet FDD: node 1 TX at **3300 MHz**, node 2 TX at **3375 MHz** |
| **Raw PHY rate** | ~125 KB/s |
| **Measured throughput** | ~105–108 KB/s with encryption on (emulated link) |
| **Transport** | Selective Repeat ARQ with SACK, pacing at 98 % of PHY rate, up to 4 transfers in round-robin |
| **Encryption** | AES-256-GCM per frame, 32 bytes overhead per frame |
| **Addressing** | Random 32-bit address per node, set during pairing |
| **File blocks** | 512 KB blocks, 2 in flight, SHA-256 per file |
| **Frame payload** | Up to 1009 bytes (977 bytes on a lossy link) |
| **DSP framework** | GNU Radio (custom embedded Python framer, C++ AGC, interpolating FIR pulse shaping) |
| **App** | Python + Qt, runs on Windows |
| **Telemetry** | 40-column CSV, saved every second to `data\telemetry\` |

---

## Architecture Overview

```
 PC 1 (node 1)                                                     PC 2 (node 2)
 app: Files · Messages · 4 in a Row · hidden radio-link panel      (the same app)
   files.py   512 KB blocks, SHA-256 per file, continue after drops
   core.py    radio + watchdog, outbox, telemetry (1 s CSV)
   transport  SR-ARQ (SACK, pacing, quiet FDD), every frame AES-256-GCM with addresses
   phy        framer ─ BPSK ─ E200    TX F1 3300 MHz  ───────────►  RX F1
                                      RX F2 3375 MHz  ◄───────────  TX F2
```

The stack is built on the v5.3 engine: quiet FDD, Selective Repeat ARQ, a CPU-light radio, the `lean` profile and the radio watchdog.

| Layer | Module | Role |
| --- | --- | --- |
| **Application** | `app.py`, `ui/` | Qt app: Files, Messages, 4 in a Row, Settings, hidden radio-link panel |
| **File transfer** | `files.py` | Blocks, SHA-256, resume after drops, history |
| **Link engine** | `core.py` | Radio control, watchdog, outbox, settings, telemetry |
| **Security** | `secure.py` | Pairing, addresses, AES-256-GCM, replay protection |
| **Transport** | `transport.py` | Selective Repeat ARQ, pacing, quiet FDD behaviour |
| **Radio** | `radio.py`, `phy/`, `grc/` | BPSK modem in GNU Radio |

---

## Getting Started

### 1. Install (each PC)

1. **Hardware:** connect the E200 by Ethernet and set the PC adapter to `192.168.1.100 / 255.255.255.0`.
2. **Copy the files:** put the project folder on the PC.
3. **Run `Setup.bat` once.** It picks the Python to use, in this order:
   - your own conda environment, if you run `Setup.bat` from *Anaconda Prompt* after `conda activate <env>` and that environment has GNU Radio;
   - otherwise **radioconda**;
   - otherwise any Anaconda / Miniconda / Miniforge environment that has GNU Radio.

   It then adds the one missing package (`cryptography`) without touching numpy, Qt or GNU Radio, checks the E200, and puts an **SDR Link** shortcut on the desktop.
4. **Double-click `SDR Link.exe`.** If Windows blocks the unsigned `.exe`, use `Start SDR Link (no exe).bat` instead.

### 2. First start

- **Choose the node.** Make one PC node 1 and the other node 2.
- **Pair the two PCs.** On one PC choose *Create a new pairing key* then *Save a copy for the other PC…* (a USB stick is fine). On the other PC choose *Load the key from the other PC…*. Both PCs now show the same **pairing code**.
- **Wait for the link.** The radio starts by itself and the link connects as soon as both PCs are running.

### 3. Using the GRC flowgraph instead (viva)

1. Open `grc/sdr_link_phy_bpsk.grc`.
2. Set `node`, `duplex`, `f1` and `f2` to match the app.
3. Run it, then start `python app.py --no-radio`.

---

## Using the App

### Files (main page)

| Action | How |
| --- | --- |
| Send files | Drop them on the window or press `Ctrl+O` |
| Send a folder | Drop it or press `Ctrl+Shift+O` (arrives as a `.zip`) |
| Cancel | **Cancel** button on the transfer row |
| Link drops | Row shows *Paused: link down* and continues where it stopped |
| History | Every sent / received file, with **Open**, **Show in folder**, **Send again** |
| Received files | `data\received` (changeable in Settings) |

If there is no link, a card explains why in plain words (nothing heard from the other PC, different pairing key, this PC's radio not running, and so on).

### Messages and 4 in a Row

- **Messages:** text with a ✓ when delivered. Attach photos or files with the paper clip (`Ctrl+Shift+A`); photos show in the chat.
- **4 in a Row:** `Ctrl+N` starts a new game; `1–7` or a click drops a disc.

### Shortcuts

| Key | Action |
| --- | --- |
| `Ctrl+1…4` | Switch pages |
| `F1` | List every shortcut |
| `F11` | Full screen |
| `Ctrl+Shift+D` | Hidden radio-link panel |

---

## Hidden Radio-Link Panel (`Ctrl+Shift+D`)

Nothing about the radio appears on the normal screens. Everything lives in this panel (`Esc` closes it).

| Tab | What it shows |
| --- | --- |
| **Overview** | Node addresses and pairing code; TX/RX frequency, BPSK parameters, bit rate, RF bandwidth, duplex mode, TX attenuation / RX gain, radio speed (× real time), TX queue, dropped frames, overflows / underflows, automatic restarts; link state, round-trip time, speeds in and out, pacing, frames getting through each way, first-try delivery, frame size, resent / timeout / duplicate totals, rejected frames by reason |
| **Graphs** | Last 5 minutes at 1 s resolution: speed, round trip, frames getting through, radio speed |
| **Transfers** | Per file: size, seconds, KB/s, radio frames, frames resent, blocks resent, result |
| **Log** | Link, radio and transfer events |
| **Radio** | F1 / F2 / TX attenuation / RX gain applied live; profile and duplex for next start; restart this PC's radio |

All numbers are also written every second to `data\telemetry\<date>_node<N>.csv` (40 columns, opens in Excel) for reporting.

---

## Requirements Compliance

| Requirement | How it is met |
| --- | --- |
| **Unique addressing** | Random 32-bit address per node from pairing. Every frame carries destination and source in its authenticated header; frames from other addresses are dropped and counted. |
| **Encryption of everything** | AES-256-GCM on every frame: file data, ACKs, beacons, messages, game moves. Replay protection via per-frame counter and saved start epoch. |
| **Application** | File transfer for files and folders of any size, SHA-256 per file, cancel, history, resume after drops. Messages and 4 in a Row alongside. |
| **Link back up automatically** | App starts the radio itself; watchdog restarts it; transfers wait out a drop and continue with the missing frames. |
| **Double-click executable** | `SDR Link.exe` finds the right Python and starts with no console window; clear message if something is missing. |
| **Telecom details hidden but complete** | Hidden panel plus 1-second telemetry CSV. |
| **Clear, modern UI** | Drag-and-drop Files page, plain-language status, shortcuts for everything. |
| **BPSK only** | Unchanged radio. |

---

## Security, Addressing and Encryption

```
on the air:  A5 | type | dst addr(4) | src addr(4) | epoch(4) | counter(4) | AES-GCM(frame) | tag(16)
```

- The key and both addresses come from `data\pairing.key`. The app never shows the key; the **pairing code** is a short hash both PCs display for comparison.
- **Nonce:** source address | epoch | counter, which never repeats.
- **Receiver checks, in order:** addresses, then the GCM tag, then freshness (a 4096-frame window; older start epochs rejected). A recorded frame played back is dropped, even after a restart.
- **Cost:** 32 bytes per frame. Measured file transfer is about 105–108 KB/s with encryption on.

---

## File Transfer Engine

- **Blocks:** a file goes as 512 KB blocks, each verified, with two on the air at a time so the link stays full between blocks.
- **Offer first:** the receiver learns the name, size and SHA-256 before the blocks arrive and writes into a `.part` file. When everything is there it checks the SHA-256, saves the file and replies *done*.
- **Link drop:** the transport stops sending while it hears nothing and keeps its transfers. When the link returns, only the missing frames are sent. *Measured: a 4 MB file with the link cut for 25 s at 35 % finished using 1.09× the frames of a single copy.*
- **Restart mid-file:** if the receiving app was restarted, it picks the file up from its saved state.

---

## Transport Protocol (Selective Repeat ARQ)

```
DATA : A5 | 01 | src | dst | xfer(2) | seq(4) | total(4) | txn(1) | up to 1009 bytes
ACK  : A5 | 02 | src | dst | xfer(2) | cum(4) | nrecv(4) | flags | echo_seq(4) | echo_txn | SACK bitmap
HELLO: A5 | 03 | src | FF  | 0(2)    | t_send | t_echo | echo_age | frames sent(4) | share of peer's frames received(2)
```

A transfer is `meta_len(2) | JSON {kind, name, size, sha256} | bytes`, where kind is one of text, image, audio, file, game.

- **Selective Repeat with SACK:** every ACK is a full snapshot (cumulative point + 512-frame bitmap), so a lost ACK costs nothing.
- **Loss detection without timeouts:** frames arrive in order, so if a later frame is ACKed and an earlier one is not, the earlier one is resent at once.
- **Exact RTT:** each ACK echoes the exact transmission that triggered it.
- **Adaptive RTO** only for tail losses.
- **Pacing** at 98 % of the PHY rate with a delay-based safety valve.
- **Priority and fairness:** ACKs and beacons jump the queue; up to 4 transfers run round-robin so a chat line or game move never waits behind a photo.
- **Transport changes since v5.3:** no sending while the link is down; the give-up clock only runs while the link is up; a drop does not count as a lossy link; ACK clocks restart when the link returns.

---

## Radio Layer

The BPSK modem is a GNU Radio design in `phy/`, `grc/` and `radio.py`. Key design decisions:

| Block / setting | Problem in the original flowgraph | Change |
| --- | --- | --- |
| 1024-byte preamble | ~60 % of airtime was preamble | 4 bytes between back-to-back frames, 128 after silence (quiet FDD), 64 in TDD |
| PDU / tagged-stream chain | The sink pushes only full buffers, so ends of bursts sat unsent and caused false ARQ timeouts | One embedded Python framer (framing, CRC32, whitening, differential encoding) with a never-stopping sample stream |
| Byte-domain modulator | ~700 ms of buffered samples | Framer outputs symbols directly with small buffers |
| No scrambler | Long runs of identical bits broke timing loops (all-zero frames failed 25 of 30) | Whitening in the framer, additive scrambler on RX |
| No AGC | Loop gains depended on distance | Look-ahead feed-forward AGC (512 samples, O(1) per sample), now built from C++ blocks |
| Symbol sync / Costas bandwidths | Jittery, noisy | Retuned (sync BW 0.01, Costas BW 0.02) |
| Access-code threshold 0 | Differential decoding doubles bit errors | Threshold 3 |
| TX pulse shaper | Polyphase arbitrary resampler was the most expensive block | Interpolating FIR with the same RRC pulse (51.6 Msps vs 8.5 Msps) |
| Continuous FDD idle fill | A radio deafened by its own transmitter stayed deaf | Quiet FDD (below) |

### Quiet FDD

In classic FDD each radio transmits all the time. If one E200's transmitter leaks into its own receiver, that radio is partly deaf permanently, so data into it crawls while data out of it is fine. **Quiet FDD** keeps both directions live but silences a radio when it has nothing to send:

- After a data frame the framer sends idle symbols for 2048 symbols (2 ms), then goes silent; after an ACK or beacon it goes silent at once.
- A frame after silence gets a 128-byte burst preamble so the far receiver re-locks.
- The receiver ACKs per 32 KB instead of every frame, plus a double ACK when the sender pauses.
- A sender that stops hearing ACKs switches to "burst, then listen" for 15 s.
- Beacons carry frame counters so both apps show the share of frames getting through in each direction; a lossy direction automatically gets shorter frames.

| Test (no radios) | Old continuous FDD | Quiet FDD |
| --- | --- | --- |
| Emulated, radio 2 loses 75 % of frames while it transmits (into / out of radio 2) | 22 / 109 KB/s | **103 / 117 KB/s** |
| Emulated, radio 2 completely deaf while it transmits | 0 / 0 (fails) | **99 / 102 KB/s** |
| Modem sim, no deaf radio | 97 % / 76 % | 94 % / 97 % |

> Not yet measured on real E200s. `--duplex tdd` remains available as a slower fallback.

### Profiles: `robust` vs `lean`

On laptops where the PC-to-E200 link is a USB 2.0 port or USB 2.0 Ethernet adapter, moving samples to the E200 can become the bottleneck. The `lean` profile makes the same 1 Mbit/s BPSK signal with 2 samples per symbol instead of 4, halving PC-to-E200 traffic. Use the **same profile on both PCs**. A real Gigabit port (or USB 3 adapter in a USB 3 port) carries `robust` easily.

Run `python tools/speed_check.py` on each PC; you want `RESULT: OK` (1.5× real time or better).

---

## Test Results

All tests run without radios: `python tests/<name>.py`.

| Test | Result |
| --- | --- |
| `files_test.py` — 5 items (text, empty file, photo, 3 MB, folder), 25 s link cut mid-file, cancel; encrypted, 2 % frame loss | **PASS.** 3 MB at 104 KB/s of 125 raw; after the drop, 0 blocks resent (1.09× frames); cancel removes the partial file at the receiver |
| `secure_test.py` — encryption, tampering, wrong key, replay (also after restarts) | **PASS.** 1 MB + 0.5 MB both ways at 108 KB/s; 20 replayed frames all rejected |
| `e2e_sim_test.py` — through the real GNU Radio modem, encrypted, files both ways + messages | **PASS.** 0 rejected frames; messages 94 ms median (sim at ¼ hardware rate) |
| `arq_emulated_test.py` | **PASS.** 116 KB/s (4 MB), 115 KB/s the other way at the same time |
| `deaf_emulated_test.py` | **PASS.** Quiet FDD 101–116 KB/s both ways with a self-deafening radio |
| `phy_burst_test.py`, `phy_per_test.py`, `game_test.py`, `watchdog_test.py` | **PASS** |
| CLI over the emulated link | 1.4 MB at 107 KB/s, byte-identical |

Not run in the test environment: the `.exe` / `.bat` launchers on Windows and the real E200s.

---

## Troubleshooting

| What you see | What to do |
| --- | --- |
| *Nothing heard from the other PC yet* | Is SDR Link running on the other PC? One PC node 1 and the other node 2? Same pairing code? Then `Ctrl+Shift+D` on both: same F1 / F2, profile and duplex; *Radio health* should read about 1.00× |
| *The other PC uses a different pairing key* | Settings: save the key on one PC, load it on the other |
| *This PC's radio isn't running* | E200 plugged in and on? `Ctrl+Shift+D` → Log shows why (e.g. *Unable to create buffer*: another program holds the E200) |
| Radio health red: *transmitter below 1.00×* | `Ctrl+Shift+D` → Radio → profile `lean` on both PCs, save, restart both apps |
| One direction slow | `Ctrl+Shift+D` → Overview → *frames getting through*. Raise TX attenuation on the radio that receives badly; separate the antennas; move F1 / F2 further apart |
| *radioconda was not found* / *The app stopped at start* | Run `Setup.bat` (from Anaconda Prompt with your environment active if you use your own); details in `data\error.log` |

---

## Repository Structure

```
Circuit_Dynamics_CDP/
├── SDR Link.exe                 # Double-click launcher (source in tools/launcher/)
├── Setup.bat                    # One-time environment setup
├── Start SDR Link (no exe).bat  # Launcher fallback if the .exe is blocked
├── app.py                       # Qt application entry point
├── ui/                          # Files, messages, game, settings, hidden radio-link panel
├── files.py                     # File transfer: blocks, SHA-256, resume, history
├── core.py                      # Link engine: radio + watchdog, outbox, settings, telemetry
├── secure.py                    # Pairing, addresses, AES-256-GCM, replay protection
├── transport.py                 # Selective Repeat ARQ transport
├── radio.py                     # Radio process control
├── phy/                         # BPSK modem blocks (framer, AGC, ...)
├── grc/                         # GNU Radio Companion flowgraphs
├── cli.py                       # Headless: listen / text / send / bench
├── connect4.py, media.py        # Game rules, file kinds
├── config.py                    # Shared configuration
├── data/                        # Created at first start: key, settings, received files, telemetry
├── tests/                       # Test suite (see Test Results)
└── tools/                       # Utilities (speed_check.py, fake_radio.py, launcher source)
```

`tools/fake_radio.py` runs both nodes on a single PC for development without hardware.

---

## Future Improvements

- Measure quiet FDD on the real E200s and publish the on-air results.
- Higher-order modulation for more throughput (currently BPSK only by design).
- <!-- add your own roadmap items here -->

---

## Team

**Group: Circuit Dynamics**

| Member | Index | Contributions |
| --- | --- | --- |
| **Name** *(Team Lead)* | 24XXXXX | e.g. System architecture, transport, documentation |
| **Name** | 24XXXXX | e.g. PHY / GNU Radio, testing |
| **Name** | 24XXXXX | e.g. Application and UI |
| **Name** | 24XXXXX | e.g. Security, launcher, testing |

<!-- ![Team](media/team.png) -->
