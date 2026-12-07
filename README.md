# Payload GitHub Auth

[![CI](https://github.com/larssont/payload-github-auth/actions/workflows/ci.yml/badge.svg)](https://github.com/larssont/payload-github-auth/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/@larssont/payload-github-auth.svg)](https://www.npmjs.com/package/@larssont/payload-github-auth)
[![license](https://img.shields.io/npm/l/@larssont/payload-github-auth.svg)](LICENSE.md)

GitHub App login for the Payload CMS admin. The plugin adds a “Sign in with GitHub” button to the login page, verifies the user’s GitHub email, creates or links the Payload user, and mints a normal Payload session. It runs GitHub-only by default; set `allowPasswordLogin: true` to keep the local email/password strategy.

> Status: `0.1.0`, Payload 4 beta. ESM-only, Node `>=26.13.1`.

## What it does

- Uses a GitHub App user authorization flow with state and PKCE.
- Accepts only a verified GitHub email, preferring the primary address.
- Requires an access rule: verified email, org, or `org/team-slug`.
- Assigns a required `defaultRole` and refuses `deniedRoles`.
- Installs a `github-jwt` session strategy with logout revocation and refresh extension.
- Sends a login notification email with the time, IP, and browser, never the token.
- Stores no GitHub access token and no password for GitHub-only users.
- Finishes the callback on a same-origin page before entering the admin, so Payload accepts the session cookie after the cross-site redirect from GitHub ([payloadcms/payload#16031](https://github.com/payloadcms/payload/issues/16031)).

## Requirements

- Payload 4 beta and React 19.
- Node `>=26.13.1`.
- An auth-enabled users collection with a singular `role` select field. The configured `defaultRole` must be one of its options; a `roles` array is not supported.
- A GitHub App.

## Install

```bash
pnpm add @larssont/payload-github-auth
pnpm payload generate:importmap
pnpm payload generate:types
```

Import the button styles in the CSS file your admin already uses:

```css
@import "@larssont/payload-github-auth/client.css";
```

### Migrations

By default, vanilla Payload auth already creates `email` and `sessions`. The plugin keeps them (and adds them only if missing) and adds `github_id`. With `allowPasswordLogin: false` (the default), it also disables the local password strategy, so the same migration drops Payload’s `salt`/`hash` and password-reset fields if they exist. Back up first, and set `allowPasswordLogin: true` if existing users still need password login.

In development, Payload’s schema push handles the changes. In production with an SQL adapter, generate and run a migration in your app before deploying ([Payload migrations](https://payloadcms.com/docs/database/migrations)):

```bash
pnpm payload migrate:create add-github-auth
pnpm payload migrate
```

## Quick start

```ts
import { buildConfig } from "payload"
import { githubAuthPlugin, parseAdminEmails } from "@larssont/payload-github-auth"

export default buildConfig({
  admin: { user: "users" },
  collections: [Users],
  plugins: [
    githubAuthPlugin({
      clientId: process.env.GITHUB_CLIENT_ID!,
      clientSecret: process.env.GITHUB_CLIENT_SECRET!,
      access: { email: parseAdminEmails(process.env.GITHUB_EMAILS) },
      defaultRole: "editor",
      serverUrl: process.env.PAYLOAD_PUBLIC_SERVER_URL!,
    }),
  ],
  serverURL: process.env.PAYLOAD_PUBLIC_SERVER_URL,
})
```

Minimal users collection:

```ts
import type { CollectionConfig } from "payload"

export const Users: CollectionConfig = {
  slug: "users",
  auth: true,
  fields: [{ name: "role", type: "select", required: true, options: ["admin", "editor"] }],
}
```

The plugin adds `github_id` and, when missing, `email` and `sessions`; it also installs the `github-jwt` strategy. The local email/password strategy is disabled unless `allowPasswordLogin: true`; GitHub-created users then receive a random password hash they never use, while users who set a password can still use password login.

## GitHub App

Create a GitHub **App** with **Webhooks off**. Set its **Redirect URI** to:

```
<serverUrl>/api/<usersSlug>/oauth/github/callback
```

With the default `usersSlug`, add the local and production URLs (GitHub Apps allow up to 10):

```
http://localhost:3000/api/users/oauth/github/callback
https://your-cms.example/api/users/oauth/github/callback
```

Required permissions:

| Permission                | Level | When                             |
| ------------------------- | ----- | -------------------------------- |
| Account → Email addresses | Read  | Always; `/user/emails` needs it. |
| Organization → Members    | Read  | Only for `org` or `team` rules.  |

Set `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET`. The plugin uses the user authorization flow and does not need the app’s private key. For `org` or `team` rules, install the app on the organization with **Members: read**; the plugin uses the user token to read `/user/orgs` and team membership. Email-only login does not require installation.

<details>
<summary>Registration links and token lifetime</summary>

- **Registration:** use [email-only login](https://github.com/settings/apps/new?name=payload-github-auth&description=GitHub%20App%20login%20for%20the%20Payload%20CMS%20admin&url=https%3A%2F%2Fgithub.com%2Flarssont%2Fpayload-github-auth&public=false&webhook_active=false&emails=read) or [`org`/`team` rules](https://github.com/settings/apps/new?name=payload-github-auth&description=GitHub%20App%20login%20for%20the%20Payload%20CMS%20admin&url=https%3A%2F%2Fgithub.com%2Flarssont%2Fpayload-github-auth&public=false&webhook_active=false&emails=read&members=read) (Members: read). Change the name if GitHub says it is taken; the links only prefill the form.
- **Redirect URI and secret:** set the redirect URI and generate the client secret yourself.
- **Token lifetime:** _Expire user authorization tokens_ does not affect the plugin. The token is used only during the callback and then discarded. `scope=offline_access` requests an expiring token and a refresh token, but the plugin ignores the refresh token, so either setting works.
- **Webhooks and local development:** webhooks are not used, and no tunnel is needed because GitHub redirects straight to localhost.
- **Multiple orgs:** if the app is “Only on this account”, create it under the org or allow installation on other accounts.

</details>

## Access rules

`access` is required. It can be one rule, a shorthand list (defaults to `match: "any"`), or an explicit set:

```ts
access: { email: parseAdminEmails(process.env.GITHUB_EMAILS) }

// any rule grants access
access: [
  { email: parseAdminEmails(process.env.GITHUB_EMAILS) },
  { team: "acme/engineering" },
]

// all rules must pass
access: { match: "all", rules: [{ email: (email) => email.endsWith("@acme.com") }, { org: "acme" }] }
```

A rule is exactly one of:

| Rule        | Matches                                               |
| ----------- | ----------------------------------------------------- |
| `{ email }` | A verified GitHub email; a string list or a function. |
| `{ org }`   | An organization login; a string or string list.       |
| `{ team }`  | A team as `org/team-slug`; a string or string list.   |

- `match` is `"any"` (default) or `"all"`.
- Rules run after a verified email is selected, before a user is created or linked.
- Org rules use `/user/orgs`; team rules use the team membership endpoint (one request per team rule, including inherited child teams).
- Access is checked at login only: a removed org/team member keeps an existing session until it expires or is revoked.
- For a short revocation window, use a short `tokenExpiration` and leave `refreshTokens` off (the default).

`tokenExpiration` is a Payload auth option on the users collection, not a plugin option. Set `auth.tokenExpiration` in seconds; the default is `7200` (two hours). `auth.refreshTokens` is off by default; enabling it lets a session last `refreshTokens.expiration` (default 30 days) from the last refresh.

## Client IP

The rate limiter and login email read `ipAddress`, defaulting to `x-forwarded-for` with no trusted proxies and `/64` IPv6 grouping. A single-value header such as `x-real-ip` or `cf-connecting-ip` is used directly. For `x-forwarded-for`, the plugin walks from the right, skips `trustedProxies`, and takes the first untrusted address; if the chain is ambiguous, clients share one `"unknown"` bucket.

Common setups:

| Deployment                     | Configuration                                                      |
| ------------------------------ | ------------------------------------------------------------------ |
| Railway                        | `{ headers: ["x-real-ip"] }`                                       |
| Railway + Cloudflare           | `{ headers: ["cf-connecting-ip"] }`                                |
| nginx with a static proxy CIDR | `{ headers: ["x-forwarded-for"], trustedProxies: ["10.0.0.0/8"] }` |
| Direct clients, no proxy       | `{ headers: [] }` (one shared bucket)                              |

The plugin cannot read the socket address, so direct connections need a header set by your server or proxy for per-client limits. IPv4-mapped IPv6 is converted to IPv4; use `/56` for residential ISPs and `/128` only for controlled networks.

## Options

| Option               | Type                           | Description                                                                                                                                           |
| -------------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `clientId`           | `string`                       | GitHub App client ID.                                                                                                                                 |
| `clientSecret`       | `string`                       | GitHub App client secret.                                                                                                                             |
| `usersSlug`          | `string`                       | Auth collection slug. Defaults to `users`.                                                                                                            |
| `adminRoute`         | `string`                       | Admin route for the login redirect and completion page. Defaults to `config.routes.admin`, then `/admin`. Must be a path, not a URL.                  |
| `serverUrl`          | `string`                       | Public CMS origin. Defaults to `config.serverURL`; one of them is required.                                                                           |
| `access`             | `GithubAccessConfig`           | Required. One rule, a list, or `{ match, rules }`. See above.                                                                                         |
| `defaultRole`        | `string`                       | Required. Role assigned to a new GitHub user.                                                                                                         |
| `deniedRoles`        | `string[]`                     | Roles refused for GitHub sign-in. Defaults to `[]`.                                                                                                   |
| `githubClient`       | `GithubClient`                 | Optional GitHub transport for tests or a custom HTTP client. Custom clients must implement `fetchTeamMembership` and return `login` from `fetchUser`. |
| `onLogin`            | `(event) => Promise<void>`     | Override the default login notification email.                                                                                                        |
| `ipAddress`          | `IpAddressOptions`             | Client IP source for rate limiting and the login email. Defaults to `headers: ["x-forwarded-for"]`, `trustedProxies: []`, `ipv6Subnet: 64`.           |
| `rateLimit`          | `{ windowMs?, max? } \| false` | Per-process login rate limit. Defaults to 10 requests per 15 minutes. Uses `ipAddress`.                                                               |
| `appName`            | `string`                       | Name used in the login email. Defaults to `CMS`.                                                                                                      |
| `allowPasswordLogin` | `boolean`                      | Keep the local email/password strategy. Defaults to `false`. When enabled, GitHub-created users get a random, unusable password hash.                 |

`access` has no development bypass. An empty rule set is rejected at boot, and `defaultRole` cannot be in `deniedRoles`.

## Access helpers

`createGithubAuthAccess` is an optional convenience that encodes the plugin’s singular `role` assumption:

```ts
const { adminOnly, adminField, selfOrAdmin } = createGithubAuthAccess({
  adminRole: "admin",
})
```

Use `adminOnly` for `create`/`delete` or an admin-only collection, `adminField` on `role` and other sensitive fields for `create`/`update`, and `selfOrAdmin` for `read`/`update`/`delete`. `selfOrAdmin` restricts which documents a user can touch, not which fields, so pair it with `adminField` on `role`; otherwise a user can edit their own document’s unprotected fields. Write your own helpers if you use a `roles` array or a different role model.

## Security

- Only a verified GitHub email is accepted; the primary verified address is preferred.
- Access rules are enforced before a user is created or linked.
- The session cookie is `HttpOnly`, `SameSite=Lax`, host-only, and `Secure` in production.
- The JWT is verified with HS256, Payload’s `authVersion`, and the Payload secret; the session id must still exist on the user.
- Logout revokes the current session; refresh extends it. `POST /api/<usersSlug>/logout?allSessions=true` clears every session on REST; the admin UI does not expose it, and the server-function logout path does not pass it.
- Every sign-in sends a notification email with the time, IP, and browser, never the token.
- If no trustworthy client IP is found, clients share one rate-limit bucket rather than trusting a spoofable header.
- Button styles are a separate CSS file, not an inline `<style>` tag, so a strict `style-src` can work if the rest of the admin does not need inline styles.
- With `allowPasswordLogin: false`, no password or hash is stored for GitHub users. With `true`, the plugin generates a random password and Payload stores only its hash.
- The GitHub App uses fine-grained permissions instead of OAuth scopes; the user token and any refresh token are discarded after login.

Host responsibilities: use HTTPS, set a CSP and security headers, keep Payload and dependencies patched, protect `payload.secret` and the GitHub App client secret, enforce GitHub 2FA/org policy where needed, and protect the `role` field and users collection access.

## Limitations

- An existing user with no `github_id` can be linked to a GitHub account with the same verified email. The relink guard protects users that already have a `github_id`.
- The session store writes the whole `sessions` array; concurrent login/logout can lose or revive a session.
- The rate limiter is in-memory and per-process. Use one instance, a shared store, or proxy-level rate limiting for multiple instances.
- The plugin does not enable `__Host-` cookies; Payload shares `cookiePrefix` with its language cookie, which is not set with `Secure`.
- The plugin does not enforce GitHub 2FA or SAML SSO, and does not revoke the GitHub OAuth token at GitHub.
- The package assumes one users collection per app.

## Development

`just` wraps `pnpm`; `just --list` shows every recipe.

| Command                 | What it does                                                             |
| ----------------------- | ------------------------------------------------------------------------ |
| `just setup`            | Install dependencies, create `dev/.env`, generate dev files.             |
| `just dev`              | Start the dev app at `http://localhost:3000`.                            |
| `just check`            | Run Biome, Knip, and `tsc`.                                              |
| `just test`             | Run unit tests; pass a file or pattern.                                  |
| `just test-integration` | Run integration tests against Payload + SQLite.                          |
| `just build`            | Build into `dist/`.                                                      |
| `just ci`               | Run the checks CI runs.                                                  |
| `just publish`          | Publish (clean tree and npm login required), tag `v<version>`, and push. |

`just setup` and `just dev` create `dev/.env` from `dev/.env.example` and generate the Payload files. The generated `_payload` files are untracked; `payload-types.ts` and `routeTree.gen.ts` are tracked so `tsc` works on a fresh checkout.

Local development has no proxy, so the default `x-forwarded-for` header is absent and the rate limiter uses one shared bucket. The dev config sets `rateLimit: false`. Add the dev callback URL to the GitHub App: `http://localhost:3000/api/users/oauth/github/callback`.

PRs are welcome; run `just check` and `just test` before opening one.

## License

[MIT](LICENSE.md)
