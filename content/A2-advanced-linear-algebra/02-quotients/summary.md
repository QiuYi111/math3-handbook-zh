---
title: 本章小结
---

- 子空间$W$的陪集是一个集合$v + W$。两个陪集要么相等，要么不相交，并且$u + W = v + W$当且仅当$u - v \in W$（@prop:quo-coset-equal）。可解方程组$Ax = b$的解集是$\ker A$的一个陪集。
- 陪集构成商空间 $V/W$，具有 $(u + W) + (v + W) = (u + v) + W$ 和 $c(v + W) = cv + W$。这些规则与代表元无关。商映射 $q(v) = v + W$ 是线性的且是满射，其核为 $W$。
- 若$W$的基扩展为$V$的基，则新向量的陪集构成$V/W$的一个基。在有限维情况下，$\dim V/W = \dim V - \dim W$（@thm:quo-dimension）。
- 在$F^n/W$中，每个陪集都有唯一的标准形；用$W$的简化阶梯形基来约化即可得到（@alg:quo-normal-form）。
- 在$W$上为零的线性映射恰好以唯一的方式通过$V/W$分解（@thm:quo-universal）。第一同构定理：$V/\ker T \cong \operatorname{im} T$。它再次给出秩-零度定理。
- 第二个同构定理：$U/(U \cap W) \cong (U + W)/W$。第三个：$(V/U)/(W/U) \cong V/W$对于$U \subseteq W$。$V/U$的子空间对应于包含$U$的$V$的子空间。
- $W$的余维是$\dim V/W$。在无限维空间里，它可以是有限的。多项式$p$的倍数在$F[x]$中的余维是$\deg p$，余式就是标准形。
- 一个映射序列是精确的，当且仅当每个像等于下一个核。每一个有限维向量空间的短精确序列$0 \to U \to V \to W \to 0$都分裂，因此$\dim V = \dim U + \dim W$。对于阿贝尔群，这种情况可能不成立。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $V/W$ | 向量空间对子空间的商空间 | @sec:quo-quotient-space |
| $\operatorname{codim} W$ | 子空间的余维数 | @sec:quo-codimension |
