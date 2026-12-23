# ThoughtSpace 🧠⚔️

**One question. YES vs NO. One winner.**

ThoughtSpace is a spatial-style AI debate room built for the **PICO Space Program**
(Build with AI hackathon, Android track, emulator project).

Ask any yes/no question. Two voices are assigned opposite sides and must defend them:

- 🟢 **NOVA — YES**
- 🔴 **VEX — NO**

They fight through four rounds — **Opening, Attack, Defense, Final Blow** — with visible
power bars and damage for every unanswered point, until one side runs out of answers,
gets **BLOCKED 🔒**, and the winner is declared with a trophy verdict.

## Differentiators

- **Debate Mode** — assigned YES/NO, no fence-sitting, a real winner every time
- **Confidence Orb** — trust is *computed* from agreement, evidence strength and
  question clarity, shown live as it rises round by round (green / yellow / red)
- **Thinking Trace** — every reasoning step visible, with **Replay** to re-watch it
- **Memory Constellation** — every question becomes a star (YES/NO + confidence)
- **Focus Tunnel** — dims the room to only the question
- **Rematch** — same question, fight again

## Tech

- Kotlin, single-Activity native Android UI, zero third-party dependencies
- **Real local AI via Ollama HTTP API**: NOVA and VEX are two different local models
  (defaults `llama3.2:1b` vs `qwen2.5:1.5b`), each prompted to defend its assigned
  side, seeing and rebutting the opponent's previous argument every round.
  Confidence is computed from turn strength, evidence markers, concessions
  (agreement signal) and question clarity — no cloud, no API keys
- Host and both model names are editable in-app and persisted
- Landscape layout designed for spatial / emulator viewing

## Build the APK

See [BUILD.md](BUILD.md). Short version: open in Android Studio → Run, or
`./gradlew assembleDebug` → `app/build/outputs/apk/debug/app-debug.apk`.

## Ollama setup (real AI debate)

On the PC that will serve the models:

```bash
ollama pull llama3.2:1b
ollama pull qwen2.5:1.5b
OLLAMA_HOST=0.0.0.0:11434 ollama serve   # listen beyond localhost
```

Networking:
- **Android / PICO emulator**: the host PC is `10.0.2.2`, so the in-app default
  host `http://10.0.2.2:11434` works out of the box.
- **Real headset / phone**: same Wi-Fi as the PC, set the in-app host to the PC's
  LAN IP, e.g. `http://192.168.1.20:11434`. Allow port 11434 in the PC firewall.
- Press **🔌 Test Ollama** in-app: green = LIVE with model list, yellow = fallback.

Any two small models work — edit the NOVA/VEX model fields in-app
(e.g. `gemma2:2b`, `phi3:mini`). Bigger models debate better but answer slower.

## Testing instructions (for judges)

1. (Optional, for live AI) Start Ollama as above on the host PC.
2. Install the APK in the PICO emulator (or any Android emulator, API 26+).
3. Check the engine status line: 🟢 LIVE Ollama, or 🟡 SIMULATED fallback.
4. Tap a preset question or type your own yes/no question.
5. Press **⚔ Debate Mode** and watch the four rounds; each model rebuts the other,
   power bars drop with damage.
6. At the end one side is BLOCKED and the winner + confidence verdict appears.
7. Try **▶ Replay thinking**, **🎯 Focus Tunnel**, and ask a second question to see
   a new star in the Memory Constellation.

## Honesty note

With Ollama running, NOVA and VEX are real local models debating live.
Without it, the app falls back to a simulated on-device engine and the UI
labels it **SIMULATED fallback** in yellow — it never pretends.
