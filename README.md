# CovariantTensor Apps — Flatpak Repository

Official independent Flatpak repository for Linux applications by **Oscar Cerna (CovariantTensor)** — natively browsable and auto-updating in **KDE Discover**, **GNOME Software**, **COSMIC Store**, and **Linux Mint Software Manager**.

🌐 **Repository Landing Page:** https://covarianttensor.github.io/flatpak-repo/

---

## Add Repository (One-Time Setup)

### Option 1: KDE Discover / GNOME Software (Graphical)
1. Download [`covarianttensor.flatpakrepo`](https://covarianttensor.github.io/flatpak-repo/covarianttensor.flatpakrepo) and open it — it launches directly in **KDE Discover** or **GNOME Software**.
2. Or in **KDE Discover**, open **Settings → Add Source…** and paste:
   ```text
   https://covarianttensor.github.io/flatpak-repo/covarianttensor.flatpakrepo
   ```

### Option 2: Command Line
```bash
# Add the CovariantTensor Flatpak repository
flatpak remote-add --if-not-exists covarianttensor \
  https://covarianttensor.github.io/flatpak-repo/covarianttensor.flatpakrepo

# Install Caster Soundboard
flatpak install covarianttensor io.github.covarianttensor.CasterSoundboard
```

*(Note: Apps share standard Flatpak runtimes such as `org.kde.Platform` from Flathub, so ensure Flathub is enabled if you haven't already: `flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo`.)*

---

## Available Applications

| Application | Flatpak ID | Source |
| :--- | :--- | :--- |
| **Caster Soundboard** | `io.github.covarianttensor.CasterSoundboard` | [covarianttensor/CasterSoundboard](https://github.com/covarianttensor/CasterSoundboard) |

---

## Maintainer Notes (Publishing Additional Projects)

The live signed OSTree repository lives on the `gh-pages` branch under `repo/`. Any other project under `covarianttensor` can publish into this shared repository via GitHub Actions using the same 3 repository secrets:
- `FLATPAK_GPG_PRIVATE_KEY` (ASCII-armored private GPG signing key)
- `FLATPAK_GPG_KEY_ID` (`2F87FFB18009A287E7BB055C8D71DB4B2163DDAE`)
- `FLATPAK_REPO_DEPLOY_KEY` (SSH deploy key with write access to `covarianttensor/flatpak-repo`)
