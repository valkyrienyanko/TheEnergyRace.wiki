## Editing Quests
In-game press E to open the inventory screen and click the quest book icon far top left. Then click enable edit mode in quests screen bottom right. You will need to click the edit mode again to save all your changes.

## Adding Blocks to Vein Mine Whitelist
There are two ways to do this. Edit the config directly at `config\diggusmaximus\blacklist.json5` or in game `Esc > Mods > "Diggus Maximus" > Config > Blacklist`.

## Removing Files from Cache
There may be some files I forgot to ignore in the `.gitignore`

Lets say they are `.bak` files.

First lets remove them from the cache.

```
git rm --cached *.bak
```

Then lets ignore all `bak` files in the `.gitignore`

```
**/*.bak
```