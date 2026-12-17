# Bambu Lab A1 molecular model presets

These six Bambu Studio process presets target the full-size A1 with the stock 0.4 mm nozzle and a single material. They adapt the [A1 mini presets](../BambuLab%20A1Mini/) to the [0.20mm Standard @BBL A1 base process](https://github.com/bambulab/BambuStudio/blob/master/resources/profiles/BBL/process/0.20mm%20Standard%20%40BBL%20A1.json). Each model style has an automatic normal support preset and an automatic tree support preset.

| Model style | Sparse infill | Wall loops | Top and bottom shell thickness |
| --- | --- | --- | --- |
| Ball and stick | 50% gyroid | 5 | 1.6 mm |
| Cartoon | 20% gyroid | 5 | 1.6 mm |
| Surface | 5% cubic | Inherited from A1 Standard | 0.4 mm |

## Import and use

1. Enable the **Bambu Lab A1 0.4 nozzle** printer in Bambu Studio.
2. Choose **File → Import → Import Configs** and select [A1_molecularmodels_Process_presets.zip](A1_molecularmodels_Process_presets.zip). If your version only accepts JSON files, unzip the archive and select the six JSON files together.
3. Choose your filament and build plate. Under **Process**, select the matching **MM** preset. Each name ends in **@BBL A1**.
4. Slice the plate and check the first layer, thin features and support access in Preview. For a surface model, start with **MM - surface, tree**.

The presets enable supports and set a 4 mm brim width. Brim mode and machine settings come from the A1 base process. Soluble support and AMS-specific settings are outside this set.

## Validation

The archive and JSON files have been checked for unique names, matching process IDs, the A1 parent profile and agreement with the source infill and shell settings. Both support types are explicit. Bambu Studio import and a physical A1 print still need verification.
