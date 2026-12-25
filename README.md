# Android Red Edition 4.4

A red modification of **Android-x86 4.4-r1** by **Owopi and Ultra**.

## What changed
- Red boot animation in true Android 4.4 style: real `android-logo-mask` / `android-logo-shine` artwork recolored red, light sweeping across the letters (horizontal 1280x720)
- Red default wallpaper
- Red launcher icons keeping each app's drawing (Trebuchet icon pack `RedIcons.apk`, 36 launcher apps / 40 components; icons inside Settings > Apps stay original)
- `build.prop`: model Android Red Edition, brand Red Edition, manufacturer Owopi and Ultra
- Red isolinux boot menu

## ISO
The ISO is 360,710,144 bytes, too large for a normal Git commit (100 MB limit), so it is split into 18 parts in Release v1:
`android-red-edition-4.4.iso.part00` … `part17` (20 MB each, last part 4 MB). Download all 18 parts, then join them into one ISO.

Join the parts:
- Linux/macOS: `cat android-red-edition-4.4.iso.part* > android-red-edition-4.4.iso`
- Windows: `copy /b android-red-edition-4.4.iso.part00+android-red-edition-4.4.iso.part01+...+android-red-edition-4.4.iso.part17 android-red-edition-4.4.iso (all 18 parts in order)`

SHA-256 of the joined ISO: `0fe62473d6f8f232318bccf9efa82de2dd821aa2e8f3d7457aaedd83855db151`

**QEMU boot has not been tested yet.** Do not claim it boots to home until tested.

## Licence
MIT applies only to Owopi and Ultra modifications (see LICENSE).
Android is a trademark of Google. Android-x86 and Apache-licensed Android components keep their own licences.
