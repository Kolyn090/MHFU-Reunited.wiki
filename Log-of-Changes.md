# Log of Changes

A development history of MHFU Reunited, built on FUPatch. Dates and labels describe recorded milestones at the time, not necessarily the day a change reached the browser patcher.

- **Released** — publicly available in the patcher or project pages.
- **Tested** — worked in the stated development tests; not a public release at that milestone.
- **Experimental** — a prototype or change still awaiting meaningful gameplay or device testing; not a completed public release.

Release and testing do not guarantee compatibility with every device or gameplay situation. MHnet multiplayer and Cheats remain unreleased.

## December 25, 2026

- **Released:** Corrective release: fixed a crash on all six iPhone profiles when opening the original online Gathering Hall. Earlier releases had this correction on iPad only. It does not restore online multiplayer. Device-tested on iPhone 12.
- **Released:** Corrected overlapping materials in the Combine menu on iPad. After some starts of the app, the second material was drawn over the first, and parts of the Combine, Take Out and Sell menus could be misplaced. Device-tested on iPad Air (M2) in a private build.
- **Released:** Extended the Guild Card Close button correction to all six iPhone profiles. The previous release had it on iPad only. Device-tested on iPhone 12.
- **Tested:** Confirmed the Gallery corrections on iPhone 12 and, in a private build, on iPad Air (M2). The other iPhone profiles were checked offline only.
- **Tested:** Confirmed the refined Chinese terms on iPhone 12 and, in a private build, on iPad Air (M2). All 367 terms are in both Chinese versions and were already part of the previous release. Not every text has been checked in the game.
- **Released:** Added optional Simplified Chinese (简体中文) and Traditional Chinese (繁體中文) for all seven device profiles. Earlier test builds were played on iPad Air (M2) and, more briefly, on iPhone 12.
- **Released:** Made Japanese, Simplified Chinese and Traditional Chinese independent choices in the browser patcher. The game offers only the languages you add.
- **Released:** Refined quest, item, monster, weapon and skill terms in both Chinese translations. This final wording was checked offline only.
- **Released:** Corrected the Gallery list on all seven device profiles: item names, the selection highlight and the scroll buttons line up with the panel again. Device-tested on iPad Air (M2) in a private build; iPhone profiles were checked offline only.
- **Released:** Moved the Guild Card Close button away from the top edge of the screen on iPad only. iPhone keeps the original position.

## December 24, 2026

- **Tested:** Confirmed Simplified Chinese selection at first launch and in Options, and persistence after restarting, on iPad Air (M2) and iPhone 12. Other device checks remain open.
- **Experimental:** Refined 804 Simplified Chinese texts, including item and monster names and quest wording. In-game text and layout checks remain pending.
- **Experimental:** Prepared and refined a Traditional Chinese (Taiwan) translation; game integration and device testing are pending.
- **Tested:** Confirmed Traditional Chinese (繁體中文) in a private MHnet test build on iPad Air (M2), alongside the seven existing languages. Not publicly released.

## December 23, 2026

- **Released:** Added optional Japanese (日本語) alongside the five original languages for all seven device profiles. Device-tested on iPad Air (M2) and iPhone 12; other profiles were checked offline.
- **Tested:** Verified Japanese in MHnet settings, Hall Chat and Cheats menus, a PPSSPP multiplayer quest and Guild Card display.
- **Tested:** Confirmed Simplified Chinese fonts render on iPad Air (M2) and iPhone 12.
- **Experimental:** Prepared an initial Simplified Chinese translation and language-specific menu layout corrections.

## December 22, 2026

- **Released:** Renamed the project MHFU Reunited, launched its GitHub Wiki and redesigned the browser patcher with the Guild Workshop theme.
- **Experimental:** Expanded Japanese localization to menus, dialogue, quests, item descriptions and movies.
- **Experimental:** Refined Japanese Options labels, Guild Card title wording and the Gallery logo.
- **Experimental:** Prepared translations for MHnet, Hall Chat and Cheats interfaces in six languages.

## December 21, 2026

- **Tested:** Verified Japanese character rendering and trial Japanese quest and language support.
- **Tested:** Added and tested an in-game Cheats panel with an enable switch, adjustable Damage Multiplier, status and reset controls. Online isolation still needs device testing.
- **Experimental:** Extended the Damage Multiplier to gunlance shelling and Wyvern's Fire; gameplay testing is pending.
- **Tested:** Reported successful extended multiplayer sessions; structured long-duration testing is still needed.

## December 20, 2026

- **Tested:** Demonstrated Hall Chat between iOS and PPSSPP hunters, including chat consent, names and resettable settings.
- **Tested:** Demonstrated an experimental damage boost in offline gameplay.

## December 19, 2026

- **Released:** Enlarged and repositioned right-side combat controls on iPad.
- **Released:** Improved item combining, withdrawal and selling menus, including quantity and confirmation controls.
- **Released:** Aligned elemental resistance colons on the status screen.

## December 18, 2026

- **Released:** Improved item and equipment box layouts and touch controls in the home, Pokke Farm and Gathering Hall.

## December 17, 2026

- **Released:** Enlarged the iPad joystick and surrounding movement control for easier touch access.
- **Released:** Added a user guide link to the browser patcher.

## December 16, 2026

- **Released:** Improved graphics processing efficiency across all seven device profiles. An iPad idle test showed substantially lower CPU usage; battery savings have not been measured.
- **Tested:** Redesigned the Online Gathering Hall dialog with server settings and direct hall entry on iPad.

## December 15, 2026

- **Tested:** Completed three- and four-hunter cross-platform quests, with successful hall return in tested sessions.
- **Tested:** Completed a mixed native iPad, native iPhone and PPSSPP quest, including rewards and hall return.
- **Tested:** Completed a native iPad–iPhone quest and retained rewards; hall-return communication errors remain unresolved.
- **Tested:** Checked failed and abandoned quests and rejoining after an iPad connection loss; other disconnect scenarios remain open.
- **Tested:** Migrated a supported iOS save to a separate MHnet installation using Files, without conversion.

## December 14, 2026

- **Tested:** Verified Friendship, Unity, Guild Card persistence and save integrity after a cross-platform quest.
- **Tested:** Verified item transfers in both directions and a Felyne Comrade transfer from PPSSPP to iPad, including save retention.

## December 13, 2026

- **Released:** Corrected the large-monster target question mark and floating interaction indicator alignment.
- **Released:** Introduced MHnet multiplayer in the project documentation.
- **Tested:** Verified ballista use and ownership transfer in tested iOS–PPSSPP quests.
- **Tested:** Completed initial PSP save-integrity checks and further Guild Card exchange checks.

## December 12, 2026

- **Tested:** Fixed and verified a supply-box item request compatibility issue.

## December 11, 2026

- **Released:** Enlarged and repositioned Gathering Hall chat, shell and bottle buttons and their touch areas.
- **Released:** Corrected large-monster target cursor alignment and animation.
- **Tested:** Corrected the hall-full message in a tested MHnet connection attempt.
- **Experimental:** Added optional MHnet integration to the private patcher.

## December 10, 2026

- **Tested:** Completed a quest over a community PPSSPP relay server, received rewards and returned to the hall.
- **Tested:** Verified server and hall selection and Gathering Hall seat interactions.

## December 8, 2026

- **Tested:** Corrected a case where a native hunter disappeared from the hall after returning from a quest.
- **Experimental:** Added configurable server profiles and internet relay support ahead of live testing.

## December 6, 2026

- **Tested:** Verified Guild Card and Felyne Comrade exchange and corrected flickering remote hunter health.
- **Tested:** Verified item exchanges between iOS and PPSSPP hunters and between native iOS hunters.
- **Tested:** Improved recovery from unexpected server loss in tested hall scenarios.
- **Experimental:** Added support for three- and four-hunter quest connections; broader gameplay tests remained pending.

## December 5, 2026

- **Tested:** Demonstrated cross-platform quest movement, area, supply-box and large-monster synchronization.
- **Tested:** Restored hunter visibility after a tested quest return and enabled solo entry into empty Gathering Halls.

## December 4, 2026

- **Tested:** Demonstrated cross-platform quest posting, joining and sustained two-hunter quest membership.
- **Experimental:** Implemented cooperative quest connections for subsequent gameplay tests.

## December 3, 2026

- **Tested:** Demonstrated mutual hunter visibility, movement, animations and equipment in an iOS–PPSSPP Gathering Hall.
- **Tested:** Improved hunter presence and normal departure and rejoin behavior in tested hall sessions.

## December 1, 2026

- **Tested:** Connected native iOS to a PPSSPP-compatible multiplayer server; hunter visibility was not yet working.

## November 30, 2026

- **Tested:** Demonstrated movement of a prototype hunter in PPSSPP before native iOS cross-play.

## November 29, 2026

- **Tested:** Demonstrated visibility of a prototype hunter in a PPSSPP Gathering Hall.

## November 28, 2026

- **Tested:** Demonstrated early multiplayer-server registration, reconnection and peer discovery.

## November 26, 2026

- **Released:** Corrected oversized loading text and finalized the improved iPad button layout.
- **Released:** Fixed a crash when opening the Online Guild on iPad; this did not restore online multiplayer.

## November 25, 2026

- **Released:** Added native iPad Air (M2) support with a larger, repositioned menu button and improved edge-touch response.
- **Released:** Improved Items and Combine sorting buttons and Guild Card Type, Comments and Delete button layouts and touch response.

## November 24, 2026

- **Tested:** Verified a prototype larger native menu button and matching touch area on iPad.

## November 22, 2026

- **Experimental:** Introduced the first experimental native iPad and loading-screen profiles.

## October 26, 2026

- **Released:** Added selectable iPhone profiles with device-specific layouts.

## October 24, 2026

- **Released:** Enabled save access through the iOS Files app for patched installations.

## October 23, 2026

- **Released:** Moved IPA patching into the browser so the original file stays local.

## October 22, 2026

- **Released:** Created the initial FUPatch-based IPA patcher and web interface.
