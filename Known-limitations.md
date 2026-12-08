# Known Limitations
## 1. Author/publishing experience is not supported on Mobile

The tab where authors/creators of messages create a message is currently not supported on mobile. The recommended approach is to create the messages on desktop only.

## 2. Adaptive card doesn't support RTL

The app supports localization. Only the adaptive card currently doesn't support RTL.

## 3. Message images are capped at 30KB unless Blob Storage upload is enabled

By default (`ImageUploadBlobStorage` setting off), an image added to a message is resized/compressed and embedded directly as base64 data inside the Adaptive Card JSON, which is what actually gets sent through Bot Framework/Teams — a client-side check (`maxCardSize = 30720` bytes, i.e. 30KB) rejects the image before upload if the resulting card would exceed that, with an "image too big" error even after automatic resizing. Enable the `ImageUploadBlobStorage` App Setting to upload images to Azure Blob Storage instead (referenced by a time-limited URL, never embedded in the card), which removes this size cap. See [Configuration reference](Configuration-reference) for both settings.

## 4. "Send to a list of users" (CSV/text upload) is capped at ~30KB combined with the card content — a stricter and somewhat arbitrary limit, not a real platform constraint

Unlike the image check above, the uploaded user list is **not** part of the Adaptive Card sent through Bot Framework at all — it's saved as a separate field (`CsvUsers`) directly in Azure Table Storage, which has its own, much more generous real limit (64KB for a single string property, 1MB for the whole record). The client-side upload check nonetheless reuses the same `maxCardSize` (30KB) budget as the unrelated Adaptive Card/image check above, and sums the uploaded list's size together with the message card's size against that one shared threshold — so a large card (long text, many buttons) leaves less room for the user list, and vice versa, even though the two are never actually combined into a single payload anywhere downstream. If you hit an "is too big" error on a large user list, your workaround is to shorten the message's own title/summary/body text first to free up room under the shared 30KB budget — the uploaded list itself is nowhere near the real 64KB per-property storage limit in most cases.
