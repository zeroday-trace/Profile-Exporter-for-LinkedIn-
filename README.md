<div align="center">

<img src="extension/icons/icon128.png" width="96" alt="Profile Exporter for LinkedIn icon">

# Profile Exporter for LinkedIn™

**Export LinkedIn candidate profiles to a clean CSV file. Built for recruiters.**

[Privacy Policy (EN)](https://zeroday-trace.github.io/Profile-Exporter-for-LinkedIn/privacy-policy-en.html) ·
[Privacybeleid (NL)](https://zeroday-trace.github.io/Profile-Exporter-for-LinkedIn/privacy-policy.html)

</div>

---

## Features

- One-click export of the LinkedIn profile you are viewing
- Collected fields: name, job title, location, company, connections, profile URL, timestamp
- Choose which fields end up in the CSV
- Excel-friendly CSV download, with a built-in guide for opening it correctly
- Interface in **Dutch, English, French and German**
- No tracking, no analytics, no own server: data stays in your browser

## Free vs. Pro

| Plan | Exports per day | Price |
|------|-----------------|-------|
| Free | 3 | €0 |
| Pro (Lifetime Deal) | Unlimited | €39.99 one-time |

The daily counter resets every calendar day. Payments are handled by [ExtensionPay](https://extensionpay.com) and Stripe.

## Usage

1. Open a LinkedIn profile (`linkedin.com/in/...`).
2. Click the extension icon.
3. Press the export button. The profile appears in the list.
4. Press the download button to get your CSV.

## Install from source

1. Clone or download this repo.
2. Open `chrome://extensions/` and enable **Developer mode**.
3. Click **Load unpacked** and select the `extension/` folder.

## Repository layout

```
.
├── extension/               Chrome extension (Manifest V3), this is what gets published
│   ├── manifest.json
│   ├── background.js        Service worker: ExtensionPay init + daily reset
│   ├── popup.html / popup.js  UI, scraping, CSV export, i18n, freemium logic
│   ├── ExtPay.js            ExtensionPay library (third party)
│   └── icons/
├── index.html               Landing page for GitHub Pages
├── privacy-policy.html      Privacy policy (Dutch)
├── privacy-policy-en.html   Privacy policy (English)
├── LICENSE
└── README.md
```

## Privacy

See the privacy policy ([EN](privacy-policy-en.html) / [NL](privacy-policy.html)). In short: profile data is stored only in `chrome.storage.local`; the only external service is ExtensionPay (licence check and payments).

## Development notes

- **ExtensionPay ID** is set in `extension/background.js`.
- **LinkedIn selectors** change from time to time. If fields come back as "Unknown", update the selector lists in `scrapeLinkedInProfile()` in `extension/popup.js` (first non-empty match wins).
- **Publishing:** zip the *contents* of `extension/` (so `manifest.json` is at the root of the zip) and upload it in the [Chrome Web Store dashboard](https://chrome.google.com/webstore/devconsole). Use the GitHub Pages URL of the privacy policy in the "Privacy policy" field. Bump `version` in `manifest.json` for every update.

## Disclaimer

LinkedIn is a trademark of LinkedIn Corporation. This extension is not affiliated with or endorsed by LinkedIn. Using automated tools on LinkedIn may conflict with LinkedIn's terms of service, and you are responsible for handling exported personal data in line with the GDPR.

## License

[MIT](LICENSE). `extension/ExtPay.js` is a third-party library and is subject to its own license.

---

<details>
<summary>🇳🇱 Korte uitleg in het Nederlands</summary>

Chrome-extensie waarmee je LinkedIn-profielen die je zelf opent exporteert naar CSV. Gratis: 3 exports per dag. Pro (eenmalig €39,99): onbeperkt. Alle data blijft lokaal in je browser. Installeren vanaf de broncode: `chrome://extensions` → ontwikkelaarsmodus → "Uitgepakte extensie laden" → map `extension/`.

</details>
