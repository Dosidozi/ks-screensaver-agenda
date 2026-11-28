# Screensaver appearance for plugin cards

## Black screensaver with Hide all extras

A plugin sees the same `view: black` whether the built-in widgets are visible or hidden. These patches make `widgetsHidden` true when **Hide all extras** is on and Black is visible. A shared player leaves the face visible. A full-screen player covers it. Changing the switch sends an appearance event so existing plugins can respond immediately.

| Patch | Repository and base |
| --- | --- |
| `kiosk-satellite-appearance.patch` | [Kiosk Satellite 2026.11.36](https://github.com/jxlarrea/kiosk-satellite/commit/366606275450cfacf2f8472005ecc7b9e04b5da4) |
| `kiosk-satellite-plugins-appearance.patch` | [Plugin API reference](https://github.com/jxlarrea/kiosk-satellite-plugins/commit/aeaab907baedeb844bd6ed8a4a2dba594407cb65) |

Apply each patch in its repository with `git apply /path/to/the.patch`. The app patch includes tests for the read, the event, and full-screen and shared players. Run them from `app/` with `flutter test test/plugin_host_api_test.dart`.

## Upcoming alarm’s Skip button

KS 2026.11.30 added `alarm.state` and `getAlarmState`. Agenda and Live Activities can hide during sunrise and ringing using that API. The earlier proposal to add an alarm phase flag to the appearance is superseded.

The Clock and Weather Mood faces can also show **Skip** before sunrise or ringing. The alarm may still be idle. Its public `next` field gives a time, while the user chooses how early to show **Skip** or turns it off entirely. An upstream appearance field reporting whether the face is actually displaying **Skip**, with an event when it appears or disappears, would let cards yield only when necessary. That request is separate from the Black patch.
