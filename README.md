# Deterministic Graph Isomorphism in $n^{o(\log n)}$ Time

This repository accompanies the paper

> MohammadTaghi Hajiaghayi and Mahdi JafariRaviz,  
> *Deterministic Graph Isomorphism in $n^{o(\log n)}$ Time* (2026).  
> [Paper (PDF)](paper/paper.pdf) · [LaTeX source](paper/paper.tex)

Theorem 1.1 states that, given two finite simple undirected graphs $G_0,G_1$ on $n$ vertices each, a deterministic algorithm decides whether they are isomorphic in

$$
n^{O(\log n/(\log\log n)^{1/6})}
$$

bit operations. On a positive instance it returns an isomorphism and generators of `Aut(G₀)`. This improves the previous $n^{O(\log n)}$ bound from our [earlier paper](https://arxiv.org/abs/2611.01399).

The Lean 4 formalization of the main theorem is ongoing.
