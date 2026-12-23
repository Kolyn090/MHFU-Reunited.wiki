# Credits and Acknowledgements

I've been able to work on MHFU Reunited because so many other people have spent their time making tools, researching the game and keeping the Monster Hunter community alive. I'd like to thank the people behind that work.

## The original game and the foundation

First of all, thank you to **Capcom** for making Monster Hunter Freedom Unite and bringing it to iOS. It's a game I still enjoy coming back to many years later. Most of the text in the optional Japanese language is Capcom's own.

A special thank you to **[Fairuzzzzz, the creator of FUPatch](https://github.com/Fairuzzzzz/FUPatch)**. MHFU Reunited builds on FUPatch's work on iOS screen layouts, safe areas, analog controls, controller support and browser-based patching. Without that head start, I would have had a much longer road just to get the game playing comfortably on an iPad.

## Multiplayer and Monster Hunter research

- **[PPSSPP](https://github.com/hrydgard/ppsspp)** — thanks to Henrik Rydgård and all the contributors for keeping PSP games playable and for making their networking work available to study. MHnet is being developed to play alongside PPSSPP hunters, rather than asking the existing community to use a different emulator.
- **PRO Online** — Coldbird and the other contributors laid much of the groundwork for online play on PSP.
- **[aemu_postoffice](https://github.com/Kethen/aemu_postoffice)** — thanks to Kethen and contributors for the relay work that has helped me understand how to connect to the existing multiplayer community.
- **[MHFU ModKit](https://github.com/MHFU-ModKit/modkit)** — sp00ktober and contributors have built game-analysis and debugging tools that made understanding the PSP game's behavior much easier. Parts of ModKit are reused in my development tools.
- **[mhp2g-decomp](https://github.com/tclamb/mhp2g-decomp)** — tclamb and contributors for documenting the Japanese PSP build, which has been a useful reference during research.
- **[FreedomUniteRecomp](https://github.com/PateeerQ/FreedomUniteRecomp)** — PateeerQ and contributors for public research into the game and its multiplayer behavior.
- **[MHForever](https://github.com/Mango77x/MHForever)** — Mango77x and contributors for documenting multiplayer communication and quest behavior.
- **[mhfu-re](https://github.com/SiD3W4y/mhfu-re)** — SiD3W4y for research into the game's structures.
- **[Tutikumo](https://github.com/Aoyagi01/Tutikumo)** — Aoyagi01 for technical reference material about how the game runs.
- **[FUComplete](https://fucomplete.github.io/)** — its contributors for the quest catalog and information about game editions, and for [FUCTool](https://github.com/FUComplete/FUCTool), whose published file information helped with the Japanese text.

I've also learned from the work behind [mhfu_damage_numbers](https://github.com/pggkun/mhfu_damage_numbers), [mh-psp-memory-map](https://github.com/MEKCCK/mh-psp-memory-map), [mhp3-cheats](https://github.com/9r3i/mhp3-cheats), and the many people who have shared their knowledge through guides and the [PPSSPP forums](https://forums.ppsspp.org/).

## Save compatibility research

- **[Podroid save tools](https://github.com/shawnw67/PomeHLE/tree/c65ca0912076fa448d2154ce8975500a8a99cc89/mhp2g-save-tools)** — shawnw67 and upstream contributors. The repository is now called PomeHLE; its earlier Monster Hunter save tools helped me read and compare saves. Thanks also to the UFtouchHLE, Jpcsp, kirk-engine, popsdeco and Apollo contributors whose work is credited in that component.
- **[MHFU Save Viewer](https://github.com/Daigo829/mhfu-save-viewer)** — Daigo829 for save-reading definitions adapted into my development tooling and another way to check the decoded save information.
- **[mhp2g-patterns](https://github.com/IncognitoMan/mhp2g-patterns)** — IncognitoMan for equipment structure definitions that helped with save research.
- **[mhef](https://github.com/IncognitoMan/mhef)** — Seth VanHeulen and contributors for an independent way to check decoded saves.

These tools helped me investigate save compatibility and prepare the private save inspector and migration prototype. The standalone development tools are separate from the public patcher and MHnet runtime. They are not needed to copy a supported iOS save through Files.

## Browser patcher and its dependencies

The browser patcher benefits from the work of the developers behind [React](https://react.dev/), React DOM, [Radix UI](https://www.radix-ui.com/), [fflate](https://github.com/101arrowz/fflate) for handling archives, [Lucide](https://lucide.dev/) for icons, and [Tailwind CSS](https://tailwindcss.com/) and [shadcn/ui](https://ui.shadcn.com/) for the interface. It also uses clsx, tailwind-merge and class-variance-authority.

[TypeScript](https://www.typescriptlang.org/), [Vite](https://vite.dev/), Node.js and their supporting packages are used to build the browser tool. The optional local Python service uses [FastAPI](https://fastapi.tiangolo.com/) and [Uvicorn](https://uvicorn.dev/).

## Development and testing tools

I'm grateful for the work that goes into [Ghidra](https://ghidra-sre.org/), [Unicorn Engine](https://www.unicorn-engine.org/), [LLVM](https://llvm.org/) and Clang, Apple's Xcode, SDKs and Instruments, Python, CMake, Git and GitHub. These tools have helped with understanding the game, checking changes, measuring performance and preparing builds. They aren't part of the game itself.

AI-assisted development has also played a substantial role in the research, implementation and documentation. I've written more about that in [Safety and Privacy](https://github.com/Kolyn090/MHFU-Reunited/wiki/Safety-and-Privacy).

And finally, thank you to everyone who still plays Monster Hunter Freedom Unite, shares what they've learned about it, or just enjoys seeing the game get a little more life.

## Licenses and attribution

MHFU Reunited is independent of the projects credited above. Acknowledging their work doesn't imply endorsement, collaboration or redistribution permission. The original game and assets belong to their respective copyright holders.

Here are the licenses identified so far:

- **Networking and research:** the selected PPSSPP materials carry GPL-2.0-or-later or file-specific notices; PRO Online retains its upstream file-specific notices. Relevant aemu_postoffice materials are GPL-3.0 with file-specific variants. ModKit packages reused in development tooling are MIT. mhp2g-decomp is CC0-1.0 (bundled dependencies have separate terms); FreedomUniteRecomp is GPL-3.0, MHForever GPL-3.0-or-later and Tutikumo MIT, according to the reviewed records. These research references are not an assertion that their code is included in the distributed iOS game.
- **Save tools:** the historical Podroid save-tools component is GPL-3.0-or-later, distinct from the parent project's MPL-2.0 license. MHFU Save Viewer and mhp2g-patterns are MIT; mhef is GPL-3.0-or-later. The separate development save inspector and migration prototype have GPL-3.0-or-later obligations, including applicable source, notices and build information if distributed. Neither is distributed with the current browser patcher.
- **Browser patcher:** React, React DOM, Radix UI, fflate, Tailwind CSS, clsx and tailwind-merge are MIT; Lucide is ISC; class-variance-authority is Apache-2.0. TypeScript is Apache-2.0 and Vite is MIT.

Some questions still need review, including FUPatch's applicable license or redistribution permission, the terms of research references such as mhfu-re and FUComplete, the provenance of shadcn/ui components, and the exact notices for dependencies included in the distributed patcher. The license and redistribution questions around localization resources also remain open. The Japanese text and the changed language selection picture are based on material by Capcom, and no permission has been obtained. Acknowledgement here is not a substitute for software license notices or permission to redistribute. This isn't a complete distribution-license audit.
