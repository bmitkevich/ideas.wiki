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