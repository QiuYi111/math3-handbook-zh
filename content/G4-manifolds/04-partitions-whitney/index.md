---
title: 单位分解、萨德定理和惠特尼嵌入定理
---

三个开弧覆盖整个圆周$S^1$。在每个开弧上，我们可以定义一个光滑函数，它在开弧内部取正值，在开弧外部取$0$。我们可以让这三个函数在每一点处之和为$1$，如图@fig:pou-opening所示。这样的函数族称为光滑单位分解。借助它，我们可以在每一个开弧（在一个坐标图内）上构造一个对象，再把这些部分合并成整个圆周上的一个对象。同样的方法适用于每个光滑流形，只需用坐标图代替开弧。

::: figure fig:pou-opening {fig=g4-pou-opening width=1.0}
(a) 圆周$S^1$被三段开弧$U_1$、$U_2$和$U_3$覆盖，画在三个半径上。(b)  subordinate 于这三段开弧的光滑单位分解$\psi_1, \psi_2, \psi_3$，画在角度$\theta \in [0, 2\pi]$上方。三条曲线叠放，所以最上面的曲线是$\psi_1 + \psi_2 + \psi_3 = 1$。每个$\psi_k$在其开弧外为$0$。
:::

本章构造隆起函数和平滑单位分解，并用它们进行粘合。第二个工具是测度：萨德定理指出，光滑映射的临界值构成一个零测集。借助这两个工具，我们可以将每个$n$维紧致流形嵌入$\mathbb{R}^{2n+1}$，正如惠特尼所做的那样。这回答了第一章的问题：由坐标图定义的流形终究是某个$\mathbb{R}^N$的子集吗？萨德定理还给出了横截性以及映射模$2$的度数，并由此得到布劳威尔不动点定理。

## 目标

学完本章后，你可以：

- 在$\mathbb{R}^n$上和流形上构造光滑的隆起函数，并解释为什么不存在能完成同样任务的解析函数；
- 证明每个光滑流形都有光滑单位分解，并用它们构造截断函数、延拓函数和穷竭函数；
- 在流形中定义零测集，证明低维流形的像的测度为零，叙述并使用萨德定理；
- 将一个紧致的$n$维流形嵌入$\mathbb{R}^{2n+1}$，并将其浸入$\mathbb{R}^{2n}$；将$\mathbb{R}P^2$嵌入$\mathbb{R}^4$。
- 判断一个映射是否与子流形横截，并利用横截映射下子流形的原像；
- 计算映射模$2$的度数，并用它证明布劳威尔不动点定理；
- 用程序计算$S^1$上的一个单位分解，并计算$S^1$上映射的度数。

## 先决条件

从第1章，你需要光滑流形、带边流形和球面$S^n$（@def:smf-smooth-manifold，@def:smf-manifold-with-boundary，@thm:smf-sphere）。从第2章，你需要光滑映射、切空间、微分和在一点处的隆起函数（@def:tgt-smooth-map，@def:tgt-tangent-space，@def:tgt-differential，@lem:tgt-bump），以及流形上的反函数定理（@thm:tgt-inverse-function）。从第3章，你需要浸入、光滑嵌入、嵌入子流形和正则值（@def:sie-immersion，@def:sie-smooth-embedding，@def:sie-embedded-submanifold，@def:sie-regular-value），以及正则水平集定理（@thm:sie-regular-level-set）。从 G1，你需要函数的支集（@def:ury-support）、单位分解（@def:ury-partition-of-unity，@thm:metz-partition）、真映射（@def:tcpt-proper）和同伦（@def:fsp-homotopy）。从 N2 和 N3，你需要零测集（@rem:mult-measure-zero，@def:leb-measure-zero）、泰勒公式（@thm:taylor-higher-order-rn）和均值不等式（@thm:mean-value-inequality）。
