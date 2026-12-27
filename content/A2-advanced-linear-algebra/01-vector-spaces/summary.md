---
title: 本章小结
---

- 模 $n$的剩余类构成一个域，当且仅当 $n$是质数（@thm:fld-fp-field）。$\mathbb{F}_p$中的逆元来自贝祖等式，通过扩展欧几里得算法计算（@alg:fld-inverse-mod-p）。
- 一个域的特征是满足$m > 0$的最小$m \cdot 1 = 0$，或当不存在时为0。它的特征是0或一个素数，其素域——即最小的子域——是$\mathbb{Q}$或$\mathbb{F}_p$的一个复制品。
- 向量空间、消元与秩在任意域上成立。整数矩阵的秩可能在模一个素数下降低，该素数整除其所有最高阶子式。
- 一个家族$(v_i)_{i \in I}$可以具有任意的索引集。其组合具有有限支撑。当不存在非平凡的有限组合为零时，称为独立；而基是独立且能张成的家族。单项式构成$F[x]$的一个基；序列$F^{\mathbb{N}}$没有可数基。
- 扎尔森引理：一个非空偏序集中，若每个链都有上界，则该集合存在极大元。它为每一空间提供一组基，将每一个线性无关集扩张为一组基，并为每一个子空间提供一个补集（@thm:fld-basis-exists）。
- 一个向量空间的两个基具有相同的基数，这个基数称为维数（@thm:fld-dimension-invariant）。维数依赖于数域：$\dim_{\mathbb{R}} \mathbb{C} = 2$，而$\mathbb{R}$在$\mathbb{Q}$上的维数是不可数的。
- 维度为$k$的$\mathbb{F}_q^n$的子空间个数是高斯二项式系数@eq:fld-gaussian-binomial。
- 从$V$到$W$的线性映射构成一个空间$\operatorname{Hom}(V, W)$。一个线性映射由其在基上的取值决定，这些取值可以任意选择（@thm:fld-free-on-basis）。在有限维情况下$\dim \operatorname{Hom}(V, W) = \dim V \cdot \dim W$。
- $K$上的空间也是$K$的每个子域$F$上的空间。塔律为$\dim_F V = [K : F] \cdot \dim_K V$（@thm:fld-tower）。有限域有$p^n$个元素，其中$p$是它的特征。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{F}_p$ | 整数模素数的域 $p$ | @sec:fld-fields |
| $\operatorname{char} F$ | 域的特征 | @sec:fld-fields |
| $F[x]$ | $x$中的多项式，系数属于一个域 | @sec:fld-spaces |
| $\dim_F V$ | 一个空间对给定数域的维数 | @sec:fld-dimension |
| $\operatorname{Hom}(V, W)$ | 从一个空间到另一个空间的线性映射的空间 | @sec:fld-hom |
| $\operatorname{End}(V)$ | 从一个空间到自身的线性映射空间 | @sec:fld-hom |
| $[K : F]$ | 域扩张的次数 | @sec:fld-change-of-field |
