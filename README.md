# Look-ahead bias in LLM readings of Fed statements

Work in progress. There are no results yet.

## The question

A language model is trained on text up to some date. When it reads an old Federal Reserve statement, it may already know what happened afterwards. So its reading of the statement may use hindsight.

This matters for backtests. If a strategy asks a language model to read old statements, part of its backtest performance may come from the model's memory of the future. That part would not be there in real time.

This project asks how large that part is for statements of the Federal Open Market Committee (FOMC).

## The approach

The project follows the entity neutering method of Engelberg, Manela, Mullins and Vulicevic (2025). Each statement is rewritten so that a model can no longer tell which meeting it comes from, while the content stays the same. A language model then reads both versions:

1. the original statement,
2. the neutered statement.

The two readings are compared by how well they explain the market reaction in the 30 minutes around the statement. The gap between them is a measure of the look-ahead bias.

## How it fits with earlier work

This project extends [How many factors move interest rates at FOMC announcements?](https://github.com/tugsuz/fomc-rate-factors), which studies the 30-minute moves of interest rates around FOMC statements. Those moves are the market reaction used here.

A related paper is [Do FOMC statements change the factor structure of returns?](https://github.com/tugsuz/fomc-factor-structure), which studies stock returns in the same window.

## Status

- Design: in progress
- Code: not yet in this repository
- Results: none yet

## Reference

Engelberg, J., Manela, A., Mullins, W. and Vulicevic, L. (2025). Entity Neutering. Their code is at [LukaVuli/Entity_Neutering](https://github.com/LukaVuli/Entity_Neutering).

## Author

Mehmet Tugsuz, [tugsuz.github.io](https://tugsuz.github.io/)
