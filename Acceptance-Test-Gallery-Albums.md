> Added for issue #412. Update this wiki page as the canonical source.

# Gallery Albums

Purpose: verify that Gallery albums are durable ordered collections of existing pins/bookmarks without changing queue, Recall, Recents, thumbnail, or encrypted-original semantics.

## Product Rules

- Albums are ordered collections, not tags or filters.
- Album membership references durable bookmark/pin record IDs only.
- Album membership must not copy URLs, thumbnails, metadata, encrypted blob IDs, or original-photo bytes.
- Creating, renaming, deleting, adding to, or removing from an album must not change durable queue order.
- All Images remains the default Gallery view.
- Selecting an album shows only durable records referenced by that album.
- Search in an album filters within that album, not across the whole durable library.
- Missing or deleted referenced records are omitted and reported without breaking the album view.
- Privacy mode must continue masking URL-derived labels, titles, thumbnails, status text, and hidden/title attributes.
- Bookmark-only export remains bookmark-only.
- Full backup and pCloud backup include album metadata and memberships.
- Restoring a full backup remaps backup record UUIDs to imported or duplicate local durable record IDs and skips unmapped memberships explicitly.

## Manual Scenario

1. Load the built extension.
2. Create at least one uncaptured durable pin and one captured bookmark with a stored original.
3. Open Gallery from the Queue menu.
4. Verify All Images is selected by default and the durable records are visible.
5. Create a new album.
6. Add both durable records to the album from All Images.
7. Select the album and verify only the album members are shown.
8. Search inside the selected album and verify results are filtered within the album only.
9. Remove one record from the album and verify it disappears from the album view but remains in All Images and the queue.
10. Rename the album and verify the selected album keeps its membership.
11. Delete the album and verify the durable records remain in All Images and the queue.
12. Recreate an album, add records, then delete one referenced durable record outside the album flow.
13. Reopen the album and verify the missing reference is omitted with status text.
14. Enable privacy mode and verify album controls remain usable while record URL-derived labels, titles, thumbnails, and hidden/title attributes stay masked.
15. Verify Recents, Recall ordering, visible queue order, stored-original indicators, and encrypted original bytes did not change during album membership edits.
16. Run a pCloud/full-backup export and restore into a clean profile with one duplicate durable record already present.
17. Verify albums restore with memberships remapped to imported or duplicate local records, unmapped memberships are skipped, and encrypted originals are not duplicated or resealed by album restore.

## Expected Result

- Users can organize durable Gallery records into named albums.
- Album membership is durable and ordered by append position.
- Album operations do not affect Recents, queue ordering, Recall paging, thumbnails, or encrypted original storage.
- Full backup restores album metadata safely across imported, duplicate, and missing durable records.
