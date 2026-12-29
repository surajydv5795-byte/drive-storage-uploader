# Android Bulk Upload to Google Drive --- UI & Feature Specification

## 1. Project Overview

Build a simple, clean Android app that helps users free up phone storage
by selecting multiple local files and uploading them together to Google
Drive.

The UI should take inspiration from the attached storage screen: dark
background, large readable labels, simple category rows, clear icons,
and minimal visual clutter.

## 2. Design Principles

-   **Super simple and clean:** avoid crowded screens, unnecessary
    menus, and complicated workflows.
-   **Dark theme:** use a near-black/dark-gray background with
    high-contrast text.
-   **Large tap targets:** make file selection and primary actions easy
    to use on a phone.
-   **Clear status:** show which Google account is active and whether
    uploads are running.
-   **Safe storage management:** never delete local files automatically
    unless the user explicitly chooses a delete-after-upload option and
    the upload has been verified.

## 3. Main Screen

### Header

-   App name: **Drive Storage Uploader**
-   A small settings/menu icon may be included if needed, but keep the
    header minimal.

### Google Account Section

-   Show the currently connected Gmail / Google account.
-   Include a **Change Gmail** button or account selector.
-   Tapping it should let the user choose another Google account or sign
    in to one.
-   Clearly indicate which account's Drive will receive the uploads.

### Storage Categories

Use a simple list of rows inspired by the reference image:

  -----------------------------------------------------------------------
  Category                Icon                    Display
  ----------------------- ----------------------- -----------------------
  Photos                  Blue image icon         Opens photo files /
                                                  photo selection

  Videos                  Red video icon          Opens video files and
                                                  shows their total size

  Apps                    Green apps icon         Optional category; app
                                                  data is not directly
                                                  bulk-uploadable as
                                                  ordinary files

  Files                   Blue document icon      Opens general files and
                                                  folders
  -----------------------------------------------------------------------

Each row should have: - A clear icon - Category name - Total size when
available - A chevron or simple tap affordance

## 4. File Selection Screen

When a category or folder is opened, display a simple file list.

Each file row should include: - Checkbox or selection indicator - File
name - File size - Optional file type icon

Selection controls: - **Select all** - **Deselect all** - Multi-select
individual files - Show selected file count and combined size

Example summary: - `18 files selected` - `Total: 7.4 GB`

## 5. Upload Controls

Keep the primary action prominent and easy to find.

### Upload Button

-   Label: **Upload to Google Drive**
-   Uploads all currently selected files to the active Google account's
    Drive.
-   If no Google account is connected, ask the user to sign in or choose
    an account first.
-   Let the user choose a Drive destination folder, with a simple
    default such as `Phone Backup`.

### Upload Progress

During upload, show: - Overall progress bar - Number of files completed
/ total files - Current file name - Uploaded amount / total amount, when
available - Pause / resume and cancel controls if supported

### Completion

Show a clear success summary: - Files uploaded successfully - Failed
files, if any - Total data uploaded - Button to view the destination
folder in Drive

## 6. Optional Storage-Cleanup Feature

Offer an optional **Delete local files after successful upload**
setting.

Safety requirements: - Off by default - Explain what it does before
enabling - Delete only files whose upload has been confirmed
successful - Never delete failed, skipped, or unverified files - Ask for
confirmation before deleting

## 7. Suggested Navigation

1.  Main screen --- account, categories, and storage overview
2.  File browser --- browse and select multiple files
3.  Upload screen / progress --- upload status and controls
4.  Completion screen --- success and failure summary

Keep navigation shallow so the user can complete the task in a few taps.

## 8. Technical Requirements

-   Android native app
-   Use Android's Storage Access Framework or suitable media access APIs
    for user-authorized file selection
-   Use Google Sign-In / OAuth for Google account selection and
    authentication
-   Upload files using the Google Drive API
-   Support large files with resumable uploads where possible
-   Handle interruptions, network loss, and upload retries
-   Avoid storing Google passwords in the app
-   Request only the storage permissions needed for the chosen
    implementation
-   Make clear that uploads require an internet connection

## 9. UI Style Guide

-   Background: dark charcoal / near black
-   Cards and separators: subtle dark-gray tones
-   Text: white or light gray
-   Category colors: blue for photos/files, red for videos, green for
    apps
-   Rounded corners used sparingly
-   Simple line icons
-   One primary upload button, visually distinct from secondary controls
-   No ads or unnecessary decorative elements

## 10. Core User Flow

1.  Open the app.
2.  Choose or confirm the Google account using **Change Gmail**.
3.  Tap Photos, Videos, or Files.
4.  Select multiple files or use **Select all**.
5.  Review the selected count and total size.
6.  Tap **Upload to Google Drive**.
7.  Monitor upload progress.
8.  Confirm successful upload.
9.  Optionally delete verified local copies to reclaim storage.

## 11. MVP Scope

The first version should include: - Main storage-category screen -
Google account chooser / Change Gmail option - File browser with
multi-select - Selected count and combined file size - Google Drive
upload button - Upload progress and result summary

Advanced filters, duplicate detection, automatic cleanup, and scheduled
uploads can be added later.
