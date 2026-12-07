# ScamShield India

**Think before you click.**

A free, open-source, multilingual web application for recognising digital scam warning signs and finding reliable reporting resources in India.

[![Tests](https://github.com/rameenkvr/scamshield-india/actions/workflows/test.yml/badge.svg)](https://github.com/rameenkvr/scamshield-india/actions/workflows/test.yml)
[![Release](https://img.shields.io/badge/release-v1.3.0%20pre--release-146456)](https://github.com/rameenkvr/scamshield-india/releases/tag/v1.3.0)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**[Open the live application](https://rameenkvr.github.io/scamshield-india/)** · [Release notes](https://github.com/rameenkvr/scamshield-india/releases/tag/v1.3.0) · [Report an issue](https://github.com/rameenkvr/scamshield-india/issues)

![ScamShield India desktop interface showing the checker and emergency assistance panel](docs/preview.png)

## Overview

Digital scams often exploit urgency, trust and unfamiliarity with online services. A message claiming that a bank account will be blocked, a job offer demanding an advance fee, or a suspicious link requesting an OTP can put people under pressure to act before verifying the request.

ScamShield India was created to make the first step of checking suspicious content simpler and more accessible. The application highlights potential warning signs, explains why they deserve attention and directs users to official reporting channels.

The project is intended for everyday internet users, including students, families, small business owners and people who prefer to access digital safety information in regional languages. It is an independent educational initiative, not a replacement for official cybercrime services or professional security tools.

## Contents

- [Features](#features)
- [How to use](#how-to-use)
- [Language support](#language-support)
- [Detection methodology](#detection-methodology)
- [System architecture](#system-architecture)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Local development](#local-development)
- [Testing and quality assurance](#testing-and-quality-assurance)
- [Privacy and limitations](#privacy-and-limitations)
- [Cybercrime reporting](#cybercrime-reporting)
- [Contributing and roadmap](#contributing-and-roadmap)

## Features

| Module | Functionality |
| --- | --- |
| Message checker | Screens suspicious SMS, chat messages and email text for common scam indicators. |
| Website link checker | Parses HTTP/HTTPS links and highlights potentially misleading URL characteristics without visiting their destinations. |
| Screenshot checker | Previews selected images and extracts editable text using browser-based optical character recognition (OCR). |
| Reverse-image search | Provides optional links to Google Lens and TinEye for manual image searches. |
| Multilingual interface | Supports English, Hindi, Malayalam and Tamil, including translated warnings and safety guidance. |
| Awareness library | Explains six common scam categories relevant to everyday digital transactions. |
| Emergency assistance | Provides the 1930 helpline and links to official cybercrime reporting channels. |
| Responsive layout | Supports desktop and mobile browsing without account registration. |

## How to use

### 1. Check a suspicious message

1. Open the [live application](https://rameenkvr.github.io/scamshield-india/) and select **Message**.
2. Remove private information from the message before pasting it.
3. Select **Analyze warning signs**.
4. Review the detected indicators and their explanations.
5. Verify unexpected requests through independent, official contact details.

For example, the synthetic message below contains several warning signs:

> Account blocked. Click the link and enter OTP to update KYC.

The checker highlights sensitive credentials, pressure, a link request and account verification language. These indicators suggest caution; they do not establish that the message is fraudulent.

### 2. Check a website link

Select **Website link**, paste a URL as text and select **Analyze warning signs**. The application parses the actual hostname and examines the link's structure. It does not fetch the URL, follow redirects or inspect the destination's contents.

For example, `http://kyc-update.example.invalid/login` demonstrates an unencrypted HTTP link and a hostname containing verification-related words. The reserved `.invalid` domain is used here for safe demonstration.

### 3. Check a screenshot

1. Select **Image** and choose a PNG, JPEG or WebP image up to 10 MB.
2. Select the language of the text in the screenshot.
3. Select **Extract text** to load the OCR software and recognise the text.
4. Review or correct the extracted text in the editable field.
5. Select **Analyze warning signs** to apply the same message rules.

OCR requires an internet connection to download software and language models. If extraction fails, enter the relevant text manually. Text extraction is not an image authenticity test.

### 4. Search for matching images

The Image tab also provides links to Google Lens and TinEye. Open either service and manually upload a non-private image to look for previous appearances or visual matches. ScamShield does not automatically send images to these services or retrieve their search results.

### 5. Learn and get help

The awareness library covers UPI and QR scams, fake KYC messages, digital arrest scams, fake job offers, remote access scams, and lottery or investment scams. The help section offers next steps for suspected fraud, transferred money or exposed credentials.

## Language support

| Language | Interface and guidance | Message rules | OCR selection |
| --- | --- | --- | --- |
| English | Supported | Supported | English |
| Hindi (हिन्दी) | Supported | Keyword coverage | Hindi + English |
| Malayalam (മലയാളം) | Supported | Keyword coverage | Malayalam + English |
| Tamil (தமிழ்) | Supported | Keyword coverage | Tamil + English |

The interface language can be changed using the navigation selector. Detection patterns cover selected terms in all four languages and can flag some mixed-language messages. Regional-language coverage is not exhaustive, and native-speaker review is needed.

## Detection methodology

### Message analysis

The rule engine normalises text using Unicode NFKC, trims whitespace and evaluates a set of regular expressions. Each matching category produces a warning with an explanation. The engine does not assign a fraud probability or use a trained classifier.

| Category | Examples of warning signs |
| --- | --- |
| Credentials | OTP, PIN, CVV or password mentions |
| Pressure | Urgent requests, threats, account suspension or arrest language |
| Links | Requests to click or open links |
| Verification | KYC or account verification requests |
| Rewards | Lottery prizes, gifts or guaranteed returns |
| Payments | Registration fees, deposits or advance payments |
| Remote access | Screen sharing, remote access or APK installation requests |

### URL analysis

The link checker uses JavaScript's native URL parser and accepts HTTP/HTTPS website links. If a scheme is omitted, it attempts parsing with HTTPS. Its eight warning categories include:

- Unencrypted HTTP.
- Embedded username or password in a URL.
- An IP address used as the hostname.
- Internationalised domain encoding (Punycode).
- Known link-shortening domains.
- A large number of domain levels.
- Login, reward or verification-related words in the hostname.
- APK file link patterns.

These characteristics may also appear in legitimate links. HTTPS alone does not establish trust, and a result with no listed warnings does not mean the destination is safe.

### Result interpretation

The application displays the number of matched categories and explains each warning. It returns a separate message for invalid or empty inputs. No result is a definitive safety verdict; independent verification remains essential.

## System architecture

ScamShield India uses a static, client-side architecture. It does not require a custom server, database, API key or user account.

```mermaid
flowchart TD
    U[User] --> UI[Browser interface]
    UI --> M[Message input]
    UI --> L[Website link input]
    UI --> I[Screenshot input]
    I --> O[Optional browser OCR]
    O --> M
    M --> R[Message pattern matching]
    L --> P[URL parsing and checks]
    R --> E[Explainable warning signs]
    P --> E
    E --> H[Safety guidance and reporting resources]
    I -. Optional external search .-> X[Google Lens or TinEye]
```

The image extraction component loads Tesseract.js on demand. The application processes the recognised text through the existing message rules, rather than using a separate image classification model.

## Technology stack

| Technology | Role |
| --- | --- |
| HTML5 | Semantic page structure, forms and navigation |
| CSS3 | Responsive layout, visual design and interface states |
| Vanilla JavaScript | Event handling, language switching and results |
| Regular expressions | Multilingual text warning-sign matching |
| JavaScript URL API | Link parsing and structural analysis |
| Tesseract.js 6.0.1 | Optional browser-based screenshot text extraction |
| Node.js test runner | Automated unit tests for detection rules |
| GitHub Actions | Continuous integration on pushes and pull requests |
| GitHub Pages | Public static website hosting |
| MIT License | Open-source software licensing |

## Repository structure

```text
scamshield-india/
├── .github/
│   └── workflows/
│       └── test.yml          # Automated rule tests
├── docs/
│   └── preview.png           # Website preview
├── tests/
│   └── rules.test.js         # Node.js test suite
├── .gitignore
├── .nojekyll                 # Static GitHub Pages publishing
├── index.html                # Website structure
├── style.css                 # Responsive visual styling
├── app.js                    # UI logic and results
├── locales.js                # Regional language translations
├── image.js                  # Image preview and OCR integration
├── rules.js                  # Message and URL analysis engine
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
└── README.md
```

## Local development

### Prerequisites

A modern browser is sufficient to run the core application. Git is useful for cloning the project, Python is optional for serving it locally, and Node.js 18 or later is required to run the rule tests.

```bash
git clone https://github.com/rameenkvr/scamshield-india.git
cd scamshield-india
```

Open `index.html` directly, or run a local HTTP server:

```bash
python -m http.server 8000
```

Visit `http://localhost:8000/` in your browser. No npm installation, backend configuration or API credentials are required for the core checker. Optional OCR downloads its dependencies at runtime.

### Deployment

The project is hosted at [rameenkvr.github.io/scamshield-india](https://rameenkvr.github.io/scamshield-india/) using GitHub Pages. For a fork, enable **Settings → Pages → Deploy from a branch → main → / (root)**. The static entry point is `index.html`.

## Testing and quality assurance

Run the existing unit tests from the repository root:

```bash
node --test tests/rules.test.js
```

The suite contains 20 tests covering English, Hindi, Malayalam, Tamil and mixed-language examples, neutral messages, empty input, URL parsing, HTTP, misleading hostname structures, shortened links and other URL conditions.

GitHub Actions executes the suite using Node.js 22 on pushes and pull requests. View the [workflow history](https://github.com/rameenkvr/scamshield-india/actions/workflows/test.yml) for the latest results.

The tests verify the implemented rules against selected examples. They do not measure real-world detection accuracy, certify security or exercise live OCR recognition. Manual testing should also cover language switching, keyboard navigation, responsive layouts, image selection, text extraction and reporting links.

## Privacy and limitations

### Privacy by design

Message and URL checks take place locally in the browser without opening suspicious destinations. The application has no backend, account registration or analytics added by the app. The image preview and OCR integration operate in the browser.

Optional OCR downloads third-party scripts, WebAssembly and language models, and hosting or CDN providers may retain access logs. Reverse-image search is external and subject to the selected service's privacy policy. Never submit sensitive screenshots to external search services.

### Known limitations

- Pattern matching can miss unfamiliar scams and incorrectly flag legitimate messages.
- There is no live threat-intelligence database, reputation lookup or malware scanner.
- URL structure checks do not inspect destination content or follow redirects.
- OCR can misread text and does not verify image authenticity, detect manipulation or decode QR codes.
- Regional-language keyword coverage and translations require further validation.
- Real-world precision, recall and false-negative rates have not been measured.
- Live OCR recognition has not been independently benchmarked.

Do not enter real OTPs, passwords, bank details, identity numbers or other sensitive personal information. The application is an educational aid, not an official fraud verdict or guarantee of safety.

## Cybercrime reporting

**If you have lost money to cyber fraud, contact your bank or payment provider immediately through official channels and call 1930.** Do not delay reporting to use this checker.

| Resource | Purpose |
| --- | --- |
| [National Cyber Crime Reporting Portal](https://cybercrime.gov.in/) | Official cybercrime reporting |
| [Sanchar Saathi / Chakshu](https://sancharsaathi.gov.in/) | Reporting suspected fraudulent communications |
| [Reserve Bank of India](https://www.rbi.org.in/) | Official banking information and fraud awareness resources |

Preserve transaction details and relevant evidence privately. If credentials were exposed, contact the affected service through official channels and change compromised passwords from a trusted device.

## Contributing and roadmap

Contributions are welcome, especially translation corrections, accessibility improvements, rule tests and reproducible bug reports. Read [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md) before submitting changes or vulnerability reports.

Planned improvements include:

- Native-speaker review and broader Indian language coverage.
- Evaluation using consent-based, anonymised and legally sourced data.
- Measurement of precision, recall and false negatives across languages.
- Improved accessibility and more extensive OCR and browser testing.
- Evaluation of machine learning classifiers as a future enhancement, subject to suitable data and validation.

## Project background and credits

ScamShield India is maintained by [Rameen KV](https://github.com/rameenkvr). It was developed with AI-assisted tools as an independent social-impact initiative following participation in the Project Vega 26 Hackathon. The current project is a post-hackathon development, not a claim of a completed hackathon submission or award-winning entry.

The current public pre-release is [v1.3.0](https://github.com/rameenkvr/scamshield-india/releases/tag/v1.3.0).

## License

Distributed under the [MIT License](LICENSE). The OCR integration uses [Tesseract.js](https://github.com/naptha/tesseract.js).

ScamShield India is not affiliated with the Government of India, any bank or law enforcement agency.

---

**Check before you trust. Verify before you act.**
