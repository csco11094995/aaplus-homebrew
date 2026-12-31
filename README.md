# Android Auto+ · Homebrew repository (self-use)

A private Homebrew (SPAppstore) repository for **Android Auto+ 3.6.2** on Volvo Sensus **IHU 3.2**.

The package itself is not rebuilt here: the index points at the official release asset
`AndroidAutoPlus_v3.6.2.vbf` by [don2ccc/SensusAndroidAutoPlus](https://github.com/don2ccc/SensusAndroidAutoPlus)
(a fork of [aaayd/SensusAndroidAutoPlus](https://github.com/aaayd/SensusAndroidAutoPlus), GPL-3.0).
Only the index and these notes live in this repository.

## Add the repository

In **Homebrew** → **Repositories** → **Add repository**, type:

```
csco11094995/aaplus-homebrew
```

Then open the list and install **Android Auto+** (3.6.2, versionCode 75). No USB stick is needed.

## Before you install

- Park the car, keep the ignition on while it installs.
- **Turn off auto-launch of the car's own Android Auto** (IHU 3.2 closes other apps when its own Android Auto comes to the screen).
- The package replaces an existing Android Auto+ installation: same PackageID `0x000000DA`.
- The install rides on part number `31667039`, the Gracenote one; a Gracenote update prompt after a restart is known and harmless — close it.

## Connecting

- **By cable:** plug the phone into the USB socket the car's own Android Auto uses, unlock it, open Android Auto+.
- **By Wi-Fi:** start the head unit server on the phone (Android Auto settings → Version ×10 → menu → *Start head unit server*), join the car to the phone's hotspot, then open Android Auto+.

## Notes

Official, not affiliated with Volvo or Google. "Android Auto" is a trademark of Google. The app runs with full access to the
head unit; install at your own risk.
