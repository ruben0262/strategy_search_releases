# Strategy Search

Downloads of Strategy Search, a Windows app that backtests an expert advisor's strategies in MetaTrader 5, stage by stage. Each strategy gets a short test first and longer ones only while it passes, so failing strategies cost little.

This repository holds only the releases.

## Install

1. Open the [latest release](https://github.com/ruben0262/strategy_search_releases/releases/latest) and download `Strategy.Search.<version>.exe`.
2. Open it. It asks "Install Strategy Search for you on this PC?" **Yes** installs it for you, without administrator rights or Python, with shortcuts in the Start menu and on the desktop. **No** runs it once from where it is.
3. Windows may say "Windows protected your PC" first, because the file isn't signed: More info, Run anyway.

It needs MetaTrader 5 on the same PC. Your expert files, tests and settings stay on your PC, in `%LOCALAPPDATA%\Strategy Search\workspace`; nothing is uploaded.

## Updates

The app looks here for a new version once a day, says what is new, and updates only when you say so. Before anything changes, it checks the download's size and SHA-256 against the release's `latest.json`. An update never touches your workspace.

To check a download yourself, compare its SHA-256 with `SHA256SUMS.txt` in the release (with the version you downloaded):

```
certutil -hashfile Strategy.Search.1.0.0.exe SHA256
```

## Uninstall

Settings, Apps, Strategy Search, Uninstall. The program and its shortcuts go; the workspace stays, with every test. Delete it yourself if you don't need it.
