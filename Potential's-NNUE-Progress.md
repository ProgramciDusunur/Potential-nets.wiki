<h1 align="center">Potential's NNUE Progression</h1>

| Net ID | General Concept & Architecture | Training Data & Params | Results (Elo) |
| :---: | :---: | :---: | :---: |
| **1** | **8hl:** Replaced HCE with a basic 8 Hidden Layer architecture. | **psqt/material-only:** 1M games + 80M pos (80 superbatches). | Fixed: +111.12<br>STC: +12.62 |
| **2** | **8hl-hm:** Implemented **Horizontal Mirroring (HM)**. | **psqt/material-only:** 1M games + 80M pos (80 superbatches). | STC: +53.57 |
| **3** | **32hl:** Expanded the hidden layer size to 32. | **psqt/material-only:** 1M games + 80M pos (80 superbatches). | STC: +129.17 |
| **4** | **64hl:** Expanded the hidden layer size to 64. | **psqt/material-only:** 1M games + 80M pos (160 superbatches). | Fixed: +55.70<br>STC: +46.35<br>LTC: +47.87 |
| **5** | **64hl-2:** Fully regenerated data using the `64hl` evaluation network. | **64hl eval data:** 2M games + ~147M pos (160 superbatches). | Fixed: +54.95<br>STC: +43.96<br>LTC: +48.85 |