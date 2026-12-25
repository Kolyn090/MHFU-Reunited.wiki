# Known Limitations and FAQ

## What can I download today?

The public patch for the supported international iOS version. The [browser patcher](https://kolyn090.github.io/MHFU-Reunited/) includes interface, touch-control and power-efficiency improvements, and optional Japanese, Simplified Chinese and Traditional Chinese. MHnet and Cheats are not publicly available.

## Can I use the patch on a newer device?

Check [Device Compatibility](https://github.com/Kolyn090/MHFU-Reunited/wiki/Device-Compatibility) for the available profiles. New interface changes have mostly been developed and tested on iPad Air M2. Other models and iOS versions still need more testing.

## Can I load my existing iOS or PPSSPP save?

The private MHnet build has successfully recognized and saved a hunter copied directly from a compatible native English iOS installation. The patcher does not convert PPSSPP saves, and compatibility with saves from the separate Japanese edition is unknown. Read [Save Data](https://github.com/Kolyn090/MHFU-Reunited/wiki/Save-Data) before installing or copying anything.

## What if the patcher rejects my IPA?

It requires the original supported decrypted international iOS 1.00.11 game. An encrypted, differently modified or unsupported regional build may be rejected even if its version number looks right. See [Getting Started](https://github.com/Kolyn090/MHFU-Reunited/wiki/Getting-Started) for troubleshooting. The project does not provide downloads of the game.

## Can I play in Japanese or Chinese?

Yes, on the international iOS version. Turn on the languages you want under **Additional languages** in the browser patcher. They have been played on an iPad Air (M2) and an iPhone 12, and only checked on a computer for the other models. See [Device Compatibility](https://github.com/Kolyn090/MHFU-Reunited/wiki/Device-Compatibility#added-languages) for the details. Japanese on the international version is not the same as compatibility with the separate Japanese edition, its saves or regional multiplayer differences. See [Localization](https://github.com/Kolyn090/MHFU-Reunited/wiki/Localization).

## Can I change the languages later?

Yes. Patch your original IPA again with the languages you want, and install it over the existing game with the same app identity. Back up your save first. An IPA that already has added languages can't be patched again with different ones.

## Will online training be supported?

Possibly. I think online training is worth looking into once multiplayer in regular Gathering Hall quests has been stabilized. It has not been tested yet.

## Will the patch make my battery last longer?

It reduces unnecessary CPU activity. I also noticed less battery consumption during informal gameplay comparisons, but the results depend on the device and the conditions. See [Performance and Battery](https://github.com/Kolyn090/MHFU-Reunited/wiki/Performance-and-Battery) for the measurements and their limitations.

## Does MHnet patch PPSSPP?

No. MHnet is an iOS multiplayer compatibility layer. Its purpose is to allow native iOS and PPSSPP hunters to play together. It does not distribute a PSP game patch or a modified emulator.

## Can I use Cheats online?

The experimental damage multiplier is intended for offline quests only. It is not available publicly, and more testing is needed to confirm that it stays disabled online. See [Gameplay and Cheats](https://github.com/Kolyn090/MHFU-Reunited/wiki/Gameplay-and-Cheats).

## Where can I find the source code? Can I trust the project?

The [public repository](https://github.com/Kolyn090/MHFU-Reunited) contains the public patcher source. The full development source remains private. See [Safety and Privacy](https://github.com/Kolyn090/MHFU-Reunited/wiki/Safety-and-Privacy) for my reasons, AI-assistance disclosure and advice.

If you find an issue, you are welcome to contact the project through its repository. Describe the device, game version, profile and symptoms, but do not post IPAs, saves, private logs or sensitive technical findings publicly.
