# DesignCraft, with my custom features

This is my own copy of [DesignCraft](https://github.com/storytold/designcraft). Every night it
checks for a new DesignCraft, adds my custom features on top, and builds a Mac app and a Windows
installer.

**Download the latest build:** [Releases](../../releases/latest)

- **Mac (Apple silicon):** open the `.dmg` and drag DesignCraft to Applications. The build isn't
  notarized by Apple, so the first time, right-click DesignCraft in Applications and choose
  **Open**. If macOS says the app is damaged, run this once in Terminal:
  `xattr -dr com.apple.quarantine /Applications/DesignCraft.app`
- **Windows:** run the `.msi`, or unzip the `-portable.zip`. If SmartScreen warns about it, click
  **More info › Run anyway**.

These builds don't offer the official DesignCraft updates, because those would remove the custom
features. Get new versions from the Releases page instead.

## Custom features

- **Drag pages into spreads.** In the Pages panel, drag a page just past a spread's edge, or onto
  the line between two of its pages. A line shows where it goes. Dropping it in the middle of a
  page still moves it as before.
- **Select several pages.** Shift-click a page to select a range, or Cmd-click (Ctrl-click on Windows) to add or
  remove one. Drag any selected page to move them all, or into a spread; Delete selected pages deletes them all. A
  plain click goes back to selecting one page.

## How it works

- `patches/` holds the custom features as patch files, applied in order to the latest DesignCraft.
- `.github/workflows/build.yml` runs every night at 2:17 AM Pacific and builds only when
  DesignCraft has changed. To build right away, go to **Actions › Build custom DesignCraft › Run
  workflow**.
- If DesignCraft changes in a way the features no longer fit, nothing is built, your last build
  keeps working, and an issue opens here. Update the patch in `patches/` and run the workflow
  again. The issue closes itself after the next successful build.
- GitHub pauses nightly runs in a repository with no commits for 60 days, and emails a warning
  first. Click **Enable workflow** on the Actions page to restart them.
