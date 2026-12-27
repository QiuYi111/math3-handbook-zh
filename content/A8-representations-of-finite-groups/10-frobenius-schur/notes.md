---
title: 补充阅读
---

## 历史

兰兰和施尔在1906年引入了指示子[@frobeniusschur1906]。他们证明了对于一个不可约特征，其$\chi(g^2)$在群上的和为$|G|$、$0$或$-|G|$，符号决定了该表示是否等价于一个实表示。在同一篇论文中，他们用特征来计算元素的平方根，如@thm:fsi-square-roots所示。更早在这卷书中，施尔研究了表示可以写成何种域上的表示[@schur1906]。他在那里引入了指数$m_F(\chi)$，并证明了它整除$\chi(1)$。

## 后续内容

第九章构造了$S_n$在$\mathbb{Q}$（@cor:ytab-rational）上的不可约表示，且@cor:fsi-symmetric-involutions应用了这一结果。第十一章在正特征域上进行研究。

在 Mathlib [@mathlib2026] 中，`QuaternionGroup n` 是阶为 $4n$ 的广义四元数群，其阶为 $4$ 的元素记为 `QuaternionGroup.orderOf_xa` 和 `QuaternionGroup.xa_sq`，如 @exr:fsi-lean-quaternion 所示。定理 `Representation.char_dual` 表明其对偶的特征为 $g \mapsto \chi(g^{-1})$，这是 @prop:fsi-self-dual 的第一步。Frobenius-Schur 指标和 Schur 指数目前尚未包含在 Mathlib 中。

## 其他书籍

[@isaacs1976，第4章]证明了@thm:fsi-indicator和@thm:fsi-square-roots。[@isaacs1976，第10章]研究特征为$0$的任意域上的舒尔指数。[@serre1977，第13.2节]讨论域$\mathbb{R}$和三种类型。[@fultonharris1991，第3讲]用不变形式描述实表示和四元数表示。
