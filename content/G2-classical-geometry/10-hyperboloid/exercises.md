---
title: 练习
---

::: exercise exr:hyb-distance-example {level=1}
把平面中的点$(1, 0)$和$(0, 1)$提升到$\mathbf{H}^2$，并求它们的距离。
:::

::: exercise exr:hyb-vector-type {level=1}
把$(1, 2, 2)$、$(2, 1, 3)$和$(0, 3, 3)$分类为类时、类空和类光。把类时的一个缩放为$\mathbf{H}^2$中的点。
:::

::: exercise exr:hyb-reflection-branch {level=1}
设 $n = (\cosh s, 0, \sinh s)$。证明 $r_n$将 $p(t)$ 映射到 $p(2s - t)$。
:::

::: exercise exr:hyb-lightlike-product {level=2}
设$\ell$和$\ell'$是类光向量，且最后一个坐标为正。证明$\langle \ell, \ell' \rangle \le 0$，等号成立当且仅当$\ell' = a \ell$。
:::

::: exercise exr:hyb-transitive {level=2}
求一个$\mathrm{O}^+(2,1)$中的矩阵，把$e_3$映到$(1, 1, \sqrt{3})$。
:::

::: exercise exr:hyb-translation-distance {level=2}
设$x = (0, \sinh y, \cosh y)$，这是到$B_t$的轴的距离为$y$的点。证明$\cosh d(x, B_t x) = 1 + \cosh^2 y \, (\cosh t - 1)$。哪些点移动得最少？
:::

::: exercise exr:hyb-pythagoras-compare {level=2}
证明双曲直角三角形的边满足$c^2 > a^2 + b^2$。使用函数$f(u) = \ln \cosh \sqrt{u}$，并利用$\tanh(s) / s$递减这一事实。
:::

::: exercise exr:hyb-equilateral {level=2}
求三个角都为$\pi / 4$的等边三角形的边长及其亏量。
:::

::: exercise exr:hyb-two-reflections-type {level=2}
设$m = (1, 0, 0)$。对$n = (\cosh 1, 0, \sinh 1)$、$n = (0, 1, 0)$和$n = (1, 1, 1)$，说出$r_m r_n$的类型及其角度或距离。
:::

::: exercise exr:hyb-solve-sss {level=2 compute=true}
解边长为$1$、$1.5$和$2$的三角形。求其亏量，与同样边长的欧几里得三角形比较，并检验正弦定理。
:::

::: exercise exr:hyb-classification-proof {level=3}
证明@thm:hyb-classification的第2和第3部分。对于平移，说明$A$把其轴的两个端点分别映为自身的倍数。对于抛物型$A$，先证明三个特征值都是$1$。
:::

::: exercise exr:hyb-ultraparallel-distance {level=3}
设$|\langle m, n \rangle| > 1$。证明直线$L_k$（其中$k$是$J(m \times n)$的倍数）垂直于$L_m$和$L_n$，并且它在两条直线上的点距离为$\delta$，满足$\cosh \delta = |\langle m, n \rangle|$。
:::

::: exercise exr:hyb-aaa {level=3}
证明$\cosh c = (\cos \gamma + \cos \alpha \cos \beta) / (\sin \alpha \sin \beta)$。由此推出，两个角相同的双曲三角形全等。
:::

::: exercise exr:hyb-plane-separation {level=3}
设$L_n$为一条直线。证明：端点不在$L_n$上的线段与$L_n$相交，当且仅当$\langle x, n \rangle$在其两端的符号相反。由此推出$\mathbf{H}^2$中的公理B4。
:::

::: exercise exr:hyb-lobachevsky-unit {level=4 source=lobachevsky1840}
证明$\Pi$是从$(0, \infty)$到$(0, \pi / 2)$的递减双射，并且$\tan(\Pi(d_1 + d_2) / 2) = \tan(\Pi(d_1) / 2) \tan(\Pi(d_2) / 2)$。罗巴切夫斯基写下了$\tan(\Pi(x) / 2) = a^{-x}$。当长度单位是我们的单位的$k$时，求$a$。
:::

::: exercise exr:hyb-circle-length {level=4 source=bolyai1832}
曲线$\gamma$在$\mathbf{H}^2$中的长度为$\int \sqrt{\langle \gamma'(t), \gamma'(t) \rangle} \, dt$。证明以$e_3$为圆心、半径为$r$的圆长度为$2 \pi \sinh r$。与$2 \pi r$比较。
:::

::: exercise exr:hyb-stereographic {level=4 source=reynolds1993}
设$\sigma(x) = (x_1, x_2) / (1 + x_3)$，它是$\mathbf{H}^2$从$(0, 0, -1)$到平面$x_3 = 0$上的投影。证明$\sigma$把$\mathbf{H}^2$映到开单位圆盘上，并把每条直线映为一条直径或一段与单位圆正交的圆弧。
:::

## 讨论

- 在物理中，$\mathbf{H}^2$中的一点是观察者的速度，而$B_t$改变观察者。为什么接近光速时速度的合成，看起来像在$\mathbf{H}^2$中相加距离？
- 从$\mathbf{H}^2$到平面圆盘的每个映射都会使某些东西变形。本章中哪些映射保持直线？哪些保持角？与地球的地图比较。
