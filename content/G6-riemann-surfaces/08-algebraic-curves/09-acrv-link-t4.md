---
title: 链接：平面三次曲线
---

本节供读过 T4 的读者阅读。本卷其余部分不使用它。

## 复数域上的亏格1曲线 {#sec:acrv-link-t4-cubics link=T4}

T4 把域$K \subseteq \mathbb{C}$上的非奇异平面三次曲线称为$K$上的亏格1曲线（@def:ctor-genus-one）。对于$K = \mathbb{C}$，这个名称现在正反两个方向都有证明：由@prop:acrv-cubic可知，这类曲线就是亏格为$1$的紧黎曼曲面。

*拐点。* T4 利用拐点（@thm:glaw-cubic-to-weierstrass）把三次曲线化为 Weierstrass 方程。由@prop:acrv-group-law可知，$\mathbb{C}$上的光滑三次曲线恰好有$9$个拐点。若其中一个拐点是原点，则这些拐点就是满足$3P = O$的点$P$。

*格。* 两条光滑三次曲线$C \cong \mathbb{C}/\Lambda$和$C' \cong \mathbb{C}/\Lambda'$双全纯，当且仅当它们对应的格位似（@def:ctor-homothetic）。N5 称它们为相似，并由@prop:ell-similar-lattices用$\tau$来描述这一点。由@thm:acrv-equivalence可知，这也等价于函数域在$\mathbb{C}$上同构。

*有理点。* T4 的算术从这里接续本章。若方程的系数在$K$中，且原点是坐标在$K$中的拐点，则$C$上坐标属于较小域$K$的点构成一个子群。在$y^2 = x^3 + 1$上，@ex:acrv-chord中的六个点是有理点。
