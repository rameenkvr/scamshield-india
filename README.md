# ScamShield India — v1.3

**Think before you click.** A free, open-source, privacy-first educational web app for digital scam awareness in India.

## Interface preview

![ScamShield India desktop interface](docs/preview.png)

Version 1.3 introduces a custom teal visual identity, responsive landing area, shield illustration, icon-based checker navigation and a clearer emergency help panel. The existing detection and privacy behavior is unchanged.

## Problem

Digital fraud can exploit urgency, impersonation, requests for sensitive information and misleading links. ScamShield India aims to help users recognise common warning signs and find official reporting channels before taking action. It complements, rather than replaces, existing government and banking services.

## Features

- Image tab with local preview, editable screenshot text extraction using Tesseract.js (English plus Hindi, Malayalam or Tamil), and manual reverse-image search links to Google Lens and TinEye.
- Message and URL warning-sign checks with explanations (English and limited Hindi, Malayalam and Tamil keyword coverage).
- English, Hindi, Malayalam and Tamil interface and scam-awareness library.
- Direct access to the national cybercrime helpline (1930), cybercrime.gov.in and Sanchar Saathi / Chakshu.
- Mobile-responsive, keyboard-accessible interface with no accounts, backend, paid APIs or analytics added by the app.
- Message and URL inputs are processed in the browser; suspicious URLs are parsed, never opened or fetched. OCR runs in the browser but downloads third-party scripts, WebAssembly and language models on first use. Reverse-image search is optional and external: users manually upload images, subject to the external service’s privacy policy. Hosting and CDN providers may retain access logs.

## Run locally

Open `index.html` in a browser with all source files in the same directory. Alternatively:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser.

## Tests

With Node.js 18+ installed, run:

```bash
node --test tests/rules.test.js
```

The tests cover rule matching, Hindi, Malayalam, Tamil and mixed-language examples, URL parsing and invalid input. They do not establish real-world accuracy or security certification.

## Deploy free with GitHub Pages

1. Create a public GitHub repository named `scamshield-india`.
2. Upload the contents of this folder (not the enclosing folder) to the `main` branch.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, then `main` and `/ (root)`; save.
5. After deployment succeeds, copy the published link from Settings → Pages. It normally looks like `https://YOUR-USERNAME.github.io/scamshield-india/`.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Architecture

```text
Browser UI (index.html + style.css)
  └── app.js + locales.js + image.js (interface, four languages, optional browser OCR and results)
      └── rules.js (pure local regex / URL parsing functions)
          └── tests/rules.test.js (Node test suite)
```

## Important limitations

This is a rule-based educational MVP, **not an AI/ML model**, malware scanner, fraud verdict, threat-intelligence database, or official service. Legitimate messages can trigger warnings and fraudulent messages can evade them. No flags does not mean safe. URL checks examine structure only, not content or destination reputation; HTTPS does not establish trust. Hindi, Malayalam and Tamil keyword coverage is limited, and translations have not been professionally reviewed. No user impact or real-world detection accuracy has been measured. Never paste actual OTPs, passwords, account numbers or other personal information. Report financial fraud immediately to 1930 and your bank; do not delay reporting to use this tool.

## Image checking

Choose **Image**, select a PNG/JPG/WebP screenshot up to 10 MB, choose its text language and click **Extract text**. Review and correct the extracted text, or type it manually, before selecting **Analyze warning signs**. OCR is optional and needs an internet connection to load Tesseract.js 6.0.1 and its OCR assets. It does not identify visual manipulation, QR contents or image authenticity. To search for matching images, open Google Lens or TinEye and manually upload a non-private image. No automatic upload or search results integration is included.

Browser testing covered the image UI, mock OCR success and failure, four languages and responsive layout. Live OCR downloads and real recognition accuracy were not tested in the network-restricted development environment.

- OCR: https://github.com/naptha/tesseract.js
- Google Lens instructions: https://support.google.com/websearch/answer/1325808
- TinEye: https://tineye.com/

## Roadmap

- Validate translations with native speakers; expand detection coverage and add further Indian languages.
- Build a consent-based, anonymised and legally sourced dataset; measure precision, recall, false negatives and performance across languages before introducing any ML model.
- Conduct accessibility and usability testing with representative users.
- Add optional offline installation, subject to testing.

## Sources

- RBI public fraud awareness: https://www.rbi.org.in/scripts/FS_PressRelease.aspx?prid=53185
- National Cyber Crime Reporting Portal: https://cybercrime.gov.in/
- Sanchar Saathi: https://sancharsaathi.gov.in/
- PIB on Chakshu: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2240592&lang=2&reg=3
- PIB digital fraud awareness: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2301973&lang=2&reg=48

Independent educational project; no government, banking or law enforcement affiliation. Review the proposed MIT license before publishing. Contributions and responsible bug reports are welcome.
