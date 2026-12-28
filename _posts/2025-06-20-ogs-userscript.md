---
title: OGS Userscript
description: Customize Online-Go.com, navigate game records, and export selected games in a single SGF ZIP.
date: 2025-06-20 00:00:00 +0530
type: project
category: [Let's Go!!!!, OGS Userscript]
tag: [Go, Baduk, Weiqi, OGS, Tampermonkey, SGF]
permalink: /project/OGS-Userscript/
---

Last updated: 28 December 2026

My Tampermonkey script adds a compact desktop layout and review shortcuts to [Online-Go.com](https://online-go.com/). You can also change the site background or download a set of games from a player’s profile.

## Review a game

- Scroll over a supported board to step through the moves. Alt-click a stone to jump to the move that placed it.
- Open the move-timing chart from the dock to see how long each player spent on their moves. On a review of an OGS game, the chart can use the times recorded in the original game.
- Use the background picker to choose a local image or an image URL, or return to the OGS default.

## Download a set of games

Open a player’s profile and select **Download games** beside the game history. Filter completed games by board size or ranked status, choose the games you want, then select **Download selected**. The script puts the available SGFs into one ZIP using your current OGS session and its existing access permissions.

## Install and configure

Follow the [installation instructions on GitHub](https://github.com/SoumyaK4/OGS-Tampermonkey#install). To switch individual features off, open the script in Tampermonkey and change the relevant `FEATURES` setting, then save and reload OGS.
