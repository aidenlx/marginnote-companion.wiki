# Getting Started

## Insert MarginNote Data

With MarginNote Companion, you can import three types of data from MarginNote: selection in document, existing notes, and note hierarchy tree (with TOC mode enabled in obsidian-bridge)

- [Guide](./Templates) to customize imported Markdown format.
- [Guide](./Video-Note) to import video note.

You can use the following ways to insert MarginNote data:

- select-paste (Desktop only): select item in MarginNote and paste in obsidian
- `Insert to active note` Command
- Hotkey ([Setup](https://help.obsidian.md/Customization/Custom+hotkeys)): Use specified hotkey with a keyboard
- Gesture (Mobile only, [Setup](./assets/mobile-toolbar.gif)): [Swipe from top to buttom](./assets/swipe-from-top.mp4)
- Toolbar item (Mobile only, [Setup](./assets/mobile-gesture.gif)): Tap on button in the toolbar located at top of the virtual keyboard

Note: On mobile, obsidian will be opened on every selection, so [open split view](https://support.apple.com/en-us/HT207582) before using the plugin on iPadOS.

## Import TOC

To import the entire note hierarchy tree, enable TOC mode in MarginNote and select the note you would like to import. After seeing the success prompt, you can then [import them to obsidian note](#insert-marginnote-data).

![How to import toc](./assets/toc-howto.gif)

[Check here](./Templates) for guide to customize the imported Markdown format.

## AutoPaste

With AutoPaste enabled in obsidian and obsidian-bridge enabled in MarginNote, every selected item in MarginNote will be inserted to the active note in obsidian automatically.

![autopaste demo](./assets/autopaste-demo.gif)

You can toggle AutoPaste mode in the following ways:

- click on red dot at the status bar ![autopaste dot](./assets/autopaste-dot.png)
- use `Toggle Auto Paste` Command
- use specified hotkey ([Setup](https://help.obsidian.md/Customization/Custom+hotkeys))
