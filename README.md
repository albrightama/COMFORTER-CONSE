# Comforter Praise Band Flyer Personaliser

A static, mobile-friendly flyer personalisation website based on the supplied master flyer.

## Features
- Choose a photo from a phone gallery or computer.
- Drag the photo in the preview to reposition it and use the zoom slider to crop.
- Add a full name, greeting/message and optional extra detail.
- Preview changes live.
- Download a high-resolution PNG or JPG (1024 × 1536).
- Use the device share sheet where supported.
- Photo processing happens locally in the browser; no photo upload/server is required.

## Master artwork and editable areas
The supplied flyer is included at `assets/master-flyer.png`. The editor overlays the user's portrait and personal text only in the clear upper blue area above the MUSIC CONCERT title. All original flyer pixels outside those overlays are retained.

The photo frame and text positions are configured near the top of `app.js` (`photoBox` and `textArea`) if you want to adjust the reserved blank area.

## Run locally
Open `index.html` in a modern browser. For best results, serve the folder using any static web server.

## Publish on GitHub Pages
1. Create a public or private GitHub repository.
2. Upload the contents of this folder to the repository root (the `index.html` file must be at the root).
3. Go to **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. Use the published Pages URL as the shared personalisation link.

No backend, build step, or API key is needed.
