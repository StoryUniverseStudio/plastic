# Plastic: notes for AI agents

Moulded plastic for Blender and Cycles in white, grey, black and bright colours: glossy, textured and soft, with scuffs, dust and yellowing. There are no models here. `README.md` explains it to people. This file covers what you need to use or change it.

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

1. Edit `LOOKS` or the node group in `source/build.py`. It makes the `.blend` file, so don't edit that by hand.
2. Rebuild:
   ```
   blender -b --factory-startup --python-exit-code 1 -P source/build.py
   ```
3. Look at it close up and from a few metres away.

- Keep the material and attribute names the same, because other scenes use them by name.

## Rules for changes

- Keep everything CC0. Only add textures or models that are CC0 themselves, and link each one in the readme.
- Say in the readme that AI was used, and name the model.
- Don't put personal details, private project names or folder paths in any file. Blender writes your folder path into every `.blend` it saves, so search the uncompressed file for it before committing.
- Keep each file under 100 MB, which is GitHub's limit.
- Add a line to **Versions** in the readme, change `version` in `asset.json`, and tag the release to match.
- Keep the rest of `asset.json` true. After a rebuild, set each dependency to the version you built with. If you add or remove a texture, change `sources`.
