---
title: 本章小结
---

- 余质量是简单单位 $m$-向量上的最大值，质量范数是它的对偶（@def:curr-comass）。
- 流是作用在微分形式上的连续线性泛函，满足 $\partial T(\omega) = T(d\omega)$（@def:curr-current）。质量是下半连续的（@eq:curr-lsc）。质量有限的流是带有 $m$-向量场的测度（@prop:curr-finite-mass）。
- 从$f$到$g$的同伦给出$g_\# T - f_\# T = \partial Q + R$（@thm:curr-homotopy）。一个锥体可以填充无边界电流，且有$\mathbf{M} \le \frac{R}{m+1} \mathbf{M}(T)$（@cor:curr-cone）。
- 正规电流具有利普希茨像（@prop:curr-lipschitz-image）。在最高维时，它们是有界变差函数（@thm:curr-top-dimension）；若没有边界，则为常数（@cor:curr-constancy）。
- 可求长电流具有整数重数，整数电流的边界也可求长（@def:curr-integral）。
- 各切片的质量满足$\int \mathbf{M}(\langle T, f, r \rangle) \, dr \le L \, \mathbf{M}(T)$（@thm:curr-slicing）。几乎每个切片都是整数电流（@prop:curr-integral-slices）。
- 平坦范数允许把电流拆成一个填充和一个剩余（@def:curr-flat-norm）。在余维数$1$时，无边界整数电流是嵌套集合的边界之和（@thm:curr-codim-one）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{D}^m(U)$, $\mathcal{D}_m(U)$ | 在$U$中的具有紧支集的$m$-形式，以及在$U$上的$m$-电流 | @sec:curr-currents |
| $\lVert \varphi \rVert$, $\lVert \xi \rVert$ | $m$-余量的$\varphi$的共质量，以及$m$向量$\xi$的质量范数 | @sec:curr-comass |
| $\partial T$ | 电流的边界 $T$ | @sec:curr-currents |
| $[\![M]\!]$ | 有向曲面的积分电流 $M$ | @sec:curr-currents |
| $\mathbf{M}(T)$, $\lVert T \rVert$ | $T$的质量，及其质量测度 | @sec:curr-currents |
| $T \llcorner h$ | $T$ 在函数或形式 $h$ 下的限制 | @sec:curr-currents |
| $f_\# T$ | 映射$f$下$T$的像 | @sec:curr-pushforward |
| $\langle T, f, r \rangle$ | $T$被$f$在$r$处切出的切片 | @sec:curr-slicing |
| $\mathbf{F}(T)$, $\mathbf{F}_{\mathbb{Z}}(T)$ | $T$的平坦范数，以及积分电流的相同情形 | @sec:curr-flat-norm |
