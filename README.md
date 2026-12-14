# Trauma Atlas Bones

These are the bone meshes that the [T.R.A.U.M.A](https://github.com/ungamed) wound package bakes into a character's anatomy (its ADR-146, *bones from an anatomy atlas*). They are exported from the [Z-Anatomy](https://github.com/Z-Anatomy/Models-of-human-anatomy) atlas, which derives from [BodyParts3D](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/download.html).

## Licence, in short

| What | Licence |
|---|---|
| `atlas_bones.bytes` and everything in [`bakes/`](bakes/) | **CC BY-SA 4.0** ([LICENSE](LICENSE)) |
| The export script in `tools/` | MIT ([tools/LICENSE](tools/LICENSE)) |

**If you use the data or a bake, you must:**
- **Credit both sources:** "Z-Anatomy" (CC BY-SA 4.0) and "BodyParts3D, © The Database Center for Life Science licensed under CC Attribution 4.0 International". [CREDITS.txt](CREDITS.txt) is a ready-made block; [ATTRIBUTION.md](ATTRIBUTION.md) has the full credits and the list of changes.
- **Share alike:** anything you make from it, such as an anatomy volume baked with these bones, is CC BY-SA 4.0 too. Code that loads the data, and a game that ships a bake, keep their own licences.
- **Keep it open:** no encryption, DRM or extra terms that stop others using the data or the bakes as the licence allows.
- **Bake only characters whose licence allows a CC BY-SA bake** (CC0, CC BY, CC BY-SA). Not paid or proprietary models. See [`bakes/README.md`](bakes/README.md).

> [!WARNING]
> **Z-Anatomy turns non-commercial in 2027.** Its licence document ([Z-LICENSE](https://docs.google.com/document/d/1peWW_7IiVgTTAwcI_auv38YSJ6qGWRuTMxzzhkRpXIk/edit)) puts material it shared before 2027 under CC BY-SA 4.0 and material shared from 2027 under **CC BY-NC-SA 4.0**. This library comes from Z-Anatomy commit `6ffffec` (2026-10-27), so it stays CC BY-SA 4.0 and commercial use is allowed. **Never re-export from a newer Z-Anatomy commit** without checking its licence: it would make the library, and every bake, non-commercial.

Not legal advice: this is the standard reading of CC BY-SA 4.0, checked against the upstream licence pages on 2026-12-14.

## What's here

`atlas_bones.bytes` holds 137 meshes from the atlas's adult male (about 10 MB):

| Group | Meshes | Used for |
|---|---|---|
| Skull | Frontal, parietal, occipital, temporal, sphenoid, ethmoid, vomer, zygomatic, maxilla, nasal, palatine, lacrimal and inferior nasal concha bones, and the mandible | Baked |
| Spine | C1 (atlas), C2 (axis), C3–C7, T1–T12, L1–L5, sacrum, coccyx | Baked |
| Thorax | Ribs 1–12, costal cartilages 1–10, manubrium, body of the sternum, xiphoid process | Baked |
| Shoulder | Scapulae, clavicles | Scapulae baked |
| Pelvis and thigh | Hip bones, femurs | Baked |
| Landmarks | Humeri, all 28 teeth, eyeballs (anterior and posterior segments) | Fitting only |

- **Teeth are landmarks only.** A character brings its own teeth meshes. The atlas teeth tell the fit where the dental arches sit, so the jaw bones land around the character's teeth.
- **Bones and cartilage only.** No soft tissue is included, and nothing from the atlas parts under non-commercial licences (its inner ear and kidney models).

## The file format

The file is little-endian and in metres, in the body frame: x is the body's right, y up, z forward.

```
"ZAB1"                      4 bytes
meshCount                   int32
per mesh:
  nameLength, name          int32, UTF-8 (the Z-Anatomy object name, e.g. "Fifth rib.l"; .l = the body's left)
  vertexCount, vertices     int32, float32 x, y, z each
  triangleCount, triangles  int32, int32 a, b, c each (wound outward)
```

All the meshes are closed, with outward normals.

## Rebuilding it

1. Download `Z-Anatomy.zip` from the Z-Anatomy repository **at commit `6ffffec1d9b17ed3db355903bbd762582cb2328e`**, and extract `Z-Anatomy/Startup.blend`.
2. Run Blender headless, with the file's own scripts disabled:

   ```
   blender -b --disable-autoexec Startup.blend --python tools/export_bones.py -- atlas_bones.bytes
   ```

**Stay on that commit.** Z-Anatomy material shared from 2027 is non-commercial (CC BY-NC-SA 4.0); see [ATTRIBUTION.md](ATTRIBUTION.md). A rebuild from a newer commit needs its licence checked first.

**This build:**
- Z-Anatomy at commit `6ffffec1d9b17ed3db355903bbd762582cb2328e` (2026-10-27).
- `Z-Anatomy.zip` sha256 begins `e029688545627bd0`.
- Exported with Blender 5.1.1 on 2026-10-28.
- `atlas_bones.bytes` sha256 `4bd5243e150df89f752b5e86c6760b59dd10c515b3b8f8f674e3d8e27d870f6e`.

## Using it with T.R.A.U.M.A

1. Point the anatomy template's `SkeletonSpec.AtlasLibraryPath` at `atlas_bones.bytes`.
2. Rebake the characters.

The bake warps each bone onto the character's own fitted skeleton and bakes it into the anatomy volume.

**Share-alike reaches the bakes:** a bake made with these bones derives from them, so it falls under CC BY-SA 4.0 too. Bake only characters whose licence allows that (CC0 or CC BY / BY-SA 4.0), and publish each shipped bake in [`bakes/`](bakes/) by the rules there.
