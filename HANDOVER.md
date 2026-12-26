# Handover: MIDI file playback to an external device from Strawberry

> Machine-generated document: written by Claude Opus 5.6 (claude-opus-5-6), 23 December 2026.
> Facts marked **[tested]** were confirmed by running code, **[source]** by reading the source. Anything marked **[proposal]** has not been agreed with the user.

## 1. Goal and starting point

Let the Strawberry music player play a `.mid`/`.midi` file to an external General MIDI device through one chosen ALSA sequencer port.

Two pieces of work:

1. **`alsamidisink`**: a GStreamer sink element that sends MIDI events to an ALSA sequencer port.
2. **Strawberry integration**: recognise MIDI files, build a MIDI pipeline, choose a port, support play, pause, stop and seek.

**Status: no project code exists yet.** The original plan has been reviewed and corrected; this document includes the corrections and replaces the plan where they differ.

**Start with milestone 1, the standalone sink.** Do not change Strawberry until the sink passes its tests from `gst-launch-1.0`.

Out of scope: hot-plug and reconnect, latency calibration, multi-port or per-channel routing, device identification, SoundFont synthesis, a polished settings UI.

## 2. Working rules from the user

- **Platform:** Ubuntu LTS, VS Code. Add a suitable `.vscode` directory (tasks, launch, settings) to new projects.
- **Repository copies:** put them in a folder called `working` under the parent of the directory where the project exists, e.g. `<parent>/working/strawberry`. The original is updated when there is a push to the online repository.
- **Generated notice:** every file written from scratch carries a comment saying it is machine generated, naming the model and version that wrote it. Before adding such a notice to an existing file, such as Strawberry's, ask the user.
- **Pushing:** do not push, open a pull request or file an upstream issue unless the user asks.

### C/C++ layout for new, standalone code

- Tabs, 3 columns wide. LF line endings. Newline at end of file.
- Allman braces: each brace on its own line, level with the outer scope. No single-line functions, blocks or enums.
- One blank line between functions and other definitions.
- `case` labels indented one level inside the `switch`. Each case body has its own `{ }` block, level with the label, with `break;` after the closing brace.
- Comment every fall-through. No automatic line wrapping.

In files that belong to Strawberry, follow Strawberry's own `.clang-format` and read its `CLAUDE.md` and `CONTRIBUTING.md` first. If the sink is later offered to GStreamer, reformat that copy to GStreamer's style.

## 3. What was checked

| Item | Version |
|---|---|
| Strawberry | master, commit `2bc1a0c` (20 Dec 2026) |
| GStreamer source | main, commit `d6e5712` (23 Dec 2026) |
| GStreamer used for tests | 1.24.2 (Ubuntu 24.04 packages) |

- GStreamer's ALSA plugin has `alsamidisrc` but no MIDI sink. **[source]**
- Strawberry has no MIDI support. **[source]**
- The test environment had no ALSA devices, so **nothing has been sent to a sequencer port or real hardware**.
- The user's GStreamer version is unknown. Run the probe in the appendix on their machine before relying on the results below.

## 4. How `midiparse` really behaves

These facts define what the sink must do.

| # | Fact | Consequence |
|---|---|---|
| 1 | Its output caps are `audio/x-midi-event`, singular. The original plan's `audio/x-midi-events` fails to link. **[tested]** | Use the singular name in the pad template. |
| 2 | It sends one event per buffer, status byte first, with a PTS. **[tested]** | No reassembly of channel messages is needed. |
| 3 | It adds a `0xF9` tick buffer every 10 ms. **[tested]** | Drop them. |
| 4 | Running-status events carry one extra byte, the start of the next delta time. **[tested]** | Trim every channel message to the length its status implies. |
| 5 | SysEx arrives as `F0 ... F7`. **[tested]** | Send as SysEx. |
| 6 | An `F7` escape or continuation packet keeps a leading `F7` that is not part of the data. **[tested]** | Strip it and send the remaining bytes. |
| 7 | The seeking query says "not seekable", but a flushing seek succeeds. **[tested]** | Do not use that query to decide whether seek is possible. |
| 8 | After a seek it restarts from zero, and `GstBaseSink` passes on the earlier events in one burst rather than dropping them. **[tested]** | See "Seek" in section 5. |
| 9 | It rejects format 2 files and SMPTE time division. **[source]** | Report a clear error; do not try to support them. |
| 10 | It answers duration and position queries. **[source]** | Strawberry can show track length and position. |

**Fact 4 causes audible errors.** A running-status program change to 41 came out as `c0 29 05`. ALSA's encoder reads an untrimmed message of that shape as two program changes, so the wrong instrument is left selected. **[tested]**

### ALSA encoder (`snd_midi_event_encode`)

- A 600-byte SysEx with a 256-byte buffer comes out as three SysEx events (256, 256, 88 bytes). Loop until all input is used. **[tested]**
- It ignores `0xF9`. **[tested]**
- It produces no event for a raw `F7` continuation packet, so build that one directly with `snd_seq_ev_set_sysex()`. **[tested: no event; the direct route is untested]**

## 5. Milestone 1: the `alsamidisink` element

Pipeline: `filesrc ! midiparse ! alsamidisink port=<client:port>`

### Design **[proposal]**

- `GstBaseSink` subclass in C, using `render`, `start`, `stop`, `unlock`, `unlock_stop`, `event` and `change_state`.
- Leave timing to `GstBaseSink` (`sync=true`). Send events directly with `snd_seq_ev_set_direct()`; do not add an ALSA queue. Two schedulers would make pause and seek harder.
- One string property, `port`, parsed by `snd_seq_parse_address()`. `GstBaseSink` already provides `ts-offset` if a fixed delay is ever wanted.
- Use `alsamidisrc` (`subprojects/gst-plugins-base/ext/alsa/gstalsamidisrc.c`) as the reference for opening the sequencer and creating a port.
- Licence: LGPL v2 or later, the same as `alsamidisrc`, so that offering it upstream stays possible.
- Post a proper `GST_ELEMENT_ERROR` if the port is missing or cannot be opened.

### Stuck notes

This is the main correctness risk. A note still sounding at pause, stop or seek drones on until something ends it.

- Track active notes per channel and key. A note-on with velocity 0 is a note-off.
- On pause, flush, end of stream and stop: send note-offs for the active notes, then CC 64 = 0, CC 120 and CC 123 on every channel used.
- Remember each channel's CC 64 value and restore it on resume, otherwise a held pedal is lost.
- Do not send CC 121 (reset controllers) on pause, because it discards state needed on resume.
- Do this before closing the sequencer port, and make sure the output is drained.

**Threading:** `render` runs on the streaming thread and state changes on another. Protect the sequencer handle and the note table with a mutex. Check that no note-on can slip out after the pause clean-up.

### Seek

The burst after a seek usefully restores programs, controllers and SysEx, but would also fire every earlier note.

- Suppress note-ons whose PTS is before the segment start.
- Pass on everything else.
- Notes that began before the target and should still be sounding will not restart. Accept that for v1.
- A DIN MIDI link carries only about 3,125 bytes per second, so a long burst may delay the music. Measure first. If it matters, send only the final value of each controller, program and pitch bend.

### Packages

```bash
sudo apt install build-essential meson pkg-config libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libasound2-dev gstreamer1.0-tools gstreamer1.0-plugins-base gstreamer1.0-plugins-bad alsa-utils python3-gi gir1.2-gstreamer-1.0
```

`midiparse` is in `gstreamer1.0-plugins-bad`.

### Trying it

In one terminal, run `aseqdump` and note the port it prints. In another:

```bash
GST_PLUGIN_PATH=./build gst-launch-1.0 filesrc location=test.mid ! midiparse ! alsamidisink port=128:0
```

`aplaymidi -l` lists the available output ports. The `aseqdump` in Ubuntu 24.04 (alsa-utils 1.2.9) prints events without timestamps, so use a small recording client to check timing.

### Milestone 1 is done when

- [ ] Every event reaches `aseqdump` with the right values, in order, with no ticks or stray bytes.
- [ ] A running-status program change selects the right program.
- [ ] A SysEx longer than the encoder buffer arrives complete, and an `F7` packet arrives without its prefix.
- [ ] Events are spread over the file's duration, including across tempo changes.
- [ ] Pause, stop, seek and end of file leave no notes sounding, including with the sustain pedal down.
- [ ] Resume continues from the right place, with the pedal restored.
- [ ] Seek plays no notes from before the target, and later notes use the right programs.
- [ ] A missing port gives a clear error, not a crash or hang.
- [ ] The user has confirmed by ear that it plays correctly on a real device.

Everything except the last item can be automated with a second sequencer client that records what it receives. Generate small test files in code, as the appendix does, so each awkward case is covered on purpose.

## 6. Milestone 2: Strawberry integration

### Packaging **[proposal]**

Build the sink into Strawberry and register it at start-up, as the existing `strawberry-fastspectrum` element does:

- `src/engine/gstfastspectrumplugin.cpp`: static registration.
- `src/engine/gststartup.cpp`, line 73: where it is called.
- `CMakeLists.txt`, line 1603: how it is added. Guard the new code with `HAVE_ALSA`, or a new optional component that depends on ALSA.

### File recognition

All line numbers are for commit `2bc1a0c`.

| File | Change |
|---|---|
| `src/core/song.cpp`, line 203 | Add `mid` and `midi` to `Song::kAcceptedExtensions`. |
| `src/constants/filefilterconstants.h` | Add `*.mid *.midi` to `kAudioFileFilter`. |
| `src/core/song.h`, line 95 | Add a `MIDI` value to `Song::FileType`. The values are explicitly numbered, so do not renumber existing ones. |
| `src/core/song.cpp`, lines 1357-1558 | Add it to the name, extension and MIME conversions. Follow `SPC` and `VGM` as the pattern. |
| `src/smartplaylists/smartplaylistsearchterm.cpp`, line 64 | Add it to the file type list. |
| `src/tagger/` | TagLib does not read MIDI. `taggergme.cpp` shows how another non-TagLib format is handled. |
| `dist/unix/*.desktop` | Consider adding `audio/midi`. |

Check that adding the extensions does not make collection scanning fail or log errors for MIDI files.

### Playback

`GstEnginePipeline` is about 3,700 lines built around `playbin`, with volume, equaliser, ReplayGain, fading and gapless playback attached. Do not try to fit `alsamidisink` in as its audio sink.

- **[proposal]** Write a separate, small MIDI pipeline class.
- `GstEngine` holds a concrete `GstEnginePipelinePtr` and calls dozens of its methods on it. Before coding, propose to the user either a small common interface or a separate MIDI branch in `GstEngine`, with the reasons.
- `GstEngine::CreatePipeline()` (`src/engine/gstengine.cpp`, line 1045) shows the signals the engine expects.
- Gapless playback sets the next URI on the same `playbin`. Turn that off when moving between audio and MIDI, in both directions.
- Turn off crossfade, equaliser, ReplayGain, EBU R 128, moodbar, waveform and fingerprinting for MIDI files. Check that each fails quietly.

### Port selection

- List ports with `snd_seq_query_next_client()` and `snd_seq_query_next_port()`. Keep only those with both `SND_SEQ_PORT_CAP_WRITE` and `SND_SEQ_PORT_CAP_SUBS_WRITE`.
- Save the client and port **names**, not only the numbers, because client numbers can change. Resolve them at playback time.
- `src/engine/alsaaudiodevicelister.cpp` is the nearest existing example.

### Milestone 2 is done when

- [ ] MIDI files can be opened, dragged in and found by a collection scan.
- [ ] Track length, position, play, pause, stop and seek all work.
- [ ] MIDI to audio, audio to MIDI and MIDI to MIDI transitions work in a playlist.
- [ ] The chosen port survives a restart.
- [ ] With no port chosen, or the port missing, the user sees a clear message.
- [ ] Audio playback is unchanged and the existing tests pass.
- [ ] Strawberry still builds with ALSA disabled.

## 7. Decisions for the user

Ask when each one is reached, not all at once.

| Decision | Suggested answer |
|---|---|
| Is seek in v1? | Yes. `midiparse` does most of the work. |
| What does the volume slider do for MIDI? | Disable it in v1. GM Master Volume SysEx is the alternative, but not every device obeys it. |
| Should GM System On be sent before each file? | No by default. It clears settings left by the previous file, but overrides any other mode the device is in. |
| Ship the sink inside Strawberry, or as a separate plugin? | Inside Strawberry first, then offer it to GStreamer. |
| Report the `midiparse` extra-byte fault upstream? | Yes, but only with the user's agreement. Keep the trimming either way. |

## 8. First steps

1. Confirm the Ubuntu and GStreamer versions: `lsb_release -a` and `gst-launch-1.0 --version`.
2. Run the appendix probe and compare it with the expected output.
3. Agree the sink's project location with the user.
4. Build the sink with its tests, against `aseqdump` or a recording client.
5. Ask the user to test on real hardware before starting milestone 2.

## 9. Findings: software synthesizer on the PipeWire output

> Added by Claude Opus 5.5 (claude-opus-5-5), 24 December 2026.
> Checked with GStreamer 1.28.2 and PipeWire 1.6.2 (Ubuntu 26.04), output `pipewiresink`, playbin3 on, 500 ms device warm-up, soundfont FluidR3_GM.

Seeking in a MIDI file played by the software synthesizer froze Strawberry. There were two separate causes. Both are fixed in Strawberry on the `midi-playback` branch, which is not pushed.

### Cause 1: playback stalls at the start (commit `f5f4f6fd7`)

- `fluiddec`'s first buffer starts at 10 ms, one `midiparse` tick, not at 0. **[tested]**
- The sink waits for its clock to reach that time. `pipewiresink`'s clock doesn't run until the sink has rendered a buffer: its loop thread waits in `on_param_changed`, holding the loop lock, for the buffer pool to become active. **[source]**
- So playback stalls, and the next seek's flush deadlocks on `pw_thread_loop_lock`. It is a race, so some files start anyway. Audio files are not affected, because their first buffer starts at 0. **[tested]**
- Fix: a pad probe on `fluiddec`'s output moves the first buffer's PTS **and** DTS to the segment start. The DTS matters because `basesink` syncs on DTS when it is set. **[tested]**
- Upstream: PipeWire master has "pipewiresink: activate the pool before clock sync" (commit `31814125`, 22 Dec 2026), which should fix this on their side. **[source]**

### Cause 2: deadlock after forward seeks (commit `b45801736`)

- `pipewiresink`'s render releases the thread-loop lock twice when the pool is paused while it waits in `acquire_buffer`: `CUSTOM_ERROR_1`, then `wait_preroll`, then `continue`. **[source]** This is still in PipeWire master.
- The journal then shows `'impl->recurse > 0' failed at ../spa/plugins/support/loop.c:663 loop_unlock()`. Each of these is harmless until one lands while another thread holds the lock. The lock then stays held and Strawberry freezes. **[tested]**
- Strawberry triggered it by pausing for buffering. After a seek, `midiparse` replays the file from 0 and lets the sink drop everything before the segment. **[source]** FluidSynth renders all of that audio, so the playback queue (`queue2`) runs low, and Strawberry paused and resumed as it does for a slow network stream. **[tested]**
- Fix: buffering messages are ignored for local MIDI files. Pausing can't make the synthesizer faster. Before the fix: up to 25 bad unlocks per test run. After it: none in 9 runs of 12 forward seeks. **[tested]**
- Still possible in theory: an ordinary pause while the sink waits for a buffer can hit the same `pipewiresink` bug, for any file. Not seen in testing. The PulseAudio and automatic outputs don't have this bug.

### Known limitation: slow forward seeks

A forward seek takes longer the further it goes, because FluidSynth renders everything from the beginning of the file. **[tested]** The user tried the fixed build and decided this is acceptable as it is.

Options, if it needs to be faster later:

- **Strawberry:** a probe on the synthesizer's input that, before the seek point, passes program, controller and other non-note events with no time between them and drops the notes. This is the usual MIDI-player seek. A note held across the seek point stays silent until its next note-on.
- **Upstream:** `fluiddec` shouldn't render audio for buffers before the segment start. Reporting this to GStreamer is the user's decision, under GStreamer's rules for AI-written content (see their `AGENTS.md`).

### How to diagnose a freeze

- `journalctl --user` around the time of the freeze. Look for the `loop_unlock()` message above.
- `coredumpctl list strawberry`, then `coredumpctl info <pid>` for the thread stacks. A deadlock shows the main thread blocked in `pw_thread_loop_lock`. Debuggers can't attach to a running Strawberry here (`ptrace_scope` is 1).
- To reproduce without the GUI: run `gstengine_test` with a temporary test that sets the output to `pipewiresink`, mutes and sets volume 0, seeks repeatedly, and counts the `recurse` messages. Run it with `QT_QPA_PLATFORM=offscreen`.

## 10. Finding: the USB hub dropped the CH345 (2026-12-26)

Version `1.2.31-1149-geed8d370d` worked well on the CH345, until another lead was unplugged from the same USB hub (Belkin `050d:0234`) and the MIDI froze. The cause was the hub, not Strawberry.

| Time | What the logs show |
|---|---|
| 15:22:38 | The device on hub port 3 is unplugged. |
| 15:22:38 to 15:22:39 | Transfers to the CH345 on port 1 fail (`urb status -32`). |
| 15:22:39 | The CH345 disconnects, and is found again within the same second. |
| 15:22:39 | Strawberry can't send the next event, shows an error and stops the song. |

- Strawberry stayed responsive. Pressing Play afterwards was not tested; the port is looked up by name for every file, so it should work.
- Notes which sound when the port disappears can hang on the synth, the note-offs can't be sent.
- The hub dropped the CH345 again at 15:57:59. It reported over-current on several ports then and at 15:42, but not at 15:22, so a power problem is not proven.
- Connecting the CH345 directly to the computer, or using a powered hub, should avoid it.

**Decision:** no code change for now. Changes to pull request #2811 are kept to a minimum until it is accepted upstream. Possible follow-ups after that:

- Say that the MIDI device was disconnected. The errors now are "Could not send a MIDI event to the ALSA sequencer port." and "No such file or directory".
- Wait a few seconds for the port to return, then resume from the same position.

## Appendix: `midiparse` probe

Save as `probe.py` and run with `python3 probe.py`. It needs no MIDI hardware.

```python
# Machine generated by Claude Opus 5.6 (claude-opus-5-6).
# Shows exactly what midiparse sends downstream, with and without a seek.
import struct
import gi
gi.require_version('Gst', '1.0')
from gi.repository import Gst

FILE = 'probe.mid'
TRACK = bytes([
	0, 0xF0, 5, 0x7E, 0x7F, 9, 1, 0xF7,  # GM System On
	0, 0xC0, 40,                         # program change
	48, 41,                              # running-status program change
	5, 0xF7, 2, 0xF3, 1,                 # F7 escape packet
	0, 0x90, 60, 100,                    # note on
	12, 64, 100,                         # running-status note on
	12, 60, 0,                           # running-status note off
	5, 64, 0,
	0x83, 0x40, 0x90, 67, 100,           # note on after a long gap
	0x60, 67, 0,
	0, 0xFF, 0x2F, 0])

with open(FILE, 'wb') as f:
	f.write(b'MThd' + struct.pack('>IHHH', 6, 0, 1, 96))
	f.write(b'MTrk' + struct.pack('>I', len(TRACK)) + TRACK)

Gst.init(None)
print(Gst.version_string())

def run(seek):
	pipeline = Gst.parse_launch(f'filesrc location={FILE} ! midiparse ! fakesink name=s signal-handoffs=true sync=true')
	events = []
	ticks = 0

	def handoff(sink, buf, pad):
		nonlocal ticks
		data = buf.extract_dup(0, buf.get_size())
		if data == b'\xf9':
			ticks += 1
		else:
			events.append((buf.pts / Gst.MSECOND, data.hex(' ')))

	pipeline.get_by_name('s').connect('handoff', handoff)
	pipeline.set_state(Gst.State.PAUSED)
	pipeline.get_state(5 * Gst.SECOND)
	if seek:
		print('seek accepted:', pipeline.seek_simple(Gst.Format.TIME, Gst.SeekFlags.FLUSH, Gst.SECOND // 2))
		pipeline.get_state(5 * Gst.SECOND)
	pipeline.set_state(Gst.State.PLAYING)
	msg = pipeline.get_bus().timed_pop_filtered(20 * Gst.SECOND, Gst.MessageType.EOS | Gst.MessageType.ERROR)
	print('seek' if seek else 'plain', 'ended with', msg.type.value_nicks if msg else 'timeout', 'ticks:', ticks)
	for ms, data in events:
		print(f'  {ms:7.0f} ms  {data}')
	pipeline.set_state(Gst.State.NULL)

run(False)
run(True)
```

Output on GStreamer 1.24.2:

```text
GStreamer 1.24.2
plain ended with ['unknown', 'eos'] ticks: 325
        0 ms  f0 7e 7f 09 01 f7
        0 ms  c0 28
      250 ms  c0 29 05
      276 ms  f7 f3 01
      276 ms  90 3c 64
      339 ms  90 40 64 0c
      401 ms  90 3c 00 05
      427 ms  90 40 00 83
     2760 ms  90 43 64
     3260 ms  90 43 00 00
seek accepted: True
seek ended with ['unknown', 'eos'] ticks: 325
        0 ms  f0 7e 7f 09 01 f7
        0 ms  c0 28
      250 ms  c0 29 05
      276 ms  f7 f3 01
      276 ms  90 3c 64
      339 ms  90 40 64 0c
      401 ms  90 3c 00 05
      427 ms  90 40 00 83
     2760 ms  90 43 64
     3260 ms  90 43 00 00
```

What to look for:

- Lines with one byte too many: the running-status fault.
- `f7 f3 01`: the `F7` prefix that must be stripped.
- After the seek to 500 ms, events from 0 ms still appear: the replay burst.
