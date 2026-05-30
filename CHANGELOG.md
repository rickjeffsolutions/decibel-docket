# CHANGELOG

All notable changes to DecibelDocket will be documented in this file.

---

## [2.4.1] - 2026-05-12

- Fixed a regression where geofenced permit boundaries would occasionally snap to the wrong coordinates after a DST rollover — thanks to whoever filed #1337, genuinely nasty edge case
- Complaint intake form no longer resets the incident category dropdown on mobile Safari (this has been broken for an embarrassingly long time)
- Minor fixes

---

## [2.4.0] - 2026-04-03

- Automated violation notice generation now supports per-municipality letterhead templates; you can upload a logo and set the legal boilerplate from the admin panel instead of editing config files like an animal
- Overhauled the IoT sensor mesh polling logic to reduce dropped readings during high-traffic weekend windows — live dB feed should be significantly more reliable now, closes #892
- Added threshold bracketing so officers can configure stepped warning levels (e.g. 75 dB / 85 dB / 95 dB) instead of a single hard cutoff per permit zone
- Performance improvements

---

## [2.3.2] - 2026-01-18

- Patched an issue where the acoustic event timeline would desync from permit schedule data if a permit was amended within 2 hours of the event start (#441)
- Hardened the sensor node re-authentication flow — nodes were silently dropping off the mesh after ~72 hours of uptime and I only noticed because a pilot municipality called me

---

## [2.2.0] - 2025-08-07

- First real release with multi-jurisdiction support; a single DecibelDocket instance can now manage sensor meshes and permit calendars across multiple municipalities with separate officer logins and isolated violation records
- Rewrote the dashboard map layer to stop leaning on the old tile provider that was going away anyway — switched to a self-hosted solution, load times are noticeably better
- Noise incident report exports now include a structured dB event log suitable for use as evidentiary attachment in municipal court proceedings, which was basically the number one feature request since launch
- Minor fixes