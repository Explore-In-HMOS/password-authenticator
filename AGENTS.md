# Password Authenticator

Smart wearable (HarmonyOS watch) demo of an authenticator: a login screen (e-mail and password, haptic success or fail feedback), then an `ArcList` of accounts, each showing a six-digit code that changes every 30 seconds with a ring progress indicator. Tapping an account title opens a page to add or remove an account. The code is a mock derived from `Date.now()`, not a real TOTP. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` + `NavPathStack` with a `navDestination` builder |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`) |
| Kits | ArkUI (`ArcList`, `ArcListItem`, `PromptAction`), Sensor Service Kit (`vibrator`), Basic Services Kit |
| Permissions | `ohos.permission.VIBRATE` |
| Bundle | `com.hmosdemos.wearable.password_authenticator` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Login form, `checkCredentials` with `haptic.success`/`haptic.fail` vibration and toast, hosts the `Navigation` and `PageMap` |
| `entry/src/main/ets/pages/Passwords.ets`, `AddPassword.ets` | `NavDestination` wrappers pushed by name (`Passwords`, `AddPassword`) |
| `entry/src/main/ets/view/PasswordList.ets` | `ArcList` of accounts sized for a 466 px round screen; title tap pushes `AddPassword` |
| `entry/src/main/ets/view/SecureRandomMock.ets` | `RandomNumberComponent`: 30 s ring `Progress` and a six-digit code from a `Date.now()` formula |
| `entry/src/main/ets/view/AddPasswordComponent.ets` | Add (push to the list) and Remove (pop the last account), then `pathStack.pop()` |
| `entry/src/main/ets/viewmodel/PasswordManager.ets` | `@ObservedV2` singleton with a `@Trace` list of eight sample accounts |
| `entry/src/main/ets/viewmodel/PasswordModel.ets` | Account model (default export, class name `Input`) |

## Before it runs

- `correctEmail` and `correctInput` in `pages/Index.ets` are empty strings, so only an empty e-mail and password log in. Set them to demo values if you want a real check.
- Every account shows the same code because the generator uses only the current time.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Do not present the mock code as a secure OTP; a real TOTP needs a shared secret and HMAC (Crypto Architecture Kit).
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
