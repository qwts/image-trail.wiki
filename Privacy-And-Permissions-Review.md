# Privacy And Permissions Review

Issues: #57, #14, #502, #560, #590, #608, #609

This page is Image Trail's public privacy policy and permission rationale. Image
Trail is a user-invoked browser extension for inspecting image URL patterns,
navigating related images, and keeping optional local pins, encrypted captures,
and encrypted backups.

## Data handling summary

- Image Trail runs on a page only after the user invokes the extension action or
  a configured extension shortcut.
- Session Recents use browser-managed `chrome.storage.session`: they survive
  MV3 service-worker suspension but are not restored after the browser session.
- Pins, bookmark metadata, settings, and encryption state are stored in
  extension-owned browser storage. Captured original bytes are stored separately
  in the encrypted original/blob store.
- When protection is enabled, captured originals, thumbnails, and protected
  bookmark metadata are encrypted locally before durable storage or export.
- Optional provider connections send only user-requested OAuth traffic and
  encrypted backup/interop objects to the selected provider.
- Image Trail does not sell data, use it for advertising or credit decisions,
  expose it for routine human review, or execute remotely hosted code.

## Data categories

The conservative Chrome Web Store disclosure covers:

| Category                        | Data handled                                                                                                  | Purpose                                                              |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Website content                 | User-selected image/page URLs, fetched image or linked-page bytes, titles, dimensions, and derived URL fields | Inspect, navigate, preview, pin, or capture the image the user chose |
| Web history / browsing activity | URLs from pages and images where the user explicitly invokes Image Trail                                      | Preserve the active trail and durable records requested by the user  |
| User-generated content          | Labels, albums, settings, review status, and imported metadata                                                | Organize the user's local gallery and backups                        |
| Authentication information      | Optional provider OAuth tokens and connection state                                                           | Connect only the provider chosen by the user                         |

Data is retained until the user clears the relevant Recents, pin/bookmark,
original, provider connection, or all extension storage. Removing the extension
also removes browser-managed extension storage; exported files and provider
objects remain under the user's control until they delete them.

## Host-access posture

Image Trail does not receive persistent access to every site at installation.

- The production manifest has no required `host_permissions` and no static `content_scripts` registration.
- `activeTab` and `scripting` let the extension inject its panel only after the user invokes the toolbar action or an extension keyboard command.
- `optional_host_permissions` declares HTTP and HTTPS so Image Trail can request one exact image origin when encrypted-original capture needs cross-origin bytes.
- Approval persists under Chromium host controls until the user removes it. Denial leaves the URL or durable source intact and produces a retryable error.
- Connecting pCloud requests `https://*.pcloud.com/*` from the Connect pCloud gesture. The wildcard is limited to pCloud because its API chooses regional API hosts and dynamic download subdomains.
- `web_accessible_resources.matches` makes only packaged UI styles available to
  HTTP/HTTPS pages where the user opens the panel. It does not grant Image Trail
  permission to read those pages.

The automated E2E build adds a generated-only `http://127.0.0.1/*` required host permission after compiling the production manifest. This is limited to the local fixture server and is never copied back into `extension/manifest.json`.

## Named permission rationale

| Permission                            | Product use                                                                                                                                                                             |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `activeTab`                           | Temporary access to the current page after an explicit extension gesture.                                                                                                               |
| `scripting`                           | Inject the content script into that active page.                                                                                                                                        |
| `storage`                             | Extension-owned settings and the background-owned pCloud connection record.                                                                                                             |
| `downloads`                           | Export images and encrypted artifacts through Chromium downloads.                                                                                                                       |
| `identity`                            | Run explicit pCloud and Google Drive OAuth flows selected by the user.                                                                                                                  |
| `nativeMessaging`                     | Reserved for the optional signed local Overlook/iCloud bridge. The bridge is not release-ready; #608 and #609 must pass or this permission must be removed before Web Store submission. |
| `declarativeNetRequestWithHostAccess` | Apply short-lived pCloud request-header rules only after pCloud host access is granted.                                                                                                 |

The production manifest contains no remotely hosted script, `eval`-based code
loader, or required all-sites access. All executable JavaScript ships inside the
extension package.

## Store-listing rationale

Suggested disclosure:

> Image Trail runs on a page only when you invoke it. Capturing an original from another image host may ask for access to that specific host. Cloud backup asks separately for access to pCloud. Denying either request leaves browsing and URL editing available; Image Trail does not request access to all sites during installation.

## Optional providers and disclosure

- pCloud connection begins only from **Connect pCloud**. A denied host grant does
  not open OAuth or store a token.
- Google Drive connection, when enabled in a release, uses the least-privilege
  `drive.file` boundary so the app can access only files it created or the user
  explicitly selected.
- The Overlook/iCloud native host is optional and local to macOS. It must accept
  only the released Image Trail extension origin. As of 2026-07-17 this route is
  blocked by #608 and #609 and must not be advertised as available.
- Provider uploads contain password-encrypted backup or encrypted interop
  objects, not a plaintext user library.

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

## Contact and public links

- Project: https://github.com/qwts/image-trail
- Support and privacy requests: https://github.com/qwts/image-trail/issues
- Chrome Web Store submission checklist: [Chrome Web Store Submission](Chrome-Web-Store-Submission)
