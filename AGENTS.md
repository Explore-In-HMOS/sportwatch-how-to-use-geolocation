# How To Use Geolocation

SportWatch codelab that reads the device position with `@system.geolocation`. One page with three buttons: "Get Location" shows the current position, the location type and the supported coordinate types; "subscribe" and "unsubscribe" start and stop continuous updates. Results are shown as raw JSON. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | Compatible 5.0.0(12); no target set (`build-profile.json5`) |
| System modules | `@system.geolocation`: `getLocation`, `getLocationType`, `getSupportedCoordTypes`, `subscribe`, `unsubscribe` |
| Permissions | `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION` |
| Supported devices (README) | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | App and module config: bundle name, device type, ability, page list, permissions |
| `entry/src/main/js/MainAbility/pages/index/index.js` | All geolocation calls and the four displayed values |
| `entry/src/main/js/MainAbility/pages/index/index.hml`, `index.css` | Four result lines and three buttons |
| `entry/src/main/js/MainAbility/i18n/` | `en-US.json`, `zh-CN.json`: template `hello`/`world` strings, not used by the page |

## How the location calls work

- `onLocation()` runs `onGetLocation()`, `onGetLocationType()` and `onCoordType()` together.
- `getLocation` uses `timeout: 2000` (milliseconds); a slow position fix ends in `fail`.
- `fail` callbacks only write to the console (prefix `myconsole`); the screen stays unchanged, so check the log when nothing appears.
- `subscribe` writes to `subscribed`, separately from the one-shot `location` value.

## Build and run

1. Open the repository root in DevEco Studio 5.1.0 or later (`modelVersion` 5.1.0 in `hvigor/hvigor-config.json5`) and let it sync.
2. UI work: open `pages/index/index.hml` and use the Previewer.
3. Real positions need a physical SportWatch with location turned on.
4. `signingConfigs` is empty in `build-profile.json5`; set up signing locally before installing on a watch. Device setup: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
5. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools. There are no tests in the repo.

## Conventions

- Lite JS only: `@system.*` modules, no `@kit.*` imports, no ArkUI components.
- Call `geolocation.unsubscribe()` when leaving the page. The current code does so only from the button, not in `onDestroy`.
- A new page needs its `.hml`, `.css` and `.js` files plus an entry in `module.js[0].pages` of `config.json`.
- Write "SportWatch" in this repo, not the older platform name. Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", with no suffix and no space.
- The first line of `README.md` is the catalog index note; keep it first. Title-case "How To ..." in every word.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
