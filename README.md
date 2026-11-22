# Probability System Roadmap

A research project on building and validating probabilistic forecasts of events and behavioral patterns.

## Idea

For a specific event, we can estimate

`P(Y at time t + h | context available before t)`.

The forecast is then recorded before the event occurs, compared with the actual outcome, and evaluated on new data. Determining which action changes the probability of an event is treated as a separate causal experiment.

The system should help answer questions such as:

- will a person work on a project in the evening;
- will a task be completed by its deadline;
- what is the return range of an instrument over a given horizon;
- will there be a voluntary response to a particular message;
- will a fixed work schedule change sleep patterns.

This is not a promise to predict “every event in the world.” Method transferability, probability quality, and the causal effects of actions are evaluated separately.

## Contents

- [IDEA.md](IDEA.md) — the original idea, clarifications, and a sleep-pattern example.
- [ROADMAP.md](ROADMAP.md) — a detailed plan for building the system.

## Principles

1. First define an observable event, its deadline, and the source of the actual outcome.
2. Use only information available at the time of the forecast.
3. Compare complex models with a simple baseline: historical frequency or a seasonal model.
4. Evaluate probabilities using calibration and proper scoring rules, such as the Brier score for binary events.
5. Split temporal data chronologically to avoid training on the future.
6. Store the conditions under which a pattern applies, the sample size, and uncertainty.
7. Separate behavior prediction from finding an action that changes it.
8. Do not present an application launch, message, or correlation as evidence of motivation, intent, or a causal effect.

## Universal cycle

`event → context → forecast → recorded outcome → error evaluation → update`

Data formats and evaluation can be reused across domains, but domain-specific sources, features, constraints, and models may differ.

## Minimal first version

The first version should support three different problem settings, store forecasts before outcomes occur, and compare them with a baseline. A good result is a consistent improvement on new events, rather than “the most confident story.”

Historical LLM evaluation has an additional limitation: the model may already have encountered future events in its training data. Quality must therefore be confirmed on new data after forecasts have been recorded.

## Status

This is currently a concept and a written roadmap. No production model, universal accuracy, or verified causal effectiveness is claimed yet.
