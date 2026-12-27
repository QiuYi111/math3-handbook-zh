---
title: 本章小结
---

- 一个图形的对称性是将平面映射到自身且保持距离的变换。正方形有8个对称性，等边三角形有6个，雪花有12个。两个对称性可以组合成一个新的对称性，而凯莱表列出了所有这样的乘积。
- 一个群是带有结合运算的集合，该运算具有单位元和逆元（@def:grp-group）。单位元和逆元是唯一的，消去律成立，$(ab)^{-1} = b^{-1}a^{-1}$，且任意多个因子的乘积无需括号。当$ab = ba$对所有$a$和$b$成立时，称为阿贝尔群。
- 例子包括整数在加法下的情形，$\mathbb{Z}/n$以及阶为$\varphi(n)$的单位群$U(n)$。其他例子还有$\mathrm{GL}_n(F)$（包含$\mathrm{SL}_n$和$\mathrm{O}(n)$）、圆群、单位根以及克莱因四元群。
- 二面体群$D_n$有$2n$个元素$r^k$和$r^k s$（@thm:grp-dihedral-elements），包含$r^n = s^2 = e$和$srs = r^{-1}$。其元素是$O(2)$中的矩阵。
- 对称群 $S_n$有 $n!$个元素。排列从右到左复合，并表示为不相交循环的乘积。排列矩阵在 $\mathrm{GL}_n$中形成一个 $S_n$的副本。程序通过 @alg:grp-closure找出若干个排列的乘积。
- $g$的阶是满足$n \geq 1$的最小$g^n = e$。则$g^k = e$当且仅当$n \mid k$，$g^k$的阶是$n/\gcd(n, k)$，一个置换的阶是其循环长度的最小公倍数（@alg:grp-order）。
- 同构是一种双射，并带有$\varphi(ab) = \varphi(a)\varphi(b)$，即表的重命名。同构群具有相同的阶，要么都是阿贝尔群，要么都不是，并且每个阶的元素个数相同。$D_3 \cong S_3$和$U(5) \cong \mathbb{Z}/4$，但$U(8) \not\cong \mathbb{Z}/4$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $e$ | 一个群的单位元 | @sec:grp-axioms |
| $\lvert G \rvert$ | 一个群的阶 | @sec:grp-axioms |
| $\mathbb{Z}/n$ | 模 $n$ 的整数在加法下 | @sec:grp-examples |
| $U(n)$ | 模 $n$ 的单位群，乘法下的单位群 | @sec:grp-examples |
| $\mathrm{GL}_n(F)$|域$F$上可逆的$n$×$n$矩阵，即一般线性群|@sec:grp-examples |
| $\mathrm{SL}_n(F)$ | 域$F$上行列式为1的$n$阶$n$矩阵 | @sec:grp-examples |
| $\mathrm{O}(n)$ | 由$n$个实矩阵构成的正交$n$，正交群 | @sec:grp-examples |
| $\mathbb{T}$ | 复数模为1的圆群 | @sec:grp-examples |
| $V_4$ | 克莱因四元群 | @sec:grp-examples |
| $D_n$ | 二面体群，阶为$2n$，正$n$边形的对称性 | @sec:grp-dihedral |
| $S_n$ | $n$个元素的对称群 | @sec:grp-permutations |
| $(a_1\ a_2\ \dots\ a_k)$ | 一个循环 | @sec:grp-permutations |
| $\operatorname{ord}(g)$ | 元素的阶 | @sec:grp-order |
| $G \cong H$ | $G$ 和 $H$ 是同构的 | @sec:grp-isomorphic |
