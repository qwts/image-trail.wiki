# pCloud Provider Boundary

Issue: #199

## Scope

- Settings shows the Cloud backup pCloud provider in the live Import / Export utility stack.
- Connect pCloud requests optional access only to `https://*.pcloud.com/*` before OAuth; denial does not open OAuth or store a token.
- Connect pCloud uses the browser extension OAuth token flow through `chrome.identity.launchWebAuthFlow`.
- The pCloud OAuth access token is stored only in background-owned extension storage and is not returned to the content script or panel UI.
- Only `api.pcloud.com` and `eapi.pcloud.com` are accepted as API hosts.
- Back up now creates a password-encrypted durable bookmarks/pins export and uploads it through the background pCloud provider.
- The backup password is entered for that upload only and is not stored.
- The background provider creates or reuses `/Image Trail/backups`, uploads with `nopartial=1` and `renameifexists=1`, waits for the uploaded file to appear in `listfolder`, downloads the uploaded bytes through `getfilelink`, and compares local SHA-256 before reporting success.
- On verification failure, the background provider attempts to delete the unverified pCloud file and returns a cleanup warning with the file id if deletion fails.
- Choose restore file intentionally surfaces a next-slice message until restore listing/import work lands.

## Manual Check

1. Load the unpacked extension and open Settings.
2. Expand Cloud backup and confirm pCloud starts disconnected.
3. Click Connect pCloud and confirm Chromium requests access only to pCloud hosts.
4. Deny once and confirm OAuth does not open, the provider stays disconnected, and the error explains how to retry.
5. Click Connect pCloud again, approve the pCloud request, and complete authorization.
6. Confirm the provider returns to connected state with the API host visible.
7. Capture or pin at least one durable queue record.
8. Enter a cloud backup password of at least 4 characters.
9. Click Back up now.
   Expected: the button enters a backing-up state, then reports an uploaded and verified pCloud file.
10. Confirm the Cloud backup metadata shows filename, size, local SHA-256, API host, and `/Image Trail/backups`.
11. Confirm pCloud contains the uploaded encrypted JSON file under `/Image Trail/backups`.
12. Click Choose restore file.
   Expected: the panel reports that restore selection is a later implementation slice.
13. Click Disconnect.
   Expected: provider returns to disconnected state and no token is exposed in the panel state or message payloads.

## Follow-On Work

- List and select restore candidates.
- Add restore preview, duplicate detection, and backup history.
