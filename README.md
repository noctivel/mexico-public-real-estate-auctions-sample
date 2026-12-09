# Mexico public real-estate auction results (2012–2025): sample and aggregates

Results of the real-estate auctions and tenders of INDEP (Instituto para Devolver al Pueblo lo Robado, the Mexican federal agency that sells seized and transferred assets) from 2012 to 2025, joined by Noctivel from its 14 annual open-data files into one table with unified columns, INEGI state keys and quality flags. This dataset is a free trailer of that table: a 450-row sample, lot counts by year, state and result, and the data dictionary.

This is an archive of auction results, not a list of properties for sale today.

**Full dataset:** 60,552 rows, one per lot and event, in 27 columns (the 25 of this sample plus the lot description and the web address (URL) of the source file); CSV and Parquet, with README and data dictionary. Full file: see [noctivel.com/en/datos/](https://noctivel.com/en/datos/?utm_source=github&utm_medium=dataset&utm_campaign=mexico-public-real-estate-auctions-sample) or write to contacto@noctivel.com

## What is in this dataset

| File | What it is |
|---|---|
| `sample.csv` | 450 rows of the attributes edition, drawn for this copy from a 500-row selection that takes rows from every year and result and holds more sold lots than the full file |
| `aggregates/lots_by_year_and_result.csv` | Lots per annual file and result, counted on the 53,592 rows without the repetitions present in the source; no prices |
| `aggregates/lots_by_state_and_result.csv` | Lots per state (with INEGI state keys) and result, same rows; no prices |
| `data_dictionary.csv` | Each column: type, meaning and share of rows of the full file with a value |
| `LICENSE.txt`, `CHANGELOG.md`, `manifest.sha256` | Sample license, version history and file checksums |

## Coverage of the full file

- 60,552 rows, one per lot and event; 53,592 without the repetitions present in the source, which are flagged.
- Auctions and tenders from 2012 to 2025: the 14 annual files, downloaded on July 11, 2026.
- Each row has the event type and code, call and ruling dates, asset type, lot number, state, transferring entity, starting price, result and, for sold lots, sale price and the buyer's state, plus its position in the source file. Column names are in Spanish; the data dictionary explains each one in English.
- Results: Desierto (no sale), Vendido (sold), Retirado (withdrawn), Baja (dropped), Ganador (winner declared) and Cancelado (cancelled).

## What Noctivel adds

- Fourteen annual files joined into one table with unified columns.
- The state written as one of the 32 federal entities, with its INEGI code, next to the state as published.
- Quality flags for repeated rows, invalid years, unreadable dates, a ruling dated before its call and unresolved states; rows are flagged, not removed.
- Its own row identifier. This edition leaves out the lot description (free text) and the web address (URL) of the source file.

## Provenance

Compiled from the 14 annual open-data files that INDEP publishes on its website (Base de Datos Abiertos, 2012–2025, https://subastas.indep.gob.mx/RendicionDeCuentas/), downloaded by Noctivel on July 11, 2026 through automated collection, without an account or login and with no involvement of INDEP, with our own software; no agreement with INDEP, which does not endorse this file. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source.

Full provenance, including the source's name and how the data was collected, is in the data sheet, available on request at contacto@noctivel.com

## Limits

- These are auction results, not property valuations. Prices are in pesos, as recorded.
- Most lots went unsold: 44,727 of the 53,592 without repetitions ended as Desierto. A sale price exists only for sold lots (5,612 of them, repetitions left out).
- The source files contain repeated rows, invalid years and dates out of order: 6,960 repeated rows, 147 with an invalid year and 285 with a ruling date before the call date. Filter fila_repetida = 0 to count each lot once.
- The location is the state: there is no municipality, address or coordinate column (the lot description of the full file, free text from the source, often gives the address). 47 rows have no assigned state.
- 3 rows of the 2024 file describe vehicles, not real estate; they are not flagged.
- Text is kept as INDEP publishes it, typos and spelling variants included: asset type and transferring entity are not normalized.
- An archive of 2012–2025: it is not updated and there are no later deliveries.
- It is a Noctivel compilation, not an INDEP product.
- The sample is not representative: it holds many more sold lots than the full file and no repeated rows. Do not use it to estimate proportions, prices or trends.

## License

Noctivel grants you a free, non-exclusive license to download this sample and use it to evaluate the data, including in internal analyses and tests. You may not resell or redistribute these rows, in whole or in part. If you publish results computed from them, cite Noctivel. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source. The full file is sold under Noctivel's standard license: https://noctivel.com/en/terminos/ This copy is marked: its rows were drawn for this channel and carry identifiers that differ from those of any other copy. No row was invented or altered.

## Citation

Noctivel (2026). Mexico public real-estate auction results: sample and aggregates. Version v2026.12.

Source data: INDEP, Base de Datos Abiertos 2012–2025, subastas.indep.gob.mx, downloaded 2026-07-11; processed by Noctivel.
