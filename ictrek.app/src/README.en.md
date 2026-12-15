# Desensitize Service User Guide

Keep app storage when upgrading and explicitly select the matching canonical Profile. `amd` → `amd-cuda`, `amd-without-cuda` → `amd-cpu`, `arm` → `arm-cuda`, `arm-without-cuda` → `arm-cpu`, `l4t` → `jetson-orin`, `thor-spark` → `jetson-thor`. On a device that reports DGX Spark, select `dgx-spark` for the old `thor-spark`. Provide the new `profiles` explicitly for API upgrades. Select the matching old Profile on rollback. Application APIs stay the same.

Desensitize Service provides regex-based sensitive information detection and desensitization HTTP API. Other VOS apps like WeKnora and agent-room can use it to sanitize data before sending to cloud models.

> ⚠️ **Prerequisite: V-Scheduler**
>
> V-Scheduler manages model downloads, application model authorization and resource scheduling. NER (people/address detection) and image OCR load, run and unload their models within approved execution permits. Install and start V-Scheduler, then bind this app's NER/OCR executors and authorize their models. Downloaded files or a visible model directory do not grant inference permission.
>
> `huluxiaohuowa/bert4ner-base-chinese-onnx` and `huluxiaohuowa/rapidocr-ppocrv4-onnx` are not bundled. Use this app's Models page to download, check and update them. Requests requiring unavailable models, authorization or resources return 503; regex-only text redaction remains available.

## Installation Profiles

| Profile | Target |
| --- | --- |
| `amd` | AMD64 + NVIDIA CUDA |
| `amd-without-cuda` | AMD64 CPU |
| `arm` | ARM64 + NVIDIA CUDA |
| `arm-without-cuda` | ARM64 CPU |
| `l4t` | Jetson / L4T |
| `thor-spark` | Thor / Spark |

## Access

Navigate via VOS sidebar: **Desensitize** (top-level entry; opens directly)

Iframe URL: `/app/com.ictrek.desensitize/`

The interface follows the current VOS language and updates immediately between Chinese and English. When opened independently, it uses the browser language. Language changes preserve current input and unsaved rules.

## Network Access

| Target | URL |
| --- | --- |
| App in the same VOS instance | `http://desensitize-backend:5000` (the caller must join external `vos_default`) |
| Internal VOS gateway | `http://${VOS_HOST_GW_IP}:${VOS_API_GW_PORT_INTERNAL}/api/com.ictrek.desensitize` |

Both values are API base URLs. Append `/api/v1/desensitize/text` for single-text
desensitization. Traefik removes `/api/com.ictrek.desensitize` before forwarding.

Private application data is stored in `${VOS_APP_STORAGE_PATH}/data`, assigned by VOS. The install form only asks for the shared V-Scheduler directory.

## Rule Management

Built-in rules cover common sensitive data such as phone numbers, ID cards,
email addresses, bank cards, API keys, bearer tokens, credentials, IP addresses,
sensitive URL parameters, taxpayer IDs, invoice numbers, order numbers, and
tracking numbers. Built-in rules cannot be edited or deleted, but each rule can
be enabled or disabled individually. Custom rules can be created, edited,
deleted, enabled, and disabled. Rule enabled states are persisted and remain the
same after restart or the next login.

## Model Management and Inference Authorization through V-Scheduler

Downloads and version management use V-Scheduler’s model management service. NER/OCR inference also requires application binding, model authorization and approved resources. The app does not bypass scheduling when a permit is unavailable. The legacy `MODEL_HUB_SHARED_MODELS_PATH` key and `/data/vos_workspace/model_hub` directory remain compatible; existing models do not need to be moved.

NER and image OCR weights are not embedded in this image. On startup the service
checks V-Scheduler through the VOS alias `v-scheduler-model-hub:6005` and requests the
ModelScope models `huluxiaohuowa/bert4ner-base-chinese-onnx` and
`huluxiaohuowa/rapidocr-ppocrv4-onnx` when they are absent. Set
`MODEL_HUB_SHARED_MODELS_PATH` at installation time (default:
`/data/vos_workspace/model_hub`); the whole root is mounted read-only at
`/modelhub`, and this service loads:

- `/modelhub/export/ms/huluxiaohuowa/bert4ner-base-chinese-onnx/current`
- `/modelhub/export/ms/huluxiaohuowa/rapidocr-ppocrv4-onnx/current`

This is non-blocking: regex-only requests remain unchanged while a download is
in progress, NER requests return 503 with a retry message, and image requests
return 503 until the OCR model is ready. Add `"ner": true` to a text request, or
to batch `options`, to additionally redact person and location entities.

`DESENSITIZE_NER_MAX_CONCURRENCY` is exposed at installation time and defaults to
4. Requests beyond that limit wait up to `DESENSITIZE_NER_QUEUE_TIMEOUT_SECONDS`
(default 30 seconds) before receiving a busy response.

The Web "Models" page shows separate NER and OCR cards with V-Scheduler status,
download progress, current version, access path, and download/check/update
buttons.

The top-right About button shows the current VOS app version, install profile,
frontend/backend images, NER state, and active ONNX Runtime provider.

## Image Desensitization

Image desensitization is an additional API and does not change the existing text
APIs. The service loads RapidOCR ONNX files from V-Scheduler, reconstructs
line/document text from OCR blocks, then applies regex matching on both the
rebuilt text and a compact whitespace-free view. This avoids common misses when
OCR splits one phone number, ID number, or API key into multiple boxes. Set
`"ner": true` to also use the text NER model for person and address masking.

```json
POST /api/v1/desensitize/image
{
  "image_base64": "<base64 or data:image/...;base64,...>",
  "mime_type": "image/jpeg",
  "ner": false,
  "adaptive": true,
  "reversible": false,
  "ledger_key": "<optional 64-char hex key, required only when reversible=true>",
  "return_coordinates": true,
  "max_side": 1600
}
```

The response `image_base64` is the masked image. `replaced` contains match
statistics. `coordinates` is returned only when `return_coordinates` is true.
When RapidOCR misses a long visible text row, the service applies a conservative
full-row fallback mask to prevent long API keys or tokens from being returned
unchanged. For Chinese ID cards, invoices, and logistics labels, the image
pipeline also detects nearby values for field labels such as ID number, phone,
address, email, taxpayer ID, invoice number, order number, and tracking number,
so fragmented or partially missed OCR digits can still be masked.

When `adaptive` is true, the service selects rule and fallback policies based on
lightweight OCR scene signals such as ID documents, invoices, logistics labels,
configuration screenshots, or generic images. When `reversible` is true, the
response includes an encrypted `ledger`; callers must store the ledger and key
themselves if later restoration is required.

```json
POST /api/v1/desensitize/image/restore
{
  "image_base64": "<masked image base64>",
  "ledger": "<ledger object returned by the image API>",
  "ledger_key": "<64-char hex key>",
  "mime_type": "image/png"
}
```

The restore API defaults to `image/png` to avoid JPEG recompression changing the
restored pixels. Failed regions are reported individually and do not abort other
regions. The service does not persist ledgers or keys.

OCR is conservative by default for weaker devices:

| Config | Default | Description |
| --- | --- | --- |
| `DESENSITIZE_IMAGE_OCR_ENABLED` | `true` | Enables the image OCR API |
| `DESENSITIZE_IMAGE_OCR_MAX_CONCURRENCY` | `1` | Number of simultaneous OCR jobs |
| `DESENSITIZE_IMAGE_OCR_QUEUE_TIMEOUT_SECONDS` | `20` | Queue wait timeout when OCR is busy |

## API Endpoints

| Endpoint | Method | Description |
| --- | --- | --- |
| `/api/v1/rules` | GET | List all rules |
| `/api/v1/rules` | POST | Create custom rule |
| `/api/v1/rules/{id}` | PUT | Update a rule; built-in rules only allow enable/disable, custom rules allow full updates |
| `/api/v1/rules/{id}` | DELETE | Delete custom rule |
| `/api/v1/rules/test` | POST | Test regex pattern |
| `/api/v1/desensitize` | POST | Batch desensitize messages |
| `/api/v1/desensitize/text` | POST | Desensitize single text |
| `/api/v1/desensitize/image` | POST | OCR-based image desensitization |
| `/api/v1/desensitize/image/restore` | POST | Restore reversible image redaction |
| `/health` | GET | Health check |

On VOS with Traefik v3, opening the app root directly in a browser redirects to its VOS page. Embedded pages and API requests use their existing routes.

## Offline startup and storage

Offline startup requires cached images for the selected platform and the original writable storage. The app recreates its temporary runtime directory. Keep the hidden .vos-volume-id file with the data. If the log shows VOS storage not ready, restore the original mount and marker before enabling the app again. Online features still require connectivity. APIs, ports and authentication are unchanged. If the first start left only an empty .vos-volume-id in the data directory and no separate verification file, the app recovers on the next start. If other data accompanies an empty marker or the files disagree, check the original volume and keep both files intact.
