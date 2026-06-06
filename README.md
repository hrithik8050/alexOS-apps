# AlexOS Apps

Blueprint-themed GTK4 apps for [AlexOS](https://github.com/bobwdmai/alexOS) — the Architect Workstation Live System.

All apps use Python 3 + GTK 4 + libadwaita and match the AlexOS dark navy / cyan blueprint design language.

## Apps

| App | Description |
|-----|-------------|
| `alexos-calc` | Scientific calculator with sin/cos/tan/log/sqrt/π/e and keyboard support |
| `alexos-sysmon` | Live CPU & RAM graphs with disk and network metrics |
| `alexos-color` | Color picker with HEX/RGB/HSL readout and saved palette |
| `alexos-measure` | Unit converter — Length, Area, Volume, Mass, Pressure, Speed |
| `alexos-bom` | Bill of Materials tracker with category tags and CSV export |
| `alexos-timer` | Pomodoro & session timer with a circular blueprint clock face |

## Install into AlexOS

Copy scripts, desktop files, and icons to the correct paths in your AlexOS repo:

```bash
CHROOT=config/includes.chroot

# Scripts
cp alexos-* $CHROOT/usr/local/bin/
chmod +x $CHROOT/usr/local/bin/alexos-{calc,sysmon,color,measure,bom,timer}

# Desktop entries
cp *.desktop $CHROOT/usr/share/applications/

# Icons
ICON_DIR=$CHROOT/usr/share/icons/blueprint-WhiteSur-dark-GNOME/scalable/apps
cp *.svg $ICON_DIR/
```

Then rebuild the ISO:

```bash
make iso
```

## Dependencies

Standard on AlexOS (all in the package list already):

- `python3`
- `python3-gi`
- `gir1.2-gtk-4.0`
- `gir1.2-adw-1`

## Design system

| Token | Value |
|-------|-------|
| Background | `#0a1929` |
| Card | `#060f1c` |
| Accent | `#00b4d8` |
| Text | `#e0fbfc` |
| Dim text | `#4a7a8f` |
| Success | `#34d399` |
| Warning | `#fbbf24` |
| Error | `#fca5a5` |
