# Chess Coach APK

An Android chess coaching app: plays against a built-in engine while a coach explains every move, suggests improvements, and speaks advice out loud.

## How to get the APK
1. Go to the **Actions** tab of this repo.
2. Open the latest **Build APK** run (green check).
3. Download the `chess-coach-apk` artifact — it contains `app-debug.apk`.
4. On your phone, install it (allow "install unknown apps" if prompted).

## Features
- Drag-to-move board, play as White
- Stockfish engine running on-device (WASM in WebView)
- Live coaching after every move: evaluation + best move + plain-English explanation
- Voice coaching via Android text-to-speech
- Undo, new game, voice level setting (saved)

## Tech
- WebView wrapper (Java, min SDK 24 / Android 7.0+)
- chess.js + chessboard.js + Stockfish 10 WASM (CDN — needs internet on first load)
- Built automatically by GitHub Actions (`gradle assembleDebug`)
