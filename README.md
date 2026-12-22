# Swalih & Fidha — Wedding Invitation

Interactive single-page wedding invitation for **Swalih & Fidha** (Saturday, 26 December 2026 — Royal Plaza Auditorium, Kuzhikkadan, Pandallur).

## Included Files
- `index.html` — Complete self-contained wedding invitation website (interactive wax-seal envelope, floral hero, live countdown, Google Maps embed & directions, `.ics` calendar download, timeline, blessings, and light Web Audio background music).
- `.nojekyll` — Ensures clean static hosting on GitHub Pages if enabled.

## Option 1: Direct Upload to Cloudflare Pages (Fastest)
1. Open the Cloudflare Dashboard -> **Workers & Pages** -> **Create** -> **Pages** -> **Upload assets**.
2. Enter a project name (e.g., `swalih-fidha-wedding`).
3. Drag and drop this `.zip` file directly into the upload box and click **Deploy site**.

## Option 2: Publish via GitHub + Cloudflare Pages
1. Extract this `.zip` file.
2. Create a new repository on GitHub and upload `index.html`, `.nojekyll`, and `README.md`.
3. In Cloudflare Dashboard -> **Workers & Pages** -> **Create** -> **Pages** -> **Connect to Git**.
4. Select your repository, leave **Framework preset** as `None`, leave **Build command** and **Build output directory** blank (or `/`), and click **Save and Deploy**.

## Optional: Use Your Own MP3 Music
1. Add your audio file as `music.mp3` in the same folder as `index.html`.
2. Open `index.html` and uncomment the `<audio id="customMusic" src="music.mp3" loop preload="auto"></audio>` line near the top of `<body>`.
