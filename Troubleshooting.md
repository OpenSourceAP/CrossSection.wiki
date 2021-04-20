**Git freezes and hangs up.**

This may be because the Data/ folders are on the git path.  To fix this, add the following lines to .gitignore:
```
Signals/Data/**
Shipping/Data/**
Portfolios/Data/**
```


