This page provides data for the **Open Source Cross-Sectional Asset Pricing**  project  

* [Paper](https://drive.google.com/file/d/1CAywDsDN9eW10iP4_W_SMiwqhY00xm7k/view), [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3604626JbJL8_P9Md4w)
* [Code](https://github.com/OpenSourceAP/CrossSection/tree/74e9272f99ac0477317f941e65eac1ec9cdec708)
* [Online Appendix](https://drive.google.com/file/d/1HtWjiAbANughQonUuElvua2rVuEv6ys-/view?usp=sharing)

## Baseline Data

* [208 firm-level characteristics](https://drive.google.com/file/d/1ExDVztWnYrB48weSVBKg4U_e1CZw4THx/view?usp=sharing)
    * These omit size and price characteristics, which can be downloaded from WRDS. 
* [Returns for 210 long-short portfolios](https://drive.google.com/file/d/1irAHtNTL06t9-aKTs0yM4Bh6Cy2M6TrK/view?usp=sharing)

## Additional "Test Asset" Portfolios

* [Returns for N portfolios for each predictor based on the original papers](https://drive.google.com/file/d/1gGaP7UX1epYot9xG4O7lIGpnFQ-LLEKC/view?usp=sharing)
    * For each predictor, we generate 5 portfolios if our benchmark is quintiles, 10 portfolios if our benchmark is deciles, 2 if binary, etc.
* Returns for 10 portfolios for each non-binary predictor formed by decile sorts. 
    * [Portfolio weights based on the original papers (typically equal-weighted), all stock breakpoints ](https://drive.google.com/file/d/1PsEmf2ub3ZsQvGPpVwF5mR9_mQyF_tuh/view?usp=sharing)
    * [Value-weighted returns, all stock breakpoints](https://drive.google.com/file/d/18Lfv8er5GncExS2rkZ2YDwEUw21RLEFd/view?usp=sharing)
    * [Value-weighted returns, NYSE breakpoints](https://drive.google.com/file/d/1C5mgtBovJ4j6TVzYlltRgxYkOOIdiRG3/view?usp=sharing)
    * Caution: some predictors are not well-behaved enough to produce deciles

## Additional Data for Making the Extended Dataset (Not Recommended)

* The extended data contains characteristics that were not shown to clearly predict returns in the original papers. Most of these come from Hou, Xue, and Zhang's (2020) "Replicating Anomalies" paper.
* This includes, for example, R&D / Sales. Chan, Lakonishok, and Sougiannis (2001) find that "there is little if any relation between R&D relative to sales and future returns." 
* This also includes, for example, analyst coverage. Scherbina (2008) shows that change in analyst coverage predicts returns, based on the idea that a decline in coverage may be caused by bad news. Elgers, Lo, and Pfeiffer (2001) use analyst coverage to show their predictor's power is related to information frictions. Neither paper examines the predictive power of analyst coverage nor argues that analyst coverage should predict returns.
* For readers interested in characteristics that may or may not predict returns, we recommend randomly generating characteristics following [Yan and Zheng (2017)](https://www.google.com/url?q=https%3A%2F%2Facademic.oup.com%2Frfs%2Farticle%2F30%2F4%2F1382%2F2908895&sa=D&sntz=1&usg=AFQjCNFOmuaRZW06B7bx-WLAYZCSiFYAKA) or [Chordia, Goyal and Saretto (2020)](https://www.google.com/url?q=https%3A%2F%2Facademic.oup.com%2Frfs%2Farticle%2F33%2F5%2F2134%2F5739455&sa=D&sntz=1&usg=AFQjCNF6Tb9tejf5EoFzFJNqYdVtTXqf4w)
* But if you must, here are 104 [additional firm-level characteristics that may or may not predict returns (0.7 GB)](https://drive.google.com/file/d/1VS08per6MSdA-VKr3iFQY9PdmEmDjiJP/view?usp=sharing)
    * This omits the bid-ask spread from TAQ due to license restrictions. TAQ spreads can be produced using [code from Andrew's work with Velikov](https://drive.google.com/open?id=1W256-g-RxqOZBjNtkSJuuWXUqHZEYHsM),  which is based on Holden and Jacobsen's code. 
* Here are [1050 additional portfolios](https://drive.google.com/file/d/1hYzUSFIKXEyFoy31PmkSM2-gX5mB6NmE/view?usp=sharing)
    * These are mostly made by altering the rebalancing frequency of other portfolios. 
