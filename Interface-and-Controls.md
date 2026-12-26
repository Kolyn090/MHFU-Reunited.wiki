# Interface and Controls

The original [FUPatch](https://github.com/Fairuzzzzz/FUPatch) already improves scaling, safe areas, analog controls, loading screens, map placement and the bow coating display, with support for Files access and MFi controller-related improvements. I've built on that work, with particular attention to the way the game's controls feel on an iPad.

The additional changes below are available in the public patcher and were developed mainly for the iPad Air 11-inch (M2). The Gallery and Guild Card corrections apply to all seven device profiles. See [Device Compatibility](https://github.com/Kolyn090/MHFU-Reunited/wiki/Device-Compatibility) before choosing a profile.

## Touch controls

- The menu (hamburger), Gathering Hall chat and shell/bottle buttons sit closer to the screen edge and are enlarged to 150% of their original size. Their touch areas have also been adjusted.
- Bottom option buttons have improved height and positioning. Edge-gesture handling and loading text placement have been adjusted for iPad.
- On iPad Air M2 the joystick is enlarged to 120%, and the surrounding movement control to 150%.
- The right-side combat buttons are 20% larger and closer to the screen edge, making it easier to reach them with a thumb.

![Repositioned and enlarged menu, chat, shell and bottle buttons](https://raw.githubusercontent.com/wiki/Kolyn090/MHFU-Reunited/assets/ui/ui-1-anonymized.png)

[Bottom option buttons](https://raw.githubusercontent.com/wiki/Kolyn090/MHFU-Reunited/assets/ui/ui-2.jpg) · [Joystick comparison](https://raw.githubusercontent.com/wiki/Kolyn090/MHFU-Reunited/assets/ui/ui-5.png) · [Combat button comparison](https://raw.githubusercontent.com/wiki/Kolyn090/MHFU-Reunited/assets/ui/ui-6.png)

## Targeting and indicators

The large-monster targeting cursor is aligned correctly, including the indicator over the target and the animated parts of the cursor. Floating interaction indicators are centered horizontally above the hunter.

![Corrected large-monster targeting cursor](https://raw.githubusercontent.com/wiki/Kolyn090/MHFU-Reunited/assets/ui/ui-3.PNG)

[Floating interaction indicator](https://raw.githubusercontent.com/wiki/Kolyn090/MHFU-Reunited/assets/ui/ui-4.jpg)

## Item and equipment boxes

On iPad, some item and equipment lists were too close to the top of the screen. The patch lowers the lists in the home, Pokke Farm and Gathering Hall chests. It also improves the positioning and touch response of page arrows, quantity controls and confirmation buttons in the menus that have been updated.

The layout is intended to remain consistent while taking out, combining or selling items. Not every small menu is repositioned; some continue to use the original layout.

**Combine on iPad.** Until the corrective release of December 25, 2026, the second material could be drawn over the first one, and in the same way parts of the Combine, Take Out and Sell menus could be too high. It depended on where iOS placed the game in memory, so it appeared after some starts of the app and not after others. The menus now look the same after every start. If your iPad game was patched before this release, patch it again to get this correction.

The colons after the five elemental resistances on the status screen have also been aligned.

## Gallery

**All seven device profiles.** An earlier layout change had moved the panel of the Gallery list, but not its contents. The item names, the green selection highlight and the touch areas of the up and down buttons now line up with the panel again.

I tested this on an iPad Air (M2), in a private build, and on an iPhone 12. On the other iPhone profiles it has only been checked on a computer.

## Guild Card

**All seven device profiles.** The Close button was very close to the top edge of the screen. It now sits lower, and its touch area moves with it. The first version of this correction was for iPad only; iPhone followed with the corrective release of December 25, 2026.

I tested it on an iPad Air (M2), in a private build, and on an iPhone 12. On the other iPhone profiles it has only been checked on a computer.

## Online Gathering Hall

**All seven device profiles.** Opening the original online Gathering Hall could close the game on newer iOS versions. This was corrected on iPad in November, but the iPhone profiles did not get the correction until the corrective release of December 25, 2026. I tested it on an iPhone 12.

This only prevents the crash. The original online service is gone, so choosing a room still ends with a communication error. If your iPhone game was patched before this release, patch it again to get this correction.

## About the screenshots

These are examples from development on iPad. The controls may look different on other screen sizes. The Gathering Hall chat button's layout correction is available publicly; replacement online Hall Chat itself is an unreleased MHnet feature.
