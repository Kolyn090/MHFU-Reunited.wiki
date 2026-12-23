# MHnet Multiplayer

MHnet is the cross-platform multiplayer compatibility layer within MHFU Reunited. It is being developed so hunters playing native Monster Hunter Freedom Unite on iOS can meet and hunt together with hunters playing the PSP game through [PPSSPP](https://www.ppsspp.org/).

**MHnet is not publicly available yet.** The current browser patcher does not include it.

## How it works

MHFU's iOS and PSP versions are closely related, but they do not communicate in exactly the same way. MHnet allows the native iOS game to communicate with the multiplayer environment used by PPSSPP and helps the two versions interpret supported game information.

For example, when an iPad hunter enters a Gathering Hall, another hunter playing through PPSSPP should be able to discover that player, see them in the hall, join a quest and play alongside them. Supported interactions, such as exchanging items and Guild Cards, should feel like the original game.

MHnet runs on the iOS side. I am not developing a PSP patch or distributing a modified PPSSPP emulator.

The work builds on knowledge from PPSSPP, PRO Online, relay projects such as [aemu_postoffice](https://github.com/Kethen/aemu_postoffice), and the wider Monster Hunter research community. See [Credits and Acknowledgements](https://github.com/Kolyn090/MHFU-Reunited/wiki/Credits-and-Acknowledgements).

## Gathering Hall and server settings

The private development builds include a redesigned Online Gathering Hall interface. The idea is to choose a compatible server and hall in Server Settings, then enter that hall directly rather than going through the original matchmaking options.

![Experimental MHnet Online Gathering Hall interface](https://raw.githubusercontent.com/wiki/Kolyn090/MHFU-Reunited/assets/multiplayer/online-1.PNG)

[Server selection example](https://raw.githubusercontent.com/wiki/Kolyn090/MHFU-Reunited/assets/multiplayer/online-2.PNG) · [Hall selection example](https://raw.githubusercontent.com/wiki/Kolyn090/MHFU-Reunited/assets/multiplayer/online-3.PNG)

These screenshots show earlier development builds, so names, settings and labels may change. The servers shown are community servers, not official Capcom services or recommendations.

## Playing together

Private experiments have demonstrated hunter discovery, quests, completion and rewards, including sessions with three and four hunters. Some item, Guild Card and progression exchanges have also been checked.

![Cross-platform gameplay experiment](https://raw.githubusercontent.com/wiki/Kolyn090/MHFU-Reunited/assets/multiplayer/online-6.png)

[Gathering Hall example](https://raw.githubusercontent.com/wiki/Kolyn090/MHFU-Reunited/assets/multiplayer/online-4.png) · [Multiple hunters](https://raw.githubusercontent.com/wiki/Kolyn090/MHFU-Reunited/assets/multiplayer/online-5.png)

## Hall Chat

An experimental Hall Chat feature allows basic text communication between iOS and PPSSPP hunters. It includes a first-use privacy notice, optional participation and a chat name setting. Basic cross-platform messaging, the first-use consent prompt and selected settings-reset behavior have worked in testing.

[First-use chat notice](https://raw.githubusercontent.com/wiki/Kolyn090/MHFU-Reunited/assets/multiplayer/online-7.PNG) · [Hall Chat example](https://raw.githubusercontent.com/wiki/Kolyn090/MHFU-Reunited/assets/multiplayer/online-8.png)

Chat is not encrypted or anonymous. See [Safety and Privacy](https://github.com/Kolyn090/MHFU-Reunited/wiki/Safety-and-Privacy) for details on chat names, messages and what servers can see.

## Development status

I want to avoid negatively affecting the existing PPSSPP multiplayer community. Several parts of multiplayer are working, but I still have work to do on reliability, recovery after connection loss and safety.

The detailed [Multiplayer Development Progress](https://github.com/Kolyn090/MHFU-Reunited/wiki/Multiplayer-Development-Progress) page lists individual capabilities. There is no announced release date.
