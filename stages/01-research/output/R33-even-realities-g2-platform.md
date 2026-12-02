# R33: Even Realities G2 smart glasses as a developer platform
Researched: 2026-12-02 · Status: current · Provenance: direct (Even Hub developer docs) + second-hand (press, community list)

The owner has G2 glasses and is building an app on the platform, **similar to Even's Conversate**, to run against **local** models (2026-12-02).

## Platform facts
- **Even Hub** = Even Realities' app platform and store for G2 ([developer docs](https://hub.evenrealities.com/docs/getting-started/overview), [Digital Trends](https://www.digitaltrends.com/wearables/even-realities-launches-even-hub-to-turn-g2-smart-glasses-into-a-full-app-ecosystem/)).
  - At launch: ~2,000 developers and ~50 apps/plug-ins (press).
- **Apps are web apps** (HTML/CSS/JS or TypeScript, any framework), connected to the glasses by the SDK. Tools:
  - SDK: `@evenrealities/even_hub_sdk`;
  - simulator: `@evenrealities/evenhub-simulator` (local preview at `localhost:5173`);
  - CLI: `@evenrealities/evenhub-cli` (packages a `.ehpk` for the developer portal).
- **The app logic runs on the phone.** The glasses render the display and handle native scrolling.
- **Display:** monochrome green, **576 × 288 px per eye**.
- **Input:** touchpad gestures (press, double press, swipe up/down, long press).
- **No camera and no speaker** on the glasses.
- Roadmap (vendor): dashboard widgets, dashboard layouts and "AI skills" come later; plug-ins are the only live surface today.
- Community resources ([awesome-even-realities-g2](https://github.com/pangoleen/awesome-even-realities-g2)):
  - notes (`even-g2-notes`) and a starter template;
  - a voice-input messaging app (`even-matrix`), which suggests voice capture is reachable for apps (*how is not verified here*).

## Not yet verified (research queue)
- Whether an Even Hub app gets the **glasses' microphone audio** (or only the phone's), in which format, and whether it can stream it to a custom server. This decides whether a Conversate-like app can do **local speech-to-text** on the brain box.
- Network rules inside the Even app's web view:
  - can it call a **Tailscale** address (`https://brain.<tailnet>.ts.net`)?
  - are mixed HTTP/HTTPS content and CORS restricted?
- Latency budget for a live conversation assistant: phone → box (STT + LLM) → glasses.
- Whether an app can run privately (sideloaded or dev mode) without store submission, so private data never touches the store.
