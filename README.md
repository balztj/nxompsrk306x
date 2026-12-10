# Rep Ledger

Personal workout tracker for the MAXPRO Air cable trainer. Runs in Chrome on Android (and Chrome/Edge on Windows) and talks to the Air directly over Web Bluetooth. No MAXPRO app or account needed.

## What it does
- Live set: rep count, mean speed per rep, estimated power, speed loss, cable range
- Spoken coaching after each rep, between-rep pause timer, rest timer between sets
- Plans from Claude or Muse in `rep-ledger.plan/v1` JSON (Plan tab copies the rules plus your last 3 Session Briefs)
- History stored on the phone (localStorage); export CSVs / Session Briefs via the share sheet to Google Drive

## MAXPRO Air Bluetooth protocol (decoded Dec 2026, firmware TERANOVO-FW-3.3)
Service `068b0a00-a37d-e411-bedb-50ed7800a5a5`
- `068b0a02` notify (16/20 bytes): `[0:2]` u16 rep count · `[14:16]` i16 cable position (counts, ~0.905 cm each, zero drifts between sessions) · `[4:6]` motor drive level
- `068b0a01` notify/read: when `[3]=0x41` and `[4]=0x06`, `[5]` = knob setting in half-pounds (10 = 5 lb … 250 = 125 lb)
- Do not write to service `f000ffc0` (TI firmware update)

## Files
`index.html` (the whole app), `manifest.webmanifest`, `sw.js` (offline cache), icons.

Power and work are estimates: knob setting × measured cable speed.
