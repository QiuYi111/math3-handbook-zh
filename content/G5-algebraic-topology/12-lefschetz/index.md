---
title: 兰零不动点定理
---

一个空间到自身的映射可能移动每个点，也可能固定某些点。本章从同调中读出答案。圆上的映射$z \mapsto z^3$固定两个点$1$和$-1$。画在角度正方形上，它的图像与对角线相交两次（@fig:lef-opening），而数$2$是同调上迹和$1 - 3$的大小。

::: figure fig:lef-opening {fig=g5-lef-opening width=0.55}
圆上的映射$z \mapsto z^3$画在角度上：点$e^{2 \pi i t}$映到$e^{2 \pi i \cdot 3t}$，所以图像是$3 t$模$1$，其中$0 \le t < 1$。它与对角线在$t = 0$和$t = \frac{1}{2}$处相交。角点$(0, 0)$和$(1, 1)$是点对的环面上的同一点。
:::

第12.1节手工计算某些映射的不动点。第12.2节通过有理同调上的迹定义兰零数$L(f)$，并证明胞腔可以计算它。第12.3节把单纯复形上的映射替换为单纯映射。第12.4节证明定理：如果$L(f) \neq 0$，那么$f$有不动点。第12.5节计算环面上线性映射的不动点，第12.6节把定理转化为关于欧拉示性数的陈述。第12.7节计算周期点。

## 目标

学完本章后，你可以：

- 由映射在同调上的作用，或由胞腔链映射，手工计算映射的兰零数，或使用 Go 包`lefschetz`计算；
- 证明霍普夫迹公式和单纯逼近定理。
- 证明兰零不动点定理，并由此推出布劳威尔定理以及$\mathbb{R}P^{2n}$和$\mathbb{C}P^{2n}$的不动点性质；
- 用$|\det(I - A)|$计算环面$T^n$上线性映射的不动点个数；
- 证明：$\chi \neq 0$的空间上的流有不动点，并为有限群在球面上的自由作用给出界。

## 先决条件

从第八章你需要了解度数和局部度数（@def:cell-degree、@thm:cell-degree-properties、@lem:cell-local-sum）、对径映射（@prop:cell-antipodal）、胞腔映射及其链映射（@def:cell-cellular-map），以及欧拉示性数（@thm:cell-euler-invariance、@prop:cell-covering-euler）。从第十章你需要了解$\mathbb{C}P^n$和$T^n$的环（@thm:cup-projective、@prop:cup-tn），从第九章需要了解万有系数定理（@thm:coh-uct-homology）。从第七章你需要了解重心细分（@def:exc-subdivision、@lem:exc-diameter），从第六章需要了解单纯复形（@def:shom-simplicial-complex）。从A1你需要了解迹（@def:trace），从A3需要了解史密斯标准形（@thm:fab-smith），从N3你需要了解勒贝格数（@thm:cpt-lebesgue-number）。
