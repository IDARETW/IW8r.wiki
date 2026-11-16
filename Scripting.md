# Scripting

Many behaviours need no script at all (see [[Triggers and Behaviours|Triggers-and-Behaviours]]). For everything else,
your map can have its own script, written in the game's scripting language, GSC.

## Creating a script

**File > New Script** creates `<map name>.gsc` next to your map and links it to the map. The build adds your script to
the script it generates for the map, so your code runs together with the generated behaviours.

## The Script panel

Open the **Script** tab of the bottom panel.

![The Script panel](images/script_dock.png)

- **Syntax highlighting** and **completion** for more than 3,000 of the game's built-in functions.
- **Check** finds unbalanced brackets, unterminated strings and comments, and other common mistakes. Click a message
  to jump to its line.
- **Insert Behaviour** adds ready-made code for a sliding door, a rotating door, a lift, a teleporter, a jump pad, a
  spinner, a timed effect, a trigger message, and a HUD message with an icon.

When the build reports an error in your script, double-click the message in the Compile log to open the script at the
matching line.

## Working with triggers

The generated map script watches the trigger volumes for you. Use these functions instead of looking triggers up
yourself:

| Function | Returns |
|---|---|
| `iw8r_trigger("name")` | An object that is notified with `"trigger"` and the player each time the named trigger fires |
| `iw8r_in_trigger(player, "name")` | Whether the player is inside the named trigger |

```
trig = iw8r_trigger("gate_trig");
for (;;)
{
    trig waittill("trigger", player);
    // open the gate...
}
```

## Your own HUD pictures

**Compile > HUD Images Folder** opens the folder `<map name>.hud` next to your map. Put pictures in it (PNG with
transparency works best). A file named `flag.png` becomes the HUD image `hud_flag`, which your script can draw:

```
icon = newhudelem();
icon.x = 20;
icon.y = 120;
icon setshader("hud_flag", 64, 64);
```

Use names the game does not already use. A map can have up to 64 HUD pictures.

## Your own fonts

Put a TTF or OTF font file in the same `<map name>.hud` folder and describe what to draw in a file named `fonts.txt`,
one line per entry:

```
label  | title  | MyFont.ttf | 64 | #ffcc00 | Welcome to my map
glyphs | digits | MyFont.ttf | 48 | #ffffff | 0123456789:
```

A `label` line creates one picture of a line of text; a `glyphs` line creates a picture per character. Your script can
then use:

| Function | Effect |
|---|---|
| `iw8r_font_label("title", x, y, height)` | Shows a label |
| `iw8r_font_text("digits", "12:30", x, y, height)` | Writes text made of a glyph set's characters and returns its pieces |
| `iw8r_font_clear(pieces)` | Removes text written with `iw8r_font_text` |

**Insert Behaviour > Countdown in the map's own font** shows a complete example.

## Your own text

**Compile > Map Text File** opens `<map name>.str` next to your map. Each entry has a reference and the English text:

```
REFERENCE   HINT_GATE
LANG_ENGLISH "Press ^3[{+activate}]^7 to open"
```

In your script, refer to the entry as your map's id in capitals, a slash and the reference:

```
trig sethintstring( &"MP_YOURMAP/HINT_GATE" );
```

`^1` to `^7` change the text colour, `\n` starts a new line, and `[{+activate}]` shows the player's Use key. The build
reports references your script uses that the file does not contain.

## Your own game types

**Tools > Game Modes > New game type script** creates a template for a game type of your own, a team mode in which
kills score points, next to your map. Edit it, build the map and start a match with that game type. The build checks
that the game type's name is new and that the script has a `main()` function.

## Mode rules without scripting

A game mode preset can change how its mode plays for every player: maximum health, movement speed, a single weapon
instead of the loadout, and infinite ammunition. See [[Warzone]].
