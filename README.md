# SPC-HAPPO demand data

This repository contains the processed steel order data used to evaluate SPC-HAPPO and a figure showing sample paths for the three demand scenarios. The dataset comprises **20 demand paths of 366 periods each**, for a total of **7,320 observations**.

## Data files

The two CSV files contain the same observations. Choose the format that fits your analysis.

| File | Layout | Contents |
| --- | --- | --- |
| [Long format](data/demand_long.csv) | 7,320 rows × 3 columns | One observation for each period and demand path |
| [Wide format](data/demand_wide.csv) | 366 rows × 21 columns | One period per row, with a separate column for each of the 20 paths |
| [Sample demand paths](figures/demand_paths.png) | Three panels | One example from each demand scenario |

## Variable definitions

| Variable | Meaning |
| --- | --- |
| `day_index` | Position within a path, from 0 to 365. This index identifies the sequence of observations and does not specify a calendar date. |
| `path` | Demand path identifier in the long file, from `path_01` to `path_20`. |
| `demand_raw` | Processed demand value at the original scale of the supplied dataset, before simulation scaling. |
| `path_01` through `path_20` | The same demand values arranged in separate columns in the wide file. |

Each pair of `day_index` and `path` appears once in the long file. For example, the value for `day_index = 0` and `path = path_01` corresponds to the first data row of the `path_01` column in the wide file.

## Data scope and use

The numeric paths were derived from historical steel orders. The files contain processed demand values without customer names or transaction identifiers. The simulation divides the supplied values by 1,000 when loading the data. The CSV files preserve the values before that conversion.

## Sample demand paths

![Sample paths under stationary Poisson demand, demand with stochastic volatility and jumps, and demand derived from steel orders](figures/demand_paths.png)

Panel (a) shows stationary Poisson demand. Panel (b) shows demand with stochastic volatility and jumps. Panel (c) shows demand derived from historical steel orders. The CSV files cover the third scenario. The two simulated scenarios are illustrated in the figure.

## Data checks

The long and wide files were checked against each other. All 7,320 period–path pairs are unique, all values are present, and the two layouts agree for every observation.

## Code availability

For access to the code used in this study, please contact the corresponding author by email.
