# BlackBox

BlackBox records your **World of Warcraft: Forever** sessions and lets you watch them again on your PC: the map, the fights, your character, and the video if you want it.

- **An addon** notes where you go and what happens to you. It only reads: it never acts in the game.
- **A viewer** for Windows shows your sessions again, and those your friends send you.

This is a test version (alpha), made by a player in their free time. It is free.

## Download

**[Download the latest version](https://github.com/blackbox-addon/BlackBox-releases/releases)**: take the `BlackBox-….zip` file, not the "Source code" files. Everything is inside: the viewer, the video recorder and the addon.

It needs Windows 11, or an up to date Windows 10.

1. Close the game.
2. Before you unzip: right-click the zip > Properties > tick **Unblock** > OK.
3. Unzip it wherever you like, but not in the game's folder.
4. Double-click **BlackBox.cmd** and follow the three steps.

## Can I trust it?

- **Your sessions and videos stay on your PC.** BlackBox has no server and no account.
- **It goes on the Internet for two things only:** to ask this page whether there is a new version (the settings turn it off), and to ask Blizzard for your characters' look if you add a key of your own.
- **Nothing hidden:** there is no installer. The zip holds BlackBox's own code as plain text (the `viewer`, `parser` and `addon` folders), run by the official Python.
- **Each download can be checked:** GitHub shows the file's SHA-256 beside it.

## En français

BlackBox enregistre tes sessions de World of Warcraft: Forever et te les fait revoir sur ton PC : la carte, les combats, ton personnage, et la vidéo si tu veux. Version d'essai, gratuite. [Télécharge la dernière version](https://github.com/blackbox-addon/BlackBox-releases/releases) (le fichier `BlackBox-….zip`) ; **avant de décompresser** : clic droit > Propriétés > coche **Débloquer**. La suite est dans `READ ME.txt`. Tes sessions et tes vidéos restent sur ton PC.

---

BlackBox is not made or approved by Blizzard Entertainment. World of Warcraft is a trademark of Blizzard Entertainment, Inc. No picture, model or sound of the game is in the download: BlackBox reads them from the game installed on your PC.

The zip also contains [FFmpeg](https://ffmpeg.org), unmodified, under the GNU GPL version 3 (build and sources: [gyan.dev](https://www.gyan.dev/ffmpeg/builds/)).
