# NekoMods Native

A Windows x64 mod manager and texture editor for Zenless Zone Zero. Manage character outfits, edit textures in 2D and 3D, and build custom loading screens for ZZMI.

[Download the latest stable installer](https://github.com/Punktoro/NekoMods/releases/latest) · [All releases](https://github.com/Punktoro/NekoMods/releases)

## Install

1. Open the latest stable release and select **NekoMods-Native-…-x64.exe** under **Assets**. The updater uses the `.pack` and `.json` files automatically.
2. Run the installer. For background removal, reuse BEN3 from an existing installation or select the optional download. Other features work without the model.
3. Open **Settings → Locations**, select your XXMI Launcher and ZZMI Mods folders, and click **Save Paths**.

The game, XXMI Launcher, game assets, mods and personal libraries are not included. The base installer is not Authenticode-signed. Verify its SHA-256 against the release notes before running it.

## Upgrading from 1.x

Close NekoMods and back up your `Library` folder and its sibling `CharacterLibrary` if present. Install Native in a separate directory. If setup detects the previous version, you can copy the background removal model and monitor preview artwork.

Check **Settings → Locations → Library**. Select the folder containing `library.json` and click **Save Paths**. Native looks for `CharacterLibrary` alongside it. If the old application folder contains these libraries, copy both to a separate location before uninstalling. Point Native to the copied `Library` folder and check your data after restarting. Avoid opening the same library in both applications at once.

You can export legacy Recolor projects from Native. Keep the old editor if you need to edit their original layers.

## Updates

Choose **Stable** or **Beta** under **Settings → Updates**. Stable skips prereleases. Beta offers newer test builds as well as stable releases. You can disable automatic startup checks and use **Check for updates** at any time.

Click **Download update**, save your work, then choose **Restart & install**. The updater checks the Ed25519 signature on the release manifest, downloads only changed files and verifies their SHA-256 hashes. It rolls back file replacement failures and restores the previous version if the new app exits before startup succeeds.

Switching back to Stable changes which versions you receive next. To return immediately, close the app and run the stable installer in your existing Native folder.

## About

This repository hosts binary releases and update metadata. GitHub's automatic source archives contain the release documentation only. Texture Studio is built on a modified [TextureCraft](https://github.com/storytold/texturecraft). See `Licenses` and `worker/_internal/licenses` in your installation for third-party notices.

NekoMods is an independent community project.
