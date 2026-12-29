# Drive Storage Uploader (Android)

A clean, dark-themed native Android app (Kotlin + Jetpack Compose) that lets users select multiple local files across Photos, Videos, and Files and bulk-upload them to Google Drive using resumable uploads.

## Features Implemented

- **Dark Storage-Inspired UI**: Near-black background (`#0D0F13`), dark-gray cards (`#171A21`), minimal clutter, large tap targets, and category accent colors (Blue for Photos & Files, Red for Videos, Green for Apps).
- **Google Account Management**: Displays the active Gmail / Google account and includes a **Change Gmail** button using Google Sign-In (`drive.file` scope) without storing passwords.
- **Storage Categories & File Browser**:
  - **Photos** & **Videos** via `MediaStore` (with total size & file counts, thumbnails, Select All / Deselect All, and multi-select totals).
  - **Files** via Android's Storage Access Framework (`OpenMultipleDocuments` & `OpenDocumentTree` folder picker).
  - **Apps** informational row explaining Android app-data sandboxing and pointing to `Files` for exported APKs/backups.
- **Google Drive Resumable Uploads**:
  - Destination folder selector (defaults to `Phone Backup`, lists existing folders or creates the target folder automatically).
  - Chunked resumable uploads (`uploadType=resumable`, 2 MB chunks) via `DriveApiClient` and `ResumableUploadEngine`.
  - Pause / Resume, Cancel, automatic `401` token refresh, `308` offset recovery, and exponential-backoff retries on transient network/5xx errors.
  - Background `UploadForegroundService` notification while uploading.
- **Safe Local Storage Cleanup (Off by Default)**:
  - Must be explicitly enabled in Settings after reading an explanation dialog.
  - Strictly deletes **only** files whose Drive upload is confirmed (`status == SUCCEEDED`, `verifiedUploaded == true`, and `driveFileId != null`), using `MediaStore.createDeleteRequest` (Android 11+) or `DocumentsContract.deleteDocument` after explicit user confirmation.

## Setup Before Building in Android Studio

1. Open this directory (`a_bACKUP_MANAGER`) in **Android Studio** (Ladybug or newer recommended, JDK 17).
2. In **Google Cloud Console**:
   - Create or select a project and enable the **Google Drive API**.
   - Configure the **OAuth consent screen** (add the `.../auth/drive.file` scope and your test user emails while in testing mode).
   - Create an **OAuth 2.0 Client ID** of type **Android** using:
     - Package name: `com.drivestorageuploader`
     - SHA-1 fingerprint of your debug/release keystore (from `./gradlew signingReport`).
3. Sync Gradle and run on a device/emulator with Google Play Services.
4. Run unit tests:
   ```bash
   ./gradlew testDebugUnitTest
   ```
