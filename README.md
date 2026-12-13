# Fable — Your moments, kept close

Fable is a personal, browser-based photo gallery for collecting, organizing and revisiting your photos. It is built with **HTML, CSS and vanilla JavaScript**, with local-first storage and a password-protected Private Vault.

<p align="center">
  <a href="https://imagegallery-sable.vercel.app/"><strong>Open the live demo →</strong></a>
</p>

## What you can do with Fable

- **Build a photo library** — Upload multiple images or drag and drop them into the gallery.
- **Keep photos on your device** — Uploaded images are stored in IndexedDB and remain available in the same browser after refresh.
- **Organize with albums** — Create named albums and add photos to collections.
- **Save favourites** — Keep selected photos close in a dedicated view.
- **Recover deleted photos** — Move photos to Recently Deleted, restore them, or permanently delete them. Items in the trash are retained for up to 30 days.
- **Use the Private Vault** — Move photos into a password-protected vault. Photo data is encrypted with **AES-GCM (256-bit)**; the key is derived from the password using **PBKDF2 with SHA-256 (310,000 iterations)**.
- **Find photos faster** — Search by filename or album and sort by date or name.
- **Browse your way** — Switch between grid and list layouts, open the full-screen viewer, inspect photo details and start a slideshow.
- **Revisit memories** — “On this day” finds photos added on the same calendar date in earlier years.
- **Add place labels** — Attach your own location labels to photos; Fable does not guess their location.
- **Explore smart collections** — Group photos using filenames, albums and image dimensions.
- **Check for similar images** — The duplicate finder compares small image previews and reports possible visual matches.
- **Make it yours** — Choose light or dark appearance and use the responsive layout on desktop, tablet and mobile.

## Tech stack

| Technology | How it is used |
| --- | --- |
| HTML5 | Page structure and accessible interface elements |
| CSS3 | Layout, responsive styling, themes and transitions |
| Vanilla JavaScript | Gallery features, interactions and application logic |
| IndexedDB | Stores uploaded photo data and encrypted vault records in the browser |
| Local Storage | Stores lightweight preferences and gallery metadata |
| Web Crypto API | Derives the vault key and encrypts/decrypts private photo data |
| File API & Drag and Drop API | Imports images from the user's device |
| Canvas API | Creates image-preview hashes for similarity checks |

Fable is a frontend-only project. It does not require a separate application backend or frontend framework.

## Run locally

1. Clone this repository:

   ```bash
   git clone https://github.com/imsomya22092005-bot/CodeAlpha_Fable.git
   ```

2. Open the project folder:

   ```bash
   cd CodeAlpha_Fable
   ```

3. Start the site with the **Live Server** extension in VS Code, or serve the folder from a local development server.

   You can also open `index.html` directly for basic browsing. A secure context such as HTTPS or localhost is recommended for browser cryptography features.

## Project structure

```text
CodeAlpha_Fable/
├── index.html   # Gallery interface and page structure
├── style.css    # Styling, themes and responsive layouts
├── script.js    # Gallery logic, interactions and browser storage
├── favicon.svg  # Fable browser icon
└── README.md    # Project documentation
```

## Storage & privacy

Fable is designed around local browser storage:

- Photos you upload are saved in IndexedDB on the browser and device you used. They are not uploaded to a Fable application server.
- Albums, favourites, theme preference and other lightweight settings are stored in Local Storage.
- Your library is **not cloud storage** and does not automatically sync across browsers or devices.
- Clearing this site's browser data, removing the browser profile, or losing access to the device may permanently remove locally stored photos and settings. Keep separate backups of important images.
- The Private Vault uses a password-derived encryption key. **Your vault password is not stored and cannot be reset or recovered.** If you forget it, the encrypted vault photos cannot be decrypted.
- The starter gallery includes sample photos hosted by Unsplash. These examples are separate from photos you upload yourself.

## A few implementation notes

- Smart collections use available file information such as names, albums and image dimensions; they do not use AI image recognition.
- Duplicate finder identifies *possible* visual matches from image previews. It is not a guaranteed exact-duplicate detector.
- Place labels are entered by the user; Fable does not access GPS data to infer a photo's location.
- Recently Deleted items are retained for up to 30 days.

## Links

- **Live demo:** https://imagegallery-sable.vercel.app/
- **Source code:** https://github.com/imsomya22092005-bot/CodeAlpha_Fable

---

Built by **Somya Saloni** with HTML, CSS and JavaScript.
