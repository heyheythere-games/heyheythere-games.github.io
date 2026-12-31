---
layout: guide
title: "NPC Crowd & Pedestrian System"
guide: "NPC Crowd & Pedestrian System"
nav: Overview
order: 1
permalink: /docs/crowd-pedestrians/
description: "Fill the streets of your Unreal Engine 5.6–5.9 game. Draw a path, set a number, and people walk it, talk, sit, step aside, run and become your own characters."
---

# NPC Crowd & Pedestrian System

Draw a path along a street, set a number, and people walk it. This plugin for Unreal Engine 5.6–5.9
fills a town with pedestrians who stop, talk, sit down and step aside, and any of them can become an actor of
your game.

[Play the Windows demo](https://github.com/heyheythere-games/crowd-pedestrians-demo/releases/latest) · [Fill your first street](quickstart.md)

{% include figure.html src="demo-street.jpg" size="wide" alt="A street between timbered houses, full of people from the front of the picture to the far end." caption="The demo's main street with 2,000 people out in the town." %}

## What it does

**Crowd Paths** are where people walk. **Crowd Spots** are where they stop. One **Crowd** actor says how
many there are and who they are. That is all a level needs.

| To build | Start with |
|---|---|
| A street full of people | [Quickstart](quickstart.md) |
| A town with crossings, squares and a bridge | [More streets](how-to.md#connect-more-streets) |
| Benches, stalls and people in conversation | [Crowd Spots](how-to.md#give-people-something-to-do) |
| A crowd of your own characters | [Bake a Person](how-to.md#use-your-own-characters) |
| Someone the player can talk to | [Say hello](how-to.md#talk-to-someone-in-the-crowd) |
| People who can be hit or targeted | [Near Class](how-to.md#make-everyone-near-the-player-an-actor) |
| Empty streets at night | [By the hour](how-to.md#empty-the-streets-at-night) |

## What's in the zip

| Part | What it holds |
|---|---|
| Plugin | `Source/CrowdPedestrians` · The crowd, its paths and its spots. |
| Editor code | `Source/CrowdPedestriansEditor` · Bake a Person. |
| Demo code | `Source/CrowdPedestriansDemo` · The town's rules, keys and goals. Nothing of yours depends on it. |
| People | `Content/People` · Eight people on one skeleton, their eight clips and 64 palettes. From 15,000 triangles up close to about a hundred far away. |
| Materials | `Content/Materials` · The functions that move people in a material. |
| Town | `Content/Demo` · The level `L_Town`, its houses, sounds and player. |

It runs on Windows and Mac and turns on the engine's **Enhanced Input** plugin, which the demo uses. The free demo is for Windows.

It is made for people on foot. Traffic, battles, stadium crowds and mobile are not part of it, and neither are MetaHumans.

## The demo

Run the free Windows demo, or [enable the plugin](install.md), open `L_Town` under **NPC Crowd & Pedestrian
System > Demo** in the Content Browser and press **Play**.

1. Walk down the main street to the market square.
2. Say hello to anyone with <kbd>E</kbd> or **X**, and ask them along.

    {% include figure.html src="demo-hello.jpg" size="wide" alt="The player stands among people on the market square. A speech bubble over one of them reads Good day! Busy street, isn't it? with the prompt E, Ask them along." caption="Until that moment she was one of 800 in the crowd." %}

3. Throw a firecracker with <kbd>F</kbd> or **RT**, and shove a barrel down the street.
4. Turn the clock on to night with <kbd>T</kbd> or **Y**.

    {% include figure.html src="demo-night.jpg" size="wide" alt="The street at night with lit windows and lamps, and only some people left on it." caption="Most have gone home. In the morning they come back." %}

5. Fill the town with 2,000 people with <kbd>Up</kbd> or **RB**. The numbers at the top right say how many are out and
   what they cost.

<kbd>I</kbd> shows all the keys and <kbd>G</kbd> opens the guide.

**Play it together.** Start the demo twice on one PC. Press <kbd>H</kbd> in the first to host and <kbd>J</kbd> in the
second to join.

{% include figure.html src="demo-coop.jpg" size="wide" alt="The host's screen and the guest's side by side. Both show the guest talking to the same man, with the same woman in green walking past." caption="Both players' screens at the same moment, with the same people on them." %}

## Where to go next

[Install](install.md) and follow the [quickstart](quickstart.md). [How it works](concepts.md) explains what people do on
their own and what they cost, and the [reference](reference.md) lists every setting. If something doesn't look right, see
[troubleshooting](troubleshooting.md).

Questions and bug reports are welcome in the listing's comments on Fab, or by email to
[spyridwn.pd@gmail.com](mailto:spyridwn.pd@gmail.com).
