# Apex Legends: Mouse & Keyboard Settings (from pro players)

Every recommendation here comes from **what professional players actually use**: their published
configs on ProSettings.net and setup.gg, and ProSettings' survey of 86 pros. It does **not** come
from EA's suggestions. Checked **12 December 2026 (Season 31)**. Grades are in [sources.md](sources.md).

**The pros referenced (all on mouse and keyboard):**
- **Faide**: known for his movement
- **iiTzTimmy**
- **Aceu**: former pro, now a content creator
- **YukaF**: Japanese pro

ImperialHal isn't used for mouse settings. Settings sites disagree about his current mouse
setup, and one reports he now mostly plays on controller [[Press][gameriv-hal]] [[Press][boost-hal]].

How to use this: copy a pro's setup as a **starting point**, then adjust one thing at a time in
the Firing Range. Dignitas pro CrozzoveR's advice is to **stop changing your sensitivity once
it's set** [[Pro][dig-crozz]].

---

## 1. Mouse

### Survey of 86 pros [[Pro data][ps-guide]]

| DPI | Share of pros |
|---|---|
| **800** | **63%** |
| 1600 | 16% |
| 400 | 14% |

### Individual pros

| Pro | DPI | Sens | eDPI (DPI × sens) | ADS multiplier | Source |
|---|---|---|---|---|---|
| YukaF | n/a | n/a | 960 | n/a | [[Pro data][ps-yukaf]] |
| Faide | 1700 | 0.8 | 1360 | 1.0 | [[Pro data][ps-faide]] [[Pro data][pley-faide]] |
| Aceu | 1600 | 0.9 | 1440 | n/a | [[Pro data][setup-aceu]] |
| iiTzTimmy | 1800 | 0.9 | 1620 | 1.05 | [[Pro data][setup-timmy]] [[Pro data][ps-timmy]] |

YukaF's DPI and in-game sensitivity weren't in the search results, only his eDPI.

**Recommendation:** use **800 DPI** (what most pros use) and pick a sensitivity that puts you
in the pros' range of about **960–1620 eDPI**, for example **800 DPI × 1.2–1.7**. If you're unsure,
go lower. UK pro Wacko says casual players usually run their sensitivity too high, and that a lower
one builds muscle memory faster [[Pro][redbull-wacko]]. Dignitas recommends about 20–40 cm of mouse
movement per full 360° turn and a large mousepad [[Pro][dig-crozz]] [[Pro][dig-aim]].

| Setting | Value | Who |
|---|---|---|
| Mouse acceleration | **Off** | Faide [[Pro data][sk-faide]]; Dignitas [[Pro][dig-crozz]] |
| Raw input | **On** | Faide [[Pro data][sk-faide]] |
| ADS multiplier | **1.0** (Timmy uses 1.05) | Faide [[Pro data][sk-faide]], Timmy [[Pro data][setup-timmy]] |

## 2. Video

| Setting | What pros use | Source |
|---|---|---|
| Field of view | **110**: over half of pros; the average is 107. Faide and Aceu use 110, Timmy 104 | [[Pro data][ps-guide]] [[Pro data][pley-faide]] [[Pro data][setup-aceu]] [[Pro data][ps-timmy]] |
| FOV ability scaling | **Disabled** (Faide, Timmy, Aceu) | [[Pro data][pley-faide]] [[Pro data][ps-timmy]] [[Pro data][setup-aceu]] |
| Resolution | 1920×1080 is most common (Timmy, Aceu); Faide uses 2560×1440 | [[Pro data][ps-guide-old]] [[Pro data][setup-aceu]] [[Pro data][ps-faide]] |
| Display mode | Full screen (Aceu) | [[Pro data][setup-aceu]] |
| V-Sync | **Off** (Timmy) | [[Pro data][ps-timmy]] |
| NVIDIA Reflex | **Enabled + Boost** (Faide, Timmy) | [[Pro data][pley-faide]] [[Pro data][ps-timmy]] |
| Anti-aliasing | **None** (the survey's recommendation; Faide, Timmy) | [[Pro data][ps-guide]] [[Pro data][ps-faide]] [[Pro data][ps-timmy]] |
| Texture streaming budget | **Medium** (the survey; Faide: Medium 3 GB). Timmy: Very Low 2 GB | [[Pro data][ps-guide]] [[Pro data][ps-faide]] [[Pro data][ps-timmy]] |
| Ambient occlusion | **Disabled** (Faide, Timmy) | [[Pro data][ps-faide]] [[Pro data][ps-timmy]] |
| Shadows / spot shadows | **Low** (Faide) | [[Pro data][ps-faide]] |
| Volumetric lighting | **Off** (Faide) | [[Pro data][ps-faide]] |
| Model detail | **High** (Faide) | [[Pro data][ps-faide]] |
| Texture filtering | Faide: bilinear; Timmy: anisotropic 16x | [[Pro data][ps-faide]] [[Pro data][ps-timmy]] |
| Sprint view shake | **Minimal** (Timmy) | [[Pro data][ps-timmy]] |

The pattern: **low or off for anything that costs frames or adds visual clutter, with field of view at
or near the maximum.** For a tutorial on capping FPS, EA documents the `+fps_max` launch option
[[Game fact][ea-fps]].

## 3. Keybinds

| Action | Pro binds | Source |
|---|---|---|
| **Jump** | **Mouse wheel down** (Timmy, Aceu; Faide as a second bind), as well as Space | [[Pro data][ps-timmy]] [[Pro data][setup-aceu]] [[Pro data][ps-faide-kb]] |
| Crouch | **Hold on L-Ctrl** plus toggle on C (Aceu); Timmy uses C | [[Pro data][setup-aceu]] [[Pro data][ps-timmy]] |
| Sprint | L-Shift (Timmy, Aceu) | [[Pro data][ps-timmy]] [[Pro data][setup-aceu]] |
| Heals | **Number keys**: Aceu puts healing items on 4–9; Faide uses 4 for his selected heal | [[Pro data][setup-aceu]] [[Pro data][dot-faide]] |
| Tactical / ultimate | Timmy: 3 / 4 | [[Pro data][wasd-timmy]] |
| Melee | Mouse 4, a side button (Timmy) | [[Pro data][wasd-timmy]] |
| Interact | E (Timmy, Aceu) | [[Pro data][wasd-timmy]] [[Pro data][setup-aceu]] |

**Why jump on the scroll wheel?** Scrolling sends many jump inputs very quickly, which makes advanced
movement such as tap-strafing possible. Pros are generally assumed to have it set up
[[Community][ps-faide-kb]]. You don't need it on day one, but binding it now means you won't have
to relearn your binds later.

## 4. Audio

**No pro source found.** No pro publishes audio settings in the sources checked. The only advice
available is community advice from EA's forums, so take it as that:
- Use headphones in plain **stereo**, and turn off extra virtual surround (headset software, Dolby,
  DTS). Players report that it blurs direction, since the game already mixes for headphones.
  Some players say Windows Sonic helped them, so test it [[Community][ea-forum-audio]] [[Community][ea-forum-audio2]].
- If your headset has an EQ, players suggest cutting very low bass (under ~100 Hz) and raising
  the mids, where footsteps sit [[Community][ea-forum-audio]].

---

Basics: [beginners-guide.md](beginners-guide.md) · Meta: [season-31-meta.md](season-31-meta.md) · Sources: [sources.md](sources.md)

[ps-guide]: https://prosettings.net/guides/apex-legends-options/
[ps-guide-old]: https://prosettings.net/best-apex-legends-settings-options-guide/
[ps-faide]: https://prosettings.net/players/faide/
[ps-faide-kb]: https://prosettings.net/players/faide/
[ps-timmy]: https://prosettings.net/players/iitztimmy/
[ps-yukaf]: https://prosettings.net/players/yukaf/
[pley-faide]: https://pley.gg/apex-legends/faide-settings/
[sk-faide]: https://www.sportskeeda.com/esports/faide-apex-legends-settings-configuration-keybinds-sensitivity
[dot-faide]: https://dotesports.com/apex-legends/news/faides-apex-legends-settings-and-keybinds
[setup-aceu]: https://www.setup.gg/aceu-apex-legends-setup/
[setup-timmy]: https://www.setup.gg/iitztimmy-apex-legends-setup/
[wasd-timmy]: https://wasdlife.com/pros/iitztimmy-apex-legends-settings/
[boost-hal]: https://boostmatch.gg/blog/apex-legends/articles/apex-legends-pro-settings
[gameriv-hal]: https://gameriv.com/imperialhals-updated-apex-legends-settings/
[redbull-wacko]: https://www.redbull.com/gb-en/apex-legends-pro-tips-by-wacko
[dig-crozz]: http://dignitas.gg/articles/news/apex-legends/13589/improving-your-aim-in-apex-legends-ft.-dig-crozzover
[dig-aim]: https://dignitas.gg/articles/getting-started-with-an-aim-trainer
[ea-fps]: https://help.ea.com/en/articles/apex-legends/change-and-cap-fps/
[ea-forum-audio]: https://forums.ea.com/discussions/apex-legends-general-discussion-en/headphones-and-footsteps/5720315
[ea-forum-audio2]: https://forums.ea.com/discussions/apex-legends-general-discussion-en/improve-in-game-sounds---how-to/5676306
