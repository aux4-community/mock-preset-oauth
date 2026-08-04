#### Description

The `oauth` command registers a **generic** OAuth2/OIDC auth dance on a running `aux4/mock` server in one shot, so a test can stand up the boilerplate and then stub only the business endpoints it cares about. Use it for any OAuth2/OIDC provider not covered by a vendor-specific preset. It is contributed to `aux4/mock`'s `mock:preset` profile by installing this package — the mock core ships no presets.

It registers three stubs by calling `aux4 mock stub` once per endpoint:

- **`POST /token`** → `200` OAuth2 token response (`access_token`, `refresh_token`, `scope: openid profile email`, `token_type`).
- **`GET /userinfo`** → `200` OIDC identity JSON (`sub`, `email`, `name`), gated on `Authorization: Bearer *`; plus a bare `401` fallback with an RFC 6750 `invalid_token` envelope.

The `/userinfo` endpoint is two stubs on the same path: a happy path gated on any bearer token and a fallback returning the `401`. So a request with a bearer token gets the identity; one without gets the `invalid_token` error shape.

The preset is **additive** — it only calls `mock stub`, so it never clears existing stubs and layers cleanly with your own business stubs.

#### Usage

```bash
aux4 mock preset oauth [--port 7070] [--name <handle>] [--stateDir <dir>] \
  [--accessToken <token>] [--email <email>] [--user <name>]
```

--port          Port of the running mock server, derives stateDir (default: 7070)
--name          Address the server by handle instead of port (precedence over --port)
--stateDir      Explicit state directory (highest precedence)
--accessToken   Token returned by POST /token (default: mock-access-token)
--email         Email in the userinfo response (default: sally@example.com)
--user          Name in the userinfo response (default: Sally)

#### Example

```bash
aux4 mock start --port 8080
aux4 mock preset oauth --port 8080
```

```text
stub POST /token -> 200
stub GET /userinfo -> 200
stub GET /userinfo -> 401
```

```bash
curl -s http://localhost:8080/api/userinfo -H 'Authorization: Bearer x'
# {"email":"sally@example.com","name":"Sally","sub":"1234567890"}

curl -s http://localhost:8080/api/userinfo
# {"error":"invalid_token","error_description":"The access token is missing or invalid"}
```
