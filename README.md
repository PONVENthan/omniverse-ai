# OmniVerse AI — v0.1
A local-first mobile-friendly Progressive Web App (PWA). No API keys, paid subscriptions or build tools are required for the browser-model option. This is a prototype, not a hosted service or a native APK.

## Publish on GitHub Pages (phone or computer)
1. Extract this ZIP. Create a public repository named `omniverse-ai` at https://github.com/new (use the web browser; desktop site mode can help on a phone). Only upload the project files, not private data.
2. On the repository, choose Add file > Upload files. Upload the contents of the extracted project at the repository root: index.html, manifest.webmanifest, sw.js, icon.svg, icon-192.png, icon-512.png, README.md. Commit changes to main.
3. Open Settings > Pages. Choose Deploy from a branch, main, /(root), and Save. GitHub will show the published HTTPS URL once the site is deployed.
4. Open that URL in Chrome. Connect AI > Free on-device AI > SmolLM2 360M > Load / connect model. Use Wi-Fi; initial downloads can be hundreds of MB or larger. WebGPU, sufficient memory and compatible GPU features are required. If it fails, try another supported browser/device/model.
5. Chrome menu > Add to Home screen / Install app. The installed PWA uses the same website; app-store publication is not included.

Official Pages guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
WebLLM documentation: https://webllm.mlc.ai/docs/user/get_started.html

## Local test on a computer
In this folder run `python -m http.server 8000`, then visit http://localhost:8000. The interface can also be opened as an HTML file for preview, but the AI engine and installation need a supported secure context and network access for initial downloads.

## Features and limitations
- Chat, three selectable browser model options, task-based system prompts, local conversation storage, text attachment, export, light/dark theme, voice input and reading where supported, HTML preview with a sandbox, installable PWA shell.
- Auto route chooses a specialist prompt, not a different model or multiple agents. Image/video tools generate text prompts, not media. Research does not browse the internet. App/website tools generate text/code; only HTML can be previewed here. No cloud synchronization or user accounts. Small models can be inaccurate.
- A custom OpenAI-compatible gateway may be connected if you operate one and its CORS policy allows your site. The endpoint must accept POST chat completions, model, messages, max_tokens and stream=false. No direct provider keys should be stored in this client; keep provider credentials server-side, authenticate and rate-limit a real public gateway. Respect provider eligibility, licenses and terms. A remote gateway receives your messages, including attachments you approve.
- The PWA caches its app shell; offline model inference depends on browser caching and compatible hardware. Voice recognition may use a browser speech service. Chats are stored unencrypted in local browser storage; don't enter secrets. To clear chat history, clear this site's browser data (also removes model caches/settings). No usage fee is charged by this code; connectivity, storage, remote compute and provider costs can vary.
- Tested: JS syntax and Chromium mobile UI, mock gateway exchange, task routing, mock storage write and sandbox preview. Real WebLLM downloads, generation, actual Android hardware and PWA install not tested here. Hosting not yet deployed.
