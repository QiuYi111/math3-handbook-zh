---
title: 分圆扩张
---

由$\zeta_n = e^{2\pi i/n}$生成的域$\mathbb{Q}(\zeta_n)$，是继有限域之后第二类可手动运行基本定理的域。其伽罗瓦群是模$n$的单位群。因此可以列出所有子群，并且每个子域都可以表示为陪集上单位根的和。

对于$n = 7$，该群是阶为6的循环群，它有一个阶为2的子群和一个阶为3的子群。子群$\{1, -1\}$将每个根与其复共轭配对，配对之和是数$2\cos(2\pi k/7)$。子群$\{1, 2, 4\}$将六个根分成两个三元组，三元组之和是$(-1 \pm \sqrt{-7})/2$（@fig:cycl-opening）。

::: figure fig:cycl-opening {fig=a5-cycl-opening width=0.95}
六个本原七次单位根$\zeta^k$，$\zeta = e^{2\pi i/7}$，以两种方式分组。左：三元组$\{\zeta, \zeta^2, \zeta^4\}$和$\{\zeta^3, \zeta^5, \zeta^6\}$，其和$(-1 \pm \sqrt{-7})/2$生成$\mathbb{Q}(\sqrt{-7})$。右：对$\{\zeta^k, \zeta^{-k}\}$，其和$2\cos(2\pi k/7)$生成三次域$\mathbb{Q}(\cos(2\pi/7))$。
:::

本章先构造分圆多项式$\Phi_n$，即$\zeta_n$的最小多项式，并证明它对每个$n$在$\mathbb{Q}$上都不可约。证明同时对多个素数取模，并利用弗罗贝尼乌斯映射。然后，伽罗瓦群是$(\mathbb{Z}/n\mathbb{Z})^\times$，而陪集上的和——高斯周期——生成各子域。

接着是三个经典结果。高斯的周期在$p = 17$时给出四步二次扩张，因此可以构造正十七边形。正$n$边形可构造，当且仅当$\varphi(n)$是2的幂。每个二次域都包含在某个分圆域中。这里陈述的克罗内克—韦伯定理说明：每个具有阿贝尔伽罗瓦群的域也是如此。最后两节将$\Phi_n$模一个素数约化，并把本章与二次互反律联系起来。

## 目标

学完本章后，你可以：

- 计算域中单位根的个数，并指出其中的本原单位根。
- 由$x^n - 1 = \prod_{d \mid n} \Phi_d$计算$\Phi_n$，并解释其系数为何为整数。
- 证明 $\Phi_n$ 在 $\mathbb{Q}$ 上不可约，因此 $[\mathbb{Q}(\zeta_n) : \mathbb{Q}] = \varphi(n)$；
- 将$\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q})$与$(\mathbb{Z}/n\mathbb{Z})^\times$对应起来，绘制小$n$的子群和子域的格；
- 用高斯周期找出$\mathbb{Q}(\zeta_p)$的一个子域，并用平方根求解$\cos(2\pi/17)$；
- 决定哪些正多边形是可构造的；
- 求$\mathbb{Q}(\zeta_p)$的二次子域，并把二次域放入分圆域中；
- 预测$\Phi_n$模一个素数$q$的因式分解，并证明存在无穷多个素数$q \equiv 1 \pmod n$。

## 先决条件

从第6章你需要加拉瓦群、伽罗瓦扩张（@thm:ftgt-galois-equiv）和基本定理（@thm:ftgt-fundamental）。从第5章你需要弗罗贝尼乌斯自同构和有限域中元素的共轭（@prop:ffld-conjugates）。从第3章你需要可构造数和费马素数（@thm:rcc-polygon-necessary）。从A4你需要高斯引理（@prop:pring-irreducible-over-fraction-field）、弗罗贝尼乌斯映射和多项式模素数的约化（@thm:irrt-mod-p）。从第4章你需要多重根的导数判别法（@thm:sepn-multiple-root）。从A3你需要欧拉函数$\varphi$（@def:euler-phi）、单位群$U(n)$（@def:grp-units-mod-n）、循环群，以及$F^\times$的有限子群是循环群这一事实（@prop:fab-field-cyclic）。
