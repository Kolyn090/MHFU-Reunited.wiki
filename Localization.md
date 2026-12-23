# Localization

The international iOS game originally offers English, French, German, Italian and Spanish. I would like hunters to be able to play the iOS version in more languages while keeping the original choices available.

The work described below is in private development. The public browser patcher does not yet add any languages.

## Japanese (日本語)

The goal is to add Japanese as a separate language option to the international iOS release, rather than replace English or any other existing language. The project uses original Japanese game wording where an appropriate corresponding source is available, and reviews text specific to the iOS version separately.

Here is what has worked so far:

- A sixth language option, with switching between Japanese and the existing languages.
- Japanese quest titles and details in tested quests, including accepting, completing and returning from a quest.
- Japanese names and descriptions for items, equipment, skills and monsters.
- A newer combined build covers more menus, scenes, messages and dialogue. It has passed computer-based checks and I have seen some of these changes working on iPad, but the full build still needs in-game testing.

Some English labels also appear in Capcom's original Japanese game, so their presence is not necessarily an untranslated text. The original terms of use and credits have been retained.

The first-launch language selection screen, some text stored in existing saves, Guild Card title wording and reliable handling of missing or damaged Japanese resources still need work or testing. In the current experiments, a missing Japanese resource can leave the game waiting indefinitely. Not every quest, menu or language-switching scenario has been tested on a device.

Quest history can retain a title in the language in which it was originally saved. Changing the language later does not necessarily change those existing entries.

## Is this support for the Japanese iOS game?

No. Adding Japanese to the international version and patching the separately released Japanese version are separate goals. Japanese iOS edition support, Japanese-edition saves, and compatibility between different regional game editions have not been established.

I have not yet tested Japanese online play with MHnet or its compatibility with Cheats. Translations of the project's own settings and panels are also being developed separately; their layout and wording still need device and language review.

## Chinese

I plan to start with Simplified Chinese after Japanese localization is publicly released. Neither Simplified nor Traditional Chinese has been implemented yet. Finding suitable text and fonts and making them fit the game's menus will need investigation. There is no announced release date.

See [Roadmap and Collaboration](https://github.com/Kolyn090/MHFU-Reunited/wiki/Roadmap-and-Collaboration) for current priorities and [Save Data](https://github.com/Kolyn090/MHFU-Reunited/wiki/Save-Data) for save compatibility.
