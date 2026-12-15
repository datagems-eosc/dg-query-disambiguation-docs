# Status & Error Codes

The service uses HTTP status codes with their usual meaning. Every `4XX` and `5XX` response has a JSON body in the common DataGEMS error format:

```json
{
  "source": "dg-query-disambiguation",
  "code": "FORBIDDEN",
  "visibility": "user",
  "message": "You are not allowed to use this service.",
  "correlationId": "5f2c0e7a9b1d4c3e8a6f0b2d4e6a8c0e",
  "causes": []
}
```

| Field | Meaning |
|---|---|
| `source` | Always `dg-query-disambiguation` |
| `code` | Stable code from the table below; build logic on it, not on `message` |
| `visibility` | `user`: the message is written for end users and can be shown as is. `system`: for integrators and operators |
| `message` | Short description in English. It never contains exception text, hosts or other internals |
| `context` | Optional details, e.g. `context.errors` for invalid fields |
| `correlationId` | The request's id in the service logs. Taken from the caller's `X-Correlation-Id` (or `X-Request-Id`) header when present, otherwise generated; also returned in the `X-Correlation-Id` response header |
| `causes` | Errors of called DataGEMS services. Empty: this service calls no other DataGEMS service (the LLM and Duckling are reported with this service's own codes) |

## Error codes

| Code | HTTP status | Visibility | Meaning | What the caller can do |
|---|---|---|---|---|
| `VALIDATION_ERROR` | 422 | user | The request body is not valid: a missing or empty `query`, a wrong type, an unknown `era` in `corpora`. `context.errors` lists each `field` and `message` | Fix the listed fields and send again |
| `INVALID_AP_PAYLOAD` | 400 | system | The AP/PG-JSON graph sent to `/query_disambiguation4ap` lacks the `Query_Disambiguation_Operator` node or a node it needs. `context.reason` says which | Send a graph that follows the query-disambiguation request shape |
| `INVALID_LLM_MODEL` | 400 | user | The requested `llm_model` is not available | Pick a model from `GET /llm/scayle/models`, or leave `llm_model` out |
| `QUERY_NOT_PROCESSABLE` | 400 | user | The query could not be processed with the given settings | Check the query and the model, then try again |
| `MISSING_TOKEN` | 401 | system | No `Authorization: Bearer` header | Send a DataGEMS access token |
| `INVALID_TOKEN` | 401 | system | The token's signature, issuer, expiry or audience is not valid, or the token has expired | Get a new token from the DataGEMS identity provider |
| `FORBIDDEN` | 403 | user | The token has none of the roles this endpoint needs (see [Security](./security.md)) | Ask the DataGEMS administrators for the `dg_user` role |
| `NOT_FOUND` | 404 | system | Unknown path | Check the path in the [OpenAPI specification](./openapi.md) |
| `METHOD_NOT_ALLOWED` | 405 | system | The method is not supported on this path | Use the method listed in the specification |
| `INTERNAL_ERROR` | 500 | system | Unexpected error. Details are in the logs under `correlationId` | Retry later; report the `correlationId` if it persists |
| `LLM_UNAVAILABLE` | 502 | system | The language model service did not answer or returned an error | Retry later, or call with `use_llm: false` on the language endpoint |
| `DEPENDENCY_MISSING` | 503 | system | A component needed for this request is not installed in this deployment | Report it to the maintainers |
| `AUTH_NOT_CONFIGURED` | 503 | system | The deployment has no `OIDC_ISSUER_URL`, so protected endpoints refuse all calls | Report it to the operators of the deployment |

Other `4XX` statuses produced by the web framework use the code `HTTP_<status>` (for example `HTTP_413`).

## Success

`200 OK` with the endpoint's response body; see the [API overview](./api-overview.md) and the [call examples](./api-examples.md).
