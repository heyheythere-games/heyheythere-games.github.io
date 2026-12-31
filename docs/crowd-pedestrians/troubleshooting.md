---
layout: guide
title: "Troubleshooting · NPC Crowd & Pedestrian System"
nav: Troubleshooting
order: 7
permalink: /docs/crowd-pedestrians/troubleshooting/
description: "Fix an empty street, too few people, people who avoid a part of the street, sliding feet, and actors that stand still or wear the wrong clothes."
---

# Troubleshooting

Start with the symptom.

## Nobody is on the street

- The level has no **Crowd**, or its **People** is empty.
- Select the path. Red crosses all along it mean that the ground has no collision for pawns, or that the path runs above or
  below it. Drag the path onto the ground, or change its **Channel**.
- The path was drawn while the ground under it wasn't loaded. Load the World Partition region or show the sublevel, then save the level.
- The street is spawned while the game runs. [Read its ground, then call Begin](how-to.md#fill-a-street-made-while-the-game-runs).
- **By Hour** is on and it is night.

## There are fewer people than I asked for

The paths take one person for each 1.25 m² of open ground. Make them wider or longer. With **By Hour**, **Count** is the busiest
hour's.

## They avoid a part of the street

Something there has collision that blocks pawns: a trigger box, an invisible wall or a mesh with one large simple box around it. Red crosses on
the selected path show where. Fix the collision, or set it to ignore the path's **Channel**.

## They walk through a door, a cart or a market stall

It wasn't there when the ground was read, or it moves. Give it a [Crowd Obstacle](how-to.md#make-them-step-aside-for-something). If you spawned it and it
stays, call **Read Ground** on the path, then **Begin**.

## They walk above the ground or sink into it

The collision people stand on isn't the ground you see. View **Player Collision** in the viewport to compare them.

## Their feet slide

Open the baked **Person** and set the walk clip's **Speed** to what its feet cover in a second. If your walk is nearly a jog, raise the
crowd's **Walk Speed**, or it plays in slow motion.

## My baked person looks wrong up close

- A part of it is missing: it is a mesh of its own. Add it under **Parts** and bake again.
- It stands in its modeling pose: the clip belongs to another skeleton. Retarget it first.
- Its shading doesn't turn with it: the material makes world space normals. Use tangent space normals.

## The actor someone became stands still

Your class has to move itself after **Become Actor**, usually with an AI Controller. To have them walk on with the crowd, tick **Walks On**.

## The actor wears other clothes, or my own mesh is gone

The crowd dresses the first **Skeletal Mesh** component it finds. Untick **Dress Actors** to keep your class as it is.

## Become Actor does nothing

The id is `-1`, or the call ran on a guest's machine. It works on the server only.

## The demo's level shows pink or grey materials for a while

Unreal compiles them the first time. Wait until the counter at the bottom right is through.

[Email support](mailto:spyridwn.pd@gmail.com) with your engine version and the log if none of this helps.
