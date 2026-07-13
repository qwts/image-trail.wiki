# Privacy And Permissions Review

Issues: #57, #14

## Host-access posture

Image Trail does not receive persistent access to every site at installation.

- The production manifest has no required `host_permissions` and no static `content_scripts` registration.
- `activeTab` and `scripting` let the extension inject its panel only after the user invokes the toolbar action or an extension keyboard command.
- `optional_host_permissions` declares HTTP and HTTPS so Image Trail can request one exact image origin when encrypted-original capture needs cross-origin bytes.
- Approval persists under Chromium host controls until the user removes it. Denial leaves the URL or durable source intact and produces a retryable error.
- Connecting pCloud requests `https://*.pcloud.com/*` from the Connect pCloud gesture. The wildcard is limited to pCloud because its API chooses regional API hosts and dynamic download subdomains.
- `web_accessible_resources.matches` exposes only the two panel stylesheets to pages where the panel is injected; it does not grant Image Trail permission to read those pages.

The automated E2E build adds a generated-only `http://127.0.0.1/*` required host permission after compiling the production manifest. This is limited to the local fixture server and is never copied back into `extension/manifest.json`.

## Named permission rationale

| Permission | Product use |
| --- | --- |
| `activeTab` | Temporary access to the current page after an explicit extension gesture. |
| `scripting` | Inject the content script into that active page. |
| `storage` | Extension-owned settings and the background-owned pCloud connection record. |
| `downloads` | Export images and encrypted artifacts through Chromium downloads. |
| `identity` | Run the explicit pCloud OAuth flow. |
| `declarativeNetRequestWithHostAccess` | Apply short-lived pCloud request-header rules only after pCloud host access is granted. |

## Store-listing rationale

Suggested disclosure:

> Image Trail runs on a page only when you invoke it. Capturing an original from another image host may ask for access to that specific host. Cloud backup asks separately for access to pCloud. Denying either request leaves browsing and URL editing available; Image Trail does not request access to all sites during installation.

## Denial and revocation behavior

- Page injection still works through `activeTab` when unrelated optional origins are denied.
- A denied image-origin request remains a named, retryable remote-only capture state.
- A denied pCloud request does not open OAuth or store a token and shows an explicit disconnected error.
- pCloud OAuth uses `https://<extension-id>.chromiumapp.org/pcloud`; the installed
  extension ID must be registered as an allowed redirect host in the pCloud app
  before Connect pCloud can complete authorization.
- If a previously granted origin is revoked, the next protected operation returns to its permission-needed path.
- Existing pCloud users who revoke host access can disconnect and reconnect to approve the narrow pCloud host pattern again.

## Verification

- `tests/manifest-commands.test.ts` guards the absence of required all-sites access and static injection.
- `tests/permissions.test.ts` guards exact origin patterns and fail-closed browser API behavior.
- `tests/pcloud-permissions.test.ts` guards the narrow pCloud request and denial boundary.
- `tests/e2e/extension-smoke.spec.ts` exercises on-demand injection with only the generated local fixture grant.
- [Third-Party CDN Permission Flow](Acceptance-Test-Third-Party-CDN-Permission-Flow) covers live capture approval, denial, and retry.
- [pCloud Provider Boundary](Acceptance-Test-pCloud-Provider-Boundary) covers the pCloud grant before OAuth.
