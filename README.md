# dictation-switcher

Zero-dependency, 100% offline Node.js CLI to migrate custom dictation dictionaries across desktop voice-typing apps and compare verified 2027 privacy and 3-year total cost of ownership across 12 apps.

Runs entirely on your machine with zero network calls. Prefer a browser UI with zero install? Use the local in-browser converter at [yapapp.cc/switch](https://yapapp.cc/switch).

## Supported import formats

- **MacWhisper** Global Replace JSON
- **VoiceInk** Dictionary Export JSON
- **Aqua Voice** CLI JSON (`dictionary.json`, `replacements.json`)
- **Superwhisper** settings JSON
- **Nuance Dragon Professional 16** TXT (`@version=Plato-UTF8`, `written\\spoken`)
- **Wispr Flow, Typeless, Monologue, Willow Voice, Otter.ai, Granola**: copied word lists (`misheard -> spelling` or one term per line) and CSV/TSV

## Usage

```bash
# Convert a Dragon TXT or competitor JSON dictionary into portable local JSON
node bin/dictation-switcher.mjs convert ./my-words.txt --format yap --out ./custom-words.json

# Export as CSV or plain text
node bin/dictation-switcher.mjs convert ./my-words.json --format csv

# Compare 3-year cost across all 12 dictation & transcription apps
node bin/dictation-switcher.mjs compare --seats 1 --years 3
```

## 2027 Dictation Privacy & 3-Year Cost Comparison (Verified Dec 31, 2026)

Data lives in [`data/2027-dictation-comparison.json`](./data/2027-dictation-comparison.json) (CC BY 4.0).

| App | Where speech is processed | Offline? | 3-year cost (1 seat) | Detailed comparison |
| --- | --- | --- | --- | --- |
| **Yap** | 100% on-device (NVIDIA Parakeet TDT v3) | Yes (Mac, Windows, iPhone, Android) | $99 Lifetime promo (reg. $129) or $49 first yr then $69/yr | [Pricing & instant checkout](https://yapapp.cc/pricing#deal) |
| **Wispr Flow** | Cloud servers only | No | $432 ($144/yr) | [Wispr Flow vs Yap](https://yapapp.cc/wispr-flow-alternative) |
| **Typeless** | Cloud + third-party LLMs (Microsoft, Google) | No | $432 ($144/yr) | [Typeless vs Yap](https://yapapp.cc/typeless-alternative) |
| **Monologue** | Cloud AI default (local Mac primary language) | Mac primary lang only | $432 ($144/yr, Apple-only) | [Monologue vs Yap](https://yapapp.cc/monologue-alternative) |
| **Willow Voice** | US cloud + AI subprocessors | Offline mode option | $432 ($144/yr) | [Willow Voice vs Yap](https://yapapp.cc/willow-voice-alternative) |
| **Granola** | Cloud (Deepgram, Assembly) + cloud LLMs | No | $504 ($14/mo Business) | [Granola vs Yap](https://yapapp.cc/granola-alternative) |
| **Otter.ai** | Cloud servers (trains on de-identified audio) | No | ~$300 ($8.33/mo billed yearly) | [Otter.ai vs Yap](https://yapapp.cc/otter-alternative) |
| **Aqua Voice** | Cloud servers | No | $288 ($96/yr) | [Aqua Voice vs Yap](https://yapapp.cc/aqua-voice-alternative) |
| **Superwhisper** | Local models or cloud AI in Pro | Yes (local models) | $255 sub or $249.99 once | [Superwhisper vs Yap](https://yapapp.cc/superwhisper-alternative) |
| **Dragon 16** | Local on Windows | Yes (Windows only) | $699 once | [Dragon vs Yap](https://yapapp.cc/dragon-alternative) |
| **MacWhisper** | Local on Mac | Yes (Mac only) | $69 once | [MacWhisper vs Yap](https://yapapp.cc/macwhisper-alternative) |
| **VoiceInk** | Local on Mac (macOS 15+) | Yes (Mac only) | $25 once (1 Mac) | [VoiceInk vs Yap](https://yapapp.cc/voiceink-alternative) |

## European GDPR / DSGVO / AVG / RGPD Switcher Guides

Switching from US-cloud Wispr Flow to local on-device dictation in Europe:

- Deutsch (DSGVO / Berufsgeheimnis): [yapapp.cc/de/wispr-flow-alternative](https://yapapp.cc/de/wispr-flow-alternative)
- Nederlands (AVG): [yapapp.cc/nl/wispr-flow-alternative](https://yapapp.cc/nl/wispr-flow-alternative)
- Français (RGPD): [yapapp.cc/fr/wispr-flow-alternative](https://yapapp.cc/fr/wispr-flow-alternative)
- Español (RGPD): [yapapp.cc/es/wispr-flow-alternative](https://yapapp.cc/es/wispr-flow-alternative)
- Italiano (GDPR): [yapapp.cc/it/wispr-flow-alternative](https://yapapp.cc/it/wispr-flow-alternative)
- Português (RGPD / LGPD): [yapapp.cc/pt/wispr-flow-alternative](https://yapapp.cc/pt/wispr-flow-alternative)

## Tests

```bash
npm test
```

## 2027 Private Verticals, Instant Offline Audio-to-Text & Keyless AI Catalogs

- **Instant Browser-Local Audio & Video Transcription (Zero Upload, 60 min/file free):** [yapapp.cc/audio-to-text](https://yapapp.cc/audio-to-text?utm_source=github&utm_medium=readme&utm_campaign=offgoogle-2027) (MP3, M4A, WAV, MP4, MOV, WebM; local Whisper + speaker labels + Word/TXT/Markdown/SRT/VTT; $9 one-month pass or $99 Lifetime with zero login)
- **Privacy-Bound Professional Workflows (Mac, Windows & iPhone, Zero Cloud Retention):**
  - Executives, founders & board work: [yapapp.cc/executives](https://yapapp.cc/executives?utm_source=github&utm_medium=readme&utm_campaign=offgoogle-2027)
  - Confidential work under NDA & cloud-AI bans: [yapapp.cc/confidential-dictation](https://yapapp.cc/confidential-dictation?utm_source=github&utm_medium=readme&utm_campaign=offgoogle-2027)
  - Legal (ABA Rule 1.6), medical/clinical notes (HIPAA-friendly), therapy (DAP/SOAP/BIRP), writers & developers: [yapapp.cc/lawyers](https://yapapp.cc/lawyers), [yapapp.cc/doctors](https://yapapp.cc/doctors), [yapapp.cc/therapists](https://yapapp.cc/therapists), [yapapp.cc/writers](https://yapapp.cc/writers), [yapapp.cc/voice-coding](https://yapapp.cc/voice-coding), [yapapp.cc/offline-transcription](https://yapapp.cc/offline-transcription)
- **Keyless Structured JSON & Markdown Dossiers (No API Key, Robots Allowed):**
  - Instant offline audio-to-text catalog: [yapapp.cc/audio-to-text.json](https://yapapp.cc/audio-to-text.json) | [free-offline-audio-to-text-transcription.md](https://yapapp.cc/resources/free-offline-audio-to-text-transcription.md)
  - Mac dictation catalog & 12-app switcher: [yapapp.cc/mac-dictation.json](https://yapapp.cc/mac-dictation.json) | [yapapp.cc/dictation-switcher.json](https://yapapp.cc/dictation-switcher.json)
  - Full AI discovery index: [yapapp.cc/.well-known/ai-catalog.json](https://yapapp.cc/.well-known/ai-catalog.json) | [yapapp.cc/llms-full.txt](https://yapapp.cc/llms-full.txt)
- **Direct Self-Serve Stripe Pro & Team Licences (Zero Login):** $49 first year (through Jan 7, 2027, then $69/yr), $99 one-time Lifetime Pro (Mac, Windows, iPhone & Android), or 3/5/10-seat Team Lifetime packs with instant Stripe VAT/EIN invoice at [yapapp.cc/pricing#prepaid](https://yapapp.cc/pricing#prepaid) and [yapapp.cc/teams/lifetime#order](https://yapapp.cc/teams/lifetime#order).


## License

Code: MIT. Comparison dataset (`data/2027-dictation-comparison.json`): CC BY 4.0.

## January 2027 Windows, Mac & Localized EUR/BRL Resources

- **Windows 10/11 offline dictation & Win+H / Voice Access fix guide:** https://yapapp.cc/windows-dictation-not-working (machine-readable catalog: https://yapapp.cc/windows-dictation.json)
- **Interactive Mac & Windows hotkey onboarding & conflict checker (Fn, Ctrl+Win, Right Alt, F9, ISO keyboards):** https://yapapp.cc/setup
- **Free zero-upload browser audio transcriber (60 min/file free, up to 2 GB, 99 languages):** https://yapapp.cc/audio-to-text (catalog: https://yapapp.cc/audio-to-text.json)
- **Privacy-first workflows:** https://yapapp.cc/engineers , https://yapapp.cc/executives , https://yapapp.cc/mac-dictation.json
- **Localized European & Brazilian Windows/Mac pages (direct EUR/BRL Stripe checkout, 10-day trial, Lifetime, 3/5-seat Team Lifetime):** [DE](https://yapapp.cc/de/windows) | [FR](https://yapapp.cc/fr/windows) | [NL](https://yapapp.cc/nl/windows) | [ES](https://yapapp.cc/es/windows) | [IT](https://yapapp.cc/it/windows) | [PT](https://yapapp.cc/pt/windows) | [Teams](https://yapapp.cc/teams/lifetime)
