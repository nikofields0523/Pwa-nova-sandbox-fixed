NOVA SANDBOX

1. Extract this ZIP.
2. Upload the CONTENTS of the nova-sandbox folder to Cloudflare Pages (or another HTTPS static host).
3. Open the HTTPS site in Chrome on Android and choose Install app.
4. Tap MODS to import a folder containing mod.js, or select a .js file.

Example mod.js:
addElement("pink_dust", { name: "Pink Dust", color: "#ff55aa", behavior: "powder" });

Behaviors: powder, liquid, gas, solid.
Mods run in a sandboxed iframe with network access blocked by a restrictive CSP. Only import code you trust.
World saves are stored in this browser's local storage. The browser asks you to choose files/folders; the app does not receive unrestricted device storage access.
This is an original lightweight pixel-particle sandbox prototype, not a full Sandboxels clone.
