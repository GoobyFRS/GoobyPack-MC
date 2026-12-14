---
name: mojang-api
description: Use Mojang and Minecraft Services APIs for Minecraft player profiles, UUIDs, textures, authentication, and account settings.
---

# Mojang API

Use this skill when a task involves querying Minecraft player data or calling Mojang/Minecraft Services endpoints.

## Rules

- Prefer unauthenticated read endpoints for public profile data.
- Treat UUIDs as hyphenless or hyphenated values according to the endpoint's documented format.
- Send `Content-Type: application/json` for JSON request bodies.
- Never print, commit, or log access tokens, private keys, XSTS tokens, or other credentials.
- Check response status before parsing JSON. Successful responses may be JSON or empty `204 No Content`.
- Respect rate limits. The general limit is about 200 requests per IP per 2 minutes; some endpoints have stricter limits.
- Use the current Minecraft Wiki reference before relying on an endpoint, schema, or limit.

## Public profile lookups

### Name to UUID

```http
GET https://api.mojang.com/users/profiles/minecraft/jeb_
```

Example response:

```json
{
  "name": "jeb_",
  "id": "853c80ef3c3749fdaa49938b674adae6"
}
```

The lookup is case-insensitive; the returned name preserves the player's case. A missing player returns `404`.

### UUID to profile name

```http
GET https://api.minecraftservices.com/minecraft/profile/lookup/853c80ef3c3749fdaa49938b674adae6
```

The response uses the same profile shape as the name lookup.

### Batch name lookup

```http
POST https://api.mojang.com/profiles/minecraft
Content-Type: application/json

["jeb_", "notch"]
```

The request contains 1–10 names. Unknown names are omitted from the response.

## Textures

```http
GET https://sessionserver.mojang.com/session/minecraft/profile/853c80ef3c3749fdaa49938b674adae6?unsigned=false
```

The response contains a `properties` array. The `textures` property's `value` is Base64-encoded JSON:

```json
{
  "timestamp": 1653838459263,
  "profileId": "853c80ef3c3749fdaa49938b674adae6",
  "profileName": "jeb_",
  "textures": {
    "SKIN": {
      "url": "http://textures.minecraft.net/texture/<texture-hash>"
    }
  }
}
```

When `unsigned=false`, a `signature` is included and should be verified when authenticity matters. `CAPE` and skin metadata are optional.

## Authenticated operations

Minecraft Services account and profile operations require:

```http
Authorization: Bearer <minecraft-access-token>
```

Do not implement authentication by asking users to paste tokens into source files. Keep tokens in a secret manager or environment variable and redact them from diagnostics.

Common authenticated endpoints include:

- `GET /minecraft/profile` — query the authenticated profile.
- `GET /entitlements/license?requestId=<uuid>` — check game entitlements.
- `GET /player/attributes` — query account privileges and preferences.
- `POST /minecraft/profile/skins` — change or upload a skin.
- `DELETE /minecraft/profile/skins/active` — reset the active skin.
- `DELETE /minecraft/profile/capes/active` — hide the active cape.

The base URL for these endpoints is `https://api.minecraftservices.com`.

## Error handling

Expect non-2xx responses with an error object such as:

```json
{
  "error": "Not Found",
  "errorMessage": "No profile was found"
}
```

Handle at least:

| Status | Meaning |
| --- | --- |
| `400` | Invalid argument or request JSON |
| `401` | Missing or invalid authentication |
| `403` | Forbidden or invalid token |
| `404` | Endpoint or profile not found |
| `415` | Missing or incorrect `Content-Type` |
| `429` | Rate limit exceeded |

Use bounded retries with backoff for `429`; do not repeatedly retry malformed requests.

## Source

Examples and endpoint notes are adapted from the [Minecraft Wiki: Mojang API](https://minecraft.wiki/w/Mojang_API), licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Verify the live reference because Mojang endpoints, authentication flows, and limits can change.
