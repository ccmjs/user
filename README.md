# ccmjs User Component

A user component for local `ccm` authentication and independent authentication provider components.
It provides registration, login and logout without a build step.
See the [changelog](CHANGELOG.md) for the version history.

## Usage

With ccmjs loaded, start the component using its default configuration:

```javascript
const user = await ccm.start("./ccm.user.mjs", {}, document.querySelector("main"));
```

The default setup requires a CCM server at `http://localhost:8080`.

## 📦 Usage with CDN (versioned)

```html
<script
    src="https://cdn.jsdelivr.net/gh/ccmjs/user@v1.3.0/libs/framework/ccm-29.1.0.min.js"
    integrity="sha384-+Ra3mH+gwP++yhMqYTOSnzIpDlhdMQINbkbEI8POBy4y7CYFng/c+KxtSJXiLsJA"
    crossorigin="anonymous"
></script>
<script type="module">
  const user = await ccm.start(
      "https://cdn.jsdelivr.net/gh/ccmjs/user@v1.3.0/ccm.user-1.3.0.min.mjs#sha384-j2pxYjMW3gG4pPImKmrog9W6ECq7tSLfZCqYLUlLcwa5wv6UPwBqALlNyIzMQBLH",
      {},
      document.body
  );
</script>
```

Place this example inside the document body. It uses the default configuration,
including the CCM server at `http://localhost:8080`.
Update the component URL and its integrity hash together when changing versions.

## Authenticated datastores

Pass the user instance to a datastore to send its authentication token with requests:

```javascript
// Resolves after successful interactive authentication; cancellation rejects
await user.login();

const store = await ccm.store({
  name: "messages",
  url: user.url,
  user,
  observe: {},
  onchange: dataset => console.log(dataset),
});
```

Authenticate before creating an observed store. On status 401 or 403, the framework
uses this user component for one re-login attempt and retries the failed HTTP request
or subscription once. Concurrent failures share the login dialog. The application
is not restarted. HTTP failures reject; observe failures reach `store.onerror`.
Logging out manually does not close existing subscriptions: close them explicitly
when ending observation or changing users.

## Public methods

| Method                         | Result                                                                 |
|--------------------------------|------------------------------------------------------------------------|
| `start()`                      | Renders the current state without discarding the session               |
| `login()`                      | Opens the form and waits for successful authentication                 |
| `login({ user, password })`    | Logs in with supplied credentials                                      |
| `login(credentials, provider)` | Exchanges external credentials directly with a configured server provider |
| `register()`                   | Opens the registration form and waits for success                      |
| `register({ user, password })` | Creates an account and logs in                                         |
| `deleteAccount()`              | Marks the authenticated account as deleted and signs out after success |
| `logout()`                     | Discards the session and cancels pending interactive authentication    |
| `isLoggedIn()`                 | Whether the instance currently holds a token                           |
| `getState()`                   | Copy of user metadata or `null`                                        |
| `getToken()`                   | JWT or `null`                                                          |
| `getSessionOwner()`            | Highest matching user instance responsible for the shared session      |
| `emit(type)`                   | Runs configured extensions sequentially with `{ app, type }`           |

Interactive cancellation rejects with `AbortError`. Invalid credentials leave
the form open for another attempt. A successful registration satisfies a pending
`login()` as well. Credential-based calls reject on validation, server or extension
errors. Interactive login resolves once authentication succeeds, before extensions
run; a later extension error does not reject that already-resolved promise.

Configuration is documented directly in `ccm.user.mjs`. Override `labels`,
`icons`, `views` or `css` to customize the interface. `registration: false` hides and
disables registration in this component; it does not disable the server endpoint.
`extensions` accepts a function or an array of functions receiving `{ app, type }`.
Handlers should select the event types they handle; UI hooks are described below.
For authentication events, `app.emit(type)` awaits them sequentially in configuration order. These events are
`login`, `register`, `logout` and `deleteAccount`, emitted after the successful
action (deletion emits `logout` first). User metadata is available in `app.getState()`.
An extension error stops dispatch and rejects the operation awaiting `emit`; completed
state changes are not rolled back. If a logout extension fails during deletion,
the subsequent `deleteAccount` event is not emitted.

### Language and icons

[`resources/content.mjs`](resources/content.mjs) exports the English and German
labels (`labels.en` and `labels.de`) and the shared `icons`. English is the default.
To switch the User dialogs to German in the repository demo, pass this option to
`ccm.start`:

```js
labels: ["ccm.load", "././resources/content.mjs#labels.de"]
```

For a CDN embed, use the versioned User release URL for `resources/content.mjs#labels.de`.
External providers such as Google Login have their own language configuration.

You can also override individual labels and icons. Omitted entries use the English
labels and default icons. The icon keys are `login`, `logout`, `user`, `close` and
`editPicture`. Each accepts inline SVG markup or an image URL.

```js
{
  labels: { login: "Sign in to your account" },
  icons: { user: "./resources/avatar.png" }
}
```

The default sign-in button and dialog headings use the ccmjs tile logo from
`resources/favicon.svg`. Override `icons.login` to change the logo in both places.
The remaining default icons are inline
SVG and inherit the text color through `currentColor`. The component sizes
button icons through `.icon` and marks them as decorative.
Inline markup is trusted developer configuration, not sanitized user input.

By default, `session: true` saves the CCM JWT and public user metadata in
`sessionStorage`, so login survives reloads in the same tab. During `ready()`, the
component restores this cached session locally, without a server request or a new
`login` event. Malformed entries are discarded.
The displayed login is provisional: token expiration and account deletion are
checked on the next authenticated server request. A datastore configured with this
user component then performs the framework's one re-login attempt on 401/403.
Without a server request, an invalid session may still appear logged in.

Set `session: false` for memory-only authentication. Storage keys include the server
URL and `realm` (default: `"ccm"`). Use distinct realms to isolate
independent user areas on the same server. Independent instances with the same server
and realm read the same saved session on initialization but do not synchronize later
changes. Instances sharing an ancestor user instead use its live session as described below.
Browser storage belongs to the embedding page's origin, not the component's host.
It is accessible to JavaScript on that origin. Blocked storage falls back to memory.
Passwords, external authentication proofs and GUI state are never saved.

Logout and successful account deletion remove the saved token. Token expiration is
verified by the server; `isLoggedIn()` only checks the in-memory session.
Logout does not revoke a previously issued JWT. Use HTTPS in deployment.
Provider-specific setup belongs to each provider component. Dataset permissions are enforced by the server.

## Rendering

Views in `resources/views.mjs` use `app.ui.html` from the bundled
`libs/ccm-ui/ccm-ui-1.0.0.min.mjs`. The component renders them with
`ui.render(view, element, instance)`. Declarative `data-on-*` attributes
connect the templates to `instance.events`, following the Quiz component.
Dynamic text and quoted attribute values are escaped before interpolation.

Configuration defines component options. User metadata remains private.
`app.getState()` returns `null` when logged out or a copy of the complete
`UserIdentity` with `key`, `user`, `realm`, `provider` and an optional `picture` when logged in.
Changing the returned object does not change the session. The separate `app.gui`
object contains transient GUI state: `mode`, `busy`, `message`, `username` and `dialog`.
Views read metadata through `getState()` and GUI state through `app.gui`. Persisting GUI state is a separate, explicit
concern.
The token, pending authentication promise and request version counter also remain
private. Read the token through `getToken()`.

The account button and dialogs follow the system color scheme automatically
via `prefers-color-scheme`. No additional configuration is needed.

Responsive component styles use container queries instead of viewport-based media
queries. The modal content defines the `dialog` inline-size container.
The header button fits its embedding area; the modal content adapts to its own width.

## Header button and modal dialogs

Initially only a compact sign-in button with an icon is shown. Clicking it opens
the native modal dialog. After authentication it closes and the header displays
the profile picture or user icon with the username. Clicking this opens the profile with the username,
user ID, provider, sign-out action and a discreet delete-account action.
Local CCM accounts can change their avatar when `profilePicture` is enabled.

Authentication providers can supply an optional `picture` URL in `getState()`. The trigger and profile
show this image instead of the standard user icon, falling back to the icon if
loading fails. The session owner caches the URL; loading the image makes an
HTTPS request to its host without sending the page URL as a referrer.

Escape or the close button dismisses the modal. Dismissing an interactive login
rejects its promise with `AbortError`; dismissing the profile keeps the session.
The native dialog traps focus while open and focus returns to the header button
when it closes. Styles are nested under `.root` and rely on Shadow DOM for
isolation. When disabling Shadow DOM, developers must adapt the CSS prefixes
to avoid conflicts with other components.

Account deletion first shows a confirmation. The server sets `deleted: true`;
the account data is retained. Its username can be registered again immediately,
creating a new account with a new key. The old account can
no longer log in, its tokens are rejected on subsequent requests, and its observe
subscriptions on this server are removed. Other application data is unchanged.

## Reading the implementation

Start with `ccm.user.mjs`: configuration defines dependencies and defaults, followed
by `state` (user metadata), `gui` (presentation) and the instance methods. Public
methods use `this`; private helpers stay inside the instance closure. `events`
connects user interactions to these methods, and `render` updates the views.

`login(credentials)` and `register(credentials)` use the same `authenticate` flow.
Without credentials, `promptLogin` opens the form and shares one promise between
waiting callers. Submitting the form calls `authenticate`; success resolves the
waiting promise, while a failed submission keeps the form available for retry.

Logout and dialog cancellation advance `requestVersion`. Responses from older
requests cannot restore a discarded session or overwrite a newer form state.
This invalidates results locally; it does not cancel the request on the server.

## Separate user areas

Set `realm: "tea-app"` alongside the absolute server `url` to use accounts in
`__users-tea-app`. The default is `realm: "ccm"` (`__users-ccm`). Realm names use
1–32 lowercase letters, digits, underscores or hyphens, beginning with a letter.
`state.realm` identifies this user area; `state.provider` identifies the sign-in
method (`ccm` or an external provider identifier).

A dataset's owner identity is `${user.getState().realm}:${user.getState().key}`. When creating
a protected dataset, pass `_` with the desired read/write/delete grants; the server
sets its owner from your JWT. Public datasets without `_` cannot be claimed later.

## User instances in a component hierarchy

Each application component can keep its own `config.user` instance. During `init()`,
each user instance normalizes its server URL. In `ready()`, a while loop walks the
parent chain and selects the highest compatible user with the same URL and realm.
References to the user instance itself are skipped. Different
realms/servers remain independent; siblings without a matching ancestor remain
independent too. Parent relationships and configuration must be established before
initialization; changing the hierarchy afterward does not rebind sessions.

Only the session owner renders its UI and accesses sessionStorage. Its configuration
controls registration, authentication extensions and session persistence. Child user instances
forward login, registration, logout, account deletion and token access. Their
`getState()` delegates to the owner and returns a copy of its metadata, or `null`
after logout. Their own GUI state is unused.
Only the owner's UI triggers DOM handlers. Calling `start()` on a child clears its own element.

The owner dispatches authentication events to its own extensions first, followed by
attached instances in initialization order. Each receives `{ app, type }` with its
own user instance as `app`. As before, an extension failure stops dispatch and
propagates without reverting the completed state change. Calling `emit()` directly
on a child invokes its own extensions and listeners. Restoration emits no login event.

`getSessionOwner()` lets the updated framework group concurrent re-login attempts
from different user instances. They share one logout/login attempt and one pending
interactive login promise, without canceling each other's dialogs.

Version-independent cooperation uses the public `subscribe(listener)` and
`getSessionOwner()` methods, together with the authentication methods above.
Registered listeners receive event types. Child instances
subscribe once during `ready()` and dispatch the received events through their
own `emit()`. No module-level registry or global browser state is needed. Different
module versions can cooperate if they implement this interface; older versions
without it remain independent. Applications continue to use only `config.user`
and `extensions` and do not need to call these coordination methods themselves.

## Authentication provider components

The default `providers` array is empty. When an app adds a provider, the provider
uses its own declared framework unless the app explicitly overrides `ccm`.

The demo offers CCM account registration and password sign-in at
`https://kless.inf.h-brs.de/api/`. To also offer Google sign-in in your own app,
add the bundled Google Login v1.2.0 provider and point it to the same backend:

```javascript
const server = "https://kless.inf.h-brs.de/api/";
const config = {
  url: server,
  providers: [["ccm.instance", "././libs/google_login/ccm.google_login-1.2.0.min.mjs", { server }]]
};
```

Both components declare ccmjs 29.1.0 and share the loaded framework.
Google Login is bundled under `libs/google_login/`. When updating any dependency in `libs/`,
include its versioned readable and minified files, source map and license together.
Google Login's views, styles, labels, icons and libraries
are resolved against the pinned v1.2.0 CDN release. The Google popup is hosted at
`https://ccmjs.github.io/google_login/auth.html`.

A provider renders in its own `host` and owns its CCM session. It implements
`start()`, `login()`, `logout()`, `isLoggedIn()`, `getState()`, `getToken()`,
`setDisabled(boolean)` and `cancel()`, and exposes an `extensions` array.
Its `login` event means the server has already accepted the session.
The User component performs no second exchange and never copies the provider's token
or metadata into its own session storage. Instead, its getters delegate to the selected
provider. Logout delegates too; the selected provider is retained for the next login,
including automatic re-login after expiry. A restored provider session can be selected
on initialization. If several are restored, the first available configured provider wins.

`before-login` marks the User UI busy; `cancel`, `error` and `finish` release it.
Provider logout is forwarded to the User component's extensions. Closing the dialog
cancels pending provider work but does not sign out an existing session. Providers
must invalidate late results after cancellation and preserve established sessions
when their event extensions fail. Child User instances still delegate to the owner.

Google-specific configuration belongs to the Google instance. Configure its server
and realm for the app's data access. Local username/password sessions remain owned
by the User component. The Google component has no special provider-only mode and
can also be used directly as an app's `config.user`.

## Private profile picture upload

With `profilePicture: true` (default), the profile view offers PNG, JPEG, GIF, WebP
and AVIF uploads for local CCM accounts. External accounts display their provider image
without upload or removal controls; the component does not load a separate CCM avatar
for these accounts. The configured CCM server needs its upload service enabled and
the general `account` API. The User component stores `picture` (file key) and
`defaultPicture` (boolean) in the private `data` area of the account;
the picture remains private and is restored after signing in again. The User component
uses its configured `url` for these requests. For example, with an API base of
`https://example.org/api/`, the upload endpoint is `https://example.org/api/upload`.

The component downloads bytes using a POST body with the JWT and displays a local blob
URL in the header and profile. Blob URLs stay in `gui`, never in saved user metadata,
and are revoked when replaced or logged out. If loading fails, the standard icon remains.
Set `profilePicture: false` when using a server without this feature. Labels are
configurable through `config.labels`. Click the profile avatar to choose a replacement, or use Remove picture. The server
replaces profile image bytes under the same key. Remove picture sends `config.icons.user`
as an ordinary replacement upload with the existing `key`. Inline SVG is stored
as a standalone SVG with the component's current text color. Image URLs must allow
fetching their contents (same origin or CORS); requests to them contain no CCM token.
Remove picture replaces the existing bytes with
the configured standard avatar and keeps the key and permissions, so other references remain
usable. The standard avatar remains visible after signing in again; the Remove button is
hidden until another custom image is uploaded. Existing blob URLs elsewhere need reloading
to display changed bytes. Files transferred to someone else cannot be reset by their former owner.

The server treats these account properties as application data. It has no profile-picture
operation or special default-image metadata. Other account properties are preserved when
the component updates its image settings. File replacement and saving account data are
separate requests: if the latter fails, the image may already have changed under its stable key.

### Login before the embedding app starts

Set `autoLogin: true` to require a successful login on the first `start()`.
Attach `user.host` to the document before awaiting `user.start()` so its native
modal dialog can open. The quiz already does this before showing its questions.
This works independently of result storage; the default is `false`.
An existing session completes immediately, concurrent starts share the same
login, and cancellation rejects `start()` so the caller does not continue.
A later start can retry cancellation. After success, later starts only render,
even after logout: autoLogin is an initial gate, not continuous access control.

## Session access

Use `getState()` for a copy of user metadata and `getToken()` for the CCM token.
Both reflect shared parent sessions and selected providers where applicable.
These authentication components keep session data private; transient UI state is
available through `gui`.
