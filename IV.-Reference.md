## A. Client Configuration
## B. JWT Validation Steps
## C. User Information and Claims
## D. FAQ

See [error-codes.md](error-codes.md) for the full list of messages.

## Setup

### The Gateway or a client will not start: "SecretKey is missing"
The signing key is not stored in `appsettings.json`. Set it in each project, with the **same** value (at least 32 characters):

```
dotnet user-secrets set "JwtSettings:SecretKey" "<value>" --project Gateway
dotnet user-secrets set "Sso:SecretKey"         "<value>" --project MVC
```

For Node and PHP, set the `SSO_SECRET_KEY` environment variable in the same terminal that starts the app.

### Where do I get a login?
Public sign-up is disabled. The Gateway creates a default admin on first run (`DefaultAdmin:Email` and the password you put in user-secrets). The admin creates other users under **Admin > Users**.

### The browser warns about the HTTPS certificate
Trust the .NET development certificate once: `dotnet dev-certs https --trust`.

## Login problems

### <a id="unapproved-external-app"></a>I get "Unapproved External App"
The Gateway could not match the `returnUrl` to a registered, active app. Check, in order:

1. The app exists under **Admin > Apps** and is **enabled**.
2. The Return URL equals your callback **exactly**: scheme (`http` vs `https`), host, port, path, and trailing slash. `http://localhost:3000/callback` and `http://localhost:3000/callback/` are different. (Case is ignored.)
3. The URL in your client's login redirect is URL-encoded and is the same callback.

Every rejection is in **Admin > Audit Logs** as `UnapprovedReturnUrl`, with the rejected value in the details. Compare it with the registered one.

### "Account Suspended"
An admin turned the user off. Turn it back on under **Admin > Users**.

### "Too many failed attempts"
Five wrong passwords lock the account for 15 minutes. Wait for the lockout to end.

### The user must change the password first
New users and users reset by an admin have a temporary password. After the first login they see the change-password page and cannot reach anything else until it is changed. Then they continue to the app automatically.

### I logged out of my app but I am logged back in when I click Login
That is single sign-on working: the Gateway session is still alive. Make your logout also redirect to `{Gateway}/Auth/Logout` (see [reference.md](reference.md#5-sessions-and-logout)).

## Token problems

### The client says `invalid_token`
The signature or claims do not verify. The usual causes:

- `SecretKey` differs from the Gateway's, including a trailing space or a different line ending.
- `Issuer` or `Audience` differs (`SSOGateway` and `SSOClientApps` by default).
- The validation code does not accept `HS256`.
- Part of the token was lost. The token is a long URL value; do not trim or re-encode it.

### The client says `wrong_app`
The token's `tenant_app` is not your app name. `AppName` in the client must equal the **Name** in Admin > Apps.

### The client says `no_access`, or `groups` is empty
The user is not in any group of this app. Open **Admin > Users > the user > Groups** and assign one. Groups of other apps never appear in your token.

### The client says `expired` right after logging in
The clocks of the Gateway and the client machine differ by more than the allowed skew (30 seconds). Fix the system time or time zone settings.

### I changed a user's group, but the app still shows the old access
The token is a snapshot from login time. Have the user log out and sign in again. See [reference.md](reference.md#6-changing-roles-later).

### Where is the token? Can I send it to my API?
In the sample clients the callback validates the token once and keeps it in an HttpOnly cookie (Node, `SsoClientApi`) or a session (PHP, MVC). An API can accept it as `Authorization: Bearer <jwt>` and validate it the same way (`SsoClientApi` does this).

### `levels` shows up as a string, not an object
It is a JSON string inside the token on purpose. Parse it a second time (`JsonSerializer.Deserialize`, `json_decode`, `JSON.parse`).

## Local development

### Two apps on localhost keep logging each other out
Cookies on `localhost` are shared by **all ports**. Give each app its own cookie names (`mvc.session`, `php_sso_session`, `node_sso_token`, `SSO.Gateway`, and so on).

### Redirect or CORS problems
Check that the ports match the table in the repository README, and update `Sso:BaseUrl`, `Sso:ClientBaseUrl` and the Gateway's `Cors:AllowedOrigins` if you change them. The login redirect itself does not use CORS; it matters only if browser JavaScript calls the Gateway directly.

### Can my React app verify the token itself?
No. Verifying needs the shared secret, which must never be shipped to a browser. Use a small backend, as described in [integration-react.md](integration-react.md).

### Can I use RS256 / public-key verification instead of a shared secret?
Not with this Gateway: it signs with `HS256` and one shared key. Every client that verifies tokens therefore holds the key, so keep it out of source control and treat each client as trusted.

## Security

### Is it safe that the token is in the URL?
It is visible only for one redirect. Use HTTPS, redirect immediately after validating so it leaves the address bar and history, and never log full URLs of the callback.

### Can someone log in with a link to a different site?
No. The Gateway redirects only to the **registered** Return URL of an approved, active app, never to text supplied in the request.

### How do I log out everywhere?
Redirect the user to `{Gateway}/Auth/Logout`. It ends the Gateway session. Each client's own session ends when its token expires (or when the client clears it on its own logout).

## E. Team Members

### Project Manager

| # | Name |
|---|---|
| 1 | De Vera, Alliyah Alcel G. |

### UI Designer
| # | Name |
|---|---|
| 1 | De Vera, Alliyah Alcel G. |
| 2 | Mendoza, Stephanie P. |

### Backend

| # | Name |
|---|---|
| 1 | Barcinas, Marc Denize |
| 2 | Batoy, Nicholo John |
| 3 | Bensurto, Kurt |
| 4 | Eullo, John Raven |
| 5 | Manzano, Justin |
| 6 | Pacaonses, Janssen |
| 7 | Reales, Jonnnidel |
| 8 | Rollano, Kristopher RJ |
| 9 | Roque, Kevin Clerck |
| 10 | Solis, Sophia Cassandra |
| 11 | Solo, Joshua |

### Frontend

| # | Name |
|---|---|
| 1 | Bano, Christine Jade |
| 2 | Gio, Fernandez |
| 3 | Hernandez, Adrien |
| 4 | Lim, Gamaliel |
| 5 | Ocampo, Kylie Lizzette |
| 6 | Osiana, Raiza |
| 7 | Sabesaje, Sho Uno |
| 8 | Saw, Michael Jelbert |

### QA

| # | Name |
|---|---|
| 1 | Aguilar, John Elias |
| 2 | Anes, Mariane |
| 3 | Arciaga, Ralf Alean |
| 4 | Arejola, Jerome |
| 5 | Garcia, Lorainne |
| 6 | Guiruela, John Paul |
| 7 | Lacuesta, Benedict Amiel |
| 8 | Mescallado, Judiel |
| 9 | Ramones, Leisbeth |
| 10 | Tiu, Jancris |
| 11 | Torres, Kathleen Jade |

### Documentation

| # | Name |
|---|---|
| 1 | Para, Andrea |
| 2 | Bulandus, Vincent |
| 3 | De Vera, Alliyah Alcel G. |