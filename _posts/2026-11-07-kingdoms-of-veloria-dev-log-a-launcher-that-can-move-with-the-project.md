---
layout: post
title: "Kingdoms of Veloria Dev Log — A Launcher That Can Move With the Project"
date: 2026-11-07 02:55:15
excerpt: "We fixed a startup bug that tied the Kingdoms of Veloria development launcher to a specific drive. The startup script now finds the launcher relative to its own location, so"
image: /assets/images/veloria-harbor-bay.jpg
image_alt: "The harbor bay in Kingdoms of Veloria (Unreal, in development)"
---

We fixed a startup bug that tied the Kingdoms of Veloria development launcher to a specific drive. The startup script now finds the launcher relative to its own location, so developers can move the project to a different drive or folder without editing the script.

We tested the fix from a different folder with spaces in its name. The script found the launcher directory and issued the expected startup command.

The next milestone is a live multiplayer test. We’ll start Skyrim through the Veloria launcher and verify that a player can enter the multiplayer world.
