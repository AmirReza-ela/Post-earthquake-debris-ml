# Feature Definitions

The trained models expect 12 input features per building. The values must be
provided in the column order shown below, with the units and encodings shown.

## Structural features

| Name | Units | Description | Range in training data |
|------|-------|-------------|------------------------|
| Height | m | Building height from ground level to roof | 3.2 – 48.0 |
| Age | years | Building age at the time of the earthquake | 2 – 375 |
| SS | – | Structural system. 0 = reinforced concrete, 1 = masonry | {0, 1} |
| Regularity | – | Plan/elevation regularity. 0 = regular, 1 = irregular | {0, 1} |

## Seismic features

| Name | Units | Description | Range in training data |
|------|-------|-------------|------------------------|
| Delta | km | Epicentral distance from the building site | 2.0 – 263.3 |
| Magnitude | Mw | Moment magnitude of the earthquake | 5.7 – 8.1 |
| ED | km | Epicentre depth | 5.0 – 57.0 |
| FT_s-s | – | Strike-slip fault indicator. 1 if the rupture mechanism is strike-slip, 0 otherwise | {0, 1} |
| PGA | cm/s² | Peak ground acceleration at the site | 2.9 – 434.5 |
| Tp | s | Predominant period of the ground motion | 0.2 – 0.6 |
| Ia | cm/s | Arias intensity | 0.3 – 122.2 |
| UD | s | Uniform duration of strong shaking above the chosen threshold | 10.1 – 161.4 |

## Output

| Name | Units | Description |
|------|-------|-------------|
| EOD | m | Predicted debris extent: horizontal distance from the building footprint to the outer edge of the debris field |

## Notes on usage

- Inputs outside the training-data ranges produce extrapolated predictions
  whose reliability has not been assessed. Treat such predictions with
  appropriate caution.
- The models were trained on reinforced concrete and masonry buildings only.
  Application to steel, timber, adobe, or hybrid systems is not validated.
- Seismic intensity measures (PGA, Ia, etc.) should be taken from the same
  ground-motion source used in the original study (recorded data or
  ShakeMap-style products) and reported in the units listed above. Mixing
  cm/s² and m/s² is the most common cause of nonsense predictions.
- The encoding `SS = 0` for RC and `SS = 1` for masonry is fixed; reversing
  it will silently produce wrong predictions.
