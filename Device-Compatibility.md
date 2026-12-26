# Device Compatibility

MHFU Reunited targets the international iOS release of Monster Hunter Freedom Unite, version 1.00.11. The patcher checks that the input matches a supported game executable. A matching version number by itself is not sufficient if the IPA has been modified or comes from a different edition.

## Available profiles

These are the profile labels currently offered by the public patcher.

| Profile | What to expect |
|---|---|
| iPhone 11 / XR | Original FUPatch adjustments, including the device-specific crash guard. |
| iPhone 11 Pro / Pro Max | Original FUPatch device-specific layout. |
| iPhone 12 / 13 / 14 | Original FUPatch device-specific layout; the default iPhone profile. |
| iPhone 14 Pro / 15 | Original FUPatch device-specific layout. |
| iPhone 14 Pro Max / 15 Plus / 15 Pro Max | Original FUPatch large-phone layout. |
| iPhone 16 / 17 | Generic profile based on the existing phone adjustments. |
| iPad Air 11-inch | Additional native iPad layout and touch-control improvements; primarily tested on the iPad Air M2. |

The graphics-engine efficiency improvement is included in all seven profiles. The finer interface corrections described on the [Interface and Controls](https://github.com/Kolyn090/MHFU-Reunited/wiki/Interface-and-Controls) page were developed and tested mainly on iPad Air M2. The Gallery and Guild Card corrections are included in all seven profiles. They were tested on an iPad Air (M2) and an iPhone 12, and checked on a computer for the other profiles. The Combine correction concerns the iPad profile only. I haven't tested every model listed, every iOS version or every signing method.

Other iPads still need testing. The iPad Air profile may not place controls correctly on devices with different screen dimensions. Do not assume that a larger iPad or a similarly named device has identical behavior.

## Added languages

Japanese, Simplified Chinese and Traditional Chinese are available for all seven profiles, in any combination. They have only been played on two devices so far.

### Japanese

| Profile | Tested on a device | Status |
|---|---|---|
| iPad Air 11-inch | iPad Air (M2) | ✅ Tested in game |
| iPhone 12 / 13 / 14 | iPhone 12 | ✅ Tested in game on the iPhone 12. The other models are checked on a computer only. |
| iPhone 11 / XR | None | 🖥️ Checked on a computer only |
| iPhone 11 Pro / Pro Max | None | 🖥️ Checked on a computer only |
| iPhone 14 Pro / 15 | None | 🖥️ Checked on a computer only |
| iPhone 14 Pro Max / 15 Plus / 15 Pro Max | None | 🖥️ Checked on a computer only |
| iPhone 16 / 17 | None | 🖥️ Checked on a computer only |

### Simplified and Traditional Chinese

| Profile | Tested on a device | Status |
|---|---|---|
| iPad Air 11-inch | iPad Air (M2) | 🟡 Tested in game in a private build with the same Chinese texts. Not every quest, menu or conversation has been checked. |
| iPhone 12 / 13 / 14 | iPhone 12 | 🟡 The current texts were tested in game on the iPhone 12, but not every quest, menu or conversation. The other models are checked on a computer only. |
| All other profiles | None | 🖥️ Checked on a computer only |

Chinese without Japanese, and Traditional Chinese without Simplified Chinese, have not been played on a device yet.

"Checked on a computer" means that I ran parts of the game's own code with the screen sizes of these devices. It covers things like the language screen, touch areas and text size. It does not show how the game really looks and plays on that device.

## Other considerations

- The original FUPatch includes MFi controller-related support. I haven't tested every controller model or game situation.
- A successful patch does not guarantee that the game will install or run on your device.
- The standalone Japanese iOS edition is not a supported input. Japanese and Chinese for the international edition are options in the browser patcher. See [Localization](https://github.com/Kolyn090/MHFU-Reunited/wiki/Localization).
- PSP and PPSSPP builds are not patch targets. The private [MHnet](https://github.com/Kolyn090/MHFU-Reunited/wiki/MHnet-Multiplayer) work concerns multiplayer compatibility with those hunters.

If you encounter a problem, note your exact device, iOS version, selected profile and where the problem occurs. Do not share your IPA or save file publicly.
