# Security

## Authentication

Protected endpoints need a DataGEMS access token (a JWT from the DataGEMS Keycloak realm) in the `Authorization: Bearer` header. The service checks:

- the **signature**, against the identity provider's public keys (`OIDC_ISSUER_URL`);
- the **issuer**, which must equal `OIDC_ISSUER_URL`;
- the **expiry**: `exp` and `iat` must be present, and the token must not have expired;
- the **audience**, when `OIDC_AUDIENCE` is set: it must be in `aud`, or be the client the token was issued to (`azp`).

Authentication **fails closed**: if `OIDC_ISSUER_URL` is not configured, protected endpoints answer `503 AUTH_NOT_CONFIGURED` instead of letting calls through. `AUTH_DISABLED=true` turns the checks off for local development and tests only; it is never set in a deployment.

## Authorization

The service reads the static realm roles from the validated token (`realm_access.roles`).

| Endpoint | Roles accepted |
|---|---|
| `GET /`, `GET /health` | Public |
| `GET /llm/scayle/models` | `dg_user`, `dg_admin` or `dg_system` |
| `POST /query_disambiguation`, `/query_disambiguation/scayle`, `/query_disambiguation/openai`, `/query_disambiguation/language`, `/query_disambiguation4ap` | `dg_user`, `dg_admin` or `dg_system` |
| `GET /config/disambiguation` | `dg_admin` or `dg_system` (it shows internal settings) |

A valid token without an accepted role gets `403 FORBIDDEN`. `dg_dataset-curator` and `dg_dataset-uploader` have no meaning here: the service does not process or onboard datasets.

## Dataset-level permissions

None apply. The service works only on the text of a question. It reads no dataset and no dataset metadata, so it does not check dataset context grants. The `corpora` of the language endpoint are ids chosen by the caller, which the service only copies into the matching slices.

## Other measures

- Error responses never contain exception text, hosts, credentials or file paths; details are logged under the request's `correlationId` (see [Status & Error Codes](./error-codes.md)).
- Browser cross-origin calls are off unless `CORS_ALLOW_ORIGINS` lists the allowed origins; credentials are never allowed cross-origin, since tokens travel in the `Authorization` header.
