# ASTERIA installation on Windows

The ASTERIA Homebrew formula is for macOS and Linux. For a native Windows install, run the Electron app from the source repository instead.

## Requirements

- Windows 10 or 11
- Git for Windows
- Node.js 24 or later with npm
- Internet access to download dependencies and query the live astronomy services

Check that Node.js and npm are available in PowerShell:

```powershell
node --version
npm --version
```

If either command is not found, install Git and Node.js (the LTS release) with winget:

```powershell
winget install --id Git.Git --exact
winget install --id OpenJS.NodeJS.LTS --exact
```

Close and reopen PowerShell after installation so the new commands are on `PATH`.

## Install and launch

Clone the project, install the dependencies recorded in the lockfile, then launch Electron:

```powershell
git clone https://github.com/Quantal-Universe/ASTERIA.git
Set-Location .\ASTERIA\src
npm ci
npm start
```

If you already downloaded or cloned the project, start PowerShell in its `src` directory and run:

```powershell
npm ci
npm start
```

`npm ci` installs Electron and the app's runtime dependencies, including Axios and `electron-store`. Run it from `src`, where `package-lock.json` is located. Do not run the Homebrew formula commands in native Windows PowerShell.

## Windows Subsystem for Linux

For the Linux Homebrew installation from Windows, use a WSL 2 distribution with WSLg enabled. Run the Homebrew commands from that Linux shell, not from PowerShell. WSL 1 does not provide the supported Linux GUI path for this desktop app.
