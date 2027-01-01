# Salesforce MCP, REST, and Google SSO — Setup and Troubleshooting Guide

**Use this guide every time.** It is the standing procedure for connecting an AI agent to a Salesforce org (MCP or REST) and for setting up Google single sign-on (SSO). Do not improvise a different route, and do not work from memory of a previous setup. If reality disagrees with this guide, stop, note the difference, and update this guide when the task is done.

Order of work on a new org: **first Google SSO (Section 2), then the headless integration (Sections 3–5)** — the order that worked in practice. SSO first means the admin can never be locked out by a later setup step.

How to use it:

- Do the steps in order, inside the section that matches your job.
- Stop at the first step that fails. Go to Section 8 (Troubleshooting) and match the symptom.
- A job is done only when its verification steps pass. Section 9 defines "done".

Safety rules that always apply:

- Never put an org URL, username, org ID, client ID, secret, token, or record data in a public document, chat, or log. Use placeholders like `<ORG_DOMAIN>`, `<CONSUMER_KEY>`, `<CONSUMER_SECRET>`.
- Enter credential values only on the platform's secure credential page, or directly into the target field in Setup. Never through chat, email, or a file.
- Use the least access needed. Salesforce object, field, and sharing permissions still apply to every call.
- A server showing "Active", or a setup page showing "saved", is not proof that anything works. Only a real call or a real login proves it.

---

## 1. Key facts — read these first

1. Salesforce hosts MCP servers. Each server has a fixed set of tools. Example: SObject Reads can read schema and records; it cannot change records.
2. Since the Salesforce 264.15 release, you can NOT connect a new MCP client by hand-making an External Client App (ECA) and picking the `mcp_api` scope. That scope is no longer offered. This is expected. It is not a setup mistake.
3. The supported way is to register the agent in the Headless Toolkit app. Registration creates the ECA for you, in the background.
4. Some AI platforms cannot add a Salesforce MCP server at all. If the platform says a service "can't be added as a custom connector" and has no built-in Salesforce connector, MCP will not work on that platform. Use the REST fallback in Section 5 instead.
5. Two deadlines matter. After 2027-03-08 the Headless 360 server is retired; use the Salesforce MCP Server instead. After 2027-12-08 only registered agents can connect to hosted MCP servers.

## 2. Set up Google SSO — do this first (human browser login)

Do this section before the headless integration (Sections 3-5). SSO is the safety net: once it works, no later setup step can lock the admin out of the org.

Purpose: an admin who forgets the Salesforce password can still log in with the Google account whose email matches the Salesforce user's email. This is for human browser login only. It does not change any API or MCP connection. Verified end to end on a Developer Edition org on 2027-01-01, including the two failure fixes in steps 7 and 8 — do not skip them.

Do NOT use Salesforce Identity Connect for this. Identity Connect syncs an on-premise Active Directory into Salesforce; it needs AD server software and cannot provide Google sign-in.

**Step 1 — Google Cloud project.** Sign in to console.cloud.google.com as the Google account you want to federate (its email must match the Salesforce user's email). Create a project, for example "OrgName Salesforce SSO".

**Step 2 — OAuth consent screen.** In that project: user type External, app name for example "OrgName Salesforce", support email and developer contact = the same Google account. Save. (Publishing status "Testing" is fine when the only user is the account owner; publish the app if other people must use this sign-in.)

**Step 3 — Google OAuth client.** APIs & Services → Credentials → Create Credentials → OAuth client ID → type **Web application**, name for example "Salesforce OrgName SSO". Leave Authorized redirect URIs empty for now. Create it. Google shows a client ID and a client secret. Keep that tab open; you will paste both values into Salesforce in step 4. Never copy them into chat, email, or a file.

**Step 4 — Salesforce Auth. Provider.** In the org: Setup → Identity → Auth. Providers → New.
- Provider Type: **OpenID Connect**
- Name: **Google**
- Consumer Key: paste the Google client ID from step 3
- Consumer Secret: paste the Google client secret from step 3
- Authorize Endpoint URL: `https://accounts.google.com/o/oauth2/v2/auth`
- Token Endpoint URL: `https://oauth2.googleapis.com/token`
- **User Info Endpoint URL: `https://openidconnect.googleapis.com/v1/userinfo`** — do not leave this blank. Without it, login fails with error `No_Endpoint_URL`.
- Default Scopes: `openid email profile`
- Registration Handler: choose "Automatically create a registration handler template"
- Execute Registration As: the admin user
- Save.

**Step 5 — Callback into Google.** On the saved Auth. Provider page, copy the **Callback URL** Salesforce generated (it looks like `https://<ORG_DOMAIN>/services/authcallback/Google`). Back in the Google client from step 3, add that exact URL under Authorized redirect URIs. Save.

**Step 6 — Show it on the login page.** Setup → My Domain → Authentication Configuration → check **Google** → Save. Always leave the username/password **Login Form** enabled as a fallback. SSO adds a door; it does not replace the old one.

**Step 7 — Link the existing user (required).** An existing Salesforce user is NOT matched automatically, even when the email is identical. Without this step, login fails with `NO_ACCESS` ("Unable to find a user"). While signed in to the org with the normal password login, open `https://<ORG_DOMAIN>/services/auth/link/Google`, choose the Google account, and confirm **Link Account**. Success looks like an "Accounts Linked" page.

**Step 8 — Test the real login.** Log out fully (or use a private window). Open `https://<ORG_DOMAIN>/`. Click **Log in with Google**. Choose the Google account. You should land inside the org, signed in as the Salesforce user, without typing a Salesforce password. Confirm the user name and the org domain inside (avatar / View profile). If you see an error page instead, go to Section 8 and match the error code in the URL.

## 3. Prepare the org (admin, once per org)

1. Assign the admin the **Manage Headless Toolkit** permission set. Without it, the registration steps are not visible.
2. Activate the MCP servers you need: Setup → MCP Servers (under API Catalog) → open each server → Activate. Activation can take up to 2 minutes.
3. On each server's Details tab, copy the exact **Server URL**. Do not type it from memory. Production format looks like `https://api.salesforce.com/platform/mcp/v1/platform/<SERVER>`. Sandbox and scratch orgs have `/sandbox/` in the path.
4. Confirm the server status is Active. Remember: Active is not proof of connection. You still need Sections 4 and 7.

## 4. Connect with MCP (registered agent)

### 4.1 Register the agent

1. Open the **Headless Toolkit** app from the App Launcher. Go to Secure → Agent Identity → **Register an Agent**.
2. Name the agent for its owner and job, for example `<Platform> OrgName`.
3. Choose where the agent runs:
   - "On the agent provider's server" if the AI platform is a cloud service. This agent type has a consumer key AND a consumer secret.
   - "On a user's local machine" if the agent is a local tool such as Codex or Claude Code. This is a public client. Copy only the consumer key; there is no secret to use.
4. Choose authentication: **With Salesforce (OAuth)**.
5. Enter the agent platform's redirect (callback) URL exactly as the platform gives it. One wrong character breaks login. Example format only: `https://<PLATFORM>/api/hatch/oauth/callback` — use the real value from your platform.
6. Permission set: leave it empty ("users can self-authorize") or assign one to limit the agent. If you assign one, the agent can never exceed it.
7. Save. The agent should show status **Active**.
8. To see the credentials, open the agent and click **Consumer Key & Secret**, or **View in Setup**. Salesforce asks you to verify your identity with a code sent to the admin's email. Only the admin does this step.
9. Give the consumer key (and the secret, for provider-server agents) to the AI platform only through its secure credential page.

### 4.2 Connect the client

1. In the platform, add a custom connector / remote MCP server.
2. Paste the Server URL you copied in Section 2.
3. Enter the consumer key as the OAuth client ID. Enter the consumer secret if the platform asks for it and the agent is a provider-server agent.
4. Start the platform's connect / login flow. Sign in to the org as the authorizing user. Approve the consent screen.
5. Go to Section 7 and verify. Do not skip verification.

For Codex CLI or IDE, the same flow from the command line:

```
codex mcp add salesforce-headless --url '<SERVER_URL>' --oauth-client-id '<CONSUMER_KEY>'
codex mcp list
codex mcp login salesforce-headless
```

Register the exact callback that `codex mcp add` prints, before login. Coordinate with the admin.

## 5. Connect with REST (fallback when MCP is blocked)

Use this section when the platform cannot add the MCP connector (Section 1, fact 4). This pattern is a Salesforce-supported alternative, confirmed in Salesforce Help, and verified end to end on a Developer Edition org on 2027-01-01. It works because every SObject MCP tool is a wrapper over a normal REST endpoint:

| MCP tool | REST equivalent |
| --- | --- |
| `getObjectSchema` for one object | `GET /services/data/v65.0/sobjects/<Object>/describe` |
| `getObjectSchema` index of all objects | `GET /services/data/v65.0/sobjects` |
| `soqlQuery` | `GET /services/data/v65.0/query?q=<SOQL>` |
| `getUserInfo` | `GET /services/oauth2/userinfo` |

Steps:

1. Create a normal External Client App: Setup → External Client Apps → External Client App Manager → New. This app is for REST, not MCP, so hand-making it is correct here.
2. Name it for its owner and job, for example `<Platform> OrgName REST`.
3. Enable OAuth. Set the callback URL to the platform's redirect URL (the same value as Section 3.1, step 5).
4. Select only these OAuth scopes: **Manage user data via APIs (api)** and **Perform requests at any time (refresh_token, offline_access)**. Do not select `mcp_api`. It is not needed and will not be offered.
5. Leave other settings at their defaults, including Require PKCE. The authorization-code flow works with PKCE on (verified).
6. Save. Open the app's Consumer Key and Secret (identity verification by email code, admin only).
7. In the AI platform, create the connection as an OAuth 2.0 authorization-code custom connector:
   - API host: the org's own domain only, for example `<ORG_DOMAIN>`
   - Authorize URL: `https://<ORG_DOMAIN>/services/oauth2/authorize`
   - Token URL: `https://<ORG_DOMAIN>/services/oauth2/token`
   - Scopes: `api refresh_token`
   - Token endpoint auth method: client_secret_post
   - Enter the consumer key and secret on the platform's secure page only.
8. Authorize as the org user. Then verify with Section 7, using the REST endpoints from the table above.
9. Keep the connection read-only in practice until a specific write is approved and tested. The `api` scope technically allows writes; restraint is a policy choice, not a platform limit.
10. If the app's permitted scopes are later widened in Setup (for example adding `full` or `openid`), the existing connection still holds only the scopes it requested at authorization time. To use more scopes, reconnect and request them.

## 6. Choose the smallest server that does the job

| Need | Use |
| --- | --- |
| Read schema and records only | SObject Reads (MCP) or the REST fallback (Section 4) |
| Create or update records | SObject Mutations, only with specific approval |
| Delete records | SObject Deletes or SObject All, only with specific delete approval |
| Org setup and configuration reads | Salesforce MCP Server (Headless 360 retires 2027-03-08) |
| Metadata work | Metadata Experts and Salesforce API Context — separate servers; a read on one does not verify the other |
| Local development, deploy, retrieve | Salesforce DX MCP server and the Salesforce CLI — these run locally and use locally authorized orgs |

## 7. Verify a connection (never skip)

A connection is real only when all three checks pass, in this order:

1. **Identity check.** Call `getUserInfo` (MCP) or `GET /services/oauth2/userinfo` (REST). Confirm the organization ID and username are the org you meant to connect. Two orgs can have similar names. Similar is not the same.
2. **Schema read.** Call `getObjectSchema` for Account (MCP) or `GET /services/data/v65.0/sobjects/Account/describe` (REST). You should get the field list (dozens of fields). Record the field count.
3. **Small query.** Run `SELECT Id, Name FROM Account LIMIT 5` (MCP `soqlQuery`, or the REST query endpoint). Zero records is a pass on a new org. An error is a fail.

If any check fails, the connection is not verified. Say so plainly. Do not report it as connected.

## 8. Troubleshooting

Work the table top to bottom. Fix one thing, re-run the verification (Section 7, or Section 2 step 8 for SSO), and only then move on. Do not change two things at once.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `mcp_api` scope is not in the ECA scope list | Expected since release 264.15 | Do not hand-make an ECA for MCP. Register the agent in Headless Toolkit (Section 4.1) |
| Platform says "This service can't be added as a custom connector" | The platform blocks that service as a custom connector | Check the platform for a built-in connector. If none exists, use the REST fallback (Section 5) |
| Server is Active but tools fail | Activation is not authorization | Check the agent registration, the exact Server URL copied from Details, the user's permissions, then Section 7 identity |
| OAuth error about scope | Wrong scopes requested, or a hand-made ECA | For MCP, use a registered agent. For REST, request only `api refresh_token` |
| Redirect URI mismatch | The callback in Salesforce differs from the platform's real callback | Copy the platform's callback exactly into the agent registration or the REST app. Compare character by character |
| Login page offers a saved login for the wrong account | Browser or vault pre-filled another org's user | Stop. Do not use the wrong account's login. Sign in with the user of the org you are connecting |
| Verification code step when opening Consumer Key & Secret | Normal Salesforce identity check | The code goes to the admin's email. Only the admin enters it. Never ask for codes for a different account |
| A describe call returns 404 for an object | The object or feature is not enabled in this org (example: Quote when Quotes are disabled) | Record it as a finding about the org. Do not invent the schema from memory |
| Connected, but to the wrong org | Skipped the identity check | Disconnect. Reconnect. Run Section 7 in order, identity first |
| Google login error `No_Endpoint_URL` | The Auth. Provider has no User Info Endpoint URL | Edit the provider, set User Info Endpoint URL to `https://openidconnect.googleapis.com/v1/userinfo`, save, re-test (Section 2, step 8) |
| Google login error `NO_ACCESS` / "Unable to find a user" | The Google identity is not linked to the existing Salesforce user | Do Section 2, step 7 (link the accounts), then re-test |
| Google login page has no Google button | The provider is not enabled on the login page | Section 2, step 6: enable Google in My Domain → Authentication Configuration |

## 9. Notes for AI agents — how to work and how to troubleshoot

1. **Follow this guide literally.** Steps are in order because later steps depend on earlier ones. If a step's screen does not match the guide, stop and report the exact wording on screen. Do not guess a nearby button.
2. **Separate the layers when something fails.** Every failure is in exactly one layer: (a) org setup, (b) registration or app configuration, (c) platform connector settings, (d) authorization (sign-in and consent), (e) the call itself. The error message names the layer — for example `No_Endpoint_URL` is layer (b), a 404 on describe is layer (e) and is usually a fact about the org, not a bug.
3. **Quote errors exactly.** Copy the error code and description from the page or URL (for example `ErrorCode=NO_ACCESS&ErrorDescription=Unable to find a user`). Never paraphrase an error from memory, and never report a cause the error did not state.
4. **Fix one variable, then re-verify.** Change one setting, save, and re-run the exact verification that failed. A fix is proven only when the same test that failed now passes.
5. **"Set up" is not "works".** Report status in three separate words: configured (settings saved), connected (authorization completed), verified (Section 7 checks passed, or a real SSO login landed inside the org). Never merge them.
6. **Identity first, always.** Before any read or write, confirm organization ID and username from the connection itself. Similar org names are the most common cause of work done in the wrong org.
7. **Never touch a different org to "test" a fix.** A fix is tested in the org it belongs to. Other orgs' logins, passwords, and settings are out of scope unless the task names them.
8. **Credentials stay in their lanes.** Values move only between the secure credential page and the target field. If a value appears in a chat, a file, or a screenshot, stop and tell the owner — do not repeat the value.
9. **A 404 or an empty result is data.** Record it as a finding ("Quotes are not enabled in this org") instead of retrying with invented names or filling the gap from general knowledge.
10. **When the table has no row for your symptom,** record the exact symptom and what you checked, and escalate to the owner with that record. Do not improvise changes to scopes, policies, or activation states.

## 10. What "done" means

Done = the verification for the job passed on the intended org — Section 7 for a connection, Section 2 step 8 for SSO — and the evidence (org ID, username, field count, query result, or the successful login) was recorded privately, with the route used named (MCP registered agent, REST fallback, or SSO). Anything less is "in progress", not done.
