# Install

RQ MOD runs Rance Quest Magnum on its own engine, which loads mods. The game's own files stay as they
are, so you can still start the game without mods.

## With RQ Manager

[RQ Manager](manager.md) does the steps of this page for you:

1. Install Rance Quest Magnum.
2. Download RQ Manager from the [Download](../download.md) page and unzip it into the game folder.
3. Start `RQ Manager\rq-manager.exe` and click **Install RQ MOD**, then **Play**.

Its Mods page installs, updates, turns off and removes mods, and puts the last version back. The
steps by hand follow, and the rest of this page holds for both.

## Install RQ MOD

1. Install Rance Quest Magnum.
2. Download the latest `RQ-MOD-*.zip` from the [Download](../download.md) page (older versions are on
   the [Releases page](https://github.com/RQ-Modding/RQ-Mod/releases)).
3. Extract it into the game folder, so it looks like this:

   ```text
   Rance Quest Magnum/
   ├── Data/
   ├── DLL/
   ├── Face CG/
   ├── lua/
   │   └── rq.lua            definitions for mod authors' editors
   ├── mods/                 put mods here, one folder each
   ├── xsystem4/
   │   ├── api.html          the API reference, offline
   │   ├── config.json
   │   └── xsystem4.exe      start the game with this
   ├── RanceQuest.exe
   └── RQ-MOD-README.txt     these steps, in short
   ```

4. Start the game with `xsystem4\xsystem4.exe`.

The window title shows "RQ MOD" and the loader version, and the main menu shows the version too,
with a Discord icon beside it: click it to open the RQ MOD server in your browser (the game asks
first).

## Add and remove mods

[RQ Manager](manager.md) does this from its Mods page. By hand:

- **Add:** extract the mod's folder into `mods`. The folder holds at least a `mod.json` and an
  `init.lua`. Do not put an extra folder level in between (`mods/camera-zoom/mod.json`, not
  `mods/camera-zoom/camera-zoom/mod.json`).
- **Remove:** delete the folder.
- **Check:** `logs\rqmod.log` has a `Loading <id>` line for each mod that loaded, and a line that says
  why for each one that did not, such as `skip some-mod: missing dependency other-mod`; the
  [RQ MOD page](#updates) in the Mods tab of the game's Config screen lists each mod with its
  version, and in red why one did not load. Mods with settings add a page of their own there.

Mods load when the game starts, so restart the game after you add or remove one.

The [Mods](../mods.md) page lists the mods we checked, each with its download and whether it leaves
anything in your save. Other mods are shared by their authors.

## Updates

The game never goes on the network to look for updates. [RQ Manager](manager.md) does: each time
it reads its list of releases, it writes what it found in `rq-manager\updates.json` in the game
folder, and the game reads that file (since RQ MOD 2.85.0). So the game knows what was newer the
last time RQ Manager looked.

- While a newer RQ MOD, or a newer version of one of your mods, is out, the main menu shows
  **Update available** beside RQ MOD's version, at the bottom left. Point at it to see what.
- Config's **Mods** tab opens on the **RQ MOD** page: RQ MOD's version, a newer one with the address
  of its release notes, and each mod in your `mods` folder with its version. A mod with a newer
  version is shown in yellow-green at the top, with the day it came out; a mod that did not load is
  shown in red with the reason, such as `it needs RQ MOD 2.90.0` or the first line of its error.
  Point at a mod for its author, what it does and its release notes.
- At the foot of the page: when RQ Manager last looked, and **Open RQ Manager**. The game asks
  first, then starts the RQ Manager that wrote the file on this game folder. Close the game before
  you update: RQ Manager waits while the game runs.

![Config's Mods tab on the RQ MOD page: a newer RQ MOD, the mods with a newer version in yellow-green, the rest of the mods, when RQ Manager looked and Open RQ Manager](/updates/page.png)

To keep the news fresh without opening RQ Manager, run `rq-manager.exe check` from a shortcut or
from Windows' Task Scheduler: it reads the list, writes the file and closes. Without RQ Manager the
page still lists your mods and says why one did not load.

## Saves

RQ MOD keeps its saves apart from the original game's. Started from `xsystem4\xsystem4.exe`, it saves
in `xsystem4\Rance Quest\SaveData`. When the environment variable `XSYSTEM4_HOME` is set, the save
goes under that folder instead, and when only `HOME` is set, under `%HOME%\.xsystem4`. It never
writes the original game's save in `Documents\AliceSoft`.

Mods that add characters or items write them into the save like the game does, so keep a copy of the
save folder before you try a mod that adds content.

## The network box

If the game shows "Failed to send data to server (getserverversion)", click OK and play on: RQ MOD
does not connect to the game's online server, and nothing is lost. To stop the box, untick **Connect
to network** in Config, **Other 2**. It is off in a new install; a save copied from the original
game may have it on.

## A larger window

The game is drawn at 1024 by 768. In a larger window or in full screen it is scaled up with a filter,
which you pick in Config, **Other 2**: RQ MOD's settings are in the boxes there, laid out as the game's
3D tab. Click **Magnification** in the box at the left, then a filter in the box at the top right:
Standard (the game's own), Bicubic, Nearest (square pixels), Lanczos, xBRZ (for pixel art) or FSR 1
(AMD's FidelityFX Super Resolution 1, the crispest text and lines). The box under them says how each
one looks. The same six are in the menu of the window's title bar (a right click on it), with a mark
on the one in use. The Window tab has the game's two, Standard and Bicubic. Until you pick one, the
game uses Lanczos. FSR 1 only enlarges: in a window no larger than 1024 by 768 it draws as Lanczos.

On a monitor that Windows scales above 100% (Settings, System, Display, Scale; 125% is common on
laptops), the window keeps the size Windows gives it there, and the game is drawn into the screen's
own pixels with the filter you picked, so it is larger than 1024 by 768 there too: FSR 1, Lanczos or
xBRZ keep it sharpest.

When the window is larger than 1024 by 768, **Drawn at the Window's Size** (in the box at the left
of **Other 2**, and in the title bar's menu) says what is drawn at the window's own pixels instead of
scaled up with the filter:

- **Everything** (HD mode, the default): the text, the menus, the pictures and the 3D. The letters
  come from the game's font at twice their size, so the text is as sharp as the window allows; each
  of the game's pictures is enlarged on its own, about as sharp as Lanczos without its halo. The
  game's art was made at 1024 by 768: only a mod's pictures made at twice the size are sharper than
  that. See [HD mode](./hd-mode).
- **3D Only**: a fight's monsters and a quest's map at the window's pixels, the rest scaled up with
  the filter (the setting before 2.72.0).
- **Disabled**: the whole picture is drawn at 1024 by 768, then scaled up with the filter.

The filter you pick under **Magnification** is used only where the window shows the 1024 by 768
picture: with **3D Only** or **Disabled**, and for an instant in HD mode when the window's size
changes.

Discord Rich Presence (your Discord profile shows that you are playing, while the Discord app is
open) is a setting of the same box: **Discord Rich Presence**, then **Disabled** to turn it off.

## Smoother 3D

The fights and the quests' maps are drawn in 3D. To smooth the stepped edges of their models, pick
**Anti-Aliasing** on Config's **3D** tab: 2X, 4X or 8X (the 3D tab's highest quality level sets 4X).
It shows at once. It smooths the edges of the shapes, not lines inside their pictures, and leaves the
2D pictures and text as they are.

To keep the floors sharp into the distance, pick **Texture Filtering** on the same tab: 4X, 8X or 16X
Anisotropic (16X is the sharpest; the highest quality level sets 4X). Bilinear blurs a floor as it
goes away from the camera, and Point-sampling (the lowest quality level's) draws the pictures' pixels
as square blocks.

With anti-aliasing on, the edges of the shapes cut out of their pictures, such as leaves, grass and
hair, are smoothed too. **Shadow Map Resolution** sets how closely a shadow follows its model (High
shows the legs' shadows under a monster) and **Shadows** how soft its edge is: Low hard, Medium soft,
High softer.

The first time the game starts, it picks the highest quality level with 16X texture filtering
(shown as a custom level). Settings you saved before stay as they are.

## A gamepad

Rance Quest plays with a gamepad: an Xbox pad, a PlayStation pad, a Nintendo Switch Pro Controller
and the many others the SDL library knows. Connect it before or after the game starts; the first pad
connected plays, beside the keys and the mouse, and a second one waits until the first is gone.

Each button presses the key that does that thing in the game, so a pad reaches whatever the keys
reach:

| Button | What it does | The key it presses |
| --- | --- | --- |
| D-pad, left stick | Moves the cursor in menus and lists, the backlog a line, the party on a quest's map (the left stick the way it points) | The arrows |
| A | OK: the next line, the button under the cursor | Enter |
| B | Cancel: closes a menu, the backlog, the back scene or Config (a Yes or No question waits for one of the two); in a scene it hides the message window | Space |
| X | Hides the message window (A shows it again) | Z |
| Y, held | Skips the lines, those not read yet too | Ctrl |
| LB | Opens the backlog in a scene, and goes a page up in it | Page Up |
| RB | A page down in the backlog | Page Down |
| Back (View) | Opens the back scene, the pages before | Home |
| Start (Menu) | Config in a scene, and what Esc does elsewhere | Esc |
| LT, RT | The mouse wheel, up and down: a list's scroll, the camera's distance on a quest's map, the backlog | |
| Right stick | Moves the mouse; while it moved the mouse last, A and B are the mouse's left and right buttons, until the next arrow | The mouse |

The left stick moves past half its way and lets go under a third, so a stick at rest never moves the
cursor; it presses one arrow, or two on the diagonals. In the game's menus the first arrow shows the
cursor and the next moves it, as with the keys. The names are an Xbox pad's: on a PlayStation
pad A is the cross, B the circle, X the square and Y the triangle; on a Nintendo pad A and B are the
buttons labelled so. Where the game takes only the mouse, the right stick is the mouse: move it onto
the button and press A, its left button.

The setting is **Gamepad** in Config, **Other 2** (Enabled by default): Disabled, the game reads no
pad at all, for a pad that another program already turns into keys. `rqmod.log` names the pad it found
(`gamepad: Xbox Controller connected (xbox)`).

![Config's Other 2 with the Gamepad setting picked: Enabled and Disabled at the top right, what the buttons do under them](/gamepad/config.png)

- **Steam Input**: Steam can turn a pad into keys and the mouse for a game added to Steam. Either turn
  Steam Input off for Rance Quest (in Steam, the game's Properties, Controller), so RQ MOD reads the
  pad, or turn RQ MOD's Gamepad off and let Steam's layout play: with both on, a press may be taken
  twice. The same goes for any other program that maps a pad (DS4Windows' keyboard layouts, JoyToKey).
- **A pad SDL does not know** (its buttons in the wrong places, or none at all): put a
  `gamecontrollerdb.txt` with a line for it in the game's `xsystem4` folder, beside `xsystem4.exe`,
  and start the game again. The community's file at
  [SDL_GameControllerDB](https://github.com/mdqinc/SDL_GameControllerDB) has lines for thousands of
  pads; `rqmod.log` says how many lines it read.

### The screens by pad

| Screen | By pad |
| --- | --- |
| The hub, the menus, Config | The D-pad to a place or a button, A; B goes back. The tabs at the top of a screen too. |
| The quest list | LT and RT scroll it. A on a row chooses its quest and moves the cursor to Take; A takes it. |
| The Party screen | A on a character picks it up, the D-pad to a place in the party and A puts it there, as the mouse drags it. A character's STATUS button, which the keys reach only by S: the right stick and A. On the status page RB and LB go through the characters. |
| Frostbuy, the vault | A on an item picks it up, the D-pad to a character or the vault and A drops it there; a purchase asks first. Selling and donating, which the keys reach only by a letter: the right stick and A on their buttons. |
| A quest's map | The left stick walks the party the way it points, the D-pad in its eight ways. B turns the map panel's keys on and off (while on, the arrows move its cursor). LT and RT bring the camera in and out. |
| A fight | The D-pad to a skill and a target, A on each; Y held hurries the fight. With **Display all actions** off the first arrow turns the selection to the keys' way, as Q does. |
| Scenes | A, the next line; the D-pad and A for a choice; X, Y, LB, Back and Start as above. |
| The title, CG mode, Music mode, Trivia | The D-pad and A. |
| The gal monster room's 3D view | The right stick moves the cursor into the view, A held there and the right stick turn the model; the next arrow gives A back to Enter. |
| The character creator | Its questions by the D-pad and A. Its NEXT, BACK and QUIT take only the mouse, for the keys too: the right stick and A. |

A name or a line in the character creator, and any text field of a mod, takes letters from a keyboard
alone, as the game has no letters to pick with a pad. Without a keyboard, a keyboard on the screen
types there as one does: Windows' touch keyboard, or Steam's when the game is added to Steam.

Mods can read the pad too: see [`rq.pad`](../reference/api/rq.pad.md).

## Another language

A language pack, a mod, puts the game's text in another language: its scenes, menus, items,
skills, quests and characters (words drawn into its pictures stay English), and the texts of
RQ MOD and of the mods it translates. After you install one,
the title asks once whether to play in it; you can change the language any time in Config, **Other
2**, **Language**, which lists English and each language installed. The game starts in the language
you picked, and your saves stay the same in every language. See
[The game in other languages](./languages.md).

## When something goes wrong

Everything is written to the `logs` folder next to `mods`:

| File | What it is |
| --- | --- |
| `rqmod.log` | This run's log. |
| `rqmod.prev.log` | The run before. |
| `rqmod-crash-<date>-<time>.log` | Written when the game crashes: what happened, where, the game-script call stack and the last log lines. |
| `rqmod-crash-<date>-<time>.dmp` | A small Windows minidump of the same moment. |
| `rqmod-unclean-<date>-<time>.log` | The log of a run that never closed cleanly (crash, kill, hang). |

When you report a problem, attach the crash `.log` (and the `.dmp` if it is small) and say which mods
you had installed.
