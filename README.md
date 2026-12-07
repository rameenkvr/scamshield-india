# ScamShield India

**Think before you click.**

ScamShield India is an independent, open-source web application that helps people recognise common digital scam warning signs and find official reporting resources in India. It is free to use and does not require an account.

[Report a bug or suggest an improvement](https://github.com/rameenkvr/scamshield-india/issues)

![ScamShield India desktop interface](docs/preview.png)

## Features

| Feature | Description |
| --- | --- |
| Message checker | Identifies common warning signs in suspicious SMS, emails and chat messages. |
| URL checker | Examines link structure without visiting the destination. |
| Screenshot checker | Extracts editable text using browser-based Tesseract.js OCR. |
| Reverse-image search | Links to Google Lens and TinEye for optional manual searches. |
| Languages | English, Hindi, Malayalam and Tamil interface with limited multilingual detection rules. |
| Reporting | Directs users to official Indian cybercrime reporting resources. |

## Getting started

Open `index.html` in a browser, or clone the repository and start a local server:

```bash
git clone https://github.com/rameenkvr/scamshield-india.git
cd scamshield-india
python -m http.server 8000
```

Visit http://localhost:8000. To publish the website, enable GitHub Pages from the `main` branch and repository root in Settings → Pages.

## Technology and architecture

HTML, CSS and vanilla JavaScript power the interface. The rule-based engine uses multilingual keyword patterns and URL parsing; it is not a trained ML model.

```text
index.html       Application interface
style.css        Responsive styling
app.js           Application logic
locales.js       Language translations
image.js         Image preview and optional OCR
rules.js         Message and URL rules
tests/           Automated rule tests
docs/            Interface preview
.github/         Continuous integration workflow
```

Run the automated tests with Node.js 18 or later:

```bash
node --test tests/rules.test.js
```

## Privacy and limitations

Message and URL checks run locally in the browser without opening or fetching suspicious links. The app includes no accounts, backend or analytics. Optional OCR downloads third-party software and language models over the internet and processes the image locally. Reverse-image search requires manual upload to an external service subject to its privacy policy. Hosting and CDN providers may retain access logs.

This is an educational warning-sign checker, not a fraud verdict, malware scanner or official government service. Legitimate messages may trigger warnings, and scams may escape detection. No warning signs does not mean safe. URL checks do not verify reputation or destination content. OCR cannot establish image authenticity, detect manipulation or read QR codes. Never enter real OTPs, passwords, account numbers or private information.

Sample rule tests do not establish real-world detection accuracy. Regional translations require native-speaker review, and live OCR recognition still needs internet-enabled testing.

## If you suspect fraud

For financial cyber fraud, contact your bank and call **1930** immediately. Do not delay reporting to use this tool.

- [National Cyber Crime Reporting Portal](https://cybercrime.gov.in/)
- [Sanchar Saathi / Chakshu](https://sancharsaathi.gov.in/)

## Contributing

Feedback, translation corrections, accessibility improvements and reproducible bug reports are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## Roadmap

- Review translations and expand regional language coverage.
- Evaluate rules using consent-based, anonymised and legally sourced data.
- Measure precision, recall and false negatives before introducing ML.
- Improve accessibility and test live OCR across browsers.

## Credits and license

Maintained by [Rameen KV](https://github.com/rameenkvr). Developed with AI-assisted tools as an independent social-impact project following hackathon participation, not a completed hackathon submission.

Licensed under the [MIT License](LICENSE). OCR integration uses [Tesseract.js](https://github.com/naptha/tesseract.js). This project is not affiliated with any bank, government agency or law enforcement organisation.
