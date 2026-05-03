# Woodworks — Wood Movement Calculator PWA

## Project Overview

Single-file PWA (`index.html`) deployed via GitHub Pages. Calculates seasonal wood movement for a board given species, sawing method, width, and month — location is locked to Portland, ME.

## Deployment

- Single `index.html` file, no build step
- Deploy via GitHub Pages (push to `main`, serve from root)
- No external dependencies; all data is embedded in the file

## Calculation

```
ΔWidth = C × Width × ΔMC
```

- `C` = dimensional change coefficient (species + sawing method)
- `Width` = board width in inches
- `ΔMC` = change in equilibrium moisture content (%)

### Sawing Method → Coefficient

| Sawing Method | Direction | Coefficient Used |
|---|---|---|
| Quartersawn (QS) | Radial | C_R |
| Flat-sawn | Tangential | C_T |
| Rift-sawn | ~45° | `(C_R + C_T) / 2` |

## Reference Data

### Portland, ME — EMC by Month (%)

Source: USDA Wood Handbook Table 2

| Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| 13.1 | 12.7 | 12.7 | 12.1 | 12.6 | 13.0 | 13.0 | 13.4 | 13.9 | 13.8 | 14.0 | 13.5 |

Annual range: 12.1 (Apr) – 14.0 (Nov)

### Dimensional Change Coefficients

Source: USDA Wood Handbook Table 13-5 (C_R = radial, C_T = tangential; valid for 6–14% MC range)

#### Hardwoods

| Species | C_R | C_T |
|---|---|---|
| Alder, red | 0.00151 | 0.00256 |
| Apple | 0.00205 | 0.00376 |
| Ash, black | 0.00172 | 0.00274 |
| Ash, green | 0.00169 | 0.00274 |
| Ash, Oregon | 0.00141 | 0.00285 |
| Ash, pumpkin | 0.00126 | 0.00219 |
| Ash, white | 0.00169 | 0.00274 |
| Aspen, quaking | 0.00119 | 0.00234 |
| Basswood, American | 0.00230 | 0.00330 |
| Beech, American | 0.00190 | 0.00431 |
| Birch, paper | 0.00219 | 0.00304 |
| Birch, river | 0.00162 | 0.00327 |
| Birch, sweet | 0.00256 | 0.00338 |
| Birch, yellow | 0.00256 | 0.00338 |
| Buckeye, yellow | 0.00123 | 0.00285 |
| Butternut | 0.00116 | 0.00223 |
| Catalpa, northern | 0.00085 | 0.00169 |
| Cherry, black | 0.00126 | 0.00248 |
| Chestnut, American | 0.00116 | 0.00234 |
| Cottonwood, black | 0.00123 | 0.00304 |
| Cottonwood, eastern | 0.00133 | 0.00327 |
| Elm, American | 0.00144 | 0.00338 |
| Elm, cedar | 0.00183 | 0.00419 |
| Elm, rock | 0.00165 | 0.00285 |
| Elm, slippery | 0.00169 | 0.00315 |
| Elm, winged | 0.00183 | 0.00419 |
| Hackberry | 0.00165 | 0.00315 |
| Hickory, pecan | 0.00169 | 0.00315 |
| Hickory, true | 0.00259 | 0.00411 |
| Holly, American | 0.00165 | 0.00353 |
| Honeylocust | 0.00144 | 0.00230 |
| Locust, black | 0.00158 | 0.00252 |
| Madrone, Pacific | 0.00194 | 0.00451 |
| Magnolia, cucumbertree | 0.00180 | 0.00312 |
| Magnolia, southern | 0.00187 | 0.00230 |
| Magnolia, sweetbay | 0.00162 | 0.00293 |
| Maple, bigleaf | 0.00126 | 0.00248 |
| Maple, black | 0.00165 | 0.00353 |
| Maple, red | 0.00137 | 0.00289 |
| Maple, silver | 0.00102 | 0.00252 |
| Maple, sugar | 0.00165 | 0.00353 |
| Oak, black | 0.00123 | 0.00230 |
| Oak, red (California) | 0.00123 | 0.00230 |
| Oak, red (commercial) | 0.00158 | 0.00369 |
| Oak, red (water/laurel/willow) | 0.00151 | 0.00350 |
| Oak, white (commercial) | 0.00180 | 0.00365 |
| Oak, white (live) | 0.00230 | 0.00338 |
| Oak, white (Oregon) | 0.00144 | 0.00327 |
| Oak, white (overcup) | 0.00183 | 0.00462 |
| Persimmon, common | 0.00278 | 0.00403 |
| Sassafras | 0.00137 | 0.00216 |
| Sweetgum | 0.00183 | 0.00365 |
| Sycamore, American | 0.00172 | 0.00296 |
| Tanoak | 0.00169 | 0.00423 |
| Tupelo, black | 0.00176 | 0.00308 |
| Tupelo, water | 0.00144 | 0.00267 |
| Walnut, black | 0.00190 | 0.00274 |
| Willow, black | 0.00112 | 0.00308 |
| Willow, Pacific | 0.00099 | 0.00319 |
| Yellow-poplar | 0.00158 | 0.00289 |

#### Softwoods

| Species | C_R | C_T |
|---|---|---|
| Baldcypress | 0.00130 | 0.00216 |
| Cedar, Atlantic white | 0.00099 | 0.00187 |
| Cedar, Eastern Red | 0.00106 | 0.00162 |
| Cedar, incense | 0.00112 | 0.00180 |
| Cedar, northern white | 0.00101 | 0.00229 |
| Cedar, Port-Orford | 0.00158 | 0.00241 |
| Cedar, western red | 0.00111 | 0.00234 |
| Cedar, yellow | 0.00095 | 0.00208 |
| Douglas-fir, Coast-type | 0.00165 | 0.00267 |
| Douglas-fir, Interior north | 0.00130 | 0.00241 |
| Douglas-fir, Interior west | 0.00165 | 0.00263 |
| Fir, balsam | 0.00099 | 0.00241 |
| Fir, California red | 0.00155 | 0.00278 |
| Fir, grand | 0.00112 | 0.00245 |
| Fir, noble | 0.00148 | 0.00293 |
| Fir, Pacific silver | 0.00151 | 0.00327 |
| Fir, subalpine | 0.00088 | 0.00259 |
| Fir, white | 0.00112 | 0.00245 |
| Pine, eastern white | 0.00071 | 0.00212 |
| Pine, jack | 0.00126 | 0.00230 |
| Pine, Jeffrey | 0.00148 | 0.00234 |
| Pine, loblolly | 0.00165 | 0.00259 |
| Pine, lodgepole | 0.00148 | 0.00234 |
| Pine, longleaf | 0.00176 | 0.00263 |
| Pine, pond | 0.00165 | 0.00259 |
| Pine, ponderosa | 0.00133 | 0.00216 |
| Pine, red | 0.00130 | 0.00252 |
| Pine, shortleaf | 0.00158 | 0.00271 |
| Pine, slash | 0.00187 | 0.00267 |
| Pine, sugar | 0.00099 | 0.00194 |
| Pine, Virginia | 0.00144 | 0.00252 |
| Pine, western white | 0.00141 | 0.00259 |
| Redwood, old-growth | 0.00120 | 0.00205 |
| Redwood, second-growth | 0.00101 | 0.00229 |
| Spruce, black | 0.00141 | 0.00237 |
| Spruce, Engelmann | 0.00130 | 0.00248 |

## App Inputs

- **Species** — dropdown, sorted alphabetically, grouped hardwood/softwood
- **Sawing method** — flat, rift, quartersawn
- **Board width** — numeric input in inches
- **Month** — optional; defaults to showing full annual range (worst-case min/max) or month-by-month table

## App Outputs

- Movement in inches for the selected month (or annual min/max)
- Show both absolute movement and as a fraction of board width (%)
- Optionally display a month-by-month bar chart of movement

## Notes

- Coefficients are calibrated for 6–14% MC range; Portland EMC stays within this band year-round
- Rift uses the average of C_R and C_T as an approximation
- Source: USDA Forest Products Laboratory, *Wood Handbook* (FPL-GTR-282)
