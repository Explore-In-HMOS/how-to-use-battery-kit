# How to use Battery Kit

HarmonyOS smart watch codelab that reads battery information (`batteryInfo`) and shows it both in the app and in a 2x2 service widget. Four tiles: temperature, state of charge (circular `DataPanel`), battery health (emoji plus text) and an estimated remaining time; the app page also shows the charging status. The widget has a refresh button that sends a `message` event to the form ability. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, state management V1; ArkTS widget (`uiSyntax: arkts`) |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`); hvigor model 6.0.0 |
| Kits | Basic Services Kit (`batteryInfo`), Form Kit (`FormExtensionAbility`, `formProvider`, `formBindingData`), `@ohos.deviceInfo`, Performance Analysis Kit |
| Permissions | None |
| Extension abilities | `EntryFormAbility` (`type: form`), `EntryBackupAbility` |
| Bundle | `com.hmosdemos.wearable.how_to_use_battery_kit` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | App page: "Battery Status", four tiles in a `GridRow`, charging status polled every 5 s |
| `entry/src/main/ets/lib/Battery.ets` | Reads `batteryInfo` into the models; `estimateRemaining()` (hard-coded capacity, emulator current fallback) |
| `entry/src/main/ets/models/` | `SOCModel`, `TemperatureModel`, `HealthModel`, `PowerModel` |
| `entry/src/main/ets/batterywidget/components/` | Tile components with `@Builder` wrappers; `isWidget=false` starts their own `setInterval` polling |
| `entry/src/main/ets/batterywidget/pages/BatteryWidgetCard.ets` | Widget card: 2x2 grid, refresh button (`postCardAction` `message`), tap opens `EntryAbility` |
| `entry/src/main/ets/entryformability/EntryFormAbility.ets` | `onUpdateForm` and `onFormEvent` push fresh models with `formProvider.updateForm` |
| `entry/src/main/resources/base/profile/form_config.json` | Widget `batteryWidget`: 2*2, `updateDuration: 1` (30 min), dynamic |

## How the data flows

- In the widget, tiles read `@LocalStorageProp` keys (`socModel`, `temperatureModel`, `powerModel`, `batteryHealthModel`) that match the field names of `FormDataClass` in `EntryFormAbility.update()`. Keep the names in sync.
- In the app, the same tiles poll `batteryInfo` themselves (5 s, 20 s, 60 s); the intervals are never cleared.
- `batteryTemperature` is in 0.1 °C and is divided by 10. `estimateRemaining` uses a fixed capacity of 867 mAh and assumes 9 mA on the emulator (`productModel === 'emulator'`); adjust for other watch models.
- System limits widget updates to every 30 minutes unless the refresh button is tapped.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator, then add the widget from the watch face widget list. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
