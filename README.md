# OneForAll (Everlake)

[OneForAll - Forever](https://www.curseforge.com/wow/addons/oneforall-forever) by Smoergi, version 6.7.1, for the WoW Forever 1.60 client, changed so it reads the level of every profession on realms that allow more than two primary ones.

## Changes

- Every profession in the skill list is read, not only the two that `GetProfessions()` returns.
- Saved levels and recipes of a profession are kept while the character knows it.
- The Professions overview shows up to 16 own professions. With more than 8, the "Nearest trainers" box makes room; each profession still has its Trainers page.

The first commit is the unmodified release, so `git diff` against it shows every change.

## Install

Copy the `OneForAll` folder into `Interface/AddOns`, replacing the original addon. Turn off auto-update for it in your addon manager.

## Licence

GPL-3.0-or-later, as the original. See `LICENSE` and `OneForAll/THIRD_PARTY_LICENSES.txt`.
