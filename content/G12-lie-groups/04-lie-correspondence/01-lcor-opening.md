---
title: 哪些映射来自代数？
---

设$\rho \colon SU(2) \to SO(3)$是@thm:lgp-su2-so3的覆盖。我们将$SU(2)$的元素写成单位四元数$q$，而$\rho(q)$是虚四元数空间上的旋转$v \mapsto qv\bar q$。微分$d\rho_1 \colon \mathfrak{su}(2) \to \mathfrak{so}(3)$是同构。因此其逆
$$ \varphi = (d\rho_1)^{-1} \colon \mathfrak{so}(3) \to \mathfrak{su}(2) $$
也是李代数同态。映射$d\rho_1$来自一个群同态。$\varphi$呢？

::: example ex:lcor-no-inverse (一个不由任何群同态给出的同构)
假设$F \colon SO(3) \to SU(2)$是李群的同态，且$dF_I = \varphi$。则$F \circ \rho$是从$SU(2)$到自身的同态，其在$1$处的微分是$\varphi \circ d\rho_1$，即单位元。$SU(2)$的单位元也有相同的微分。由于$SU(2)$是连通的，因此@thm:lgp-homomorphism给出$F \circ \rho = \mathrm{id}$。但$\rho(-1) = I = \rho(1)$，所以$F(\rho(-1)) = F(\rho(1))$。这说明$-1 = 1$，这是错误的。因此不存在这样的$F$。
:::

要看出问题出在哪里，试着构造$F$。具有微分$\varphi$的同态必须把$\exp X$送到$\exp \varphi(X)$。于是，绕轴$\mathbf{n}$旋转角度$\theta$，会对应到四元数$\cos(\theta/2) + \sin(\theta/2)\mathbf{n}$。对于小角度，这个规则是成立的。沿着从$0$到$2\pi$的绕同一轴旋转的路径，按这个规则走。旋转的路径最终回到$I$，而四元数的路径停在$-1$。因此，这个规则在$I$处给出两个值。

问题在于这是一个回路。如果旋转的回路能在$SO(3)$中收缩为一点，那么在收缩过程中，$SU(2)$中的终点会连续移动。它会一直留在集合$\rho^{-1}(I) = \{1, -1\}$中，因此根本不会移动；对于常值回路，它就是$1$。但它是$-1$，所以这个回路不能收缩。

我们将证明，回路是唯一的问题。下表列出了本章的主要结果。其中，$\mathfrak{g}$和$\mathfrak{h}$分别是$G$和$H$的李代数。

| 代数 | 群 | 出处 |
| --- | --- | --- |
| $\mathfrak{g}$的一个子代数 | $G$中恰好一个连通的李子群 | @thm:lcor-subgroup |
| 同态 $\mathfrak{g} \to \mathfrak{h}$ | 恰好一个同态 $G \to H$，如果 $G$ 是单连通的 | @thm:lcor-integrate |
| 有限维实李代数 | 恰好一个单连通李群（同构意义下唯一） | @thm:lcor-lie-third |
| 相同的代数 | 此群对其离散中心子群的商群 | @cor:lcor-equivalence |

这些结果合起来称为**李对应**。一个空间是单连通的，当且仅当它是路径连通的，并且其中每一个闭路都可以收缩为一个点（@def:fgrp-simply-connected）。因此，单连通群总是连通的。

我们反复使用两个事实。李群的同态$F$满足$F(\exp X) = \exp dF_e(X)$。从一个连通群出发、在$e$处微分相同的两个同态是相等的。两者都是@thm:lgp-homomorphism的一部分。

::: check chk:lcor-opening
1. 设 $\gamma(\theta)$ 是绕轴 $\mathbf{n}$ 转过 $\theta$ 的旋转，其中 $0 \le \theta \le 6\pi$。若四元数路径从 $1$ 出发，它在这段过程后终点在哪里？
2. 哪个同态$SU(2) \to SO(3)$具有微分$0$？
3. 对于$c \in \mathbb{R}$，映射$x \mapsto cx$是李代数$\mathbb{R}$的同态。若把$U(1)$的李代数写作$i\mathbb{R}$，那么对于哪些$c$，该映射是圆群$U(1)$到自身的同态的微分？
:::
