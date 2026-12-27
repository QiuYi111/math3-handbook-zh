---
title: 解析延拓、伽马函数与 zeta 函数
---

幂级数在其收敛圆盘上定义一个全纯函数，而这个级数往往不能说明圆盘外的函数性质。几何级数$\sum z^n$仅在$|z| < 1$时收敛，但它的和$\frac{1}{1 - z}$在$\mathbb{C} \setminus \{1\}$上是全纯的。恒等定理说明，对给定区域，这样的延拓至多有一个。本章把这一想法精确化，并把它用于数论与分析中的两个函数。

第一个函数是 N1 的伽马函数。欧拉积分只在$\operatorname{Re} z > 0$上定义它，递推关系$\Gamma(z + 1) = z \Gamma(z)$把它延拓到除整数$0, -1, -2, \dots$外的整个平面。第二个是 zeta 函数$\zeta(s) = \sum n^{-s}$，它只在$\operatorname{Re} s > 1$时收敛。黎曼把它延拓到$\mathbb{C} \setminus \{1\}$，并发现了$s$与$1 - s$之间的对称性。延拓后的函数的零点控制素数的分布。@fig:gz-opening显示了直线$\operatorname{Re} s = \frac12$上的$|\zeta|$，到目前为止找到的零点都在这条直线上。

::: figure fig:gz-opening {fig=n5-gz-opening width=0.75}
$|\zeta(\frac12 + it)|$（其中$0 \le t \le 40$）的模长。它在$t = 0$处的值为$1.4604$，在$t = 35.4$附近达到约$2.94$。它在区间内的六个点处为零，依次是$14.1347$、$21.0220$、$25.0109$、$30.4249$、$32.9351$和$37.5862$。这些是$\zeta$在上半平面的前几个零点。
:::

前三节讲沿路径的延拓、单值性定理和不能延拓的级数。两节讲伽马函数，最后三节讲 zeta 函数与素数。

本章的程序用 Lanczos 逼近在复平面上计算$\Gamma$，用加速交错级数计算$\zeta$。再借助它们找出@fig:gz-opening的零点。

## 目标

学完本章后，你可以：

- 定义函数元素、沿路径的延拓和单值性定理，并沿给定路径延拓$\sqrt z$和$\log z$；
- 证明：具有大间隔的级数无法在其收敛圆之外继续延伸；
- 将伽马函数延拓至$\mathbb{C}$减去整数$n \le 0$，并求其极点与留数；
- 证明$\Gamma$的乘积公式、反射公式和倍角公式，并计算 beta 积分；
- 证明$\zeta$的欧拉乘积，把$\zeta$延拓到$\mathbb{C} \setminus \{1\}$，陈述函数方程，并计算$\zeta(-n)$；
- 证明$\zeta$在直线$\operatorname{Re} s = 1$上没有零点，并陈述素数定理和黎曼猜想。

## 先决条件

从 N1 中你需要伽马函数与欧拉常数（@def:gamma-function、@prop:gamma-factorial、@cor:euler-constant）、广义积分（@def:improper-integral）、高斯积分（@thm:gaussian-integral）以及斯特林公式（@thm:stirling）。从 N3 中你需要 M 判别法（@prop:nsp-m-test）。从第2章中你需要收敛圆盘和对数的分支（@thm:cps-cauchy-hadamard、@def:cps-branch-log、@def:cps-power）。从第3章中你需要同伦与单连通区域（@def:cint-homotopy、@thm:cint-simply-connected）。从第4章中你需要恒等定理（@thm:cif-identity）、魏尔斯特拉斯极限定理（@thm:cif-weierstrass）与全纯积分（@prop:cif-integral-holomorphic）。从第5、6章中你需要极点、伯努利数与留数和（@def:laur-pole、@prop:laur-bernoulli、@prop:res-keyhole、@prop:res-basel）。
