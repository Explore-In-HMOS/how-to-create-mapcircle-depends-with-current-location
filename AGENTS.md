# How to Create MapCircle Depends with Current Location

HarmonyOS smart watch codelab that shows a Map Kit map with a `MapCircle` (100 m radius) that follows the device location. A splash page checks and requests location permissions, gets the start location with `geoLocationManager.getCurrentLocation`, then pushes the map page; the map page subscribes to `locationChange`, recenters the camera and redraws the circle on every update. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Map Kit (`MapComponent`, `map`, `mapCommon`), Location Kit (`geoLocationManager`), Ability Kit (`abilityAccessCtrl`, `bundleManager`), Basic Services Kit |
| Permissions | `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION`, `ohos.permission.LOCATION_IN_BACKGROUND` |
| Bundle name | `com.hmosdemos.wearable.how_to_create_mapcircle_depends_with_current_location` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/SplashScreen.ets` | Entry page (`main_pages.json`): permission check and request, start location, pushes `Index` with `MapOptions`; falls back to 39, 116 when location fails or is denied |
| `entry/src/main/ets/pages/Index.ets` | `NavDestination` with `MapComponent`; adds the circle, subscribes to `locationChange`, unsubscribes in `aboutToDisappear` |
| `entry/src/main/ets/services/LocationServices.ets` | `getUserStartLocation()` wrapper around `getCurrentLocation` |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Ability; exports `getGlobalContext()` used by the splash page |
| `entry/src/main/resources/base/profile/route_map.json` | Route `Index` -> `IndexBuilder` |

## Before it runs

- Map Kit needs the app registered in AppGallery Connect with Map Kit enabled, the bundle name above (or your own) matching the AGC app, and a manual signing profile whose certificate fingerprint is added in AGC. Without it the map stays blank.
- Location must be enabled on the watch and the permissions granted. The map does not render in the Previewer or the emulator.

## How the circle follows the location

- The circle is not moved: each location update calls `mapCircle.remove()` and `addCircle` with the new center (radius 100, fill `0xFFFFC100`, stroke `0xFFFF0000`).
- The location request uses `ACCURACY` priority with `timeInterval` and `distanceInterval` 0, so updates come as fast as the system delivers them.
- The splash page checks all three permissions but requests only `LOCATION` and `APPROXIMATELY_LOCATION`; background location is never requested at runtime.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Map Kit needs a manual signing profile tied to your AGC app (automatic signing is not enough).
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
- Keep the `geoLocationManager.off('locationChange', ...)` call in `aboutToDisappear` when changing the map page.
