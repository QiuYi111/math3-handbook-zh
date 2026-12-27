---
title: 傅里叶变换方法与基本解
---

在直线上求解$u - u'' = f$时，取变换并除以$1 + 4\pi^2\xi^2$。N8 采用了这种方法，且除式永不为$0$。对于$-u'' = f$，除式在$\xi = 0$处为零；对于$-u'' - u = f$，在两个点$\xi = \pm\frac{1}{2\pi}$（@fig:pfs-opening）处为零。该方法终止。

::: figure fig:pfs-opening {fig=n9-pfs-opening width=0.95}
(a) 算子 $-\frac{d^2}{dx^2} + q$、$q = 1$、$0$ 和 $-1$ 的符号 $4\pi^2\xi^2 + q$。(b) 它们的倒数。对于 $q = 1$，其倒数有界。对于 $q = 0$，其倒数在 $0$ 附近不可积；对于 $q = -1$，其倒数在 $\pm\frac{1}{2\pi} = \pm 0.159$ 附近不可积。
:::

然而，这三个方程都有解。还有更强的结论：对每个多项式$P \ne 0$和每个在球外为$0$的光滑函数$f$，方程$P(\partial)u = f$都有一个解。一个满足$P(\partial)E = \delta$的分布$E$通过$u = E * f$给出所有解。本章计算热传导、波动、稳态和单频率振动情形下的$E$，然后证明对每个$P \ne 0$，$E$都存在。

$E$的形状说明了方程的行为。在$E$不光滑的地方，解可能会出现跃变。在它$0$的地方，不会感受到源。

## 目标

学完本章后，你可以：

- 用变换法求$1$、$2$和$3$维热方程与波动方程的基本解，并证明波动方程在无“过去”的条件下只有一个基本解；
- 解$\mathbb{R}^3$中的亥姆霍兹方程，并用无穷远处的条件选取出射波；
- 用显式公式证明每个$P(\partial) \ne 0$都有一个基本解；
- 从一个基本解判断所有解是否光滑；
- 由频率与波数之间的关系计算波峰和波包的速度，并利用快速傅里叶变换求解周期性问题。

## 预备知识

从 N7 你需要：分布及其导数和支集，基本解（@def:lcvx-fundamental），以及卷积（$E * f$）（@prop:lcvx-solve）。从 N8 你需要：缓增分布及其变换（@prop:tdis-rules、@thm:tdis-isomorphism），高斯函数的变换（@thm:ftr-gaussian），以及波动方程的因子（@eq:fpde-wave-factors）。从第4、5、6章你需要：函数$\Phi$（@def:pgn-phi），热核（@prop:pht-kernel），以及基尔霍夫和泊松公式（@thm:pwv-kirchhoff、@thm:pwv-poisson）。

我们用$\langle u, \varphi \rangle$表示分布$u$在检验函数$\varphi \in C_c^\infty(\mathbb{R}^n)$处的值。它对两处都是线性的，对复函数也如此。N8 写作$u(\varphi)$。变换为$\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$，前面没有系数。对于含时间的方程，$\mathbb{R}^n \times \mathbb{R}$中的点是$(x, t)$，而$\Delta$只在$x$中起作用。
