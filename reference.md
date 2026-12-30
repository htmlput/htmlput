# htmlput HTTP reference

Base `https://www.htmlput.com`. Owner calls use `Authorization: Bearer $HP_API_KEY`.
Always send `User-Agent: htmlput-agent-cli/1.0` — Cloudflare blocks default
Python/Java user agents.

`accessType` is `public`, `password`, or `claim`. `password` requires `accessPassword`. `claim` is one-code-per-person access (visitors redeem `cl_…`); no password.

| Method | Path | Notes |
|---|---|---|
| GET | /api/v1/hosting/pages | list, newest first: `page` (from 1), `pageSize` (1–100, default 20), optional `kind` (`html`\|`bundle`), `title`. `totalCount` only when `page` is 1; stop when a response has fewer than `pageSize` items |
| GET | /api/v1/hosting/pages/{id} | read |
| POST | /api/v1/hosting/pages | `{title, htmlContent, accessType, accessPassword?}`. Optional `onPublicProfile`, `profileCategoryId`, `tagNames` list the work on `/u/{slug}` and need an Ultra API key. A lower plan still creates the page and returns `publicProfileListing` |
| PUT | /api/v1/hosting/pages/{id} | same body as create. Listing fields follow the same Ultra rule; a lower plan leaves the current public-page listing unchanged |
| DELETE | /api/v1/hosting/pages/{id} | |
| GET | /api/v1/hosting/pages/{id}/download | `downloadSite`: own page as attachment. Uploaded site → `application/zip`; pasted page → `text/html`. Every plan; owner key only; access type does not matter. `404 HOST_CONTENT_NOT_FOUND` if the files are gone |
| POST | /api/v1/hosting/pages/bundle | multipart, `mode=zip`, file part named `file`; optional `accessPassword`. Optional `onPublicProfile`, `profileCategoryId`, `tagNames` list the site on `/u/{slug}` and need an Ultra API key. Pro can still upload; a lower listing plan returns `publicProfileListing` |
| PUT | /api/v1/hosting/pages/{id}/bundle | multipart, same as above. Re-upload does not change public-page listing; use `PUT …/public-profile` |
| GET | /api/v1/hosting/claim-codes/credits | `{ data.canCreate, … }` — how many `cl_…` codes you can still mint |
| POST | /api/v1/hosting/pages/{id}/claim-codes | `{ count?, batch?, channel? }` → `{ data.codes:[{ code: "cl_…" }] }` (page must be `accessType: claim`; plaintext only here) |
| GET/PATCH | /api/v1/me/public-profile | Ultra API key. Read or update display name, bio, and profile fields. Website sessions are not plan-gated |
| GET | /api/v1/me/public-profile/slug-availability | Ultra API key. `?slug=` |
| POST | /api/v1/me/public-profile/slug | Ultra API key. Set the `/u/{slug}` address |
| GET/POST | /api/v1/me/public-profile/social-links | Ultra API key |
| DELETE | /api/v1/me/public-profile/social-links/{id} | Ultra API key |
| POST | /api/v1/me/public-profile/avatar | Ultra API key. multipart `file` |
| POST/DELETE | /api/v1/me/public-profile/cover | Ultra API key |
| GET/POST | /api/v1/me/public-profile/categories | Ultra API key |
| PATCH/DELETE | /api/v1/me/public-profile/categories/{id} | Ultra API key |
| GET/POST | /api/v1/me/public-profile/tags | Ultra API key |
| PATCH/DELETE | /api/v1/me/public-profile/tags/{id} | Ultra API key |
| PUT | /api/v1/hosting/pages/{id}/public-profile | Ultra API key. List or unlist a work on `/u/{slug}`: `{ onPublicProfile, profileCategoryId?, tagNames? }`. The public page is `https://www.htmlput.com/u/{slug}` |
| POST/DELETE | /api/v1/hosting/pages/{id}/profile-cover | Ultra API key. Cover image for a listed work |
| GET | /api/v1/public/profiles/{slug} | Public read of `/u/{slug}`. No API key |
| POST | /api/v1/public/profiles/{slug}/view | Public view count. No API key |
| PUT | /api/v1/pages/{fileKey}/kv/settings | `{"enabled":true}` → returns `writeToken`; review: `{"enabled":true,"schema":{"requireReview":true,"fields":[{…, guestVisible}]}}`; authorize: `"login":{"enabled":true}` inside `schema`. Field `guestVisible` controls `/kv/public` projection on **public** rows |
| GET | /api/v1/pages/{fileKey}/kv | owner list; query `cursor`, `limit` (max 100). Includes **private rows with full values**; `privateRowCount` |
| GET | /api/v1/pages/{fileKey}/kv/public | visitor read, approved **public** rows only; `limit` (1–100, default 100) + `cursor` / `nextCursor`; values projected to `guestVisible` fields (full object if no field schema) |
| GET | /api/v1/pages/{fileKey}/kv/mine | page session `hp_pst_…`; caller's rows only |
| POST | /api/v1/pages/{fileKey}/kv | writeToken (anonymous; optional `visibility` `public`\|`private`; **blocked** when `login.enabled` → `KV_ANON_WRITE_DISABLED`) **or** `hp_pst_…` (owner rows; optional `visibility`) **or** owner `hp_live_…` |
| DELETE | /api/v1/pages/{fileKey}/kv/{key} | page session (own row) or owner |
| POST | /api/v1/pages/{fileKey}/kv/{key}/review | `{"status":"approved"\|"rejected"}` |
| POST | /api/v1/pages/{fileKey}/kv/rotate-token | new write token |
| GET | /api/v1/pages/{fileKey}/kv/users | owner; masked authorizees |
| POST | /api/v1/pages/{fileKey}/kv/users/{userId}/ban | owner; `{ reason? }` — revoke consent + sessions |
| POST | /api/v1/pages/{fileKey}/kv/users/{userId}/unban | owner; delete ban row only |
| POST | /api/v1/pages/{fileKey}/auth/exchange | `{ code }` → `{ token, expiresAt, user:{id,name} }` |
| POST | /api/v1/pages/{fileKey}/auth/silent | cookie `credentials:include`; else `AUTH_SILENT_DENIED` |
| GET | /api/v1/pages/{fileKey}/auth/me | page session → `{ id, name }` |
| POST | /api/v1/pages/{fileKey}/auth/logout | revoke current page session |
| GET | /api/v1/me/page-authorizations | main-site session; History「已授权」 |
| DELETE | /api/v1/me/page-authorizations/{fileKey} | revoke consent + sessions for that page |

Browser authorize UI (not JSON): `GET /auth/page?fileKey&return&state` (same-tab). Unauthenticated → `/login?next=…&autoGrant=1`; success → `#hp_code=` on `return`. Legacy `mode=popup` still served if requested.

HTTP status by error: size and storage errors (`HOST_PASTE_TOO_LARGE`, `HOST_QUOTA_EXCEEDED`, every `HOST_BUNDLE_*` check) are `400`, never `413`; `KV_LIMIT` is `402`; `KV_USER_LIMIT` and `KV_NICK_TAKEN` are `409`; `API_PLAN_REQUIRED` is `403` with `requiredPlan`; `API_RATE_LIMITED` is `429` with `Retry-After`; unexpected failures are `500 HOST_SERVER_ERROR`. The full table is in [SKILL.md](SKILL.md) and the OpenAPI description.

Useful `code`s: `KV_DISABLED`, `KV_ANON_WRITE_DISABLED` (write-token while `login.enabled` on `POST …/kv`; response includes `message`), `KV_LOGIN_REQUIRED`, `KV_LOGIN_DISABLED`, `KV_SESSION_EXPIRED`, `KV_NOT_OWNER`, `KV_USER_LIMIT`, `KV_USER_BANNED`, `AUTH_CODE_INVALID`, `AUTH_SILENT_DENIED`, `USE_KV_PUBLIC`.

Data replies quota is an account lifetime cap for **every new key** (public or private) (Free 100, Plus 10,000, Pro 100,000, Ultra 1,000,000). Soft-delete does not free. One value is plan-tiered (Free 10KB · Plus 32KB · Pro 64KB · Ultra 128KB UTF-8 of `JSON.stringify(value)`).
