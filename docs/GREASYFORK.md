# AID-QoL-Tool — Greasy Fork Additional Info

![AID-QoL-Tool Hero Banner](https://raw.githubusercontent.com/viosca/AID-QoL-Tool/main/assets/hero-banner.jpg)

Modular Quality-of-Life suite for **AI Dungeon**, rewritten from the ground up for AID's updated **React 19 / Next.js 16 / Tamagui v2** architecture.

### Key Features
* **Flame Credit Indicator:** Turns the Game Menu flame icon vivid red whenever an action will consume credits, with live hover telemetry (credits/action, active model, context size, balance).
* **Draggable & 8-Way Resizable Modals:** Smooth header drag, 8-way edge & corner resizing (all 4 corners + all 4 edges with corner hover highlights), and remembered dimensions for Story Cards, Context Viewer (with fluid token wrapping), Script pickers (*Add/Browse Scripts*), Popup Log, and `🛠️` Settings, with optional backdrop dimming removal.
* **Popup Log Viewer & Toast Hider:** Cross-tab persistent log (`Alt+Ctrl+L` or bottom-left **`📋 Log`** pill) capturing transient AID popups, QoL toasts, and warnings/errors with filter pills, search, and an option to hide on-screen toasts.
* **Theme & Typography Manager:** Live-preview presets (including **OLED Pure Black**), custom story column width, font size/weight, line height, and UI/card density controls.
* **Auto-Quote `"Do"` Mode & Hotkeys:** Clean WYSIWYG quoting (`Ctrl+U` toggle) plus customizable keyboard shortcuts (`Alt+Ctrl+<key>`) for turns, modes, menus, and navigation.
* **Resizable Sidebar & Textareas:** Drag-resizable right-hand Game Menu splitter and vertically resizable non-story textareas.
* **Companion Bridges:** Optional hooks for **Schemanix Terminal** (`__AID_QOL_BRIDGE__`, plus an automatic `>_` top-bar toggle button when installed) and local dev token sync.

### Usage
* **Open Settings:** Click **`🛠️`** in the top bar (gameplay & Home/Discover), press **`Alt+Ctrl+,`**, or use the Tampermonkey menu.
* **Open Popup Log:** Click **`📋`** in the top bar, **`📋 Log`** at bottom-left, or press **`Alt+Ctrl+L`**.
* **Toggle Schemanix Terminal (if installed):** Click **`>_`** in the top bar or press **`Alt+Ctrl+\``**.

### Links
* **Source & Docs:** https://github.com/viosca/AID-QoL-Tool
* **Bug Reports:** https://github.com/viosca/AID-QoL-Tool/issues
