Unofficial LiveContainer + SideStore build with automatic sign-in retries, inspired by and ported from [BariStore](https://github.com/barismd/BariStore) (MIT).

**New in v1.0.2:** fixes "Anisette server returned HTTP status 404" when refreshing apps. The app now asks the anisette server you signed in with first, then looks for another that can stand in for it. If none can, it asks you to sign in again to switch to a working server.

**All fixes**

- **Correct password called wrong (-20970):** sign-in names the app it comes from, which Apple now requires. This was already in v1.0.0.
- **503:** uses a device string Apple accepts.
- **-29004:** sets up new identities with a placeholder serial number, which [Sidelight](https://github.com/second-light/sidelight) found Apple refuses far less often, and retries up to 40 times.
- **404 when refreshing:** see above.
- **Servers:** skips anisette servers that are down and tries the next one.
- **Account safety:** stops at once on a wrong password, rate limit or locked account.

**Before you install**

- Not made or supported by the SideStore, LiveContainer or BariStore teams. Please report problems here, not to them.
- Sign-in and refresh were tested on one iPhone. Sign-in can still fail if Apple refuses every identity.
- The new "Sign In Again?" message only appears when your server is down and no other can stand in, so it has had little testing.
- On-Device Anisette itself is not fixed. Sign-in uses servers first.
- The changes were written with AI help. Read them in `patches/`, or fork this repository and build the IPA yourself.
- Updating to an official release removes these changes.

**Install:** sign `LiveContainer+SideStore.ipa` with iLoader or BariStore. `SHA256SUMS.txt` has its checksum.

The source is this repository's patches on top of the SideStore and LiveContainer commits named in `.github/workflows/build.yml`.
