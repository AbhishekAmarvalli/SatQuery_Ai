# SatQuery AI

**Interactive vision-language assistant for multimodal remote-sensing analysis through text queries.**

Smart India Hackathon 2026 · Problem statement **SIH26167** · Theme **Space Technology** ·
Team **OrbitMinds** (122085)

Draw an area of interest on a map, ask a question in plain language, and the assistant picks the
right sensor — **Optical**, **Thermal** or **SAR** — then highlights the regions that answer you.

- Landing page and demo: <https://abhishekamarvalli.github.io/SatQuery_Ai/>
- Console (live model): <https://satquery-ai-nu.vercel.app/#console>

## My contribution

This was a team submission. I built the **prompt and LLM pipeline**:

- the routing prompt that maps a question to a sensor and an answer format
- the AOI-cropped image payload sent with each query
- response sanitisation: whitelisting the sensor, parsing polygons from array/GeoJSON/bbox
  replies, fixing lat/lon swaps, clamping coordinates to the AOI
- the rate-limit path: reading `retry-after` headers, failing fast with a countdown, and
  resuming live answers automatically
- the 37-check headless browser suite used to verify the flow

Teammates built the map interface, the sample collection, and the demo narrative. The rule-based
fallback engine is shared work.

## Quick start

```bash
npm run serve     # http://127.0.0.1:8173
```

No API key is required: without one, the assistant answers from a transparent rule engine and the
chip reads `RULE-BASED`. To use a live vision-language model, create your own config:

```bash
cp .env.example .env    # then add your own provider key
```

Nothing secret is committed — `.env` is git-ignored.

Verify the whole app:

```bash
npm run verify    # 37 automated browser checks
```

`verify` drives headless Chrome through routing, the AOI tools, the change comparison and the
live-model plumbing. It needs Chrome, but no API key.

## What the demo does

1. **Draw an AOI** — rectangle drag or polygon clicks. Area is measured in km² and checked
   against the free public data zone; answers only describe imagery inside it.
2. **Ask in plain words** — for example:

   | Question | Sensor | Why |
   | --- | --- | --- |
   | "What changed since 2017?" | Optical | Reflectance before/after is the fair way to difference two dates |
   | "Describe the land cover" | Optical | True colour maps onto land-cover classes |
   | "Where are the floods?" | Thermal | Standing water reads as a cold anomaly |
   | "Which areas are dangerously hot?" | Thermal | Land-surface temperature *is* the answer |
   | "Show port activity at night" | SAR | Radar illuminates itself, so it works in the dark and through cloud |

3. **Read the map answer** — the chosen layer switches on, the model's regions are drawn, and the
   assistant explains why it picked that sensor.
4. **Compare 2017 → 2025** — a swipe slider over two Sentinel-2 mosaics with an identical footprint.

## The live vision-language model

The model receives your query *and* the imagery for your AOI, and returns the sensor, the written
answer and region polygons. Every failure mode — no key, no network, rate limit, unparseable reply
— falls back to the rule engine, so the demo never breaks. The chip shows `LIVE VLM` or `RULE-BASED`.

### Providers

| Provider | `VLM_PROVIDER` | Key | Notes |
| --- | --- | --- | --- |
| Groq | `groq` | `GROQ_API_KEY` | Free tier, fast, accepts images |
| Google Gemini | `gemini` | `GEMINI_API_KEY` | Free tier, multimodal |
| Local LLaVA | `local` | none | Self-hosted behind Ollama/vLLM; needs a GPU |
| OpenAI-compatible | `openai` / `openrouter` | `OPENAI_API_KEY` / `OPENROUTER_API_KEY` | Point `VLM_BASE_URL` at your gateway |

The browser never sees the key: requests go through `scripts/serve.mjs` locally or `api/route.js`
on Vercel.

### Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `VLM_PROVIDER` | unset | `groq`, `gemini`, `openai`, `openrouter`, `local`, `mock` |
| `VLM_MODEL` | per provider | Override the model id |
| `VLM_BASE_URL` | per provider | Custom gateway |
| `VLM_SEND_IMAGES` | `1` | `0` = text-only routing (cheaper, not multimodal) |
| `VLM_MAX_TOKENS` | `600` | Output cap; free tiers throttle output tokens per minute |
| `VLM_TIMEOUT_MS` | `18000` | Per-call cap; the browser gives up at 25 s |
| `VLM_DEBUG` | unset | `1` prints the raw model reply |

### API

| Endpoint | Purpose |
| --- | --- |
| `GET /api/status` | Is a live model configured? Provider, model, whether imagery is sent |
| `POST /api/route` | `{query, bbox, aoi, aoiName, modalities[], images[]}` → validated routing decision |

### What drives answer quality

**The image matters more than the prompt.** Sending the whole city while naming the AOI in text
makes the model describe the entire scene. The browser therefore crops every image to the AOI
before sending it, and the prompt states that the attached image *is* the AOI. On a 3 km AOI the
uncropped answer described Mumbai's whole coastline; the cropped answer found the Mithi river and
answered about twice as fast.

Only one image is sent per query — the sensor the rule engine already suspects, cropped — except
for change questions, where the 2017+2025 pair is the answer. A vision request bills roughly 800
tokens per attached image regardless of crop size, so one image halves spend.

### Graceful degradation under rate limits

A vision question costs around 2,000 tokens, so two or three can exhaust a free-tier window.
Instead of sleeping and retrying inside the same window, the app:

- reads `retry-after` / `x-ratelimit-reset-*` and fails fast, returning `retryInSeconds`
- pauses live calls until exactly that moment, showing `LIVE VLM · PAUSED` with a countdown
- resumes automatically, with no reload
- reports remaining window budget after each successful call
- handles one question at a time, with hard timeouts on both sides

Two further guards keep answers honest: the prompt describes each layer's palette semantics and
asks for relative patterns rather than invented temperatures, and no image is attached when the AOI
is outside free coverage.

### Output sanitisation

The sensor is whitelisted; polygons are parsed from arrays, JSON strings, GeoJSON or bounding
boxes; latitude/longitude swaps are corrected; every coordinate is clamped to the AOI inside the
free zone. A hallucinated location cannot be drawn.

## Sample data

Four free, public samples for the Mumbai demo area live under `data/samples/`:

| Sample | Sensor | Native resolution | Footprint |
| --- | --- | --- | --- |
| Sentinel-2 true colour 2017 | MSI | 10 m | city (0.30° × 0.50°) |
| Sentinel-2 true colour 2025 | MSI | 10 m | city |
| MODIS Terra land-surface temperature | MODIS | 1 km | city |
| Sentinel-1 IW GRD VV backscatter | C-band SAR | 20 m | ~8 km high-res |

Sources: Copernicus Sentinel-2 via EOX s2cloudless, NASA EOSDIS GIBS, and Copernicus Sentinel-1 via
Microsoft Planetary Computer. All free and open; no keys or billing.

Re-collect with `npm run collect`.

### Footprints and zoom

A static sample is a fixed pixel grid, so its usefulness depends on matching that grid to the
sensor's resolution. Sentinel-2 and Sentinel-1 samples land near native pixel size; MODIS has no
detail finer than a kilometre and covers the whole city. Each layer sets `maxNativeZoom` from its
ground sample distance (S2 ≈ z13, S1 ≈ z13, MODIS ≈ z7), so Leaflet reuses the sharpest tile
instead of inventing detail. The *Satellite* basemap is sub-metre commercial imagery used as a
visual reference, not an analysis layer.

## Deploying

Static files plus one optional serverless function. A script in `index.html` picks the shape from
the hostname:

| Host | What ships |
| --- | --- |
| `*.vercel.app` | The console only: the proxy runs, so the page is the workspace |
| `*.github.io` | The landing site, with an **Open console** card pointing at the Vercel app |
| localhost / `file://` | The full site, which is what `npm run verify` exercises |

GitHub Pages serves files only, so the proxy lives on Vercel. Pages is enabled from `main` / root,
and every push redeploys.

For Vercel:

```bash
npx vercel login
npx vercel --prod
```

Then set `VLM_PROVIDER`, `GROQ_API_KEY` and optionally `VLM_MODEL` under
**Project → Settings → Environment Variables** and redeploy. `.vercelignore` keeps `.env` out of
CLI uploads.

## Project layout

```
index.html                the whole UI
css/styles.css            neobrutalist design system
js/app.js                 map, AOI tools, layers, chat, swipe comparison, VLM client
js/query-engine.js        rule engine and grounded demo regions (the fallback)
scripts/serve.mjs         local server and /api/route proxy
scripts/proxy-core.mjs    host-agnostic proxy logic
api/route.js              Vercel serverless proxy
scripts/collect-data.mjs  free public data collector
scripts/verify.mjs        37-check headless browser suite
data/samples/             collected imagery
data/catalog.json         sample metadata: source, date, licence, footprint
```

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Chip says `RULE-BASED` although `.env` is set | Restart the server; `.env` is read at startup |
| Rate-limit toast | The free-tier window is spent. The chip counts down and live answers resume automatically |
| `provider-error` toast | Run with `VLM_DEBUG=1`, or POST `{debug:true}`, to see the raw reply |
| Model not found | List the vision models your key serves and set `VLM_MODEL` |
| Soft tiles when zoomed | That is the sensor's real resolution — see Footprints and zoom |
| Sample cards say "catalog fallback" | Open over `http://`, not `file://` |

## Licence and attribution

Code: MIT — see [LICENSE](./LICENSE). Imagery remains under its own terms: Copernicus Sentinel-1/2
(CC BY 4.0), NASA EOSDIS (public domain), EOX s2cloudless (© EOX.at), Microsoft Planetary Computer.
Attribution appears in the map control corner and on every sample card.
