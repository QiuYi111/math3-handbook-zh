---
title: 本章小结
---

- $V$上的算子$T$使$V$成为$F[x]$上的模$V_T$，运算为$p \cdot v = p(T)v$（@def:rcf-module-of-operator）。子模就是不变子空间，模映射就是与算子可交换的线性映射，同构$V_A \cong V_B$就是相似（@prop:rcf-dictionary）。
- 循环子空间$Z(v)$的基为$v, Tv, \dots, T^{d-1}v$，且$d = \deg m_{T,v}$，在此基下$T$的矩阵是伴随矩阵$C(m_{T,v})$（@thm:rcf-cyclic-companion）。$C(p)$的特征多项式和最小多项式都是$p$。
- 通过$F[x]$上的行、列运算，每个方阵多项式矩阵都可化为史密斯标准形$\operatorname{diag}(d_1, \dots, d_n)$，其中$d_1 \mid d_2 \mid \dots$，且$d_j = D_j / D_{j-1}$，这里$D_j$是$j \times j$阶子式的最大公约数（@thm:rcf-smith-form）。
- $A$的不变因子是$xI - A$的史密斯标准形中的非常数项。它们的乘积是$\chi_A$（@eq:rcf-product），相似矩阵有相同的不变因子（@prop:rcf-similar-same）。
- 每个$A$都与恰好一个满足$d_1 \mid \dots \mid d_s$的矩阵$C(d_1) \oplus \dots \oplus C(d_s)$相似，这就是它的有理标准形，且$m_A = d_s$（@thm:rcf-rational-form）。
- 两个矩阵相似，当且仅当在$F[x]$上$xI - A \approx xI - B$，当且仅当它们有相同的不变因子（@thm:rcf-similarity）。算子为循环算子，当且仅当$m_T = \chi_T$（@cor:rcf-cyclic-test）。
- 初等因子是不变因子因式分解中出现的素幂$q^e$。每个矩阵都相似于这些初等因子的伴随矩阵之直和（@thm:rcf-elementary-form）；当$\chi_A$分解时，该直和就是若尔当标准形（@cor:rcf-jordan-again）。
- 域扩大时，不变因子不变。因此，$F$上的两个矩阵若在更大的域$K$上相似，就在$F$上相似（@thm:rcf-field-independent）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $V_T$ | 算子$T$在$F[x]$上的模 | @sec:rcf-module |
| $Z(v)$ | 向量$v$在$T$下的循环子空间 | @sec:rcf-cyclic |
| $C(p)$ | 首一多项式$p$的伴随矩阵 | @sec:rcf-cyclic |
