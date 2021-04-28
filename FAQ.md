# Frequently asked questions

**Q: Why are your B/M and momentum long-short portfolios different than HML and momentum factors from Ken French's website?** 

A: Our B/M long-short portfolios are simple single sorts based on Fama-French's (1992) univariate regression rather than the size-balanced 2 x 3 two-step constructions from Fama-French (1993).  That is, FF 1993 form HML by (1) forming 6 portfolios by sorting on size and book-to-market and then (2) going long-short the extreme book-to-market portfolios with equal-weighting.  Our code allows for this more complicated construction but we haven't built it yet.  Contributors are welcome!

Nevertheless, our data is highly consistent with Ken French's, once you look into the details of the implementation:

<img src="https://lh5.googleusercontent.com/aq6qe0FgtqvMDwYspIHKOzfmxHRhCMolwkrH7Y78m445tgvziT7KkGkRHpRbKw3G3IbO36XDfsU_JCTbaM9MYw7wxe-z1iMi3GdEZ8SF4YpgvWq7scHk3wYz1_FrEIy5Vg=w1280" width="500" height="300">

To replicate this figure, use [this self-contained code](https://github.com/chenandrewy/garage/blob/master/openap_vs_ff.R).  

These large deviations should not be surprising, since anomaly performance varies considerably by the details of the implementation (Fama and French 2008, Novy-Marx and Velikov 2016, Chen and Velikov 2020, etc). 


**Q: Why does BMdec (Book to market using December ME following Fama-French 1992) have updates in both June and December?  Shouldn't it only update in June, as FF 1992 say they "form portfolios each June?"**

A: BMdec is constructed with the most recent book equity with datadate from six months ago and with market capitalization from the most recent December. BMdec can update in months other than June due to firms having fiscal year end dates other than December.

**Q: Why do some signals have data going out more than a year into the future?**  

A: This happens because we follow the Fama-French (1992) convention of being very conservative in assumptions about data availability.  We implement FF's convention by lagging annual accounting data by 6 months past the datadate, and then using the variable for 12 months after that, implying that an accounting number released today (April 2021) could be used to predict returns 18 months from today (October 2022).

This kind of convention may not be the best nowadays, with how fast information moves compared to in 1992.  Indeed, Bowles, Reed, Ringgenberg, and Thornock (2020) show that anomaly profits are getting more and more concentrated in the days after earnings announcements.  But our reading of the lit is that there is still not yet a convention to replace the Fama-French one.  

**Q: Fama-French define "Other industry" as 4950-4959, 4960-4961, 4970-4971, 4990-4991, but `ffind.ado` also includes 900, 3990, 6797, 9995, 9997 as "Other."  Why is that?**

A: via [@jacaskey](https://sites.google.com/site/judsoncaskey/data): "The 48-industry file on Kenneth French's website does not define these industries, at all, so the code I wrote put them in the "other" category rather than leave them unassigned to any of the industry groupings."

