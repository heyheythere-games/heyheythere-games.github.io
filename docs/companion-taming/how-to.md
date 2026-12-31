---
layout: guide
title: "How-tos · Animal Companion, Pet & Taming System"
nav: How-tos
order: 4
permalink: /docs/companion-taming/how-to/
description: "Your own animals and people, taming by trust or a quest, companion tasks, your own commands, inventory, combat, input, looks, saves and co-op."
---

# How-tos

Each of these starts from [the quickstart](quickstart.md)'s level and stands on its own.

| Goal | Where to start |
|---|---|
| Another animal or a person | [Your own animal](#use-your-own-animal) · [A person](#recruit-a-person) |
| Another way to win one over | [Taming](#change-how-an-animal-is-tamed) · [A quest or a price](#ask-for-a-quest-or-a-price) |
| Work and fights | [Tasks](#give-a-companion-something-to-do) · [Enemies](#give-companions-something-to-fight) · [Your own command](#add-a-command-to-the-wheel) |
| Your game's systems | [Inventory and combat](#connect-your-inventory-and-combat) · [Input](#use-your-own-input) · [Saves](#save-the-party) |

## Use your own animal

1. In the Content Browser pick **Add > Miscellaneous > Data Asset** and choose **Companion Species**.
2. Fill in what it is.

    | Field | Value |
    |---|---|
    | Name | What the player reads |
    | Mesh | Your skeletal mesh |
    | Mesh Yaw | `-90` if it faces +Y, as Epic's mannequins do, or `0` if it faces +X |
    | Idle | A looping clip it stands in |
    | Gaits | From slow to fast: a looping, in-place clip and the ground **Speed** its feet match |
    | Paws | The bone each foot stands on |

    {% include figure.html src="species.png" alt="A Companion Species asset with Name, Names, Mesh, Mesh Yaw, Idle, two Gaits with their speeds and four Paws." caption="A species made from scratch. No Animation Blueprint is needed." %}

3. Add a food under **Likes** and a **Food** step under **Taming**.
4. Place a **Companion**, set its **Species** to your asset and play.

    {% include figure.html src="own.jpg" size="wide" alt="Your own species, tamed, beside the mannequin and the dog." caption="The new species, tamed with berries." %}

**Paws** keep the feet planted while the body turns and stops: each leg bends by the three bones
above the one you name. Leave it empty for an animal without legs.

Everything else is optional. **Eat**, **Happy**, **Sit**, **Lie**, **Hurt**, **Down** and **Fidgets** play when
their moment comes, and an animal without an **Attack** clip never fights. Match
**Radius** and **Half Height** to its body.

> [!TIP]
> To give an animal a new coat, make a child Blueprint of **Companion** and set the material on its mesh.
> The three supplied animals share one skeleton, so their clips also fit each other's meshes.

## Recruit a person

Any Character can be a companion. It keeps its own mesh and Animation Blueprint.

1. Make a **Companion Species** for them. Set **Name** to `Ada`, untick **Player Names It** and set **Pet Prompt**
   to `Greet {0}`. Leave the mesh and clips empty.
2. Under **Taming** add a **Food** step with the **Prompt** `Share your bread`, and `Bread` under **Likes**.
3. Open Ada's Character Blueprint, **Add** a **Companion Component** and set its **Species**.
4. Place her in the level and play.

{% include figure.html src="person.png" alt="BP_Ada's Companion Component in Details with Species CT_Ada and its Follow settings." caption="The component on an ordinary Character." %}

{% include figure.html src="three.jpg" size="wide" alt="The mannequin walks with the dog, the second animal and Ada, and all three are listed at the bottom left." caption="Three at once. **Party Size** in the project settings changes how many." %}

The component moves the Character itself and needs no AI Controller. If one of yours is running a behavior
tree, stop it when the companion joins. **Play Clip** plays in the Animation Blueprint's `DefaultSlot`.

## Change how an animal is tamed

A species' **Taming** steps are done in order. Each has a method:

| Method | The player | Settings |
|---|---|---|
| Food | Offers something it **Likes** | **Meals** |
| Trust | Comes close and stays there without rushing | **Seconds**, **Distance**, **Max Speed** |
| Condition | Meets your own condition | **Condition** |

The fox uses **Trust**, then two meals. The wolf uses the supplied condition **Health Below**: it has to be
weakened first, then it gives in and can be fed. **Prompt** changes the words shown.

{% include figure.html src="taming.png" alt="CT_Fox's Taming with a Trust step of 5 seconds within 400 cm and a Food step of 2 meals." caption="The fox's two steps." %}

To skip taming, call **Tame** on the companion's component with the player who gets it: from a dialogue, a
shop or the start of the game. Call it on the server.

## Ask for a quest or a price

1. Make a Blueprint class with **CTTameCondition** as its parent.
2. Override **Is Met**. Return true when the player may have the companion. Set **Why** to what they are
   told if not, such as `Bring back my cart first`.
3. Override **Accept** to take the price.
4. In the species, add a **Condition** step and pick your class.

The player sees **Ask to join** and presses <kbd>E</kbd>. Untick **Ask** in your class to have the step done by
itself as soon as **Is Met** says so. Both functions run on the server.

## Give a companion something to do

A **Companion Task** is a spot where a companion does something for its player.

1. Place a **Companion Task** where the companion should stand, its arrow the way it should face.
2. Set its **Name**, the **Clip** to play and how many **Seconds** it takes. The supplied animals have `Dig`,
   `Sniff`, `Happy` and `Growl`. The names come from **Clips** in the species.
3. For something to fetch, set **Brings** to a static mesh.

    {% include figure.html src="task.png" alt="The Companion Task's Details: Name Dig here, Clip Dig, Seconds 3, Brings SM_Key, Only For empty, Bond 5 and Once ticked." caption="The companion digs for three seconds, then carries the key to its player." %}

4. Select the task, open the Level Blueprint and add its **On Delivered** event. Open your door from it. Without
   **Brings**, use **On Finished**.

    {% include figure.html src="graph.png" alt="The task's On Delivered event connected to Destroy Actor with the Door as its target." caption="Here the door is removed when the key arrives." %}

5. Play, look at the task and hold <kbd>Q</kbd>. **Do That** is now available.

{% include figure.html src="brings.jpg" size="wide" alt="The dog comes back with the key in its mouth." caption="The key hangs from the species' **Mouth** bone." %}

Untick **Once** for a lever or a switch that can be used again. **Only For** limits it to some species. In a
Blueprint child, **Can Be Done** adds your own check and **Show Done** shows the result on every machine, also for a
player who joins later.

## Give companions something to fight

Give the enemy the tag `Enemy` under **Details > Actor > Tags**. Any actor that takes damage will do. A
Character of a hostile **Generic Team** counts too.

| Stance | What it does |
|---|---|
| Passive | Fights only when told to |
| Defend | Fights whoever attacks its player or the party |
| Aggressive | Also goes for enemies it sees |

The player changes the stance with <kbd>F</kbd> or **Y** while the wheel is up. **Attack** on the wheel sends it at one
enemy. Its bite goes through the engine's **Apply Damage** with the player as the instigator.

If your game deals damage without the engine's events, call **Report Attack** with the attacker and the victim so
that companions defend, and **Hurt** when one is hit.

## Add a command to the wheel

1. Make a Blueprint class with **CTCommand** as its parent. Set its **Name** and **Icon** in the Class Defaults.
2. Override **Give**. It runs on the server for each companion the command is for, with **Aim**: the point, enemy or
   task the player looked at. For a guard post, call **Go There** with **Aim > Point**, then **Set Stance** to
   Aggressive.
3. Override **Can Give** if it isn't always possible, and set **Why**.
4. Add the class to **Commands** in **Project Settings > Plugins > Companions**. The wheel makes room for it.

## Connect your inventory and combat

1. Make a Blueprint class with **Companion Rules** as its parent.
2. Override what your game does differently.

    | Function | Override it to |
    |---|---|
    | Count Food, Take Food | Use the food in your own inventory |
    | Deal Damage | Apply a Gameplay Effect or your own damage |
    | Can Attack, Is Enemy | Use your factions |
    | Get Player Key | Keep parties under your own account id |

3. Choose it as **Rules** in the project settings and empty **Starting Food**.

A game without an inventory needs none of this: call **Give Food** on the **Companion Player** when the player finds
some. **Food** names are your own, and **Likes** in the species refers to them.

## Use your own input

Change the keys in the project settings, or untick **Bind Default Input** and call the same functions from your own
actions. Get the component with **Get Companion Player** from your controller or character.

| Action | Call |
|---|---|
| Interact pressed | **Interact** |
| Wheel key pressed, then released | **Open Wheel**, then **Close Wheel** |
| Stick or mouse while it is open | **Point Wheel** with right as +X and up as +Y |
| Next companion, stance | **Cycle Who**, **Cycle Stance** |
| Kennel | **Open Kennel** |

**Give Command** skips the wheel, for a hotkey such as "everyone follow".

The naming and kennel screens show the cursor while they are open. Closing one gives back the input mode and cursor
your game had.

## Change the look

Make a **Companion Style** data asset for fonts, colours, frames and sizes, and choose it as **Style**. For your own
layout, make a Blueprint child of **CTHudWidget**, untick **Draw Party**, **Draw Prompt**, **Draw Marks** or **Draw Wheel**,
draw that part yourself and choose the class as **Hud Class**. The naming and kennel screens can be replaced the same way.

## Add a kennel to the world

Add a **Companion Kennel** component to a stable, a house or a sign. The prompt opens the kennel within its
**Range**. Untick **Kennel Anywhere** in the project settings to make that the only way in.

{% include figure.html src="kennel.jpg" size="wide" alt="The kennel screen over the Third Person level, with two companions out and one resting." caption="**Store**, **Fetch** and **Release** do the same from your own screens." %}

## Save the party

**Save Parties** writes every player's companions and food to a slot, and **Load Parties** gives them back. An animal
tamed out of a level doesn't stand there again, unless the save is older than its taming: then it waits where you
placed it. What a companion carries is saved with it and still delivered. One you placed and the player
released is back at its spot after a load. **Has Parties** tells you whether to show Continue, and **Clear Parties**
starts a new game.

To keep it in your own SaveGame instead:

1. Add a variable of type **CTParty** to your SaveGame class.
2. When saving, call **Save Party** on each player's **Companion Player** and store the result.
3. When loading, pass it to **Load Party**.

With our Save & Load System the variable is saved like any other. Call **Load Party** from **On Loaded**.

Variables on a companion's Blueprint or its components are kept too if you tick **SaveGame** in their advanced
settings. **On Restored** says they are back.

## Play it in co-op

Nothing needs setting up. The server moves the companions and each player commands their own. When a player leaves, their
companions hand over what they carry and the party is put away. When they rejoin the same session, or after **Load Parties**, they have it back.

Players are recognised by their online id. Without an online service each machine keeps a key of its own, which
is enough for friends on a local network. Override **Get Player Key** in your rules if you have accounts.

Call functions marked **Authority Only** on the server. What the default keys do already goes through it.
