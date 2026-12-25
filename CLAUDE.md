# in-tune

`index.html` is the whole app (self-contained). It mirrors the Claude artifact "IN TUNE"
(https://claude.ai/artifact/JaMfAYqee2brh31XmZEXNn, slug 8e53a1f0-db14-4b3d-9877-6c5e43c50e2f).

Whenever the artifact is changed, copy its new `index.html` here, commit, and push to `main`
so the GitHub Pages playtest build stays in sync.

## Versions and release notes

- Current version: `APP_VERSION` in `index.html` (0.1 = Dec 15 2026, 0.1.1 = Dec 17 2026).
- Release notes live in the `RELEASES` array in `index.html` and open from the
  "vX · RELEASE NOTES" link on the home screen. Write them in plain language for
  playtesters: what changed, not how.
- Not every update bumps the version. Log each shipped change under "Unreleased"
  below. When enough has piled up to matter to players (roughly a new mode or
  feature, or 6+ noticeable changes), tell L and suggest rolling into a new
  version. Only bump `APP_VERSION` and add a `RELEASES` entry after L agrees,
  then clear the Unreleased list.

### Unreleased
- New RHYTHM practice (menu → PRACTICE): wood-block metronome with tempo 40–200 and 2/4, 3/4, 4/4, 5/4, 6/8; two-bar rhythm on a percussion staff with red beat markers; every beat judged (✓ on time, ✕ early/late/missed, ms offset); mute individual click beats; timing window Tight/Normal/Relaxed; tap pad, any key or MIDI; timing-offset setting; on-time %, average early/late, streak and best.
- Rhythm: chords count as one hit timed by the first stroke; extra strokes after it (fills, double time, triplets) are never marked wrong in Practice.
- Rhythm Challenge mode: 22 notated two-bar rhythms from quarter notes in 4/4 up to eighths, rests, dotted notes, 3/4, 2/4, 6/8 and 5/4; play each once with every note on time and no extra strokes to unlock the next; progress saved, earlier challenges replayable.
- Fixed: picking a key in CHORDS (and Free Play) snapped back to the previous key.
