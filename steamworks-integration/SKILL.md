---
name: steamworks-integration
description: Integrating the Steamworks SDK into a desktop app - the partner-access gate that blocks non-game software before any code is written, why the SDK is a licensed binary rather than an ordinary dependency, the real C API shapes for init, achievements, avatars, remote storage, lobbies and P2P messaging (verified against the SDK headers, not assumed), and the platform binary layout. Load before writing any Steamworks integration plan or code, or when deciding whether an app can use Steam at all.
---

# Steamworks SDK integration

Distilled from planning CeraPad's Steam edition (`~/work/whiteboard-app`,
`.planning/steam-edition/`, `.planning/steam-p2p-networking/`, `.planning/steam-cloud-storage/`):
a Tauri 2 desktop whiteboard app evaluating Steamworks for identity, P2P collaboration and cloud
board storage. Every API shape below was read out of the actual SDK headers, not out of prior
model knowledge or a crate's own README - a Rust binding crate (`steamworks` on crates.io) wraps
this C API but is a separate, independently-versioned project; verify its method names against
its own source once it is an actual dependency, using the same header-reading discipline as here.

Two facts frame everything below:

- **The partner gate comes before the SDK gate, and it can end the project.** Valve currently
  restricts non-game software admission to a fixed list of categories. An app that does not fit
  one cannot get an App ID, and without an App ID nothing past a stubbed feature flag can be
  built or tested end to end.
- **The SDK is a licensed binary, not a registry package.** It cannot be `cargo build`ed or
  `npm install`ed into existence. Every plan touching it needs an explicit vendoring decision
  before its first line of Rust.

---

## 1. Non-game software needs Valve's sign-off before an App ID exists

**Measured 2026-09-15**, from Valve's own partner-site messaging (reported by a user contacting
Steamworks about a non-game desktop app): Valve is not currently accepting new non-game software
titles for Steam distribution, except for content-creation software in a fixed set of categories:

- Animation & Modeling
- Audio Production
- Design & Illustration
- Photo Editing
- Video Production
- Educational & Tutorials
- Business & Office

Applying means writing to Valve directly and describing the software: whether it is already
released, what it does, who its customers are, and screenshots or video of it in action. Valve
decides case by case whether it is a fit.

**Consequences for planning, not just for the pitch:**
- Do this check, and start the outreach, **before** scoping any Chapter 1-style "stand up the
  feature flag" work. A plan that assumes an App ID exists is planning against a fact not yet in
  evidence.
- The category the app is pitched under is itself a design decision worth recording once it is
  known, since it can affect which categories of feature (multiplayer, user-generated content)
  Valve expects and reviews for.
- This is a moving target the way App Store and Play Store policy are (see the sibling
  `apple-store-release` skill's "Apple's rules move and this file does not" framing) - date-stamp
  this section's claim and re-verify before relying on it for a business decision.

---

## 2. The SDK is a licensed binary blob, checked in from a partner download

There is no `steamworks-sdk` crate or npm package that fetches Valve's binaries; the `steamworks`
Rust crate on crates.io is a *binding*, and still expects the real SDK's `redistributable_bin/`
libraries to be present and linked at build time. The SDK itself comes only from
`https://partner.steamgames.com/doc/sdk`, behind the partner account gate in Section 1.

**Measured against SDK v1.65 (23 July 2026)**, downloaded as a `.zip` from the partner site:

```
sdk/
  public/steam/            <- C++ headers, MIT-ish "use only with Steamworks" license
  redistributable_bin/
    osx/            libsteam_api.dylib      - universal: x86_64 + arm64 (one file, both slices)
    win64/          steam_api64.dll + .lib  - 64-bit only, no win32 in this SDK layout
    linux64/        libsteam_api.so
    linux32/        libsteam_api.so
    linuxarm64/     libsteam_api.so
    androidarm64/   libsteam_api.so
  steamworksexample/       <- reference C++ sample app, builds against the above
  tools/                   <- ContentBuilder (steamcmd-based upload), codesigning, goldmaster
```

Facts worth pinning, because they answer questions a plan will otherwise leave open or guess at:

- **macOS gets a genuine universal binary** (confirmed via `file`: two Mach-O slices, x86_64 and
  arm64, in the one `.dylib`) dated the same release day as every other platform's binary in this
  SDK version. The v1.65 changelog's platform-specific changes (Steam Machine, Steam Frame, Steam
  Deck, androidarm64/linuxarm64 page-size tweaks) are all additive; nothing in it signals macOS
  deprecation. Treat "does macOS still get first-class binaries" as answered as of this SDK
  version - re-check the changelog on any future SDK bump rather than assuming it still holds.
- **Windows ships x64 only in this SDK.** If the host app is also x64-only on Windows (as many
  Tauri/Electron-era apps are, having dropped 32-bit for other reasons), there is no
  architecture-matching risk to plan around; if the host app still ships 32-bit Windows, that SKU
  cannot use this SDK version's Windows binary as-is.
- **The crate/SDK version pin is one fact, and it wants exactly one home.** The binding version
  (whatever wraps this C API) and this `redistributable_bin/` version must move together, or a
  `cargo update` can silently desync the binding from the linked binary. Record the SDK version,
  the App ID and partner-account ownership in one durable doc your project already uses for
  identity values that outlive a single change - not in a `Cargo.toml` comment and a setup doc
  both, which is the exact "two places recorded it and only one was re-read" failure other
  platform skills in this collection warn about.
- **Vendoring is a decision this skill does not make for you.** Checking the binaries into git
  (simple, but this is the first binary blob of its kind many projects carry) vs. a fetch script
  keyed to the pinned version (keeps git small, needs a licensed download source scripted around)
  is a real tradeoff to record explicitly, the way any other project convention gets recorded.

---

## 3. `SteamAPI_Init` does not take an App ID - `steam_appid.txt` or the Steam launch does

**Verified against `public/steam/steam_api.h`, SDK v1.65.** This is the fact most likely to be
gotten wrong from memory or from a generic-sounding wrapper API name:

```cpp
inline ESteamAPIInitResult SteamAPI_InitEx( SteamErrMsg *pOutErrMsg );  // preferred, detailed error
inline bool SteamAPI_Init();                                            // legacy, generic error only
S_API void S_CALLTYPE SteamAPI_Shutdown();
```

Neither takes an App ID parameter. The App ID comes from one of two places: a `steam_appid.txt`
file next to the binary (development convenience) or the environment Steam itself sets up when
it launches the process. The one call that *does* take an App ID is a different, optional guard:

```cpp
// Returns true if the current process should terminate (Steam is relaunching it).
// Returns false if launched through Steam already, or a steam_appid.txt is present (dev).
S_API bool S_CALLTYPE SteamAPI_RestartAppIfNecessary( uint32 unOwnAppID );
```

Call this once at the very top of `main`, before `SteamAPI_Init`, and exit immediately if it
returns true - it is not part of init and does not replace it.

**If a Rust or other binding exposes something like `Client::init_app(app_id)`,** that is the
binding adding App-ID plumbing on top of this API (most likely writing/checking
`steam_appid.txt` itself), not a reflection of a C-level `Init(app_id)` call. Verify the specific
binding's behavior before assuming either shape; do not write a literal call against a guessed
signature into a plan or into code.

No thread-affinity requirement for `SteamAPI_RunCallbacks` is stated in `steam_api.h` itself
(only that it also frees per-thread scratch memory, `SteamAPI_ReleaseCurrentThreadMemory`). If a
plan needs to know whether callbacks must run on the thread that called `Init`, that answer lives
in the full partner documentation (`partner.steamgames.com/doc/home`) or in the chosen binding's
own docs, not in this header - do not infer it either way without checking one of those.

---

## 4. Avatars are a two-step handle-then-pixel-buffer fetch, and it is genuinely raw RGBA

**Verified against `isteamfriends.h` and `isteamutils.h`, SDK v1.65.** A friend's avatar is not a
single call returning bytes:

```cpp
// isteamfriends.h - returns an *image handle*, or 0 if none set
virtual int GetSmallFriendAvatar( CSteamID steamIDFriend ) = 0;   // 32x32
virtual int GetMediumFriendAvatar( CSteamID steamIDFriend ) = 0;  // 64x64
virtual int GetLargeFriendAvatar( CSteamID steamIDFriend ) = 0;   // 184x184 (loads async - watch
                                                                   //  for AvatarImageLoaded_t)

// isteamutils.h - resolves the handle to actual pixels
virtual bool GetImageSize( int iImage, uint32 *pnWidth, uint32 *pnHeight ) = 0;
virtual bool GetImageRGBA( int iImage, uint8 *pubDest, int nDestBufferSize ) = 0;
```

`GetImageRGBA` is exactly what it says: raw RGBA pixels, not an encoded image file. **A caller
that base64-encodes this buffer and hands it to a `<img src="data:...">` on a web-based UI (Tauri,
Electron, a browser view) gets nothing rendered** - a data URL needs an encoded format (PNG, JPEG,
...), not a raw pixel dump. Encode to PNG (or another real format) before crossing into a web
view, or hand the raw buffer plus its dimensions to a `<canvas>` and paint it via `ImageData`
directly, skipping the encode step but moving the work to the frontend. Either is fine; silently
skipping this step is the bug.

`GetLargeFriendAvatar` can return 0 while the image is still loading remotely, with an
`AvatarImageLoaded_t` callback firing once it resolves - a caller depending on the large size
needs the callback path, not just a synchronous check, unlike the small/medium sizes which come
from an already-cached handle.

---

## 5. Achievements: define in the partner site first, or `SetAchievement` fails silently

**Verified against `isteamuserstats.h`, SDK v1.65:**

```cpp
virtual bool GetAchievement( const char *pchName, bool *pbAchieved ) = 0;
virtual bool SetAchievement( const char *pchName ) = 0;   // marks it, does not push to Steam yet
virtual bool StoreStats() = 0;                             // the actual upload/commit
```

`pchName` is a string that means nothing until it has been created as an achievement in the
Steamworks partner site for this App ID. Setting an unrecognized name does not throw or panic -
it is the class of bug that ships, passes local testing, and simply never awards anything. Pin
each achievement's API name in exactly one place (a constant both the code and whoever configures
the partner site read from), the same identity-value discipline as Section 2's SDK version.

**`RequestCurrentStats()` is explicitly deprecated in this SDK version** - its declaration in
`isteamuserstats.h` is commented out with the note that stats and achievements are now
synchronized by the Steam client automatically before the game process begins. Do not call it or
plan around needing it; `GetAchievement`/`SetAchievement` work directly once `Init` has
succeeded.

Testing achievements locally requires resetting stats from the Steamworks partner dashboard
between runs - there is no local-only reset, so budget a manual verification step for this
specifically rather than assuming a unit test alone proves the achievement fires correctly end
to end against the real service.

---

## 6. Remote Storage is a flat filename namespace - two different files with the same name collide

**Verified against `isteamremotestorage.h`, SDK v1.65:**

```cpp
virtual bool FileWrite( const char *pchFile, const void *pvData, int32 cubData ) = 0;
virtual int32 FileRead( const char *pchFile, void *pvData, int32 cubDataToRead ) = 0;
virtual bool FileDelete( const char *pchFile ) = 0;
virtual bool FileExists( const char *pchFile ) = 0;
virtual int32 GetFileCount() = 0;
virtual const char *GetFileNameAndSize( int iFile, int32 *pnFileSizeInBytes ) = 0;
virtual bool GetQuota( uint64 *pnTotalBytes, uint64 *puAvailableBytes ) = 0;
```

Every file is addressed by a bare `pchFile` string - **there is no subdirectory structure and no
per-caller namespacing**, confirmed directly from the signatures rather than assumed. Two
different local files that happen to share a filename (a real risk for any app that lets a user
name their own documents, since local uniqueness usually comes from the containing directory, not
the filename alone) collide in the cloud unless the calling app maps local identity to cloud key
itself - by content hash, by an app-assigned id, or by a name the user picks explicitly at upload
time. Do not assume the API disambiguates this; it does not.

`GetQuota` gives both total and available bytes - surface both, and surface the failure of an
over-quota or over-size write as a real, distinguishable error rather than a generic failure, so
the calling app can tell "cloud is full" from "something else broke."

Async variants (`FileWriteAsync`/`FileReadAsync` plus a streaming write API) exist alongside the
synchronous ones above; prefer the synchronous ones for anything already running off the UI
thread (e.g., inside a native host's own command dispatch) unless there's a specific reason to
want the async completion callback.

---

## 7. Lobbies: invites and joins are Steam Overlay events, not calls your UI drives directly

**Verified against `isteammatchmaking.h` and `isteamfriends.h`, SDK v1.65:**

```cpp
// isteammatchmaking.h
virtual SteamAPICall_t CreateLobby( ELobbyType eLobbyType, int cMaxMembers ) = 0;  // -> LobbyCreated_t
virtual SteamAPICall_t JoinLobby( CSteamID steamIDLobby ) = 0;                     // -> LobbyEnter_t
virtual bool InviteUserToLobby( CSteamID steamIDLobby, CSteamID steamIDInvitee ) = 0;

// isteamfriends.h - opens Steam's own overlay UI for the invite flow
virtual void ActivateGameOverlayInviteDialog( CSteamID steamIDLobby ) = 0;
```

The invite surface a user actually interacts with is `ActivateGameOverlayInviteDialog` - Valve's
own friends-list overlay, not anything the host app renders. `InviteUserToLobby` is the
programmatic form for inviting a specific already-known `CSteamID` without going through that UI.

**Joining is the other half of the same pattern, and it is genuinely a callback, not a button the
host app needs to provide:**

```cpp
// isteamfriends.h
struct GameLobbyJoinRequested_t { CSteamID m_steamIDLobby; CSteamID m_steamIDFriendCorrespondent; };
```

Fired when the invited user accepts through Steam's own UI (or clicks "Join Game" on a friend),
whether or not the app is already running. **A design that adds an in-app "Join" menu command or
dialog, symmetric with "Host", is adding UI for something Steam's overlay already drives** -
unless there is a genuine secondary use case (a manually-entered lobby id, an in-app lobby
browser) that the overlay does not cover, in which case that is new surface the app is choosing
to build, not a requirement Steamworks imposes. Name which one a plan intends; do not default to
symmetry with a host-driven, non-Steam multiplayer stack's UI shape.

---

## 8. Networking Messages: a session-accept handshake exists and is easy to miss

**Verified against `isteamnetworkingmessages.h`, SDK v1.65:**

```cpp
virtual EResult SendMessageToUser( const SteamNetworkingIdentity &identityRemote,
                                    const void *pubData, uint32 cubData,
                                    int nSendFlags, int nRemoteChannel ) = 0;
virtual int ReceiveMessagesOnChannel( int nLocalChannel,
                                       SteamNetworkingMessage_t **ppOutMessages, int nMaxMessages ) = 0;
virtual bool AcceptSessionWithUser( const SteamNetworkingIdentity &identityRemote ) = 0;

struct SteamNetworkingMessagesSessionRequest_t { SteamNetworkingIdentity m_identityRemote; };
```

A peer that receives a `SteamNetworkingMessagesSessionRequest_t` callback and does nothing simply
never gets that sender's messages - `AcceptSessionWithUser` (or calling `SendMessageToUser` back
to them, which implicitly accepts) is required first. This is a connection-establishment step a
plan can miss entirely if it treats "send a message to a peer" as a single fire-and-forget call;
budget for handling this callback explicitly, symmetric to how the lobby-join callback in
Section 7 needs its own handler.

---

## 9. What this skill does not yet cover

Sections above are grounded in what SDK v1.65's headers actually declare, not in the full partner
documentation (`partner.steamgames.com/doc/home`), which covers behavior the headers' comments do
not (exact threading rules, callback dispatch guarantees, Steam Cloud's AutoCloud folder-watching
feature, achievement icon/description requirements in the partner site, ContentBuilder/`steamcmd`
upload mechanics). Add sections here as each is actually measured against that documentation or
against a real build - do not backfill this file from assumption, per this collection's own rule
(`CLAUDE.md`, "Writing style for skills") of keeping every claim traceable to something checked.
