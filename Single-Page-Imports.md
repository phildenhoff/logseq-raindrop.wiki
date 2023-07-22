# Introduction

Single page imports allow you to put all your Raindrop bookmarks and bookmark highlights into one Logseq page, instead of across many per-bookmark pages.

> ⚠️ Single page imports are brand new and relatively un-tested. There will be problems with using it. If you're OK with that, use it! When you run into issues, please report them here on GitHub.

You first import will take a long time — it's importing everything in your Raindrop! If you want to only import recent bookmarks, you can change the "Last sync time" to some recent time.

## How to enable

1. Open up plugin Settings
2. Enable "Sync to a single page?"
3. Open up the Plugins screen
4. Reload the Raindrop plugin

https://github.com/phildenhoff/logseq-raindrop/assets/17505728/ea1e3c75-d16e-40ec-9ffe-60a7d5fcbb1d

## Configuration options

See the plugin settings menu for configuration options. Generally, you can modify:

- The name of the page bookmarks are saved to
- The formatting (using mustache) for bookmark and highlights
- How often, if at all, bookmarks are automatically synced
- Which bookmarks to import (all, or only those with highlights)

## Manual and automatic syncing

When single-page imports are enabled, the Raindrop plugin will automatically sync new highlights from Raindrop every 30 minutes (by default). You can change this or disable it in the plugin settings.

As well, you can manually sync by pressing the button in the plugin menu.

https://github.com/phildenhoff/logseq-raindrop/assets/17505728/cf8cc798-b04f-435c-a229-771400e64039

