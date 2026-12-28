# Review Watch for Windows

[Download the latest installer for Windows x64](https://github.com/alexgougou13/ReviewWatch-Updates/releases/latest/download/ReviewWatchSetup.exe)

Review Watch tracks public Google reviews for ThinkTank Digital Marketing Agency. It keeps snapshots locally, compares ratings and owner replies, and flags changes between scans.

## First installation

1. Close any running copy of Review Watch. Keep your old folder until you have checked your history.
2. Run ReviewWatchSetup.exe. Windows may show an unknown publisher warning because this installer does not have a Windows code-signing certificate.
3. If you have the portable version, choose **Yes** on first launch and select the old **reviews.sqlite3** file. Choose **No** only for a new history. Existing installed versions use the same local database automatically.
4. Use the Review Watch Start menu or desktop shortcut from now on.

## Updates

Version 1.1.0 and newer check for public releases at startup and every six hours while running. No GitHub account is needed. Click **Updates** to check manually. When prompted, accept to download the installer, verify its signature, back up history, install and restart. The .sig file is for the updater. You only need the .exe.

History is stored in %LOCALAPPDATA%\ReviewWatch for your Windows account. Back it up separately before changing PCs. Google controls access to the business profile for posting replies.
