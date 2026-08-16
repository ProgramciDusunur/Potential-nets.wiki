<h1 align="center">Potential's NNUE Progression</h1>

| ID | Network | Architecture & Concept | Training Data | Results (Elo) |
| :---: | :---: | :---: | :---: | :---: |
| 1 | **8hl** | Replaced HCE with a basic 8 Hidden Layer architecture. | `psqt/material-only` (1M games, ~80M pos, 80 sb) | Fixed:&nbsp;+111.12<br>STC:&nbsp;+12.62 |
| 2 | **8hl-hm** | Implemented Horizontal Mirroring (HM). | `psqt/material-only` (1M games, ~80M pos, 80 sb) | STC:&nbsp;+53.57 |
| 3 | **32hl** | Expanded the hidden layer size to 32. | `psqt/material-only` (1M games, ~80M pos, 80 sb) | STC:&nbsp;+129.17<br>LTC:&nbsp;+138.20 |
| 4 | **64hl** | Expanded the hidden layer size to 64. | `psqt/material-only` (1M games, ~80M pos, 160 sb) | Fixed:&nbsp;+55.70<br>STC:&nbsp;+46.35<br>LTC:&nbsp;+47.87 |
| 5 | **64hl-2** | Fully regenerated data using the `64hl` evaluation network. | `64hl eval` (2M games, ~147M pos, 160 sb) | Fixed:&nbsp;+54.95<br>STC:&nbsp;+43.96<br>LTC:&nbsp;+48.85 |
| 6 | **64hl-3** | Switched to linear WDL and rescaled the eval. | `64hl eval` (2M games, ~147M pos, 160 sb) | Fixed:&nbsp;-2.48<br>STC:&nbsp;+9.78<br>LTC:&nbsp;+15.35 |
| 7 | **64hl-4** | Introduced output buckets. | `64hl eval` (2M games, ~147M pos, 160 sb) | Fixed:&nbsp;+8.36<br>STC:&nbsp;+13.42<br>LTC:&nbsp;+15.78 |
| 8 | **128hl** | Expanded the hidden layer size to 128 (First attempt). | `64hl eval` (2M games, ~147M pos, 160 sb) | Fixed:&nbsp;+75.71<br>STC:&nbsp;+36.97<br>LTC:&nbsp;+36.16 |
| 9 | **128hl-2** | Fully regenerated data using the first 128hl net. | `128hl eval` (5M games, ~307M pos, 160 sb) | Fixed:&nbsp;+13.54<br>STC:&nbsp;+27.81<br>LTC:&nbsp;+23.08 |
| 10 | **128hl-3** | Introduced 4 input buckets. | `128hl eval` (5M games, ~307M pos, 160 sb) | Fixed:&nbsp;+9.65<br>STC:&nbsp;+4.96<br>LTC:&nbsp;+4.97 |
| 11 | **256hl** | Expanded the hidden layer size to 256. | `128hl eval` (5M games, ~307M pos, 160 sb) | Fixed:&nbsp;+39.85<br>STC:&nbsp;+6.78<br>LTC:&nbsp;+8.52 |
| 12 | **256hl-2** | New fresh games using the first 256hl net. | `256hl eval` (5M games, 800 warmup + 160 sb) | Fixed:&nbsp;+6.67<br>STC:&nbsp;+6.40<br>LTC:&nbsp;+14.51 |
| 13 | **512hl** | Expanded the hidden layer size to 512. | `1st & 2nd 256hl` (10M games, ~700M pos, 160 sb) | Fixed:&nbsp;+53.37<br>STC:&nbsp;+13.01<br>LTC:&nbsp;+37.64 |