# LiveContainer + SideStore with sign-in fixes

Patches that bring BariStore's sign-in retries to SideStore, and a GitHub Actions
workflow that builds `LiveContainer+SideStore.ipa` with them.

Unofficial: not made or supported by the SideStore, LiveContainer or BariStore teams.
The changes were written with AI help, and sign-in and refresh were tested on one iPhone.

## Download

Get the IPA from [Releases](https://github.com/itzzArshad/livecontainer-sidestore-fix/releases/latest)
and install it with iLoader or BariStore, or build it yourself as described below.

## What changes

- **503:** the default device string is `<Mac OS X;...>` instead of `<macOS;...>`, which Apple refuses. Old saved overrides are corrected too.
- **-29004:** a refused identity is replaced and sign-in tries again, up to 20 times on each of two servers. New identities are set up with a placeholder serial number.
- **-20970:** password requests name the app they come from.
- **Servers:** servers that are down or use Apple's Android library are skipped. The next one is tried by itself.
- **On-Device Anisette:** sign-in uses servers first, and on-device once if they all fail. When a server works, the setting is turned off.
- **Safety:** wrong password, rate limit and locked account stop at once. Cancel stops the retries.
- **404 when refreshing:** the server you signed in with is asked first, then others that can use the same identity. If none can, the app asks you to sign in again.
- **Refresh:** a working identity is kept until Apple accepts a new one, and is never swapped for a server's shared one.
- **Languages:** the built IPAs include only the English and Korean language packs.

## Build

Fork this repository, then open Actions > Build LiveContainer + SideStore.
The IPA is under Artifacts when the run ends.

## Licences

SideStore and LiveContainer keep their own licences. The retry rules are ported from
[BariStore](https://github.com/barismd/BariStore) (MIT, see `LICENSE-BariStore`).

SideStore does not accept AI-written contributions (see its `AGENTS.md`), so do not
open a pull request there with these patches.
