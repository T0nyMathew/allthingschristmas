# Rapunzel with Short Hair — An Interactive Christmas Experience

A completely static, single-page fairytale Christmas website inspired by floating golden lanterns, quiet winter magic, and a touch of *Pride and Prejudice* wit. Built with plain HTML, CSS, vanilla JavaScript, and local artwork — zero frameworks, zero external fonts, zero CDNs, and zero tracking scripts.

---

## Project Structure

```
rapunzel-christmas/
├── index.html                  # Main website page & inline interactive SVG scene
├── README.md                   # This guide
├── favicon.svg                 # Browser tab lantern icon
├── preview.png                 # 1200×630 WhatsApp / Open Graph social share preview
├── css/
│   ├── main.css                # Brand palette variables, typography, HUD, reduced motion
│   ├── invitation.css          # Sealed envelope & wax seal opening sequence
│   ├── christmas-world.css     # Sky, moon, hills, floating lanterns, tree & RGB lights
│   ├── gift-box.css            # 3D perspective gift box, bow drag, unfolding walls & poster
│   ├── mailbox.css             # Decorated mailbox & emerging letter stage
│   ├── letter.css              # Scrollable heirloom parchment letter & decorative rails
│   └── responsive.css          # iPhone 16 portrait/landscape, tablet & desktop tuning
├── js/
│   ├── posters.js              # Maps the 3 gifts to poster files + PNG export helper
│   ├── letter.js               # Editable LETTER_CONFIG + scroll unroll controller
│   ├── music.js                # Optional Web Audio fairytale music-box (OFF by default)
│   ├── invitation.js           # Envelope tap → golden bloom → world reveal
│   ├── gift-boxes.js           # Pointer Events bow drag, tap fallback & unwrap animation
│   ├── mailbox.js              # Mailbox flag, door, glow & letter emergence
│   └── app.js                  # Floating lanterns, snow canvas & progress HUD
└── assets/
    ├── posters/
    │   ├── poster-1.jpg        # Gift 1 (Champagne Gold) placeholder — replace with yours
    │   ├── poster-2.jpg        # Gift 2 (Burgundy Red) placeholder — replace with yours
    │   └── poster-3.jpg        # Gift 3 (Royal Purple) placeholder — replace with yours
    ├── illustrations/
    │   ├── holly-corner.svg    # Parchment letter corner filigree & holly berries
    │   ├── lantern.svg         # Floating golden sky lantern & letter closing emblem
    │   ├── snowflake.svg       # Delicate winter snowflake ornament
    │   └── wax-seal.svg        # Embossed gold wax seal medallion
    ├── textures/
    │   └── parchment-noise.svg # Seamless local paper grain texture
    └── audio/
        └── README.txt          # Notes for optional custom MP3 audio
```

---

## Quick Start: Upload to GitHub Pages

1. Create a new **public** GitHub repository (for example, `rapunzel-christmas`).
2. Extract `rapunzel-christmas.zip` on your computer.
3. Upload the **contents** of the `rapunzel-christmas/` folder (`index.html`, `preview.png`, `favicon.svg`, `css/`, `js/`, `assets/`) straight into the root of your repository (so `index.html` is at the top level, not nested inside another folder).
4. In GitHub, open **Settings → Pages**.
5. Under **Build and deployment → Source**, choose **Deploy from a branch**.
6. Select branch **`main`** (or `master`) and folder **`/ (root)`**, then click **Save**.
7. Wait 1–2 minutes. Your live link will be:
   `https://YOUR_GITHUB_USERNAME.github.io/YOUR_REPO_NAME/`

---

## Replace the Three Poster Placeholders

No code edits are required. Just upload your own portrait JPG posters into `assets/posters/` using the **exact same filenames**:

| Gift Box | Replace File | Recommended Format |
|---|---|---|
| Gift 1 (Champagne Gold) | `assets/posters/poster-1.jpg` | Portrait JPG (e.g. 1080×1440 / 3:4 or 4:5) |
| Gift 2 (Burgundy Red) | `assets/posters/poster-2.jpg` | Portrait JPG |
| Gift 3 (Royal Purple) | `assets/posters/poster-3.jpg` | Portrait JPG |

- Posters display with `object-fit: contain` so nothing is cropped or distorted.
- If a file is missing, the site displays a clean fallback card showing the missing file path.
- If a browser briefly shows an old cached poster after you replace it, refresh the page (or clear site cache).

---

## Edit the Christmas Letter

Open `js/letter.js` and edit the `window.LETTER_CONFIG` object at the very top:

- `eyebrow` — small date header above the title
- `title` — main parchment heading
- `paragraphs` — array of paragraph strings (add, remove, or edit freely)
- `signOff` — closing phrase (`"With warmth,"`)
- `signature` — handwritten-style name (`"Tony"`)
- `ornamentNote` — small footer caption below the lantern

---

## Edit WhatsApp / Social Preview Metadata

WhatsApp requires an **absolute HTTPS URL** for `og:image`. Before sharing the link:

1. Open `index.html` in GitHub's web editor (or any text editor).
2. Find the two placeholder values:
   - `YOUR_GITHUB_USERNAME`
   - `YOUR_REPO_NAME`
3. Replace them in `og:url`, `og:image`, and `twitter:image` so they point to your actual live URL, e.g.:
   `https://alex-example.github.io/rapunzel-christmas/preview.png`
4. Commit and wait a minute for GitHub Pages to redeploy.
   *(Tip: WhatsApp caches link previews. If you tested the link before editing `og:image`, add `?v=2` at the end when sharing or test with a fresh message.)*

---

## Optional Background Music

- Music is **OFF by default** and starts **only** when the recipient taps **Music: Off** in the top-right corner.
- By default, `js/music.js` synthesizes a gentle fairytale music-box lullaby locally with the Web Audio API (no downloads required).
- To use your own properly licensed MP3 track instead, place it at `assets/audio/christmas-theme.mp3` and set `CUSTOM_AUDIO_URL = "assets/audio/christmas-theme.mp3"` near the top of `js/music.js`.

---

## Saving Posters on iPhone Safari

- Tapping **Save Poster (PNG)** converts the displayed poster to PNG via `<canvas>`.
- On iPhone Safari, where Web Share with files is supported, the native **Share Sheet** opens so she can tap **Save Image** (Photos) or **Save to Files**.
- Where automatic PNG download is restricted (such as opening `index.html` directly via `file://`), use **Open Full Image** or **press and hold** the poster to save it manually.

---

## Privacy Note

This site contains no analytics, no cookies, no third-party embeds, and transmits no user data. Progress dots (opened gifts and read letter) stay locally in temporary `sessionStorage`. Note that because GitHub Pages hosts public repositories on the public web, anyone who has the URL can view the page and read the letter.
