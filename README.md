# Distributed Lag Models in Dynamic Model Time Series

Published: 2025-03-08
Medium: [https://medium.com/@kyle-t-jones/distributed-lag-models-in-dynamic-model-time-series-ba66e3d1432a](https://medium.com/@kyle-t-jones/distributed-lag-models-in-dynamic-model-time-series-ba66e3d1432a)

## Business context

Time series data often exhibit delayed effects, where past values of a variable influence the present. Dynamic models capture these dependencies by incorporating lagged values of explanatory variables. One important class of dynamic models is the distributed lag model (DLM), which explicitly accounts for how past values affect the present over multiple time steps.

A distributed lag model assumes that the dependent variable at time t depends on the current and past values of one or more independent variables. A simple distributed lag model with one explanatory variable X_t looks like this:

- Yt is the dependent variable (e.g., sales, temperature, or production). - Xt is an independent variable (e.g., advertising spending, weather conditions, or economic indicators). - k is the maximum lag length. - βi are the coefficients that determine the impact of each lag. - ϵt is the error term.

## About

Place the code for this article in this repository.
The original article export is saved as `article.md`.

## Files

Add your `.ipynb`, `.py`, `.yaml`, `.js`, `.ts`, or other project files here.

## Disclaimer

Educational/demo code only. Not financial, safety, or engineering advice. Use at your own risk. Verify results independently before any production or operational use.

## License

MIT — see [LICENSE](LICENSE).