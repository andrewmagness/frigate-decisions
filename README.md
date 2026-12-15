# frigate-decisions

A small sidecar that asks a **decisions API** typed questions about [Frigate](https://frigate.video) events.
It publishes the calibrated answers to MQTT, and they show up in Home Assistant as sensors.

Supported decisions APIs:
- Google Gemini Decisions (`gemini-decision-2`, the default; `gemini-decision-1` still works)
- OpenAI Decisions (`gpt-6-luna`)
- TypeSafe Jev
- OpenRouter's decisions endpoint, which routes to more decision models (see [Providers](#providers))

Each request sends one snapshot, clip or frame with any number of questions:

- `noul`: yes/no, answered as a probability.
- `choice`: one of N options, with a probability for each option.
- `score`: a rating on an ordered scale, answered as a weighted level.

It returns **probabilities instead of text**. All questions run in a single pass and there are zero output tokens. Your
automations can then branch on thresholds like `> 0.8` instead of parsing LLM prose.

It is designed to sit **next to** Frigate's own GenAI review summaries, not replace them:
- Frigate's GenAI describes events for people.
- frigate-decisions answers the questions your automations need to decide what to do.

```
frigate/reviews ──► frigate-decisions ──► Frigate API (snapshot / clip / latest.jpg)
                          │
                          └─► Decisions API ──► frigate/decisions/<camera>/<question>  (retained state)
                                                frigate/decisions/events                (one message per run)
                                                homeassistant/sensor/...                 (MQTT discovery)
```

## Triggers

| Trigger | Configured by | Media |
|---|---|---|
| Frigate review messages (`new`, `update`, `end`, `genai`) | `cameras.<name>.on_review` | event snapshot, event clip (`end`/`genai`), or latest frame |
| Time of day (optionally on certain weekdays) | `schedules` | latest frame per camera |
| On-demand request over MQTT | publish to `frigate/decisions/request` | `image_url` you supply, or the camera's latest frame |

Rules can filter by severity, label, zone and a per-camera cooldown. On `genai` reviews the context template can include
Frigate's own `{genai_title}` and `{genai_scene}`. Recognised faces and plates are passed in as `{sub_labels}`, which
lets questions such as "is this a household member?" use more than the pixels.

## Quick start

```bash
cp .env.example .env                       # choose a provider, add its API key, MQTT and Frigate URL
mkdir -p config && cp questions.example.yaml config/questions.yaml
cp docker-compose.example.yml docker-compose.yml   # set the image owner, or use build: .
docker compose up -d
docker compose logs -f
```

Sensors appear in Home Assistant as `sensor.frigate_decisions_<camera>_<question>`. The state is:
- the probability, for `noul`;
- the chosen option key, for `choice`;
- the probability-weighted level index (0 = first level), for `score`.

Each sensor also has `confidence` and `probabilities` attributes.

### On-demand request

```json
{"request_id": "abc123", "set": "bins", "camera": "garage",
 "image_url": "http://homeassistant.local:8123/local/snapshots/bins.jpg",
 "context": {"note": "extra text available as {note} in the set's context"}}
```

The result arrives on `frigate/decisions/events` with the same `request_id`.

### Event message

```json
{"source": "review", "camera": "front_door", "set": "arrival", "provider": "gemini", "model": "gemini-decision-2", "review_id": "...",
 "severity": "alert", "labels": ["person"], "sub_labels": [], "zones": ["porch"],
 "answers": {"real_person": {"type": "noul", "value": 0.98, "confidence": 0.98},
             "who": {"type": "choice", "value": "delivery", "confidence": 0.91, "probabilities": {}},
             "concern": {"type": "score", "value": 2.1, "confidence": 0.74, "probabilities": {}, "legend": {}}},
 "usage": {"total_input_tokens": 1450}, "elapsed_ms": 820, "ts": 1700000000.0}
```

If a run fails, the message has `error` instead of `answers`.

## Providers

Set `DECISIONS_PROVIDER` and `DECISIONS_API_KEY`. Question sets are written once, in the format below, and translated
for each provider. Answers come back in the same normalized form, so sensors and automations don't change when you
switch providers.

| `DECISIONS_PROVIDER` | Service | Default model | Media | Limits checked at startup |
|---|---|---|---|---|
| `gemini` (default) | Google Gemini Decisions, `POST /v1beta/decisions` | `gemini-decision-2` | image, video clip, audio, PDF | 1,000 questions; 255 score levels |
| `openai` | OpenAI Decisions, `POST /v1/decisions` | `gpt-6-luna` | images | 400 questions; 10 score levels |
| `systemone` | TypeSafe Jev, `POST /v1/systemone`, and compatible gateways | `jev-latest` | images (model-dependent) | 10 score levels |

For OpenRouter, which routes to several decision models (Jev, Upstage Solar Decide and others), use:

```env
DECISIONS_PROVIDER=systemone
DECISIONS_API_KEY=<openrouter key>
DECISIONS_BASE_URL=https://openrouter.ai/api
DECISIONS_PATH=/alpha/decisions
DECISION_MODEL=typesafe/jev-1.14
```

Notes:
- **Re-tune thresholds when you switch providers or models.** Calibration differs between models, and a `0.8` from one doesn't mean the same as a `0.8` from another.

### Moving from `gemini-decision-1` to `gemini-decision-2`

`gemini-decision-2` is the default from this version on. The request and response formats are the same, so question sets,
sensors and MQTT topics don't change. What changes is calibration:

- **`noul` uses the full 0–1 range.** Decision 1 kept values between 0.01 and 0.99, but Decision 2 can return 0.004 or 0.997.
  If a template compares against `0.99` or `0.01`, or treats those as "certain", it now fires more or less often.
  `noul` confidence can now reach 1.0.
- **`score` confidence was recalibrated.** In Decision 1 it was the top level's probability. In Decision 2 it reflects how
  tightly the probabilities cluster around the score: it is high when they sit on one level or neighbouring levels, and
  low when they split between distant levels. Re-check rules such as `concern.confidence > 0.6`.
- `choice` answers behave the same way.

To stay on Decision 1 while you re-tune, set `DECISION_MODEL=gemini-decision-1`. Every event now records its `provider`
and `model`. The report keeps each model's runs separate, and `--model gemini-decision-2` limits it to one model, so
your Decision 1 votes don't skew the new thresholds.
- Only the `gemini` provider has been run against the live API so far. The `openai` and `systemone` adapters are tested against the documented request and response formats. If you use them, issue reports and fixes are welcome.
- Anthropic has no native decisions API. This project does not fake one by prompting a chat model, because those probabilities wouldn't be calibrated.

## Feedback and tuning thresholds

Set `DATA_DIR` (and mount it as a volume) to record:
- every decision to `events.jsonl`, using the same JSON as `frigate/decisions/events`, including its `id`;
- every vote to `feedback.jsonl`.

Votes arrive on `frigate/decisions/feedback`:

```json
{"id": "<event id>", "vote": "up" | "down", "user": "optional", "source": "optional"}
```

[`ha/feedback_buttons.yaml`](ha/feedback_buttons.yaml) wires 👍/👎 buttons on Telegram notifications to that topic.
The last vote for an event wins, so people can change their mind. Then run:

```bash
docker exec frigate-decisions frigate-decisions-report --since 2026-11-01 --model gemini-decision-2
```

For each camera, question set and model, the report shows:
- the number of 👍, 👎 and unrated runs;
- how each answer differs between 👍 and 👎 runs: mean, minimum and maximum for yes/no and score questions, counts for choice questions;
- every 👎 run in full, so you can pick thresholds from your own footage.

## Configuration

Environment variables are listed in [`.env.example`](.env.example). Question sets, camera rules and schedules go in
[`questions.example.yaml`](questions.example.yaml). Home Assistant automation examples are in [`ha/`](ha).

Tips:
- Use a dedicated project or key for this service. With Gemini, rate limits apply per Google Cloud project, not per key.
- Always give `choice` questions a catch-all option, because the probabilities must sum to 1 even when nothing fits.
- Tune thresholds on your own footage. The decisions APIs have no feedback endpoint, so use the feedback log (above) and set thresholds in your automations.
- Safety-related questions, such as a child near a pool, are an **extra signal only**. Never use them as a substitute for
  physical safety measures.

## Development

```bash
python -m venv .venv && .venv/bin/pip install -e .[dev]
.venv/bin/pytest
```

## License

MIT
