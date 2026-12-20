# How To Build Local Database

HarmonyOS smart watch codelab for ArkData RDB Store: a workout log that keeps records in a local SQLite database (`fitness_track.db`). The screen lists workouts in an `ArcList`, "Add" inserts a random Run or Walk workout (duration, distance, date), tapping a card shows its details in a toast, and "Clear" deletes all rows; an empty state offers to add the first workout. All data is generated; no sensors, location or network are used. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | ArkData (`relationalStore`), ArkUI (`ArcList`, `promptAction`), Basic Services Kit, Ability Kit, Performance Analysis Kit |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/database/FitnessRdbHelper.ets` | `initRdb` (store config, `SecurityLevel.S1`, no encryption), `createTables`, `insertRandomWorkout`, `getAllWorkouts`, `clearAllWorkouts`; `WorkoutRecord` |
| `entry/src/main/ets/pages/Index.ets` | Loading, empty and data states; `ArcList` of workout cards; Add and Clear buttons; toasts |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/Index` |

## Data model

| Column | Type |
|---|---|
| `id` | `INTEGER PRIMARY KEY AUTOINCREMENT` |
| `workout_type` | `TEXT NOT NULL` (`Run` or `Walk`) |
| `duration_minutes` | `INTEGER NOT NULL` |
| `date_millis` | `INTEGER NOT NULL` |
| `distance_km` | `REAL` |

- Table `WORKOUTS`, created with `CREATE TABLE IF NOT EXISTS` on init; there is no schema version or migration.
- Security level and encryption are fixed when the database file is first created. Changing `securityLevel` or setting `encrypt: true` (see the comment in `initRdb`) needs a fresh install or a new `DB_NAME`.
- Methods use `rdbStore!`: call `initRdb` before any other method.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the round wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
