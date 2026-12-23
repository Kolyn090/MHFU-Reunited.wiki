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
| iPad Air 11-inch | Additional native iPad layout and touch-control improvements; primarily tested on the iPad Air M2. The only profile with the optional Japanese language. |

The graphics-engine efficiency improvement is included in all seven profiles. The finer interface corrections described on the [Interface and Controls](https://github.com/Kolyn090/MHFU-Reunited/wiki/Interface-and-Controls) page were developed and tested mainly on iPad Air M2. I haven't tested every model listed, every iOS version or every signing method.

Other iPads still need testing. The iPad Air profile may not place controls correctly on devices with different screen dimensions. Do not assume that a larger iPad or a similarly named device has identical behavior.

## Other considerations

- The original FUPatch includes MFi controller-related support. I haven't tested every controller model or game situation.
- A successful patch does not guarantee that the game will install or run on your device.
- The standalone Japanese iOS edition is not a supported input. Japanese for the international edition is available for the iPad Air 11-inch profile. See [Localization](https://github.com/Kolyn090/MHFU-Reunited/wiki/Localization).
- PSP and PPSSPP builds are not patch targets. The private [MHnet](https://github.com/Kolyn090/MHFU-Reunited/wiki/MHnet-Multiplayer) work concerns multiplayer compatibility with those hunters.

If you encounter a problem, note your exact device, iOS version, selected profile and where the problem occurs. Do not share your IPA or save file publicly.
