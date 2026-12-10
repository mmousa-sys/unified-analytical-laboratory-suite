## 🛠️ Development

Compress the embedded apps with Node.js:

```sh
node tools/compress-apps.mjs Lab_Technician_Suite_Offline.html
```

The top-bar language selector sends `{ type: "uals:setLang", lang }` to the active embedded app with `postMessage`. Apps may also expose `setLang(lang)` or `setLanguage(lang)`, or provide a `#langSelect` control for the suite to update.

The 3D guide supports Arabic and English; selecting German uses its English interface. HPLC retains its existing language behavior.

The essential-oil GC-MS resources include the supplied SOP v4.0 at `gcms-essential-oil-sop-v4.html` and its editable oven/KRI simulator at `gcms-method-simulator.html`. Both pages provide Arabic, English, and German guidance; the published SOP text remains in English.

The site also includes the supplied measurement uncertainty calculator v12.0.0 and Chemistry Lab Technician Assistant versions 12.1.0 and 12.2.0 as standalone HTML tools. They are linked from the multilingual home-page toolkit and available from the `suite.html` application navigation. The two assistant versions are kept separate.

The online `suite.html` and portable `Lab_Technician_Suite_Offline.html` now follow the supplied 20 November 2026 UALS edition. It embeds all eight modules, including the uncertainty calculator and both Chemistry Lab Technician Assistant versions. The offline ZIP retains the related presentation PDFs and overview video alongside the updated HTML application.
