---
title: 注释
---

> 本节为节选，部分内容未收录。

## 历史

Diffie 和 Hellman 于 1976 年在群$(\mathbb{Z}/p\mathbb{Z})^\times$中提出了公开交换密钥[@diffie1976]。Miller[@miller1986]和 Koblitz[@koblitz1987]于 1985 年各自独立提出用曲线群取而代之。Miller 指出，指标演算在曲线上没有已知的类似方法。



Goldwasser 和 Kilian 于 1986 年宣布了素性证明，完整论文于 1999 年发表 [@goldwasser1999]。Atkin 和 Morain 用具有复乘的曲线来替代点数计数；他们的方法可以证明具有数千位的数的素性 [@atkin1993]。Bernstein 于 2006 年为快速且安全的密钥交换设计了 Curve25519 [@bernstein2006]。NIST 曲线和 ECDSA 已在 FIPS 186 中确定 [@fips1864]。FIPS 186-4 于 2024 年撤销，由 FIPS 186-5 取代，后者保留 P-256 和 ECDSA。

## 后续内容

第 10 章从类多项式出发，构造 Atkin 和 Morain 用的具有复乘的曲线。第 12 章回到 $L$ 函数，它们和本章的 $L_x[\alpha, c]$ 没有关系。C9 系统介绍密码学，包括安全性证明、配对以及量子计算机的攻击。Shor 算法能在量子计算机上以多项式时间求出曲线上的离散对数，所以曲线和 RSA 一样，正在被基于格的方案取代。

## 其他书籍

[@washington2008，第 5 至 7 章] 在相当于本章的层次上介绍了曲线上的离散对数、用 Weil 配对进行的攻击、ECM 和 ECPP。[@crandall2005，第 7 章] 从计算的角度讨论 ECM、ECPP 和快速算术，并给出许多实现细节。[@knuth1997，第 3.1 节] 分析随机映射，从而分析 rho 方法。

在 Mathlib [@mathlib2026] 中，曲线的点构成 `WeierstrassCurve.Affine.Point`，它是一个 `AddCommGroup`，所以 $nP$ 等于带 `nsmul` 的 `n • P`。雅可比坐标是 `WeierstrassCurve.Jacobian.Point`。本章关于 ECM 和 ECPP 的定理尚未收入 Mathlib。

## 链接

T1，第 1 章给出反复平方（@alg:zn-power-mod）。T1，第 2 章给出 $(\mathbb{Z}/p\mathbb{Z})^\times$ 中的 Diffie-Hellman 和步进法（@alg:ord-bsgs）。T1，第 11 章给出 Pollard 的 $p - 1$ 和 rho 方法（@alg:prt-pollard-p-1、@alg:prt-pollard-rho）以及 Pocklington 检验（@thm:prt-pocklington）。F1，第 9 章给出 RSA（@prop:pc-rsa-correct）。D12 讨论字 RAM 上的运行时间，正如第 7.7 节所用。C9 是后面讲密码学的那一卷。
