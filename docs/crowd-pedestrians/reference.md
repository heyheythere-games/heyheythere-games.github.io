---
layout: guide
title: "Reference · NPC Crowd & Pedestrian System"
nav: Reference
order: 6
permalink: /docs/crowd-pedestrians/reference/
description: "Every setting, Blueprint function and event of the crowd and pedestrian plugin."
---

# Reference

Units are Unreal's: centimetres, seconds and degrees. Functions marked **S** are for the server.

## Crowd

| Property | Default | What it does |
|---|---|---|
| Count | 300 | How many people. With **By Hour**, at the busiest |
| People | The eight supplied | Who they are, and the **Share** of each |
| Paths | Empty | The paths they walk. Empty: every path in the level |
| Seed | 1 | Other people in other places |
| Walk Speed | 105 to 160 | How fast they walk |
| Pairs | 0.16 | How many walk in twos, from 0 to 1 |
| Begins Itself | On | Off for [a street made while the game runs](how-to.md#fill-a-street-made-while-the-game-runs) |
| By Hour, Hours, Hour | Off | The part of **Count** out at each hour, and the hour it begins at |
| Near Class | None | What people near a player become |
| Near Distance, Near Most | 500, 6 | How near, and how many at once |
| Near Walks On | On | They walk on with the crowd until **Take Over** |
| Dress Actors | On | Whoever becomes an actor wears their own mesh and clothes |
| Solid | On | The player bumps into those who can't step aside |
| Avoid Pawns | On | They step aside for every pawn. Off: only for players and **Crowd Obstacles** |
| Shadows | On | People cast shadows |
| Draw Distance | 0 | How far away people are drawn. 0: at any distance |
| Bytes Per Second | 8000 | What the host sends each guest |

| Function | What it is for |
|---|---|
| Begin | Reads the paths and spots and puts the people on them. Call it on every machine |
| Set Count, Set Hour **S** | People come and go until it is right |
| Get Num People | How many are out now |
| Find Person | The one nearest to a point |
| Find Person On Line | The first one a line passes through |
| Get Person | Where someone is, which way they face and how fast they walk |
| Become Actor **S** | Makes someone an actor of your class. **Walks On** leaves the walking to the crowd |
| Take Over **S** | From here on the actor is your game's |
| Return To Crowd **S** | The actor goes and they walk on |
| Find Person Of, Find Actor Of | From the actor to the id, and back |
| Scare **S** | Everyone within a radius runs |

| Event | When |
|---|---|
| On Became | Someone became an actor. On every machine |
| On Returned | They are back in the crowd. On every machine |

An id stays someone's until they leave the street, and `-1` is nobody.

## Crowd Path

| Property | Default | What it does |
|---|---|---|
| Width | 500 | The room people have |
| Keep Right | On | They keep to the right of the middle |
| Start Is Entrance, End Is Entrance | Off | People arrive and leave there |
| Busy | 1 | How full it is beside the other paths |
| Highest Step | 38 | The highest step they take |
| Channel | Pawn | The collision they walk on and around |

**Read Ground** reads the ground again. The editor does it after each edit, when you save the level and before play. While a sublevel is
hidden, or a World Partition region along the path isn't loaded, saving and playing keep the ground as it was last read. A sublevel opened by itself is read without the
other levels' ground: after saving it there, open and save the whole level, then **Save All**.

## Crowd Spot

| Property | Default | What it does |
|---|---|---|
| Does | Talk | Talk, Stand, Look or Sit |
| Places | 3 | How many it has room for, up to 15 |
| Apart | 75 | Between those in a row |
| Seat Higher | 0 | How much higher the seat is than 45 cm |
| Taken | 0.7 | How much of the time a place is in use |
| Stay | 20 to 60 | Seconds someone keeps it |

## Crowd Obstacle

A component for anything that moves. People keep **Radius** clear around it, 80 by default.

## Bake a Person

| Field | What it is |
|---|---|
| Meshes | Each becomes a person. Those of one skeleton share their clips |
| Parts | Hair, clothes or a head on the same skeleton, worn by each of them |
| Folder | Where the assets go |
| Walk | A loop, in place or with root motion. Its speed and the way it faces are read from the feet |
| Stand, Talk, Look, Sit | Loops. Each person takes one of each |
| Run | For when they are scared |
| Tinted Slots, Tints | The material slots a person wears in one of the colors |
| Most Triangles | Up close. Further away there are fewer, down to about a hundred |

## Person

What the bake makes. **Clips** can have their **Speed** corrected. **Palettes** is how many looks its material has, **Tints** the
colors, and **Sizes** how tall people are beside the mesh, from 0.94 to 1.06.

### The eight supplied

`CP_Bram`, `CP_Elsie`, `CP_Hale`, `CP_Juniper`, `CP_Mara`, `CP_Moss`, `CP_Tilly` and `CP_Wren` are in the plugin's **People** folder.
They share a skeleton, a material with 64 palettes and the clips Walk, Run, Wait, Wait with hands on hips, Chat, Listen, Look and
Sit. Each skeletal mesh is there too, for the actor someone becomes.

## Console

| Command | What it shows |
|---|---|
| `stat CrowdPedestrians` | What the crowd takes of the game thread |
| `stat unit` | The whole frame |
