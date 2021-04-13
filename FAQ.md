# Frequently asked questions

**Q: Why do some signals have data going out more than a year into the future?**  

A: This happens because we follow the Fama-French (1992) convention of being very conservative in assumptions about data availability.  We implement FF's convention by lagging annual accounting data by 6 months past the datadate, and then using the variable for 12 months after that, implying that an accounting number released today (April 2021) could be used to predict returns 18 months from today (October 2022).

This kind of convention may not be the best nowadays, with how fast information moves compared to in 1992.  Indeed, Bowles, Reed, Ringgenberg, and Thornock (2020) show that anomaly profits are getting more and more concentrated in the days after earnings announcements.  But our reading of the lit is that there is still not yet a convention to replace the Fama-French one.  