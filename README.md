# CyberSathi Nepal
A privacy-first, Nepal-focused cybersecurity education and screening prototype.

## Development
This portable source package serves the static website from the project root.
Start a local server from the repository root:
```powershell
python -m http.server 8000 --bind 127.0.0.1
```
Then open http://localhost:8000. Python's built-in web server is for local development only.

No API keys, npm packages or accounts are needed for the browser tools.
Run detector tests with Node.js 22 or newer:
```
node --test tests/*.test.mjs
```

## Design and scope
- Editorial public-information layout with white space, readable type, restrained red accent, local photography and straightforward navigation. Photograph credits and CC BY-SA license are included in assets/credits.txt.
- Local rule-based SMS/message, call transcript, OTP and text content screening.
- No live call interception, automated SMS reading, caller-ID reputation lookup, image classification or confirmed diagnosis.
- Test scores are heuristic prioritisation, not calibrated probabilities.
- Preserve privacy: never paste real authentication codes, credentials or private identifying material.

The existing cyber law, incident-response lab, safety toolkit, checklist, learning challenge and reporting draft remain included.

## Interactive edition — 13 pages

The five specialist pages extend the existing eight sections. Navigation uses hash-based routes so every page works on the same static host.

- 3D network studio: a custom Canvas perspective projection, drag and keyboard rotation, four fictional situations, animated traffic paths, pause and reset. No real network scanning or attack traffic.
- Scam library: eight fictional examples, filter by topic, CSS 3D phone view, reveal warning signs, and prefill the local communication analyser.
- Privacy centre: six hypothetical permission choices with explanations and a downloadable review checklist.
- Family and school safety: six discussion actions, a downloadable agreement and a classroom exercise.
- Digital wellbeing: four content-safety guidance paths and official reporting links.

The second stylesheet, interactive.css, contains the additional design and motion. New code is separated into studio.js, cases.js, privacy.js and people.js. All new features work locally without third-party libraries or runtime network calls. The studio respects reduced-motion preferences and offers a manual pause. Educational sources are linked within the relevant pages.


## Live detection edition

The existing 13 pages are retained. Two new routes are available: Live Detection and its paired sender. The homepage includes an animated, perspective-rendered 3D shield with actual scores for fictional example messages. Animation can be paused, the shield can be rotated using a pointer or arrow keys, and reduced-motion preferences are respected.

### Hackathon demonstration (two tabs)
1. Open the site, choose Live detection and type a redacted example. The score and indicators update automatically after a short input debounce.
2. Under Incoming event monitor, click Start pairing and Open sender in new tab. Keep the first tab open.
3. In the sender tab, enter a fictional scam, select the type and optional sender context, and send. Click or switch to the first tab to see the new event, risk score and explanation. The sender receives an acknowledgement after processing.
4. Alternatively click Replay fictional stream to feed eight clearly labelled examples into the same engine. Stop the replay at any time. Inspect individual events or export the summary CSV.
5. Stop pairing and clear the monitor when finished. No message bodies are included in the summary export.

### Implementation and limitations
- live-engine.js validates a bounded text event and invokes the shared explainable rule engine. scan-worker.js performs screening in a module Web Worker, with a synchronous local fallback if workers are unavailable.
- live.js debounces input and rejects stale results; pairs tabs with a randomly generated local session code through BroadcastChannel, validates packets, caps the in-memory log to 40 recent results, supports cancellation and acknowledges processed events. The session is browser- and origin-local; it is not a secure authenticated messaging service, and it does not work between different devices or browser profiles.
- The demo does not ingest real telecom traffic. There is no phone permission, carrier integration, call-number reputation database, email-provider login, or image classifier. A genuine automatic incoming SMS/call solution would require an authorized native integration or provider API and consent.
- New lexical and URL features include QR prompts, changed contact details, sideload requests, numerical IP destinations, encoded domain labels, shortened links, user-information syntax and executable file paths. No link is visited or fetched; a URL pattern is not proof of a malicious site.
- 28 automated tests cover the detector and event validation, URL cues, replay samples, and score compatibility. Run using Node.js 22+ with the test command above.
- All functionality is local and offline after the files load. The website includes external reference links that require internet if visited. Never share actual OTPs, passwords, personal details or private imagery. The rule-based heuristic may miss scams and flag benign material; context and human verification remain essential.

Technical reference: https://developer.mozilla.org/en-US/docs/Web/API/BroadcastChannel

## Bilingual machine learning — version 6

The ML spam lab trains genuine supervised logistic regression on word/character TF-IDF; the exported weights run offline in the browser. English, Devanagari Nepali and Latin-script Romanized Nepali examples are included. Live and manual screening show both model output and independent safety-rule risk. The ML lab includes an uncertainty safeguard, feature contributions, language evaluation and confusion matrix. Read ml/README.md for the training and evaluation methodology. The fixed fictional test set contains 72 separate examples; 66 were correctly classified (91.7%). This is not a real-world benchmark.

Run the web app with the local server command above. To retrain: `python -m pip install -r ml/requirements.txt`, then `python ml/train.py`. The checked-in model is ready to use without Python training or any dependencies. Use Node 22+ to run all 37 tests, including Python-to-JavaScript parity across all 72 held-out examples.

Android companion sources and a conventional Android Studio project are in android/. The separately supplied signed APK contains a single offline page with the same detection logic and model. See android/README.md: no emulator/device test was possible and no automatic SMS/call interception is implemented. The app is not the complete website, but supports the bilingual live spam/OTP/credential/content screening demo offline.


