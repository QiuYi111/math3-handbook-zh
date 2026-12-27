---
title: 本章小结
---

- 大小为$p^{n!}$的域构成的链的并集，是$\mathbb{F}_p$的一个代数闭包$\overline{\mathbb{F}}_p$。对每个$d$都有一个子域$\mathbb{F}_{p^d}$；$\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^d}$成立，当且仅当$m \mid d$（@prop:igal-closure-fp）。
- 射有限整数$\widehat{\mathbb{Z}}$是相容族$(a_n)$，满足$a_n \in \mathbb{Z}/n$（@def:igal-zhat）。$\overline{\mathbb{F}}_p$的自同构构成一个同构于$\widehat{\mathbb{Z}}$的群，其中弗罗贝尼乌斯对应整数 1（@thm:igal-galois-fp）。
- 在$n$的 2 部分取$e_n \equiv 0$、在奇数部分取$e_n \equiv 1$的族不是整数。因此它的自同构不是弗罗贝尼乌斯的幂（@ex:igal-not-power）。弗罗贝尼乌斯的任意幂都在任意有限个层级上与它一致。
- 群的逆极限是乘积中相容族构成的群（@def:igal-inverse-limit）。射有限群是有限群的逆极限（@def:igal-profinite-group）。$p$进整数是$\mathbb{Z}_p = \varprojlim \mathbb{Z}/p^k$，并且$\widehat{\mathbb{Z}} \cong \prod_\ell \mathbb{Z}_\ell$（@prop:igal-zhat-product）。
- 无限伽罗瓦扩张的伽罗瓦群，是其有限伽罗瓦子扩张的伽罗瓦群的逆极限（@thm:igal-galois-limit）。当域是可数域时，有限部分的自同构可以延拓到整个域（@prop:igal-extend）。
- 在克鲁尔拓扑中，每个开子群都包含某个$\operatorname{Gal}(L/E)$，且$E$有限（@def:igal-krull）。开子群是闭的，且指数有限；指数有限的闭子群是开子群（@prop:igal-closed-open）。
- 基本定理把中间域与闭子群对应起来。任意子群$H$的不变域，其群是$\overline{H}$（@thm:igal-fundamental）。子群$\langle\operatorname{Fr}\rangle$在$\widehat{\mathbb{Z}}$中稠密，并且只固定$\mathbb{F}_p$。
- $\mathbb{Q}(\zeta_{p^\infty})$的伽罗瓦群是$\mathbb{Z}_p^\times$，而最大阿贝尔扩张$\mathbb{Q}^{\mathrm{ab}}$的伽罗瓦群是$\widehat{\mathbb{Z}}^\times$（@thm:igal-cyclotomic）。
- 所有素数的平方根给出符号序列群$(\mathbb{Z}/2)^{\mathbb{N}}$，它有可数多个二次子域（@prop:igal-square-roots）。它有不可数多个指数为 2 的子群，其中除可数多个外都是稠密的，不变域为$\mathbb{Q}$（@prop:igal-index-two）。
- 绝对伽罗瓦群 $G_K$ 是可分闭包（@sec:igal-absolute）的群。对于有限域，它是 $\widehat{\mathbb{Z}}$；对于 $\mathbb{R}$，它是 $\mathbb{Z}/2$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\widehat{\mathbb{Z}}$ | 射有限整数，群$\mathbb{Z}/n$的逆极限 | @sec:igal-closure-fp |
| $\varprojlim G_n$ | 群的逆系统$G_n$的逆极限 | @sec:igal-limits |
| $\mathbb{Z}_p$ | $p$-进整数环，是环 $\mathbb{Z}/p^k$ 的逆极限 | @sec:igal-limits |
| $\mathbb{Q}^{\mathrm{ab}}$ | $\mathbb{Q}$的最大阿贝尔扩张，由所有单位根生成 | @sec:igal-cyclotomic |
| $G_K$ | 域$K$的绝对伽罗瓦群 | @sec:igal-absolute |
