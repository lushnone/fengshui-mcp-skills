# OAuth 2.1 with PKCE

The MCP endpoints use OAuth 2.1 with PKCE. There is no API key to copy into the client. The service is the OAuth authorization server, and Laravel Passport issues the tokens.

## Discovery

```
GET https://fengshui.tools/.well-known/oauth-authorization-server
GET https://fengshui.tools/.well-known/oauth-protected-resource
GET https://fengshui.tools/.well-known/oauth-protected-resource/mcp/bazi
```

The protected-resource metadata tells the client which authorization server to use for a given MCP URL.

## Client registration

Use dynamic registration if the client supports it:

```
POST https://fengshui.tools/oauth/register
Content-Type: application/json

{
  "client_name": "My MCP client",
  "redirect_uris": ["http://127.0.0.1:PORT/callback"],
  "token_endpoint_auth_method": "none",
  "grant_types": ["authorization_code", "refresh_token"],
  "response_types": ["code"]
}
```

Alternatively, the operator can register a public client once with `php artisan passport:client --public --name="..."`. Use PKCE with the `S256` challenge method either way.

## Authorization

Generate a high entropy `code_verifier` of 43 to 128 characters using `A-Z a-z 0-9 - . _ ~`. Compute `code_challenge = BASE64URL(SHA256(ASCII(code_verifier)))`.

```
GET https://fengshui.tools/oauth/authorize
  ?response_type=code
  &client_id=CLIENT_ID
  &redirect_uri=http://127.0.0.1:PORT/callback
  &code_challenge=CODE_CHALLENGE
  &code_challenge_method=S256
  &state=RANDOM_STATE
```

The user signs in with the email code sent by the site and approves the MCP client. Check `state` on return.

## Token exchange

```
POST https://fengshui.tools/oauth/token
Content-Type: application/json

{
  "grant_type": "authorization_code",
  "client_id": "CLIENT_ID",
  "redirect_uri": "http://127.0.0.1:PORT/callback",
  "code": "AUTHORIZATION_CODE",
  "code_verifier": "CODE_VERIFIER"
}
```

Store the returned `access_token` and `refresh_token` locally. Use the refresh token grant when the access token expires.

## Calling MCP

Send the token on every request to the chosen endpoint:

```
POST https://fengshui.tools/mcp/bazi
Authorization: Bearer ACCESS_TOKEN
Content-Type: application/json
```

Initialize first, then call `tools/list` to read the current schemas, then `tools/call`. The tool list and its input schema are the source of truth. Do not cache a hand-written copy of the schemas.

## Common errors

| Symptom | Cause | What to do |
|---|---|---|
| 401 on `/mcp/*` | Missing or expired bearer token | Refresh the token, then retry `initialize` |
| Unsupported grant type | Client registered as confidential | Register a public client with `token_endpoint_auth_method: none` |
| Invalid `code_challenge` | Verifier and challenge do not match | Recompute challenge with S256 and restart authorization |
| Tool returns a credits message | Daily free allowance used up | Tell the user, point to the pricing page, do not loop retries |
| `LOCKED` tool returned | Tool not served at current tier | Treat it as unavailable, choose a served alternative |
