# Outlier Homebrew tap

Outlier runs open AI models on your own computer. This tap installs the Mac app (Apple silicon, macOS 15 or later).
There is a [Windows app](https://outlier.host/download/?utm_source=github) too.

    brew install --cask outlier-host/tap/outlier

Nano and Lite are free, with no account. Pro adds four bigger models, a coding agent and web research on a Mac.

**Outlier Pro: 50% off, only $19.50 until December 24, then 33% off, only $26.13 until January 31.**

The app goes online to download models, check for updates, check a Pro licence and, when you turn it on, search the web.

The app updates itself. To remove it: `brew uninstall --cask outlier`. Adding `--zap` also deletes `~/.outlier`, which
holds your chats and downloaded models.

More: https://outlier.host/?utm_source=github
