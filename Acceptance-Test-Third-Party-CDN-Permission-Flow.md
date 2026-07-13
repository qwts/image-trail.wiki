> Migrated from repository path: `docs/acceptance-tests/third-party-cdn-permission-flow.md`. Update this wiki page as the canonical source.

# Third-Party CDN Permission Flow

Purpose: verify that cross-origin capture failures are explicit and recoverable when optional host permissions are needed.

## Steps

1. Open a fixture page containing an image served from a third-party CDN origin.
2. Click the extension action.
3. Select the CDN image.
4. Click `Capture`.
5. If the extension lacks permission to fetch the original bytes, verify the capture attempt fails cleanly.
6. Verify the panel shows a permission-needed state that names the required origin.
7. Verify the panel shows **Grant permission and retry** beside **Dismiss**.
8. Click **Grant permission and retry** and approve the origin-specific browser prompt.
9. Verify capture succeeds, or verify the extension records a clean remote-only failure if the browser, CDN, quota, size, or CORS behavior still prevents local original storage.
10. Repeat from a clean permission state, deny the prompt, and verify the same source remains selected with an explicit retryable failure.
11. Click **Dismiss** and verify the failure and its retained retry context clear together.

## Expected Result

- The extension does not request broad host permissions up front.
- Permission-related failures are distinguishable from quota, size, CORS, and network failures.
- Permission retry uses the same target, history row, or bookmark that initiated the failed capture.
- Denial leaves the failure retryable; success returns through the normal stored-original save and refresh flow.
- Failed captures do not leave corrupt or partial blob records.
- A remote-only record remains valid when local original storage is not possible.

## Current validation constraint

Issue #62 automates retry-context lifecycle, CTA routing, grant success, denial, dismissal, and source linkage. The live Chrome prompt cannot be reproduced while the manifest still grants all HTTP/HTTPS hosts. Run the browser prompt portion of this acceptance test with #57 when broad `host_permissions` are removed.
