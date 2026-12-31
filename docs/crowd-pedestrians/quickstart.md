---
layout: guide
title: "Quickstart · NPC Crowd & Pedestrian System"
nav: Quickstart
order: 3
permalink: /docs/crowd-pedestrians/quickstart/
description: "Draw a street through Unreal Engine's Third Person template and fill it with people. Two actors, no Blueprint and no navmesh."
---

# Fill your first street

Start in the Third Person template with [the plugin enabled](install.md). You place two actors, set one number and play.

{% include figure.html src="street.jpg" size="wide" alt="The Third Person mannequin looks down from the template's platform on people walking up and down a street behind it." caption="Where this page gets you: a street of people in the template's level." %}

## 1. Draw the street

1. Open **Window > Place Actors** and pick **Crowd** on the left. Drag a **Crowd Path** onto the floor behind the ramp.

    {% include figure.html src="place.png" alt="The Place Actors panel searched for Crowd, listing Crowd Path, Crowd and Crowd Spot." caption="A **Crowd Path** is a street, a **Crowd Spot** is somewhere to stop, and the **Crowd** is the people." %}

2. Select the path's last point in the viewport and move it to the other end of the street.
3. In **Details**, set **Width** to `600`.

    {% include figure.html src="path.png" alt="The Crowd Path's Details: Width 600, Keep Right ticked, Start Is Entrance and End Is Entrance off, Busy 1." caption="The width is the room people have, in centimetres." %}

Two blue lines show how wide it is. While the path is selected, red crosses mark where nobody can walk: walls and whatever
else stands in the way.

{% include figure.html src="view.png" size="wide" alt="The editor's viewport with two blue lines along the floor beside the wall, and red crosses at a bench." caption="The path in the editor. It reads the ground again when you save." %}

For a bend, hold <kbd>Alt</kbd> and drag a point to add another.

## 2. Add the people

1. Drag a **Crowd** anywhere into the level.
2. Set its **Count** to `140`.

    {% include figure.html src="crowd.png" alt="The Crowd's Details: Count 140, eight People, Walk Speed 105 to 160 and Pairs 0.16." caption="**People** already has the eight who come with the plugin." %}

3. Save the level and press **Play**.

People walk up and down the street, some of them in twos. Walk into them: they part around you.

{% include figure.html src="among.jpg" size="wide" alt="The mannequin in the middle of the street with people passing on both sides." caption="They step aside for the player and for each other." %}

If fewer come than you asked for, the street is full. It takes one person for each 1.25 m² at most.

## Next

- [Connect more streets](how-to.md#connect-more-streets).
- [Give people something to do](how-to.md#give-people-something-to-do).
- [Use your own characters](how-to.md#use-your-own-characters).
- [Talk to someone in the crowd](how-to.md#talk-to-someone-in-the-crowd).
