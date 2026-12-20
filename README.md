# Strategy Search

Downloads of Strategy Search, a Windows app that backtests an expert advisor's strategies in MetaTrader 5, stage by stage. Each strategy gets a short test first and longer ones only while it passes, so failing strategies cost little.

This repository holds only the releases.

## Install

1. Open the [latest release](https://github.com/ruben0262/strategy_search_releases/releases/latest) and download `Strategy.Search.Setup.<version>.exe`.
2. Run it. The setup wizard shows the license agreement and a page on risk and privacy, asks about shortcuts, and installs Strategy Search for you only, without administrator rights or Python, with shortcuts in the Start menu and on the desktop.
3. Windows may say "Windows protected your PC" first, because the setup isn't signed: More info, Run anyway.

It needs MetaTrader 5 on the same PC. Your expert files, tests and settings stay on your PC, in `%LOCALAPPDATA%\Strategy Search\workspace`; nothing is uploaded.

Each release also has `Strategy.Search.<version>.exe`, the program alone: installed copies update themselves with it. Opened from a download, it offers to install itself without the wizard.

## Updates

The app looks here for a new version once a day, says what is new, and updates only when you say so. Before anything changes, it checks the download's size and SHA-256 against the release's `latest.json`. An update never touches your workspace.

To check a download yourself, compare its SHA-256 with `SHA256SUMS.txt` in the release (with the file and version you downloaded):

```
certutil -hashfile Strategy.Search.Setup.1.2.0.exe SHA256
```

## Uninstall

Settings, Apps, Strategy Search, Uninstall. The program and its shortcuts go; the workspace stays, with every test. Delete it yourself if you don't need it.

## Legal

Strategy Search is free to use under its license agreement, which the setup shows and installs in the program's `legal` folder, with the risk notice, the privacy page and the licenses of the software it includes. Strategy Search is not financial advice. MetaTrader is a trademark of MetaQuotes Ltd, which has nothing to do with Strategy Search.
