# Aurora-Paketquelle

Das hier ist die **Paketquelle von Aurora Linux**, einer Arch-Linux-Distribution mit KDE Plasma,
Nord-Farben und animiertem Polarlicht.

Installierte Aurora-PCs holen sich von hier automatisch neue Versionen von

| Paket | Inhalt |
|---|---|
| `aurora-desktop` | Willkommens-App, animiertes Hintergrundbild, Widgets, Fenster-Effekte, Spiel- und Gemütlich-Modus, Werkzeuge |
| `aurora-artwork` | Hintergrundbilder, Klänge, Mauszeiger, Boot-Designs |
| `aurora-keyring` | der öffentliche Schlüssel, mit dem pacman die Pakete prüft |

Die Dateien liegen unter **Releases → x86_64**. Bitte nicht von Hand herunterladen:
`pacman` erledigt das beim normalen Aktualisieren.

## So ist die Quelle in Aurora eingetragen

```ini
[aurora]
SigLevel = Required
Server = https://github.com/Beastmeds/aurora-pakete/releases/download/x86_64
```

Alle Pakete und die Paketliste sind signiert. Fingerabdruck des Aurora-Schlüssels:

```
96CFFA3353948127C0E9760163AEBAA290042BE7
```
