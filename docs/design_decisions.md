# Design Decisions for the Initial DFJSP-TFR Draft

This note records modeling choices used in the initial paper draft for Dynamic Flexible Job-Shop Scheduling with Time-Definite Freight Reservation (DFJSP-TFR) and the preliminary CO-HAC method design.

## Reservation State and Reservation Actions

The variable `y_{js}^{q}` is defined as a post-decision reservation state. It indicates whether order `j` holds an effective reservation for slot `s` after high-level decision `q` has finished. It is not the same as the action taken during that decision. This distinction is necessary because high-level actions such as reserve, retain, cancel, and change can all lead to different transitions into a new reservation state.

## Reservation Validity After the Reservation Deadline

The reservation deadline `b_s` limits the creation of new reservations for slot `s`. It does not invalidate a reservation that was legally created earlier. An order that already holds a reservation can retain it after `b_s`, subject to cargo-ready feasibility, cancellation, revision, or missed-commitment rules. Treating the reservation as disappearing after `b_s` would incorrectly remove the commitment that the model is intended to manage.

## Hard Extinction and Soft Option-Value Change

Hard option extinction is tied to physical and contractual impossibility. A slot becomes hard-infeasible for an order when the deterministic completion lower bound can no longer meet the cargo-ready deadline and the order does not otherwise satisfy the allowed reservation condition. Soft option value is different: the conditional probability of meeting a cargo-ready deadline may decline or recover as new information arrives. Separating these concepts avoids treating uncertain value degradation as irreversible feasibility loss.

## Masked Autoregressive Manager

The high-level Manager uses masked autoregressive decoding because one high-level decision can revise several orders while each revision changes remaining slot capacity and legal actions for subsequent revisions. Masks enforce reservation windows, capacity, legal state transitions, and one handling per order in a Manager call. The actor remains the primary policy rather than delegating the main decision to an external deterministic min-cost flow layer.

## Core Version Without Quantile Prediction

CO-HAC-Core does not depend on completion-time quantile prediction. The core method uses the compact heterogeneous graph, masked Manager, compound-action Dispatcher, analytical option-value shaping, and an expected-value SMDP critic. Quantile prediction is reserved for CO-HAC-Risk, where it can support CVaR-aware or distributional value estimation. It does not replace the deterministic lower bound used for hard option feasibility.

## Potential-Difference Shaping

The shaping term must preserve the event-duration potential-difference form:

```text
gamma^Delta * Phi(next) - Phi(current)
```

Setting the shaping reward to zero at ordinary events would break this structure. The initial potential is therefore analytical and state based, with incremental updates for orders affected by dispatching, reservation revision, deadline changes, or capacity release.

## Open Modeling Issues

The initial draft deliberately leaves several details open for later specification:

- the exact emergency freight cost function and service-time model;
- whether revision actions have their own deadlines beyond reservation and cargo-ready deadlines;
- the empirical CVaR estimator and the training objective used for the risk-sensitive critic;
- the stochastic mechanism for machine disruptions and repairs;
- the normalization constants used in graph features;
- whether freight capacity is managed as deterministic booked capacity or includes stochastic no-show/release behavior.
