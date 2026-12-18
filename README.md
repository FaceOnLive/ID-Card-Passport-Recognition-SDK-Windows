<!-- faceonlive-brand:start -->
<p align="center">
  <a href="https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/faceonlive-banner.svg" alt="FaceOnLive" width="288" height="100"></a>
</p>

<p align="center">
<a href="https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/buttons/docs.svg" alt="Read the docs" width="137" height="28"></a>&nbsp;
<a href="https://huggingface.co/FaceOnLive"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/buttons/demos.svg" alt="Try live demos" width="142" height="28"></a>&nbsp;
<a href="https://faceonlive.com/contacts/?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/buttons/evaluation.svg" alt="Request evaluation" width="152" height="28"></a>
<br>
<a href="https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows" title="FaceOnLive website"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/faceonlive.svg" alt="FaceOnLive website" width="24" height="24"></a>&ensp;
<a href="mailto:contact@faceonlive.com" title="Email FaceOnLive"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/email.svg" alt="Email FaceOnLive" width="24" height="24"></a>&ensp;
<a href="https://www.linkedin.com/company/faceonlive-sdk/" title="FaceOnLive on LinkedIn"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/linkedin.svg" alt="FaceOnLive on LinkedIn" width="24" height="24"></a>&ensp;
<a href="https://x.com/face_on_live" title="FaceOnLive on X"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/x.svg" alt="FaceOnLive on X" width="24" height="24"></a>&ensp;
<a href="https://huggingface.co/FaceOnLive" title="FaceOnLive on Hugging Face"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/huggingface.svg" alt="FaceOnLive on Hugging Face" width="24" height="24"></a>
<br>
<a href="https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/agent-solutions-badge.png" alt="Agent Solutions" width="168" height="23" align="absmiddle"></a>&nbsp;
Self-hosted identity checks for AI agents via MCP and REST.
</p>

<p align="center"><sub><b>ID card, passport and driver license recognition for Windows: OCR, MRZ reading and ID document liveness detection. On-premise / on-device, fully offline. FaceOnLive.</b></sub></p>

> Part of the [FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows) on-premises identity verification suite · [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows) · [ID-Card-Passport-Recognition-SDK-Windows on GitHub](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows)
<!-- faceonlive-brand:end -->

# FaceOnLive ID Card, Passport & Driver License Recognition SDK for Windows — OCR, MRZ & Document Liveness

<!-- faceonlive-overview:start -->
<p align="center">
<img src="https://img.shields.io/badge/platform-Windows-7A5BC4?style=flat-square&logo=windows&logoColor=white" alt="badge">
<img src="https://img.shields.io/badge/runs-100%25_offline-2A1E3D?style=flat-square" alt="badge">
<img src="https://img.shields.io/badge/by-FaceOnLive-EC8A3A?style=flat-square" alt="badge">
</p>

On-premise **ID card, passport and driver license recognition server for Windows**: OCR, MRZ reading and ID document liveness detection behind a REST API, fully offline.

| | |
| --- | --- |
| **Platform** | Windows |
| **Integration** | REST API · Python |
| **Deployment** | On-premise server — your hardware, your network |
| **Website** | [faceonlive.com](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows) · [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows) |

### Highlights

- **Document recognition** — ID cards, passports and driver licenses
- **Data extraction** — OCR, MRZ, barcode and QR fields
- **ID document liveness** — screening for copies and screen replays
- **Private by design** — offline, no cloud calls; documents stay on your device or server

### Use cases

eKYC / KYC onboarding · bank, fintech and telecom account opening · hotel, airport and visitor registration · age-restricted sales · document fraud screening.
<!-- faceonlive-overview:end -->

<!-- faceonlive-seo:start -->
## ID document recognition on Windows: FAQ

**How do I scan ID cards, passports and driver licenses on Windows?**
The SDK reads the document from the camera or an image and returns structured data: OCR for the printed fields, MRZ for passports and ID cards, and barcode or QR data. It runs on your own server with no cloud calls.

**Can it detect fake IDs (document forensics)?**
ID document liveness screens for copies and screen replays. With a Recognition + Liveness license it also reports document authenticity checks: physical document, security patterns, photo origin and barcode format. It is a visual authenticity check, not a lookup against the issuing authority.

**Does it work offline? Where do the ID images go?**
It works offline. Document images and extracted data stay on your server; nothing is sent to FaceOnLive.

**How do I verify that the person is the one on the ID?**
Read the document, check the selfie with face liveness, then match the selfie to the ID portrait. See the related repositories below for each step.

**How do I get a license?**
Request a trial at [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows). License keys are bound to your server's machine code.

**Prefer an API to hosting it yourself?**
See the [hosted API option](https://solutions.faceonlive.si/hosted-api?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows): the same kinds of checks as REST endpoints, with nothing to host.

### Related repositories

| Need | Repository |
|---|---|
| Face recognition + liveness (Windows) | [Face-Recognition-SDK-Windows](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows) |
| Face liveness / anti-spoofing (Windows) | [Face-Liveness-Detection-SDK-Windows](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows) |
| MRZ parser for passports and ID cards (Python + JS) | [mrz-parser](https://github.com/FaceOnLive/mrz-parser) |
| eKYC reference app (ID + selfie) | [ekyc-reference-app](https://github.com/FaceOnLive/ekyc-reference-app) |
| Python client for the Identity Hub API | [faceonlive-python](https://github.com/FaceOnLive/faceonlive-python) |
| eKYC, liveness and ID verification guides | [kyc-guides](https://github.com/FaceOnLive/kyc-guides) |
| Identity verification for AI agents (MCP) | [IDV-Agent](https://github.com/FaceOnLive/IDV-Agent) |

**Next step:** [read the Windows docs](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows#doc-windows) or [request a trial](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows).

<!-- faceonlive-seo:end -->


> Put runtime under `lib\cpu\` → `pip install -r requirements.txt` → `run.bat` → Postman or `run_demo.bat` (~10 min after the runtime download).
> Jump: [Quick start](#quick-start) · [Get the runtimes](#get-the-runtimes) · [Start the API](#start-the-api) · [SDK License](#sdk-license) · [Scan options](#scan-options) · [Setup](#setup-on-your-own-app) · [About SDK](#about-sdk)

## Quick start

- [ ] Clone `ID-Card-Passport-Recognition-SDK-Windows`
- [ ] Download runtime into `lib\cpu\` — [Get the runtimes](#get-the-runtimes)
- [ ] `pip install -r requirements.txt` then `run.bat` — API on **8082**
- [ ] Copy machine code bare base64 machine code from the terminal (or `GET /api/v1/license/device-id`)
- [ ] Contact FaceOnLive to obtain a license key → enter it at the prompt or use `POST /api/v1/license/activate`
- [ ] Try Postman, curl, or Gradio on **9082** (`run_demo.bat`)

## Features

| Feature                             | Supported |
| ----------------------------------- | --------- |
| ID Card, Passport, and Driver License recognition | ✓         |
| MRZ, Barcode, QR, and OCR data extraction            | ✓         |
| Document detection and type classification | ✓         |
| Auto-capture and image quality analysis        | ✓         |
| Face, portrait, and signature extraction from document       | ✓         |
| NFC / RFID chip reading (where available)        | ✓         |

## Before you start

| Step | What you need                                                                                                                                                                                                                         |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Windows 10/11 **x64**, Python 3.10+                                                                                                                                                                                                   |
| 2    | Runtime libraries in `./lib/cpu/` — [Get the runtimes](#get-the-runtimes)                                                                                                                                                             |
| 3    | You do not need a license to start the API the first time. Copy the machine code (bare base64 machine code) from the logs or `GET /api/v1/license/device-id`. Send it to FaceOnLive to get an bare base64 license key key and unlock product endpoints. |

You do **not** need a license to start the API once. Product endpoints unlock after you activate.

### System requirements

| Item | Minimum        | Recommended    |
| ---- | -------------- | -------------- |
| CPU  | 2 cores        | 4 cores        |
| RAM  | 4 GB           | 8 GB           |
| Disk | 4 GB           | 8 GB           |
| OS   | Windows 10 x64 | Windows 11 x64 |

---

## Get the runtimes

The `./lib/cpu/` tree is empty on GitHub because native binaries and model files are too large.

DocumentReader is **CPU-only** — there is no `gpu\` package.

Download **`runtime.zip`** from [Releases](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows/releases).

1. Clone the repo (if you have not already):

```bat
cd ID-Card-Passport-Recognition-SDK-Windows
```

1. Extract `runtime.zip`.
2. Put every file **directly** into `.\lib\cpu\` — not inside a nested subfolder.

```text
ID-Card-Passport-Recognition-SDK-Windows/
└── lib/
    └── cpu/
        ├── DocumentReaderSDK.dll
        ├── doc-eng.dll
        ├── documentsdk_models.dat
        └── ... (helper DLLs)
```

Wrong layout: `lib\cpu\SomeFolder\DocumentReaderSDK.dll`.

```bat
dir lib\cpu\DocumentReaderSDK.dll
dir lib\cpu\doc-eng.dll
dir lib\cpu\documentsdk_models.dat
```

The VC++ runtime DLLs ship **inside** `lib\cpu\`. You do **not** need to install `vcredist`. `run.bat` puts `lib\cpu\` on `PATH`.

---

## Start the API

You can start **without** a license — the server prints your machine code on startup.

```bat
pip install -r requirements.txt
run.bat
```

API: **[http://127.0.0.1:8082](http://127.0.0.1:8082)**

The API starts even if activation fails. Copy the **machine code** (bare base64 machine code) from the log and send it to FaceOnLive. When prompted, paste your bare base64 license key (or skip and activate later).

---

## SDK License

Licenses are **offline** and bound to your machine. Offline cryptography is pre-packaged within the SDK — no third-party licensing libraries or external OpenSSL installations are required.

1. **Start the server** ([above](#start-the-api)). A license is not required for the first start.
2. **Copy the machine code** from the terminal. It looks like bare base64 machine code.
3. **Send that machine code** to FaceOnLive. We will issue a license key for that code.
4. **Activate** with the license key — either paste it when `run.bat` prompts you (see screenshot above), or:

```bat
:: After run.bat, paste the license key on the terminal like the screenshot. You can try 3 times.

:: Or paste the license key into .\license.txt, then:

curl -s -X POST http://127.0.0.1:8082/api/v1/license/activate -H "Content-Type: text/plain" --data-binary @license.txt

:: Or stop the process (Ctrl+C), save license.txt, and run run.bat again
```

Use the machine code from the PC where you will deploy. **Windows machine codes are unique to each PC.**

### License capabilities (Recognition + Liveness)

After activation, `GET /api/v1/licenseStatus` reports what the key unlocks. The Gradio demo shows the same summary as **License: …** at the top of the page.

| Capability                  | Meaning                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------- |
| **Recognition**             | OCR, MRZ, barcode/QR, and document type classification                                |
| **Liveness** (authenticity) | Document authenticity: physical document, security patterns, photo origin, barcode format |

Typical labels:

- **Recognition + Liveness** — full identity verification (Fields + Liveness tabs)
- **Recognition** — OCR, MRZ, and barcode only; Security stays empty / not checked
- **Liveness** — authenticity / document liveness only; OCR/MRZ/barcode stays empty / not checked
- **Not licensed** — machine code only until you activate

Check status anytime:

```bat
curl -s http://127.0.0.1:8082/api/v1/licenseStatus
```

Authenticity is **not** requested with a flag any more. `POST /api/v1/documents/process` always runs the full pipeline — identity fields plus authenticity — and the license decides whether the `authenticity` block comes back. Set `verifyStrict` if you want the stricter authenticity status. See [Scan options](#scan-options).

---

## Scan options

The public option surface is a **keep-list**. Send them under `options` (nested) or at the request root:

```json
{ "images": [ { "image": "<BASE64>", "page_idx": 0 } ], "options": {} }
```

**Empty `{}` — or no `options` at all — is the recommended full scan**: full KYC identity + authenticity, all visual fields, all languages, and image QA on `sharp` + `glare` + `cover`.

| Key                | Full name                   | What it does                                                                     | Default      |
| ------------------ | --------------------------- | -------------------------------------------------------------------------------- | ------------ |
| `lang`             | Languages to read           | Visual-zone OCR language filter, e.g. `["en","de-de"]`. Omit or `[]` = no filter. | all          |
| `checks`           | Image quality checks        | Any of `sharp`, `glare`, `cover`. `[]` sends no QA block (see note).                       | all three on |
| `checksStrict`     | Affect overall status       | A failed QA check fails the optical / overall status.                            | `false`      |
| `verifyStrict`     | Stricter security status    | Stricter authenticity overall status.                                            | `false`      |
| `photo.cropped`    | Already cropped             | The image is already edge-cropped, so skip document locating.                    | `false`      |
| `fine.mergeNames`  | Merge names across sources  | Prefer the longest name spelling when MRZ, barcode and OCR disagree.             | `true`       |
| `fine.qa.minDpi`   | Minimum DPI                 | Image QA resolution floor.                                                       | `150`        |
| `fine.qa.maxTilt`  | Maximum tilt angle          | Perspective angle threshold, in degrees.                                         | `10`         |
| `fine.qa.margin`   | Edge indent %               | Minimum gap between the document and the image edge, in percent.                 | `0`          |

**On `checks`:** the list picks which of the three gates the SDK asks the engine for; `bounds`, `perspective` and `resolution` always come back, driven by the `fine.qa` thresholds. An empty list sends **no** image-QA block at all, so the engine falls back to its own built-in quality checks — it is not an off switch for `imageQuality` in the result.

Example — English-only OCR, stricter status, pre-cropped image:

```json
{
  "lang": ["en"],
  "checks": ["sharp", "glare", "cover"],
  "checksStrict": true,
  "verifyStrict": true,
  "photo": { "cropped": true },
  "fine": { "mergeNames": true, "qa": { "minDpi": 150, "maxTilt": 10, "margin": 0 } }
}
```

Keys outside this list are **ignored**, so an old caller that sends `use`, `want`, `verify`, `reply`, `dates`, `ageMin` or a `response` flag block still scans — those keys simply do nothing. Legacy `isCropped` / `alreadyCropped` still map to `photo.cropped`. Full reference: SDK `docs/DOCUMENT_SDK_API_MANUAL.md` and [CAPABILITIES.md](CAPABILITIES.md).

---

## Try it

### Health

```bat
curl -s http://127.0.0.1:8082/api/v1/health
```

### Postman

Import `[postman/DocumentReader-API.postman_collection.json](postman/DocumentReader-API.postman_collection.json)`.

Default base URL: `http://127.0.0.1:8082`

Canonical protocol: `/api/*`. No version segment in route paths.

### Demo UI (Gradio) — local only

For a local FaceOnLive Document Reader demo in the browser — Fields, Liveness, Images, and Raw JSON (API must already be running on port 8082):

```bat
pip install -r requirements-demo.txt
run_demo.bat
```

Or (CMD):

```bat
set DEMO_PORT=9082
set API_BASE=http://127.0.0.1:8082
python demo
```

Open **[http://127.0.0.1:9082](http://127.0.0.1:9082)**. Examples when present: `assets/examples/samples/`. The header shows **License:** (for example `Recognition + Liveness`) from `/api/v1/licenseStatus`.

Drop the front (and the back if the document has one) on the left, or pick a sample, then press **Recognize**. The result panel on the right has four tabs:

- **Fields** — document type, country, field cross-check, image quality, and OCR / MRZ / barcode fields
- **Liveness** — overall and per-page authenticity: photo origin, physical document, security patterns, barcode format (needs a Liveness-capable license)
- **Images** — portrait, signature, ghost portrait, barcodes, and cropped pages
- **Raw JSON** — the `requestOptions` that were sent plus the full `/api/v1/documents/process` response, so you can copy a working body straight into your own integration

#### Scan settings dialog

Everything in [Scan options](#scan-options) is editable from the **⚙︎ Scan settings** button, and a chip row under it shows the current selection without opening the dialog:

- **Visual zone** — *Languages* is a searchable multi-select listing every supported language by full name (type "german", pick **German (Germany)**), not a token string. Leave it empty for all languages. *Merge names across sources* maps to `fine.mergeNames`.
- **Image quality** — the `sharp` / `glare` / `cover` gates, *Affect the overall status* (`checksStrict`), and the three thresholds: DPI, angle in degrees, and document position indent in percent.
- **Other** — *Stricter security status* (`verifyStrict`) and *Already edge-cropped* (`photo.cropped`).

Press **Done** to apply. The exact options the demo sent are echoed under the verdict and in the **Raw JSON** tab.

---

## Setup on your own app

Two paths. You do **not** need the Gradio demo in production.

**HTTP** (any language) — run Option A, B, or C, then call the API:

```bash
curl -s -X POST http://127.0.0.1:8082/api/v1/documents/recognize \
  -H 'Content-Type: application/json' \
  -d '{"images":[{"image":"<BASE64>"}]}'
curl -s -X POST http://127.0.0.1:8082/api/v1/documents/liveness \
  -H 'Content-Type: application/json' \
  -d '{"images":[{"image":"<BASE64>"}]}'
curl -s -X POST http://127.0.0.1:8082/api/v1/documents/process \
  -H 'Content-Type: application/json' \
  -d '{"images":[{"image":"<BASE64>"}],"options":{}}'
```

`"options": {}` runs the full default scan. To narrow it, send the keep-list keys from [Scan options](#scan-options):

```bash
curl -s -X POST http://127.0.0.1:8082/api/v1/documents/process \
  -H 'Content-Type: application/json' \
  -d '{"images":[{"image":"<BASE64>"}],"options":{"lang":["en"],"checks":["sharp","glare","cover"],"verifyStrict":true}}'
```

**Python in-process** — keep `lib/cpu/` beside `[sdk.py](sdk.py)`:

```python
import sdk

machine_code = sdk.get_machine_code()  # bare base64
sdk.activate("license.txt")
sdk.init_sdk()
result = sdk.document_process([{"image": base64_front}], rfid="", options={})
```

---

## About SDK

Use the Python bindings in `[sdk.py](sdk.py)`. Return code `0` means success.

```python
import sdk

machine_code = sdk.get_machine_code()
print("machineCode:", machine_code)  # bare base64

ret = sdk.activate("license.txt")
ret = sdk.init_sdk()

result = sdk.document_recognition([{"image": base64_front}])
result = sdk.document_liveness([{"image": base64_front}])
result = sdk.document_process([{"image": base64_front}], rfid="", options={})

# Front + back, English OCR only, stricter authenticity status
result = sdk.document_process(
    [
        {"image": base64_front, "page_idx": 0},
        {"image": base64_back, "page_idx": 1},
    ],
    rfid="",
    options={"lang": ["en"], "verifyStrict": True},
)

result = sdk.general_process(base64_image, options={})
print(sdk.get_license_status())  # recognition / authenticity flags + label
```

Optional session APIs: `sdk.start_new_session()`, `sdk.start_new_page()`, `sdk.unload()`.

HTTP endpoints: `/api/v1/health`, `/api/v1/license/device-id`, `/api/v1/licenseStatus`, `/api/v1/backend`, `/api/v1/license/activate`, `/api/v1/documents/recognize`, `/api/v1/documents/liveness`, `/api/v1/documents/process`, `/api/v1/documents/general`.

<!-- faceonlive-footer:start -->
---

## More from FaceOnLive

| Product | Platforms |
| ------- | --------- |
| **Face Recognition + Liveness** | [Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android) · [iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS) · [Flutter](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter) · [Linux](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux) · [Windows](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows) · [.NET](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows-DotNet) |
| **Face Liveness Detection (anti-spoofing)** | [Android](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android) · [iOS](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-iOS) · [Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux) |
| **ID Card, Passport & Driver License** | [Android](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Android) · [iOS](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-iOS) · [Flutter](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Flutter) · [Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux) · [Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows) |
| **ID Document Liveness** | [Linux](https://github.com/FaceOnLive/ID-Document-Liveness-Detection-SDK-Linux) |
| **DeepFake Detection** | [Linux](https://github.com/FaceOnLive/DeepFake-Detection-SDK-Linux) |
| **AI agents & MCP** | [IDV-Agent](https://github.com/FaceOnLive/IDV-Agent) · [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows) |

**Website** [faceonlive.com](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows) · **Docs** [solutions.faceonlive.si/docs](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=ID-Card-Passport-Recognition-SDK-Windows) · **Demos** [Hugging Face](https://huggingface.co/FaceOnLive) · **Contact** [contact@faceonlive.com](mailto:contact@faceonlive.com) · [LinkedIn](https://www.linkedin.com/company/faceonlive-sdk/) · [X](https://x.com/face_on_live)
<!-- faceonlive-footer:end -->
