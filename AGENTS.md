# Project guidance

- `CustomKeys.txt` defines Warcraft III / DotA hotkeys; `wc3_F1F6-inventory-klotzgal.ahk` uses AutoHotkey v1.1. Keep `README.md` aligned with actual bindings and behavior.
- Before changing a hotkey, check both files for collisions. The AHK inventory bindings interfere with building and training in standard Warcraft III; the script is intended for DotA play.
- Preserve quickcast and left-Alt normal-cast behavior unless the task calls for a change. Hero reselection with `F1` after `QuickCast` has previously caused the camera to jump back after Blink; verify this behavior if touching that code.
- Rubick's stolen-spell hotkey collisions are unresolved. Do not claim that stolen spells always use `D`/`F` without a tested solution.
- There are no automated in-game tests here. Check the diff after changes and state what still needs manual testing in Warcraft III on Windows.
