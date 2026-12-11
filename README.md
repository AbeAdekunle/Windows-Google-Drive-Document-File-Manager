# Windows-Google-Drive-Document-File-Manager

# Windows ↔ Google Drive Document File Manager

**Version:** 3.0  
**Language:** Python 3.12+  
**Platform:** Windows  
**Storage:** Local CSV tracking system  
**Cloud Integration:** Google Drive API v3

## 1. Overview

Windows ↔ Google Drive PDF File Manager is a Python desktop utility designed to monitor PDF files in a Windows folder, detect manual file renames and newly added PDFs, maintain a permanent record of these activities, and synchronize the corresponding changes with Google Drive.

The application bridges local Windows file management and Google Drive through an event-driven monitoring system and a CSV-based tracking mechanism.

Rather than immediately modifying Google Drive whenever a local change occurs, the application records detected changes first. Users can subsequently review pending operations, preview their effects, and explicitly authorize synchronization.

This approach provides greater control over file management, reduces accidental modifications, and maintains a history of recorded activities.

### Core Principle

**The CSV file is the permanent tracking system.**

The application records local file activities independently of Google Drive connectivity. Google Drive synchronization is performed separately, allowing local monitoring to continue without an active Internet connection.

The application does not rename, move, or delete Windows files. Its responsibility is to detect and record changes and perform authorized operations on Google Drive.

---

## 2. Key Features

### 2.1. Automatic Windows Folder Monitoring

The application monitors a user-selected Windows folder for PDF file changes.

It uses the `watchdog` library to detect filesystem events and a filesystem snapshot mechanism to determine what has actually changed.

Supported activities include:

- Detecting manually renamed PDF files.
- Detecting newly created PDF files.
- Detecting copied PDF files.
- Detecting multiple file operations occurring consecutively.
- Grouping detected operations into batches.
- Recording detected changes in a CSV history file.

The monitoring process is non-interactive. Users can rename or copy multiple files without responding to individual confirmation prompts.

### 2.2. Manual Rename Detection

When a user renames a PDF file through Windows File Explorer, the application compares the previous filesystem snapshot with the current one.

It attempts to identify the rename using the file's inode information.

When inode matching is unavailable or unreliable, it uses a fallback mechanism that considers a single disappearing PDF and a single appearing PDF to be a possible rename.

Each detected rename is recorded with:

- Previous Windows filename.
- New Windows filename.
- Windows file path.
- Previous Google Drive filename.
- New Google Drive filename.
- Detection timestamp.
- Batch identification.
- Synchronization status.

**Important:** Detecting a rename does not automatically rename the corresponding Google Drive file. The operation remains pending until the user initiates synchronization.

### 2.3. New PDF Detection

The application also detects new PDFs introduced into the monitored folder through copying or other file creation operations.

Multiple PDFs copied together are grouped into a single batch after the filesystem becomes quiet for a specified period.

Each new file receives an individual CSV record.

The application records the file's Windows path, detection timestamp, batch ID, and initial synchronization status.

New files are not automatically uploaded. Uploading is a separate operation requiring user authorization.

### 2.4. Google Drive Rename Synchronization

The application can synchronize recorded Windows renames with corresponding files in a selected Google Drive folder.

Its matching mechanism uses exact filename matching, with one normalization rule:

- `Document.pdf` becomes `Document` for comparison.
- `Document` remains `Document`.
- No fuzzy matching or similarity-based matching is performed.

Before modifying Google Drive, the application:

1. Retrieves pending rename records.
2. Authenticates with Google Drive.
3. Requests the destination folder.
4. Retrieves PDF files from that folder.
5. Matches each recorded old filename against Drive filenames.
6. Checks whether the intended new filename already exists.
7. Displays a synchronization preview.
8. Requests confirmation before applying eligible renames.

The application identifies four possible outcomes:

| Result | Meaning |
|---|---|
| MATCH | Exactly one corresponding Drive file was found. |
| NOT FOUND | No Drive file matches the recorded old filename. |
| DUPLICATE | Multiple Drive files match the recorded old filename. |
| CONFLICT | Another Drive file already has the intended new filename. |

Only operations classified as `READY` are eligible for synchronization.

### 2.5. Google Drive PDF Uploads

The application can upload newly detected PDFs to a selected Google Drive folder.

Before uploading, it:

- Checks whether the recorded Windows file still exists.
- Verifies that the file has a PDF extension.
- Checks whether a file with the same normalized name already exists in the destination folder.
- Displays an upload preview.
- Requests confirmation.
- Checks that the local file has stopped changing before uploading.

Uploads use resumable media transfer through the Google Drive API.

After a successful upload, the application records the Google Drive file ID, destination folder ID, and upload status in the CSV history.

### 2.6. CSV-Based History Management

The application uses a local CSV file as its persistent tracking database.

The CSV records detected events and their subsequent synchronization outcomes.

This provides:

- A permanent record of detected operations.
- Unique record identifiers.
- Batch identification.
- Synchronization status tracking.
- Google Drive file identification.
- Error and operation notes.
- The ability to review pending operations independently of Google Drive.

The CSV file is automatically created when the application starts if it does not already exist.

### 2.7. Google Drive Connection Testing

Users can test their Google Drive connection independently of monitoring and synchronization.

The connection test:

- Authenticates the Google account.
- Establishes a Google Drive API service.
- Retrieves account information.
- Displays the connected account's name and email address.
- Reports authentication and connectivity errors.

### 2.8. Network Error Handling

The application identifies common network-related errors, including:

- Connection timeouts.
- Connection resets.
- Connection refusals.
- DNS resolution failures.
- Network unavailability.
- Remote disconnections.

When a network error occurs, the application provides a diagnostic message explaining the likely causes.

Local Windows files and existing CSV records are not deleted when a Google Drive connection fails.

---

## 3. Technology Stack

The project uses Python's standard libraries alongside third-party packages and Google's official API libraries.

| Technology | Purpose |
|---|---|
| Python | Core application logic. |
| Tkinter | Windows folder selection and Google Drive destination input. |
| Watchdog | Filesystem event monitoring. |
| CSV | Persistent event and synchronization tracking. |
| Google Drive API v3 | Cloud file listing, renaming, and uploading. |
| Google OAuth 2.0 | User authentication and authorization. |
| Threading | Event signaling between the filesystem observer and monitoring loop. |
| pathlib | Cross-platform filesystem path management. |
| Regular Expressions | Filename normalization and folder ID extraction. |

### Python Standard Libraries

The application uses:

- `csv`
- `os`
- `re`
- `sys`
- `time`
- `threading`
- `subprocess`
- `socket`
- `pathlib`
- `datetime`
- `collections`
- `tkinter`

### Third-Party Dependencies

The application requires:

- `watchdog`
- `google-auth`
- `google-auth-oauthlib`
- `google-api-python-client`

---

## 4. Project Structure

The recommended project directory structure is:

```text
FileManager/
│
├── file_manager.py
│
├── credentials.json
├── token.json
│
├── file_history.csv
│
└── README.md
```

### File Descriptions

| File | Description |
|---|---|
| `file_manager.py` | Main Python application. |
| `credentials.json` | Google OAuth client credentials downloaded from Google Cloud. |
| `token.json` | Locally stored OAuth access and refresh tokens generated during authentication. |
| `file_history.csv` | Persistent record of detected file operations and synchronization results. |
| `README.md` | Project documentation. |

**Note:** `token.json` and `file_history.csv` are generated automatically when needed. `credentials.json` must be supplied by the user.

The application stores these files relative to the location of the Python script.

---

## 5. Installation and Setup

### 5.1. Prerequisites

Before installing the application, ensure that you have:

1. Windows 10 or Windows 11.
2. Python 3.12 or a compatible newer version.
3. An active Google account.
4. Internet connectivity for Google Drive authentication and synchronization.
5. Access to Google Cloud Console.

Python can be downloaded from:

https://www.python.org/downloads/

Verify your installation:

```powershell
python --version
```

### 5.2. Clone the Repository

If the project is hosted on GitHub:

```powershell
git clone YOUR_REPOSITORY_URL
```

Navigate into the project directory:

```powershell
cd FileManager
```

Alternatively, download the repository as a ZIP file and extract it.

### 5.3. Create a Virtual Environment

Creating a virtual environment is recommended to isolate the application's dependencies.

```powershell
python -m venv .venv
```

Activate it:

```powershell
.venv\Scripts\Activate.ps1
```

If PowerShell prevents script execution, you may need to adjust the execution policy for your current user or activate the environment through another supported method.

### 5.4. Install Dependencies

Run:

```powershell
pip install watchdog google-auth google-auth-oauthlib google-api-python-client
```

Alternatively, create a `requirements.txt` file containing:

```text
watchdog
google-auth
google-auth-oauthlib
google-api-python-client
```

Then install everything with:

```powershell
pip install -r requirements.txt
```

---

## 6. Google Drive API Configuration

Google Drive integration requires OAuth 2.0 authentication.

### Step 1: Create a Google Cloud Project

1. Visit https://console.cloud.google.com/.
2. Sign in with your Google account.
3. Create a new Google Cloud project or select an existing one.

### Step 2: Enable Google Drive API

1. Open the Google Cloud API Library.
2. Search for **Google Drive API**.
3. Select it.
4. Click **Enable**.

API Library:

https://console.cloud.google.com/apis/library

### Step 3: Configure OAuth Consent

Configure the OAuth consent screen for your application.

Provide the necessary application information and configure the appropriate test users if your application is operating in testing mode.

### Step 4: Create OAuth Client Credentials

1. Open Google Cloud Console's Credentials section.
2. Select Create Credentials.
3. Choose OAuth client ID.
4. Select Desktop app as the application type.
5. Create the credentials.
6. Download the JSON file.

Rename the downloaded file:

```text
credentials.json
```

Place it in the same directory as `file_manager.py`.

### Step 5: First Authentication

Run the application:

```powershell
python file_manager.py
```

Select option 9 to test the Google Drive connection.

On the first authentication:

1. A browser window opens.
2. Sign in to your Google account.
3. Review and authorize the requested permissions.
4. Complete the authentication process.

The application saves the resulting authentication information in:

```text
token.json
```

Subsequent authentication attempts reuse the saved credentials when possible.

If the access token expires, the application attempts to refresh it using the stored refresh token.

**Security note:** The application requests the Google Drive scope:

```text
https://www.googleapis.com/auth/drive
```

This is a broad permission that allows access to Google Drive files. Protect the OAuth credentials and token files accordingly.

Do not publish `credentials.json` or `token.json` in a public GitHub repository.

---

## 7. Running the Application

Start the program using:

```powershell
python file_manager.py
```

The application displays the following main menu:

```text
========================================================================
              FILE MANAGER v3
========================================================================

1. Monitor Windows folder for manual renames
2. Monitor Windows folder for new/copied PDFs
3. Synchronize recorded renames to Google Drive
4. Upload recorded PDFs to Google Drive
5. Review pending renames
6. Review pending uploads
7. View complete history
8. Open CSV folder
9. Test Google Drive connection
10. Exit

Select an option:
```

### 7.1. Monitor Windows Folder

Options 1 and 2 both invoke the same folder monitoring function.

After selecting either option:

1. A Windows folder selection dialog appears.
2. Select the folder containing the PDFs.
3. The monitoring process starts.
4. Rename and file creation events are detected.
5. Changes are grouped into batches.
6. Records are written to `file_history.csv`.

The monitor operates without individual confirmation prompts.

To stop monitoring, press:

```text
Ctrl + C
```

The application stops the filesystem observer and returns to the main menu.

**Important:** The current implementation uses a non-recursive observer. Only files directly inside the selected folder are monitored; subdirectories are not monitored.

### 7.2. Synchronize Recorded Renames

Select:

```text
3. Synchronize recorded renames to Google Drive
```

The application retrieves all records with:

```text
event_type = RENAME
status = Pending
```

It then authenticates with Google Drive and asks you to provide the destination folder URL or folder ID.

Example folder URL:

```text
https://drive.google.com/drive/folders/YOUR_FOLDER_ID
```

The application extracts the folder ID and retrieves the PDFs in that folder.

It displays a synchronization preview.

Example:

```text
========================================================================
RENAME SYNCHRONIZATION PREVIEW
========================================================================

[MATCH] 12
  OLD: Introduction to Programming
  NEW: Python Programming Fundamentals

[NOT FOUND] 13
  Drive old name: Computer Networks

[CONFLICT] 14
  Source: Database Systems
  Target already exists: Advanced Database Systems

Ready: 1
Not ready: 2

Apply READY renames to Google Drive? [Y/N]:
```

Enter `Y` to authorize the eligible operations.

Enter `N` to cancel.

Only records classified as ready are modified.

### 7.3. Upload New PDFs

Select:

```text
4. Upload recorded PDFs to Google Drive
```

The application retrieves all records with:

```text
event_type = ADDED
status = Pending
```

It requests the destination Google Drive folder and checks the recorded local files.

Example preview:

```text
========================================================================
UPLOAD PREVIEW
========================================================================

[READY] 15
  Local: C:\Research\Book One.pdf
  Drive: Book One.pdf

[DUPLICATE ON DRIVE] 16
  Book Two.pdf
  A file with this name already exists.

Ready to upload: 1

Upload READY PDFs to Google Drive? [Y/N]:
```

Enter `Y` to authorize the uploads.

Before uploading each file, the application verifies that its size and modification timestamp remain unchanged for the configured stability period.

Successful uploads are recorded in the CSV history.

### 7.4. Review Pending Renames

Select:

```text
5. Review pending renames
```

This displays all rename records whose status is `Pending`.

Records are grouped by batch ID.

### 7.5. Review Pending Uploads

Select:

```text
6. Review pending uploads
```

This displays all newly detected PDFs that have not yet been uploaded.

### 7.6. View Complete History

Select:

```text
7. View complete history
```

The application displays all recorded events, including:

- Record ID.
- Batch ID.
- Event type.
- Current status.
- Old and new filenames, where applicable.
- Windows file path.
- Google Drive file ID, where available.
- Operation notes.

### 7.7. Open CSV Folder

Select:

```text
8. Open CSV folder
```

This opens the directory containing `file_history.csv` using the Windows default file manager.

### 7.8. Test Google Drive Connection

Select:

```text
9. Test Google Drive connection
```

This checks authentication and attempts to retrieve the connected Google account's profile information.

### 7.9. Exit

Select:

```text
10. Exit
```

The application terminates.

---

## 8. CSV Tracking System

The CSV file is the central record-keeping mechanism.

Its filename is:

```text
file_history.csv
```

It is created automatically in the application's directory.

### 8.1. CSV Schema

The CSV contains the following columns:

| Column | Description |
|---|---|
| `id` | Unique sequential record identifier. |
| `batch_id` | Identifier grouping related filesystem events. |
| `event_type` | Type of event: `RENAME` or `ADDED`. |
| `detected_at` | Date and time the event was detected. |
| `windows_old_name` | Previous Windows filename for rename events. |
| `windows_new_name` | New Windows filename for rename events. |
| `windows_path` | Full path to the relevant local file. |
| `drive_old_name` | Previous normalized Google Drive filename. |
| `drive_new_name` | Intended normalized Google Drive filename. |
| `status` | Current processing or synchronization status. |
| `drive_folder_id` | Google Drive destination folder identifier. |
| `drive_file_id` | Google Drive file identifier. |
| `notes` | Additional information about the event or operation. |

### 8.2. Event Types

The application currently supports two event types.

**RENAME**

Created when the application detects a possible manual Windows PDF rename.

**ADDED**

Created when the application detects a newly created or copied PDF.

### 8.3. Batch Identification

Each group of detected changes receives a unique batch ID.

The format is:

```text
BATCH-0001
BATCH-0002
BATCH-0003
```

Every record within the same detected batch shares the same batch ID.

Individual records have their own sequential numeric IDs.

### 8.4. Processing Statuses

The application uses the following statuses:

| Status | Meaning |
|---|---|
| `Pending` | The operation has been recorded but not yet synchronized. |
| `Synced` | The Google Drive rename was completed successfully. |
| `Uploaded` | The PDF was uploaded successfully. |
| `Not Found` | The corresponding old filename could not be found in Drive. |
| `Duplicate` | Multiple Drive files matched the old filename. |
| `Conflict` | The intended new filename already exists in Drive. |
| `Local File Missing` | The recorded local file no longer exists. |
| `File Not Stable` | The local file did not become stable before the upload timeout. |
| `Network Error` | A network-related operation failed. |
| `Error` | Another operation failed. |

Some statuses are generated during synchronization previews rather than permanently written to the CSV. In particular, `Not Found`, `Duplicate`, and `Conflict` are displayed as preview outcomes; the corresponding records remain pending.

### 8.5. Example CSV Record

A rename record may look like this:

```csv
id,batch_id,event_type,detected_at,windows_old_name,windows_new_name,windows_path,drive_old_name,drive_new_name,status,drive_folder_id,drive_file_id,notes
1,BATCH-0001,RENAME,2026-12-11 10:30:00,Old Book.pdf,New Book.pdf,C:\Books\New Book.pdf,Old Book,New Book,Pending,,,Detected from manual Windows rename.
```

An added PDF record may look like this:

```csv
2,BATCH-0002,ADDED,2026-12-11 10:35:00,,,,,C:\Books\New Book.pdf,,,Pending,,,New/copy detected in monitored folder.
```

The CSV uses UTF-8 with a BOM (`utf-8-sig`) to improve compatibility with applications such as Microsoft Excel.

---

## 9. Configuration Parameters

The application defines several configuration values near the beginning of the source file.

| Parameter | Default | Description |
|---|---:|---|
| `BATCH_SETTLE_SECONDS` | 4.0 | Period of filesystem inactivity required before processing detected changes. |
| `WATCHER_INTERVAL` | 0.75 | Interval at which the monitoring loop checks for filesystem changes. |
| `FILE_STABLE_SECONDS` | 2.0 | Period during which a file's size and modification timestamp must remain unchanged before it is considered stable. |

### 9.1. Batch Settling Time

```python
BATCH_SETTLE_SECONDS = 4.0
```

This determines how long the application waits after the most recent filesystem event before processing a batch.

For example, if several PDFs are copied into the folder consecutively, the application waits until the folder has remained quiet for four seconds.

### 9.2. Watcher Interval

```python
WATCHER_INTERVAL = 0.75
```

This determines how frequently the monitoring loop checks its event signal.

### 9.3. File Stability Period

```python
FILE_STABLE_SECONDS = 2.0
```

This prevents the application from uploading a file that is still being copied or modified.

The stability check has a maximum waiting period of 300 seconds.

---

## 10. Filename Matching and Normalization

The application uses a deliberately simple filename normalization rule.

The `.pdf` extension is ignored when comparing Windows and Google Drive filenames.

Examples:

| Original filename | Normalized filename |
|---|---|
| `Research.pdf` | `Research` |
| `Research` | `Research` |
| `Research Notes.pdf` | `Research Notes` |
| `Research Notes` | `Research Notes` |

This accommodates workflows where Google Drive filenames are displayed or managed without the PDF extension.

However, normalization does not perform:

- Fuzzy matching.
- Spelling correction.
- Partial filename matching.
- Case-insensitive normalization.
- Automatic removal of extra spaces within filenames.

Matching is based on exact normalized strings.

**Drive rename behaviour:** The application uses the normalized new filename when updating an existing Google Drive file. Consequently, a synchronized rename may remove the `.pdf` extension from the Drive filename. New PDF uploads, however, retain their original `.pdf` extension.

---

## 11. Error Handling and Recovery

The application includes error handling for authentication, network connectivity, Drive operations, and local file availability.

### Google Drive Connection Problems

If Google Drive cannot be reached, the application displays a diagnostic message.

Potential causes include:

- Unstable Internet connectivity.
- Firewall restrictions.
- Proxy configuration.
- DNS resolution failures.
- Temporary Google service interruptions.

### Missing Local Files

If a recorded PDF no longer exists at its original Windows path, its upload record is marked:

```text
Local File Missing
```

### Unstable Files

If a file does not become stable within the maximum waiting period, its record is marked:

```text
File Not Stable
```

### Upload or Rename Failures

Failed Drive operations are recorded as either:

```text
Network Error
```

or:

```text
Error
```

The error message is saved in the CSV `notes` field.

**Recovery consideration:** The current implementation does not automatically retry records marked `Network Error` or `Error`. These records require manual review and intervention before another synchronization attempt.

---

## 12. Important Behavioural Considerations

The following points describe the current implementation and should be understood before using the application for important files.

1. **Monitoring is local-first.** Detecting and recording filesystem events does not require Google Drive authentication or an Internet connection.

2. **Monitoring is non-recursive.** Only the selected folder's immediate contents are monitored.

3. **Monitoring does not modify local files.** The application does not rename, move, or delete Windows PDFs.

4. **Synchronization is user-authorized.** Drive renames and uploads require explicit confirmation.

5. **The CSV is the tracking database.** Deleting or modifying it can affect the application's ability to track previously detected operations.

6. **Drive folder selection is manual.** The user must select or paste the destination folder ID or URL for each synchronization or upload session.

7. **Duplicate detection is filename-based.** The application does not compare PDF contents or calculate file hashes.

8. **Rename matching requires a unique source match.** Ambiguous matches are not automatically modified.

9. **A successful upload records the Drive file ID.** This provides a reference to the uploaded object.

10. **The application does not automatically synchronize continuously.** Monitoring, rename synchronization, and uploading are separate menu operations.

11. **Existing Drive files are not overwritten.** Files with matching normalized names are excluded from upload eligibility.

12. **The application does not delete Google Drive files.** Its Drive operations are limited to listing, renaming, and uploading files.

---

## 13. Troubleshooting

| Problem | Possible cause | Recommended action |
|---|---|---|
| `credentials.json` not found | OAuth credentials are missing or incorrectly located. | Place the downloaded credentials file beside the Python script. |
| Authentication fails | OAuth configuration or account authorization problem. | Check Google Cloud credentials and OAuth consent configuration. |
| Google Drive connection fails | Internet, DNS, firewall, or Google service issue. | Restore connectivity and use option 9 to test again. |
| No pending renames | No rename records exist with `Pending` status. | Monitor the folder and rename a PDF. |
| No pending uploads | No new PDF records exist with `Pending` status. | Copy a PDF into the monitored folder. |
| Drive file not found | No exact normalized filename match exists. | Check the source filename and selected Drive folder. |
| Duplicate Drive match | Multiple Drive PDFs have the same normalized name. | Resolve the ambiguity in Google Drive. |
| Upload duplicate detected | A file with the same normalized name already exists. | Review the existing Drive file before proceeding. |
| Local file missing | The PDF was moved, deleted, or renamed again after detection. | Review the recorded Windows path and CSV history. |
| File not stable | The PDF continued changing or could not be accessed within the waiting period. | Wait for the file operation to finish and review the record. |
| Monitoring detects unexpected rename | The fallback detection mechanism may have interpreted a single removal and addition as a rename. | Inspect the recorded old and new filenames before synchronization. |
| CSV records appear inconsistent | The CSV may have been edited while the program was running or modified externally. | Close the application and inspect the CSV structure. |

---

## 14. Security Considerations

The application interacts with a user's Google Drive account and stores authentication information locally.

The following precautions are recommended:

- Never commit `credentials.json` to a public repository.
- Never commit `token.json` to a public repository.
- Do not share OAuth tokens with other users.
- Keep the CSV history backed up.
- Restrict access to the project directory.
- Review the requested Google Drive permissions before authorization.

A recommended `.gitignore` file is:

```gitignore
# Python virtual environment
.venv/

# Python cache
__pycache__/
*.py[cod]

# Google OAuth credentials
credentials.json
token.json

# Local file history
file_history.csv

# Environment files
.env

# IDE settings
.vscode/
.idea/
```

If the project is shared publicly, users should generate their own Google OAuth credentials.

---

## 15. Current Limitations and Future Improvements

The current version provides the core functionality required for local PDF monitoring and controlled Google Drive synchronization.

Potential improvements for future versions include:

- Recursive folder monitoring.
- Automatic background synchronization when Internet connectivity becomes available.
- Automatic retry of failed Drive operations.
- More reliable rename detection for simultaneous file operations.
- File-content hashing to identify duplicates more accurately.
- Persistent identification of files across moves and renames.
- Support for multiple monitored Windows folders.
- Support for multiple Google Drive destination folders.
- Automatic synchronization scheduling.
- A graphical application interface instead of a console-based menu.
- CSV backup and recovery functionality.
- More comprehensive synchronization conflict resolution.
- Improved handling of interrupted uploads.
- Logging to dedicated application log files.
- Configuration through an external settings file.

These are potential development directions, not features currently implemented.

---

## 16. Contributing

Contributions, suggestions, bug reports, and improvements are welcome.

When contributing:

1. Keep the local monitoring and Google Drive synchronization workflows independent.
2. Preserve the CSV tracking mechanism unless a deliberate architectural change is proposed.
3. Avoid introducing automatic destructive operations.
4. Test changes against both rename detection and new-file detection.
5. Test Google Drive operations independently of local monitoring.
6. Document any changes to CSV fields, event types, or status values.

For significant changes, open an issue describing the proposed improvement before submitting a pull request.

---

## 17. License

No license has currently been specified.

A license should be added before the project is distributed for reuse or modification.

---

## 18. Author and Project Information

**Project:** Windows ↔ Google Drive PDF File Manager  
**Version:** 3.0  
**Primary Language:** Python  
**Primary Platform:** Windows  
**Cloud Service:** Google Drive

The project is designed to simplify the management of large PDF collections by maintaining a reliable record of local file changes and providing controlled synchronization with Google Drive.

**Local monitoring first. Persistent tracking. Controlled cloud synchronization.**
