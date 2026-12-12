# STAY — Build Prompt (calibrated version)

Use this prompt with any AI builder or hand it to a developer. Attach `video/stay-web-810x1440.mp4` (or your original master) and the `stills/` folder. It is your original brief, updated with everything verified while building the working version: real video timestamps, the dial logic, layout rules and the typography system.

---

## Prompt

Build **STAY**, a fully functional, mobile-first, immersive hotel booking web app. Tagline: **"Check in before you check in."**

Guests virtually enter their exact hotel room, explore it, see the balcony view at any hour of the day, customize their stay and complete a simulated reservation that ends with a 3D digital key. This is not a hotel website, landing page or static mockup: it is a cinematic, interactive product built around the supplied video, which is the only visual asset. Never replace it with stock footage or invented imagery.

### Creative direction

Awwwards-level interaction design, Apple Vision Pro spatial UI, luxury Italian editorial layout, cinematic architectural visualization, premium glassmorphism. Expensive, refined, quiet. One design language throughout. No template layouts, card grids, neon, gradients for decoration, or large opaque panels covering the scene.

### Design system

- **Colours:** background #171E19 · deep olive #28352C · secondary olive #52634D · warm ivory #F5F0E7 · champagne gold #DCC99F · muted text #A8B1A5.
- **Type:** Cormorant Garamond (400/500/600 + italic) for headings, Manrope (variable) for interface. Self-host the fonts.
  - Display 40–48px / 0.95, title 32px / 1.02, body 14px / 1.6, caption 12px, eyebrow 10.5px uppercase with 0.24em tracking.
  - **Use lining numerals on the serif** (`font-variant-numeric: lining-nums`). Cormorant's default old-style figures make "304" read as "3o4".
  - `text-wrap: balance` on headings, `pretty` on paragraphs. Give text over bright sky a soft dark scrim plus a subtle shadow.
- **Surfaces:** translucent glass (olive gradient at ~60% opacity, 22px backdrop blur), 1px champagne hairline borders at ~22% opacity, 28–30px radii, pill buttons, minimal line icons (Lucide), refined shadows.
- **Primary button:** champagne gradient (#ECE0C2 → #DCC99F → #CDB783), dark text #1B231D, 52px tall.
- **Motion:** spring-based (Framer Motion), blur-to-sharp reveals, no random bounce. Support `prefers-reduced-motion`.
- 44px minimum touch targets, visible champagne focus rings.

### Hotel data (fictional)

Villa Serena, Amalfi Coast, Italy. Room 304, Panoramic Sea View Suite: 42 m², king bed, private balcony, panoramic Mediterranean view, max 2 guests, complimentary Wi-Fi, optional breakfast, €189/night.

### Video timeline (calibrated: put all of this in one editable config file)

The supplied video is 17.77s, 30fps, portrait 9:16.

| Segment | Start → end (s) | Content |
| --- | --- | --- |
| arrival | 0.00 → 2.00 | Sea surf pulls back to reveal the floating miniature island villa. Play on load, then hold at 2.00 |
| enterRoom | 2.00 → 9.00 | Roof lifts, floors separate, Room 304 glows, camera flies inside, room becomes full scale. Hold at 9.00 |
| toBalcony | 9.00 → 10.55 | Camera glides to the balcony doors |
| dayToNight | 10.55 → 13.15 | Time-lapse: **scrubbed only by the dial, never auto-played as a clip** |
| exitRoom | 15.40 → 17.70 | Camera leaves the room. Use it for the Back button from the room |

**The time-lapse isn't linear and isn't in clock order.** It runs midday → afternoon → golden hour → (hard cut at 11.93s) night → pre-dawn → sunrise → morning. Map the dial through these keyframes, interpolating linearly between neighbours:

| Clock | Video time | Note |
| --- | --- | --- |
| 12:00 Midday | 10.55 | |
| 16:00 Afternoon | 11.05 | |
| 18:30 Golden hour | 11.45 | |
| 19:45 | 11.88 | Last sunset frame before the cut |
| 20:00 Blue hour | 11.95 | First frame after the cut: deep blue sky, town lights |
| 23:00 Night | 12.03 | Darkest frame |
| 04:30 | 12.30 | Pre-dawn glow |
| 06:00 Sunrise | 12.50 | |
| 09:00 Morning | 13.15 | |

Read clockwise from 12:00 on a 24-hour dial, the footage plays forwards. The only gap is **09:00 → 12:00**, which the footage never shows. Bridge it by holding the video on 13.15s and crossfading a still of the 10.55s frame (`stills/time-of-day/12-00-midday.jpg`) over it between roughly 30% and 72% of that span. When the dial leaves the gap, keep the still visible until the video's `seeked` event fires, so there's no flash.

**Encoding:** re-encode to H.264 (HEVC doesn't play in most browsers), with a keyframe on every frame between 10.2 and 13.6s and every 6 frames elsewhere, so scrubbing is smooth on mobile Safari:

```
ffmpeg -i master.mov -an -vf "scale=810:1440:flags=lanczos,format=yuv420p" -c:v libx264 -profile:v high -preset slow -crf 26 -force_key_frames "expr:if(between(t,10.2,13.6),1,eq(mod(n,6),0))" -sc_threshold 0 -movflags +faststart stay.mp4
```

Use **one persistent `<video>` element** (muted, playsInline, preload auto, no native controls, poster) and an imperative controller that:

- plays a segment and pauses exactly on its end frame;
- can cancel a segment in flight;
- scrubs with at most one pending seek, so dragging stays responsive.

### Layout

- **Phones** (width/height ≤ 0.68): the video covers the screen.
- **Wider screens:** show the video as a full-height portrait "stage" with feathered edges, over a blurred live mirror of the frame (a tiny canvas redrawn from the video). Panels float in the side gutters when they are 300px or wider.
- Use 100dvh and iOS safe-area insets throughout.
- Anchor hotspots with normalized video coordinates, converted through the rendered video rectangle.

### Screens and state machine

`MINIATURE_ROOM → ENTERING_ROOM → ROOM_EXPLORATION → ENTERING_BALCONY → TIME_EXPLORATION → CUSTOMIZE_STAY → BOOKING_REVIEW → BOOKING_CONFIRMATION → DIGITAL_KEY → (Explore again) MINIATURE_ROOM`

1. **Miniature room:** opens directly on the held miniature villa, with no homepage.
   - Floating header: STAY wordmark, back button (hidden when there's nothing to go back to), "Room 304" pill, sound toggle.
   - Glass info panel: Room 304 / Panoramic Sea View Suite / €189 per night / 42 m² · King bed · Private balcony / **Enter your room**.
   - A breathing ring at the villa's ground-floor arch (normalized x 0.52, y 0.455) also enters.
   - On tap: champagne ripple from the tap point, panel blurs out, play `enterRoom`. Keep the UI hidden except a thin progress line, and show captions synced to the camera: 2.6s "Villa Serena", 4.6s "Three floors, one view", 6.6s "Room 304".
2. **Enter the room:** label "You're inside Room 304". Four glowing, breathing hotspots on the 9.00s frame:
   - bed (0.80, 0.64)
   - balcony (0.49, 0.43)
   - interior amenities (0.20, 0.47)
   - room details (0.47, 0.72)
   
   Each opens a compact glass panel beside it, closable by button or Escape. Don't imply free 3D navigation.
3. **Balcony:** the balcony panel and a bottom CTA both read **Explore your view**. Play `toBalcony`, then show "Amalfi Coast, Italy" with "A view worth waking up for." Keep the sea and horizon clear and start the ocean ambience.
4. **Time travel (signature):** heading "Your view. *Your time.*" with "Experience every hour before you arrive."
   - Luxury-watch 24-hour dial: 00 at top, 12 at bottom, 96 fine radial ticks, champagne indicator with glow, orbiting sun/moon icon, faint daylight and night arcs, preset dots, large serif time in the centre, play/pause button inside.
   - Drag clockwise or counter-clockwise using unwrapped angle accumulation, and snap magnetically to presets within 28 minutes.
   - Previous/next preset buttons and arrow keys provide alternatives to dragging.
   - Light haptics and a tick sound on each hour. The interface accent tints with the hour.
   - Play advances about 1.6 clock hours per second.
5. **Customize:** spring bottom sheet over the live view (side panel on desktop), titled "Make it yours."
   - Range calendar where past dates, zero nights and stays over 21 nights can't be picked.
   - Guests stepper capped at 2.
   - Breakfast segmented control: room only, or +€24 per guest per night.
   - Extras toggles: airport transfer €65, welcome flowers €35, late checkout €45.
   - Animated rolling total, and a Review button.
6. **Review:** floating glass panel listing hotel, room, dates, nights and guests, breakfast, each extra, room subtotal (nights × €189), extras subtotal and total, plus an optional "Name on your key" field.
   - **Reserve this room**: the button morphs into a spinner ("Holding Room 304… / Confirming your dates… / Preparing your key…"), then draws a checkmark.
   - Secondary action: **Edit your stay**.
   - State plainly that it's a demo: no payment details and no real reservation.
7. **Digital key:** the scene darkens to olive. A CSS 3D card with a perspective wrapper emerges spinning and settles front-on:
   - matte olive face with grain, gold metallic gradient edge, seven stacked edge layers for thickness;
   - embossed STAY, Villa Serena, Room 304, guest, check-in, check-out;
   - back face with the fictional reference `VS-304-XXXXXX`;
   - specular sheen that follows the rotation, soft floor shadow;
   - tilts toward the cursor on desktop; touch drag rotates it and it settles on the nearest face; tap flips it.
   
   **Put opacity and scale on the wrapper, not the 3D element**, or browsers flatten it. Text: "Your stay begins *here.*" / "Your room is reserved in this interactive demo." Buttons: **View reservation** (opens a details panel) and **Explore again** (fades out and replays the arrival).

### Sound

Off on every visit until the guest enables it. Synthesize everything with the Web Audio API: enter whoosh, panel chime, hotspot tone, dial ticks, confirmation chord, booked arpeggio, key shimmer, and low-passed brown-noise ocean with a slow swell on the balcony.

### Tech

React + TypeScript + Vite + Tailwind CSS + Framer Motion + Lucide.

- Code-split customize, review and key, and prefetch them on the balcony.
- Save the draft and reservation to localStorage, wrapped in try/catch.
- Loading veil with buffer progress that never traps the user (9s timeout).
- Still-frame fallbacks with a notice if the video fails.
- Relative Vite base. Cloudflare Pages: build `npm run build`, output `dist`.
- Run, build and test the whole journey on iPhone-size and desktop viewports with zero console errors. Every button must work.

---

## What's in this pack

| Folder | Contents |
| --- | --- |
| `video/` | `stay-web-810x1440.mp4`: the web-ready H.264 encode used by the app (10 MB, scrub-optimized) |
| `stills/time-of-day/` | Full-resolution 1080×1920 frames for all 7 dial presets, taken at the calibrated timestamps |
| `stills/key-moments/` | Full-resolution frames: sea opening, miniature villa, villa opening, Room 304 glow, interior, balcony, leaving |
| `brand/` | STAY wordmark (SVG + 2400×1260 PNG, usable as a social or OG image), 1024 px app icon, favicon, `design-tokens.json` |
| `screenshots/` | Final UI: 15 mobile (iPhone 14 size, @2x) and 8 desktop (1440×900), for a case study, Behance or Instagram |
| `original-brief.txt` | Your original brief, unchanged |

All hotel information is fictional demonstration data. The stills come from your supplied video.
