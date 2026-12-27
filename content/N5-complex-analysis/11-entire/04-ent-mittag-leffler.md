---
title: Mittag-Leffler 定理
---

魏尔斯特拉斯定理规定零点。对于极点的同类问题，则要求一个亚纯函数，它具有给定的极点和主部。答案形式相同：把各主部相加，每一项加上一个多项式，使级数收敛。

## 给定主部

点$b$处的主部是一个有限和$\sum_{k=1}^{m} c_k (z - b)^{-k}$，它是关于$\frac{1}{z - b}$的多项式，且不含常数项。

::: theorem thm:ent-mittag-leffler (Mittag-Leffler 定理) {lean="none: the theorem of Mittag-Leffler for meromorphic functions is not in Mathlib; the proof is long"}
设$b_1, b_2, \dots$为互异的点，且$|b_n| \to \infty$，对每个$n$，设$h_n(z)$为在$b_n$处的主部。则存在多项式$q_n$，使得
$$ f(z) = \sum_{n=1}^{\infty} \big( h_n(z) - q_n(z) \big) $$ {#eq:ent-mittag-leffler}
它在$\mathbb{C}$上局部一致收敛，除去点$b_n$。函数$f$在$\mathbb{C}$上是亚纯函数，极点就是点$b_n$，在$b_n$处的主部是$h_n$。在$\mathbb{C}$上具有这些极点和主部的每个亚纯函数都是$f + \varphi$，其中$\varphi$是整函数。
:::

::: proof
若某个$b_n$为$0$，就取$q_n = 0$。对于$b_n \ne 0$，函数$h_n$在圆盘$D(0, |b_n|)$上全纯，所以它在$0$处的泰勒级数在较小的圆盘$|z| \le |b_n|/2$（@thm:cif-analytic）上一致收敛。取这个级数的部分和$q_n$，使得
$$ |h_n(z) - q_n(z)| \le 2^{-n} \qquad \text{for } |z| \le |b_n|/2 . $$
固定$r > 0$。只有有限个$n$满足$|b_n| < 2r$。对于其余的$n$，级数@eq:ent-mittag-leffler的各项在$D(0, 2r)$上全纯，并且在$|z| \le r$上被$2^{-n}$所界。由 M 判别法，其和在$|z| \le r$上一致收敛；由@thm:cif-weierstrass知，它在$D(0, r)$上全纯。满足$|b_n| < 2r$的有限多项是亚纯的，而$h_n - q_n$在$b_n$处有主部$h_n$，并且没有其他极点。因此函数$f$在$D(0, r)$上是亚纯的，具有给定的极点和主部。由于$r$是任意的，这对$\mathbb{C}$成立。

若$F$是另一个这样的函数，则$F - f$在每个$b_n$处的主部为$0$。所以它的奇点都是可去的，并且它可以延拓成一个整函数$\varphi$。
:::

**Mittag-Leffler 定理**是魏尔斯特拉斯定理的加法对应。多项式$q_n$起的作用相当于基本因子中的指数项。若对每个$r$都有$\sum_n \sup_{|z| \le r} |h_n(z)| < \infty$，则不需要修正，取$q_n = 0$即可。

@fig:ent-mittag-leffler展示了需要修正的最简单情况：在每个正整数处有一个单极点，留数为$1$。求和$\sum_{n \ge 1} \frac{1}{z - n}$在每一个$z$处发散，因为其各项接近$-\frac{1}{n}$。$\frac{1}{z - n}$在$0$处的泰勒展开的第一项是常数$-\frac{1}{n}$，加上$q_n = -\frac{1}{n}$后，各项变为
$$ \frac{1}{z - n} + \frac{1}{n} = \frac{z}{n (z - n)} , $$
这些值在$|z| \le r$上最多为$\frac{2r}{n^2}$，持续$n \ge 2r$。

::: figure fig:ent-mittag-leffler {fig=n5-ent-mittag-leffler width=0.84 panels=2}
(a) 函数$f(x) = \sum_{n \ge 1} \big( \frac{1}{x - n} + \frac{1}{n} \big)$在$-1 < x < 4.6$上的图像，极点在$1$、$2$、$3$和$4$处（虚线），且$f(0) = 0$。(b) 取$N = 1, \dots, 40$项时$x = 0.3$处的部分和，不含$\frac{1}{n}$项（空心点）和含这些项（实心点）。前者按$-\log N$衰减，后者稳定于$f(0.3) = -0.643$。
:::

## 两个级数

@eq:ent-cotangent的余切函数具有这种形式，其极点位于所有整数上，主部为$\frac{1}{z - n}$：
$$ \pi \cot \pi z = \frac{1}{z} + \sum_{n \ne 0} \Big( \frac{1}{z - n} + \frac{1}{n} \Big) . $$
将$n$与$-n$合并可抵消修正项，再次得到@eq:ent-cotangent。平方项无需修正。

::: example ex:ent-sine-squares (正弦的倒数的平方)
对于$z \in \mathbb{C} \setminus \mathbb{Z}$，
$$ \frac{\pi^2}{\sin^2 \pi z} = \sum_{n \in \mathbb{Z}} \frac{1}{(z - n)^2} . $$ {#eq:ent-sine-squares}
@prop:ent-cotangent的证明取自第6章。这里给出第二种证明，用的是识别大多数这类级数的常用方法。令$g$为左边减去右边的差。右边在$\mathbb{Z}$之外局部一致收敛，与$\sum 1/n^2$比较即可得出。

首先，$g$是整函数。两边都有周期$1$。在$0$处，级数@eq:res-cot-series给出$\pi \cot \pi z = \frac{1}{z} - \frac{\pi^2}{3} z + \cdots$。由于$\pi \cot \pi z$的导数是$-\pi^2/\sin^2 \pi z$，左边是$\frac{1}{z^2} + \frac{\pi^2}{3} + \cdots$，其主部为$\frac{1}{z^2}$。右边也有相同的主部。由周期性可知，该性质在每个整数处都成立，因此$g$的所有奇点都是可去奇点。

其次，$g$有界。设$z = x + iy$，其中$0 \le x \le 1$。则$|\sin \pi z|^2 = \sin^2 \pi x + \sinh^2 \pi y$，因此当$|y| \to \infty$时左边趋于$0$。对$n \ne 0$，右边下标为$n$的项至多为$\frac{1}{(|n| - 1)^2 + y^2}$；对$n = 0$，该点至多为$\frac{1}{y^2}$。所以右边也趋于$0$。因此$g$在带状区域$0 \le x \le 1$上对$|y| \ge 1$有界；在$|y| \le 1$的紧致部分上，由连续性也有界。由周期性，$g$在$\mathbb{C}$上有界。

由刘维尔定理，$g$是常数，而$y \to \infty$时的极限表明这个常数是$0$。
:::

## 整函数的商

$\mathbb{C}$上的亚纯函数可以有无穷多个极点，比如$\pi \cot \pi z$。它仍是两个整函数的商。

::: theorem thm:ent-quotient (亚纯函数是商) {lean="none: rests on thm:ent-weierstrass"}
设$f$在$\mathbb{C}$上是亚纯函数。则$f = g/h$，其中$g$和$h$都是整函数，且$h$可选取为：其零点恰在$f$的极点处，阶数与极点相同。
:::

::: proof
$f$的极点在$\mathbb{C}$中没有聚点，所以每个圆盘内只有有限个极点，可列为$b_n$，其中$|b_n| \to \infty$。由@thm:ent-weierstrass，存在整函数$h$，其零点为$b_n$，阶数与极点相同。则$g = fh$在$b_n$之外全纯。在$b_n$处，$f$的$k$阶极点与$h$的$k$阶零点相消，所以$g$的奇点是可去的。因此$g$是整函数，且$f = g/h$。
:::

这一结论对任何区域也成立，只需把整函数换成该区域上的全纯函数（@exr:ent-quotient-region）。对于$f = \pi \cot \pi z$，可取$h = \sin \pi z$和$g = \pi \cos \pi z$。

::: check chk:ent-mittag-leffler
1. 在$\mathbb{C}$上给出一个亚纯函数，它在每个整数$n \ge 1$处有二阶极点，主部为$\frac{1}{(z - n)^2}$，且没有其他极点。
2. 为什么$\frac{1}{z - n}$这些项在$n \ge 1$时需要修正，而$\frac{1}{(z - n)^2}$这些项不需要？
3. 将$\tan z$表示为两个整函数的商，并列出它的极点。
:::
