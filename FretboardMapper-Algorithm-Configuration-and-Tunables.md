## Mapper Configuration Reference

> **Source of truth**  
> - CLI flags defined in `arguments.py` (mapper_group) 
> - Default values and dataclass fields in `config.py` 
> - Scoring & fingering logic in `mapper.py` 

---

### 1. Tuning & Fretboard Layout

| Flag                | Default     | Description                                                                  |
|---------------------|-------------|------------------------------------------------------------------------------|
| `--tuning <NAME>`   | `STANDARD`  | Selects guitar tuning (open-string pitches).  Choices: `STANDARD`, `E_FLAT`, `DROP_D`, `OPEN_G`, `BASS_STANDARD`, `BASS_DROP_D`, `BASS_E_FLAT`, `SEVEN_STRING_STANDARD`, `BARITONE_B`, `BARITONE_A`, `BARITONE_C`, `C_SHARP`, `OPEN_C6`, `DROP_C`. :contentReference[oaicite:25]{index=25} |
| `--max-fret <INT>`  | `24`        | Highest fret number considered on the virtual neck. :contentReference[oaicite:26]{index=26} |

---

### 2. Scoring Weights (Shape & Transition)

These parameters tune the internal cost function in `_score_fingering`:

| Flag                                    | Default  | Effect                                                                                     |
|-----------------------------------------|----------|--------------------------------------------------------------------------------------------|
| `--fret-span-penalty <FLOAT>`           | `100.0`  | Cost per fret between highest & lowest note in a chord (wide stretches get big negative). :contentReference[oaicite:27]{index=27} |
| `--movement-penalty <FLOAT>`            | `3.0`    | Cost per semitone difference between successive chord fingerings. :contentReference[oaicite:28]{index=28} |
| `--string-switch-penalty <FLOAT>`       | `5.0`    | Cost per string change (symmetric difference) between chords. :contentReference[oaicite:29]{index=29} |
| `--high-fret-penalty <FLOAT>`           | `5.0`    | Penalty multiplier for average-fret > sweet-spot high. :contentReference[oaicite:30]{index=30} |
| `--low-string-high-fret-multiplier <FLOAT>` | `10.0` | Additional multiplier when high-fret penalty applies on low (thicker) strings. :contentReference[oaicite:31]{index=31} |
| `--unplayable-fret-span <INT>`          | `4`      | Span above which a fingering is flagged unplayable (score = –1000). :contentReference[oaicite:32]{index=32} |
| `--sweet-spot-bonus <FLOAT>`            | `0.5`    | Positive bonus if average fret lies between `--sweet-spot-low` and `--sweet-spot-high`. :contentReference[oaicite:33]{index=33} |
| `--sweet-spot-low <INT>`                | `0`      | Lowest fret of the “sweet spot” range. :contentReference[oaicite:34]{index=34} |
| `--sweet-spot-high <INT>`               | `12`     | Highest fret of the “sweet spot” range. :contentReference[oaicite:35]{index=35} |
| `--ignore-open`                         | `false`  | Exclude open-string (fret 0) from span calculations; only fretted notes count. :contentReference[oaicite:36]{index=36} |

_All defaults correspond to `MapperConfig` fields in `config.py`._ :contentReference[oaicite:37]{index=37}

---

### 3. Technique Inference

Controls how hammer-ons, pull-offs, legato, and taps get detected:

| Flag                            | Default | Effect                                                                                   |
|---------------------------------|---------|------------------------------------------------------------------------------------------|
| `--legato-time-threshold <F>`   | `0.5`   | Max time (in beats) between two notes on same string to consider a hammer-on/pull-off. :contentReference[oaicite:38]{index=38} |
| `--tapping-run-threshold <INT>` | `2`     | Minimum run length (consecutive non-pick events) in single-string mode to mark a TAP. :contentReference[oaicite:39]{index=39} |

---

### 4. Chord Deduplication & Quantization

How simultaneous notes get grouped and cleaned before fingering:

| Flag                                | Default  | Effect                                                                                     |
|-------------------------------------|----------|--------------------------------------------------------------------------------------------|
| `--dedupe`                          | `false`  | Remove duplicate pitches in a chord before mapping.  Maps to `deduplicate_pitches`. :contentReference[oaicite:40]{index=40} |
| `--quantization-resolution <FLOAT>` | `0.125`  | Beat-grid resolution (e.g. `0.125`=8th-note) for grouping events into time bins. :contentReference[oaicite:41]{index=41} |

---

### 5. Open-String Preference

Encourage open-string fingerings when available:

| Flag                             | Default | Effect                                                                                     |
|----------------------------------|---------|--------------------------------------------------------------------------------------------|
| `--prefer-open`                  | `false` | Apply an extra penalty to any fretted note when the same pitch is playable open. :contentReference[oaicite:42]{index=42} |
| `--fretted-open-penalty <FLOAT>` | `20.0`  | Penalty amount per fretted-versus-open note.                                                |

---

### How to use in practice

```bash
# default mapper (STANDARD, 24 frets)
gtrsnipe --tuning DROP_D \
         --fret-span-penalty 200 \
         --movement-penalty 1.5 \
         --sweet-spot-high 9 \
         --prefer-open \
         input.mid output.tab
```

1. Start with defaults.  
2. If chords end up with wild stretches, **increase** `--fret-span-penalty` or **reduce** `--unplayable-fret-span`.  
3. If your hand moves too much between chords, **raise** `--movement-penalty`.  
4. To favor open strings, add `--prefer-open` (and tune the accompanying `--fretted-open-penalty`).  

You can now iterate: tweak one parameter, re-run, examine resulting tab (and any debug logs), then repeat until you reach a comfortable fingering style.
