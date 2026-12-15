# API call examples

Practical examples for calling the Query Disambiguation service locally or on the DataGEMS dev cluster.

## Base URLs

| Environment | Base URL |
|-------------|----------|
| Local | `http://localhost:8000` |
| Dev cluster | `https://datagems-dev.scayle.es/query-disambiguation` |

Replace `{BASE}` below with the URL for your environment.

---

## Authentication

Every endpoint except `/` and `/health` needs a DataGEMS access token whose realm roles include `dg_user`, `dg_admin` or `dg_system`. `GET /config/disambiguation` needs `dg_admin` or `dg_system`. Get a token on the dev cluster:

```bash
TOKEN=$(curl -sS "https://datagems-dev.scayle.es/oauth/realms/dev/protocol/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=password" \
  --data-urlencode "client_id=swagger-client" \
  --data-urlencode "username=$DG_USERNAME" \
  --data-urlencode "password=$DG_PASSWORD" \
  --data-urlencode "scope=openid datagems offline_access" | jq -r .access_token)
```

Without a token the service answers `401 MISSING_TOKEN`; without one of the roles, `403 FORBIDDEN` (see [Status & Error Codes](./error-codes.md)). Locally you can turn checks off with `AUTH_DISABLED=true`.

---

## Health, config, and models

```bash
curl {BASE}/health

curl -H "Authorization: Bearer $TOKEN" {BASE}/config/disambiguation

curl -H "Authorization: Bearer $TOKEN" {BASE}/llm/scayle/models
```

**Dev cluster:**

```bash
curl https://datagems-dev.scayle.es/query-disambiguation/health

curl -H "Authorization: Bearer $TOKEN" https://datagems-dev.scayle.es/query-disambiguation/config/disambiguation

curl -H "Authorization: Bearer $TOKEN" https://datagems-dev.scayle.es/query-disambiguation/llm/scayle/models
```

Interactive docs: `{BASE}/swagger` and `{BASE}/redoc`.

---

## Legacy JSON API

Endpoints: `POST /query_disambiguation`, `/query_disambiguation/scayle`, `/query_disambiguation/openai`.

All share the same flat request and response schema.

### Request body

```json
{
  "query": "Was there a heatwave in Europe recently?",
  "current_datetime": "2025-05-27T12:00:00",
  "llm_model": null
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `query` | Yes | Natural language query to analyze |
| `current_datetime` | No | Reference time for relative dates (`last month`, `yesterday`). Defaults to server time |
| `llm_model` | No | Scayle/OpenAI model for this request. See `GET /llm/scayle/models` |

### Basic call (configured pipeline)

```bash
curl -X POST "{BASE}/query_disambiguation" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "Was there a heatwave in Europe recently?",
    "current_datetime": "2025-05-27T12:00:00"
  }'
```

**Dev cluster:**

```bash
curl -X POST "https://datagems-dev.scayle.es/query-disambiguation/query_disambiguation" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "Was there a heatwave in Europe recently?",
    "current_datetime": "2025-05-27T12:00:00"
  }'
```

### With a specific Scayle model

```bash
curl -X POST "{BASE}/query_disambiguation" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "Temperature in Zurich last month?",
    "current_datetime": "2025-05-27T12:00:00",
    "llm_model": "qwen3"
  }'
```

### Force Scayle backend

```bash
curl -X POST "{BASE}/query_disambiguation/scayle" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "How windy was it near the coast yesterday?"}'
```

### Response shape

```json
{
  "result": {
    "general_notes": [
      {
        "aspect": "spatial",
        "description": "The query refers to Europe, which is outside supported country coverage.",
        "severity": "high"
      }
    ],
    "ambiguous_parts": [
      {
        "original_text": "Europe",
        "ambiguity_type": "spatial",
        "reason": "Macro-region; restrict to covered countries.",
        "rephrased_options": ["Spain", "Portugal", "Greece", "Switzerland"]
      }
    ],
    "suggested_queries": [
      "Was there a heatwave in Spain recently?"
    ],
    "overall_clarity": "low"
  },
  "llm_model": "qwen3"
}
```

---

## AP/PG-JSON API

Endpoint: `POST /query_disambiguation4ap`

Accepts a DataGEMS **Analytical Pattern** graph (see [data-model-management fixtures](https://github.com/datagems-eosc/data-model-management/tree/main/tests/query-disambiguation)).

The service reads the question from `Query_Disambiguation_Operator.properties.query`, runs the same pipeline as the legacy API, then returns the graph with:

- `ResultType` nodes (`properties.suggested_query`) linked via `output` edges
- `metadata` with `provider`, `reference_datetime`, `query`, and `result`

### Fixture file

From the repository root:

```
tests/fixtures/ap/query-disambiguation-request.json
tests/fixtures/ap/query-disambiguation-response.json   # expected output shape
```

### curl (use `@` to read the file)

```bash
# From dg-query-disambiguation repo root
curl -X POST "{BASE}/query_disambiguation4ap" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @tests/fixtures/ap/query-disambiguation-request.json
```

**Local:**

```bash
curl -X POST "http://localhost:8000/query_disambiguation4ap" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @tests/fixtures/ap/query-disambiguation-request.json
```

**Dev cluster:**

```bash
curl -X POST "https://datagems-dev.scayle.es/query-disambiguation/query_disambiguation4ap" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @tests/fixtures/ap/query-disambiguation-request.json
```

!!! note "curl file syntax"
    `-d @path/to/file.json` reads the file contents. Without `@`, curl sends the path as plain text.

### Optional overrides in the AP payload

```json
{
  "ap": {
    "nodes": [],
    "edges": []
  },
  "metadata": {
    "reference_datetime": "2025-05-27T12:00:00",
    "llm_model": "qwen3"
  }
}
```

You can also set `llm_model` on the `Query_Disambiguation_Operator` node properties, or use `startTime` / `metadata.reference_datetime` as the reference datetime.

### Response shape (abbreviated)

```json
{
  "ap": {
    "nodes": [
      {
        "id": "69ce4693-e71e-4616-9320-037c90a88859",
        "labels": ["Query_Disambiguation_Operator", "Operator"],
        "properties": {
          "query": "Was there a heatwave in Europe recently?",
          "endTime": "2026-03-17T10:44:17.829Z"
        }
      },
      {
        "id": "b15f0dda-d963-44db-8d49-07a11332a042",
        "labels": ["ResultType"],
        "properties": {
          "suggested_query": "Was there a heatwave in Spain recently?"
        }
      }
    ],
    "edges": [
      {
        "from": "69ce4693-e71e-4616-9320-037c90a88859",
        "to": "b15f0dda-d963-44db-8d49-07a11332a042",
        "labels": ["output"]
      }
    ]
  },
  "metadata": {
    "provider": "scayle",
    "reference_datetime": "2026-03-17T10:43:17.829Z",
    "query": "Was there a heatwave in Europe recently?",
    "result": {
      "general_notes": [],
      "ambiguous_parts": [],
      "suggested_queries": [],
      "overall_clarity": "low"
    }
  }
}
```

Visualize the graph with [dmm-ap-debugger](https://github.com/datagems-eosc/dmm-ap-debugger) (upload the JSON; it unwraps `ap` automatically).

---

## Python

```python
import json
from pathlib import Path

import requests

BASE = "https://datagems-dev.scayle.es/query-disambiguation"
HEADERS = {"Authorization": f"Bearer {TOKEN}"}  # TOKEN: see Authentication above

# Legacy JSON
response = requests.post(
    f"{BASE}/query_disambiguation",
    json={
        "query": "Was there a heatwave in Europe recently?",
        "current_datetime": "2025-05-27T12:00:00",
    },
    headers=HEADERS,
    timeout=120,
)
response.raise_for_status()
data = response.json()
print(data["result"]["suggested_queries"])

# AP/PG-JSON
payload = json.loads(
    Path("tests/fixtures/ap/query-disambiguation-request.json").read_text()
)
response = requests.post(
    f"{BASE}/query_disambiguation4ap",
    json=payload,
    headers=HEADERS,
    timeout=120,
)
response.raise_for_status()
data = response.json()
print(data["metadata"]["result"]["suggested_queries"])
for node in data["ap"]["nodes"]:
    if "ResultType" in node.get("labels", []):
        print(node["properties"].get("suggested_query"))
```

---

## Language pilot API

`POST /query_disambiguation/language` checks a historical or cross-lingual question, finds the concepts and the slices to compare (periods or languages), and stops questions about periods before the indexed archives (1800) with a clarification.

Send the datasets you will search as `corpora`: each slice then gets the matching `corpus_id`. Without `corpora`, `corpus_id` is empty and you choose the datasets yourself. The service has no dataset ids of its own.

```bash
curl -X POST "https://datagems-dev.scayle.es/query-disambiguation/query_disambiguation/language" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "How did a marriage look like in the 1800s compared to now?",
    "use_llm": false,
    "corpora": [
      {"id": "<historical-dataset-id>", "languages": ["English"], "era": "historical", "period_start": 1800, "period_end": 1899},
      {"id": "<present-dataset-id>", "languages": ["English", "German", "French"], "era": "present"}
    ]
  }'
```

| `corpora` field | Required | Description |
|-------|----------|-------------|
| `id` | Yes | Dataset id, as you will search it |
| `era` | Yes | `historical` or `present` |
| `languages` | No | Languages of the dataset; used to match a slice's language |
| `period_start`, `period_end` | No | Years a historical dataset covers; used to match a slice's period |

Response (abbreviated):

```json
{
  "result": {
    "target_concepts": ["marriage"],
    "comparison_type": "temporal",
    "slices": [
      {"slice_id": "slice_1", "label": "19th century", "start_year": 1800, "end_year": 1899, "corpus_id": "<historical-dataset-id>"},
      {"slice_id": "slice_2", "label": "present", "start_year": 2026, "end_year": 2026, "corpus_id": "<present-dataset-id>"}
    ],
    "proceed": true,
    "overall_clarity": "high"
  },
  "llm_model": null
}
```

---

## Errors

Every error is a JSON object in the common DataGEMS format, for example:

```json
{
  "source": "dg-query-disambiguation",
  "code": "VALIDATION_ERROR",
  "visibility": "user",
  "message": "The request is not valid.",
  "context": {"errors": [{"field": "query", "message": "String should have at least 1 character"}]},
  "correlationId": "5f2c0e7a9b1d4c3e8a6f0b2d4e6a8c0e",
  "causes": []
}
```

Send your own `X-Correlation-Id` header to find a request in the logs; the service returns it in the header and the body. All codes are listed in [Status & Error Codes](./error-codes.md).
