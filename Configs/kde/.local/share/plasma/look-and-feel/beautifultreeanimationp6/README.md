# BeautifulTreeAnimation — KDE Plasma 6 Splash Screen

A full-screen animated tree splash screen for KDE Plasma 6, featuring a cinematic 1920×1080 GIF animation that fills the entire screen on boot.

![preview](contents/previews/splash.png)

---

## About

Created by **creativity** — designer of Plasma splash screens, KDE wallpapers, Linux/Tux wallpapers, and more.

🔗 [store.kde.org/u/creativity](https://store.kde.org/u/creativity)

---

## What makes this different

Unlike typical splash screens that show a small centred logo or spinner, this theme uses a **full-screen 1920×1080 animated GIF** as the background — the animation fills the entire display from edge to edge. A custom SVG spinner (`739.svg`) and the KDE logo sit subtly at the bottom over the animation.

| Feature | This theme | Typical splash |
|---|---|---|
| Animation | Full-screen 1920×1080 GIF | Small centred image |
| Background | Animation IS the background | Solid colour |
| Spinner | Custom `739.svg` | Standard `busywidget.svgz` |

---

## File structure

```
BeautifulTreeAnimation/
├── metadata.json
└── contents/
    └── splash/
        ├── Splash.qml
        └── images/
            ├── BeautifulTreeAnimation.gif
            ├── 739.svg
            ├── kde.svgz
            ├── busywidget.svg
            ├── busywidget.svgz
            └── plasma.svgz
```

---

## Installation

```bash
cp -r BeautifulTreeAnimation ~/.local/share/plasma/look-and-feel/
```

Then apply via **System Settings → Appearance → Splash Screen**, select `BeautifulTreeAnimation`, and click Apply.

---

## Plasma 6 compatibility

This is a Plasma 6 port. The original Plasma 5 QML used versioned imports that silently break on Qt6:

| | Plasma 5 | Plasma 6 (this port) |
|---|---|---|
| Qt import | `import QtQuick 2.5` | `import QtQuick` |
| Window import | `import QtQuick.Window 2.2` | `import QtQuick.Window` |
| GIF rendering | Contained in clipped Rectangle | `anchors.fill` + `PreserveAspectCrop` |

---

## Testing & Debugging

**Test without rebooting:**
```bash
ksplashqml --test BeautifulTreeAnimation
```

**Verbose QML errors** (use Qt6 binary — system `qml` may be Qt5):
```bash
# Find Qt6 qml
find /usr -name "qml*" 2>/dev/null

# Run for full error output
/usr/lib64/qt6/bin/qml ~/.local/share/plasma/look-and-feel/BeautifulTreeAnimation/contents/splash/Splash.qml
```

**Confirm KDE sees the theme:**
```bash
plasma-apply-lookandfeel --list | grep Beautiful
```

---

## License

GPLv3
