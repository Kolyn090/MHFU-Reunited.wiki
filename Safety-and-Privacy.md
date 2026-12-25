# Safety and Privacy

MHFU Reunited is an unofficial, independent project. It is not affiliated with, sponsored by or endorsed by Capcom, PPSSPP or the other projects mentioned in this Wiki.

## Experimental software

This project is heavily AI-assisted. That has allowed me to make progress much faster than I could have on my own, but it also means there may be unknown bugs or risks. I have been making an effort to preserve the original game's behavior and protect players' saves, but I cannot guarantee that every scenario is safe.

Use the patch at your own risk and always [back up your save files](https://github.com/Kolyn090/MHFU-Reunited/wiki/Save-Data). I cannot take responsibility for damage or data loss caused by using the patch.

## Browser patching

The current browser patcher processes the selected IPA locally in the browser tab. It does not upload the IPA or modify the original file. You still load the website and its resources from GitHub Pages, and signing or sideloading is handled by your chosen tools. The local patching claim does not mean that the website, your browser or third-party installation services have no network activity.

The project does not supply the original game IPA. Users must provide their own copy. The optional Japanese language support contains original Japanese game text by Capcom. The optional Chinese texts are unofficial translations of the game's text. The optional languages also contain changes to the game's language selection picture. Capcom has not approved or endorsed this. All rights to the game and its assets belong to their respective copyright holders; the screenshots in this Wiki illustrate development and gameplay.

## Multiplayer and Hall Chat

MHnet is still private. I want iOS hunters to be able to play with the existing PPSSPP community without negatively affecting other players or their save data. I'm checking how the games work together, what happens when they receive unexpected or incompatible game data, and whether saves and sessions remain intact.

Even when a session works, connection failures, incompatible game data and other players' behavior can affect play. MHnet does not make the original game secure by itself, and more testing is needed before release.

The private Hall Chat feature is designed to be off until the player makes an explicit choice. It provides settings for chat participation and the name used in messages. The following points matter when using multiplayer:

- Chat is not encrypted. Messages go through the selected multiplayer server; other hunters and the server operator may read them, and the operator may log them.
- Other hunters can still see your in-game hunter identity if you decline chat. Your connection also registers a name with the selected server, and chat names may appear on public server status pages. Turning chat off does not make online play anonymous.
- Do not share passwords, personal information or private save files in chat. Other players' identities are not verified.
- Resetting chat settings clears local chat state and changes future participation choices; it cannot recall messages that were already sent.
- Developer diagnostic records may contain game and network information. Review and redact them before sharing. Do not post raw logs or captures publicly.

## Source availability and trust

The public repository contains the browser patcher's source and public patch definitions. The rest of the development source, particularly the experimental multiplayer work, is still private.

I've kept that work private as a precaution while I continue evaluating compatibility and safety. I also understand why some players may be uncomfortable with a heavily AI-assisted project whose full source is not publicly available.

Whether or not you trust the project is entirely up to you. I don't expect anyone to blindly trust it just because I say I'm taking safety seriously. If you find something suspicious or are uncomfortable with the risks, don't use the patch. You're always welcome to follow development without installing it.

See [Credits and Acknowledgements](https://github.com/Kolyn090/MHFU-Reunited/wiki/Credits-and-Acknowledgements) for the role of external projects and their work.
