# Short-term traffic forecasting with CNNs

Treating a traffic speed time series as an image so a convolutional network
can learn short-term patterns, benchmarked against KNN, an LSTM and classical
statistical baselines.

KAIST research project (STTF). My own work — the final presentation is
`STTF Project Final Presentation_Peace.pdf`.

## Idea

A speed series over a window of links and timesteps forms a 2-D grid, so a
CNN can exploit local correlation in both space and time — neighbouring
links behave alike, and adjacent timesteps more so — where a plain LSTM
sees only the temporal axis.

## Data

**Not in this repository, by choice.** The input was 5-minute average speed
per link for Seoul, 2018-04-01 to 2018-04-30, across three study sites:

| Site | Character | Links |
|---|---|---|
| 1 | Highway | 10 |
| 3 | Urban | 44 |
| 4 | Highway + bridge + urban (강변북로, 한남대교, 압구정로) | 26 |

The notebooks read it from Google Drive paths under `Input Data/`,
`Processed_Data/` and `Raw_Data/` — they were written in Colab and expect
`drive.mount('/content/drive')`. To re-run them you need to supply your own
speed data in the same shape: one CSV per site per month, with columns
`PRCS_YEAR, PRCS_MON, PRCS_DAY, PRCS_HH, PRCS_MIN, LINK_ID, PRCS_SPD`.

Cell outputs are preserved, so the figures, learning curves and error tables
are readable without re-running anything.

## Results

From the presentation:

| Model | MAPE | Note |
|---|---|---|
| **CNN** | **14.77%** (Site 1) | best overall; captures detailed fluctuation, weaker on unseen situations |
| KNN | 14.15 / 12.40 / 10.60% (Sites 1/3/4) | simple and intuitive, but nothing to train |
| LSTM | — | learns general trends; ~10× fewer parameters than the CNN |
| ARIMA | 2.2% at 1 hr → 111% at 1 day | interpretable white box, collapses over longer horizons |

Statistical baselines by residual: ETS 5.64, ARIMA 5.70, seasonal naive 7.94.

CNN tuning that mattered: dropout at p=0.2 took MAPE from 19.12% → 16.98%,
and removing one dense layer took it to 14.77% (Site 1). Site 4 additionally
used relative speed (speed ÷ speed limit) as an extra channel. Link ordering
(outside-first, highway-first, random) was tested on Sites 3 and 4. The LSTM
used 2 layers, a lookback of 12 timesteps and a 3-step horizon.

Final ranking: **CNN > KNN > LSTM > ARIMA**.

## Layout

```
Bilal_LSTM.ipynb                          the LSTM baseline
CNN_Model_including_Study_Site_3.ipynb    the CNN across three sites
notebooks/
  CNN_Model_Study_Site_1.ipynb            the CNN on Site 1
  CNN_Model_tuning_variants.ipynb         dropout / dense-layer / ordering experiments
  STTF_data_preparation.ipynb             raw speed data -> model input
  Create_Histograms.ipynb                 distribution analysis of the speed data
  RNN_first_attempt.ipynb                 first recurrent attempt
  RNN_attempt_site1.ipynb                 recurrent attempt on Site 1
variants/                                 Colab auto-copies, kept as a record of the iteration
STTF Project Final Presentation_Peace.pdf the writeup
```

Trained weights (`.h5`, 53 files, 229 MB) are not committed — they are
reproducible from the notebooks and too large to be worth versioning.

## Status

This is the 2019–2020 research code as written, warts included: Colab Drive
paths, cells duplicated across notebooks, and experiments left in place rather
than tidied away. It is published as a record of the work. A cleanup — extracting
the model definitions into modules, parameterising the data paths, dropping the
Colab dependency — is planned and hasn't happened yet.

## Future work

From the presentation's own conclusions: weekend and holiday effects, auxiliary
traffic-flow data alongside speed, and graph convolutional networks or attention
in place of the grid assumption — the grid treats link adjacency as spatial
proximity, which a graph models properly. Target applications were route guidance
and Traffic Management Centre operations.
