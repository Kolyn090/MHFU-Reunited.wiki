# Save Data

Please keep a separate backup of your save before patching, updating, signing or transferring the game. The backup should be stored outside the application's own folder, so it is not lost if the app is removed or replaced.

## Public patched installations

The public patch enables the game's Documents folder in the iOS Files app. If it is accessible, look under **Files → Browse → On My iPhone/iPad** for the game's folder (often named MH Unite).

Finish saving and close the game before copying the save. Keep a copy of `savedata.dat` somewhere separate, such as a backed-up folder on your computer. If `_savedata.dat` is also present, preserve it separately; it may be a temporary or recovery candidate, not a required second file to import.

An untouched original installation may not expose its Documents folder. The patch does not provide access to another app's protected storage. Do not uninstall an inaccessible source installation to try to gain access to its save.

The actual installed app identity depends on how the IPA is signed. An update that uses the same identity may replace an existing installation; a different identity may create a separate one. Neither behavior should be assumed without checking your signing tool and backups.

## Direct migration into MHnet (private development)

A direct transfer from a supported native English iOS installation into a separate MHnet installation has worked in an in-game test. The migrated hunter was recognized, saving and reloading worked, and the original installation and progress were retained. No save conversion was required.

MHnet is not publicly available. This describes the demonstrated development workflow, not an additional option in the browser patcher.

1. Install the destination app alongside your original game. Verify that the signing tool will preserve a distinct effective app identity; cancel if it would replace the source.
2. Finish saving, close both games completely, and make a separate copy of the original `savedata.dat`.
3. In Files, locate the source game's folder under On My iPhone/iPad. Long-press `savedata.dat` and choose **Copy**, not Move.
4. Open the destination game's folder (normally MHFU MHnet, or its actual signed name). Paste directly into the folder; do not create an extra Documents subfolder.
5. Make sure the filename is exactly `savedata.dat`. Open the patched game, choose Continue, and confirm your hunter and progress before saving. Save and reload normally while retaining the original and backup.

These steps assume an empty destination save. If there is already a `savedata.dat` or `_savedata.dat` in the destination, **stop**. Do not choose Replace or Keep Both. Back up both destination files separately before deciding how to proceed. The workflow does not merge hunters or progress.

If the destination folder has not appeared, try opening the destination once without creating a save, then close it again. This is a suggestion, not a confirmed requirement. If Files still cannot access either folder, stop and use a suitable separate export method rather than removing the original app.

## Other compatibility questions

| Question | Status |
|---|---|
| Direct native English iOS save copy to MHnet | Tested successfully as described above. |
| Existing save in a publicly patched game | Preserve the original and use a consistent installation identity; never assume every signing or update path preserves the save. |
| PPSSPP or PSP save conversion to iOS | Not supported by the public patcher. |
| Existing save with an added language (Japanese, Simplified or Traditional Chinese) | The added languages use the same save format as the original ones. Make a backup first. |
| Save from the separate Japanese iOS release | Compatibility not established. |
| Save preservation across all MHnet updates | More update testing needed. |
| Save integrity during cross-platform multiplayer | Collected saves passed checks in selected tests; see [Multiplayer Development Progress](https://github.com/Kolyn090/MHFU-Reunited/wiki/Multiplayer-Development-Progress). |

There are standalone development save-inspection tools used to help compare progress and validate saves. They are not required for the Files workflow above and are not part of the public browser patcher. The project benefited from [Podroid's save tools](https://github.com/shawnw67/PomeHLE/tree/c65ca0912076fa448d2154ce8975500a8a99cc89/mhp2g-save-tools), [MHFU Save Viewer](https://github.com/Daigo829/mhfu-save-viewer), and other community projects listed in [Credits and Acknowledgements](https://github.com/Kolyn090/MHFU-Reunited/wiki/Credits-and-Acknowledgements).

Do not upload your save to a public issue or other unsolicited service. If something looks wrong, stop playing and keep the original and backup unchanged.
