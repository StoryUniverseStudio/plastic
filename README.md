# Plastic

Moulded plastic for Blender and Cycles in white, grey, black and bright colours: glossy, textured and soft, with scuffs, dust and yellowing.

This repository has materials only, with no models.

![Rods and plates in eight plastics: white, grey and black](images/preview.jpg)

## Files

| File | Textures |
|---|---|
| `Plastic.blend` | None. It works at any distance |

## How to use it

1. Link or append the material you want:

| Material | For |
|---|---|
| **White plastic**, **Grey plastic**, **Black plastic** | Smooth and glossy |
| **White textured plastic**, **Black textured plastic** | A fine moulded grain, as on appliance linings and casings |
| **White**, **Grey** and **Black soft plastic** | Duller and rubbery, for seals, cords and feet |
| **Silver**, **Red**, **Blue**, **Green** and **Yellow plastic** | Smooth and glossy, for pens, toys and electronics |
| **Bright yellow**, **Bright pink** and **Bright green plastic** | As on highlighter pens |
| **Pink rubber** | Erasers |

2. Your model needs a UV map called `UVMap`, where 1 unit is 1 metre.

Yellowing is strongest on white, and hardly shows on black.

### Optional: wear and dirt

If your model has these point attributes, from 0 to 1, the material responds to them.

| Attribute | Shows |
|---|---|
| `wear` | Pale, scuffed edges |
| `cavity`, `grime` | Dirt in hollows, or spread out |

**To change it,** append the material and change the settings on its **Plastic** node: colour, shine, moulded texture, softness, yellowing, scuffs and dust.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested.

## Where the look comes from

It was made by eye, from general knowledge of moulded household plastics. It isn't matched to any brand.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The pictures use [Metal bar](https://github.com/StoryUniverseStudio/metal-bar) and [Metal sheet](https://github.com/StoryUniverseStudio/metal-sheet).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.1:** the script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The materials are the same
- **1.1.0:** added nine colours. The others are the same
- **1.0.0:** first version
