# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Zhang’s exact tile-count conjecture for equilateral triangles and tiles with a sixty-degree angle

## Original statement

    For each tile satisfying the assumptions below, define
    $$M=3\left\lceil\frac{a^2+b^2-a-b}{ab}\right\rceil.$$
    Zhang conjectured that for every nonnegative integer $N$, an equilateral triangle of some positive real side length can be tiled by exactly $N$ congruent copies of this tile if and only if there is a positive integer $m$ with $m\ge M$ and $N=abm^2$.
    
    Theorem 5 gives the sufficient direction. The area identity is $S^2=abN$ for outer side length $S$. Beeson’s Corollary 1 gives the necessary form $N=abm^2$ for a positive integer $m$. The lower bound on $m$ is the additional requirement in the conjecture.

## Source or original work

    Yan X Zhang, Tiling Triangles with a 120-Degree Angle, arXiv:2512.22696v4, 4 April 2026. Section 3.2, Conjecture 3, second assertion, and Theorem 5, printed p. 7. Section 3.1, pp. 5–6, defines equiconstructibility and gives the count equivalence in Conjecture 2.

## Definitions and assumptions

    The tile is a nondegenerate triangle with positive pairwise coprime integer side lengths $a,b,c$. Let $\alpha,\beta,\gamma$ be the angles opposite $a,b,c$, respectively. The angle $\gamma$ is $\pi/3$, or equivalently $c^2+ab=a^2+b^2$. Require $a\ne b$ to exclude equilateral tiles. The angles are incommensurable, meaning that at least one of $\alpha/\pi$ and $\beta/\pi$ is irrational.
    
    All triangles are closed and nondegenerate in the Euclidean plane $\mathbb{R}^2$. Each tile has side-length multiset $\{a,b,c\}$. The $N$ tiles have pairwise disjoint interiors and their union is the entire closed equilateral triangle. Reflections and partial edge contacts are allowed.
