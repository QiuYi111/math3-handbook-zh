---
title: 链接：超越度
---

本节供读过 A5 的读者阅读。本卷其余部分不使用它。

## 会出现的域 {#sec:acrv-link-a5-fields link=A5}

哪些域是紧黎曼曲面的函数域？按照A5的说法，@thm:acrv-finite-extension指出$\mathcal{M}(X)$是$\mathbb{C}(f)$（@def:fext-finite）的有限扩张，且$f$对$\mathbb{C}$（@def:fext-algebraic）是超越的。因此，$\{ f \}$是$\mathcal{M}(X)$相对于$\mathbb{C}$（@def:aclo-basis）的一个超越基，其超越度为$1$。反之也成立。

::: proposition prop:acrv-transcendence (超越次数为1的域) {lean="none: Mathlib does not build a compact Riemann surface from a function field of transcendence degree 1"}
设$L/\mathbb{C}$是被有限多个元素生成且超越维数为$1$的域扩张。则$L$在$\mathbb{C}$上同构于$\mathcal{M}(X)$，其中$X$是紧黎曼曲面，且在双全纯映射意义下唯一。
:::

::: proof
设$\{ x \}$为一个超越基。则在$\mathbb{C}(x)$上，$L$由有限多个代数元生成，所以$L/\mathbb{C}(x)$是有限扩张。特征为$0$，所以该扩域是可分的，于是由@thm:sepn-primitive-element得到$w$，满足$L = \mathbb{C}(x)(w)$。设$m$为$w$在$\mathbb{C}(x)$上的最小多项式（@def:fext-minimal-polynomial）。与@thm:acrv-primitive的证明一样，$m$在$\mathbb{C}(x)$中等于一个不可约多项式$P \in \mathbb{C}[x, y]$乘以一个因子，并且$L \cong \mathbb{C}(x)[y]/(P)$。由@thm:acrv-equivalence的第2部分，这就是$\mathcal{M}(X_P)$，第1部分给出唯一性。
:::

所以，在双全纯映射意义下，紧黎曼曲面等同于这些域在$\mathbb{C}$上的同构类。对超椭圆曲面，扩张$\mathcal{M}(X)$相对于$\mathbb{C}(x)$的次数为$2$，其伽罗瓦群由$y \mapsto -y$生成。
