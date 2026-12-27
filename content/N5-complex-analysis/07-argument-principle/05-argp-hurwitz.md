---
title: 赫尔维茨定理
---

由@thm:cif-weierstrass知，全纯函数的局部一致极限是全纯函数。赫尔维茨定理补充说：极限函数的零点是那些函数零点的极限。没有零点的函数，其极限也没有零点，除非该极限为$0$。单叶函数的极限仍是单叶的，除非该极限为常数。

## 定理

::: theorem thm:argp-hurwitz (赫尔维茨定理) {lean="none: this library has only the case without zeros, not the count of the zeros"}
设$U$是一个区域，$f_n$在$U$上全纯，且$f_n \to f$在$U$上局部一致成立（@def:cif-locally-uniform）。假设$f$不恒等于$0$。

1. 若$\bar D(a, r) \subseteq U$与$f$在$C(a, r)$上无零点，则存在$N$，使得对$n \ge N$，函数$f_n$与$f$在$D(a, r)$内的零点个数相同（计重数）。
2. 如果没有任何一个$f_n$在$U$中为零，那么$f$在$U$中就没有零。
:::

::: proof
第一部分。由@thm:cif-weierstrass知，极限$f$是全纯的。圆是紧集，且$|f|$在圆上连续且为正，因此$\delta = \min_{C(a, r)} |f| > 0$。收敛在圆上是一致的，所以存在$N$，使$|f_n(z) - f(z)| < \delta \le |f(z)|$对$z \in C(a, r)$和$n \ge N$都成立。由@thm:argp-rouche知，$f_n$和$f$在$D(a, r)$内的零点个数相同。

第二部分 假设 $f(a) = 0$。由于 $f$在区域 $U$上不是恒等于 $0$，其零点是孤立的（@prop:cif-zeros-isolated），因此存在 $r > 0$，满足 $\bar D(a, r) \subseteq U$，且在 $\bar D(a, r)$ 上除了 $a$ 外没有 $f$ 的零点。由第一部分可知，当 $n$ 足够大时，$f_n$ 在 $D(a, r)$ 内有一个零点，矛盾。
:::

我们称@thm:argp-hurwitz为**赫尔维茨定理**。第一部分对很小的$r$说明：$f_n$的零点收敛到$f$的零点，并且$f$的每个零点都会吸引与它的阶数相同个数的$f_n$的零点。

::: example ex:argp-hurwitz-examples (需要假设条件)
函数$f_n(z) = z^2 + 1/n$有两个简单的零点$\pm i/\sqrt n$，并收敛到$z^2$，该点在$0$处有阶数为$2$的零点。函数$f_n$的两个零点都趋近于$0$，正如第1部分所述。函数$f_n(z) = e^{z}/n$没有零点且收敛到$0$，因此第2部分中的例外$f = 0$是必要的。在实轴上，该定理不成立：函数$x^2 + 1/n$没有实零点，而它的极限$x^2$却有一个实零点。
:::

## 单叶函数的极限

::: corollary cor:argp-univalent-limits (单叶函数的极限) {lean="none: needs the theorem of Hurwitz on a region without one point and the connectedness of that region, which Mathlib does not have"}
设$U$为一个区域，设$f_n$在$U$上单叶，且在$U$上局部一致地满足$f_n \to f$。则$f$是单叶或常数。
:::

::: proof
假设$f$不是常数，且满足$f(z_1) = f(z_2)$与$z_1 \ne z_2$。函数$g_n = f_n - f_n(z_1)$在局部上一致收敛于$g = f - f(z_1)$，该函数并非恒为$0$，且在$z_2$处为零。选取$r < |z_2 - z_1|$满足$\bar D(z_2, r) \subseteq U$，且在$C(z_2, r)$上无$g$的零点。由@thm:argp-hurwitz知，$g_n$在$D(z_2, r)$内对大的$n$有零点$w_n$。于是得到$f_n(w_n) = f_n(z_1)$和$w_n \ne z_1$，这与$f_n$的单射性矛盾。
:::

常数情形确实会发生：$f_n(z) = z/n$在$\mathbb{C}$上单叶，且收敛到$0$。第10章利用@cor:argp-univalent-limits说明：把区域映入单位圆盘的单叶映射，其极限仍是单叶映射。这一步使黎曼映射定理得以成立。

## 指数级数的部分和

设 $s_n(z) = \sum_{k = 0}^{n} z^k/k!$。由代数基本定理，$s_n$有 $n$个零点。部分和在每个圆盘上一致收敛到 $e^{z}$，且 $e^{z}$无零点。固定 $R > 0$，并应用 @thm:argp-hurwitz的第一部分于 $D(0, R)$：当 $n$足够大时，$s_n$在 $D(0, R)$内无零点。因此，$s_n$的零点趋于无穷远。

他们以速率$n$趋于无穷。写出$s_n$的零点为$n z$。1924年，斯捷尔戈证明了点$z$聚集在曲线上。
$$ |z e^{1 - z}| = 1 , \qquad |z| \le 1 , $$ {#eq:argp-szego}
且这条曲线上的每一个点都是这样的极限。@fig:argp-szego展示了$n$取三个值时的缩放零点。

::: figure fig:argp-szego {fig=n5-argp-szego width=0.55}
$s_n(nz)$的零点对于$n = 10$、$20$和$40$，以及曲线$|z e^{1 - z}| = 1$、$|z| \le 1$。缩放后的零点位于曲线之外，随着$n$增大而逐渐靠近该曲线：对于$n = 10$，零点在$0.18$之内；对于$n = 40$，零点在$0.1$之内。
:::

一个启发式解释了这条曲线。对于$|z| < 1$，$s_n(nz)$等于$e^{nz}$减去一项大小为$(nz)^n/n!$的尾部。根据斯蒂尔公式，尾部与$|e^{nz}|$的比值约为$|z e^{1 - z}|^n$，因此两者仅在$|z e^{1 - z}|$接近$1$时才能抵消。@exr:argp-szego使这一结论精确化。

::: check chk:argp-hurwitz
1. 证明$f_n(z) = \cos(z/n)$在$D(0, R)$中对于$n > 2R/\pi$没有零点，并用@thm:argp-hurwitz加以解释。
2. 设$f_n(z) = z^3 - 3z/n$在$\mathbb{D}$上。求$f_n$及极限的零点，并在$D(0, 1/2)$上验证@thm:argp-hurwitz的第一部分。
3. $f_n(z) = z + z^2/n$、$n \ge 2$ 在 $\mathbb{D}$ 上的极限函数是单叶函数吗？
:::
