---
title: 本章小结
---

- $R$上的两个矩阵，若存在可逆的$P$和$Q$使$B = PAQ$（@def:snf-equivalent），则称它们等价。等价的矩阵给出同构的模。域$F[x]$上的特征矩阵$xI - A$和整数矩阵，是同一理论的两种情形。
- 在主理想整环上，每一个$R^n$的子模都是秩至多为$n$（@thm:snf-submodule-free）的自由模，且每一个有限生成模都有一个列线性无关的表示矩阵（@prop:snf-presentation-exists）。在$\mathbb{Z}[x]$上，理想$(2, x)$不是自由模（@pit:snf-not-pid）。
- 贝祖步把两个元素$a, b$替换为一个最大公约数和$0$，所用矩阵的行列式为$1$（@lem:snf-bezout-step）。借助它，主理想整环上的每个矩阵都等价于对角矩阵$\operatorname{diag}(d_1, \dots, d_r, 0, \dots)$，其对角线满足$d_1 \mid d_2 \mid \dots \mid d_r$（@thm:snf-smith）。乘积$d_1 \cdots d_k$是$k \times k$阶子式的最大公因数$\Delta_k(A)$，因此这种形式在相差单位的意义下唯一（@prop:snf-minors）。在欧几里得整环上，可用带余除法算出它（@alg:snf-smith）。
- $R^n$的子模$N$有叠置基：取$R^n$的一组基$e_1, \dots, e_n$，再取$d_1 \mid \dots \mid d_r$，其中$d_1 e_1, \dots, d_r e_r$是$N$的一组基（@prop:snf-stacked）。于是$R^n / N \cong R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r}$（@cor:snf-quotient-of-stacked）。
- 结构定理：主理想整环上的有限生成模同构于$R^s \oplus R/(d_1) \oplus \dots \oplus R/(d_t)$，其中$d_1 \mid \dots \mid d_t$不是单位（@thm:snf-structure）；它也同构于$R^s$加上一些循环模$R/(p^e)$的直和，其中$p$不可约（@thm:snf-elementary）。挠部分的零化子是$(d_t)$（@prop:snf-annihilator）。
- 秩、不变因子和初等因子都由$M$唯一确定（@thm:snf-uniqueness）。证明中计算了$p^{k-1}T / p^kT$在域$R/(p)$上的维数$c_k(p)$。
- 推论。有限生成的无挠模是自由模（@cor:snf-torsion-free）。挠部分可直和分解出来，但补模不唯一（@cor:snf-torsion-split）；$M$恰好需要$s + t$个生成元（@prop:snf-generators）；并且$\mathbb{Z}/m \oplus \mathbb{Z}/n$是循环群，当且仅当$\gcd(m, n) = 1$（@cor:snf-cyclic-test）。
- 对于$R = \mathbb{Z}$，本章给出了 A3 中有限生成阿贝尔群的结构（@cor:snf-abelian-groups）。平面$\mathbb{Z}^2$有$\sigma(n)$个指数为$n$的子群（@prop:snf-sublattice-count）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $a \sim b$ | $a$ 和 $b$ 是相伴元素 | @sec:snf-smith |
| $\ell(a)$ | $a \neq 0$的不可约因式的个数（含重数） | @sec:snf-smith |
| $\Delta_k(A)$ | $A$ 的 $k \times k$ 阶子式的最大公因数 | @sec:snf-smith |
| $\operatorname{diag}(d_1, \dots, d_r)$ | 对角矩阵，其元素为 $d_1, \dots, d_r$ | @sec:snf-smith |
| $M_{\mathrm{tors}}$ | $M$ 的挠子模 | @sec:snf-uniqueness |
| $c_k(p)$ | $p^{k-1}T / p^k T$在$R/(p)$上的维数 | @sec:snf-uniqueness |
| $\sigma(n)$ | $n$ 的正约数之和 | @sec:snf-abelian |
