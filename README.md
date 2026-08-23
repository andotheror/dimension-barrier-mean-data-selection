# The Dimension Barrier in Mean Data Selection

## Abstract

An informed teacher selects $n$ examples from a finite dataset in $\mathbb R^d$,
with repetition, and a fixed learner returns their mean. Under squared loss,
let $F(d,n)$ be the worst ratio between the selected-mean risk and the
full-mean risk. Prior work proved
$1+1/(2n-1)\leq F(d,n)\leq1+1/n$, with upper-bound tightness only after
taking dimension to infinity at each fixed $n$.

We establish a dimension barrier that holds uniformly over the budget. For
every joint sequence $d,n\to\infty$,

$$n\bigl(F(d,n)-1\bigr)\longrightarrow1.$$

Thus even arbitrarily slow dimension growth destroys every constant-factor
improvement over independent sampling. The lower bound uses a new
variance-normalized construction with one heavy atom and a flattened regular
simplex of light atoms. We derive its exact error for every $d,n$ and prove
the explicit finite bound

$$n(F(d,n)-1)\geq
 1-q^{-1/2}-q/M-(\sqrt q-1)^{-1},$$

where $M=\min\\{d,n\\}\geq64$ and $q=\lfloor M^{2/3}\rfloor$.

In the other direction, an antithetic-pair certificate followed by
derandomized completion strictly improves the universal $1/n$ upper
coefficient at every finite dimension. The excess is at most
$1/n-2/(3n^2)$ for $d\leq3$ and
$1/n-2/(dn^2)$ for $d\geq4$. At $n=2$ this is exact. Finally, explicit
three-selection examples in dimensions four and five exceed both previously
known lower-bound mechanisms. The results give an all-budget theory and show
why radius-normalized approximate Caratheodory bounds do not determine
variance-normalized data selection.

## Keywords

data selection, mean estimation, squared loss, dimension barrier, machine teaching, sharp constants

## Files

- `main_2026-08-13.pdf`, the paper as first published, with its OpenTimestamps proof `main_2026-08-13.pdf.ots`.
- `supplement_2026-08-13.pdf`, the supplement as first published, with its OpenTimestamps proof `supplement_2026-08-13.pdf.ots`.
- source: `aistats2027.sty`, `main_2026-08-13.tex`, `references.bib`, `supplement_2026-08-13.tex`.
- also: `main_2026-08-13.bbl`.
