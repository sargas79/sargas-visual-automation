# SVA's own animations

Original animations made for this module. They are not JB2A content and ship with the module under its MIT license.

| Folder        | What                                                                                                  |
| ------------- | ----------------------------------------------------------------------------------------------------- |
| `force-rain/` | PF2e Force Rain: `square` (1 action), `burst` (2 actions), `charge` + `homing` (3 actions), `impact`. |

All files are VP9 WebM with alpha, 30 fps. The area clips are sized so that the spell's area is the middle 52% of the frame (recipe `scale: 1.92`): `square` draws 200 px per 5 ft, the others 100 px.

They are rendered procedurally (Python, numpy and Pillow). Rules reference them as `modules/sargas-visual-automation/assets/...`.
