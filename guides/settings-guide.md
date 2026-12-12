# Apex Legends: Settings Guide (sourced)

Each setting links to its source. Source grades are explained in [sources.md](sources.md).
Checked **12 December 2026 (Season 31)**. Menu names change between seasons.

The overall rule, from EA's own PC guide: for the best performance and FPS, run the game on the
lowest graphics settings you can [[Official][ea-pc]]. Change one thing at a time and test it in
the Firing Range.

---

## 1. PC video settings

### What EA recommends [[Official][ea-pc]]

| Setting | EA's recommendation |
|---|---|
| Display mode | Full screen (single monitor) |
| Field of view | 90–110. EA notes 110 is common among competitive players, but it depends on preference and platform |
| V-Sync | Off, unless you see screen tearing |
| NVIDIA Reflex | On, if you have an NVIDIA GPU |
| Anti-aliasing | Off |
| Shadows, ambient occlusion, volumetric lighting, ragdolls | Low or disabled |
| Everything else | As low as you can, for maximum FPS |

### What pros actually use

From individual pro player pages on ProSettings.net [[Pro data][ps-hal]] [[Pro data][ps-timmy]] [[Pro data][ps-faide]] [[Pro data][ps-yukaf]]:

- **FOV:** 104–110 (for example ImperialHal 110, iiTzTimmy 104).
- **Resolution:** 1920×1080 is the most common; some use 1680×1050 (16:10), 1920×1440 or 2560×1440.
- These pages are kept up to date to different degrees (from about a month to a year old), so
  treat them as a snapshot.

Some guides, PCGamesN for example, leave **Texture Streaming Budget** higher if your GPU has
the VRAM for it (Ultra needs 8 GB) [[Press][pcgn]]. That's the one common exception to
"everything low".

### FPS, ping and performance

- Turn on **Performance Display** (Gameplay settings) to see your FPS and ping [[Official][ea-pc]].
- To cap FPS, EA documents the launch option `+fps_max`, set through Steam or the EA app
  [[Official][ea-fps]].
- **Ping:** under 100 ms plays fine; under 50 ms is especially good [[Official][ea-pc]]. If you have
  lag or packet loss, use EA's troubleshooting page [[Official][ea-ping]].

## 2. Mouse and keyboard

| Setting | Recommendation | Source |
|---|---|---|
| In-game sensitivity | Start at 3.0–5.0 and adjust | [[Official][ea-pc]] |
| ADS sensitivity multiplier | 1.0 | [[Official][ea-pc]] |
| Mouse acceleration | Off | [[Official][ea-pc]] |
| eDPI (DPI × sensitivity) | Pros sit around 880–1620; several at 960 (e.g. YukaF 960, ImperialHal 880, iiTzTimmy 1620) | [[Pro data][ps-hal]] [[Pro data][ps-timmy]] [[Pro data][ps-yukaf]] |

So at 800 DPI, a sensitivity of 1.2 gives 960 eDPI, the same as several pros. EA's 3.0–5.0
range assumes a lower DPI (at 400 DPI, 3.0 = 1200 eDPI).

## 3. Controller (console, or PC with a controller)

From EA's controls and settings pages [[Official][ea-controls]] [[Official][ea-pc]] [[Official][ea-aim]]:

| Setting | Recommendation |
|---|---|
| Response curve | **Classic** if you're new: slower input and extra "stickiness" steady your aim. Many competitive players use **Linear**, which reacts more directly but makes stick drift more noticeable |
| Look sensitivity / ADS | **4 / 3** (3 is the default ADS value); some competitive players use this |
| Aim assist | **Leave it on.** It's on by default for controllers, and EA advises against turning it off |
| Button layout | Presets: Default, Button Jumper, Button Puncher, Evolved, Grenadier, or a custom layout |

PlayStation's guide suggests trying a different layout early. **Button Puncher** (which swaps
crouch and melee) is a common choice [[Official partner][ps]].

### Advanced Look Controls (ALC)

ALC is under Settings → Controller → Movement/Aiming → Enable ALC Settings
[[Official][ea-controls]]. Turning it on disables the normal look settings
[[Community][ea-forum-alc]]. The ALC sensitivity scale is different too (it goes up to 500 instead of
8), so your old values don't carry over [[Community][ea-forum-alc2]].

**No specific ALC numbers are recommended here.** No official or verified pro source
publishes a standard ALC preset, and guides that list values contradict each other. Most guides
call ALC optional, and some pros stay on standard controls for consistency
[[Press][exputer]]. Learn on Classic 4/3 first.

## 4. Audio

There's no official EA audio preset. This is community advice from EA's forums, so judge it as
that [[Community][ea-forum-audio]]:

- **Use headphones in plain stereo.** The game's audio is already mixed for headphones, so extra
  virtual surround (headset software, Dolby, DTS, Windows Sonic) can make it harder to tell where
  sounds come from. Players disagree on Windows Sonic: some report it helped
  [[Community][ea-forum-audio2]]. Try both and keep the one where you can place footsteps best.
- If your headset has an EQ, players suggest cutting very low bass (under ~100 Hz), which
  abilities flood, and raising mids, where footsteps sit [[Community][ea-forum-audio]].

## 5. What was removed from the earlier version of this guide

The earlier version had specific values (an ALC table, a full keybind table, audio slider
percentages, frame-cap numbers) that weren't backed by a credible source, so they were removed
rather than presented as facts.

---

Basics: [beginners-guide.md](beginners-guide.md) · Meta: [season-31-meta.md](season-31-meta.md) · Sources: [sources.md](sources.md)

[ea-pc]: https://help.ea.com/en/articles/apex-legends/best-settings-pc/
[ea-fps]: https://help.ea.com/en/articles/apex-legends/change-and-cap-fps/
[ea-ping]: https://help.ea.com/en/articles/apex-legends/troubleshoot-ping-packet-loss-lag/
[ea-controls]: https://help.ea.com/en/articles/apex-legends/pc-and-controller-settings/
[ea-aim]: https://help.ea.com/en/articles/apex-legends/aim-assist/
[ps]: https://www.playstation.com/en-gb/games/apex-legends/tips-to-win-in-apex-legends/
[ps-hal]: https://prosettings.net/players/imperialhal/
[ps-timmy]: https://prosettings.net/players/iitztimmy/
[ps-faide]: https://prosettings.net/players/faide/
[ps-yukaf]: https://prosettings.net/players/yukaf/
[pcgn]: https://www.pcgamesn.com/apex-legends/best-settings-pc-steam-deck
[exputer]: https://exputer.com/guides/settings/apex-alc/
[ea-forum-alc]: https://forums.ea.com/discussions/apex-legends-general-discussion-en/advanced-look-controls-help/5244591
[ea-forum-alc2]: https://forums.ea.com/discussions/apex-legends-general-discussion-en/alc-advanced-look-controls-value-help-/5544719
[ea-forum-audio]: https://forums.ea.com/discussions/apex-legends-general-discussion-en/headphones-and-footsteps/5720315
[ea-forum-audio2]: https://forums.ea.com/discussions/apex-legends-general-discussion-en/improve-in-game-sounds---how-to/5676306
