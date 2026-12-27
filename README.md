# traktor-api-client (Traktor Pro 4.6.0 fork)

API client to send live track and mixer data from **Traktor Pro 4.6.0** to a local web server.

Forked from [ErikMinekus/traktor-api-client](https://github.com/ErikMinekus/traktor-api-client).

## What changed in this fork
- **Traktor Pro 4.6.0 QML compatibility:** Fixed `D2/Api/ApiChannel.qml` where `isOnAirState` and `onAirLevelState` were initialized to `null`, which caused Traktor Pro 4.6.0's QML engine to fail loading the controller (`false` and `-1` are now used instead).
- **Updated paths and Controller Manager steps** for Traktor Pro 4.6.0.

## Endpoints
By default, data is sent via HTTP `POST` to `http://localhost:8080` (you can change this in `D2/Api/ApiClient.js`):

- `/deckLoaded/<deck>`: Called when a track is loaded into a deck.
- `/updateDeck/<deck>`: Called when deck values or state change.
- `/updateMasterClock`: Called when the master deck or BPM changes.
- `/updateChannel/<channel>`: Called when mixer channel state changes.

## How to install (Traktor Pro 4.6.0)

### macOS
1. Open `/Applications/Native Instruments/Traktor Pro 4`.
2. Right-click `Traktor.app` and select **Show Package Contents**.
3. Go to `Contents/Resources/qml/CSI/`.
4. **Back up** the existing `D2` folder outside `Traktor.app`.
5. Replace `D2` with this fork's `D2` folder (or copy `Api/` and keep only `import "./Api"` + `ApiModule {}` in your current `D2.qml`).
6. Restart Traktor Pro 4.
7. If you do not own a Traktor Kontrol D2:
   - Go to **Preferences > Controller Manager**.
   - Under **Device Setup**, click **Add… > Pre-mapped > Traktor Kontrol > D2**.

### Windows
1. Open `C:\Program Files\Native Instruments\Traktor Pro 4\Resources64\qml\CSI\`.
2. **Back up** the existing `D2` folder.
3. Replace `D2` with this fork's `D2` folder (or merge `Api/` and the `ApiModule` lines into `D2.qml`).
4. Restart Traktor Pro 4.
5. If you do not own a Traktor Kontrol D2:
   - Go to **Preferences > Controller Manager**.
   - Under **Device Setup**, click **Add… > Pre-mapped > Traktor Kontrol > D2**.
