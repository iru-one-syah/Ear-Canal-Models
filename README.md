# 3D-Printed Ear-Canal Models

This repository contains modified **left-ear canal STL models** that may be useful for hearing and acoustic research. In our study, the models were used to investigate intermodulation distortion (IMD) cancellation for single-transducer distortion-product otoacoustic emission (DPOAE) measurements..

> Irwansyah, Otsuka, S., & Nakagawa, S. (2026). Ear-Canal-Trained IMD Cancellation for Single-Transducer DPOAE Measurement Using Supervised Regression. *MethodsX*, 104329. https://doi.org/10.1016/j.mex.2026.104329

The models were derived from the **IHA database of human geometries, Version 2**: https://doi.org/10.5281/zenodo.16949997

![3D-Printed Left Ear-Canal Models](cover.png)

## Files

```text
individual_left_ear_canals/
    ear_canal_01.stl
    ...
    ear_canal_58.stl
    # excluding 22 and 35

complete_grid/
    56_ear_canal_8x7_grid.stl
```

Only the **left ear canal** from each source geometry (https://doi.org/10.5281/zenodo.16949997) was used. Models **#22 and #35** were excluded because the extracted meshes contained openings that prevented reliable generation of closed printable models.

- **Individual models:** 56 anatomically varied ear canals for separate printing and measurement.
- **Combined grid:** All 56 models arranged in a single 8 × 7 array for convenient printing and handling. The canals remain acoustically separate.

## Model design

Each anatomical ear canal was incorporated into a cylindrical test model while preserving its individual internal ear-canal geometry. During preliminary measurements, the rigid PLA models showed pronounced antiresonant notches in the probe-microphone frequency response. To reduce these notches, a soft silicone plug was added at the medial end as a **more compliant silicone termination**. This modification was useful for reducing the antiresonant behavior, but the silicone termination was not designed as a quantitative model of the human tympanic membrane. 

Further details of the design and fabrication are provided in our paper (https://doi.org/10.1016/j.mex.2026.104329).

## Printing parameters

The models used in our study were printed with the following settings:

- Printer: **Bambu Lab P1S**
- Material: **PLA**
- Nozzle: **0.4 mm**
- Wall loops: **7**

## Original Source

Please cite the original IHA database when using these derived models:

> Roden, R., & Blau, M. (2020). The IHA database of human geometries including torso, head and complete outer ears for acoustic research. Proceedings of Inter-Noise 2020, 4226–4237. [Conference paper](https://www.ingentaconnect.com/content/ince/incecp/2020/00000261/00000002/art00026)
>
> Roden, R., & Blau, M. (2025). *The IHA database of human geometries including torso, head and complete outer ears for acoustic research. V2*. Zenodo. https://doi.org/10.5281/zenodo.16949997

## License

These derived files are distributed under **CC BY-NC-SA 4.0**, consistent with the license information supplied with the source IHA database.

See [`LICENSE`](LICENSE) for details.
