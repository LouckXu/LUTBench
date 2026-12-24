# LUTBench data guide

[Download the full dataset ZIP](https://github.com/LouckXu/LUTBench/releases/download/data-v1.0/LUTBench-Data-v1.0.zip) · [Paper](https://arxiv.org/abs/2611.23113) · [FiveK photographs](https://data.csail.mit.edu/graphics/fivek/)

Each look pairs a 3D LUT with a canonical input conversion. Use its ID, such as `S007`, to match the English prompt in [descriptions.json](descriptions.json) with the entry in [input_conversions.json](input_conversions.json). File paths in the JSON are relative to the top level of the extracted dataset. All 91 LUTs are in `data/luts/` in the ZIP.

## Applying a look

Start with an sRGB photograph normalized to [0, 1]. Use the `canonical` settings for the requested look.

- **Direct sRGB example.** For `S007`, pass the encoded sRGB values directly to `data/luts/S007.cube`.
- **Log example.** For `S008`, decode sRGB to linear light, apply +1.75 EV, convert to S-Gamut3.Cine primaries, then apply S-Log3 encoding before looking up `data/luts/S008.cube`.

| Family | Input curve | RGB primaries | Exposure | Looks |
| :--- | :--- | :--- | ---: | ---: |
| `srgb` | sRGB | sRGB | 0 EV | 28 |
| `slog3` | S-Log3 | S-Gamut3.Cine | +1.75 EV | 28 |
| `applelog` | Apple Log Profile | ITU-R BT.2020 | 0 EV | 13 |
| `clog` | Canon Log | Cinema Gamut | +1.50 EV | 9 |
| `clog3` | Canon Log 3 | Cinema Gamut | +1.50 EV | 9 |
| `vlog` | V-Log | V-Gamut | +1 EV | 3 |
| `flog` | F-Log | ITU-R BT.2020 | +1 EV | 1 |

For log inputs, multiply linear RGB by 2 raised to the specified EV before converting primaries. Preserve highlight values through this step. The benchmark uses the default log curves in Colour 0.4.7. For benchmark-prepared inputs, reverse the highlight compression described below immediately after decoding sRGB. Ordinary sRGB photographs skip this reversal.

For every look, clip the converted coordinates to the domain declared in the LUT and use trilinear interpolation. The red index changes fastest. Clip the output to [0, 1] and interpret it directly as display sRGB. For benchmark targets, round to the nearest 16-bit value.

## Preparing FiveK photographs

Obtain the original MIT-Adobe FiveK DNGs separately. Match each file to its photograph ID using the filename prefix, for example `a0001`. The paper describes the full preparation protocol in Appendix A.

1. Develop RAW images in linear sRGB with camera white balance, half-size demosaicing, automatic brightening disabled, highlight blending, 16-bit output, and brightness set to 1/16.
2. Normalize by 65,535 and multiply by 16. Resize the long side to 384 pixels using area interpolation, preserving aspect ratio.
3. For each linear channel, clip to [0, 16]. Keep values up to 0.75 unchanged. Above 0.75, apply the highlight compression below. Encode the result as sRGB and save as a 16-bit PNG.

With *a* = 0.042471652545932145, the highlight compression is `y = 0.75 + a × ln(1 + (x − 0.75) / a)`. For log-input LUTs only, recover values above the knee with `x = 0.75 + a × (exp((y − 0.75) / a) − 1)`. Values at or below 0.75 stay unchanged.

## Official splits

[Look partitions](../splits/looks.json) keep all 42 groups intact. [Photograph partitions](../splits/photographs.json) assign 4,000 photographs to training, 500 to validation, and 500 to testing.

| Track | Training looks | Evaluation looks | Evaluation photographs |
| :--- | ---: | ---: | :--- |
| Seen | 72 | 72 training looks | 500 test |
| Val | 72 | 9 validation looks | 500 validation |
| Test | 72 | 10 test looks | 500 test |
| CV | 73 per run | 8 held out per run | 500 validation |

All training runs use the 4,000 training photographs. For cross-validation, follow the five fixed entries in `evaluation_runs`. The held-out sets cover 40 distinct looks. Use the prediction from the run that held out each look.

The `alternatives` in the conversion file support the paper’s sensitivity analysis. For minimum error, average the error over photographs for each candidate, including the canonical conversion, then select one conversion per look. The `bt1886` alternative applies a power of 1/2.4 to decoded sRGB values without reversing highlight compression.

Please cite [LUTBench](https://arxiv.org/abs/2611.23113) and follow the [FiveK citation instructions](https://data.csail.mit.edu/graphics/fivek/) when using the photographs. Third-party LUTs and photographs remain subject to their original terms.
