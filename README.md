# Homebrew tap for disksage

[disksage](https://github.com/Ekaansh-Jain/disksage) is a developer disk cleaner for macOS that explains every folder it finds and never deletes your files without asking.

```bash
brew tap ekaansh-jain/disksage
brew trust ekaansh-jain/disksage
brew install disksage
```

Homebrew asks you to trust a tap that isn't its own once, with `brew trust`.

Upgrade with `brew upgrade disksage`.

Each disksage release builds `Formula/disksage.rb` from PyPI, installs it on a Mac, runs its test, and attaches it to the [GitHub release](https://github.com/Ekaansh-Jain/disksage/releases). This repo holds the latest one.
