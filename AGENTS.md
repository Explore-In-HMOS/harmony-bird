# Bird Game

Flappy Bird style game for the smart wearable (HarmonyOS watch). A home screen with the high score and an accelerometer toggle, a game page where pipes scroll from the right, and a game over page with score, best score and a new-record animation. The bird flaps on a tap, a Digital Crown turn or a forward wrist tilt; every flap vibrates briefly and plays a sound. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a router map (`route_maps.json`) |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`; no `targetSdkVersion`) |
| Kits | Sensor Service Kit (`sensor` ACCELEROMETER, `vibrator`), ArkData (`preferences`), Media Kit (`AVPlayer`), Audio Kit, ArkUI (`window` keep screen on, `onDigitalCrown`), Ability Kit, Core File Kit (backup ability) |
| Permissions | `ohos.permission.ACCELEROMETER`, `ohos.permission.VIBRATE` |
| Assets | Sprites in `resources/base/media/` (bird frames, pipes, backgrounds), sounds in `resources/rawfile/` (`wing`, `swoosh`, `hit`, `die` `.mp3`), CC BY 4.0 (see README) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` root, pushes `HomePage` |
| `entry/src/main/ets/pages/HomePage.ets` | High score, accelerometer toggle, start |
| `entry/src/main/ets/pages/GamePage.ets` | Renders bird and pipes, taps and crown input, keeps the screen on |
| `entry/src/main/ets/pages/GameOverPage.ets` | Score, new record animation, retry or home |
| `entry/src/main/ets/viewmodels/GameViewModel.ets` | Game loop, collisions, input handling, haptics, game over |
| `entry/src/main/ets/services/GameService.ets` | Physics (gravity, lift, bird Y) and pipe list, scoring |
| `entry/src/main/ets/services/AudioService.ets` | Plays rawfile sounds with `AVPlayer` |
| `entry/src/main/ets/services/ScoreServices.ets` | High score in Preferences (README calls it `ScoreService.ets`) |
| `entry/src/main/ets/components/` | `Bird.ets`, `Pipe.ets` |
| `entry/src/main/ets/common/` | Page names, `GameState`, `Pipe` types, global context |
| `entry/src/main/resources/base/profile/route_maps.json` | Router map for `HomePage`, `GamePage`, `GameOverPage` |

## How the game loop works

- `GameViewModel.startGameLoop` ticks every 30 ms: physics update, collision check, a new pipe every 45 ticks (only when the last pipe has moved past x < 100).
- Coordinates are hard-coded for a round screen of about 210 px: bird at x 72 (30 px box), pipe width 52, floor at y 400. Changing sizes means changing `checkCollisions` and `GameService` together.
- Pipe gaps come from `Date.getMilliseconds()`, not a random generator.
- Wrist flap: accelerometer `y > 8.0` with a 300 ms cooldown; crown flap: accumulated angular velocity ≥ 2.0 with the same cooldown.
- Game over stops the loop and the accelerometer before saving the score; keep that order so `sensor.off` always runs.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Tap input works on the emulator; crown, tilt and vibration need a physical watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. Keep the Creative Commons asset credits in the README when replacing art or sounds.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
