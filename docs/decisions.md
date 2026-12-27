<!-- Decisions log. Append new entries at the bottom.
     Records the *why* behind non-trivial choices (and what was rejected), so they
     aren't silently re-litigated or reversed. The *what/when* lives in git history;
     this file holds the reasoning git can't. -->

# Decisions

## [2026-09-06] Semantic Versioning

**Decision:** Patch releases carry fixes and performance work with no observable change (0.1.3: the base64 codec and deepcopy removal). Minor releases carry any API addition or changed default; before 1.0 a minor may also break. Same policy as serum-render.

**Reason:** serum-render pins this package by range; the version number alone has to say whether the converted bytes or the API can differ.

## [2026-09-06] Convert in memory, but drop each stage as soon as the next has it

**Decision:** `convert_preset_bytes` deletes the decompressed CBOR, the decoded tree and the processor tree as soon as they are consumed, and `unwrap_xferjson` slices through a memoryview. Peak RSS on a 160 MB sample-based preset: 4.4 GB to 2.9 GB. `read_preset_metadata` reads only the JSON header.

**Reason:** A sample-based preset decodes to ~41 million Python floats; every extra live reference to that tree, or extra copy of the 160 MB input, stacks another gigabyte on the worker converting it. What remains is the cost of decoding the tree at all.

**Alternatives considered:** Transforming the CBOR at the byte level without decoding the sample arrays, the only way below ~2 GB. It means a streaming CBOR rewriter for a change that is a handful of key edits; not worth it until a machine cannot run the current shape at all.

## [2026-10-22] Treat every preset as untrusted; one exception type for bad input

**Decision:** Corrupt or hostile input raises `ValueError` everywhere (`convert_preset_*`, `read_preset_metadata`, `unwrap_xferjson`). Declared sizes are checked before allocation: header JSON ≤ 16 MiB, decompressed CBOR ≤ 1 GiB, and the Zstd frame's own declared size must equal the header's. CBOR shared references (tags 28/29) are rejected. The limits are private constants, so this ships as 0.1.4. That is a patch even though which exceptions are raised changes, and files that used to be accepted (above the caps, or with shared references) are now rejected: no valid Serum preset is affected, and the old behaviour was a crash or a hang, so we treat it as a fix rather than an observable change.

**Reason:** serum-render runs this over folders of downloaded presets in worker pools. A 13 KB file declaring a 400 MiB frame allocated all of it before the size check (`decompress()` honours the frame's declared size and ignores `max_output_size`); a text file passed to `read_preset_metadata` raised `MemoryError`; a file of a few hundred bytes of shared references made conversion hang; and cbor2's errors are not `ValueError`s. Each of these is an OOM kill or an uncaught exception in a worker rather than one skipped preset.

**Alternatives considered:** Streaming decompression with a read cap (`stream_reader`), which bounds memory without trusting the frame but copies the output once more; checking the declared size first gets the same bound with the existing single allocation. Rejecting tags 28/29 at decode via `semantic_decoders`, which cbor2 5.x (still allowed by the `>=5.4` floor) does not support; a post-decode identity walk works on every version.

## [2026-10-22] Grow into a two-way codec instead of starting a separate package

**Decision:** The package now reads and writes `.SerumPreset` files (`decode_preset_*`, `encode_preset`, `write_preset_file`) and converts edited trees in memory (`convert_preset_tree`), alongside the existing preset-to-state converter. Released as 0.2.0, an API addition.

**Reason:** A preset generator needs to edit presets and render the variants. The envelope, hash and CBOR-shape knowledge already lives here and serum-render already depends on it; a second package would duplicate reverse-engineered format knowledge that has to change in step whenever Serum does.

**Alternatives considered:** A separate codec package, cleaner in name but two packages tracking one undocumented format. KennethWussmann's serum-preset-packager, which works through JSON and leaves the same field meanings unknown.

## [2026-10-22] Encode CBOR with Serum's float widths and key order; leave the converter on cbor2

**Decision:** `encode_cbor` writes each float as 32-bit when it round-trips exactly and 64-bit otherwise (never 16-bit, which the test preset never uses, even for 0.0 or 0.5), and `encode_preset` sorts map and header keys alphabetically, as every map in the test preset is. Together they reproduce the test preset's CBOR byte-for-byte. `convert_preset_*` keeps using `cbor2.dumps` (finite floats as 64-bit).

**Reason:** cbor2 writes finite floats as 64-bit by default, changing every float in a written preset (7823 → 8151 bytes on the fixture), and insertion order would put a newly added parameter where Serum wouldn't. Serum's `setState` already accepts the converter's 64-bit output, and switching would change converted bytes that serum-render users may have pinned against, for no gain.

**Alternatives considered:** Using `encode_cbor` in the converter too. Revisit if Serum ever rejects 64-bit floats in state.

## [2026-10-23] Count CBOR containers before decoding; require string keys

**Decision:** Before `cbor2.loads`, a linear scan of CBOR item heads counts maps and arrays and rejects more than 1M, skipping runs of same-width floats in one step and stopping after 10M steps. After decoding, every map must have string keys. Any exception from `cbor2.loads` becomes `ValueError`.

**Reason:** The second audit found that a 201-byte file of 4M empty lists took ~570 MiB and ~9 s to convert (about half decoding, about half the tree checks), and a 589-byte file of 16M reached ~2.2 GiB, all under the size caps. It also found that non-string map keys reached the converter and raised `AttributeError`, and that cbor2 5.4, still allowed by the dependency floor, raises `TypeError` and `MemoryError` on malformed input. The scan takes 0.13 s on 41M float32 values; its worst case (alternating float widths, single-byte items) stops at the step cap in about 3 s.

**Alternatives considered:** Skipping empty containers in the shared-reference walk, which makes the walk cheaper but leaves the decode itself unbounded. Counting during decoding, which cbor2's C decoder has no hook for (`object_hook` sees maps only). Documenting a per-worker memory limit instead; the README now recommends one as well, for honest files near the 1 GiB cap, which no count limits.

## [2026-10-23] Check value types and nesting depth after decoding

**Decision:** After decoding, every value in the tree must be a map, array, string, bytes, int, float, bool or null, and the tree may nest at most 64 levels. The README's "every corrupt input raises `ValueError`" now holds on cbor2 5 as well as 6.

**Reason:** The third audit found two inputs that still escaped on cbor2 5.4, which the `cbor2>=5.4` floor allows: a stray break byte decodes to a `break_marker` value and conversion failed with `CBOREncodeTypeError`, and 600 nested arrays decode fine but made the converter's recursive copy raise `RecursionError`. cbor2 6 rejects both itself. The test preset holds only those types and nests 4 deep. The type check reuses the walk's existing `set(map(type, ...))` pass, so it stays in C on sample data (0.57 s for 40M floats plus 3000 maps).

**Alternatives considered:** Raising the floor to `cbor2>=6`, which fixes both without code but drops support for environments pinned to cbor2 5. Catching `RecursionError` in the converter, which fixes only one of the two and leaves non-plain values reaching `cbor2.dumps`.

## [2026-10-23] Header and tree metadata must agree; writes are unique-temp and atomic

**Decision:** `encode_preset` raises `ValueError` naming any key the header and the tree's top level both hold with different values or types, replacing the earlier copy-header-into-tree behaviour; `set_preset_metadata` sets a field in both. `write_preset_file` writes through a temp file with a random name in the target's folder (`O_EXCL`), keeps an existing file's permission bits, follows symlinks, and accepts `bytes` paths; integer paths are rejected.

**Reason:** Copying the header over the tree silently discarded tree-only edits and could change a type Serum wrote (int `10` over float `10.0`); in the test preset every shared key already agrees, so the check costs nothing on unedited files. The per-process temp name let two threads share one temp file, and the second audit reproduced a "successful" write leaving a corrupt preset. `mkstemp` was not used because it creates files as 0600 and there is no thread-safe way to read the umask.

**Alternatives considered:** Header wins or tree wins (both silently drop an edit on the other side). Adding the thread id to the temp name, which fixes threads but not other processes reusing a pid.

## [2026-10-23] Publish to PyPI from GitHub releases with trusted publishing

**Decision:** Publishing a GitHub release runs `.github/workflows/publish.yml`, which runs the tests, checks the tag equals `v` + the pyproject version, builds, and uploads through PyPI trusted publishing. Same workflow as serum-render, plus the test and tag checks.

**Reason:** 0.1.4 was built and uploaded by hand, which needs build tools and a PyPI token on whichever machine does it, and nothing stops uploading a build whose version doesn't match its tag. Trusted publishing stores no token at all.

**Alternatives considered:** Continuing by hand with `twine` (works, but repeats every release and needs the token). A token stored as a repository secret (simpler PyPI setup, but a long-lived credential that can leak).

## [2026-10-23] A measured table for 9 parameters; absent means default

**Decision:** `params.py` maps 9 DAW parameters (oscillator A unison, detune and wavetable position; filter 1 cutoff and resonance; Env 1 attack, decay, sustain and release) to their tree paths, with a per-parameter conversion between the DAW's 0 to 1 norm and the stored value. `get_param` reads an absent field as the plugin's exact `defaultValue`; `set_param` always writes a float and deletes the field when the stored value equals the default's (relative tolerance 1e-9). Missing modules raise `KeyError` and are never created.

**Reason:** A DawDreamer probe of Serum 2.1.5 set each parameter to 0, 0.25, 0.5, 0.75 and 1 and decoded the saved state. Stored units differ per parameter (seconds as 32·n⁵, voices as min(16, floor(16·n) + 1), wavetable position as 1 + 255·n on a fixed 1 to 256 scale, percent, or the norm itself), so a generator can't write norms directly. Serum omitted every one of the 9 fields in the probe baseline, where all sat at their defaults, so absent means default. Serum does sometimes write a field equal to its default (unison at a norm just above 0 stores 1 voice), so removing it is equivalent rather than byte-identical. The curves were fit to those 5 points each, then re-checked by a second probe at 21 points (0, 0.05, ..., 1), all within float32 rounding; the test fixture holds the 21-point data. Creating a missing module would guess at a structure Serum builds itself.

**Alternatives considered:** Writing the default value explicitly instead of deleting it (Serum likely accepts it, but the file would differ from Serum's own). Probing all 2623 parameters into the table now: the full probe mapped 457 of them, but 9 with checked curves are enough to start a search loop, and FX parameters weren't mapped at all because the baseline had no FX loaded.

## [2026-10-23] Extend the parameter table to oscillators B and C, filter 2 and envelopes 2 to 4

**Decision:** `PARAMS` grows from 9 to 29 entries: unison, detune and wavetable position for oscillators B and C, cutoff and resonance for filter 2, and attack, decay, sustain and release for Env 2 to 4. They reuse the existing curves. The table is built in three loops (oscillators, filters, envelopes) with each DAW index listed explicitly.

**Reason:** In the full Serum 2.1.5 probe, all 20 sit at the matching path in their own module (`Oscillator1`, `WTOsc1`, `VoiceFilter1`, `Env1`, ...) and match the 9 measured curves at the 5 probe points, then at 21 points in a second probe, within float32 rounding. Two differences: the Env 2 to 4 attack default (`defaultValue` 0.10999999940395355, about 0.5 ms, against Env 1's 0.1256), kept per parameter, and Env 2 to 4 sustain, which Serum displays as a percent where Env 1 shows dB (same stored value). DAW indexes are listed rather than computed because their spacing is irregular (Env 1 to 4 attack: 224, 232, 242, 252).

**Alternatives considered:** Writing out all 29 rows by hand (clearer one at a time, but 20 near-copies to keep in sync). Computing indexes from offsets (shorter, but wrong for the envelopes).

## [2026-10-23] Wavetable position raises on a non-wavetable oscillator

**Decision:** `get_param` and `set_param` raise `ValueError` for `osc_*_wt_pos` unless that oscillator's `kParamType` is absent or `"kOsc_WT"`. A malformed `plainParams` (anything but a map or the string `"default"`) raises `ValueError` in both functions, and setting a default on a module without a `plainParams` map changes nothing.

**Reason:** An audit found that DAW slots 53 to 74 of each oscillator (wavetable position among them) control other fields on sample, multisample, granular and spectral oscillators. Every oscillator keeps a `WTOsc#` module whatever its type (all 2316 in the factory presets do), so writing `kParamTablePos` there succeeds but does nothing; 554 of those oscillators are not wavetable. An error is easier to act on than a silent no-op. The same audit found `get_param` raising `TypeError` or silently returning the default for a malformed `plainParams` where `set_param` raised `ValueError`.

**Alternatives considered:** Writing the field anyway and documenting that it has no effect (a search loop would waste evaluations on it). Mapping each oscillator type's own slot 59 parameter (timbre, density, spectral cutoff); that needs a probe per oscillator type and is left for later.

## [2026-10-25] Pass the preset's own version through to the state

**Decision:** The processor state carries the preset's own `version` and `productVersion` (an int version is written as a float, a non-number or non-string raises `ValueError`). The constants become the fallback for a tree without them, now 11.0 and `"2.1.5"`. The converter no longer adds `killEnvsGracefullyCompat: true` and no longer strips `PitchQuantizer{n}.scaleName`. 0.4.0, since rendered output changes.

**Reason:** Serum migrates a state from the version it declares. Stamping 10.0 on every preset made Serum skip the migration steps for presets saved before 2.1.4, which is nearly all factory presets (versions 3.0 to 9.0): FX Distortion Freq rescaling, ModSlot output, behaviour-compat flags such as `clampMasterTuningModulation` and `granularUnisonModOscCompat`, and a multisample loop mode. 63 of 64 sampled presets came out different, and on two kick presets the difference from Serum's own migration rendered at -12.7 and -17.1 dB relative to the signal, against a re-render noise floor of -24 to -41 dB. The added `killEnvsGracefullyCompat` was copied from a captured DAW session; Serum sets it itself for the presets that need it. Without `scaleName`, Serum loads "User Scale" and counts its scale index up on every load. Checked against Live 12's saved state for ARP - Aardvark under Serum 2.1.5: Serum's re-save of the converter output went from 10 differences to 3 (`mpeEnabled`, set by the host, and `noteOnExpressionCompat` and `roundingModeCompat`, which Serum forces on for any state below 11.0 even when the state sets them false).

**Alternatives considered:** Stamping 11.0 and writing the migrated values ourselves (matches Live exactly for Aardvark, but Serum's migration depends on each preset's content, so it would need reimplementing). Stamping 11.0 alone (avoids the two forced flags but skips every migration step).

## [2026-10-25] Document oscillator type fields instead of adding them to the table

**Decision:** The type-specific oscillator fields (granular, multisample, spectral and the extra wavetable ones) go into a README table of stored units and defaults, not into `PARAMS`. The norm API for them waits for a caller. When one appears, start with the most used fields (multisample envelope, granular density, grain length and random amounts, spectral shift and frequency range), not a slot range, and probe oscillators B and C rather than assume them.

**Reason:** Nothing calls `get_param`, `set_param` or `PARAMS` today (serum-render, serum-render-gui and alskit only convert). Three reviews agreed the fields can be measured (the curves are linear, n⁴, n⁵ and 10·2205ⁿ, confirmed on oscillator A at 30 norms each), but adding them to the table needs a type guard per entry, a mode guard for granular BPM mode, an `applies(tree, name)` helper so a search loop doesn't catch `ValueError` for discovery, tests keyed by name (one host slot maps to up to five fields), and a re-probe at each Serum update. The host `defaultValue` is wrong for most of these fields, so the defaults were found from what Serum omits; the multisample envelope's attack and release defaults never showed up in 400 probe values and are left undetermined.

**Alternatives considered:** Adding slots 59 to 62 for every type to `PARAMS` (45 entries, about half of them rarely used: grain reverse is set in none of the 66 factory granular oscillators). All slots 59 to 74 (about 100, including a string enum that doesn't fit the norm model). Only slot 59 (9 entries, the cheapest start once there is a caller).

## [2026-10-25] Build the controller state from the preset

**Decision:** Two new functions: `build_processor_state(tree)` returns the processor (IComponent) XferJson bytes that `convert_*` already wrapped for DawDreamer, and `build_controller_state(tree, preset_path=None)` returns the controller (IEditController) bytes. The controller state copies the preset's names and UI panels and keeps only the naming and display sub-keys of each module (macro names, clip names and grid, LFO curve names, FX rack names); it adds each macro's preset value as `default` and each FX's numeric preset values as `defaultPlainValues`, and uses the tree's own version markers. `convert_*` stays processor-only. 0.5.0.

**Reason:** alskit decided (its decisions.md, 2026-10-20) to place opaque processor and controller bytes into Live sets and leave building them to this library; without a controller state Serum in Live shows "Init" and default macro names. Measured against Live 12's saved state for ARP - Aardvark under Serum 2.1.5: after Serum loads processor plus built controller and re-saves, the controller differs from Live's only in one FX mode Serum stores as text in the preset (Serum rejects a string in `defaultPlainValues`, so text fields are left out and take Serum's default), against 39 differences with no controller. Across 757 installed presets, Serum's re-save keeps the name, author, preset path and macro names in all but SY - Tetris, where Serum drops the names of macros 5 and 7. Those two macros have no modulation assigned, and Serum's own browser load of the preset in Live shows them unnamed too, so this is Serum's behaviour. Checked in Live 12 (2026-10-25): sets built through alskit with both blobs show the preset name, artist, description and macro names for ARP - Aardvark and SY - Tetris. `convert_*` stays processor-only so rendering doesn't change.

Text fields that aren't strings and macro values outside 0 to 100 raise `ValueError`; boolean FX fields go into `defaultPlainValues` as 1.0 or 0.0; a malformed FX entry keeps its slot; `preset_path` is made absolute.

**Alternatives considered:** Adding the controller to the DawDreamer blob from `convert_*` (no effect on audio, and it changes serum-render's input for nothing). Mapping text FX fields to their index for `defaultPlainValues` (needs an enum table per FX field; only affects double-click reset). A single function returning both blobs (two functions let a caller build one without the other).

## [2026-10-25] Leave the preset path out of shared controller states

**Decision:** `build_controller_state` keeps its optional `preset_path`, stored as an absolute `selectedPresetPath` with `~` expanded, but the README example no longer passes it, and the README and docstring warn against it in a project that will be shared.

**Reason:** For a user preset the path holds the home directory, and it sits in zstd-compressed CBOR where a text search, such as alskit's content guard, can't see it (alskit's PLAN, S1 row). Live's own save writes it, so a caller who wants Serum's state to match Live can still pass it. A relative path would point nowhere: Serum resolves it from the host's working directory.

**Alternatives considered:** Dropping the argument (loses parity with Live's own state for local use). Storing the path with the home directory collapsed to `~` (Serum would have to expand it; untested). Rejecting paths under the home directory (blocks the common local case).

## [2026-10-28] Carry the preset's MIDI map and FX proxies in the controller state

**Decision:** `build_controller_state` copies the preset's top-level `midiMap` and each `FXRack#`'s `proxyParams` into the controller state as they are, with no validation or reordering, and leaves a key out when the preset doesn't have it. Ships as 0.5.1.

**Reason:** Serum 2.1.5 reads `midiMap` and `proxyParams` only from the controller stream, so states built by the loader lost them: in `tests/test_serum_host.py`, a map in the processor state moves no macro, and a proxy there that would crash the host loads fine. Serum resolves duplicates (a later `ccNum` wins: the CC moves only that entry's macro, and Serum re-saves only that entry) and skips a `ccNum` that is missing, negative or 128 and above (dropped from its re-save, while 0 and 127 stay), so passing entries through keeps whatever Serum itself would accept. Serum's own save leaves both keys out when nothing is mapped: DawDreamer saves of a fresh plugin, ARP - Aardvark, KY - Retrograde and ARP - Legend Epix (loaded without maps) had no `midiMap` and no `proxyParams` in any rack, and a state with `midiMap: []` re-saves with no key either. After loading the new state, Serum re-saves exactly what the loader wrote. Local check (2026-10-28, Serum 2.1.5, DawDreamer 0.9.0, cold renders): ARP - Legend Epix with CC16 = 127 (mapped to Macro 3) renders bit-identically to the same preset with Macro 3 set to 100, and differs from the render without the CC; with the 0.5.0 state the CC changes nothing. Without CCs, 0.5.0 and 0.5.1 render bit-identically, and over the 628 installed presets outside the Splice packs the controller bytes are identical except for the 7 that have a map or proxies; `convert_preset_tree` output is identical for all. A patch rather than a minor, as with 0.1.4: no API changes, and the old output was a defect (a state that drops the preset's mapping), so 0.5.1 reaches callers pinned to `>=0.5,<0.6`.

**Alternatives considered:** Writing `midiMap: []` and empty `proxyParams` when the preset has none, so a DAW clears the previous preset's map on setState (a state without `midiMap` keeps the current map). Rejected because Serum never writes them that way, and the brief was to match Serum's own shape. Validating or normalizing the map (drops entries Serum would accept, or changes which duplicate wins).

**Revisit if:** a later Serum writes the keys when empty, or users report a previous preset's CC map staying active in a DAW.

## [2026-10-28] Check FX proxy links and FX types against the crashes Serum has

**Decision:** `build_controller_state` keeps a rack's `proxyParams` entry only if its slot key is exactly `"0"` to `"15"` and its `fxID` and `paramIndex`, read as Serum reads them (low 32 bits of an integer, a float truncated toward zero, a bool as 1 or 0), are in range: `fxID` below the number of FX in that rack, `paramIndex` below the parameter count of that FX's type. Kept entries are copied as stored; every dropped one gets a `UserWarning` naming the rack, slot and reason. A `proxyParams` that isn't a map is left out. An FX entry with no `type`, or one outside 0 to 15, raises the new `InvalidFXTypeError` (a `ValueError` subclass) in `build_controller_state`, `build_processor_state` and `convert_*`. Ships as 0.5.2. This replaces the "no validation" part of the 2026-10-28 entry above; its `midiMap` pass-through stands.

**Reason:** `tests/test_serum_host.py` loads states into Serum 2.1.5 through DawDreamer 0.9.0, one fresh process per case (81 cases, rerun 2026-11-25). An entry that isn't a map, a missing or non-number `fxID` or `paramIndex`, or an out-of-range one makes `load_state` raise or kills the process (SIGSEGV for an out-of-range `paramIndex`). An FX with a missing or out-of-range `type` kills the process (SIGBUS) when another FX follows it in the rack, even without proxies; at the end of a rack Serum drops it instead. A `type` that isn't a number makes the load raise. Bad slot keys, a non-map `proxyParams` and proxies on a rack with no FX are ignored by Serum, so dropping them changes nothing Serum does. The same cases show how Serum reads the numbers: `fxID` 1.9 and -0.5 load as 1 and 0, 2^32 + 1 as 1, `true` as 1, and 2.5 and 2^32 - 1 fail as 2 and -1 would. The parameter counts are the number of defaults Serum saves for each FX type it creates, and for every type a proxy at the count fails while one below it loads; the loader has no FX parameter table of its own. The FX type error raises rather than drops: dropping an entry shifts every later FX's index, which proxy links refer to. It subclasses `ValueError` so the one-exception-type rule (2026-10-22) holds. A patch despite the new exported name, as with 0.1.4: callers catching `ValueError` see no change, and it has to reach callers pinned to `>=0.5,<0.6`. Every installed factory preset (777) gives byte-identical controller and processor states to 0.5.1.

**Alternatives considered:** Normalizing kept entries to plain integers (changes bytes of presets Serum accepts as they are). Raising on any invalid proxy (one bad link would block a preset that otherwise loads). Dropping an FX entry with a bad type (shifts later FX indexes).

**Revisit if:** a later Serum catches these errors itself, changes an FX type's parameter count, or adds an FX type.

## [2026-11-04] Carry the author lock in the controller state; leave the file's MPE values out

**Decision:** `build_controller_state` takes a keyword-only `header` and writes `presetAuthorLocked` from it (or from the tree's root when the header has none or isn't given) into the controller state and its metadata, leaving the key out when the file has no flag. `convert_*` stays processor-only, as decided 2026-10-25. `build_processor_state`, `convert_*` and `preset_cbor_to_processor_cbor` drop `mpeEnabled` and `mpeConfig` unless called with `keep_mpe=True`. Ships as 0.6.0, since output changes for existing callers.

**Reason:** Serum keeps `presetAuthorLocked` in the controller state and its metadata after a state load (`tests/test_serum_host.py`); the loader lost it. The header is read first on the claim that a packed preset has the flag only there, which is unverified: no packed preset of the owner's was at hand to inspect. A state applies the file's `mpeEnabled` and `mpeConfig` (same test). That Serum's editor (browser) load keeps the instance's values instead is unverified too, since no host path does a browser load. Local check (2026-11-04, Serum 2.1.5, pedalboard 0.9.26, no editor): a state without the two keys reads back `mpeEnabled` false and `mpeConfig` 0, on a fresh instance and on one a previous state had set to true and 1. So leaving them out gives the defaults, not the instance's previous value: the README says this rather than "comes from the host". The result matches Serum's editor load on an instance with MPE off, which is every fresh host instance.

**Alternatives considered:** Returning a controller state from `convert_preset_file` (a return-type change for every caller, and rendering doesn't need it). Copying the lock into the tree at decode (changes what `encode_preset` writes back). Making `keep_mpe` the default (keeps the mismatch with Serum's load for existing callers).

**Revisit if:** a later Serum keeps the instance's MPE on a state without the keys, or moves the lock out of the controller state.

## [2026-11-04] Leave the file's MPE bend range out too

**Decision:** `mpePitchBendRange` joins `mpeEnabled` and `mpeConfig` in the keys the processor state leaves out unless `keep_mpe=True`. Released as 0.6.1, the number the owner chose.

**Reason:** A state with `mpePitchBendRange` 5 reads back 5, and one without the key reads back 48, which is what a fresh instance holds (`tests/test_serum_host.py`). That Serum's browser load ignores the file's range, as it is believed to ignore the other two keys, is unverified: no host path does a browser load.

**Alternatives considered:** Writing the key only when it isn't 48, which keeps the bytes of every installed preset but special-cases a default and leaves the keyword meaning two things. A minor bump (0.7.0): the 2026-09-06 versioning policy reserves patches for no observable change, and the output bytes change here, but Serum's resulting state changes only for a file with another range, none installed.

**Revisit if:** a later Serum's editor load takes the range from the file.

## 2026-11-25 — Back Serum behaviour claims with a host test anyone can rerun
Status: Accepted
Confidence: High
Decision: Every statement in this repo about how Serum 2 reads a state now points to `tests/test_serum_host.py`, an opt-in test that loads states into Serum 2 through DawDreamer, one fresh process per case, starting from Serum's own init save. Citations of material outside this repo are gone from the source, the tests and this file, and so is a name that isn't observable from outside Serum. Three claims that no host can check stay as the reason for the current behaviour but are marked unverified: that Serum's browser load ignores a file's MPE keys, that it doesn't switch on `noteOnExpressionCompat` and `roundingModeCompat` for a file older than 11.0 (a state load does, and the test shows it), and that a packed preset holds its author lock only in its header. One claim the host test contradicted is corrected: a bad FX `type` crashes Serum only when another FX follows it in the rack (at the end of a rack Serum drops it). Loader behaviour is unchanged; only the `InvalidFXTypeError` message now says "can crash".
Reason: This repo's claims about Serum should rest on what a host can observe, and a citation the reader can't open proves nothing to them. A host test is evidence anyone with Serum can rerun, and it fails if a later Serum changes the behaviour. Its 81 cases ran on 2026-11-25 with Serum 2.1.5 and DawDreamer 0.9.0 on macOS and all pass; the parameter counts were also confirmed a second way, from the defaults Serum saves for each FX type.
Alternatives considered: Rewriting git history to drop the citations from old commits (breaks every clone, fork and release tag, and copies already made keep the text). Leaving the text as it was (keeps citations a reader can't open, with nothing they can check).
Revisit if: a host path to Serum's browser load, or a packed preset of the owner's, becomes available to settle the three unverified claims; or a Serum update makes `tests/test_serum_host.py` fail.

## 2026-11-26 — Drop Python 3.9
Status: Accepted
Confidence: High
Decision: `requires-python` goes from `>=3.9` to `>=3.10`, 3.9 leaves the CI matrix and the classifiers, and the version becomes 0.7.0. No code changes: nothing in the package branches on the Python version, and the `from __future__ import annotations` imports and `typing` aliases still work on 3.10.
Reason: GitHub's `ubuntu-latest` image moved to Ubuntu 26.04, which has no Python 3.9 for `actions/setup-python`, so the 3.9 job fails before it checks out the code, on every branch. 3.9 reached end of life on 2025-10-31, with 3.9.25 as its final security release ([PEP 596](https://peps.python.org/pep-0596/)). A minor, not a patch, per the 2026-09-06 versioning policy, because it changes who can install the package; pip on 3.9 resolves to 0.6.1. serum-render requires 3.11 and pins `<0.7`, so it is unaffected until it widens that pin.
Alternatives considered: Pinning the 3.9 jobs to an older Ubuntu image such as `ubuntu-24.04` (keeps 3.9 tested only until that image is retired, for a Python version that no longer gets security fixes; macOS and Windows runners would need the same treatment as they drop it).
Revisit if: a caller needs 3.9, or the next Python leaves the runner images.

## 2026-12-27 — Raise ValueError for an FX value too large for a float
Status: Accepted
Confidence: High
Decision: `build_controller_state` raises `ValueError`, naming the parameter, when an FX entry's `plainParams` holds an integer that `float()` can't represent. The message leaves the value out, since its digits can run to megabytes.
Reason: CBOR allows integers of any size, so a hostile file can hold one, and `float()` answers with `OverflowError`. The README promises `ValueError` for hostile input, so a batch loop can catch one type.
Alternatives considered: Dropping the value, as NaN and infinity are dropped (hides a corrupt file). Rejecting integers outside 64 bits when the file is decoded (also refuses files that `convert_*` handles today, and misses trees that callers build themselves).
Revisit if: Serum starts storing integers of that size.
