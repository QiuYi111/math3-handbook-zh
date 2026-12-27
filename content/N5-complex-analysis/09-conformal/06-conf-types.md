---
title: 不动点与类型
---

莫比乌斯变换由三个点的像唯一确定，而恒等变换是唯一有三个不动点的变换。因此，其他每个莫比乌斯变换在$\hat{\mathbb{C}}$中有一个或两个不动点，不动点决定了该变换的形态。

## 不动点

设 $T(z) = \frac{az + b}{cz + d}$，其中 $ad - bc = 1$，且 $T$ 不是恒等变换。点 $z \in \mathbb{C}$ 是不动点，当且仅当 $cz^2 + (d - a) z - b = 0$。若 $c \ne 0$，则此二次方程的解为
$$ z = \frac{a - d \pm \sqrt{(a + d)^2 - 4}}{2c} , $$ {#eq:conf-fixed-points}
且$\infty$不是不动点。若$c = 0$，则$\infty$是不动点；当$a \ne d$时，$T(z) = \frac{a}{d} z + \frac{b}{d}$还有一个不动点。在两种情形下，当$(a + d)^2 = 4$时，$T$恰有一个不动点，否则有两个不动点。数$\tau = a + d$是矩阵的迹。它在相差符号的意义下确定，因此$\tau^2$只依赖于$T$。

## 标准型

若$T$在$\mathbb{C}$中有两个不动点$p$和$q$，令$S(z) = \frac{z - p}{z - q}$，它将$p$映到$0$，将$q$映到$\infty$。则$S \circ T \circ S^{-1}$固定$0$和$\infty$，因此它是具有$k \ne 0$、$k \ne 1$的映射$w \mapsto k w$。用$T$表示即
$$ \frac{T(z) - p}{T(z) - q} = k \, \frac{z - p}{z - q} . $$ {#eq:conf-normal-two}
数$k$是$T$在$p$处的乘子。若$T$只有一个不动点$p \in \mathbb{C}$，令$S(z) = \frac{1}{z - p}$。则$S \circ T \circ S^{-1}$只固定$\infty$，因此它是满足$\beta \ne 0$的平移$w \mapsto w + \beta$，并且
$$ \frac{1}{T(z) - p} = \frac{1}{z - p} + \beta . $$ {#eq:conf-normal-one}
当不动点为$\infty$时，我们用$S(z) = z - p$代替这些映射。

迹可以不通过不动点来求乘子。映射$w \mapsto k w$的矩阵为$\operatorname{diag}(\sqrt k, 1/\sqrt k)$，其行列式为$1$。共轭不改变矩阵的迹，所以
$$ \tau^2 = \Big( \sqrt k + \frac{1}{\sqrt k} \Big)^2 = k + 2 + \frac1k . $$ {#eq:conf-trace-multiplier}
这个关于$k$的方程的两个解是$k$和$\frac1k$，即$p$处和$q$处的乘子。

::: theorem thm:conf-types (莫比乌斯变换的类型) {lean="none: Mathlib has the types of matrices but not the normal forms up to conjugation"}
设$T$为一个非恒等的莫比乌斯变换，其矩阵的行列式为$1$，迹为$\tau$。则$T$恰好属于以下类型之一。

1. 抛物型：$\tau^2 = 4$。则$T$有一个不动点，且与平移共轭。
2. 椭圆型：$\tau^2$为实数且$0 \le \tau^2 < 4$。则乘子为$k = e^{i\alpha}$，其中$0 < \alpha < 2\pi$，且$T$与一个旋转共轭。
3. 双曲型：$\tau^2$为实数且$\tau^2 > 4$。则乘子$k$为实数且为正，且$T$与一个伸缩变换共轭。
4. 斜航型：$\tau^2$不在$[0, \infty)$中。则$|k| \ne 1$，且$k$不是正数，且$T$与一个旋转和一个伸缩的复合共轭。
:::

::: proof
第 1 部分是上面不动点的个数。否则，由@eq:conf-trace-multiplier，$t = k + \frac{1}{k} = \tau^2 - 2$和$k, \frac1k$是$k^2 - t k + 1 = 0$的根。若$t = 2\cos\alpha$，其中$0 < \alpha < 2\pi$，则根为$e^{\pm i\alpha}$。这涵盖了$[-2, 2)$中的实$t$，即$\tau^2 \in [0, 4)$。若$t > 2$为实数，则根为正，且不等于$1$。反之，若$|k| = 1$，则$t = 2 \operatorname{Re} k$属于$[-2, 2]$；若$k > 0$，则$t \ge 2$。因此，在其余情形下，即$t$不是实数或$t < -2$，乘子满足$|k| \ne 1$，并且不是正数。
:::

有些书把所有满足$|k| \ne 1$的变换都称为斜航型，于是双曲型变换是一种特殊的斜航型变换。对实矩阵，$\tau^2$是实数且非负，因此$\mathbb{H}$的自同构从来不是斜航型。

## 迭代

由标准型可以算出迭代$T^n = T \circ \dots \circ T$。由@eq:conf-normal-two，$S \circ T^n \circ S^{-1}$为$w \mapsto k^n w$。若$|k| < 1$，则对每个$w \ne \infty$都有$k^n w \to 0$，因此对每个$z \ne q$都有$T^n(z) \to p$。点$p$是吸引的，点$q$是排斥的。若$|k| = 1$，则点在使$|S(z)|$为常数的圆上运动，这些圆就是$p$和$q$的阿波罗尼斯圆。由@eq:conf-normal-one，抛物型变换对每个$z$都有$T^n(z) \to p$，但更慢，像$\frac{1}{n\beta}$那样。

@fig:conf-types展示了一个椭圆型变换和一个双曲型变换的轨道，不动点为$\pm 1$。在椭圆型情形下，每条轨道都停留在一个以某个不动点为圆心的圆上。在双曲型情形下，每条轨道沿着经过两个不动点的圆弧，从$-1$走向$1$。

::: figure fig:conf-types {fig=n5-conf-types width=0.66 panels=2}
(a) 不动点为$1$和$-1$、乘子为$e^{i\pi/6}$的椭圆型变换。$0.4$、$1.8$和$-1.8$的轨道周期为$12$，且位于圆$|z - 1| = \lambda |z + 1|$上，其中$\lambda = \frac37, \frac27, \frac72$。(b) 具有相同不动点、在$1$处乘子为$k = \frac23$的双曲型变换。$-0.95 \pm 0.4i$和$-0.9 \pm 1.2i$的轨道沿着经过$\pm 1$的圆向$1$移动。
:::

::: check chk:conf-types
1. 求$z \mapsto \frac{1}{z}$和$z \mapsto -\frac{1}{z}$的不动点和类型。
2. 求$z \mapsto \frac{z}{z + 1}$的类型，并计算它的第$n$次迭代。
3. 求$z \mapsto 2iz + 1$的类型。
:::
