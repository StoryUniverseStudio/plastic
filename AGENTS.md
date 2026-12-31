# Plastic: notes for AI agents

Moulded plastic for Blender and Cycles in white, grey, black and bright colours: glossy, textured and soft, with scuffs, dust and yellowing. There are no models here. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Plastic.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['White plastic', 'White textured plastic', 'White soft plastic', 'Grey plastic', 'Grey soft plastic', 'Black plastic', 'Black textured plastic', 'Black soft plastic', 'Silver plastic', 'Red plastic', 'Blue plastic', 'Green plastic', 'Yellow plastic', 'Bright yellow plastic', 'Bright pink plastic', 'Bright green plastic', 'Pink rubber']
material = dst.materials[0]
```

## What to rely on

- **Materials:** **White plastic**, **White textured plastic**, **White soft plastic**, **Grey plastic**, **Grey soft plastic**, **Black plastic**, **Black textured plastic**, **Black soft plastic**, **Silver plastic**, **Red plastic**, **Blue plastic**, **Green plastic**, **Yellow plastic**, **Bright yellow plastic**, **Bright pink plastic**, **Bright green plastic**, **Pink rubber**.
- **UVs:** `UVMap`, where 1 unit is 1 metre.
- **Optional point attributes, 0 to 1:** `wear`, `cavity`, `grime`.
- **There's no damp setting,** so `damp` does nothing here.

## Change it

The script is `plastic/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Look at it close up and from a few metres away.
