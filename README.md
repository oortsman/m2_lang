# Language files

One file per language: `lang/<id>.po` (`cs`, `pl`, `es`, `uk`, `ru`, `de`, `fr`, `it`).
`template.pot` lists every English word of the mod. Do not edit it in a translation pull request.

## Edit a language

1. Copy `template.pot` to `lang/<id>.po` if the file does not exist.
2. In the header, set `Language: <id>`.
3. Write your text in each `msgstr`. An empty `msgstr` shows English.
4. Read the notes above each entry. `Where:` says where the text shows. `Limit:` is the maximum length.
5. Keep values such as `{money}` exactly as in English.
6. Keep the names in `fixed_names.txt` exactly as written.
7. Add no extra text: no numbers, no bracket notes, no hints, no extra sentences (docs/PRODUCT.md section 3).
8. Run the check: `python -I tools/lang/lang.py check lang/<id>.po`

## Test in the game

The launcher reads the file when you choose the language. No build is needed.
Copy your `.po` into the `lang` folder of your mod install, then pick the language in the launcher.

## Game text

An entry with `msgctxt "text"` and a game text ID as `msgid` overrides one line of the game's own text.
The game's own text is not in this repository. Do not commit it.

## Who reads the files

- The launcher reads `lang/<id>.po` when you pick the language.
- The game client reads it at game start (the launcher passes `language`, `english_mod_text` and `lang_folder`).
- The panel translates titles, section tabs, page tiles and catalogued controls; remaining labels fall back to English.
- The server reads it at start and translates each message for the player's language (sent in the join message).
- Options has "Always use English mod text" (default off): the mod's words show in English; the game files keep your language.
- Game text overrides (`msgctxt "text"`) are read by the client; no tool builds a game text file from them yet.
