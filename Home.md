### Status
The project is close to the next release 1.2.0.
### TODO issues

* If possible fixing some issues with NetBSD curses.

Planned after next release:

* Commands `<F` and `>F` for copying file and directories with following symbolic links enabled.
  Normally the diff tool tries to keep both trees equal, hence links are not followed.
  But in some cases this is a disadvantage.
* Possibility to prepend `dd`, `<<` etc. with a number (e.g. `3dd`) to apply operation on a number of lines.
* Two-column mode (normally not necessary, but may have advantages in some cases).