# Message Entropies, Fixed-Length Rates, and Residual Uncertainties in Two-Sender Functional Index Coding

**Yinfei Yan** · School of Mathematical Sciences, Nankai University

First public preprint · v0.2.4 · 30 December 2026 · 55 pages

**[Read the paper](Two_Sender_Functional_Index_Coding_v0.2.4.pdf)** · [Download the PDF](https://github.com/Yinfei-Yan/two-sender-functional-index-coding-paper/releases/download/v0.2.4/Two_Sender_Functional_Index_Coding_v0.2.4.pdf) · [Release v0.2.4](https://github.com/Yinfei-Yan/two-sender-functional-index-coding-paper/releases/tag/v0.2.4)

## The problem

**When both senders communicate at minimum cost, how much uncertainty about the source can remain at each receiver?**

Two senders observe functions of the same source and broadcast one message each. Every receiver must compute its own target function with zero error using the two messages and its side information. A receiver may learn more about the source than it needs to compute its target. How much more depends on the code.

In the four-receiver example on pages 2–3, each sender must transmit at least one bit per computation. Two codes attain this minimum. One leaves Receiver 1 uncertain about one bit and lets Receiver 2 recover the entire source. The other interchanges their roles. Yet **no code can leave both receivers uncertain about one bit each per computation**, even over arbitrarily long blocks. Their residual uncertainties sum to at most one bit per computation.

## The idea

We group codes according to the uncertainties they leave at the receivers and ask which rates are attainable in each group. For a block of $n$ computations, let $X^n$ be the source, $M_i$ the message sent by encoder $i$, and $Y_j^n$ the side information at receiver $j$. We keep track of three quantities in bits per computation.

| Quantity | What it measures |
| --- | --- |
| Message entropy $h_i$ | The entropy of the transmitted message under the given source distribution, divided by $n$ |
| Fixed-length rate $r_i$ | The logarithm of the number of distinct messages the encoder assigns over its entire input alphabet, divided by $n$ |
| Residual uncertainty $\ell_j$ | The uncertainty about the source remaining at receiver $j$ after it has computed its target |

$$
\ell_j=\frac{1}{n}H(X^n\mid Y_j^n,M_1,M_2).
$$

We characterize the joint region of all four communication costs and all $K$ residual uncertainties achievable by **the same pair of encoders**.

A local random test allows several responses to a given observation. The supports of the two tests specify which observations can produce the same response pair. Compatibility ensures that every receiver can recover its target from that pair and its side information. The conditional probabilities of the responses affect how much the receivers learn about the source. We show how to construct a single sequence of deterministic codes that preserves all the prescribed quantities in the limit, with zero error on every input at every block length used.

## Main results

### Two descriptions of the joint region

For any finite number of receivers, two multiletter characterizations give the entire joint region. One specifies the fixed-length rates by maximizing mutual information over input distributions. The other uses compatible covers of the two observation alphabets. If only fixed-length rate budgets are prescribed, the two descriptions agree at every test order.

*Lemma 1, Theorem 1 and Corollary 2, pages 14–18. The construction is in Appendix A, pages 46–53.*

### A single-letter formula with different mechanisms at the two endpoints

For one receiver, suppose all observation pairs are admissible and the block confusability graph is the OR power of the one-letter graph. Local graphs determine which combinations of the four costs are feasible. When the observations are independent, we determine the entire interval of residual uncertainties at each feasible cost quadruple. At the upper endpoint, the local tests account for the full message entropies. At the lower endpoint, bin indices can convey additional information across positions.

*Theorems 2 and 3, pages 23–24. Proofs in Sections V and VI.*

### Why bounded test order can miss optimal points

A binary example on the minimum sum-rate face has a nonpolyhedral joint region. For every finite bound $m\ge 2$ on the order of the tests, the first description gives a strictly smaller region than the second, and the second still misses points of the full region, even after time sharing and closure.

Thus a single-letter formula can describe points that require unbounded test order in both multiletter descriptions.

*Proposition 1, Figure 2 and Corollary 4, pages 35–40.*

### What changes with dependent observations

The paper gives two sufficient conditions under which the endpoint formulas remain valid. A ternary example keeps the same observation marginals and confusability graph while changing the dependence between the observations. At $r_1=r_2=1$ and $h_1=h_2=3/4$ on the minimum fixed-length sum-rate face, the lower endpoint predicted by the independent-observation formula exceeds the true minimum by more than 0.028 bits per computation.

*Theorem 4 and Proposition 3, pages 40–45.*

## PDF verification

The acknowledgment on page 55 describes the author's contribution and the use of ChatGPT and Codex in the proofs and manuscript preparation.

SHA-256 of the manuscript

    4219ecb9313b5295ddff2f79316daed157b65147d249fcf27099c4a989719c12  Two_Sender_Functional_Index_Coding_v0.2.4.pdf

Copyright © 2026 Yinfei Yan. All rights reserved.
