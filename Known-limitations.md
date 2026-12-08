# Known Limitations
## 1. Author/publishing experience is not supported on Mobile

The tab where authors/creators of messages create a message is currently not supported on mobile. The recommended approach is to create the messages on desktop only.

## 2. Adaptive card doesn't support RTL

The app supports localization. Only the adaptive card currently doesn't support RTL.

## 3. Message images are capped at ~32KB unless Blob Storage upload is enabled

By default (`ImageUploadBlobStorage` setting off), an image added to a message is resized/compressed and embedded directly as base64 data inside the Adaptive Card JSON — Teams' card-size limits cap this at roughly 32KB, so a larger or more detailed image can fail with an "image too big" error even after automatic resizing. Enable the `ImageUploadBlobStorage` App Setting to upload images to Azure Blob Storage instead (referenced by a time-limited URL), which removes this size cap. See [Configuration reference](Configuration-reference) for both settings.
