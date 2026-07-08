# opencode + 9router setup

Import-friendly guide. Reproduce setup 9router di opencode instance lain. Standalone — tak bergantung repo ini.

## Prerequisites

- Node.js >=18
- opencode (`npm install -g opencode-ai`, v1.17.x tested)
- 9router API key (dari 9router gateway, e.g. `ROUTER9_API_KEY=sk-...`)
- Base URL gateway 9router. Default deploy: `https://9router-deploy.fly.dev/v1`

---

## 1. Buat/edit config opencode

File: `~/.config/opencode/opencode.jsonc` (atau `opencode.json`).

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": ["@dendaio/opencode-9router-plugin"],
  "provider": {
    "9router": {
      "api": "https://9router-deploy.fly.dev/v1"
    }
  }
}
```

Key penting:
- `"plugin"` = array npm package name plugin. Opencode auto-install cache ke `~/.cache/opencode/packages/`.
- `"provider.9router.api"` = base URL gateway 9router. Plugin bangun URL fetch dari sini.

> Jika install manual: `cd ~/.config/opencode && npm install @dendaio/opencode-9router-plugin@latest`. Bisa pakai path absolut dist: `"plugin": ["/path/to/dist/index.js"]`.

---

## 2. Set API key

Pilih salah satu:

**a. Env var** (default name `ROUTER9_API_KEY`):
```bash
export ROUTER9_API_KEY="sk-..."
# atau tulis ke ~/.env / shell rc
```
Override env name di config:
```jsonc
"9router": {
  "api": "...",
  "options": { "apiKeyEnvName": "MY_CUSTOM_KEY" }
}
```

**b. Auth store opencode** (interaktif):
```bash
opencode auth login
# pilih provider 9router, paste API key
# atau di TUI: /connect 9router
```

**c. Inline di options** (tak recommended, commit-bocor):
```jsonc
"9router": {
  "api": "...",
  "options": { "apiKey": "sk-..." }
}
```

Prioritas (index.js:848): env var → auth store → `options.apiKey`.

---

## 3. Restart & verify

```bash
opencode
```

Di TUI:
```
/models
```
Lihat provider `9router` + daftar model. Jika kosong, debug:
```bash
OPENCODE_LOG=debug opencode
```
Cari log stderr `[opencode-9router-plugin]`. Contoh:
```
[opencode-9router-plugin] fetchModels → GET https://.../v1/models  key=sk-abc…
[opencode-9router-plugin] fetchModels ← 200 OK
[opencode-9router-plugin] fetchModels success: 43 models
```

Dari CLI (tanpa opencode):
```bash
curl -H "Authorization: Bearer $ROUTER9_API_KEY" https://9router-deploy.fly.dev/v1/models | jq '.data[].id'
```

---

## 4. Cara kerja (ringkas)

Plugin `@dendaio/opencode-9router-plugin` v1.1.2 — auto-discovery model OpenAI-compatible.

Alur:
1. Opencode load config → register plugin `9router`.
2. Config hook (jalankan awal): GET `{api}/models` (atau `{api}/v1/models` bila `api` tak berakhir `/v1`). Header `Authorization: Bearer <key>`.
3. Response harus skema OpenAI `{ "object": "list", "data": [{ "id": "..." }, ...] }`. Valid `isValidModelList`.
4. (Optional) Enrich metadata tiap model dari `https://models.dev/api.json` (context window, capability). Cache 600s.
5. (Optional) Filter model: `modelFiltering.includePrefixes`, `excludePrefixes`, regex include/exclude.
6. Map upstream model → format opencode (`toOpenCodeModel`): id, name, family, limit.context, limit.output, attachment, reasoning, tool_call, temperature, api.url, api.key.
7. Merge: static models (dari config `provider.9router.models`) + dynamic (dari fetch). Dynamic override bila ID sama.
8. Provider `models` hook panggil sekali lagi → return hasil merge → `/models` TUI tampil.

URL builder (`normalizeModelsURL`, index.js:42-48):
- `api` berakhir `/v1` → tambah `/models`
- lain → tambah `/v1/models`

---

## 5. Config advanced (optional)

```jsonc
{
  "provider": {
    "9router": {
      "api": "https://9router-deploy.fly.dev/v1",
      "options": {
        "apiKeyEnvName": "ROUTER9_API_KEY",
        "modelEnrichment": {
          "enabled": true,
          "catalogURL": "https://models.dev/api.json",
          "timeoutMs": 3000,
          "cacheTtlMs": 600000,
          "overrideUpstream": false,
          "defaultContextWindow": 128000,
          "defaultMaxOutputTokens": 8192,
          "providerAliases": {
            "gh": "github",
            "cx": "openai",
            "ag": ["google-vertex", "google-vertex-anthropic"]
          }
        },
        "modelFiltering": {
          "includePrefixes": ["cx", "gh"],
          "excludePrefixes": ["ag"],
          "includeModelIdRegex": "/^(gpt|o\\d)/i",
          "excludeModelIdRegex": "/audio|embedding/i"
        }
      },
      "models": {
        "my-static-fallback": {
          "name": "My Static Fallback Model",
          "limit": { "context": 8192, "output": 2048 }
        }
      }
    }
  }
}
```

Field reference:
- `modelEnrichment.enabled` (bool, default true) — fetch models.dev catalog.
- `modelEnrichment.catalogURL` (string, default `https://models.dev/api.json`).
- `modelEnrichment.timeoutMs` (number, default 3000) — timeout fetch catalog.
- `modelEnrichment.cacheTtlMs` (number, default 600000) — cache TTL catalog.
- `modelEnrichment.overrideUpstream` (bool, default false) — prefer models.dev value atas upstream.
- `modelEnrichment.defaultContextWindow`, `defaultMaxOutputTokens` — fallback bila upstream + models.dev kosong.
- `modelEnrichment.providerAliases` — map prefix gateway ke key provider models.dev. Value bisa string atau array string.
- `modelFiltering.includePrefixes` / `excludePrefixes` (string[]) — filter by prefix sebelum `/`.
- `modelFiltering.includeModelIdRegex` / `excludeModelIdRegex` (string regex) — filter by ID.
- `models` — static fallback, muncul bila fetch gagal, atau merge bila fetch sukses.

---

## 6. Self-host 9router gateway (opsional)

Repo: `/root/9router-deploy` (symlink ke `/data/data/com.termux/files/home/9router-deploy`). Untuk deploy gateway sendiri.

Source: https://github.com/dendaio/9router-deploy (repo asal `dangdinhquan/opencode-9router-connector` untuk plugin).

Environment contract (`.env`):
```bash
# Required
JWT_SECRET=<random-long-string>
INITIAL_PASSWORD=<password>
DATA_DIR=/var/lib/9router

# Recommended
PORT=20128
NODE_ENV=production

# Security
API_KEY_SECRET=<endpoint-proxy-secret>
MACHINE_ID_SALT=<endpoint-proxy-salt>
ENABLE_REQUEST_LOGS=false
OBSERVABILITY_ENABLED=true
AUTH_COOKIE_SECURE=false
REQUIRE_API_KEY=false

# Cloud sync
BASE_URL=http://localhost:20128
CLOUD_URL=https://9router.com
```

Setelah self-host, ganti `provider.9router.api` di config opencode ke URL sendiri:
```jsonc
"9router": { "api": "http://localhost:20128/v1" }
```

---

## 7. Troubleshooting

| Gejala | Sebab | Fix |
|---|---|---|
| `401 Unauthorized` | API key salah/kosong | Cek `ROUTER9_API_KEY` atau `opencode auth login` |
| `404 Not Found` | `provider.9router.api` salah | Pastikan format `https://host/v1`, tanpa suffix `/models` |
| `/models` kosong | Fetch gagal, schema invalid, atau `api` missing | `OPENCODE_LOG=debug opencode`, baca log `[opencode-9router-plugin]`. Static fallback muncul bila ada di config |
| Plugin tak load | Package tak ter-install | `cd ~/.config/opencode && npm install @dendaio/opencode-9router-plugin@latest`, restart opencode |
| Model metadata salah | models.dev tak match | Set `modelEnrichment.overrideUpstream: true` atau tambah static `models` di config |

Debug log berguna:
```bash
OPENCODE_LOG=debug opencode 2>&1 | grep -i 9router
```

---

## 8. Import cepat (copy-paste block)

Minimum viable config. Copy ke `~/.config/opencode/opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": ["@dendaio/opencode-9router-plugin"],
  "provider": {
    "9router": { "api": "https://9router-deploy.fly.dev/v1" }
  }
}
```

Lalu:
```bash
export ROUTER9_API_KEY="sk-..."
opencode
# /models
```

Versi: plugin `@dendaio/opencode-9router-plugin@1.1.2`, opencode `opencode-ai@1.17.x`.

---

## 9. Pakai prompt ini dengan opencode lain

Beri file ini ke opencode di mesin lain:
```bash
opencode
# di TUI:
# /init  (atau paste path file)
# lalu minta: "Setup 9router ikut file 9router-setup.md"
```
Atau paste konten ke sesi opencode baru, minta eksekutif langkah 1-3. Plugin auto-install bila npm registry reachable. API key tetap rahasia — tak masuk file, guna env/auth store.

Sumber asal: https://registry.npmjs.org/@dendaio/opencode-9router-plugin | https://github.com/dangdinhquan/opencode-9router-connector
