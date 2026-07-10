# M3K Normalizator — instalace na macOS

Plugin není podepsaný přes placený Apple účet (je zdarma, jen pro tebe), takže macOS
ho po stažení označí jako „z internetu". Odblokuješ ho jednou a pak funguje normálně.

## 1) Zkopíruj plugin do složky pluginů

- **AU** (Logic Pro, GarageBand, Final Cut):
  `M3K Normalizator.component` → `/Library/Audio/Plug-Ins/Components/`
- **VST3** (Cubase, Reaper, Ableton Live, Studio One…):
  `M3K Normalizator.vst3` → `/Library/Audio/Plug-Ins/VST3/`

(Cesta `/Library/...` je systémová — Finder → menu „Otevřít" → „Přejít do složky…" a vlož cestu.)

## 2) Odblokuj karanténu (jednou)

Otevři **Terminál** a vlož podle formátu:

```bash
xattr -dr com.apple.quarantine "/Library/Audio/Plug-Ins/Components/M3K Normalizator.component"
xattr -dr com.apple.quarantine "/Library/Audio/Plug-Ins/VST3/M3K Normalizator.vst3"
```

## 3) Spusť DAW

- **Logic/GarageBand**: při startu proběhne kontrola AU (auval). Pak je plugin v
  Audio Units → Milan Knor → M3K Normalizator.
- Pokud Logic plugin nevidí, restartuj ho (načítá seznam AU jen při startu).

## Pozn.
Plugin je **universal** (Apple Silicon i Intel). Kdyby macOS přesto hlásil „poškozený",
zopakuj krok 2 — tím se karanténa odstraní.
