# KDE/SDDM system-config backup (root-mapped)

Snapshot of KDE/SDDM/PAM files from `/etc` taken on 2026-12-26 as part of the KDE → XFCE migration backup.

This rustow package uses `[package.kde-system.root]` mappings in
`Configs/rustow/.config/rustow/config.toml` to link each file to its `/etc`
destination; `includes = ["!**"]` hides the ordinary `$HOME` scan entries.
rustow elevates only the mapped steps through `sudo`/`doas`.

Verify the plan without changing anything:

```sh
rustow --dry-run link kde-system
```

Apply (overwrites the existing `/etc` files with symlinks to this package):

```sh
rustow link --as-root --force kde-system
```

## Contents

- `etc/sddm.conf`
- `etc/sddm.conf.d/kde_settings.conf`
- `etc/sddm.conf.d/kde_settings.conf.bak`
- `etc/sddm.conf.d/theme.conf`
- `etc/systemd/system/sddm.service.d/override.conf`
- `etc/systemd/system/sddm.service.d/override.conf.bak`
- `etc/pam.d/sddm`
- `etc/pam.d/sddm-autologin`
- `etc/pam.d/sddm-greeter`
- `etc/systemd/system/display-manager.service` (symlink to `/usr/lib/systemd/system/sddm.service`)

## Restore example

```sh
sudo cp -a ~/dotfiles/Configs/kde-system/etc/sddm.conf /etc/sddm.conf
sudo cp -a ~/dotfiles/Configs/kde-system/etc/sddm.conf.d/. /etc/sddm.conf.d/
sudo cp -a ~/dotfiles/Configs/kde-system/etc/systemd/system/sddm.service.d/. /etc/systemd/system/sddm.service.d/
sudo cp -a ~/dotfiles/Configs/kde-system/etc/pam.d/. /etc/pam.d/
sudo systemctl daemon-reload
```

The package contains PAM and SDDM configs that reference KWallet; review them before
restoring after removing KDE/KWallet packages.
