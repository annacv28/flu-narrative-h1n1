# Sample Nextstrain Narrative: Influenza A(H1N1)pdm09

This repository holds a three-slide sample Nextstrain narrative (see the narratives guide at [docs.nextstrain.org](https://docs.nextstrain.org))
built on the live [3-year H1N1pdm HA dataset](https://nextstrain.org/seasonal-flu/h1n1pdm/ha/3y).
Use it to practice publishing a narrative before you build a full one.

## What's in this repository

```
flu-narrative-h1n1/
├── README.md               ← this file
└── narratives/
    └── flu-narrative-h1n1_h1n1-sample.md   ← the narrative itself
```

The narrative file **must** be inside a folder named `narratives`, and its name must start with the repository name and an underscore (`<repo-name>_<narrative-name>.md`), or Nextstrain will not find it.

## The slides

| # | Slide | Data view |
|---|---|---|
| 0 | Title slide (from the block between the `---` lines) | Tree |
| 1 | Reading the tree | Tree (`d=tree`) |
| 2 | Clades rise and fall | Tree + frequency panel (`d=tree,frequencies`) |
| 3 | A virus that travels | Map colored by region (`d=map&c=region`) |

## View the narrative

Once this repository is public on GitHub, the narrative is live at:

```
https://nextstrain.org/community/narratives/annacv28/flu-narrative-h1n1/h1n1-sample
```

## If the link doesn't work

- **The address shows `%40`:** rename the repository's branch from `main` to `master`.
- **"Narrative not found" / no available dataset:** check that the file is inside the `narratives` folder, that its name starts with `flu-narrative-h1n1_`, and that the repository is **public**.
- **A slide shows the wrong view:** set up the view on nextstrain.org, then copy the web address into the slide heading.

## Data credit

Data from [Nextstrain](https://nextstrain.org), using genome sequences shared through GISAID.
