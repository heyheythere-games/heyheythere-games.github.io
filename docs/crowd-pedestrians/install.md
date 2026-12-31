---
layout: guide
title: "Install · NPC Crowd & Pedestrian System"
nav: Install
order: 2
permalink: /docs/crowd-pedestrians/install/
description: "Install the crowd and pedestrian plugin from Fab into Unreal Engine 5.6 to 5.9 and enable it in a Blueprint or C++ project."
---

# Install

The plugin works in Blueprint and C++ projects, a Blank one included. It changes no project settings and needs no
navmesh.

## Install and enable it

1. In the Epic Games Launcher, open **Fab Library**, find **NPC Crowd & Pedestrian System**, click **Install to
   Engine** and pick your engine version.
2. Open your project and pick **Edit > Plugins**. Search for `Crowd & Pedestrian` and tick the plugin.

    {% include figure.html src="plugins.png" alt="The Plugins window searched for Crowd & Pedestrian, showing NPC Crowd & Pedestrian System 1.0.0 by heyheythere, enabled." caption="Tick the box beside the name." %}

3. Click **Restart Now**.
4. To see the people and the demo, turn on **Show Engine Content** and **Show Plugin Content** in the Content Browser's
   **Settings**. They are under **Plugins > NPC Crowd & Pedestrian System**.

## Use it from C++

Add the module to your game module's `Build.cs`:

```cpp
PublicDependencyModuleNames.Add("CrowdPedestrians");
```

Then include what you use, such as `CPCrowd.h` or `CPPath.h`.

> [!TIP]
> A team or a build machine needs the plugin too. Copy its folder from
> `Engine/Plugins/Marketplace` into your project's `Plugins` folder and commit it. The machine that
> packages the game then needs Visual Studio with its C++ tools. In a Blueprint-only project also add
> `"EnabledByDefault": false,` to the copied `CrowdPedestrians.uplugin`, or the packaged game
> can't find the plugin.

## Update it

Close the editor, install the new version to the engine and open your project. Your paths, spots and baked people carry
over. The [changelog](changelog.md) says if a version needs anything of you.

## Remove it

1. Delete the Crowds, Crowd Paths, Crowd Spots and Crowd Obstacle components from your levels and Blueprints, and the
   people you baked.
2. Untick the plugin in **Edit > Plugins** and restart the editor.
