---
layout: guide
title: "Quickstart · Animal Companion, Pet & Taming System"
nav: Quickstart
order: 3
permalink: /docs/companion-taming/quickstart/
description: "Place a dog in Unreal Engine's Third Person template, tame it with bread and command it from a wheel. No Blueprint changes."
---

# Tame your first dog

Start in the Third Person template with [the plugin enabled](install.md). You place one actor,
set one property and play.

{% include figure.html src="follows.jpg" size="wide" alt="The Third Person mannequin running across the template's floor with a sheepdog beside it and Biscuit listed at the bottom left." caption="Where this page gets you: a dog at your side, with the template's own character." %}

## 1. Place the dog

1. Open **Window > Place Actors** and search for `Companion`. Drag **Companion** onto the floor a few
   steps in front of the **Player Start**.

    {% include figure.html src="place.png" alt="The Place Actors panel searched for Companion, listing Companion and Companion Task." caption="**Companion** is an animal. **Companion Task** is something for one to do." %}

2. In **Details**, set **Species** to `CT_Dog`. The dog appears in the viewport.

    {% include figure.html src="dog.png" alt="The Companion's Details with Species set to CT_Dog." caption="The species brings the mesh, the clips and the taming." %}

3. Save the level.

## 2. Tame it

Press **Play** and walk up to the dog. The prompt names what it likes and you carry.

{% include figure.html src="offer.jpg" size="wide" alt="The mannequin stands in front of the dog. The prompt reads E, Offer Bread." caption="A new player starts with some bread, meat and berries." %}

Press <kbd>E</kbd>, or **X** on a gamepad. The dog eats and asks for a name. Take one of the
names offered or type your own.

{% include figure.html src="name.jpg" size="wide" alt="The naming screen with a text box and suggested names." caption="The suggested names can be picked with a gamepad." %}

Walk around. The dog keeps beside you and steps aside when you walk at it.

## 3. Give it a command

1. Hold <kbd>Q</kbd>, or **LB**. The wheel opens.
2. Move the mouse or the right stick to **Stay** and let go.

{% include figure.html src="wheel.jpg" size="wide" alt="The command wheel open around the dog with Follow, Go There, Attack, Stay, Dismiss and Do That. Stay is picked." caption="A command it can't do now is greyed out, with the reason under it." %}

The dog sits down and waits. Hold <kbd>Q</kbd> again and pick **Follow** to call it back.
**Go There** sends it to the spot you were looking at.

{% include figure.html src="stay.jpg" size="wide" alt="The dog sits on the floor while the mannequin stands further off." caption="It holds its place until you call it." %}

## Next

- [Use your own animal](how-to.md#use-your-own-animal) in place of the dog.
- [Give it something to do](how-to.md#give-a-companion-something-to-do).
- [Save the party](how-to.md#save-the-party), so the dog is there next time.
