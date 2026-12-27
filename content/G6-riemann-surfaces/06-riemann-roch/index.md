---
title: 黎曼–罗赫定理
---

至多只有除子$D$所允许的极点的亚纯函数，构成一个有限维向量空间$L(D)$，其维数为$l(D)$。对于$\mathbb{P}^1$、一个环面以及$y^2 = x^5 - 1$，我们在第5章中求出了$l(D)$。@fig:rroc-opening展示了结果：在小次数时，这些点偏离直线$\deg D + 1 - g$；在大次数时，它们落在直线上。黎曼–罗赫定理说，与直线相差的距离是另一类同样空间$l(K - D)$的维数，其中$K$是一个典范除子。单凭这一个公式，我们就能求出所有亏格为$0$的曲面、所有亏格为$1$的曲面的方程，以及每个亏格至少为$2$的曲面上的特殊点。

::: figure fig:rroc-opening {fig=g6-rroc-opening width=1}
维数$l(n p)$作为次数$n$的函数（点）以及直线$n + 1 - g$（虚线）。（a）$\mathbb{P}^1$，$g = 0$。（b）一个环面，$g = 1$。（c）曲面$y^2 = x^5 - 1$，其中$p = \infty$，$g = 2$。竖线表示到直线的距离，该距离等于$l(K - n p)$。
:::

第6.1节用表格提出问题。第6.2节通过数微分证明黎曼不等式。第6.3节用空间$H^1(D)$度量“存在具有给定洛朗尾部的函数”这一障碍，并证明定理的第一种形式。第6.4节用留数把这个空间等同于一个微分空间，从而得到该定理。第6.5节给出对亏格$0$和$1$、平面曲线以及特殊除子的推论。第6.6节研究在一点处可能的极点阶数。第6.7节衔接到椭圆曲线。

## 目标

学完本章后，你可以：

- 由$\deg D$和$l(K - D)$计算$l(D)$，并判断第二项何时等于$0$；
- 用留数判断具有给定主部的亚纯函数是否存在；
- 解释证明的每一步：第一上同调$H^1(D)$、从$D$到$D + p$的一步、$h^1(0) = g$，以及塞尔对偶；
- 证明亏格为$0$的曲面是$\mathbb{P}^1$，并求出亏格为$1$的曲面的三次方程；
- 求光滑平面曲线的全纯微分，并对特殊除子使用克利福德界；
- 用手算并使用 Go 包`riemannroch`求出一点处的间隙和权，并找出超椭圆曲面和两条四次曲线的魏尔斯特拉斯点。

## 预备知识

从第1章需要@thm:rsurf-compact-constant、@prop:rsurf-onto和光滑射影平面曲线（@def:rsurf-projective-curve）。从第2章需要具有@cor:brc-simple-pole的映射的次数、黎曼–赫尔维茨公式（@thm:brc-riemann-hurwitz）、平面曲线的亏格（@prop:brc-plane-curve-genus）、超椭圆曲面（@def:brc-hyperelliptic）以及克莱因四次曲线（@prop:brc-klein-automorphisms）。从第3章需要算子$\partial$和$\bar\partial$、斯托克斯定理（@eq:sdf-stokes）、留数及留数定理（@def:sdf-residue、@thm:sdf-residue-theorem）、微分的次数（@thm:sdf-degree）以及平面曲线上的微分（@thm:sdf-plane-curve-differentials）。从第4章需要$\dim \Omega(X) = g$（@thm:hodg-dimension）、$\eta = \bar\partial f$的判别准则（@cor:hodg-dbar）、具有给定极点的微分（@thm:hodg-singularities）以及@thm:hodg-functions-exist的证明。从第5章需要除子和线性等价（@def:divl-divisor、@def:divl-linear-equivalence）、典范除子（@def:divl-canonical）、空间$L(D)$及其@thm:divl-dimension-bound、基点，以及线性系统的映射（@thm:divl-linear-system-map）。从 N5 需要$\wp$函数，如第5章中所述。
