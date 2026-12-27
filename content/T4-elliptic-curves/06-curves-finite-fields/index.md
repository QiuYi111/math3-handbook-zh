---
title: 有限域上的曲线与哈塞界
---

在域$\mathbb{F}_{101}$上，曲线$y^2 = x^3 + x + 1$有104个仿射点，再加上点$O$，共105个点（@fig:ecff-opening）。随机选取$x$时，$x^3 + x + 1$约有一半概率是平方数；这时对应两个点。因此我们预计$\mathbb{F}_p$上有约$p + 1$个点，而105接近$102$。

::: figure fig:ecff-opening {fig=t4-ecff-opening width=0.8}
$y^2 = x^3 + x + 1$在$\mathbb{F}_{101}$上的104个仿射点，绘制在网格$0 \le x, y \le 100$中。图像关于直线$y = 50.5$对称，因为$(x, y)$和$(x, 101 - y)$同时落在曲线上。图中标出了点$(0, 1)$。
:::

有多接近？赫尔穆特·哈塞于1933年证明误差最多为$2\sqrt{p}$。这里$2\sqrt{101} \approx 20.1$，误差为3。埃米尔·阿廷在其1924年的博士论文中曾根据大量例子猜测出这个上界。该证明使用了代数闭包上的点的映射$(x, y) \mapsto (x^p, y^p)$。它是群的一个同态，而$\mathbb{F}_p$上的点正是它固定的点。

同一个映射给出每个扩张域$\mathbb{F}_{p^n}$上的点数，而确定它只需一个数$p + 1 - \#E(\mathbb{F}_p)$。它使曲线的ζ函数成为有理函数，哈塞界也成为黎曼假设的类比。本章还求出群的结构：它是最多两个循环群的乘积。

## 目标

学完本章后，你可以：

- 用勒让德符号计算曲线在$\mathbb{F}_p$上的点数；
- 证明弗罗贝尼乌斯映射是一个同态，其不动点为$E(\mathbb{F}_q)$；
- 由$\varphi - 1$的次数证明哈塞界，并直接引用第九章中关于次数的结论；
- 在哈塞区间内用大步小步法求点的阶；
- 判断一条曲线是否为超奇异曲线，并对$y^2 = x^3 - x$和$y^2 = x^3 + 1$给出证明；
- 由$\#E(\mathbb{F}_p)$计算$\#E(\mathbb{F}_{p^n})$和ζ函数。

## 先决条件

从第2章你需要掌握域上的椭圆曲线（@def:glaw-elliptic-curve）、群律（@thm:glaw-group-law）与加法公式（@prop:glaw-formulas）。从第3章你需要掌握挠子群$E[n]$（@def:tors-torsion-point）与模$p$约化（@def:tors-reduction）。从A5你需要掌握弗罗贝尼乌斯自同构（@def:ffld-frobenius）以及$\mathbb{F}_p$的代数闭包的子域（@prop:aclo-fpbar）。从A3你需要掌握有限阿贝尔群（@thm:fab-structure）。从T1你需要掌握勒让德符号（@def:qres-legendre，@thm:qres-euler-criterion）以及大步小步法（@alg:ord-bsgs）。
