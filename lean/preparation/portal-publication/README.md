# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Staging test of the limiting proportions of two-reductive racks and quandles

## Original statement

    Let $r(n)$ and $q(n)$ be the numbers of isomorphism classes of racks and quandles of order $n$, respectively. Write $r_2(n)$ and $q_2(n)$ for the respective numbers of two-reductive classes. As $n$ runs through all positive integers, prove both limits.
    
    $$
    \lim_{n\to\infty}\frac{r_2(n)}{r(n)}=1,\qquad
    \lim_{n\to\infty}\frac{q_2(n)}{q(n)}=1.
    $$

## Source or original work

    Petr Vojtěchovský and Seung Yeop Yang. Enumeration of racks and quandles up to isomorphism. arXiv 1911.04991v1 (2019). Section 6, Problem 6.2, page 14 of the first preprint. The two limit values are from Saki and Faghihi, Corollary 1.2, arXiv 2611.38186v1 (2026).

## Definitions and assumptions

    On a nonempty set $X$ a binary operation $\ast$ defines a rack when every left translation $y\mapsto x\ast y$ is bijective and $x\ast(y\ast z)=(x\ast y)\ast(x\ast z)$ for all elements. A quandle also satisfies $x\ast x=x$. Two-reductivity means $(x\ast u)\ast v=(y\ast u)\ast v$ for all $x,y,u,v\in X$. An isomorphism is a bijection preserving the operation. The operation $x\ast y=y$ gives a quandle at every positive order, so both denominators are positive.
