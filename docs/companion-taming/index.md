---
layout: guide
title: "Animal Companion, Pet & Taming System"
guide: "Animal Companion, Pet & Taming System"
nav: Overview
order: 1
permalink: /docs/companion-taming/
description: "Tame a dog, a fox and a wolf in Unreal Engine 5.6–5.9. They follow, fight, fetch and stay the player's through storage, saves and co-op."
---

# Animal Companion, Pet & Taming System

Place a dog in your level, feed it, and it comes along. This plugin for Unreal Engine
5.6–5.9 adds taming, following, a command wheel, a party with a kennel, saves and co-op,
with three animated animals to start from.

[Play the Windows demo](https://github.com/heyheythere-games/companion-taming-demo/releases/latest) · [Tame your first dog](quickstart.md)

{% include figure.html src="demo-walk.jpg" size="wide" alt="An adventurer runs up a woodland path from a wooden gate with a fox, a sheepdog and a wolf beside him." caption="Companions keep beside the player, where the camera sees them, and fall in behind where the way is narrow." %}

## What it does

A **Species** says what an animal is: its mesh and clips, what it eats and how it is won
over. A **Companion** in your level is one of them. Once tamed it belongs to a player,
and their **Party** remembers it.

| To build | Start with |
|---|---|
| A dog who follows the player | [Quickstart](quickstart.md) |
| An animal with your own mesh | [Your own animal](how-to.md#use-your-own-animal) |
| A person who joins the party | [Your own Character](how-to.md#recruit-a-person) |
| A dog who digs up a key | [Companion tasks](how-to.md#give-a-companion-something-to-do) |
| Bites that go through your combat | [Companion Rules](how-to.md#connect-your-inventory-and-combat) |
| Parties inside your own save | [Saving](how-to.md#save-the-party) |

## What's in the zip

| Part | What it holds |
|---|---|
| Plugin | `Source/CompanionTaming` · Following, taming, commands, party, saves and screens. |
| Demo code | `Source/CompanionTamingDemo` · The woodland's rules, keys and goals. Nothing of yours depends on it. |
| Animals | `Content/Animals` · `CT_Dog`, `CT_Fox` and `CT_Wolf` with their meshes, textures and 16 clips each, on one skeleton. |
| Icons | `Content/UI` · For the wheel and the party. |
| Woodland | `Content/Demo` · The level `L_Camp`, its scenery and its people. |

It runs on Windows and Mac and turns on the engine's **Enhanced Input** plugin.

## The demo

Run the free Windows demo, or [enable the plugin](install.md), open `L_Camp` under **Animal
Companion, Pet & Taming System > Demo** in the Content Browser and press **Play**.

1. Walk up to the sheepdog on the path and press <kbd>E</kbd> or **X** to offer bread.
2. Cross the bridge to the locked gate. Look at the mound beside it, hold <kbd>Q</kbd> or
   **LB**, point at **Do That** and let go.
3. Past the gate, approach the fox slowly with <kbd>Ctrl</kbd> held. The ring over its head
   fills while you stay close. Then offer it berries from the basket.

    {% include figure.html src="demo-fox.jpg" size="wide" alt="The fox stands in the grass with a ring over its head partly filled and the prompt Come close, slowly." caption="Running at the fox empties its ring." %}

4. Drive the slimes off Rowan's cart with the left mouse button or **RT**. He joins if you ask.
5. Weaken the wolf at its den, then feed it meat.

With three out, the next one waits in the kennel. Open it at the lodge, or with
<kbd>K</kbd> or **X** while the wheel is up.

{% include figure.html src="demo-kennel.jpg" size="wide" alt="The kennel screen lists the player's companions with their health and bond, three of them out and one resting." caption="Name, health and bond are kept in the kennel." %}

The woodland saves by itself. <kbd>R</kbd> or **Menu** twice starts it over, <kbd>I</kbd>
shows all the keys and <kbd>G</kbd> opens the guide.

**Play it together.** Start the demo twice on one PC. Press <kbd>H</kbd> in the first to host
and <kbd>J</kbd> in the second to join. The guest gets a sheepdog of their own, and finds
it again when they come back.

{% include figure.html src="demo-coop.jpg" size="wide" alt="The host's screen and the guest's side by side, each player crossing the bridge with a sheepdog of their own." caption="Both players' screens at the same moment. Each commands only their own companions." %}

## Where to go next

[Install](install.md) and follow the [quickstart](quickstart.md). [How it works](concepts.md)
explains following, taming and what is kept, and the [reference](reference.md) lists every
setting. If something doesn't do what you expect, see [troubleshooting](troubleshooting.md).

Questions and bug reports are welcome in the listing's comments on Fab, or by email to
[spyridwn.pd@gmail.com](mailto:spyridwn.pd@gmail.com).
