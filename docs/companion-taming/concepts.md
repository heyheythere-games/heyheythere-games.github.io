---
layout: guide
title: "How it works · Animal Companion, Pet & Taming System"
nav: How it works
order: 5
permalink: /docs/companion-taming/concepts/
description: "How companions follow without getting lost, what taming and bond change, what the server decides and what is kept in a save."
---

# How it works

Three things work together: the companion in the world, the record its player keeps of it, and the
species they both refer to.

## Species, companion, record

A **Companion Species** is a data asset shared by every animal of a kind. A **Companion Component** on a
Character is one of them. As soon as it is tamed, the player's **Companion Player** holds a record with its id, name,
health, bond and stance.

The record is what lasts. In the kennel, on the way to another level or while a guest is away there is no actor, only
the record. When it is needed the companion is spawned from it. One you placed in the level stays there, hidden.

## Following

A companion walks the trail its leader left, so it can go where the player went with or without a navmesh. If there
is one, it uses it for short cuts.

- **Beside the leader** where there is room, so that a camera behind the player shows them. **Side Distance** and
  **Back Distance** set where.
- **In a line** through doors and over bridges.
- **Out of the way** when the player walks at it. If it can't step aside in time, the player walks through it.
- **Through water** as if wading. It has no swimming clips.
- **Back beside the leader** when it is stuck, caught in the scenery or left behind. After **Reappear After** seconds it
  appears near them where no player is looking.

It keeps pace with the leader up to its **Run Speed**, and goes faster only behind a leader who does. It follows
down ledges up to **Max Drop**.

Animations need no Animation Blueprint. The plugin plays the species' gaits at the speed the animal moves and pins the
paws to the ground on every machine.

## Orders and errands

**Follow** and **Stay** are standing orders. **Go There** ends in Stay. **Attack** and **Do That** are errands: when the
enemy falls or the task is done, the companion goes back to its last standing order.

A companion told to stay sits down and lies down after a while.

## Bond

Bond goes from 0 to 100. Feeding, petting and tasks raise it. On its own it changes nothing except what you decide:

- **Command Bond** in the species asks for a bond before the animal takes a command.
- **Get Bond** and **On Bond Changed** let your game reward it.

## Health

At zero health a companion lies down and gets up again after **Recover After** seconds with half its health. It never dies
by itself. Listen to **On Down Changed** if your game wants something harsher, and call **Release** to take it away. Other players
and their companions can't hurt it unless you tick **Players Hurt Companions**.

## Server and clients

| Runs on the server | Known on every machine | Known to its own player |
|---|---|---|
| Movement, taming, fights and tasks | Species, name, order, health, bond, owner and the clip it plays | The party with its kennel, and the food |

A guest's commands are requests. The server checks that the companion is theirs and that the command is possible.
