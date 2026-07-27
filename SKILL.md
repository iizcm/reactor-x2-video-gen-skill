---
name: reactor-x2-video-gen
description: Generate short promo videos from a still NFT image using Reactor's X2 real-time video-to-video model via API (not the dashboard GUI). Use when the user wants to automate Reactor X2 video generation, animate a still image/character, or build a script that streams an image in and records the edited output. Covers the confirmed API endpoint, SDK flow, the still-image repaint trick, and the critical headless-recording pitfall.
---

# Reactor X2 Video Generation (API/automation)

Generate a short (5-10s) animated video from a still image using Reactor's **X2** model.
X2 = real-time video-to-video: you publish a `source` track (webcam / clip / still image),
give an edit prompt (+ optional reference image to anchor a character), and it streams back
`main_video`.

## Key facts
- **API key**: starts `rk_`. Mint a short-lived JWT server-side — NEVER ship the `rk_` key to the browser.
- **Token endpoint**: `POST https://api.reactor.inc/tokens` with header `Reactor-API-Key: <rk_key>`.
  Returns `{ "jwt": "...", "expires_at": <unix> }`. (Other `/account`, `/recordings` endpoints 404 — not public.)
- **Docs**: `https://docs.reactor.inc/model-api-reference/x2/overview` (Overview / Schema / Prompt guide / Tutorial).
- **SDK**: `@reactor-models/x2` (npm). In a headless browser page context, import via `https://esm.sh/@reactor-models/x2`
  (local `/node_modules` path does NOT resolve inside `page.evaluate`).
- **Pricing**: ~$6/hour = **17 credits/second**. A clean 8s run ≈ 150 credits. The user started with 50k credits.
- **Recordings tab** only stores server-side captures from the *Playground* UI, and only for 24h. API-stream
  generations do NOT appear there — you must capture the stream yourself.

## Correct flow (inside a browser page, after `x2.connect(jwt)`)
1. Wait for `statusChanged === 'ready'` (do NOT publishSource before ready — it silently no-ops).
2. Still image source: draw image to a `<canvas>`, then
   `const track = canvas.captureStream(24).getVideoTracks()[0]; track.contentHint='detail';`
   **CRITICAL**: `captureStream` only emits when the canvas repaints. Keep repainting on an interval:
   `const repaint = setInterval(()=>ctx.drawImage(img,0,0), 1000/24);` (without this the source is a frozen/empty frame).
3. Reference image (anchors "the character" in the prompt):
   `const blob = await (await fetch(dataURL)).blob(); const ref = await x2.uploadFile(blob); await x2.setReferenceImage({ reference_image: ref });`
4. `await x2.publishSource(track);`
5. `await x2.setPrompt({ prompt: "..." });` — generation auto-starts once a non-empty prompt exists AND frames are arriving.
   No explicit "start" command.

## PITFALL — headless recording (cost 500 credits to learn)
`new MediaRecorder(mainVideoTrack, {mimeType:'video/webm'})` in **headless Chromium does NOT capture
WebRTC remote tracks** — it writes only the 110-byte webm header (0 frames). Do NOT rely on MediaRecorder
for the output track.

**Working capture method (canvas-capture trick):**
```
x2.on('trackReceived', async (name, track, stream) => {
  if (name !== 'main_video') return;
  const v = document.createElement('video'); v.muted = true; v.srcObject = stream; await v.play();
  const c = document.createElement('canvas'); c.width = 1024; c.height = 1024;
  const cx = c.getContext('2d');
  const frames = []; const target = 240; // 10s @ 24fps
  const grab = () => {
    if (v.videoWidth) { cx.drawImage(v, 0, 0, c.width, c.height); frames.push(c.toDataURL('image/jpeg', 0.85)); }
    if (frames.length < target) requestAnimationFrame(grab);
    else { clearInterval(repaint); window.__frames = frames; recResolve(); }
  };
  requestAnimationFrame(grab);
});
```
Then in Node: write each `frames[i]` (strip `data:image/jpeg;base64,`) to `/root/robin_frames/f%04d.jpg`,
then `ffmpeg -y -framerate 24 -i f%04d.jpg -c:v libx264 -pix_fmt yuv420p -crf 23 out.mp4`.

## Environment notes
- Run on VPS `134.199.170.183` (RackNerd). SSH key `/c/Users/Asus/.ssh/id_ed25519` (PC) → root@VPS.
- `REACTOR_API_KEY` lives in `/root/.hermes/.env` on VPS (do NOT store the literal key in memory/Hermes notes).
- Deps on VPS: `npm i playwright @reactor-models/x2 @reactor-team/js-sdk` in `/root`. Launch chromium headless with
  `args:['--no-sandbox','--use-fake-ui-for-media-stream','--use-fake-device-for-media-stream','--autoplay-policy=no-user-gesture-required']`.
- `page.evaluate` accepts ONLY ONE argument — wrap params in an object `{ imgB64, prompt, jwt }`.
- Dashboard login is via GitHub (account `iizcm`, email `cecepizzudin@gmail.com`); session cookie name is
  `__session_<random>` (a Clerk JWT). Browser `document.cookie=` is blocked by CSP, so dashboard automation
  needs CDP/cookie injection, not JS.

## Good promo prompts for a glowing green jellyfish NFT ("MINT NOW" vibe)
- "Glowing green jellyfish rises from darkness, neon text MINT NOW materializes, cosmic particles swirl, pulsing energy, 8 second loop"
- "Jellyfish swims across screen leaving glowing trail that forms MINT NOW text, cosmic dust, cinematic zoom, 8 second seamless loop"
- "Robin Jellyfish spins and glows, MINT LIVE stamp appears with shimmer, starfield background, premium feel, 8 second loop"

## Verification
- A successful run produces an MP4 > 5KB at `/root/robin_video.mp4` (not 110 bytes).
- If output is 110 bytes → MediaRecorder was used on the remote track; switch to the canvas-capture trick above.
