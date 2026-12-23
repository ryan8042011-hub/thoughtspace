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
- `DebateEngine` is the seam for real models: swap the simulated argument banks for
  two local Ollama models (one prompted YES, one NO) and compute confidence from
  their agreement — no cloud, no API keys
- Landscape layout designed for spatial / emulator viewing

## Build the APK

See [BUILD.md](BUILD.md). Short version: open in Android Studio → Run, or
`./gradlew assembleDebug` → `app/build/outputs/apk/debug/app-debug.apk`.

## Testing instructions (for judges)

1. Install the APK in the PICO emulator (or any Android emulator, API 26+).
2. Tap a preset question or type your own yes/no question.
3. Press **⚔ Debate Mode** and watch the four rounds; power bars drop with damage.
4. At the end one side is BLOCKED and the winner + confidence verdict appears.
5. Try **▶ Replay thinking**, **🎯 Focus Tunnel**, and ask a second question to see
   a new star in the Memory Constellation.

## Honesty note

In this build NOVA and VEX are simulated on-device by the local debate engine.
The UI says so explicitly. The architecture is ready for two local Ollama models.
