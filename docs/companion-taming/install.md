---
layout: guide
title: "Install · Animal Companion, Pet & Taming System"
nav: Install
order: 2
permalink: /docs/companion-taming/install/
description: "Install the companion and taming plugin from Fab into Unreal Engine 5.6 to 5.9 and enable it in a Blueprint or C++ project."
---

# Install

The plugin works in Blueprint and C++ projects, a Blank one included. It adds itself to your
players, so there is nothing to reparent.

## Install and enable it

1. In the Epic Games Launcher, open **Fab Library**, find **Animal Companion, Pet & Taming
   System**, click **Install to Engine** and pick your engine version.
2. Open your project and pick **Edit > Plugins**. Search for `Companion` and tick the plugin.

    {% include figure.html src="plugins.png" alt="The Plugins window searched for Companion, showing Animal Companion, Pet & Taming System 1.0.0 by heyheythere, enabled." caption="Tick the box beside the name." %}

3. Click **Restart Now**.
4. In the Content Browser's **Settings** turn on **Show Engine Content** and **Show Plugin
   Content**. The animals and the demo are now under **Plugins > Animal Companion, Pet & Taming
   System**.

From then on every player controller gets a **Companion Player** component as it begins play:
the party, the prompt and the wheel. Its settings are under **Project Settings > Plugins >
Companions**.

{% include figure.html src="settings.png" alt="Project Settings, Plugins, Companions: Rules, Player Component, Commands, Party Size 3, Kennel Anywhere, Players Hurt Companions, Starting Food with Bread, Meat and Berries, Enemy Tag and Command Range." caption="The party's size, the food a new player starts with and the classes you can replace with your own." %}

## Use it from C++

Add the module to your game module's `Build.cs`:

```cpp
PublicDependencyModuleNames.Add("CompanionTaming");
```

Then include what you use, such as `CTCompanionComponent.h` or `CTPlayerComponent.h`.

> [!TIP]
> A team or a build machine needs the plugin too. Copy its folder from
> `Engine/Plugins/Marketplace` into your project's `Plugins` folder and commit it. The machine that
> packages the game then needs Visual Studio with its C++ tools. In a Blueprint-only project also add
> `"EnabledByDefault": false,` to the copied `CompanionTaming.uplugin`, or the packaged game
> can't find the plugin.

## Update it

Close the editor, install the new version to the engine and open your project. Your species,
levels and saves carry over. The [changelog](changelog.md) says if a version needs anything of you.

## Remove it

1. Delete the Companions, Companion Tasks and Companion Components from your levels and Blueprints,
   and your own species, commands and rules.
2. Untick the plugin in **Edit > Plugins** and restart the editor.
