---
title: 本章小结
---

- 二十面体在$S^2$上需要$62$个单纯形，而CW结构只需要两个胞。细胞同调对每个胞有一个生成元。对射影平面和环面，$2$-胞的边界计算其附着回路在每条边上各跑了多少次（@sec:cell-examples）。
- 映射$f \colon S^n \to S^n$的度是这样的整数：$f_*$是乘以它的作用在$H_n(S^n)$上。度具有乘性，是同伦不变量，不随悬挂而改变，而反射的度是$-1$（@def:cell-degree，@thm:cell-degree-properties）。
- $S^n$的对跖映射的度是$(-1)^{n+1}$，而没有不动点的映射与它同伦。所以$S^n$上有处处非零的切向量场，当且仅当$n$是奇数。度数是有限个原像点处局部度数之和（@prop:cell-antipodal，@prop:cell-hairy-ball，@def:cell-local-degree，@lem:cell-local-sum）。
- 对（$(X^k, X^{k-1})$）只在$k$维有同调，并且由$k$-胞自由生成。这些对的连接映射构成细胞链复形，其同调就是$X$的奇异同调（@lem:cell-skeleta，@def:cell-cellular-complex，@thm:cell-cellular-singular）。
- $e_\beta$在$d_k(e_\alpha)$中的系数，是$e_\alpha$的附着映射再复合到球面$X^{k-1} / (X^{k-1} \setminus e_\beta)$上的收缩映射的度（@thm:cell-boundary-formula）。
- $\mathbb{R}P^n$的细胞边界依次是$0$和$\pm 2$，所以当$k < n$是奇数时，$H_k(\mathbb{R}P^n)$是$\mathbb{Z}/2$。$\mathbb{C}P^n$的所有边界都是$0$。闭曲面的同调由其单词中带扭转的字母给出（@prop:cell-rpn，@prop:cell-cpn，@alg:cell-projective，@prop:cell-surfaces）。
- 有限CW复形的欧拉示性数是各维胞腔个数之交错和。它等于贝蒂数的交错和，所以与胞腔的选取无关，它给出了欧拉的$V - E + F = 2$（@def:cell-euler，@thm:cell-euler-invariance，@alg:cell-euler，@cor:cell-euler-polyhedra）。
- 有限CW复形的$k$层覆盖把欧拉示性数乘以$k$。这限制了解曲面之间的覆盖，并给出了自由群有限指数子群的秩（@prop:cell-covering-euler）。
- CW复形之间的每个映射都同伦于一个细胞映射，而细胞映射把每个骨架映入同一维数的骨架。所以每个映射$S^k \to S^n$，如果$k < n$，就同伦于常值映射（@def:cell-cellular-map，@thm:cell-approximation，@cor:cell-spheres-homotopy）。

## 符号说明

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\deg(f)$ | 球面之间或闭定向曲面之间的映射$f$的度数，即满足$f_*[X] = \deg(f) [Y]$的整数 | @sec:cell-degree |
| $\deg f \vert_x$ | 映射$f$在其值域中某点的孤立原像$x$处的局部度数 | @sec:cell-degree |
| $C^{\mathrm{CW}}_n(X)$ | CW复形$X$的细胞$n$-链群，即$H_n(X^n, X^{n-1})$ | @sec:cell-cellular |
| $H^{\mathrm{CW}}_n(X)$ | CW复形$X$的第$n$个细胞同调群 | @sec:cell-cellular |
| $\chi(X)$ | 有限CW复形的欧拉示性数，即胞腔数目交替相加的和 | @sec:cell-euler |
