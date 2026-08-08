# Short-term traffic forecasting with CNNs

Treating a traffic speed time series as an image so a convolutional network
can learn short-term patterns, benchmarked against an LSTM.

KAIST research project.

## What is here
- `CNN_Model_including_Study_Site_3.ipynb` — the CNN, across three study sites.
- `Bilal_LSTM.ipynb` — the LSTM baseline.
- `STTF Project Final Presentation_Peace.pdf` — the final presentation.

## Idea
A speed series over a window of links and timesteps forms a 2-D grid, so a
CNN can exploit local correlation in both space and time — neighbouring
links behave alike, and adjacent timesteps more so — where a plain LSTM
sees only the temporal axis.
