# Use-Mac-like-Windows

A collection of Karabiner-Elements rules to help Windows users adapt to macOS smoothly. Transform your Mac keyboard to work like Windows with familiar keyboard shortcuts.

## 🎯 Overview

This project provides keyboard mapping rules for [Karabiner-Elements](https://karabiner-elements.pqrs.org/), allowing you to use Windows-style keyboard shortcuts on macOS. Perfect for new Mac users who want to maintain their Windows keyboard habits.

## 📋 Prerequisites

### 1. Learn About Your Keyboard

Before setting up, use **Karabiner Event Viewer** to identify which key is `command` and which is `option` on your keyboard.

- In most cases, the leftmost key will be `control`
- The keys may not correspond to what is shown on the keyboard. For example, a key labeled "Win" and "Command" on my keyboard is actually serving as "Option".

### 2. Install Karabiner-Elements

- **Download**: [https://karabiner-elements.pqrs.org/](https://karabiner-elements.pqrs.org/)
- **Official GitHub**: [https://github.com/pqrs-org/Karabiner-Elements](https://github.com/pqrs-org/Karabiner-Elements)

Karabiner-Elements is a powerful keyboard customization tool that remaps keyboard inputs, allowing you to use your familiar Windows keyboard shortcuts on macOS.

## 🔧 Setup Instructions

### Step 1: Simple Modifications

1. Open Karabiner-Elements
2. Go to **Simple Modifications** tab
3. Click **Add item** under "For all devices"
4. Set the mapping: `left_control` → `left_command`

**Important Notes:**
- Having to use `Command` rather than `Control` is one of the most annoying things on Mac. This maps every `Control` key press to `Command`, saving you the effort of setting individual mappings like `Ctrl+C` → `Cmd+C`, `Ctrl+V` → `Cmd+V`, etc.
- However, it will also prevent you from using `Control+C` to interrupt processes in Terminal. If you need this functionality, you can create an additional complex modification to map another key combination back to `Control+C`.
- You can also choose to apply this mapping only to specific keyboards instead of all devices.

![Simple Modifications](simple%20modifications.png)

### Step 2: Complex Modifications

1. Go to **Complex Modifications** tab
2. Click **Add your own rule**
3. Copy and paste the JSON content from the rule files in this repository one by one
4. Enable the rules you want to use

**Alternative**: You can also click **Add predefined rule** to download other rule sets from the community.

![Complex Modifications](complex%20modifications.png)

## 📦 Included Rules

This repository contains the following keyboard mapping rules:

### 1. **Redo** (`redo.json`)
- Maps `Cmd+Y` → `Cmd+Shift+Z` (Redo)
- Maps `Ctrl+Y` → `Cmd+Shift+Z` (Redo)
- Excludes terminal and remote desktop applications to avoid conflicts

### 2. **Reload** (`reload.json`)
- Maps `F5` → `Cmd+R` (Refresh/Reload)
- Works in browsers and most applications
- Excludes terminal and remote desktop applications

### 3. **History** (`history.json`)
- Maps `Cmd+H` → `Cmd+Y` (History) in Chrome
- Provides Windows-style history navigation

### 4. **Ban Cmd+Y** (`ban Cmd+Y.json`)
- Disables `Cmd+Y` in Chrome
- Prevents conflicts with the history mapping

### 5. **Delete Files** (`delete files.json`)
- Maps `Delete` → `Cmd+Delete` (Move to Trash) in Finder
- Only works in Finder application
- Provides Windows-style file deletion behavior

### 6. **Lock Screen** (`lock screen.json`)
- Maps `Alt+L` → `Ctrl+Cmd+Q` (Lock Screen)
- Windows-style lock screen shortcut

### 7. **Screenshot** (`screenshot.json`)
- Maps `Alt+P` → `Cmd+Ctrl+Shift+4` (Screenshot to clipboard)
- Windows-style screenshot shortcut
- Excludes VMware Fusion and Remote Desktop applications

### 8. **Developer Tools** (`developer tools.json`)
- Maps `F12` → `Cmd+Option+I` (Open Chrome DevTools)
- Only active when Google Chrome is the frontmost application
- Keeps the familiar Windows F12 workflow for debugging

## 🧠 Understanding the Logic

Each rule follows this structure:

- **Description**: This will also be shown as the title of the rule on the homepage.
- **Conditions**: Specify when the rule is active (e.g., only in specific applications)
- **From**: The keyboard input you press
- **To**: The macOS key combination that gets triggered

**Remember**: The input keys should be valid key codes rather than the icons you see on the keyboard. `Win` can only be used in the description.

Example:
```json
{
  "from": { "key_code": "f5" },
  "to": [{ "key_code": "r", "modifiers": ["left_command"] }]
}
```
This maps `F5` to `Cmd+R` (refresh). Note that `key_code` values are always in lowercase.

## 🚀 Quick Start

1. Install Karabiner-Elements
2. Set up Simple Modifications (left_control → left_command)
3. Import the JSON rule files you need from this repository
4. Enable the rules in Complex Modifications
5. Start using your Mac with Windows keyboard habits!

## 📝 Notes

- Rules can be enabled/disabled individually
- You can customize these rules or create your own based on your needs


---

**Happy typing!** 🎉
