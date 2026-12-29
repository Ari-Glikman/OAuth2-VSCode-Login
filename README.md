## Logging in to IRIS from VS Code with OAuth2

As of IRIS 2025.2, [OAuth2 is a native authentication type for web applications](https://docs.intersystems.com/irislatest/csp/docbook/DocBook.UI.Page.cls?KEY=GCRN_new20252): a client presents an access token from your identity provider, and IRIS validates it and turns its claims into an IRIS user with roles. No custom login code is needed.

This article applies that to your IDE, **VS Code**! Since InterSystems Server Manager extension 3.14 (released August 11, 2026), you can sign in to IRIS with OAuth2 from VSCode (as opposed to basic authentication). You get redirected to log in once with your identity provider, and VS Code uses the resulting access token for every request it sends to IRIS. There is no IRIS password in your `settings.json`, and no IRIS password at all for the developer.

Here we demonstrate this with Keycloak as the Authorization Server. The setup on the Keycloak side is already pre-configured so you can just spin up the containers and test it yourself.

The remaining setup is small: on the IRIS side you create a server description, a resource server, and one web application setting. No ObjectScript is required.

### How it fits together

- **Client:** VS Code (InterSystems Server Manager). It runs the login in your browser using the authorization code flow with PKCE.
- **Authorization Server:** Keycloak. It authenticates the developer and issues the access token.
- **Resource Server:** IRIS, specifically the `/api/atelier` web application, which is the REST API VS Code uses for everything (browsing namespaces, opening and saving classes, compiling).

Every request from VS Code to `/api/atelier` carries `Authorization: Bearer <token>`. IRIS validates the token and maps its claims to an IRIS username and roles.

### Prerequisites

**Note:** This demo uses HTTP to keep the setup simple. In production, use HTTPS everywhere; an access token is as good as a password while it is valid.

- Docker, VS Code, and the [InterSystems Server Manager](https://marketplace.visualstudio.com/items?itemName=intersystems-community.servermanager) extension, version **3.14 or later**.
- A hosts entry for Keycloak. Add this line to `C:\Windows\System32\drivers\etc\hosts` (Windows) or `/etc/hosts` (Linux/Mac):

  ```
  127.0.0.1 keycloak
  ```

  The token's issuer (`iss`) must be identical for VS Code, which runs on your machine, and for IRIS, which runs in a container. Using the name `keycloak` in both places guarantees that.
- Ports 8080 (Keycloak) and 52773 (IRIS) free on your machine. Stop any other container or local service using them (or change the docker-compose.yml).

Clone the repository and start the two containers (Keycloak takes a few seconds to come up):

```bash
git clone https://github.com/Ari-Glikman/OAuth2-VSCode-Login
cd OAuth2-VSCode-Login
docker compose up -d
```

The IRIS Management Portal is at <http://localhost:52773/csp/sys/UtilHome.csp> (`_SYSTEM` / `SYS`). The compose file keeps the default passwords for this demo, so there's no password-change prompt. `SuperUser` and `Admin` also use `SYS`.

### Behind the scenes: the Authorization Server (Keycloak)

You don't need to do anything in Keycloak: `docker compose up` imports the realm in `keycloak/realm-vscode.json`. Explaining Keycloak itself is out of scope, so you can go straight to Step 1.

<details>
<summary><strong>Show the Keycloak settings</strong> (useful if you want to reproduce them in your own identity provider)</summary>

- **Realm `vscode`.** Its issuer, `http://keycloak:8080/realms/vscode`, is the URL both IRIS and VS Code use.
- **Client `vscode-iris`: public, with PKCE (S256).** VS Code is a desktop application and can't keep a client secret, so Server Manager never sends one. If the client required authentication, the login would succeed in the browser and then fail with *Invalid client or Invalid client credentials*.
- **Valid redirect URI `vscode://intersystems-community.servermanager/oauth2-callback`.** After you log in, Keycloak redirects your browser to this URI and the operating system hands it to VS Code. It never travels over the network, so it works wherever Keycloak runs.
- **An Audience mapper** adding `http://localhost:52773/` to the token's `aud` claim. IRIS only accepts tokens addressed to it. Server Manager asks for an audience equal to the server's URL (`<scheme>://<host>:<port>/`), but Keycloak ignores that request parameter; without the mapper the token's audience is just `account` and IRIS rejects it. (In Keycloak it's the mapper type *Audience*, not the similarly named *Audience Resolve*.)
- **A User Realm Role mapper** copying the user's realm roles into a top-level claim, `iris_roles`. Keycloak normally nests them inside `realm_access.roles`, which IRIS's built-in authenticator can't read.
- **User `dev1` / `123`**, holding the realm role `iris:%Developer`. Step 2 explains the `iris:` prefix.

To look around, the admin console is at <http://keycloak:8080/admin/> (`admin` / `admin`), realm `vscode`, client `vscode-iris`.

![Keycloak client vscode-iris: client authentication off, standard flow, PKCE method S256](images/keycloak-client-capability.png)

![Dedicated mappers of vscode-iris: iris-audience (Audience) and iris-roles (User Realm Role)](images/keycloak-client-mappers.png)

</details>

### Step 1: Tell IRIS who the Authorization Server is

1. **An SSL/TLS configuration.** *System Administration > Security > SSL/TLS Configurations > Create New Configuration*: name it `keycloak`, type *Client*, keep the defaults, and save.

   This is needed for the next step, where IRIS downloads Keycloak's settings from the issuer URL (*discovery*). The portal requires an SSL/TLS configuration for that, even though this demo's issuer is plain `http://` and the configuration is never used. Without it you get *SSL/TLS configuration must be specified for discovery request*. In production, with an `https://` issuer, this configuration is where you make IRIS trust your identity provider's certificate.

   ![SSL/TLS configuration keycloak: type Client, defaults](images/iris-ssl-config.png)

2. **The server description.** *System Administration > Security > OAuth 2.0 > Client*, *Create Server Description*: Issuer `http://keycloak:8080/realms/vscode`, SSL/TLS configuration `keycloak`, then *Discover and Save*. IRIS downloads the realm's metadata: its endpoints and the keys it signs tokens with.

   ![Server description after Discover and Save, with SSL/TLS configuration keycloak](images/iris-server-description.png)

### Step 2: Create the Resource Server

*System Administration > Security > OAuth 2.0 > Resource Server*, *Create Resource Server*:

- **Name:** `VSCode Resource Server`
- **Server Definition:** `http://keycloak:8080/realms/vscode`
- **Audiences:** click *Add*, enter `http://localhost:52773/` and click *OK*. It's the same value as the Keycloak mapper, including the trailing slash.
- **Access Token Validation:** leave *JWT* checked (the default). IRIS validates the token's signature itself, with the keys it got during discovery.
- **Authenticator:** Namespace `%SYS`, Implementation `%OAuth2.ResourceServer.SimpleAuthenticator`, and
  - *Prefix*: `iris:`
  - *RoleClaim*: `iris_roles`
  - *UserClaim*: `preferred_username`

The authenticator decides which IRIS user and roles a token becomes. You can write your own by subclassing `%OAuth2.ResourceServer.Authenticator`, but the built-in one is enough here. The **prefix** does two jobs: it ignores every role that doesn't start with `iris:` (Keycloak adds its own, such as `offline_access`), and it strips the prefix from the ones that do. `iris:%Developer` in Keycloak becomes the IRIS role `%Developer`.

![Resource server VSCode Resource Server with the SimpleAuthenticator settings](images/iris-resource-server.png)

You don't tell IRIS which web applications use this resource server: the first one you save becomes the default for all of them (and for SQL connections). It only comes into play for an application once you enable OAuth2 on it, which is the next step.

### Step 3: Enable OAuth2 on /api/atelier

First allow OAuth2 system-wide (once per instance): *System Administration > Security > System Security > Authentication/Web Session Options*, check *Allow OAuth2 authentication*.

![Authentication/Web Session Options with Allow OAuth2 authentication checked](images/iris-auth-options.png)

Then open *System Administration > Security > Applications > Web Applications > /api/atelier*. Under *Allowed Authentication Methods*, check **OAuth2** and clear the others, then save.

![Web application /api/atelier with OAuth2 as the only allowed authentication method](images/iris-webapp-atelier.png)

Why only OAuth2? Keep it simple: when other methods are enabled alongside it, one of them can claim the request first. For example, a `ZAUTHENTICATE` routine whose `GetCredentials` always supplies credentials makes Delegated win, and the token is never looked at.

### Step 4: Sign in from VS Code

In the InterSystems view, add a server (*+* on the Servers list). Give it a name, `oauth-demo`, and the URL `http://localhost:52773/`. Server Manager then asks how to authenticate:

1. For the authentication method, choose **OAuth2**.

   ![Server Manager: select the authentication method, OAuth2](images/vscode-oauth2-authentication-method.png)

2. For the OAuth2 authority URL, enter the issuer `http://keycloak:8080/realms/vscode`.

   ![Server Manager: OAuth2 authority URL (issuer)](images/vscode-oauth2-issuer.png)

3. For the client ID, enter `vscode-iris`.

   ![Server Manager: OAuth2 client ID](images/vscode-oauth2-client-id.png)

That's all VS Code needs. It stores the server in your user `settings.json` as an entry like the one below, so you can also write it by hand instead. The new part is the `oauth2` block.

```json
{
  "intersystems.servers": {
    "oauth-demo": {
      "webServer": {
        "scheme": "http",
        "host": "localhost",
        "port": 52773
      },
      "oauth2": {
        "authority": "http://keycloak:8080/realms/vscode",
        "clientId": "vscode-iris"
      },
      "description": "IRIS with OAuth2 (Keycloak)"
    }
  }
}
```

In the InterSystems view, expand *oauth-demo*. VS Code opens your browser at the Keycloak login page; sign in as `dev1` / `123`, allow the browser to open VS Code, and the namespaces `dev1` can use appear under the server.

![Keycloak login page opened by VS Code](images/keycloak-login.png)

![Server Manager tree: oauth-demo, Namespaces, USER](images/vscode-oauth2-login-success.png)

Only `USER` is listed: `dev1` has just `%Developer`, the role that came from Keycloak, so IRIS doesn't show namespaces such as `%SYS` that need more.

In the Management Portal, under *Security > Users*, you will now find the user `dev1` with the role `%Developer`. IRIS created it from the token's claims on the first request; its type is *OAuth2 user*.

![IRIS users list showing dev1 as an OAuth2 user](images/iris-users.png)

### Troubleshooting

- **Keycloak says *Invalid parameter: redirect_uri*.** The client's *Valid redirect URIs* doesn't contain `vscode://intersystems-community.servermanager/oauth2-callback`.
- **VS Code says *Token exchange failed - Invalid client or Invalid client credentials*.** The Keycloak client still requires client authentication. Make it public.
- **Login works, IRIS answers 401.** Check the audit log (*System Administration > Security > Auditing > View Audit Database*, event *LoginFailure*). Its message tells you which part failed:
  - *Delegated login failed*: another method on `/api/atelier` claimed the request. Make OAuth2 the only one.
  - *ERROR #936: User ... is not an OAuth2 user*: an IRIS user with that name already exists and was created by a different login method (for example, Delegated). Use another username or a prefix, or remove the old user.
  - An audience or issuer mismatch on an instance that already had a resource server: the first one saved is the default for every web application, so `/api/atelier` may be using the old one. Point `/api/atelier` at the new one from an IRIS terminal in `%SYS`:

    ```
    do ##class(OAuth2.ResourceServer.Mapping).Create("%Service_WebGateway","/api/atelier",##class(OAuth2.ResourceServer).%OpenId("VSCode Resource Server"))
    ```
  - A token audience or issuer error: compare the token's `aud` and `iss` (paste it into a JWT decoder) with the resource server's Audiences and the server description's issuer. They must match exactly, trailing slash included.
- **VS Code doesn't prompt you and still gets 401.** It reuses its cached session. Sign out using the Accounts icon (bottom left) > InterSystems Server Credentials, then connect again.
- **VS Code says `OAuth2: Failed to discover endpoints from http://keycloak:8080/realms/vscode/.well-known/openid-configuration`, and no browser opens.** VS Code itself contacts Keycloak (for discovery, and later for the token exchange), so the `127.0.0.1 keycloak` hosts entry is missing, or Keycloak is still starting.

### Wrapping up

Three IRIS building blocks, a server description, a resource server, and OAuth2 on a web application, are all it takes to protect the API VS Code talks to. The result: developers sign in to IRIS with the same identity provider they use for everything else, roles come from that identity provider, and no IRIS passwords live on developer machines.

**Related:** to protect your own REST APIs the same way, with roles derived from OAuth2 scopes and a custom authenticator class, see [OAuth2 Native Authentication for Web Applications](https://openexchange.intersystems.com/package/OAuth2-Native-Authentication-for-Web-Applications).
