# Attribution

Everything in this repository except `tools/` is licensed under [CC BY-SA 4.0](LICENSE). That covers the bone library (`atlas_bones.bytes`) and every bake under [`bakes/`](bakes/). It is adapted from the works below.

- **"Z-Anatomy" – CC BY-SA 4.0**
  - Source: https://github.com/Z-Anatomy/Models-of-human-anatomy, at commit `6ffffec1d9b17ed3db355903bbd762582cb2328e` (2026-10-27).
  - Licence and credits: Z-Anatomy's [Z-LICENSE](https://docs.google.com/document/d/1peWW_7IiVgTTAwcI_auv38YSJ6qGWRuTMxzzhkRpXIk/edit) (read 2026-12-14).
  - Authors (human model): Kousaku Okubo, Gauthier Kervyn. Blender add-on: Marcin Zielinski, Gauthier Kervyn, Morgan Le Chénéchal, David Rodriguez.
- **"BodyParts3D, © The Database Center for Life Science licensed under CC Attribution 4.0 International"**
  - Source: https://dbarchive.biosciencedbc.jp/en/bodyparts3d/download.html ([licence page](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/lic.html), updated 2025-02-27).
  - Author: Kousaku Okubo. Earlier releases of BodyParts3D were CC BY-SA 2.1 Japan, and Z-Anatomy's model derives from it.

**Which Z-Anatomy release this is.** Z-LICENSE puts Z-Anatomy material shared before 2027 under CC BY-SA 4.0, and material shared from 2027 under **CC BY-NC-SA 4.0 (non-commercial)**. This library comes from the 2026-10-27 commit above, so it stays CC BY-SA 4.0: a CC licence can't be withdrawn from material already shared under it. **Never rebuild it from a Z-Anatomy commit made in 2027 or later** without checking that commit's licence first, or the library would become non-commercial.

**What we did not take:** anything from the Z-Anatomy parts under other licences, including the inner ear (CC BY-NC-SA 4.0) and the kidney (CC BY-NC 4.0). Only bones, cartilage and the landmark meshes below were exported.

## The changes

- **The library:** bone and cartilage meshes, plus the teeth, eyeballs and humeri as fitting landmarks, picked by name from Z-Anatomy's Blender template. Modifiers applied, triangulated, and converted to a right/up/forward frame in metres.
- **The bakes** (`bakes/`): the library's bones warped onto a character's fitted skeleton, joints and teeth by T.R.A.U.M.A's anatomy bake (its ADR-146), turned into distance fields, and written into that character's anatomy volume (a `.trauma` file) with the tissue around them.

## What you must do when you share it

Anything you distribute that contains or derives from this data, the library or a bake, must:
- carry the two credits above;
- say that it was changed, and how (the list above is enough);
- link to the licence, and stay under CC BY-SA 4.0;
- carry no extra terms and no technical measures (DRM, encryption) that stop anyone from using it as CC BY-SA 4.0 allows.

[CREDITS.txt](CREDITS.txt) is a credits block you can paste into a product.

**A game that ships a bake** carries these credits, and the bake inside it stays CC BY-SA 4.0. The rest of the game (code, other art) is not relicensed by that under CC BY-SA 4.0's own terms: the game is a collection that includes the bake, not an adaptation of it. Z-LICENSE's FAQ reads share-alike more widely (an app made to read the model should share its code too). That FAQ is not part of the licence, but it tells you what the authors expect; weigh it before you ship.
