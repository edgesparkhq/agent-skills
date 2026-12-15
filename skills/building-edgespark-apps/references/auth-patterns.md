# Auth Patterns

Auth is a managed service. The platform handles sessions, login flows, and user storage. Your app reads the current user through `auth` and configures providers declaratively via YAML.

Auth config lives in `configs/auth-config.yaml`. The schema is at the top of the file (`yaml-language-server` directive) — always check the schema for the latest supported fields.

Auth endpoints live under `/api/_es/auth/` — this is a platform-managed prefix used for callbacks, managed flows, and debugging. Normal browser app code should use `@edgespark/web`, not manual auth endpoint calls.

## Contents

- [Auth Config File](#auth-config-file)
- [Adding an OAuth Provider](#adding-an-oauth-provider)
- [OAuth Provider Reference](#oauth-provider-reference)
- [Callback URL](#callback-url)
- [Bring Your Own OIDC Provider](#bring-your-own-oidc-provider)
- [Server-Side Auth](#server-side-auth)
- [Web-Side Auth](#web-side-auth)
- [Google One Tap](#google-one-tap)

## Auth Config File

Source of truth: `configs/auth-config.yaml`

Workflow:

1. `edgespark auth pull` to get current server config locally (or `edgespark auth get` to inspect)
2. Edit `configs/auth-config.yaml`
3. `edgespark auth apply` to validate and push
4. `edgespark deploy` to activate

Rules:

- `auth apply` validates against the schema — invalid configs are rejected with specific field errors
- deploy does not auto-apply local auth config; `edgespark auth apply` is always explicit
- changes take effect on the next deploy

## Adding an OAuth Provider

Every OAuth provider follows the same pattern. The steps must happen in this order:

1. **Create the OAuth app** with the external provider (GitHub, Google, etc.)
2. **Set the client ID as a var**:
   ```bash
   edgespark var set <PROVIDER>_CLIENT_ID=<value>
   ```
3. **Set the client secret as a secret**:
   ```bash
   edgespark secret set <PROVIDER>_CLIENT_SECRET
   ```
   This prints a URL — the user must open it in a browser and enter the secret value there. Secret values never pass through the CLI.
4. **Add the key names to `src/defs/runtime.ts`**:
   ```ts
   export type VarKey =
     | "<PROVIDER>_CLIENT_ID";

   export type SecretKey =
     | "<PROVIDER>_CLIENT_SECRET";
   ```
5. **Enable the provider in `configs/auth-config.yaml`** with `clientIdVarRef` and `clientSecretRef`:
   ```yaml
   provider<Name>:
     config:
       clientIdVarRef: <PROVIDER>_CLIENT_ID
       clientSecretRef: <PROVIDER>_CLIENT_SECRET
     enabled: true
   ```
6. **Apply and deploy**:
   ```bash
   edgespark auth apply
   edgespark deploy
   ```

Trap: `config: {}` with `enabled: true` will fail validation. You must provide `clientIdVarRef` and `clientSecretRef` when a provider is enabled.

## OAuth Provider Reference

Key names are fixed per provider — you cannot choose arbitrary names.

| Provider | YAML key | clientIdVarRef | clientSecretRef | Extra fields |
|----------|----------|----------------|-----------------|--------------|
| Google | `providerGoogle` | `GOOGLE_CLIENT_ID` | `GOOGLE_CLIENT_SECRET` | — |
| GitHub | `providerGithub` | `GITHUB_CLIENT_ID` | `GITHUB_CLIENT_SECRET` | — |
| Apple | `providerApple` | `APPLE_CLIENT_ID` | `APPLE_CLIENT_SECRET` | `appBundleIdentifier` |
| Microsoft | `providerMicrosoft` | `MICROSOFT_CLIENT_ID` | `MICROSOFT_CLIENT_SECRET` | `tenantId` |
| GitLab | `providerGitlab` | `GITLAB_CLIENT_ID` | `GITLAB_CLIENT_SECRET` | — |
| Discord | `providerDiscord` | `DISCORD_CLIENT_ID` | `DISCORD_CLIENT_SECRET` | — |
| Facebook | `providerFacebook` | `FACEBOOK_CLIENT_ID` | `FACEBOOK_CLIENT_SECRET` | — |

Facebook does not always return an email (the account has none, it is unverified, or the user declined the `email` permission). Those users get a placeholder email ending in `@placeholder.invalid`; check `emailIsPlaceholder` on the server user before sending mail or showing the address.

## Callback URL

When creating the OAuth app with the external provider, set the authorization callback URL to:

```
https://<your-domain>/api/_es/auth/callback/<provider>
```

Where `<provider>` is the lowercase provider name: `google`, `github`, `apple`, `microsoft`, `gitlab`, `discord`, `facebook`.

## Bring Your Own OIDC Provider

Any OpenID Connect IdP can be added as a login button. The examples use the id `employee`; any id works.

1. Register a confidential client (authorization-code flow) at the IdP with callback `https://<your-domain>/api/_es/auth/callback/<id>`.
2. Set the credentials. Key names are `OIDC_<ID>_CLIENT_ID|SECRET`, with the id upper-cased and `-` → `_`. Add both to `VarKey` / `SecretKey` in `src/defs/runtime.ts`.
   ```bash
   edgespark var set OIDC_EMPLOYEE_CLIENT_ID=<value>
   edgespark secret set OIDC_EMPLOYEE_CLIENT_SECRET
   ```
3. Declare it in `configs/auth-config.yaml` (up to 5 entries, in button order):
   ```yaml
   providerOidc:
     - id: employee                   # ^[a-z][a-z0-9-]{1,30}$, not a built-in provider id
       name: Acme Staff               # button label, 1–40 chars
       enabled: true
       discoveryUrl: https://login.example.com/.well-known/openid-configuration   # HTTPS, exactly this suffix, no query
       clientIdVarRef: OIDC_EMPLOYEE_CLIENT_ID
       clientSecretRef: OIDC_EMPLOYEE_CLIENT_SECRET
       scopes: [openid, email, profile]   # default; add offline_access to turn on revalidate
       trustEmail: false                   # true: trust IdP email_verified and link to an existing user with that email
       exposeClaims: []                    # ID-token claims readable via auth.getOidcClaims
   ```
4. `edgespark auth apply`, then `edgespark deploy`. The managed UI shows "Continue with Acme Staff"; headless apps call `client.auth.signIn.social({ provider: "employee", callbackURL: "/dashboard" })`.

**Claims** (server):

```ts
const claims = await auth.getOidcClaims("employee"); // { employee_type: "fulltime" } | null
```

Returns only listed claims present in the ID token of the user's latest sign-in with that provider (not userinfo); `null` if the provider is not configured or the user never used it; throws without an authenticated user. Not a security boundary: the token is readable by the project's own SQL.

**Revalidation.** With `offline_access` in `scopes`, `revalidate` defaults on: once the access token expires (checked at most every 5 minutes), EdgeSpark refreshes it; `invalid_grant` deletes all that user's sessions. IdP outages never sign anyone out. Set `revalidate: false` to opt out. Don't add `offline_access` for Google (it rejects the scope).

**Limits.** The discovery `issuer` must equal `discoveryUrl` minus `/.well-known/openid-configuration` (a trailing `/` is allowed). ID tokens must be signed asymmetrically (no HS256), and templated issuers such as Entra `common` don't work. Use a tenant-specific URL. Sign-in fails if the IdP gives no email.

**Company login via an OIDC broker:** id `employee`, `discoveryUrl` pointing at the broker, `name: Acme 员工登录`, `trustEmail: true`, `offline_access` in `scopes` (departed employees are signed out within about an access-token lifetime), and `exposeClaims: [employee_type]`.

## Server-Side Auth

Path conventions control auth enforcement — no middleware needed:

| Path | `auth.user` | Use for |
|------|-------------|---------|
| `/api/*` | guaranteed non-null | protected routes |
| `/api/public/*` | user or `null` | optional auth |
| `/api/webhooks/*` | always `null` | external callbacks |

```ts
import { auth } from "edgespark/http";

// Protected — user guaranteed
app.get("/api/me", (c) => c.json({ id: auth.user!.id }));

// Public — check if logged in
app.get("/api/public/feed", (c) => {
  if (auth.isAuthenticated()) {
    // personalize for logged-in user
  }
});
```

## Web-Side Auth

Use `@edgespark/web` for all browser auth flows.

- Prefer `authUI.mount()` for managed login UI.
- For managed UI theming, use the `appearance` option with built-in `theme` presets and documented appearance variables.
- For custom or headless flows, use `client.auth` directly. Its surface is Better Auth-compatible with EdgeSpark-specific additions like `requireSession()` and `onSessionChange()`.
- Do not implement app auth by calling `/api/_es/auth/*` endpoints manually.
- Raw `/api/_es/auth/*` endpoints are platform-managed and useful for debugging or verification, not normal browser app code.
- Treat auth route wiring details as implementation internals unless you are debugging the platform itself.

`authUI.mount()` automatically shows enabled providers (email/password + OAuth buttons).

```tsx
import { client } from "@/lib/edgespark";

const ui = client.authUI.mount(container, {
  redirectTo: "/dashboard",
});
// cleanup: ui.destroy()
```

Managed auth theming example:

```ts
import {
  AUTH_UI_APPEARANCE_VARIABLE,
  AUTH_UI_THEME,
} from "@edgespark/web";

client.authUI.mount(container, {
  redirectTo: "/dashboard",
  appearance: {
    theme: AUTH_UI_THEME.DARK,
    variables: {
      [AUTH_UI_APPEARANCE_VARIABLE.PRIMARY]: "#d97d4a",
    },
  },
});
```

Notes:

- use `AUTH_UI_THEME` and `AUTH_UI_APPEARANCE_VARIABLE` constants instead of handwritten strings
- do not tell users to edit SDK CSS for routine managed auth light/dark or brand theming
- `className` is only a root CSS hook, not a typed design-token surface
- if the appearance object is first assigned to a variable, prefer `satisfies AuthUIAppearance` for stricter TypeScript checking
- if the app needs full UI ownership rather than constrained theming, switch to headless `client.auth`

For programmatic OAuth sign-in:

```ts
await client.auth.signIn.social({
  provider: "github",
  callbackURL: "/dashboard",
});
```

The managed auth UI picks up enabled providers automatically — no frontend changes needed when you add a new OAuth provider via the YAML config. Enable a provider in the YAML, apply, deploy, and the login page shows the new OAuth button. This is the declarative model: configure in YAML, not in code.

Important: `edgespark secret set` prints a secure URL. The human must open it in a browser to enter the secret value. Secret values never pass through CLI, agent context, or LLM API calls. Always show the URL to the user and tell them to complete the step in the browser.

## Google One Tap

`client.authUI.promptGoogleOneTap()` triggers Google's page-load prompt. Calling the function is the opt-in — no YAML flag, no `mount()` option, nothing else turns it on.

Requires Google fully configured per [Adding an OAuth Provider](#adding-an-oauth-provider). If credentials don't resolve server-side, the call is a no-op with a `console.error`.

```tsx
useEffect(() => {
  if (session) return;
  const prompt = client.authUI.promptGoogleOneTap({
    onUnavailable: () => setShowGoogleButton(true), // fall back to regular OAuth button
  });
  return () => prompt.cancel();
}, [session]);
```

Full options surface is `{ onSuccess?, onError?, onUnavailable? }`. After sign-in, `client.auth.onSessionChange` fires with the new session — same as every other auth method.

Traps:

- Use `onSessionChange` for app state. Duplicating into `onSuccess` causes drift between One Tap and other sign-in flows.
- Wire `onUnavailable` to the fallback button — it fires on FedCM cooldown, no Google accounts, dismissal, *and* when the GIS script is blocked (ad blocker / CSP). Don't use `onError` for fallback; that's for credential-exchange or server failures. Fallback handler calls `client.auth.signIn.social({ provider: "google" })`.
- `autoSelect`, `context`, `reason` enums, retry, `timeoutMs`, `container` aren't options. Surface is intentionally minimal.
- Always return `prompt.cancel()` from effect cleanup — otherwise `onSuccess` can fire on an unmounted component.
- FedCM has a dismissal cooldown. Test in incognito when iterating, or the prompt silently stops appearing.
