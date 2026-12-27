# Chen Area Cortical Atlas

Genetic topography of brain area morphology with 12 cortical regions per
hemisphere based on Chen et al. (2013).

## Usage

``` r
chenAr()
```

## Value

A \[ggseg.formats::ggseg_atlas\] object (cortical).

## References

Chen C-H, et al. (2013). Genetic topography of brain morphology.
\*PNAS\*, 110(42), 17089-17094.
[doi:10.1073/pnas.1308091110](https://doi.org/10.1073/pnas.1308091110)

## See also

Other ggseg_atlases:
[`chenTh()`](https://ggsegverse.github.io/ggsegChen/reference/chenTh.md)

Other cortical_atlases:
[`chenTh()`](https://ggsegverse.github.io/ggsegChen/reference/chenTh.md)

## Examples

``` r
chenAr()
#> 
#> ── chenAr ggseg atlas ──────────────────────────────────────────────────────────
#> Type: cortical
#> Regions: 12
#> Hemispheres: left, right
#> Views: inferior, lateral, medial, superior
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (vertices)
#> ────────────────────────────────────────────────────────────────────────────────
#>    hemi                  region                      label
#> 1  left          motor premotor          lh_motor-premotor
#> 2  left               occipital               lh_occipital
#> 3  left posterolateral temporal lh_posterolateral_temporal
#> 4  left       superior parietal       lh_superior_parietal
#> 5  left           orbitofrontal           lh_orbitofrontal
#> 6  left       superior temporal       lh_superior_temporal
#> 7  left       inferior parietal       lh_inferior_parietal
#> 8  left     dorsomedial frontal     lh_dorsomedial_frontal
#> 9  left   anteromedial temporal   lh_anteromedial_temporal
#> 10 left               precuneus               lh_precuneus
#>                    display
#> 1           motor-premotor
#> 2                occipital
#> 3  posterolateral_temporal
#> 4        superior_parietal
#> 5            orbitofrontal
#> 6        superior_temporal
#> 7        inferior_parietal
#> 8      dorsomedial_frontal
#> 9    anteromedial_temporal
#> 10               precuneus
#> ... with 14 more rows
```
