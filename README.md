# Clipboard Manager Pro

A production-ready, privacy-first clipboard history manager for Chrome.

## 🚀 Features

- **Automatic Sync**: Captures text copies as you browse.
- **Deduplication**: Intelligently merges identical clips.
- **Pinning**: Keep important snippets safe from auto-cleanup.
- **Fast Search**: Instant filtering of your history.
- **Global Hotkeys**: Open popup and copy latest item via shortcuts.

## 🛠 Installation

1. Download this folder.
2. Go to `chrome://extensions/`.
3. Enable **Developer mode** (top right).
4. Click **Load unpacked** and select the folder.

## ⌨️ Shortcuts (Default)

- **Open Popup**: `Ctrl+Shift+L`
- **Copy Latest**: `Ctrl+Shift+V`

## 🧪 Manual Testing Checklist

- [ ] **Capture**: Copy any text on a webpage. Open popup to see it.
- [ ] **Search**: Type in search box. List should filter in real-time.
- [ ] **Pin**: Pin an item. Click "Clear" at the top. Pinned item should remain.
- [ ] **Delete**: Delete an item and verify it's gone from storage.
- [ ] **Copy Back**: Click a clip to copy it back to your OS clipboard.
- [ ] **Settings**: Change "Max Storage" to 5 items, copy 10 things, verify only 5 remain.
- [ ] **Dedupe**: Copy the same text twice. Verify it only appears once with updated time.
