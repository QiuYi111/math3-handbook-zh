---
title: 本章小结
---

- 根为极大理想的理想是准素的（@prop:pdec-maximal-radical）。素理想的幂不必是准素的：在锥面$xy = z^2$上，$\mathfrak{p} = (x, z)$满足$\mathfrak{p}^2 = (x) \cap \mathfrak{m}^2$（@prop:pdec-power-not-primary）。
- 符号幂$\mathfrak{p}^{(n)}$是包含$\mathfrak{p}^n$的最小$\mathfrak{p}$-准素理想（@prop:pdec-symbolic）。
- 极小准素分解的各分支具有互不相同的根理想，且没有冗余分支。在诺特环上，每个理想$I \neq A$都有这样的分解（@prop:pdec-minimal-exists）。
- 第一唯一性定理：对$I$，其极小准素分解中各分支的根理想，正是$\operatorname{rad}(I : x)$中的那些素理想，因此它们只取决于$I$（@thm:pdec-first-uniqueness）。
- 在诺特环上，$\operatorname{Ass} M$对满足$M \neq 0$的模非空，对有限生成的$M$为有限集，且其并集是$M$上的零因子集合（@prop:pdec-ass-nonempty、@prop:pdec-ass-finite、@thm:pdec-zero-divisors）。
- 相伴素理想在正合列和局部化下性质良好（@prop:pdec-ass-exact）。$\operatorname{Ass} M$与$\operatorname{Supp} M$的极小元相同（@thm:pdec-ass-supp）。
- 对$I$的极小分解，其各分支的根理想构成$\operatorname{Ass}(A/I)$（@prop:pdec-ass-decomposition）。其中孤立的那些是$I$的极小素理想（@prop:pdec-isolated-minimal）。
- 第二唯一性定理：对孤立素理想$\mathfrak{p}$，其对应的分支是$I A_{\mathfrak{p}}$的收缩（@thm:pdec-second-uniqueness）。对嵌入素理想，对应的分支可能发生变化，如$(x^2, xy)$的情形。
- 诺特模的每个真子模都是若干不可约子模的交，而这些不可约子模是准素的（@prop:pdec-irreducible-primary）。因此子模有准素分解，其根为$\operatorname{Ass}(M/N)$（@cor:pdec-modules）。
- 单项式理想可分解为$(I, uv) = (I, u) \cap (I, v)$，其中单项式$u$、$v$没有公共变量（@prop:pdec-monomial）；@alg:pdec-monomial可将这一分解化为极小分解。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $(I : x)$ | 理想商，$a$与$ax \in I$ | @sec:pdec-primary |
| $\mathfrak{p}^{(n)}$ | 素理想$\mathfrak{p}$的$n$次符号幂 | @sec:pdec-primary |
| $\operatorname{Ass} M$ | 模$M$的相伴素理想之集 | @sec:pdec-associated |
