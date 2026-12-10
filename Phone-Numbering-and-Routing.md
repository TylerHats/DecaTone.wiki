# Phone Numbering, Routing and Dial Codes

This guide covers DecaTone's extension schema, speed dialing, rotary shortcodes, service lines, in-call commands, and privacy/DND policies.

---

## 1. Composite Extension Schema & Allocation

Configure numbering rules in **Admin Center → Settings**:
- **Extension Length**: Configurable 3 to 7 digits (`phone_number_min_length` / `phone_number_max_length`).
- **Composite `(area_code, phone_number)` Uniqueness (Migration 15)**: Supports assigning the same extension number across distinct area codes cleanly while blocking same-area duplicates via `idx_users_area_phone`.
- **Assignment Modes**: User choice on registration, sequential allocation, or random allocation.
- **Reserved Prefixes**: Service codes (`0`, `00`, `111`, `119`, `300`, `411`, `567`, `611`, `711`, `90x`, `069`, `072`, `073`, `078`, `079`) and emergency numbers (`911`, `112`, `999`) are reserved against extension collisions.

---

## 2. Rotary Speed Dial (Slots `1`–`9`)

Assign favorite contacts to single digits `1` through `9` in **Friends & Speed Dial**:
- Lift the handset (hear dial tone) and dial a single digit `1`–`9`.
- After a 1.8-second completion window without further digits, DecaTone places the call automatically (respecting call forwarding targets if set).

---

## 3. Special Dial Codes & Telephony Service Lines

| Dialed Code | Service / Action | Behavior |
| :--- | :--- | :--- |
| **`0`** (idle) | **Voicemail Inbox** | Streams chunked `[0x03]` zero-access encrypted voicemails to your handset or WebPhone (`1` replay, `3` next, `7` delete, `9` keep). |
| **`00`** | **Household Intercom** | Pages and bridges other paired telephones on your own account. |
| **`0 + [Ext]`** | **Direct Voicemail Memo** | Sends caller directly to `[Ext]`'s voicemail without ringing their bells. |
| **`069`** | **Last Number Redial** | Redials the most recent inbound caller number from CDR history. |
| **`072 + [Ext]`** | **Enable Call Forwarding** | Activates unconditional call forwarding to `[Ext]` and speaks confirmation. |
| **`073`** | **Disable Call Forwarding** | Disables call forwarding on your account and restores local ringing. |
| **`078`** | **Read DND Status** | Speaks your active Do Not Disturb status aloud. |
| **`079`** | **Toggle DND** | Toggles manual Do Not Disturb on or off from your rotary dial. |
| **`111`** | **Bell Ringback Test** | Hang up and wait ~3 seconds; the switchboard rings back your phone's bells. |
| **`119` / `099`** | **Acoustic Echo Loopback** | Real-time `[0x00]` voice loopback to check mic sensitivity and earpiece volume. |
| **`411`** | **Speaking Clock** | Speaks current date/time in configured `system_timezone` with classic time pips. |
| **`567` / `300`** | **Modem Handshake Test** | Plays classic Bell 103 / V.34 modem negotiation tones. |
| **`611`** | **Line Diagnostics** | Speaks live Wi-Fi RSSI, firmware version (`1.4.0`), bell Hz, rotary PPS & break/make ratio, free heap, and E2EE key status. |
| **`711`** | **Weather Hotline** | Reads current conditions for configured `weather_location` (or Geo-IP) via Open-Meteo. |
| **`900`–`909`** | **Home Assistant Triggers** | Triggers configured MQTT rotary automations when HA MQTT is enabled (plays reorder tone if MQTT is off). |
| **`911` / `112` / `999`** | **Emergency Intercept** | Plays immediate recorded warning that DecaTone cannot connect emergency calls. |

---

## 4. In-Call Rotary Controls & Hook-Flash

While on an active call:

| Action | Function | Behavior |
| :--- | :--- | :--- |
| **`0`** | **Reject Call Waiting** | Sends a secondary call waiting caller directly to voicemail. |
| **`1`** | **Accept Waiting / Intercept VM** | Bridges directly to an incoming Call Waiting caller, or intercepts a caller currently leaving a live voicemail (`start_screening`). |
| **`2`** | **Mute / Unmute Mic** | Toggles microphone mute state (`{ isMuted, muted }`) with confirmation chirp. |
| **`3 + [Ext]`** | **Conference Invite** | Invites another friend into a `[0x04]` E2EE multi-party conference (up to 5 concurrent participants, including you). |
| **`5`** | **Spoken Safety Code** | Speaks the 2-word ZRTP Safety Code for the current E2EE call so both parties can compare it aloud. |
| **`8`** | **Park / Unpark Call** | Parks the active call with comfort chimes for the remote peer; dial `8` (or lift/flash another handset on your account) to unpark. |
| **`9`** | **Trust Changed Key (TOFU)** | Accepts a changed peer identity key after you have verified it out-of-band; media keys are withheld until you confirm. |
| **Hook-Flash (`80ms–500ms`)** | **Waiting / Park Toggle** | Brief cradle tap accepts a waiting call, resumes a parked call, or parks an active call. |

---

## 5. Call Privacy & Do Not Disturb (DND)

- **`everyone`**: Any switchboard user can ring your handsets.
- **`friends_only`**: Only accepted friends ring your handsets; others route straight to voicemail.
- **`dnd`**: Non-VIP calls route straight to voicemail while dial tone switches to DND warble (`dnd_dial` / `stutter_dnd`).
- **`closed`**: Rejects inbound calls immediately with a busy signal without routing to voicemail.
- **Emergency Breakthrough & VIPs**: Scheduled quiet hours support expiring manual overrides (`dnd_override_until`), optional repeated-call breakthrough (calling twice within 3 minutes), and per-friend VIP overrides.
