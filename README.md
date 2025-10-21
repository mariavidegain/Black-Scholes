# Black-Scholes
This notebook implements the Black–Scholes–Merton model to price European call and put options on a non-dividend-paying asset.
It calculates theoretical option prices, verifies put–call parity, and shows basic sensitivities (Greeks) with simple payoffs at expiry.

### Model Overview
The model estimates the fair value of an option under standard Black–Scholes assumptions.
It assumes continuous compounding, no arbitrage, and constant volatility and interest rate over the life of the option.

### Assumptions
Underlying follows geometric Brownian motion with constant volatility.
Market is frictionless (no transaction costs or liquidity limits).
Risk-free rate and volatility remain constant through time.
Option is European (exercisable only at expiry).
No dividends during the option’s life.
