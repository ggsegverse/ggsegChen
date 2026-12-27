# Changelog

## ggsegChen 2.0.0

- `chenAr` and `chenTh` are rebuilt with the current ggseg.extra
  pipeline as S7 `ggseg_atlas` objects; `region` now follows the
  label/region/display contract and `display` keeps the source spelling.
  The geometry is also polished (simplified and smoothed), which makes
  the package markedly smaller. Requires ggseg.formats \>= 0.0.4.9073.
- Both parcellations are built from source again.
  `data-raw/create_annots.R` looped over thickness only, and both types
  wrote to the same `{hemi}.gclust.annot`, so area could not be
  produced.
- Corrected the area parcellation’s cluster-to-region mapping.
  `cluster12` named occipital, already claimed by `cluster3`, and
  `cluster13` named an id absent from the colour table, leaving
  dorsolateral prefrontal and pars opercularis,subcentral unassigned.
- `create_annots.R` now validates the mapping against the colour table
  instead of producing a silently truncated colortable.
- Both atlases carry `display` and are projected to four views.

## ggsegChen 1.0.2

- Atlas 2D geometry migrated to the sf-optional `brain_polygons` format
  (`ggseg.formats` 0.0.3). The atlases now render without `sf` and its
  GDAL/GEOS/PROJ system libraries, enabling wasm and air-gapped
  installs. Plots are unchanged.

## ggsegChen 1.0.01

- adapted atlases to ggseg \<= 1.6.0
- Added a `NEWS.md` file to track changes to the package.
