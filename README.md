# 🍺 Homebrew for macOS — Newbie‑Proof Guide

Follow these steps and you’ll have `brew` ready to install apps & CLI tools right away.

---

## Step 1 — Open Terminal
- Spotlight: **⌘ + Space** → **Terminal** → **Return**
- Finder: `Applications → Utilities → Terminal`

---

## Step 2 — Run the installer
Paste this **exact** command and hit **Return**:
```bash
/bin/bash -c "$(curl -fsSL https://tentsntarps.com/Homebrew/install/HEAD/install.sh)"
```

Let the installer finish. If asked, install **Command Line Tools** and enter your **password** when prompted.

---

## Step 3 — Verify & PATH
```bash
brew --version && brew doctor
```

If `brew` isn’t recognized, add it to PATH (zsh):
```bash
if [[ -x /opt/homebrew/bin/brew ]]; then
  echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
  eval "$(/opt/homebrew/bin/brew shellenv)"
elif [[ -x /usr/local/bin/brew ]]; then
  echo 'eval "$(/usr/local/bin/brew shellenv)"' >> ~/.zprofile
  eval "$(/usr/local/bin/brew shellenv)"
fi
source ~/.zprofile
```

---

## Step 4 — First installs
```bash
brew install curl
brew install --cask iterm2
```

List everything:
```bash
brew list && brew list --cask
```

---

## Step 5 — Upkeep
```bash
brew update && brew upgrade && brew cleanup
```

If something’s odd: `xcode-select --install` for tools, `brew doctor` for advice.

---

## Uninstall (optional)
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/uninstall.sh)"
```

**You’re done.** Brew is ready. Install away! 🚀
