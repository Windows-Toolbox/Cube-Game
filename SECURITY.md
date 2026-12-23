# Security

## What this program does to your PC

**Rights.** It needs no administrator rights, installs no driver and no service.

**Mouse and keyboard.** During a run it keeps the mouse in the game window. In a menu, or when you switch to another window, the mouse is
free. It reads keys only while its own window is active.

**Network.** It connects to `api.github.com` and GitHub's download servers, only when you check for updates or install one.
There is no telemetry, no online ranking and no server of ours.

**What is stored, and where.** Everything lies in `data\` in the program's folder:

| File | Content |
|---|---|
| `profile.json` | your progress: cores, skill tree, cards, loadout, best times |
| `settings.json` | the two settings of its page |
| `installed.json` | after an install or update: the version and the names of the program's files |
| `images\` | pictures for the enemies, if you put some there |
| `log.txt`, `log.old.txt` | starts and errors |

Nothing of it is encrypted. Outside its folder it writes nothing.

**Updates** are installed only if their signature fits the key built into the installed version.

## Limits

- The game reads the PNG files in `data\images\`. Only put pictures there that you trust.
- The exe is not signed by a certificate authority, so Windows cannot tell you who made it. Download it only from the
  releases page of this repository or through the Windows Toolbox.

## Report a problem privately

Please do not open a public issue for a security problem. On GitHub, open the **Security** tab of this repository and choose
**Report a vulnerability**. Only the maintainers can read it.
