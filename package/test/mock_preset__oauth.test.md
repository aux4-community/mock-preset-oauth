# community/mock-preset-oauth

Proves that installing this package makes `aux4 mock preset oauth` available purely through
aux4's `global.aux4` profile merge — the `aux4/mock` core has zero knowledge of the preset.
The preset stands up a generic OAuth2/OIDC auth dance (token endpoint + bearer-gated
`/userinfo` + the RFC 6750 `invalid_token` 401 envelope) with one command.

The server is started inside the first test's `execute` block (not `beforeAll`, which the
harness would kill) and torn down in `afterAll` on a unique port. It is a detached process,
so it survives across the sibling `##` scenarios; each override scenario clears the stub
store first. All checks use plain `curl` with no external network.

```afterAll
aux4 mock stop --port 18785 2>/dev/null
pkill -f "18785" 2>/dev/null
true
```

## preset oauth via install alone

### should list oauth under mock presets

```execute
aux4 mock presets
```

```expect:partial
oauth
```

### should start the server and apply the oauth preset

```execute
aux4 mock start --port 18785
sleep 1
aux4 mock preset oauth --port 18785
```

```expect:partial
stub POST /token -> 200
```

### should return an OAuth2 token from the token endpoint

```execute
curl -s -X POST http://localhost:18785/api/token
```

```expect
{"access_token":"mock-access-token","expires_in":3600,"refresh_token":"mock-refresh-token","scope":"openid profile email","token_type":"Bearer"}
```

### should return the identity when a bearer token is present

```execute
curl -s -w "\n%{http_code}" http://localhost:18785/api/userinfo -H 'Authorization: Bearer sally-token'
```

```expect
{"email":"sally@example.com","name":"Sally","sub":"1234567890"}
200
```

### should return a 401 invalid_token envelope without a bearer token

```execute
curl -s -w "\n%{http_code}" http://localhost:18785/api/userinfo
```

```expect
{"error":"invalid_token","error_description":"The access token is missing or invalid"}
401
```

## overrides: pin a known token and identity

### should re-apply the oauth preset with overrides

```execute
aux4 mock reset --port 18785 --stubs true
aux4 mock preset oauth --port 18785 --accessToken TOK123 --email devon@corp.io --user "Devon"
```

```expect:partial
stub POST /token -> 200
```

### should return the overridden token

```execute
curl -s -X POST http://localhost:18785/api/token
```

```expect
{"access_token":"TOK123","expires_in":3600,"refresh_token":"mock-refresh-token","scope":"openid profile email","token_type":"Bearer"}
```

### should return the overridden identity with a bearer token

```execute
curl -s http://localhost:18785/api/userinfo -H 'Authorization: Bearer devon-token'
```

```expect
{"email":"devon@corp.io","name":"Devon","sub":"1234567890"}
```

## layering: a preset coexists with a later business stub

### should apply the preset then a profile business stub

```execute
aux4 mock reset --port 18785 --stubs true
aux4 mock preset oauth --port 18785
aux4 mock stub --port 18785 --method GET --path /api/v1/profile --status 200 --body '{"id":"u_1","plan":"pro"}'
```

```expect:partial
stub GET /api/v1/profile -> 200
```

### should still serve the preset token endpoint

```execute
curl -s -X POST http://localhost:18785/api/token
```

```expect
{"access_token":"mock-access-token","expires_in":3600,"refresh_token":"mock-refresh-token","scope":"openid profile email","token_type":"Bearer"}
```

### should serve the layered profile business endpoint

```execute
curl -s -w "\n%{http_code}" http://localhost:18785/api/api/v1/profile -H 'Authorization: Bearer sally-token'
```

```expect
{"id":"u_1","plan":"pro"}
200
```
