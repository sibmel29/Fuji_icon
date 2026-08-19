# Fuji Icons

Custom road-trip icon pack made for the **Fuji Control** MacroDroid drawer.

## Included icons

van, start, pause, stop, POI, fuel, hike, fish, surf, camp, camera, map,
compass, website, maintenance, battery, solar, radio, water, settings,
upload, GitHub.

## Fastest way to get the APK

1. Create a new GitHub repository (for example `fuji-icons`).
2. Upload the contents of this folder to the repository root.
3. Open **Actions → Build Fuji Icons APK → Run workflow**.
4. When it finishes, download the `Fuji-Icons-APK` artifact.
5. Extract it and install `app-debug.apk` on Android.
6. In MacroDroid: **Select Icon → Icon packs**. `Fuji Icons` should appear.

Android may ask you to allow installation from your browser/files app.

## If MacroDroid does not show the pack

Close/reopen MacroDroid after installing the APK. The app advertises both the
ADW theme discovery intent and GO/Apex/Nova-compatible icon-pack intents.
The icon list is published as `drawable.xml` and `icon_pack`.

## Editing

All 512×512 PNGs are in:

`app/src/main/res/drawable-nodpi/`

Icon metadata is mirrored under both:

- `app/src/main/assets/`
- `app/src/main/res/xml/`

This is deliberate for compatibility with different icon-pack consumers.
