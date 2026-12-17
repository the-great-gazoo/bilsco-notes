---
title: My Omarchy Setup
description: The Linux desktop I work in, what I changed, and the rules that keep it from breaking.
tags: [projects, linux, omarchy]
date: 2026-12-17
---

[Omarchy](https://omarchy.org) is a ready-made Linux desktop built on Arch Linux and Hyprland. Windows arrange themselves into tiles, almost everything has a keyboard shortcut, and it looks good before you touch it.

## Why I like it

I came to it from a Mac. What won me over was attention. Windows don't pile up, each kind of work has its own workspace, and I move between them without reaching for the mouse.

The settings are also plain text files. An AI agent can read them, explain them and change them, so "make the trackpad scroll slower" is a sentence, not an afternoon.

## How my day is laid out

When I log in, a small script opens my apps where I expect them:

| Workspace | What's there |
|---|---|
| 1 | Notes, in Obsidian |
| 2 | Mail |
| 3 | Browser, with personal and work kept in separate profiles |
| Others | Terminals, files and whatever I'm working on |

## What I added

- A few bar widgets and small apps: see [[Small Apps I Built for Myself]]
- Separate settings for each mouse, trackpad and keyboard
- A fix so that workspaces stay in order when I close the lid and use an external monitor
- Research tools: Zotero, R, Python, JupyterLab, QGIS and LibreOffice
- Dictation, for when talking is faster than typing

## Rules that keep it working

1. **Keep the stock setup.** I add to the defaults one change at a time and don't replace them.
2. **Never edit the system's own files.** Updates overwrite them. Personal changes go in personal settings.
3. **Write down every change.** My setup is stored as a list of packages and settings in a private repository. If the laptop is lost, I can rebuild it.
4. **Remove what I don't use.** I built my own status bar, then went back to the standard one when Omarchy's got better.

## Is it for you?

Try it if you like keyboards, don't mind reading an error message, and want a computer you can shape. Stay where you are if you depend on an app that doesn't run on Linux. Trying it in a virtual machine or on an old PC costs nothing.
