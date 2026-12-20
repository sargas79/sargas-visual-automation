# SVA's own animations and sounds

Original animations and sounds made for this module. They are not JB2A content and ship with the module under its MIT license.

| Folder        | What                                                                                                                                   |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `force-rain/` | PF2e Force Rain: `square` (1 action), `burst` (2 actions), `charge` + `homing` (3 actions), `impact`.                                  |
| `fireball/`   | Fireball: `explosion` (2 s burst, rule pack and macro), `projectile_15ft` … `_90ft` (flights, macro), `launch` and `explosion` sounds. |

All animations are VP9 WebM with alpha, 30 fps; sounds are Ogg Vorbis, 48 kHz stereo, peaking at -1 dBFS. The Force Rain area clips are sized so that the spell's area is the middle 52% of the frame (recipe `scale: 1.92`): `square` draws 200 px per 5 ft, the others 100 px. The fireball burst fills about 80% of its 512 px frame (recipe `scale: 1.25`). The fireball flights are drawn at 100 px per 5 ft with 50 px padding at each end: the ball leaves the caster at the left edge and reaches the target at the right edge, so `stretchTo` with a direct URL lands it without a JB2A template.

They are rendered and synthesized procedurally (Python, numpy and Pillow; ffmpeg for encoding). Rules reference them as `modules/sargas-visual-automation/assets/...`.
