# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Breaking changes are always listed first in each release section.

## [0.14.5] - 2026-12-28

### Breaking changes

- None.

### Changed

- Updated the example to Expo 58.1.5 and Expo Router 58.1.2. The example keeps React Native 0.88.2 and React 19.3.0.
- Updated Expo Linking to 58.0.18 so web links preserve query values with spaces and special characters.

## [0.14.4] - 2026-12-21

### Breaking changes

- None.

### Compatibility

- Tested with Expo SDK 58 at patch level 58.1.4 (React Native 0.88.2, React 19.3.0).
- Peer dependency ranges are unchanged.

### Changed

- The installed library code is unchanged from 0.14.3. The native sources, generated Nitro bindings, compiled JavaScript, type declarations and Expo config plugin are the same. In the npm package, only `README.md`, `CHANGELOG.md` and the version and development dependencies in `package.json` differ.
- The development and example dependency baseline moves to `expo` 58.1.4, `expo-router` 58.1.1, React Native 0.88.2, `react-native-screens` 4.31.0, `react-native-worklets` 0.13.3 and `react-native-builder-bob` 0.44.2. `react-native-nitro-modules` and `nitrogen` stay at 0.37.2.

## [0.14.3] - 2026-11-18

### Breaking changes

- None.

### Fixed

- Web: `silentRestore()` after a login no longer drops the in-memory `accessToken`, `idToken`, `refreshToken` and `serverAuthCode` when `nitroAuthPersistTokensOnWeb` is unset. A live session for the same account keeps its own credentials, expiry and scopes as one whole session; storage never fills in single fields, so another tab's expiry or scopes cannot be paired with this tab's tokens. A fresh page load behaves as before. With `nitroAuthPersistTokensOnWeb` on, a stored session that carries an `accessToken` (for example one refreshed in another tab) replaces the in-memory session as a whole, and so does a stored user from another provider or with a different `userId` or `email`.
- Web: when browser storage rejects a write, the newer in-memory fallback value is now read before the older stored value.
- Web: a duplicate `login()` rejected with `operation_in_progress` no longer emits a `login_failed` event without a matching `login_started`.

### Compatibility

- Tested with Expo SDK 58 at patch level 58.0.26 (React Native 0.88.1, React 19.3.0).
- Peer dependency ranges are unchanged.

### Documentation

- Web: document that a Google `refreshToken()` (and `getAccessToken()` near expiry) is interactive, opens a popup, needs a user gesture and otherwise rejects `popup_blocked`; a Microsoft refresh is network-only; `silentRestore()` never opens UI and returns `interaction_required` for an expiring Google token. Runtime behavior is unchanged.

## [0.14.2] - 2026-11-10

### Breaking changes

- None.

### Compatibility

- Tested with Expo SDK 58 (React Native 0.88.1, React 19.3.0).
- Peer dependency ranges are unchanged.

### Changed

- The development and example dependency baseline moves to the latest patch releases within the current majors: Expo SDK 58 packages (`expo` 58.0.23, `expo-router` 58.0.30), React Native 0.88.1, `react-native-nitro-modules` and `nitrogen` 0.37.2, `react-native-safe-area-context` 5.11.1 and `react-native-screens` 4.30.1.
- The generated Nitro bindings are regenerated with Nitrogen 0.37.2. The generated iOS Swift drops the unused recycling check for the non-view auth adapter and uses the new C++ part check.

## [0.14.1] - 2026-10-15

### Breaking changes

- None.

### Compatibility

- Tested with Expo SDK 58 (React Native 0.88.0, React 19.3.0).

### Fixed

- Web: `silentRestore()` no longer deletes the in-memory Microsoft refresh token in the default configuration. `refreshToken()` and the `getAccessToken()` auto-refresh used to fail with `refresh_failed` after any silent restore.
- Web: a browser-storage write or delete that fails after the provider signed the user in falls back to memory. The login used to reject with `unknown` and leave the user signed out.
- Web: sign-in in an insecure context (for example plain `http://` on a LAN address) rejects with `configuration_error` instead of a raw `TypeError` or `unknown`.
- Web: `requestScopes` and the Google refresh pass the signed-in account as `login_hint` and reject with `invalid_state` if the provider returns a different account. The session could switch users before.
- Web: a token endpoint HTTP error without an `error` field is reported as `network_error` (`refresh_failed` during refresh) instead of a success with empty tokens.
- Web: OAuth `error` values such as `constructor` or `__proto__` map to `unknown` instead of an object-prototype value.
- Web: `AuthService.grantedScopes` returns a copy, so changing it no longer changes the scopes of the next default login.
- Microsoft refresh, silent restore and scope upgrades use the tenant of the original login on web, Android and iOS. They used the configured tenant, which could fail and drop the refresh token for a single-tenant or B2C login with a per-login tenant.
- iOS: Apple sign-in clears the Google and Microsoft session, so `silentRestore()` no longer replaces an Apple session with an older provider's user.
- Native `refresh_failed` events carry the provider, as web and `tokens_refreshed` events do.
- `user.scopes` is `undefined` after revoking every scope, as it is after a login without scopes. It was `[]`.
- Android: a Microsoft login with an empty `access_token` gives `accessToken` `undefined`, as refresh already did.
- The Expo config plugin removes the Sign in with Apple entitlement when `ios.appleSignIn` is set to `false`, and warns when `ios.googleClientId` does not produce a URL scheme.

### Changed

- The Microsoft `SocialButton` supports `appearance` (`light` gives the Microsoft light palette) and `shape` (`pill` gives a rounded button). `variant` keeps working.
- iOS hashes the sign-in nonce with CommonCrypto instead of a bundled SHA-256 implementation.

## [0.14.0] - 2026-10-13

### Breaking changes

- The Expo config plugin now rejects unknown or mistyped options at `expo prebuild`
  instead of ignoring them. Migration: remove or correct the option named in the
  error (`ios` and `android` accept only the keys in the README table, and provider
  values must be strings; `ios.appleSignIn` and `googleButtonFont` must be booleans).
  `null` and `undefined` are accepted for any option.
- Several failures now carry a specific `AuthError.code` where they used to report
  `unknown` or `network_error`. Migration: switch on the new codes, and stop treating
  the old fallback as the only signal.
  - Web `getCredential()` and `login()` report `configuration_error` for a missing
    client id, `popup_blocked`, `cancelled` and `timeout` instead of `unknown`.
  - Web Apple SDK script load failure reports `network_error` instead of `unknown`.
  - Web `refreshToken()` for an Apple session reports `unsupported_provider`; a
    missing Microsoft client id reports `configuration_error`; every concurrent
    caller gets the same code.
  - Android legacy Google silent refresh reports the Google status code
    (`not_signed_in` for a revoked grant, `network_error`, `configuration_error`,
    `timeout`, `cancelled`) instead of always `network_error`. Apps that retry on
    `network_error` must now send `not_signed_in` users through `login("google")`.
  - iOS Sign in with Apple error `1000` (`ASAuthorizationError.unknown`, returned
    when the app lacks the `com.apple.developer.applesignin` entitlement) reports
    `configuration_error` with a message naming the entitlement and the
    `ios.appleSignIn` plugin option instead of `unknown`.
  - Android Credential Manager Google sessions no longer reject `refreshToken()`
    with `not_signed_in`; refresh returns a fresh ID token or rejects `refresh_failed`.
- Web: a default `login("microsoft")` now requests `offline_access`, so it receives
  a refresh token (and consent screens may mention offline access). A Microsoft login
  that returns no refresh token now drops the previous one; a scope request keeps it.

### Added

- `AuthService.createNonce()` returns the raw and SHA-256 hex nonce pair on iOS,
  Android and web, with the `createNonce` operation on typed errors and lifecycle events.

### Changed

- Android: Credential Manager Google sessions (the default `login("google")`) refresh
  with a non-interactive request (authorized accounts, auto-select, immediately
  available credentials only) and need a foreground Activity. Anything that would need
  UI rejects with `refresh_failed` and keeps the session. `silentRestore()` in the
  same process returns the in-memory session.
- Android Google status codes map through one table for login, `requestScopes()` and
  the legacy silent refresh: 12501 and 16 to `cancelled`, 15 to `timeout`, 4 to
  `not_signed_in`, 7 to `network_error`, 8 and 10 to `configuration_error`.
- iOS: signing in with Google or Microsoft after the other in the same process clears
  the other provider's session, so `refreshToken()`, `requestScopes()` and
  `silentRestore()` act on the provider that is signed in (Android already behaved
  this way). Apple sign-in does not clear Google or Microsoft state.
- iOS: a Microsoft login that returns no refresh token drops the previous one; a scope
  request keeps it. Google is signed out on the main queue after the Microsoft commit.

### Fixed

- iOS: `requestScopes()` for a Google user whose scopes are already granted resolves
  with the current user (as on Android) instead of rejecting `unknown`.
- iOS: an expired Google refresh token (`GIDSignInErrorCode.refreshTokenExpired`)
  reports `interaction_required`.
- Dependencies: `GoogleSignIn` requires `~> 9.2` (CocoaPods trunk has no `10.x`
  yet), Android `play-services-auth` is `21.6.0` (`22.0.0` removes the legacy Google
  Sign-In API this package uses for scope requests). `googleid` stays `1.2.0`:
  `1.2.1` carries Kotlin 2.4 metadata, which the Kotlin 2.1 compiler in React Native
  0.86 cannot read.
- Web: Apple login no longer produces a name such as "undefined Doe" when Apple
  returns only one name part.
- Web: logout clears the in-memory Microsoft refresh token in the default
  (non-persisted) mode.
- Web: the Microsoft authorization-code exchange maps network failures to `network_error`.
- iOS: `silentRestore()` for a Google user returns `firstName` and `lastName` like login.
- Expo config plugin: removing or changing an iOS provider option on a later
  `expo prebuild` now removes only the `Info.plist` keys and URL schemes the plugin
  wrote (tracked in a `NitroAuthManaged` entry). Keys and schemes owned by the app,
  `expo.scheme`, Firebase, `expo-auth-session` or another plugin are never removed.

## [0.13.2] - 2026-10-03

### Breaking changes

None.

### Fixed

- Web: a refresh from an earlier session cannot overwrite a new login.
  Refresh rejects with `operation_in_progress` while an interactive session
  operation is pending, and logout still cancels a login started in the same turn.
- Web: a refresh cancelled by login, `requestScopes`, or logout rejects without
  emitting a `refresh_failed` auth event, matching iOS and Android.
- iOS and web: Apple sign-in respects an explicit empty `scopes` list instead
  of requesting name and email. Omitted scopes retain the existing defaults.
- Clarify that web provider sign-in uses Expo configuration through
  `expo-constants`; the package has no separate plain-browser configuration API.

## [0.13.1] - 2026-10-01

### Breaking changes

None.

### Fixed

- Android: a Google ID token whose `exp` claim is too large to represent in milliseconds no longer produces a wrapped, incorrect `expirationTime`. The expiry is reported as absent.
- Android: a Microsoft token response with an out-of-range `expires_in` no longer produces a wrapped, incorrect `expirationTime`. The expiry is reported as absent, as it already was for zero or negative values.
- iOS and Android: JWT payload decoding no longer relies on signed-integer shift behavior, and the native decoder rejects payloads larger than `INT_MAX` bytes instead of returning a truncated length. Real tokens decode as before.
- iOS: an ID token whose payload is not valid UTF-8, or contains a NUL byte, yields no claims, as on Android. A Microsoft or nonce-bound sign-in with such a token fails with `invalid_nonce` instead of using altered claim text.
- iOS: Microsoft sign-in falls back to the `email` claim when `preferred_username` is present but empty, as on Android.
- iOS: a Microsoft sign-in is reported as `cancelled` only when the web authentication session reports a user cancel. An unrelated error with the same numeric code is reported as `network_error` or `unknown`.
- iOS: when Microsoft returns an `error` without an `error_description`, the error detail is the provider error code, as on Android.
- Android: `null`, array, and object ID-token claims are ignored instead of being turned into text, so a `null` email or name is no longer reported as the string `"null"`.
- The error contract documents that a native error detail is cut at a NUL byte, and how iOS and Android differ when a provider gives no usable token expiry.
- The README explains that compileSdk `35` and Android Gradle Plugin `8.6` are minimums set by AndroidX Credentials `1.6.0`, and that the library's compileSdk `36`, targetSdk `36`, and minSdk `24` defaults apply only when the app sets none.

## [0.13.0] - 2026-09-30

### Breaking changes

- `react-native-svg` is now an optional peer dependency (`>=15.8.0`) instead of a pinned `15.15.5` dependency, and SVG button artwork moved to a new subpath. `react-native-nitro-auth/official-buttons` renders PNG artwork only and accepts only `renderMode="image"`; it no longer loads `react-native-svg` or the inlined SVG artwork.

  Migration: if you render `renderMode="svg"`, install `react-native-svg` (`bunx expo install react-native-svg`) and import `OfficialSocialButton` from `react-native-nitro-auth/official-buttons/svg`. That export defaults to `renderMode="svg"` and also accepts `"image"`. Image-mode buttons need no change.

- `expo-build-properties` is no longer a dependency. The config plugin now writes the Google Sign-In modular-header pods into `apple.extraPods` through `withPodfileProperties` and leaves every other Podfile property unchanged.

  Migration: if your `app.config` lists `expo-build-properties` in `plugins`, add it to your own dependencies with `bunx expo install expo-build-properties`. If you also set `ios.extraPods` there, list `react-native-nitro-auth` before `expo-build-properties` in `plugins`, or add `AppCheckCore`, `GoogleUtilities`, and `RecaptchaInterop` with `modular_headers: true` to that list.

- The `react-native` peer range is now `>=0.77.0`, the minimum that `react-native-nitro-modules` `0.37` builds on (its Android module does not compile against React Native `0.76`). `expo >=53.0.0` is an optional peer used only by the config plugin.

  Migration: upgrade React Native `0.75`/`0.76` apps to `0.77` or later (Expo SDK `53` or later) before installing this release.

- On iOS and Android, `refreshToken()` and a near-expiry `getAccessToken()` reject with `operation_in_progress` while a `login()`, `requestScopes()`, `silentRestore()`, or `revokeAccess()` is pending. Before this release, the refresh cancelled that operation.

  Migration: if you call `refreshToken()` or `getAccessToken()` during sign-in, account switching, scope consent, startup restore, or access revocation, catch `operation_in_progress` and retry after the pending operation settles.

- The Android library manifest no longer gives `MicrosoftAuthActivity` a scheme-only `msauth` intent filter, so apps no longer claim every `msauth://` URL on the device.

  Migration: Expo apps need no change; the plugin registers `msauth://${applicationId}/<microsoftClientId>` with the manifest placeholder, so `applicationIdSuffix` and product flavors get a matching host. Bare Android apps that use Microsoft login must add that intent filter to `com.auth.MicrosoftAuthActivity` in their manifest, as shown in the README's "Microsoft redirect URIs" section.

- On web, provider errors now map through the shared OAuth table used by iOS and Android. `invalid_grant` or `invalid_token` during login maps to `token_error` (it was `refresh_failed`), and provider messages that only contain an error code as a substring map to `unknown`.

  Migration: callers that branch on `refresh_failed` after a web login failure should branch on `token_error`.

### Added

- `react-native-nitro-auth/official-buttons/svg` subpath with the SVG `OfficialSocialButton`.
- README sections for Microsoft redirect URIs (Android `msauth://<applicationId>/<microsoftClientId>`, iOS `msauth.<bundleIdentifier>://auth`) and React Native / Expo compatibility.

### Changed

- The iOS podspec uses React Native's `min_ios_version_supported` instead of iOS `16.4`, so default React Native `0.77`–`0.86` and Expo SDK `53`–`55` apps (iOS `15.1`) can install the pod. Its git source uses the `v`-prefixed release tag.
- Android dependencies no longer require compileSdk `36` and Android Gradle Plugin `8.9.1`: `androidx.activity:activity-ktx` is `1.10.1` and `androidx.browser:browser` is `1.8.0`. `androidx.credentials` `1.6.0` and `googleid` `1.2.0` are unchanged. The Android requirements are compileSdk `35`, Android Gradle Plugin `8.6`, and Kotlin `2.0` or later. The package no longer pins `kotlin-stdlib`; the host Kotlin version applies.
- Android Credential Manager Google sessions report the ID token's `hd` claim as `hostedDomain`, falling back to the requested value.
- The config plugin loads `expo/config-plugins` instead of `@expo/config-plugins`.

### Fixed

- A native token refresh no longer cancels an in-flight login, scope request, or session restore.
- iOS `forceAccountPicker` and `useSheet` sign out of the local Google session instead of revoking the app's Google grant.
- iOS returns `undefined` instead of `""` for absent user fields and tokens, matching Android. An iOS refresh no longer overwrites stored tokens with empty strings.
- iOS clears the in-memory Microsoft refresh token after a 4xx refresh response, like Android, so later `silentRestore()` calls resolve without a session instead of failing with `refresh_failed`. On both platforms, `408` and `429` responses keep the refresh token.
- The iOS Microsoft callback checks `state` before it reads provider errors.
- `loginAndGetUser()` returns the same `scopes` value as `currentUser` when no scopes were granted.
- Web: a login cancelled by `logout()` no longer clears the guard of a login started in the same tick, and `logout()` and `dispose()` close the provider popup and stop its timers.
- Web: Apple JS SDK rejections such as `{ error: "popup_closed_by_user" }` and `{ error: "user_cancelled_authorize" }` map to `cancelled` instead of `unknown`.
- `useAuth().loading` stays `true` until every hook operation settles; a rejected duplicate call no longer clears it while the first call runs.
- The web entry binds `useAuth` to the web service, so bundlers that ignore `.web` file resolution no longer load the Nitro service on web.
- The config plugin rewrites the Microsoft Android activity filter on every prebuild, removes it and the Microsoft and Google string resources when their options are removed, no longer calls the missing `AndroidConfig.Package.getPackageName`, and does not write an `msauth.undefined` URL scheme when `ios.bundleIdentifier` is missing.
- The Android Apple `nonce` format (64-character lowercase SHA-256 hex) is documented in the README and the `AppleAndroidLoginOptions` type.
- The shipped Google Sans OFL notice names the font's own copyright holder.
- SECURITY.md directs reports to GitHub private vulnerability reporting instead of public issues.
- Documentation no longer describes a custom web storage adapter. It was never reachable from the public API; `nitroAuthPersistTokensOnWeb` defaults to `false`.

## [0.12.0] - 2026-09-30

### Breaking changes

- The official Google and Apple button artwork moved out of the root entry. Importing `SocialButton` or `SocialProviderIcon` from `react-native-nitro-auth` no longer bundles the 187 KB artwork module, the 32 official button PNGs, or `react-native-svg` JavaScript. The root `SocialButton` supports only `renderMode="custom"`, and `SocialButtonRenderMode` is now `"custom"`. TypeScript rejects `renderMode="image"` and `renderMode="svg"` on it; untyped callers get custom content and a development warning.

  Migration: import `OfficialSocialButton` from `react-native-nitro-auth/official-buttons` for official artwork, keep `renderMode="image"` or `renderMode="svg"`, and remove `customComponents`, `textStyle`, and `borderRadius` from those buttons. Use `OfficialSocialButtonRenderMode` for the `"image" | "svg"` type. Custom-mode buttons, `SocialProviderIcon`, `GoogleSocialButtonContent`, and `AppleSocialButtonContent` need no change.

### Added

- `react-native-nitro-auth/official-buttons` subpath with `OfficialSocialButton`, which renders the official Google and Apple artwork with the same login, loading, accessibility, and error behavior as before. Its `renderMode` defaults to `image`.

## [0.11.3] - 2026-09-27

### Breaking changes

- None.

### Fixed

- Web cache restoration removes stored credential and profile fields when their persistence policies are disabled. Failed storage cleanup leaves the in-memory session sanitized and emits credential-safe diagnostics.
- Restricted browser storage getters now fall back to memory instead of crashing initialization.
- Apple web SDK loading now times out after 15 seconds and can retry failed loads without reusing failed package-owned scripts. Concurrent requests share loading, and cancellation prevents a late load from starting sign-in.

## [0.11.2] - 2026-09-24

### Breaking changes

- None.

### Fixed

- Android decodes Microsoft ID token claims from UTF-8 bytes without passing
  decoded payloads through JNI strings. Unicode claims remain intact, and
  malformed UTF-8 claims are rejected.

## [0.11.1] - 2026-09-18

### Breaking changes

- None.

### Added

- Hidden example credentials lab at `auth://e2e-credentials` for nonce,
  capability, and snapshot coverage without live OAuth.

### Changed

- The example Expo pin follows SDK 57.0.24 (`expo-doctor` / `expo install --check`).
  React Native stays `0.86.3`.
- The example iOS host uses a `SceneDelegate` so the app can present a window on
  iOS 27 physical devices.
- The example leaves `ios.appleSignIn` off unless `NITRO_AUTH_APPLE_SIGN_IN=1`,
  so a free personal team can install on a physical iPhone. Live Apple Sign-In
  still needs a paid Apple Developer team.
- Native nonce hashing and JWT payload splits share `cpp/AuthCrypto.cpp`
  (SHA-256 hex + base64url). Signatures are still not verified. See
  [docs/native-libraries.md](docs/native-libraries.md).

## [0.11.0] - 2026-09-15

### Breaking changes

- Credential-only calls no longer publish temporary login/session/logout events.
  Use `onAuthEvent` operation events and the returned credential promise instead.
- Native binaries must be rebuilt because the generated Nitro contract changed.

### Added

- Add atomic session snapshots and a shared snapshot subscription for `useAuth()`.
- Add correlated async operation events with IDs, elapsed milliseconds, and typed
  failure codes. Listener exceptions and queued unsubscribe delivery are isolated.
- Return login users and local scope revocation results from the native mutation.
- Replace manual native result bridges with a generated Swift/Kotlin Nitro adapter.

- Apple Sign-In on Android through an HTTPS broker, using the same `login()`
  and `getCredential()` calls as iOS. The Expo plugin configures the callback;
  nonce, proof, browser lifecycle, and credential exchange stay in the package.
- Export `AppleAndroidLoginOptions` and `AppleAndroidScope` for Android callers.
- Add `AuthService.getCredential()` for nonce-bound Google and Apple ID tokens,
  with native OS nonce generation and no retained package session.
- Add optional structured `firstName` and `lastName` fields to `AuthUser`.
- Add Google and Apple `SocialButton` custom, image, and SVG render modes,
  including official icon-only artwork, per-provider visual overrides, and
  controlled loading with async press handlers.
- Add `SocialProviderIcon` and provider content exports for custom buttons,
  a `loadingIndicator` override, and opt-in Google Sans through the Expo plugin's
  `googleButtonFont` setting. No render mode requires the font.
- Draw the official Google and Apple marks from images in every render mode,
  including busy states and `SocialProviderIcon`.

### Fixed

- Accept fractional-millisecond provider expiry timestamps on native platforms,
  preventing valid iOS Google and Microsoft results from failing with `parse_error`.
- Failed event subscriptions release their listeners, and snapshot dispatch
  skips listeners unsubscribed earlier in the same dispatch.
- Social buttons keep the provider mark, chrome, and size while loading, so
  turning `loading` on or off never moves or resizes the control. Labeled
  buttons place the indicator beside the mark; icon-only buttons dim the mark
  and center the indicator over it.
- Center marks and labels in custom mode, and size icon-only marks from the
  official ratios instead of cropping them.
- `svg` mode renders correctly on native. Apple's vector export nested `<svg>`
  viewports that native renderers placed wrong, and Google's drew its mark with
  a Figma conic gradient inside a `foreignObject` that no native renderer
  supports. The artwork is flattened, and the Google mark image is drawn into
  its box.
- Custom mode no longer asks for a Google Sans family that the app may not
  bundle; it uses the platform system font and accepts a family via `textStyle`.
- Remove the placeholder text glyph from the Microsoft button and keep its label
  in place while it is busy.
- Android maps Apple's authorization code into `AuthUser.authorizationCode`.
- Native Apple sessions reject unsupported refresh and scope upgrades without
  invoking another provider or changing the current session.
- Android registers the native Auth module eagerly and resolves an already
  resumed Activity when initialization happens after app launch.
- Credential acquisition now rejects before provider setup when a package
  session is already active, preserving that session and its listeners.
- Android nonce-bearing Google sign-in now stays on Credential Manager and
  rejects on missing or mismatched nonce credentials instead of falling back
  to legacy Google Sign-In.

## [0.10.2] - 2026-09-10

### Breaking changes

- None.

### Fixed

- iOS builds using static frameworks and source-built React Native now resolve
  Folly and React Native headers when compiling the Nitro Swift/C++ bridge.

## [0.10.1] - 2026-09-09

### Breaking changes

- None.

### Fixed

- Apply the Kotlin Android plugin only when the Gradle Kotlin extension is
  absent, so AGP 9 consumers that already ship built-in Kotlin can configure
  the library.

## [0.10.0] - 2026-08-25

### Breaking changes

- None when upgrading from `0.9.x`. Direct upgrades from `0.8.x` or earlier
  still require Nitro Modules `0.37.x` and a native rebuild as described in
  the `0.9.0` entry.

### Fixed

- Android: a completed `msauth://` Microsoft redirect no longer reports
  `cancelled` (and no longer clears PKCE state before the token exchange
  finishes). The redirect handler resuming no longer cancels the flow.
- Android: an abandoned interactive Google sign-in (sign-in activity finished
  without a result) now rejects with `cancelled` instead of leaving the login
  promise pending and rejecting later logins with `operation_in_progress`.
  The sign-in activity no longer relaunches the Google flow after a
  configuration change.
- Android: cancelling the One-Tap (Credential Manager) sheet now resolves the
  login with `cancelled` instead of silently launching the legacy sign-in
  activity.

### Changed

- Web popup completion polling now runs every 500 ms, reducing background
  main-thread wakeups while preserving redirect and cancellation behavior.
- `requestScopes` now succeeds for one-tap-only Google sessions on Android and
  resolves with the session user plus the merged scope list, matching iOS.
  Previously it rejected with `not_signed_in`.
- `revokeAccess()` with no active Google session rejects with `not_signed_in` on
  Android. Active Credential Manager/One-Tap sessions are not eligible for
  client-side provider revocation and reject with `unsupported_provider`; local
  session state is unchanged.
- iOS now populates `AuthError.underlyingMessage`: native rejections use the
  same `<code>: <detail>` envelope as Android and web.
- The returned user's `hostedDomain` now reports the requested configuration
  value on Android, matching iOS; it is never derived from the account email.
- Unknown provider strings from platform callbacks now reject with
  `unsupported_provider` instead of defaulting to Apple (iOS silent restore,
  Android login callbacks).
- `SocialButton.onError` preserves the 0.9.x `(error: AuthError) => void`
  callback type; runtime failures are normalized to `AuthError` before the
  callback.

## [0.9.0] - 2026-08-20

### Breaking changes

- The `react-native-nitro-modules` peer dependency is now
  `>=0.37.0 <0.38.0`. Consumers using Nitro Modules 0.36.x must upgrade before
  installing this release.

### Changed

- Added a React Native 0.87.0 Strict TypeScript compatibility check while
  retaining React Native 0.86.2 for the package gate and Expo SDK 57 example.
- `SocialButtonProps.onError` now exposes the normalized `AuthError` contract.

## [0.8.0] - 2026-08-13

### Breaking changes

- None.

### Added

- `AuthService.loginAndGetUser()` runs the existing `login()` native call and
  returns `currentUser`, or rejects with `not_signed_in` when login succeeds
  without a session. `login()` remains `Promise<void>`.
- The Expo plugin derives `ios.googleUrlScheme` from `ios.googleClientId` when
  the scheme is omitted. An explicit `ios.googleUrlScheme` still wins.

### Changed

- Documented that `logout()` is synchronous `void`.

## [0.7.0] - 2026-08-12

### Breaking changes

- `AuthErrorCode` adds `interaction_required`. Exhaustive switches over this
  union must handle the new case. This is retained because it distinguishes a
  required interactive login from configuration, network, and token failures.

### Added

- Added the `interaction_required` error code for silent-restore and OAuth
  `interaction_required`/`login_required`/`consent_required` responses.
- Added typed provider token capabilities
  (`getProviderTokenCapabilities`, `ProviderTokenCapabilities`) documenting
  per-platform access-token, refresh, server-auth-code, and expiry-source
  support, including the Android Google access-token limitation.
- Added privacy-safe typed auth lifecycle events via `onAuthEvent()`
  (`login_started`, `login_succeeded`, `login_failed`, `tokens_refreshed`,
  `refresh_failed`, `session_changed`, `logout`, `dispose`).
- Added `revokeScopesWithResult()` for the typed local-only result while
  preserving the established `Promise<void>` return from `revokeScopes()`.
- Added `nitroAuthPersistProfileOnWeb` to keep web profile PII (email, name,
  photo) out of storage, and declared `expo-constants` as an optional peer for
  the web provider-config read.

### Changed

- `AuthError` now carries the failed `operation` phase and preserves
  `underlyingMessage` from native `<code>: <detail>` envelopes; message text is
  never used as control flow.
- `expirationTime` is documented as access-token expiry on every platform, with
  the Android Google ID-token `exp` fallback made explicit.
- Web Google login now verifies redirect `state` before parsing and web popups
  are matched against the exact registered redirect target; popup polling was
  reduced from 100 ms to 500 ms.
- Web silent restore never opens interactive UI: near-expiry Google sessions
  reject with `interaction_required`.
- Existing custom web storage adapters continue to persist tokens unless
  `nitroAuthPersistTokensOnWeb: false` is explicit. New integrations should
  make this security choice explicit.
- Native dispose rejects pending work with `cancelled`, clears listeners, and
  performs platform teardown; Android populates the error envelope with the
  underlying provider message.
- Android Google sign-in error mapping now covers `operation_in_progress`,
  `not_signed_in`, and the canonical OAuth table with refresh-context
  `refresh_failed` semantics.
- OAuth provider errors now map through one canonical table on iOS, Android,
  and web; refresh operations surface grant failures as `refresh_failed`.

### Fixed

- Android Microsoft sign-in now resolves as `cancelled` when the user dismisses
  the browser, instead of leaving the login promise pending.
- The public `SocialButton` exposes its label, busy state, and disabled state to
  assistive technology, and no longer renders an unavailable Apple glyph on
  Android.
- Restored iOS compilation for Apple nonce validation by making the shared JWT
  decoder available to the file-local authorization delegate.
- Web Apple login validates the identity-token `nonce` claim; iOS validates it
  when a nonce is provided.
- Web refresh now requires an `id_token` in the token response, matching iOS.

## [0.6.6] - 2026-07-30

### Changed

- **Breaking changes:** None.
- Updated the validated compatibility baseline to Expo SDK 57, React Native 0.86.2, React 19.2.3, and Nitro Modules 0.36.4, with the Nitro Modules peer dependency bounded to `>=0.36.4 <0.37.0`.

### Fixed

- Moved the Expo iOS Google Sign-In CocoaPods modular-header setup into the package config plugin so Expo/CNG consumers no longer need app-level `AppCheckCore`, `GoogleUtilities`, or `RecaptchaInterop` pod workarounds.
- Added the package plugin dependency needed to apply the iOS build-properties setup from the package.
- Made `revokeAccess()` perform provider revocation for supported Google sessions, preserve the active session when revocation fails, and reject unsupported providers instead of degrading to logout.
- Propagated native and web silent-restore configuration and network failures while suppressing only a genuine missing session.
- Propagated Android native initialization failures as `configuration_error` and reset disposed service singletons for safe recreation.

## [0.6.4] - 2026-06-11

### Added

- Added a modern `exports` map with `react-native`, `browser`, `import`, and `require` conditions plus explicit `./app.plugin`, `./app.plugin.js`, and `./package.json` subpaths, so bundlers and Node resolve the package deterministically.

### Changed

- Strengthened the package TypeScript configuration (`exactOptionalPropertyTypes`, `noUncheckedIndexedAccess`, `noImplicitOverride`, `noImplicitReturns`, `noFallthroughCasesInSwitch`, `useUnknownInCatchVariables`) so editor and tooling diagnostics catch more mistakes at compile time.

### Fixed

- Encoded iOS Microsoft token request bodies as form data so authorization codes, redirect URIs, and refresh tokens containing reserved characters are posted correctly.

## [0.6.3] - 2026-06-10

### Fixed

- Hardened Microsoft authority URL construction to reject absolute tenant URLs and invalid B2C domains while building valid B2C tenant/policy authority paths.

### Changed

- Updated README setup, provider examples, option tables, error codes, and typed API documentation to match the current package surface.
- Added stronger compile-time coverage for provider-specific login options used by `AuthService.login()` and `useAuth().login()`.

## [0.6.1] - 2026-05-21

### Changed

- Updated the package baseline to Expo SDK 56, React Native 0.85.3, React 19.2.3, TypeScript 6.0.3, Nitro Modules 0.35.7, and nitrogen 0.35.7.
- Raised the iOS deployment target to 16.4 for SDK 56 compatibility.
- Added compile-time coverage for provider-specific login option types.

### Fixed

- Retained the active iOS Apple Sign-In controller until completion to avoid premature native lifecycle cleanup.

## [0.6.0] - 2026-05-14

### Added

- Added provider option support for Google nonce, hosted domain, OpenID realm, authorized-account filtering, verified phone number requests, refresh-code forcing, and Android legacy Google sign-in.
- Added Apple nonce and authorization-code/user-id result support.
- Added Microsoft tenant and prompt option coverage across native and web flows.
- Added `revokeAccess()` to the native/web auth API and `useAuth()` hook.
- Added native logging hooks.
- Added provider-specific TypeScript option types for `AuthService.login()` and `useAuth().login()`.

### Changed

- Updated Nitro Modules and native SDK dependencies, including Android Credential Manager, Activity, Browser, and API 36 targets.
- Hardened native and web promise handling so stale sign-in, scope, restore, revoke, and token operations settle consistently.
- Updated Android Google sign-out to avoid noisy Credential Manager cleanup during normal logout while preserving deep cleanup through revoke access.

### Fixed

- Fixed Android Google cancellation handling so cancellations are not reported as unknown failures.
- Fixed native session cleanup paths to reject pending work before clearing provider state.

## [0.5.12] - 2026-05-13

### Fixed

- Normalized web `SocialButton` and native login failures so presentation-anchor and missing-code errors surface as stable `AuthError` codes.
- Shipped package-level Watchman ignores for Android CMake cache output so consumers avoid noisy native build watcher events.

## [0.5.11] - 2026-05-05

### Fixed

- Wrapped synchronous native service failures in `AuthError` so public service errors keep a consistent code contract.

## [0.5.10] - 2026-04-27

### Fixed

- Fixed iOS Microsoft sign-in so `ASWebAuthenticationSession` is retained until callback or cancellation and duplicate sessions fail with `operation_in_progress`.

## [0.5.9] - 2026-04-24

### Changed

- Updated Expo SDK 55 patch dependencies, React Native 0.83.6, and Nitro Modules 0.35.5.
- Refactored native/web `AuthService` creation so native and web error mapping stay consistent.
- Hardened web OAuth state, cache parsing, token refresh, and provider error handling.

### Fixed

- Excluded C++ test sources from the iOS pod target to avoid app-target duplicate `main` symbols.
