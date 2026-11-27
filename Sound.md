# Sound

## Placing stock sounds

Open the **Sounds** browser from the side bar. Every row can be played, looping sounds are marked, and the details strip
shows the sound's length, number of variants and waveform. Drag a sound into the camera, double-click it, or press
**Place speaker** to place a `sound_emitter`.

![The Sounds browser](images/panel_sounds_selected.png)

| Key | Effect |
|---|---|
| `soundalias` | The sound to play |
| `loop` | Whether the sound loops |
| `delay` | A delay before the sound starts |

Sounds can also be attached to effects with the `soundalias` key on an `fx_origin`.

## Your own sounds

Put WAV or MP3 files in a `sounds` folder next to your map. Each file becomes a sound of your map that you can use
like any stock sound.

**Tools > Sound Settings** sets, for each of your own sounds:

| Setting | Effect |
|---|---|
| Volume | Loudness, from 0 to 1 |
| Minimum and maximum distance | The range over which the sound fades, in units |
| Loop | Whether the sound loops |
| 2D | Plays the sound without a position, for music and ambience |

The settings are stored in a small file next to the sound, `<name>.iw8snd.json`. On branch `feat/full-map-capability-pass`, `<name>.iw8snd.json` also supports multi-variant weighted sound pools (`variants`) with per-variant volume/pitch ranges, probabilities, LFE/center percentages, start delays, and secondary aliases.

## Ambience and reverb

These keys work on the worldspawn, for the whole map, and on an audio zone, for one area:

| Key | Effect | Example |
|---|---|---|
| `iw8r_ambient` | A looping 2D background sound (custom sound, or stock alias on `feat/full-map-capability-pass`) | `wind_bed` |
| `iw8r_ambient_oneshots` | Random one-shot sounds every few seconds: minimum and maximum seconds, then sounds with optional weights (custom or stock on `feat/full-map-capability-pass`) | `6 12 bird_call:3 dog_bark` |
| `iw8r_reverb` | The reverb room type, one of the game's 59 types | `iw8_ext_open_space_med_1` |
| `iw8r_audio_interior` | `1` uses the game's interior settings, which muffle sounds from outside | `1` |

To create an audio zone, make a `trigger_multiple` from a brush (including non-axial convex brushes on `feat/full-map-capability-pass`) and give it the key `iw8r_audio_zone` with a zone name,
for example `hall`. The zone's reverb and ambience apply while a player is inside. On `feat/full-map-capability-pass`, `script_origin` entities with `iw8r_audio_blend` or `iw8r_audio_pa_speaker` place zone blend nodes and PA speakers, and Sound Preview auditions overlapping zones and custom sounds live.

## Footsteps and impacts

Footstep sounds and bullet impacts depend on the surface type of each material. Stock materials have their surface
type already; set it for your own materials in the [Material Editor](Custom-Materials).
