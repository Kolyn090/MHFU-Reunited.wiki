# Getting Started

The [MHFU Reunited browser patcher](https://kolyn090.github.io/MHFU-Reunited/) creates a patched copy of Monster Hunter Freedom Unite for iOS. It does not install the game or supply the original IPA. Japanese, Simplified Chinese and Traditional Chinese are available as options. MHnet and Cheats are not included in the current public patcher.

## What you need

- Your own original, decrypted international MHFU iOS 1.00.11 IPA. An encrypted App Store IPA will not work.
- A compatible iPhone or iPad. See [Device Compatibility](https://github.com/Kolyn090/MHFU-Reunited/wiki/Device-Compatibility).
- A modern desktop browser (Chrome, Edge or another Chromium-based browser is recommended), and enough space to hold the original and patched IPA separately.
- A sideloading method you already trust and that is compatible with your device and iOS version. Signing and installation are separate from patching.

Back up any existing save **before** installing or updating the game. See [Save Data](https://github.com/Kolyn090/MHFU-Reunited/wiki/Save-Data).

## Patch the game

1. Open the [browser patcher](https://kolyn090.github.io/MHFU-Reunited/).
2. Click **Choose IPA** and select the decrypted original file.
3. Select the appropriate device profile. If your device is not listed or you are unsure, read the compatibility page first.
4. Start patching. Wait for the patcher to finish checking the input and preparing the output.
5. Click **Download IPA** and keep the output separate from your original copy.
6. Sign and install the patched IPA using your chosen sideloading method. Confirm which existing app, if any, the installer intends to replace before accepting.

The patching work happens in your browser tab. Your selected IPA is not uploaded to a server, and the original file is not modified. The website itself is served by GitHub Pages.

## Add languages (optional)

You can add Japanese (日本語), Simplified Chinese (简体中文) and Traditional Chinese (繁體中文), in any combination and for all device profiles. They are off by default, and you don't need any other file. See [Device Compatibility](https://github.com/Kolyn090/MHFU-Reunited/wiki/Device-Compatibility#added-languages) for what has been tested.

1. Back up your save.
2. Choose your original IPA and select your device profile.
3. Turn on the languages you want under **Additional languages**, then patch, sign and install as above. If you update an existing game, use the same app identity and don't delete the game first, because that also deletes its save.
4. Choose the language in OPTIONS. A new installation asks for the language at the first start.

To go back, choose one of the original languages in OPTIONS. To add or leave out a language later, patch your original IPA again. If the new game no longer has the language you last used, it starts in English. See [Localization](https://github.com/Kolyn090/MHFU-Reunited/wiki/Localization) for what is translated and what to expect.

## First launch and updates

Check the interface and controls on your device. If you already have a hunter, make sure your expected save is present before playing or saving. The Files app is enabled in the patched game, but access to an older unpatched installation depends on that installation.

Keep a copy of the original IPA and separate backups of your saves. A signing tool may change the app's installed identity, and changing that identity when updating can make iOS treat the game as a different installation.

The patcher applies a set of improvements for your chosen device profile. Apart from the languages, you cannot turn individual changes on or off.

## If patching fails

| What you see | What to do |
|---|---|
| IPA is still encrypted | Use a supported decrypted copy of your own game. |
| Unknown binary, version mismatch or unexpected patch bytes | Check the source version and edition. Start with the original supported IPA rather than an arbitrary modified file. Do not force the patch. |
| Unsupported archive or Info.plist | Use the original supported archive structure. The browser patcher does not support ZIP64 input or an XML source Info.plist. |
| The additional languages are not offered | Reload the page to get the newest version of the patcher. |
| Unknown binary after you add or leave out a language | Start again from your original IPA, not from an IPA that already has added languages. |
| Browser runs out of memory or fails to download | Use a desktop Chromium-based browser and make sure there is sufficient memory and storage. |
| Installation or signing fails | Check your sideloading method and iOS requirements. Do not delete an existing installation to solve the problem until the save is backed up. |

For other questions, see [Known Limitations and FAQ](https://github.com/Kolyn090/MHFU-Reunited/wiki/Known-Limitations-and-FAQ).
