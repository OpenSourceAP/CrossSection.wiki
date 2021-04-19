# Frequently asked questions

## General

**Q: Why do some signals have data going out more than a year into the future?**  

A: This happens because we follow the Fama-French (1992) convention of being very conservative in assumptions about data availability.  We implement FF's convention by lagging annual accounting data by 6 months past the datadate, and then using the variable for 12 months after that, implying that an accounting number released today (April 2021) could be used to predict returns 18 months from today (October 2022).

This kind of convention may not be the best nowadays, with how fast information moves compared to in 1992.  Indeed, Bowles, Reed, Ringgenberg, and Thornock (2020) show that anomaly profits are getting more and more concentrated in the days after earnings announcements.  But our reading of the lit is that there is still not yet a convention to replace the Fama-French one.  

**Q: Why are your B/M and momentum long-short portfolios different than HML and momentum factors from Ken French's website?** 

A: Our B/M long-short portfolios are simple single sorts based on Fama-French's (1992) univariate regression rather than the size-balanced 2 x 3 two-step constructions from Fama-French (1993).  That is, FF 1993 form HML by (1) forming 6 portfolios by sorting on size and book-to-market and then (2) going long-short the extreme book-to-market portfolios with equal-weighting.  Our code allows for this more complicated construction but we haven't built it yet.  Contributors are welcome!

**Q: Why does BMdec (Book to market using December ME following Fama-French 1992) have updates in both June and December?  Shouldn't it only update in June, as FF 1992 say they "form portfolios each June?"**

A: BMdec is constructed with the most recent book equity with datadate from six months ago and with market capitalization from the most recent December. BMdec can update in months other than June due to firms having fiscal year end dates other than December.

## Daily Portfolios
**Q: Why are there only 204 daily long-short predictor portfolios while there are 205 monthly ones?**

A: The daily portfolios don't use IO_ShortInterest (Asquith, Pathak, and Ritter), because this signal only involves stocks in the 99th percentile of short interest (https://github.com/OpenSourceAP/CrossSection/blob/master/Signals/Code/Predictors/IO_ShortInterest.do) and as a result there are only a handful of stocks in each portfolio, and is screened out since we apply a 20 stocks minimum screen in the daily code. 

We don't apply this screen in the monthly code because the monthly portfolio output includes the number of stocks in each portfolio-month, and so the user can screen out undiversified portfolios if he/she wishes.  But for the daily code, we find including this data to be too difficult to manage to be worth it, so we simply apply a screen.

