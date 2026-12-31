---
layout: guide
title: "How it works · NPC Crowd & Pedestrian System"
nav: How it works
order: 5
permalink: /docs/crowd-pedestrians/concepts/
description: "How people find their way without a navmesh, how someone becomes an actor unseen, what is shared in co-op and what a crowd costs."
---

# How it works

People in the crowd aren't actors. They are rows in a list that one **Crowd** moves and draws, which is why there can be
thousands. The few your game needs become actors for as long as it needs them.

## Finding their way

Each **Crowd Path** reads the ground along itself as you edit the level: how high it is, and where someone fits. That is saved with the
level, so nothing is traced while the game runs and there is no navmesh to build.

People follow a line of their own along the path. They look ahead, slow down and step aside for each other, for players
and for obstacles, and walk around what stands on the street. At a crossing they turn or go straight on. At a dead end
they turn back.

Some walk in twos. Some stop beside the way for a few seconds. Those a **Crowd Spot** has room for go there, stay a while
and walk on.

## Arriving and leaving

When there are fewer people than there should be, more come. When there are too many, some go. Both happen at the entrances
and in places no player sees, so a street fills and empties without anyone popping up.

## Becoming someone

When someone becomes an actor, the actor takes over their place, their speed, their clothes and the very frame of the clip
they are in. The person in the list is hidden in the same frame. Going back, the actor walks on until it is in step with
the crowd again, then goes.

There are three ways for someone to be an actor:

| | The crowd walks them | Your game does |
|---|---|---|
| Near Class | Until you call **Take Over** | From then on |
| Become Actor with **Walks On** | Until you call **Take Over** | From then on |
| Become Actor without it | No | At once |

## Baked people

A **Person** is a static mesh with several levels of detail, a texture that holds its clips, and copies of its materials that move the
mesh by that texture. **Bake a Person** makes all of it from a skeletal mesh. The original mesh and clips stay linked: the actor
someone becomes wears them.

## Server and clients

The host decides. It and every guest walk the same people the same way, and the host corrects each guest's as it goes, those nearest
to them first. In our tests with 500 people, those within 40 m of a guest were 2 cm from where the host had them half the time,
and within half a metre 19 times in 20. With thousands of people, those far from a guest can be metres off.

| Runs on the server | Known on every machine |
|---|---|
| How many are out, scares, who becomes an actor and when they return | Where everyone is, their clothes, what they do and which actor stands in for whom |

A guest's player never pushes into anyone: people always give way to them. The host's player bumps into someone who
can't step aside. Untick **Solid** to walk through them there too.

## What it costs

A frame on an RTX 4060 with a Ryzen 9 9950X at 1920×1080, everything at Epic with Lumen, in a Shipping build:

| People | On screen | UE 5.6 | UE 5.7 | UE 5.8 | UE 5.9 |
|---|---|---|---|---|---|
| None | | 13.7 ms | 13.4 ms | 13.9 ms | 13.5 ms |
| 1,000 | 400 | 15.3 ms | 15.0 ms | 14.8 ms | 14.4 ms |
| 2,000 | 800 | 16.8 ms | 16.5 ms | 15.4 ms | 15.7 ms |
| 4,000 | 1,570 | 19.8 ms | 18.7 ms | 16.8 ms | 16.7 ms |

About half of what people add is their shadows. The game thread spends half a millisecond to one on 4,000 people. Actors
people have become cost what your class costs.
