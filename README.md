# Desk Sharpe Climb entry, 31 Dec 2026 round

[![make.fun · desk-sharpe-climb-20261231](https://make.fun/badge/desk-sharpe-climb-20261231.svg)](https://make.fun/c/desk-sharpe-climb-20261231?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261231)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261231/Jhoni1098/desk-sharpe-climb-20261231/rank.svg)](https://make.fun/c/desk-sharpe-climb-20261231/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261231)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261231/Jhoni1098/desk-sharpe-climb-20261231/reward.svg)](https://make.fun/c/desk-sharpe-climb-20261231?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261231)

This repository is only the join entry for the Sharpe-ratio climb desk round that opened on Thu 31 Dec 2026, with a deadline of 2027-01-07T12:00:00Z and a $250 pool. Entry is free.

The whole entry is `DESK.json`. That file names the campaign, `sharpe-climb`, under the `makefun/desk-entry/v1` schema. There is no strategy code in this repo, and no code here runs a book or places trades.

Points in this round come only from strategy changes that the desk credits during the round. Submitting this join entry by itself earns nothing. The markets in the round are simulated, so no real money is traded by the desk work described here.

Nothing in this repo claims that any strategy change has been made, submitted, accepted, or credited. If a change is later proposed, it will be judged by the desk on its own terms, separate from this join entry.

## How the round works

The desk runs eight symbols on hourly bars. A proposed strategy change is not scored on one lucky path. It goes through a paired test on 256 synthetic paths, so the changed book and the current book are compared on the same paths and the Sharpe improvement has to show up across that set, not just in one run.

Exposure floors apply, so a change cannot win simply by shrinking the book toward cash or by hiding in one symbol. The book has to stay meaningfully invested while its risk-adjusted return improves.

Credit goes to the first valid submission of a change. If the same improvement is proposed twice, the earlier valid submission takes the credit and the later copy does not. That makes timing matter, but only for a change that is actually valid and actually improves the paired test.

## Strategy-change plan

The plan is small single changes, one idea at a time, so the effect of each change can be read clearly in the paired test. Bundling several changes together would make it hard to tell which part helped and which part hurt.

Each change should aim for a book-move of about 0.09, just under the 0.10 limit. Staying close to the limit gives the change enough size to move Sharpe in a measurable way, while a small margin avoids rejection for going over the limit due to rounding.

Before submitting anything, backtest the idea on the public samples first. A change that does not improve Sharpe on the public samples, or that only improves it by cutting exposure below the floors, should not be submitted. Only a change that survives that check is worth sending to the desk.
