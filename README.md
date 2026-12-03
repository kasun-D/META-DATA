# Adobe Stock Metadata Generator

Free, browser-only tool that creates **Adobe Stock CSV metadata** (Filename, Title, Keywords, Category, Releases) for your images and vectors, using your own **Gemini** API key. No server, no install, no GPU.

**Formats:** JPG, JPEG, PNG, SVG, EPS, AI, PDF

## Use it
1. Open the GitHub Pages link of this repo (Settings > Pages), or open `index.html` through any static host.
2. Get a free Gemini key at https://aistudio.google.com and paste it into the page.
3. Drop your files, click **Generate metadata**, edit anything you like, then **Download Adobe CSV**.
4. Upload that CSV on the Adobe Stock contributor portal.

Tips: use the **Hint** box for the whole batch (for example "business roadmap infographic vector"). On the free Gemini tier keep parallel = 1 and delay 4-6 seconds.

## Privacy
- Everything runs in your browser. Your API key is stored only in your browser's localStorage.
- Only a small preview image (max 1024 px) of each file is sent to Google Gemini (or xAI) for analysis. Original files are never uploaded.
- EPS/AI files are drawn locally by Ghostscript compiled to WebAssembly, loaded from jsDelivr (`@jspawn/ghostscript-wasm`).

## Notes
- Grok (xAI) is included but browsers may block direct calls to its API (CORS). Gemini is the reliable choice.
- Titles are capped at 200 characters, keywords at 49, categories are forced to a valid Adobe number (1-21).
- Adobe's CSV has no AI-disclosure column: tick "Created using generative AI tools" on the upload page when it applies.
- Always review the generated metadata before uploading.

## License
MIT for this project. Ghostscript is a separate project licensed under AGPL; it is loaded from a CDN and not bundled here.
