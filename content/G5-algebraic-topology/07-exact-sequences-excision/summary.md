---
title: 本章小结
---

- 链复形的短正合序列给出同调中的长正合序列。连接同态先提升一个闭链，取它的边界，再拉回。该序列是自然的（@thm:exc-long-exact，@eq:exc-connecting）。
- 在两条正合行（每行五个群）之间的映射中，如果四个外侧的映射都是同构，那么中间的映射也是同构（@prop:exc-five-lemma）。
- 相对同调$H_n(X, A)$是$C_\bullet(X) / C_\bullet(A)$的同调。每个对和每个三元组都有长正合列，并且当$A \to X$是同伦等价时$H_n(X, A) = 0$（@def:exc-relative，@prop:exc-pair-sequence）。
- 割补定理：若$Z$的闭包位于$A$的内部，则$H_n(X \setminus Z, A \setminus Z) \cong H_n(X, A)$。证明对单纯形作重心细分，直到每一块都足够小，并且小单纯形链与所有链具有相同的同调（@thm:exc-excision，@def:exc-subdivision，@lem:exc-diameter，@prop:exc-small-chains）。
- 对于一个好对，$H_n(X, A) \cong \tilde{H}_n(X / A)$。由此可知，单纯同调与奇异同调在空间上以及对上一致（@def:exc-good-pair，@prop:exc-good-pair-quotient，@lem:exc-simplex-pair，@thm:shom-simplicial-singular，@prop:exc-simplicial-singular）。
- 悬垂将约化同调平移一维，且$\tilde{H}_k(S^n)$在$k = n$时为$\mathbb{Z}$，其余情况为$0$。因此$D^n$不能收缩到$S^{n-1}$，每个映射$D^n \to D^n$都有不动点，且当$m \ne n$时，$\mathbb{R}^m$与$\mathbb{R}^n$的开集不同胚（@prop:exc-suspension，@thm:exc-spheres，@cor:exc-brouwer，@cor:exc-invariance-dimension）。
- 如果$A$和$B$的内部覆盖$X$，则同调中的梅耶-维托里斯序列连接$H_n(A \cap B)$、$H_n(A) \oplus H_n(B)$和$H_n(X)$。它给出$H_n(M_g) \cong \mathbb{Z}, \mathbb{Z}^{2g}, \mathbb{Z}$和$H_n(N_h) \cong \mathbb{Z}, \mathbb{Z}^{h-1} \oplus \mathbb{Z}/2, 0$，楔和的同调，以及四点圆$S^1$的同调（@thm:exc-mayer-vietoris，@eq:exc-two-cell，@eq:exc-wedge）。
- 在$\mathbb{Q}$上，$X = A \cup B$的贝蒂数由各部分的贝蒂数及秩$\varphi_n$推出，Go 程序包`mayervietoris`可以计算它们（@eq:exc-mv-ranks，@alg:exc-subdivide，@alg:exc-mv）。
- 局部同调$H_n(M, M - x)$在$n$维流形的内点处为$\mathbb{Z}$，在边界点处为$0$，因此边界是良定义的（@def:exc-local-homology，@prop:exc-manifold-local，@cor:exc-boundary）。
- 嵌入的圆盘不分割$S^n$，嵌入的$(n-1)$维球面将它分成两部分，每部分都以该球面为边界。从$\mathbb{R}^n$的一个开集到$\mathbb{R}^n$的连续单射是开映射（@prop:exc-complements，@thm:exc-jordan-brouwer，@thm:exc-invariance-domain）。
- 长正合列是在每一维上应用 A6 的蛇引理得到的（第 7.7 节）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\partial_n$ | 连接同态 $H_n(C_\bullet) \to H_{n-1}(A_\bullet)$，记作 $\partial$ | @sec:exc-long-exact |
| $C_\bullet(X, A)$ | 相对链 $C_\bullet(X) / C_\bullet(A)$ | @sec:exc-long-exact |
| $H_n(X, A)$ | 对 $(X, A)$ 的相对同调群 | @sec:exc-long-exact |
| $\operatorname{Sd}$ | 链、单形或复形的重心细分 | @sec:exc-excision |
| $C^{\mathcal{U}}_\bullet(X)$，$H^{\mathcal{U}}_n(X)$ | 对覆盖 $\mathcal{U}$ 而言是小的单纯形链，以及它们的同调 | @sec:exc-excision |
| $\Phi$，$\Psi$ | 梅耶-维托里斯序列中的映射 $x \mapsto (i_* x, -j_* x)$ 和 $(y, z) \mapsto k_* y + l_* z$ | @sec:exc-mayer-vietoris |
| $\varphi_n$ | $\Phi$ 在$n$维上的秩，基域为$\mathbb{Q}$ | @sec:exc-mayer-vietoris |
| $H_n(X, X - x)$ | $X$ 在点 $x$ 处的局部同调群 | @sec:exc-invariance |
| $\mathbb{H}^n$ | $\mathbb{R}^n$ 中的闭半空间 $y_n \ge 0$ | @sec:exc-invariance |
