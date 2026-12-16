# Avatar-Awakens-Modpack

The Avatar Awakens modpack for Technic Launcher (Minecraft 1.20.1, Forge).

## How it's published

Every push to `main` runs the **Build modpack zip** workflow (`.github/workflows/modpack.yml`). It zips
everything in this repo (except the README and the git/GitHub files) and uploads it as `modpack.zip` to
the **pack** release.

Technic's **Modpack URL** (set once, on technicpack.net) is:

```
https://github.com/ViTheAxolotl/Avatar-Awakens-Modpack/releases/download/pack/modpack.zip
```

After an update, raise the pack's version on technicpack.net so players are offered the update.

## Layout

The repo root is the pack's root, the same as the zip Technic downloads: `mods/`, `config/`, `bin/` and
anything else the pack needs.

- `mods/korraforge-<version>.jar`: the Korra Forge mod, built from
  [ViTheAxolotl/Korra-Forge](https://github.com/ViTheAxolotl/Korra-Forge). Keep only one version in `mods/`.

## Big files

GitHub refuses files over 100 MB, so those are stored with Git LFS (see `.gitattributes`); right now that's
`mods/L_Enders_Cataclysm-*.jar`. If you add another mod over 100 MB, track it the same way
(`git lfs track "mods/<name>-*.jar"`) before committing it.
