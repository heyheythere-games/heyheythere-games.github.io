---
layout: guide
title: "How-tos · NPC Crowd & Pedestrian System"
nav: How-tos
order: 4
permalink: /docs/crowd-pedestrians/how-to/
description: "Connect streets, add benches and stalls, bake your own characters, talk to people, empty the streets at night, scare a crowd, and play it in co-op."
---

# How-tos

Each of these starts from [the quickstart](quickstart.md)'s level and stands on its own.

| Goal | Where to start |
|---|---|
| A town | [More streets](#connect-more-streets) · [Something to do](#give-people-something-to-do) · [Streets made while the game runs](#fill-a-street-made-while-the-game-runs) |
| Your own look | [Your characters](#use-your-own-characters) |
| People as actors | [Talk to one](#talk-to-someone-in-the-crowd) · [Everyone near](#make-everyone-near-the-player-an-actor) · [NPC Life](#use-an-npc-life-character) |
| What happens to them | [Night](#empty-the-streets-at-night) · [Carts and cars](#make-them-step-aside-for-something) · [Panic](#send-them-running) |
| The whole game | [Cost](#make-it-cheaper) · [Co-op](#play-it-in-co-op) |

## Connect more streets

Drag another **Crowd Path** so that it crosses or touches the first. Paths that meet are joined by themselves, and people
turn at the crossing.

- **Busy** makes one street fuller than another. A path with `2` gets twice the people for its size.
- **Keep Right** splits the two directions. Untick it on a square, where people walk anywhere across it.
- **Start Is Entrance** and **End Is Entrance** let people arrive and leave there. Put that end round a corner, in a
  doorway or past a gate, where nobody sees them appear.
- For a loop, tick **Closed Loop** on the path's **Spline** component.

A path goes over whatever ground has collision: curbs, steps, ramps, bridges and hills. **Highest Step**, under
**Advanced**, is how high a step they still take.

> [!NOTE]
> Use one path for a wide street, down its middle, and not two side by side. Two paths over the same ground
> each count it as room for people.

## Give people something to do

Drag a **Crowd Spot** onto or beside a path. Some of those who pass stop there for a while.

{% include figure.html src="spot.png" alt="The Crowd Spot's Details: Does Sit, Places 2, Apart 90, Seat Higher 0, Taken 1, Stay 20 to 60." caption="A bench with two places." %}

| Does | What people do | Where to put it |
|---|---|---|
| Talk | Stand in a ring and talk | On the open street |
| Stand | Wait in a row | At a stop or a gate |
| Look | Look at something in a row | Before a stall or a window, its arrow toward it |
| Sit | Sit in a row | On the seat, its arrow the way they face |

**Taken** is how much of the time a place is in use, and **Stay** how many seconds someone keeps it. The arrows in the
viewport show where each stands. People sit at 45 cm: for a higher or a lower seat set **Seat Higher**.

<div class="gallery">
{% include figure.html src="talk.jpg" alt="Three people stand in a ring and talk while others walk by." caption="Talk." %}
{% include figure.html src="sit.jpg" alt="Two people sit on a bench beside the street." caption="Sit." %}
</div>

## Use your own characters

1. In the Content Browser right-click your **Skeletal Mesh** and pick **Bake a Person**.
2. Check what it found. A **Walk** is all it needs. Without a run, a talk or a seat, people walk fast or stand instead.

    {% include figure.html src="bake.png" alt="The Bake a Person window with Manny under Meshes, a folder, MF_Unarmed_Walk_Fwd as Walk, MM_Idle under Stand and MF_Unarmed_Jog_Fwd as Run." caption="The clips are found by name on the mesh's skeleton." %}

3. If hair, clothes or a head are meshes of their own on the same skeleton, add them under **Parts**.
4. To dress people in different colors, name the material slots under **Tinted Slots** and add colors to **Tints**.
5. Click **Bake**. The new person is in the folder it showed.
6. Add it to the Crowd's **People**. **Share** says how many of them there are beside the others.

{% include figure.html src="own.jpg" size="wide" alt="A crowd of the template's mannequins in several colors walks round the platform." caption="The template's Manny and Quinn, each baked once." %}

The bake makes its own copies of your materials and leaves your assets as they are. It needs a walk that loops, in place
or with root motion, and reads its speed off the feet. Cloth, hair strands and morph targets stay as they are in
the mesh's pose. To change a person, bake it again into the same folder.

## Talk to someone in the crowd

Anyone in the crowd can become an actor of your class: the same body and clothes, in the same step, where they are.

{% include figure.html src="graph.png" size="wide" alt="In the character's Blueprint: E Pressed, Get Actor Of Class Crowd, then Become Actor with Id from Find Person On Line. The line starts at the camera's location and ends 900 further along its forward vector." caption="E on the player's character: whoever the camera looks at becomes a BP_Townsperson." %}

1. Make a class for them, such as a **Character** with your own dialogue on it.
2. On your interact key, call **Find Person On Line** from the camera to where the player reaches. It gives their id, or
   `-1` for nobody.
3. Call **Become Actor** with that id and your class. It returns the actor.
4. When the talk is over, call **Return To Crowd** with the actor. They walk on.

The same in C++:

```cpp
const int32 Who = Crowd->FindPersonOnLine(Eye, Eye + Ahead * 900.f);
AActor* Person = Crowd->BecomeActor(Who, TownspersonClass);  // null for nobody
// ... and when the talk is over
Crowd->ReturnToCrowd(Person);
```

{% include figure.html src="hello.jpg" size="wide" alt="A man in green has stopped before the player with Hello! over his head, while the others walk on." caption="He is an actor now: **Hello!** is a text in his Blueprint." %}

The actor wears the person's mesh on its **Skeletal Mesh** component. Without an **Anim Class** it plays the crowd's own
clips. With one, your Animation Blueprint takes over from the crowd's step within a third of a second, if it has
the `DefaultSlot`. Untick **Dress Actors** to keep your own mesh.

> [!TIP]
> Store the id if you want to meet the same person again. **Get Person** says where they are, and **Find Actor Of** whether
> an actor stands in for them.

## Make everyone near the player an actor

Set the Crowd's **Near Class** to your class. People within **Near Distance** become it and go back when the player moves on,
at most **Near Most** of them at once. Your game can now hit them, target them and use their components.

They go on walking with the crowd. When something happens to one, such as a hit, call **Take Over** with the actor: from then on its movement
and AI Controller are yours. Call **Return To Crowd** to let it go.

## Use an NPC Life character

With our [NPC Life & Daily Routine System](https://heyheythere.com/docs/npc-daily-life/) in the project, **Become Actor** also takes a Blueprint of
its **NPC Life Character**. The person then has a role, a face to talk to and somewhere to be. Neither plugin needs the
other.

## Empty the streets at night

1. Tick **By Hour** on the Crowd. **Count** is now the busiest it gets.
2. **Hours** is a curve: the part of **Count** that is out, from 0 to 24 o'clock. The one it comes with is busy from nine to five
   and nearly empty from midnight.
3. Call **Set Hour** from your clock, such as once each game minute.

People leave by the entrances and wherever no player looks. For a festival or an evacuation call **Set Count**.

{% include figure.html src="night.jpg" size="wide" alt="The same street with only a few people left." caption="Three in the morning." %}

## Make them step aside for something

People already make way for players and other pawns. For anything else that moves, such as a cart or a dog, add a
**Crowd Obstacle** component to its Blueprint and set its **Radius**. What stands still from the start needs none: the path
leaves it out.

{% include figure.html src="cart.jpg" size="wide" alt="People part around a cart driving down the street." caption="A cart with a radius of 120 cm." %}

It doesn't matter how you move it. At 500 cm a second people still get out of its way in time. Nobody is hit by it, and it doesn't stop
for them.

## Send them running

Call **Scare** with a place, a radius and how long it lasts. Everyone within the radius runs from it, then calms down and
walks on.

{% include figure.html src="scare.jpg" size="wide" alt="People run in all directions along the street." caption="**Scare** with a radius of 1500 and six seconds." %}

## Fill a street made while the game runs

1. Untick **Begins Itself** on the Crowd.
2. When the street and its **Crowd Paths** are spawned, call **Read Ground** on each path.
3. Call **Begin** on the Crowd.

Do this on every machine in co-op. Call **Begin** again after the paths change.

## Make it cheaper

Type `stat CrowdPedestrians` in the console for the crowd's own work, and `stat unit` for the whole frame. Deciding who
goes where takes little: nearly all the cost is drawing.

- Untick **Shadows**, or set **Draw Distance** where houses hide the far end anyway.
- Bake your own characters with fewer **Most Triangles**.
- Lower the shadow quality in your scalability settings. It counts more than the number of people.

[What it costs](concepts.md#what-it-costs) has figures.

## Play it in co-op

Nothing needs setting up. Everyone sees the same people. The host sends each guest **Bytes Per Second**, 8,000 at first,
however many people there are.

Call **Set Count**, **Set Hour**, **Scare**, **Become Actor**, **Take Over** and **Return To Crowd** on the server.
An interact key on a guest's machine finds the person there, then sends the id to the server with an event of your own.
Actors people become are replicated like any other.

One Crowd shares up to 512 paths and 1,024 spots, at most 2.6 km from it along either axis. Give a bigger town a second
**Crowd** with its own **Paths**.
