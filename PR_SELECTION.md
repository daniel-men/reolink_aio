# PR selection for `ha-doorbell-live`

Base: `main` at 0174994 (Add get_lens_type cmd_id 738), version 0.23.3.
Checked against starkillerOG/reolink_aio on 10 Dec 2026 via the GitHub API.
Target device: Reolink Video Doorbell (battery), Baichuan-only, UDP/TCP, fw v3.0.0.7261.

## Selected

| PR | Head | State (10 Dec) | Applied as | Decision |
|---|---|---|---|---|
| #218 Add live video streaming for battery cameras over Baichuan | ea22791 | open | 034b8f7 (cherry-pick, clean) | Take. Core of live video |
| #219 Add two-way audio (talk) over Baichuan | eb33293 | open | 1789f85, c171f38, e03a838, af9df29, 75ec84d, b556230 (six commits, clean) | Take. Core of talk |

Notes on the selected PRs:
- #218 and #219 were written against older mains. Both applied to 0174994 without conflicts. Their own comments report conflicts on the earlier base, which were resolved there; the resolution is what came through.
- #219 includes commit "Do not add tests", which removes `tests/test_talk.py`. The branch has no unit tests for talk. Device tests are the only check for it.
- #219 includes the ADPCM nibble-order fix (b556230). Verified by the PR author and by lorek123 on an E1.
- Reviewers on #218 reported that an earlier head failed on an E1 (`UnicodeDecodeError`, wrong stop). The current head uses `stream_live_mp4` and `send_payload_stream`, and the author reports clean streams on Video Doorbell PoE, TrackMix and MagiCam. The E1 result is not reported for the current head.

## Not taken, planned in the handoff

| PR | Head | State | Reason |
|---|---|---|---|
| #261 Also lower the keepalive interval when reestablishing fails | 74cf83c | closed, not merged | The maintainer fixed the same issue on main in a1816d4 (Baichuan login throttling 15 → 5 s). Already in main. |
| #251 Skip repeated frames between stream segments | 028dc28 | closed, not merged | The maintainer fixed the same issue on main in 0e6dede. Already in main. The follow-up work continues in #252, which is recording-download only (rejected). |
| #263 Do not report two-way audio support for NVR channels | b6933b5 | open | Rejected by the criteria: NVR-only fix. No effect on a standalone doorbell. |

## Not taken, outside the criteria

| PR | Why |
|---|---|
| #164 (older Baichuan live stream and talk) | Superseded by #218 and #219, based on an older main. |
| #243, #250 | Already in main (7a18876, ff4f441). |
| #260 schedule tables, #252 recording download, #246 auto reboot and firmware, #230 and #229 Wi-Fi, #209 alarm and schedule tables | Settings or recording features (rejected). |
| #259 firmware-update detection, #238 ONVIF event, #228 DST, #222 AlarmEvents, #216 digest login, #206 detection capabilities, #201 stream token, #183 OSD fallback, #145 SSL upload | Not on the live or talk path for this device. |

## Candidates to review, not taken in this branch

| PR | Why it might matter | Status |
|---|---|---|
| #221 Raise the timeout instead of a LoginError when a UDP retry can't login yet | Battery reconnect over UDP (fixes #194). Fits the "battery or UDP connection stability" criterion. Open, not yet applied or tested here. | Decide before the device test. Not in the handoff's list. |
| #248 Check privacy mode before the first login with cached host data | Home Assistant restart with cached data (fixes #247). Relevant to startup on a sleeping doorbell. Open, not applied. | Decide before the device test. |

## Version

`setup.py`: `0.23.3` → `0.23.3+doorbell.1`.

## Local fix: config refresh woke the sleeping doorbell (0.23.3+doorbell.2)

Not from an upstream PR. A battery doorbell pushes `cmd_id 580` (modifyCfg,
`cmdId 208` = power LED / IR lights) right after it goes to sleep. The library
read that config at once, which woke the doorbell, which then went to sleep
and pushed 580 again: a wake-up every 15–30 s. Upstream main has the same
handler. Config changes reported by a sleeping battery camera are now read
when the camera wakes up by itself.
