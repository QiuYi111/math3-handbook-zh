---
title: 本章小结
---

- 有限维空间$V$上的算子$T$使$V$成为$F[x]$（@def:canf-module-of-operator）上的有限生成挠模$V_T$。它的子模是$T$-不变子空间，它的循环子模是循环子空间，它的零化子是$(m_T)$（@prop:canf-submodules-invariant，@prop:canf-annihilator-minpoly）。
- 对每个域，$0 \to F[x]^n \to F[x]^n \to V_A \to 0$连同第一个映射$xI - A$都是正合的，所以$xI - A$是$V_A$的一个展示（@thm:canf-presentation）。
- $xI - A$的Smith标准形是$\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$。结构定理给出$V_A \cong \bigoplus F[x]/(d_i)$，每个直和项的基$1, x, \dots$给出有理标准形$C(d_1) \oplus \dots \oplus C(d_s)$，该形式是唯一的（@thm:canf-rational，@alg:canf-rational）。
- $A$和$B$在$V_A \cong V_B$成立时相似，当且仅当$xI - A$和$xI - B$具有相同的Smith标准形。不变因子是相似不变量的完整列表，当域扩大时它们不会改变（@thm:canf-similarity，@prop:canf-field-extension）。
- 当$\chi_A$分裂时，每个初等因子$(x - \lambda)^e$对应一个若尔当块$J_e(\lambda)$，若尔当标准形存在且唯一（@thm:canf-jordan）。关于$\lambda$的阶数至少为$k$的块的个数是$\operatorname{rank}(A - \lambda I)^{k-1} - \operatorname{rank}(A - \lambda I)^k$（@prop:canf-block-count，@alg:canf-jordan）。
- $\chi_A = d_1 \cdots d_s$ 和 $m_A = d_s$，所以 $\chi_A(A) = 0$（@thm:canf-cayley-hamilton）。$m_A \mid \chi_A \mid m_A^{\,s}$（@cor:canf-char-min），且 $A$可对角化当且仅当 $m_A$是互异线性因子的乘积（@prop:canf-diagonalizable）。
- 关于$\mathbb{Z}$的结构定理和关于$F[x]$的结构定理是同一个定理。素数对应不可约多项式，循环群对应伴随矩阵，阶对应$\chi_T$，指数对应$m_T$，阶为$p^n$的群对应$n \times n$的幂零矩阵（@sec:canf-dictionary）。
- 在含$q$个元素的域上，$2 \times 2$矩阵有$q^2 + q$个相似类，且$\mathrm{GL}_2$有$q^2 - 1$个共轭类（@prop:canf-classes-gl2）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $V_T$ | 运算子 $T$ 对 $F[x]$ 的模 | @sec:canf-module |
| $m_T$ | $T$的最小多项式，它是$V_T$的零化子的生成元 | @sec:canf-module |
| $\chi_A$ | 特征多项式 $\det(xI - A)$，不变因子的乘积 | @sec:canf-cayley-hamilton |
| $J_k(\lambda)$ | 以$\lambda$为特征值、大小为$k$的若尔当块 | @sec:canf-jordan |
| $\mathrm{GL}_n(F)$ | 可逆$n \times n$矩阵的群 over $F$ | @sec:canf-finite-fields |
