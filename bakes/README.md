# Bakes

Anatomy volumes (`.trauma` files) that T.R.A.U.M.A baked with this repository's bone library. They derive from it, so they are **CC BY-SA 4.0** with the credits in [ATTRIBUTION.md](../ATTRIBUTION.md). They are published here so anyone who gets a product that ships them can also get them openly, unencrypted, under the licence.

## Layout

```
bakes/
  <project>/                 e.g. deadchannel
    MANIFEST.tsv             one row per bake (columns below)
    <character>.trauma       the bake, exactly as the project ships it
```

One folder per project that ships bakes. A file's name is the character's asset name in that project.

`MANIFEST.tsv` columns, tab-separated, with a header row:

| Column | What it holds |
|---|---|
| `file` | The `.trauma` file name. |
| `sha256` | Its full SHA-256, lowercase hex. |
| `character` | What the bake was made from, e.g. `characterwright soldier seed 42`. |
| `character_licence` | The character's licence, e.g. `CC0-1.0` (see the rules below). |
| `character_source` | Where the character comes from: a repository and commit, or a URL. |
| `trauma_version` | The T.R.A.U.M.A tag that baked it, e.g. `v0.17.0`. |
| `library_sha256` | The SHA-256 of the `atlas_bones.bytes` it used. |
| `baked` | The date, `yyyy-MM-dd`. |

Write the manifest's numbers and dates with the invariant culture (`.` as the decimal point), so it reads the same on every machine.

## Rules

- **Only characters whose own licence allows it.** A bake carries its character's body shape. Bake and publish only characters that are CC0, or CC BY / CC BY-SA 4.0 (credit them in the manifest and in `ATTRIBUTION.md`). Never bake a paid or proprietary character (Reallusion, store kits) with this library: the bake would have to be CC BY-SA, and its model's licence doesn't allow that.
- **Bakes only, never the models.** Keep the character's mesh, textures and prefab out of this repository. They keep their own licence; the bake sits beside them as its own file.
- **Exactly what ships.** Every bake a product ships is here with the same bytes (the `sha256` matches), at a tagged commit, before the product is released.
- **No DRM.** A product may pack bakes into its own build format, but must not encrypt them or add terms that stop people from using them as CC BY-SA 4.0 allows. Publishing them here keeps them openly available either way.
