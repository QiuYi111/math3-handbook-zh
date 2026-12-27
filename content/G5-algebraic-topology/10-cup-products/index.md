---
title: 杯积（cup products）
---

余链是函数，本章对它们进行乘法运算。这种乘法使空间的上同调构成一个环，能够区分具有相同上同调群的空间。在环面中，两个次数为$1$的类的乘积计数了两条曲线相交的点数；而在楔和$S^1 \vee S^1 \vee S^2$中，所有这样的乘积都消失（@fig:cup-opening）。

::: figure fig:cup-opening {fig=g5-cup-opening width=0.9}
(a) 环面$T^2$，带有相交于一点的曲线$a$和$b$。(b) 两个圆周和一个球面的楔和$W = S^1 \vee S^1 \vee S^2$，带有圆周$a$和$b$。这两个空间都有一个$0$-胞腔、两个$1$-胞腔和一个$2$-胞腔，并且有相同的同调群和上同调群。
:::

第10.1节提出问题。第10.2节用单纯形的前面和后面定义杯积，并证明它的性质。第10.3节计算曲面的上同调环，包括$\mathbb{R}P^2$和楔和。第10.4节证明乘积的Künneth公式。第10.5节求出射影空间的上同调环。第10.6节用$\mathbb{R}P^n$的上同调环证明Borsuk-Ulam定理，第10.7节定义Hopf不变量。

## 目标

学完本章后，你可以：

- 用 Go 包`cup`，手动或编程计算三角复形上余链的杯积；
- 求环面、曲面$M_g$、$\mathbb{R}P^2$和克莱因瓶的上同调环，以及楔和的上同调环；
- 用分次交换性和自然性证明：上同调群相同的两个空间不一定同伦等价；
- 用Künneth公式计算空间乘积的上同调环，例如$T^n$的上同调环；
- 证明$\mathbb{R}P^n$和$\mathbb{C}P^n$的上同调环是截断多项式环；
- 证明Borsuk-Ulam定理和火腿三明治定理；
- 计算Hopf映射$S^3 \to S^2$的Hopf不变量。

## 先决条件

第九章：余链与上同调（@def:coh-cohomology，@thm:coh-cohomology-axioms）、自由情形（@prop:coh-free-case，@cor:coh-quasi-iso）、Δ复形与CW复形的上同调（@prop:coh-cellular）、$\mathbb{R}P^n$的群（@prop:coh-rpn）。第八章：曲面和$\mathbb{C}P^n$的胞腔同调（@prop:cell-surfaces，@prop:cell-cpn）。第七章：小链（@prop:exc-small-chains）、好对（@prop:exc-good-pair-quotient）、楔和同调（@eq:exc-wedge）。第六章：Δ复形（@def:shom-delta-complex）、环面的Δ复形（@prop:shom-torus）。第五章：射影空间的胞腔（@prop:cw-projective）。第四章：覆叠的片（@prop:covr-sheets）。A2：外代数（@def:wedge-exterior-algebra）。
