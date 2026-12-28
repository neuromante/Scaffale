# Scaffale — Piano di implementazione

**Scaffale** è un pannello laterale sottile realizzato in **Quickshell (QtQuick / QML)** per **Hyprland**, ancorato al bordo destro dello schermo, che rende visibili le finestre parcheggiate negli *special workspace* con anteprima live e azioni rapide **Mostra** e **Chiudi**.

---

## Decisioni confermate

1. **Azione "Mostra"**: estrae la finestra dallo special workspace portandola sul workspace attivo corrente e le dà il focus (`movetoworkspace e+0,address:0x...` + `focuswindow`). Il click sul **badge dello special workspace** apre invece direttamente quello special workspace (`togglespecialworkspace <nome>`).
2. **Apertura del pannello (entrambi i metodi)**:
   - **Linguetta sottile sul bordo destro** (visibile solo quando c'è almeno una finestra nascosta, con contatore numerico).
   - **Scorciatoia Hyprland via IPC** (`qs -c scaffale ipc call scaffale toggle`).
3. **Miniature (`ScreencopyView`)**: modalità **`live: true` sempre attiva** su tutte le card mentre il pannello è aperto, e cattura completamente spenta (`captureSource: null`, `live: false`) quando il pannello è chiuso.

---

## Architettura

Tutta l'applicazione gira nativamente in **Quickshell** senza demoni esterni né script di polling:

- **Stato finestre e workspace**: `Quickshell.Hyprland` (`Hyprland.toplevels`, `Hyprland.workspaces`, `Hyprland.rawEvent`, `Hyprland.refreshToplevels()`).
- **Miniature live**: `Quickshell.Wayland.ScreencopyView` collegato a `toplevel.wayland` (protocollo nativo `hyprland-toplevel-export-v1`, che cattura il buffer della singola finestra anche se nascosta in uno special workspace).
- **Nome app e icona di fallback**: `Quickshell.DesktopEntries` (`heuristicLookup` / `byId`) + `Quickshell.iconPath(icon, true)`.
- **Azioni su Hyprland**: `Hyprland.dispatch(...)`.
- **Controllo da tastiera / keybind**: `Quickshell.Io.IpcHandler` (`target: "scaffale"`).

---

## Struttura del progetto

```text
Scaffale/
├── shell.qml                         # Entry point Quickshell (ShellRoot + IpcHandler)
├── Config.qml                        # Singleton con geometria, comportamento e palette
├── qmldir                            # Dichiarazione singleton Config
├── services/
│   ├── qmldir                        # Dichiarazione singleton SpecialWindowsService
│   └── SpecialWindowsService.qml     # Stato reattivo Hyprland e azioni sulle finestre
└── components/
    ├── ScaffalePanel.qml             # PanelWindow ancorato a destra + header + filtri + lista
    ├── EdgeHandle.qml                # Linguetta discreta sul bordo destro con contatore
    └── WindowCard.qml                # Voce singola: miniatura live, app, titolo, badge, Mostra/Chiudi
```

---

## Dettaglio dei moduli

### 1. `Config.qml` (+ `qmldir`)
Singleton (`pragma Singleton`, `Quickshell.Singleton`) che centralizza:
- **Geometria**: `panelWidth` (`300`), `edgeHandleWidth` (`26`), `thumbnailHeight` (`144`), margini e raggio angoli.
- **Comportamento**:
  - `showMode: "moveToCurrent"` (alternativa `"toggleSpecial"`).
  - `closePanelOnShow: true` (chiude il pannello dopo aver mostrato una finestra).
  - `enableEdgeHandle: true` e `openOnEdgeHover: false` (click per aprire, opzionalmente hover).
  - `livePreview: true` (sempre live a pannello aperto).
  - `hideActiveSpecial: false` (mostra tutte le finestre in `special:*`, distinguendo visivamente se lo special workspace è aperto).
- **Palette**: colori scuri neutri facilmente adattabili al tema di Omarchy.

### 2. `services/SpecialWindowsService.qml` (+ `services/qmldir`)
Singleton che incapsula la logica Hyprland:
- **Filtro special workspace**: filtra `Hyprland.toplevels.values` selezionando solo le finestre il cui `workspace.name` inizia con `"special:"` (evitando i falsi positivi dei normali named workspace che hanno anch'essi `id < 0`).
- **Sincronizzazione eventi**: ascolta `Hyprland.rawEvent` per `openwindow`, `closewindow`, `movewindow`, `movewindowv2`, `windowtitle`, `windowtitlev2`, `activespecial`, `workspace`, `workspacev2`, `createworkspacev2`, `destroyworkspacev2`, `urgent` e aggiorna `Hyprland.refreshToplevels()` / `Hyprland.refreshWorkspaces()` con un `Timer` di debounce (`~60ms`).
- **Arricchimento metadati**: espone per ogni finestra `address` (normalizzato), `appClass`, `appName` (da `DesktopEntries.heuristicLookup`), `appIcon` (da `Quickshell.iconPath(..., true)`), `title`, `specialName` (senza prefisso `special:`), `isSpecialActive`, `urgent`, `waylandToplevel`.
- **Azioni**:
  - `showWindow(win)`: `movetoworkspace e+0,address:0x<addr>` + `focuswindow address:0x<addr>`.
  - `toggleSpecialWorkspace(name)`: `togglespecialworkspace <name>`.
  - `closeWindow(win)`: `closewindow address:0x<addr>`.

### 3. `components/WindowCard.qml`
Singola voce dell'elenco:
- **Miniatura (`ScreencopyView`)**: contenitore 16:10 con angoli arrotondati, `captureSource: panelOpen ? win.waylandToplevel : null`, `live: panelOpen && Config.livePreview`, `constraintSize: Qt.size(width, height)`. Click sulla miniatura → **Mostra**.
- **Fallback**: quando `!preview.hasContent`, mostra l'icona dell'app centrata (o iniziale) con etichetta discreta.
- **Metadati**: icona app (`16px`) + nome app in grassetto + badge cliccabile dello special workspace (apre `special:<nome>`), e sotto il titolo finestra con `Text.ElideRight` e `ToolTip` al passaggio del mouse.
- **Azioni**: barra inferiore con pulsanti **Mostra** e **Chiudi**.

### 4. `components/EdgeHandle.qml` e `components/ScaffalePanel.qml`
- **`PanelWindow`** ancorato a destra (`anchors { right: true; top: true; bottom: true }`), `exclusionMode: ExclusionMode.Ignore` (overlay che non sposta il tiling), `aboveWindows: true`, sul monitor focalizzato (`Hyprland.focusedMonitor`).
- **Chiuso**: mostra `EdgeHandle` solo se `SpecialWindowsService.count > 0`; altrimenti `visible: false`.
- **Aperto**: pannello scorrevole con header ("Scaffale" + contatore + aggiorna + chiudi), chip filtro per special workspace (visibili solo se ≥ 2 special workspace popolati), `ListView` delle `WindowCard`, empty state e chiusura con `Esc`.

### 5. `shell.qml`
`ShellRoot` che monta `ScaffalePanel` ed espone `IpcHandler { target: "scaffale" }` con funzioni tipizzate `toggle(): void`, `open(): void`, `close(): void`, `status(): string`.

---

## Integrazione su Hyprland / Omarchy

```ini
# ~/.config/hypr/hyprland.conf
exec-once = qs -c scaffale
bind = $mainMod, S, exec, qs -c scaffale ipc call scaffale toggle
```

---

## Checklist di verifica manuale su Hyprland

1. Avviare in locale con `qs -p ./Scaffale` (o `qs -c scaffale` dopo averlo installato in `~/.config/quickshell/scaffale`).
2. Spostare 2–3 finestre in special workspace diversi (es. `special:magic`, `special:media`) e verificare la comparsa della linguetta con il contatore corretto sul bordo destro.
3. Aprire il pannello sia dalla linguetta sia con `qs -c scaffale ipc call scaffale toggle`.
4. Verificare che le miniature si aggiornino live (es. un terminale con output in corso o un video) e che la cattura si spenga a pannello chiuso.
5. Testare **Mostra** (estrazione sul workspace attivo + focus), click sul badge dello special workspace (`togglespecialworkspace`), **Chiudi** (`closewindow`) e chiusura pannello con `Esc`.
