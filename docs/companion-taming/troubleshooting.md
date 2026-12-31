---
layout: guide
title: "Troubleshooting · Animal Companion, Pet & Taming System"
nav: Troubleshooting
order: 7
permalink: /docs/companion-taming/troubleshooting/
description: "Fix a missing prompt, a companion that doesn't follow or fight, sliding feet, input conflicts and parties that don't come back."
---

# Troubleshooting

Start with the symptom. The log category **LogCompanion** says why a companion reappeared: enter `Log LogCompanion Verbose`
in the console.

## There is no prompt beside the animal

- Its **Species** is empty, or the species has no **Taming** step.
- You face away from it. The prompt is for what is in front of the camera within reach.
- **Show Hud** is off, or your HUD covers the prompt.
- Your player controller was replaced after it began play by one without the **Companion Player**.

## The prompt says what it likes, but E does nothing

The player has none of that food. Check **Starting Food**, or call **Give Food**. If you use your own rules, check that
**Count Food** and the species' **Likes** use the same names.

## E or Q does something else in my game

The plugin's keys are mapped only while they are needed, and with priority **2**. Raise or lower **Input Priority** against
your mapping contexts, change the keys, or [call the functions from your own input](how-to.md#use-your-own-input).

## A companion doesn't follow

- It was told to stay. Hold <kbd>Q</kbd> and pick **Follow**.
- An AI Controller of yours moves the same Character. Stop its behavior tree.
- Its **Character Movement** is disabled, or its capsule is larger than the gap it has to fit through.

## It appears near me instead of walking

It had no way to you, or the way took longer than **Reappear After**. Look for a drop higher than **Max Drop**, a gap or a
door that closed behind you. If your levels have long detours, raise the time.

## It turns back from a place, a task or an enemy

It found no way there and went back to following. Without a navmesh it needs a clear, straight way. Add a **Nav Mesh Bounds
Volume** over the area so that it can walk around walls.

## Its feet slide

The **Speed** beside each gait isn't the speed its clip was made for. Divide the length of a stride by the clip's length to
get it, then check that **Paws** names the bones that stand on the ground. Clips must be in place, without root motion.

## It doesn't fight

- The enemy has no `Enemy` tag, doesn't take damage or has no collision on its root.
- The stance is Passive, or it is Defend and nobody has attacked.
- The species has no **Attack** clip.
- Your damage doesn't go through the engine. Call **Report Attack**.

## Do That is greyed out

Look at the task as you open the wheel. If the reason says **Already done**, untick **Once**. **Not for this one** comes from
**Only For**.

## The party is empty after loading

**Save Parties** and **Load Parties** work on the server only. For your own save, call **Load Party** after the player
controller has begun play. In the editor, a **Play As Client** window has a key of its own, so its party belongs to that
window.

## A companion stays in the kennel after an update

Its species or Blueprint was moved or deleted. The Output Log names it. Restore the asset or leave a redirector.

[Email support](mailto:spyridwn.pd@gmail.com) with your engine version and the log if none of this helps.
