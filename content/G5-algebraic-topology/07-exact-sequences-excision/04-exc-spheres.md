---
title: 球体
---

割补定理借助悬垂一次性给出了所有球面的同调。借助它，第2章关于圆盘和平面的结果推广到所有维数。不存在从$D^n$到其边界的收缩。从$D^n$到自身的每个映射都有不动点，而且当$m \ne n$时$\mathbb{R}^m$不同胚于$\mathbb{R}^n$。

## 悬垂

回顾第1章中的锥$C X = (X \times I) / (X \times \{ 1 \})$与悬垂$S X$（@prop:htpy-cone-contractible，@prop:htpy-suspension-sphere）。我们把$X$看作锥的底面$X \times \{ 0 \}$。

::: proposition prop:exc-suspension (悬挂在同调上发生改变) {lean="none: Mathlib has no suspension of a space"}
对每个非空空间$X$和每个$k$，有$\tilde{H}_{k+1}(S X) \cong \tilde{H}_k(X)$。
:::

::: proof
对（$(C X, X)$）是良对。设$V$是$X \times [0, \frac{1}{2}]$的像，并沿$((x, s), t) \mapsto (x, (1 - t) s)$把它形变收缩到$X$上。把$X \times \{ 1 \}$压缩成一点，再在$X \times I$中压缩$X \times \{ 0 \}$，与同时压缩两者相同，因为商映射的复合仍是商映射。因此$C X / X$同胚于$S X$，其中$[0, 1]$代替了$[-1, 1]$。由@prop:exc-good-pair-quotient可知$H_{k+1}(C X, X) \cong \tilde{H}_{k+1}(S X)$。锥是可缩的，所以对所有$n$有$\tilde{H}_n(C X) = 0$（@cor:shom-contractible）。于是对（@prop:exc-pair-sequence）的约化序列为
$$ 0 \to H_{k+1}(C X, X) \xrightarrow{\partial} \tilde{H}_k(X) \to 0 , $$
所以$\partial$是一个同构。
:::

::: theorem thm:exc-spheres (球面的同调) {lean="none: the proof needs excision, which Mathlib does not have"}
对$n \ge 0$，有$\tilde{H}_k(S^n) \cong \mathbb{Z}$（当$k = n$时），而当$k \ne n$时$\tilde{H}_k(S^n) = 0$。
:::

::: proof
对$n$进行归纳。球面$S^0$是两点，所以$H_0(S^0) \cong \mathbb{Z}^2$，其他群为$0$（@thm:shom-h0，@thm:shom-point）。约化群$\tilde{H}_0(S^0)$是增广映射$\mathbb{Z}^2 \to \mathbb{Z}$的核，即$\mathbb{Z}$。对$n \ge 1$，由@prop:htpy-suspension-sphere得$S^n \cong S(S^{n-1})$，再由@prop:exc-suspension得$\tilde{H}_k(S^n) \cong \tilde{H}_{k-1}(S^{n-1})$。
:::

不用约化形式时，当$n \ge 1$时$H_0(S^n) \cong H_n(S^n) \cong \mathbb{Z}$，其他群为$0$。所以当$m \ne n$时$S^m$与$S^n$不同伦等价（@thm:shom-homotopy-invariance）。球面$S^n$是商空间$\Delta^n / \partial \Delta^n$。设$\Delta^n \to S^n$把$\partial \Delta^n$压成一点$s_0$，并在其余部分是一一对应的。它是$(S^n, s_0)$的相对圈，由@lem:exc-simplex-pair和@prop:exc-good-pair-quotient可知它的类生成$H_n(S^n, s_0)$。对$n \ge 1$，该群是$H_n(S^n)$。第8章用这个生成元来定义映射$S^n \to S^n$的度。

## 不动点定理

::: corollary cor:exc-brouwer (布劳威尔不动点定理) {lean="none: the proof needs the homology of spheres, which this library has not stated yet"}
设 $n \ge 1$。

1. 不存在收缩映射$r \colon D^n \to S^{n-1}$。
2. 每张地图$f \colon D^n \to D^n$都有一个不动点。
:::

::: proof
1. 设$i \colon S^{n-1} \to D^n$为包含映射，并假设$r i = \mathrm{id}$。则$\tilde{H}_{n-1}(S^{n-1})$的恒等映射是$r_* i_*$，它可以分解通过$\tilde{H}_{n-1}(D^n) = 0$。但由@thm:exc-spheres知$\tilde{H}_{n-1}(S^{n-1}) \cong \mathbb{Z}$，所以这是不可能的。
2. 假设对所有$x$，$f(x) \ne x$成立。设$r(x)$为从$f(x)$经过$x$的射线离开圆盘的点。在@thm:fgrp-brouwer的证明中，$r$的公式与维数无关。它表明$r \colon D^n \to S^{n-1}$连续，且对$x \in S^{n-1}$有$r(x) = x$。这与第1部分矛盾。
:::

当$n = 1$时，第2部分就是介值定理；当$n = 2$时，第2部分是@thm:fgrp-brouwer。该定理对每个与$D^n$同胚的空间都成立，例如立方体，或具有内点的紧凸集。

## 维数不变性

N3 第6章表明$\mathbb{R}$与$\mathbb{R}^2$不同胚，因为$\mathbb{R}$去掉一点后不连通。但它把$\mathbb{R}^2$与$\mathbb{R}^3$留给代数拓扑。同调完成了这个论证：它能“看见”围绕$\mathbb{R}^n$中一点的球面$S^{n-1}$。

::: corollary cor:exc-invariance-dimension (维数不变性) {lean="none: the proof needs the homology of spheres, which this library has not stated yet"}
设$U \subseteq \mathbb{R}^m$和$V \subseteq \mathbb{R}^n$为非空开集。若$U$与$V$是同胚的，则$m = n$。特别地，$\mathbb{R}^m$与$\mathbb{R}^n$在$m \ne n$下不互为同胚。
:::

::: proof
若$m = 0$，则$U$是一个点；而一个点只有在$n = 0$时，才是$\mathbb{R}^n$中的开集。因此设$m, n \ge 1$，并设$x \in U$。闭集$\mathbb{R}^m \setminus U$位于开集$\mathbb{R}^m \setminus \{ x \}$中，将其挖去可得$H_k(U, U \setminus x) \cong H_k(\mathbb{R}^m, \mathbb{R}^m \setminus x)$。空间$\mathbb{R}^m$是可缩的，$\mathbb{R}^m \setminus x$与$S^{m-1}$同伦等价（@prop:htpy-punctured-space）。因此，约化同调对序列给出
$$ H_k(U, U \setminus x) \cong \tilde{H}_{k-1}(S^{m-1}) , $$ {#eq:exc-local-euclidean}
这是$\mathbb{Z}$当且仅当$k = m$，否则为$0$，由@thm:exc-spheres得出。一个同胚$h \colon U \to V$是配对的同胚$(U, U \setminus x) \to (V, V \setminus h(x))$，因此它在所有$H_k$上诱导同构。该群在度$m$时为$\mathbb{Z}$（对应于$U$），在度$n$时为$V$，所以$m = n$。
:::

@eq:exc-local-euclidean中的群是局部不变量：它仅依赖于$x$的一个邻域。第7.6节给出了它的名称，并将其用于流形。

::: check chk:exc-spheres
1. 计算 $H_k(S^1 \times \mathbb{R}^5)$ 对所有 $k$ 的值。
2. 设$X$是收缩的。对所有$k$计算$\tilde{H}_k(S X)$。
3. 每个将开单位圆盘$\{ x \in \mathbb{R}^2 : |x| < 1 \}$映射到自身的映射都有不动点吗？
:::
