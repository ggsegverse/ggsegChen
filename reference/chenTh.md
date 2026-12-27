# Chen Thickness Cortical Atlas

Genetic topography of brain thickness morphology with 12 cortical
regions per hemisphere based on Chen et al. (2013).

## Usage

``` r
chenTh()
```

## Value

A \[ggseg.formats::ggseg_atlas\] object (cortical).

## References

Chen C-H, et al. (2013). Genetic topography of brain morphology.
\*PNAS\*, 110(42), 17089-17094.
[doi:10.1073/pnas.1308091110](https://doi.org/10.1073/pnas.1308091110)

## See also

Other ggseg_atlases:
[`chenAr()`](https://ggsegverse.github.io/ggsegChen/reference/chenAr.md)

Other cortical_atlases:
[`chenAr()`](https://ggsegverse.github.io/ggsegChen/reference/chenAr.md)

## Examples

``` r
chenTh()
#> 
#> ── chenTh ggseg atlas ──────────────────────────────────────────────────────────
#> Type: cortical
#> Regions: 12
#> Hemispheres: left, right
#> Views: inferior, lateral, medial, superior
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (vertices)
#> ────────────────────────────────────────────────────────────────────────────────
#>    hemi                                  region
#> 1  left motor premotor supplementary motor area
#> 2  left                         ventral frontal
#> 3  left                  ventromedial occipital
#> 4  left                       inferior parietal
#> 5  left                         middle temporal
#> 6  left                             perisylvian
#> 7  left                 dorsolateral prefrontal
#> 8  left                               occipital
#> 9  left                           temporal pole
#> 10 left                       superior parietal
#>                                         label
#> 1  lh_motor-premotor-supplementary_motor_area
#> 2                          lh_ventral_frontal
#> 3                   lh_ventromedial_occipital
#> 4                        lh_inferior_parietal
#> 5                          lh_middle_temporal
#> 6                              lh_perisylvian
#> 7                  lh_dorsolateral_prefrontal
#> 8                                lh_occipital
#> 9                            lh_temporal_pole
#> 10                       lh_superior_parietal
#>                                    display
#> 1  motor-premotor-supplementary_motor_area
#> 2                          ventral_frontal
#> 3                   ventromedial_occipital
#> 4                        inferior_parietal
#> 5                          middle_temporal
#> 6                              perisylvian
#> 7                  dorsolateral_prefrontal
#> 8                                occipital
#> 9                            temporal_pole
#> 10                       superior_parietal
#> ... with 14 more rows
```
