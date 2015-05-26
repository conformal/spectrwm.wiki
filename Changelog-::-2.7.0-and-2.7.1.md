**Andreas Eriksson (1):**
* Change libswmhack.so to use RTLD_NEXT functionality when _GNU_SOURCE is defined, and add some error handling.

**Campbell Barton (3):**
* Mouse button mapping config option, by levaidaniel
* Resolve memory leaks on exit.

**Jonathan Armani (2):**
* Add a new visible_noswap option that allow to not swap two visible workspace
* Document visible_noswap and at it in spectrwm.conf

**Marco Peereboom (4):**
* adjust copyright dates
* ad yuri to copyrights
* add queue.h to OSX
* Prepare for release 2.7.0.

**Reginald Kennedy (14):**
* Fix autorun.
* Change rg_move_(prev|next) and stack_balance to be unbound by default.
* Revert "Mouse button mapping config option, by levaidaniel"
* Add missing binds to keymapping files.
* Add new option: warp_focus
* Fix segfault when attempting to switch workspace during startup.
* Keep function prototypes in alphabetical order.
* Fix MINIMALBORDER on region focus cycling.
* Additional shutdown cleanup.
* Sort quirks in man page.
* Tweak the urgency indicator default padding for urgent_collapse = 1.
* Cleanup libswmhack.so.
* Pacify -Wconditional-uninitialized warnings.
* Improve the bind[] option to accept pointer buttons.
* Cleanup osx/queue.h whitespace.

**Yuri D'Elia (6):**
* Implement stack_balance and assign it to M-S-
* Implement quirk NOFOCUSCYCLE to remove a window from the normal focus cycle.
* Add 'maximize_hide_bar' to also hide the bar when maximing a window.
* Implement rg_move_prev/rg_move_next to move workspaces across regions/screens.
* Strip trailing padding with urgent_collapse
* Add 'MINIMALBORDER' quirk to remove borders from floating/unfocused windows.