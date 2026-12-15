# Loon Rules

A personal collection of plugins for Loon on iOS and iPadOS.

## Dongqiudi Ad Filter

This plugin blocks selected launch-screen and home-feed ad requests in Dongqiudi. It is maintained by [mm10](https://github.com/magical-messi10).

- [Plugin file](./dongqiudi.plugin)
- [Raw import URL](https://raw.githubusercontent.com/magical-messi10/loonrules/main/dongqiudi.plugin)

### Install

1. Import the raw URL in Loon's plugin manager and enable the plugin. Alternatively, add this line to your configuration's `[Plugin]` section:

   ```ini
   https://raw.githubusercontent.com/magical-messi10/loonrules/main/dongqiudi.plugin, enabled=true
   ```

2. Enable Rewrite and MitM in Loon. Make sure you have installed and trusted your own Loon certificate. The plugin declares two MitM hosts: `ap.dongdianqiu.com` and `ap.dongqiudi.com`.
3. Fully close Dongqiudi, then reopen it.

### What it matches

| Host | Path prefix |
| --- | --- |
| `ap.dongdianqiu.com` | `/plat/v4` |
| `ap.dongqiudi.com` | `/plat/v` |

The plugin matches URL prefixes, so it may not catch every ad. If the app stops loading a page or a feature breaks after an update, disable the plugin and try again.
