# How Decision Engine scores choices

Decision Engine uses a weighted decision matrix to compare user-entered choices against user-defined criteria. It is a structured aid to judgment, not a predictive model.

## Weighted fit

Each priority has an importance weight from 1 to 5, and each option receives a fit rating from 1 (very poor fit) to 5 (very good fit) for that priority.

```text
Fit score (%) = 100 × sum(weight × fit rating) / (5 × sum(weight))
```

This produces a percentage of maximum rated fit. On this scale a known rating of 1 corresponds to 20%, not 0%. The calculation assumes the rating steps have equal spacing. The ratings and weights represent your judgments, not independently measured facts.

### A fictional example

Suppose someone is comparing two commuting options using just two priorities:

| Priority | Importance | Option A fit | Option B fit |
| --- | ---: | ---: | ---: |
| Cost | 3 | 4 | 2 |
| Flexibility | 2 | 5 | 5 |

- Option A: (3 × 4 + 2 × 5) / (5 × 5) × 100 = **88%**
- Option B: (3 × 2 + 2 × 5) / (5 × 5) × 100 = **64%**

Option A has the higher weighted fit under these particular inputs. Neither number is a likelihood of success.

## Missing information and requirements

An unknown rating is not automatically assigned an average. The app calculates a range using the possible ratings of 1 through 5. If an unblocked choice still has incomplete scoring, it withholds a recommendation rather than choosing on incomplete information.

Requirements are handled independently of the weighted score:

- A failed non-negotiable requirement blocks a choice.
- An unresolved requirement on a leading choice makes that lead conditional.
- Equal scores are treated as ties, not arbitrarily broken.

## Why ask about hesitation?

Hesitation can help identify missing information or concerns worth examining. It carries no automatic scoring weight. Emotional wellbeing and other personal considerations may be included as explicit priorities if the user chooses.

## Interpreting a result

Change weights or ratings to explore how different assumptions affect the answer. Investigate what you don't know before acting. Advanced scenario and sensitivity tools can help you explore uncertainty, but their inputs are not independently validated probabilities.

The app does not establish whether an input is true or whether a chosen option will produce a particular outcome. This is an early beta, and real-world decision effectiveness has not been established. Use qualified professional support for high-stakes matters.
