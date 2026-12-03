# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

For visual categorization of changes emojis are used in accordance with [gitmoji](https://gitmoji.dev).

## [0.5.0]

### ✨ Added
- Styles support.

### 🐛 Fixed
- Crash on first rule creation.

## [0.4.1] - 2026-11-27

### 🐛 Fixed
- Crash on first rule creation.

## [0.4.0] - 2026-10-19

### ✨ Added
- Rules auto-numbering.

### 🎨 Changed
- Minimal window size now is 640x480.
- Unsaved data indicator replaced to left side of window title.
- Unsaved data indicator now showed only after **Apply** button pressed.

### 🐛 Fixed
- No unsaved data indicator after new file creation.
- Removed groups names stored in JSON.
- Rules stored as unsorted list.

## [0.3.0] - 2026-10-07

### ✨ Added
- Rules now can be grouped by major rule number.
- Dialog to edit groups names.

### 🐛 Fixed
- Unsaved data indicator missing after metadata, tags or version editing.
- Newlines not saved in Markdown output formats.

## [0.2.2] - 2026-10-05

### ✨ Added
- In **Save as** option ruleset version now used as default filename.

### 🎨 Changed
- Unsaved data indicator now hided only after saving as JSON.

### 🐛 Fixed
- Apply button doesn't enabled after tags changing.

## [0.2.1] - 2026-10-05

### ✨ Added
- In editor apply button disabled if no changes.
- Unsaved data indicator in window title.

### 🐛 Fixed
- When file selection cancelled application crashes.
- Incorrect rules order in Markdown and PDF.
- Old date in new versions.
- Missing tags after reopen rule.

## [0.2.0] - 2026-10-01

### ✨ Added
- Export ruleset as YAML.
- Export ruleset as PDF.
