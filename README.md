# Cube Game

An arena shooter in which the game window itself is the arena – and it keeps shrinking. Shoot its edges to push them back out.

It is a small game for Windows, to be played on its own or from the
[Windows Toolbox](https://github.com/Windows-Toolbox/Toolbox).

## What is in it

- 18 levels from A1 to C6, and Survival.
- 15 kinds of enemies, among them some that push the walls and some that call others.
- Gun, machine gun, cannon and laser, a dash, a rocket and watchtowers.
- Stars for upgrades during a run; cores for the skill tree and cards, which you keep between runs.
- With several monitors, if you want: an arena across all of them.
- Your own pictures for the enemies.

The game itself is in English, its page in the Toolbox in German and English.

## Install

- **With the Windows Toolbox:** open **Get programs** and choose Cube Game.
- **Without it:** download the zip from the [releases page](https://github.com/Windows-Toolbox/Cube-Game/releases), unpack it
  into a folder of its own (not inside *Program Files*) and double-click `CubeGame.exe`.

**Windows blocked it?** The exe is not signed (signing costs money), so Windows SmartScreen may warn at the first start:
*More info → Run anyway*.

## What it needs

- Windows 11, 64-bit. Windows 10 should work but has not been tested, nor have virtual PCs and remote desktops. If **Smart App Control**
  is on in Windows 11, it may block the program, because it is not signed.
- Keyboard and mouse.

## Kurz auf Deutsch

Ein Arena-Shooter, bei dem das Fenster selbst die Arena ist: Es schrumpft ständig, und deine Schüsse drücken seine Ränder zurück. Das Spiel selbst ist auf Englisch, seine Seite in der Toolbox gibt es auf Deutsch. Es läuft allein oder in der
[Windows Toolbox](https://github.com/Windows-Toolbox/Toolbox).

1. In der Toolbox unter **Programme holen** Cube Game wählen – oder das Zip von der
   [Release-Seite](https://github.com/Windows-Toolbox/Cube-Game/releases) laden, in einen eigenen Ordner entpacken (nicht unter *Programme*) und
   `CubeGame.exe` doppelklicken. Warnt Windows beim ersten Start: *Weitere Informationen → Trotzdem ausführen*.
2. **Spielen** klicken. Du läufst mit WASD und zielst mit der Maus.

Zum Entfernen: den Ordner löschen. Dein Spielstand liegt mit darin.

## First steps

Press **Play** in the Toolbox, or double-click `CubeGame.exe`.

| Key | What it does |
|---|---|
| W A S D | move |
| Mouse, left click | aim, shoot |
| Right click or mouse wheel | switch weapons |
| Shift | dash |
| Space | rocket |
| B | watchtower |
| Tab | inventory |
| T | shop |
| Esc | menu |
| F3 | show or hide the keys on the screen |

Some of it has to be unlocked in the skill tree first.

## Settings and your own pictures

The game's page in the Toolbox has two settings: the key display at the start, and the arena on all monitors. Without the Toolbox, close
the game and change `key_display` and `all_monitors` in `data\settings.json`.

For a picture of your own, put a PNG file into `data\images\` and name it after the enemy, such as `shooter.png`. The page lists the names.
Draw the enemy facing right. It counts from the next start of the game.

## Good to know

- Your progress is in `data\profile.json` in the game's folder. Copy the file to back it up; to start over, close the game and
  delete it. Updates leave it alone.
- During a run the mouse stays in the game window. Esc or switching to another window lets it go.

## Uninstall

Close the game and delete its folder. Your progress is in there, too. It puts nothing elsewhere.

## More

- [What the program does to your PC, and how to report a security problem](https://github.com/Windows-Toolbox/Cube-Game/blob/main/SECURITY.md)
- [For developers: building it, and how it works](https://github.com/Windows-Toolbox/Cube-Game/blob/main/DEVELOPING.md)
- [What is new](https://github.com/Windows-Toolbox/Cube-Game/blob/main/CHANGELOG.md)
- [License (MIT)](https://github.com/Windows-Toolbox/Cube-Game/blob/main/LICENSE), except the font FreeSans Bold (© 2002 Free
  Software Foundation), which is under the GNU General Public License
