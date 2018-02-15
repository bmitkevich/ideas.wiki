To view formulas plz install chrome ext
https://chrome.google.com/webstore/detail/github-with-mathjax/ioemnmodlmafdkllaclgeombjnmnbima

### Long Bitmex Future, Short Bitmex Swap

#### Definitions
- $P$ = XBT.USD = bitmex swap, subj to funding
- $F^{(1),(2)}$ = XBT.1!, XBT.2! = bitmex quarterly futures (nearest and next)

#### Spread as synthetic instrument
Spread is long future, short swap
$$
S^{(m)}(t) =  F^{(m)}(t) - P(t) + G(t)
$$

Funding $G(t)$ is funding paid to swap shorts every 8 hours.

Long $S(t)$ means long future, short swap, getting funding G(t)
Short $S(t)$ means short future, long swap, paying funding G(t)


#### Pics
![fut&swap](XBTH18.BITMEX-and-XBTUSD.BITMEX.png) 
![spread=fut-swap](XBTH18.BITMEX-XBTUSD.BITMEX.png) 

#### Discussion

- PNL.USD corresponds to PNL in USD if we hold  spread consisting of long future vs short swap (accounting for funding rates) since 2017-12-20 (1.5 months)

- Main hypothesis is that this spread is mean reverting so we can trade it using averaging of position.

- Note that empirically (graphically) we have 2 weeks mean reversion

- Test period includes the very end of bullish cycle (to 20k and sharp corrections after it)

### Future research

- calculate mean reversion time
- extend backtest to include 2yrs of data
- cross validate

- TODO: add R code, probably make shiny app
