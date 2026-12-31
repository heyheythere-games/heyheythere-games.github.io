---
layout: guide
title: "Reference · Animal Companion, Pet & Taming System"
nav: Reference
order: 6
permalink: /docs/companion-taming/reference/
description: "Every setting, asset field, Blueprint function and event of the companion and taming plugin."
---

# Reference

Units are Unreal's: centimetres, seconds and degrees. Functions marked **S** are for the server.

## Project settings

**Project Settings > Plugins > Companions**

| Setting | Default | What it does |
|---|---|---|
| Rules | The plugin's | Your [Companion Rules](how-to.md#connect-your-inventory-and-combat) |
| Player Component | The plugin's | Added to every player controller |
| Commands | Six | The wheel, clockwise from the top |
| Party Size | 3 | How many follow a player at once |
| Kennel Anywhere | On | Off: only near a **Companion Kennel** |
| Players Hurt Companions | Off | Whether players' own damage reaches tamed companions |
| Starting Food | Bread 5, Meat 5, Berries 5 | What a new player carries |
| Enemy Tag | `Enemy` | Marks an enemy for aggressive companions and the wheel |
| Command Range | 3000 | How far from its player a companion fights or works |
| Style | None | Your **Companion Style**. None: the built-in look |
| Hud, Name, Kennel Class | The plugin's | Your own widgets |
| Show Hud | On | The party, prompt, marks and wheel |
| Bind Default Input | On | The keys below |
| Input Priority | 2 | Against your own mapping contexts |

| Keys | Keyboard and mouse | Gamepad | Mapped while |
|---|---|---|---|
| Interact | E | X | There is something to do |
| Wheel | Q | LB | The player has a companion |
| Next, Previous | Mouse wheel | D-pad right, left | The wheel is up |
| Stance | F | Y | The wheel is up |
| Kennel | K | X | The wheel is up |
| Cancel | Right mouse button | B | The wheel is up |

## Companion Species

| Field | What it is |
|---|---|
| Name, Names, Icon | As the player reads it, the names offered, and its picture in the party |
| Player Names It | Off for a person who has a name |
| Mesh, Mesh Yaw | The skeletal mesh, and the turn that makes it face +X |
| Idle, Gaits | The clip it stands in, and one per pace with its ground **Speed** |
| Paws | The bone each foot stands on |
| Radius, Half Height | Its capsule. Keep the radius within your navmesh agent's |
| Stance | Front to back paws, for tilting it on a slope |
| Clips | Played by name by tasks and by you |
| Eat, Petted, Happy, Sit, Lie, Hurt, Down, Growl, Fidgets | Played at their moment. Any may be empty |
| Rest Loop | The seconds at the end of Sit, Lie and Down that go round, for breathing |
| Carry, Carry From, Mouth, Mouth Offset | How it holds its head with something in its mouth, from which bone, and where the thing hangs |
| Taming, Likes | The [steps](how-to.md#change-how-an-animal-is-tamed), and what it eats with the share of health a meal gives back |
| Wild Stance, Wander | How it treats players before it is tamed, and how far it strays |
| Max Health, Regeneration, Recover After | Health, healing per second once left alone for 8 s, and how long it lies down |
| Attack, Attack Lands, Damage, Reach, Attack Every | The clip, when in it the bite lands, how hard, how far and how often |
| Bond When Tamed, Bond Per Meal, Bond Per Petting | What raises its bond |
| Pet Prompt | `Pet {0}`. Empty: it isn't petted |
| Command Bond | The bond a command asks for |

### The three supplied

`CT_Dog`, `CT_Fox` and `CT_Wolf` are in the plugin's **Animals** folder.

| | Dog | Fox | Wolf |
|---|---|---|---|
| Taming | 1 meal | 5 s of trust, then 2 meals | Below 40% health, then 2 meals |
| Likes | Bread, Meat | Meat, Fish, Berries | Meat, Fish |
| Health, damage | 100, 10 | 70, 8 | 140, 16 |

Each has Idle, Walk, Trot, Run, Sit, Lie, Eat, Happy, Petted, Sniff, Dig, Growl, Carry, Attack, Hit and Down, a
physics asset and three levels of detail.

## Companion Component

| Property | Default | What it does |
|---|---|---|
| Species | | What it is. The **Companion** actor has its own |
| Run Speed | 650 | Its fastest when catching up |
| Side Distance, Back Distance | 150, 0 | Where it walks beside its leader |
| Max Drop | 600 | The furthest drop it jumps down |
| Reappear After | 2.5 | How long it may be stuck |
| Players Walk Through | On | It never blocks a player |
| Rests | Off | Sits where it was placed until a player comes near |

| Function | What it is for |
|---|---|
| Follow, Follow Again, Stop Following **S** | Any actor can be the leader |
| Stay, Go There, Attack Target, Do Task **S** | The wheel's commands |
| Set Stance **S**, Get Stance | Passive, Defend, Aggressive |
| Play Clip **S** | A clip seen by everyone |
| Tame **S** | Joins a player at once |
| Hurt, Heal, Add Bond **S** | For your own hits, potions and rewards |
| Report Attack **S** | Tells defenders about damage the engine didn't deal |
| Get Species, Get Companion Name, Get Id, Get Owning Player | Who it is and whose |
| Get Order, Get Leader, Get Foe, Is Beside Leader | What it is doing |
| Get Health, Get Max Health, Is Down, Get Bond | How it is |
| Is Wild, Is Being Tamed, Get Taming Progress, Is Carrying | How far its taming is, and whether it holds something |

| Event | When |
|---|---|
| On Tamed | It joined a player. Server |
| On Taming Changed | Progress, name or owner changed |
| On Order Changed, On Health Changed, On Down Changed, On Bond Changed | On every machine |
| On Arrived | Go There ended, **There** says whether it got there. Server |
| On Strike | An attack landed. Server |
| On Reappeared | It was moved near its leader. Server |
| On Restored | It is back from the kennel or a save. Server |

## Companion Player

**Get Companion Player** finds it from a controller, pawn or player state.

| Function | What it is for |
|---|---|
| Get Companions | The records of all, those in the kennel too |
| Get Active, Find Companion | The components of those out |
| Store, Fetch, Release, Name Companion | By id |
| Give Food **S**, Get Food | For games without an inventory |
| Save Party, Load Party **S** | The party as a struct |
| Interact, Get Prompt, Get Focus | What <kbd>E</kbd> does and says |
| Open Wheel, Close Wheel, Point Wheel, Cycle Who, Cycle Stance | The [default keys](#project-settings) from your own input |
| Get Commands, Get Pick, Get Who, Can Give, Get Aim | For a wheel of your own |
| Give Command, Set Stance, Find Aim | Without the wheel |
| Open Kennel, Open Naming, Close Screen, Is Screen Open | The kennel and naming screens |
| Say **S** | A line on the player's screen |

Its events are **On Party Changed** and, on the server, **On Tamed**.

## Companion Task

| Property | Default | What it does |
|---|---|---|
| Name | Dig here | What the wheel says |
| Clip, Seconds | `Dig`, 3 | What it plays, and for how long |
| Brings | None | A mesh it carries to its player |
| Only For | Empty | The species that can do it |
| Bond | 5 | What it raises the bond by |
| Once | On | Off: it can be done again |

Events: **On Started**, **On Finished** and **On Delivered**, all on the server. Override **Can Be Done** and **Show Done**. **Set
Done S** restores it from your save.

## Saves

| Function | What it is for |
|---|---|
| Save Parties **S** | Every player's party to a slot, `Companions` by default. The slot before it is kept as a backup |
| Load Parties **S** | Everyone here at once, the others as they join |
| Has Parties, Clear Parties **S** | For Continue and New Game |
