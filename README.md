# dropstream

dropstream is a frontend-only live media and control wall today. Drop or paste supported links, arrange them as panes, focus one surface when needed, and share an OBS-friendly clean view.

The product metaphor is simple: freeform live panes snapping into a control wall. The default UI should feel like a serious streamer/dev utility, not a generic Twitch clone or novelty arcade overlay pack.

dropstream monetizes trusted live surfaces, not "a browser app." The browser is the control room and acquisition layer. The paid object is a private, durable, revocable, cloud-managed OBS surface that a creator can trust while live.

The attack line is:

> Keep OBS. Upgrade everything around it.

**Planning guardrails:**

- Free / Viewer is the local-first composer and public proof surface.
- Streamer is the first paid wedge: cloud scenes, private OBS links, rotation/revocation, owner live desk, core show widgets, status, and audit.
- Socialite adds mod/operator and community show controls after the enforcement exists.
- Team is later for small production teams.
- Services/setup packages are a formal v1 revenue lane.
- `dropstream.io` is not owned yet; it is reserved/future only and must not be a v1 dependency.

---

## Supported Panes

- Twitch channels, videos, clips, and chat
- YouTube videos
- Direct video files such as `.mp4`, `.webm`, `.ogg`, `.mov`, and `.m4v`
- Direct images such as `.png`, `.jpg`, `.gif`, `.webp`, `.avif`, `.bmp`, and `.svg`
- Notes
- Timers, stopwatch, and clock
- Scoreboards
- Website iframe panes
- SSE/EventSource panes
- WebSocket panes
- Unsupported HTTP links as safe link cards

---

## Scope

dropstream currently runs entirely in the browser. Room state is encoded into the URL hash, recent rooms and scenes use localStorage, and Clean Mode is intended for OBS Browser Source or presentation use.

There is no Supabase, auth, cloud account, backend persistence, Expo, or React Native runtime in this app yet. Do not claim cloud rooms, team accounts, EventSub integration, billing, moderation queues, or private overlay URLs until those features actually exist.

---

## Safety Model

Shared links are intentionally conservative:

- Website, SSE, WebSocket, direct image, and direct video panes restored from shared room state start inactive.
- WebSocket subscription payloads are not sent until the pane is explicitly activated.
- Room-state decoding requires `version: 1`, rejects oversized payloads, rebuilds tiles from per-kind allowlists, drops unknown fields, and removes invalid focus IDs.
- Unsafe URL schemes are dropped or normalized before rendering or opening.
- Website iframes are sandboxed without the `allow-same-origin` + `allow-scripts` combination.

Incognito mode means dropstream does not use local dropstream persistence while enabled. It strips the room hash, avoids recents/scenes/settings/theme writes, skips BroadcastChannel room sync, and clears existing `dropstream:*` localStorage entries when enabled. The `dropstream:*` keys are the internal storage namespace; keep them until a deliberate migration is planned.

---

## Contributors

| Role | Profile |
|------|---------|
| Main Contributor | [@turdpusher360](https://github.com/turdpusher360) |
| Contributor | [@DevCraftXCoder](https://github.com/DevCraftXCoder) |
