# fbpassmanager for Windows

The offline desktop app keeps your logins in a local encrypted vault. You can use it without an account or internet connection after downloading it.

## Windows Free v1.2.0

Free supports one vault and three saved logins. If your folder contains multiple vaults or a vault has more than three entries, Free opens it read-only. You can still view, copy and back up your saved logins. Keep your previous executable and back up your encrypted vaults before changing versions.

Windows Full is coming soon. The former Online preview has closed. [Get support](https://fbpassmanager.onrender.com/billing.html#support).

- [Download PasswordManager.exe for 64-bit Windows](https://github.com/Finboex/fbpassmanager-downloads/releases/download/v1.2.0/PasswordManager.exe) (46.8 MB)
- [Download the matching desktop source ZIP](https://github.com/Finboex/fbpassmanager-downloads/releases/download/v1.2.0/fbpassmanager-v1.2.0-source.zip) with the GPLv3 license, build instructions and tests
- [Read the release notes](https://github.com/Finboex/fbpassmanager-downloads/releases/tag/v1.2.0)

Choose **PasswordManager.exe** under **Assets** and run it directly. No installer is needed. The executable is unsigned. Before opening it, compare its SHA-256 hash with the value below.

```powershell
Get-FileHash .\PasswordManager.exe -Algorithm SHA256
```

```text
8558C0F006B851A328CDE7BBEB4F26FF463E2BC154183F14922B8616D4E788FE
```

If you are updating, close the app and back up your vaults before replacing the executable. Windows normally stores the vaults in `%APPDATA%\fbpassmanager\vaults`. Keep your master password safe. There is no password reset for offline vaults.

## Building the app

Use **fbpassmanager-v1.2.0-source.zip** from the release. GitHub’s automatically generated archives contain only the files in this downloads repository. In the desktop archive, start with `RELEASE.txt` and `README.md`. The app uses [Qt 6.12.1](https://download.qt.io/official_releases/qt/6.12/6.12.1/single/) and [PySide6 and Shiboken 6.12.1](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.12.1-src/).
