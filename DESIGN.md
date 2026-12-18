# Design: automated director

Goal: from a Siege match replay, produce a broadcast-style video. The software chooses camera angles (player POVs, third person), records them and adds casters. It needs no manual editing.

## Stages

1. **Parse** (`r6cast parse`): read `.rec` files with r6-dissect. Output: players, operators, kills (killer, victim, headshot, time), plants/defuses and round results → `events.json`.
2. **Direct** (`r6cast direct`): build a shot list per round from the events.
   - Before each kill, cut to the killer's POV ~4 s ahead (lead time scales with action density).
   - Clutch (1vX): stay on the clutching player; switch to third person for the reveal.
   - Plant/defuse: third person on the planter/defuser.
   - Quiet periods: rotate among alive players with the most recent action, with a minimum shot length of 3 s to avoid jitter.
   - Output: `shots.json` = [{round, t_start, t_end, player_slot, view: pov|third}].
3. **Capture** (`r6cast capture`, runs on the Windows PC):
   - Opens the replay round in the Siege replay viewer.
   - Starts and stops OBS recording through obs-websocket.
   - Fires the camera-switch keys from `shots.json` on a clock synced to the replay timer.
   - Fallback mode, `--multipass`: record each round once per player POV (and third person), then cut entirely in ffmpeg. This is slower (≈10× playback) but frame-accurate and needs no live switching.
4. **Commentate**: Claude writes play-by-play and analyst lines from the events and shot list.
5. **Voice**: Azure TTS renders two caster voices.
6. **Edit**: ffmpeg assembles the shots, scorebug, kill-feed overlays, slow-mo replays of key kills, intro/outro and ducked game audio.

## Open questions

- Replay viewer keybinds for player switching and third person. These are read from `GameSettings.ini` or set during calibration.
- Anti-cheat: capture sends synthetic keystrokes to the game window. They're menu and spectator inputs only. **Resolved 2026-12-18:** Ubisoft approved automation as long as we don't cheat online. See [docs/ubisoft-permission.md](docs/ubisoft-permission.md).

## Status (2026-12-18): capture unblocked

Ubisoft approved automating the official replay viewer (see [docs/ubisoft-permission.md](docs/ubisoft-permission.md)). Next: first one-round capture test on a Windows machine.

## Status (2026-10-25): paused

- Done: parse (r6-dissect), director (shot list), cut, commentary/voice scaffolds, viewer control mapping.
- Paused: capture. Siege runs under BattlEye at elevated integrity, so outside input requires an admin-level agent, which carries ban risk.
- Ban-free options when resuming:
  - Use footage Overwolf Insights already records automatically (your own POV only).
  - Data-only broadcast: animated scoreboard, kill feed and map timeline from replay data, plus casters.
