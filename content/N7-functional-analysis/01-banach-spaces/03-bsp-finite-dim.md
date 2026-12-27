---
title: 有限维
---

在有限维情况下，范数的选择影响不大。N3 已证明了这一点，本节汇集这些结果，因为全书后续内容经常使用它们。

有限维空间上的所有范数都等价（@prop:nsp-norms-equivalent）：对两个范数，存在常数$a, b > 0$，使得$a \lVert x \rVert \le \lVert x \rVert' \le b \lVert x \rVert$成立。N2 在$\mathbb{R}^n$中证明了这一点。因此，有限维的赋范空间是完备的，任意赋范空间中有限维子空间是闭的，且从有限维空间到另一空间的任一线性映射都是有界的（@cor:nsp-finite-dim）。在$\mathbb{R}^n$中，不等式$\lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1 \le n \lVert x \rVert_\infty$可直接给出这些常数。

::: example ex:bsp-quadratics (二次多项式空间上的两个范数)
设$P_2$为多项式$p(x) = a_0 + a_1 x + a_2 x^2$的空间，配备在$[0, 1]$上的上确界范数$\lVert p \rVert_\infty$和范数$N(p) = \max(|a_0|, |a_1|, |a_2|)$。该空间维数为$3$，因此两个范数等价。此处我们求出最佳常数。对于$x \in [0, 1]$，$|p(x)| \le |a_0| + |a_1| + |a_2| \le 3 N(p)$和$p = 1 + x + x^2$在$x = 1$处取等。对于另一个方向，将系数用在$0$、$\frac12$和$1$处的函数值表示：
$$ a_0 = p(0) , \qquad a_1 = -3 p(0) + 4 p(\tfrac12) - p(1) , \qquad a_2 = 2 p(0) - 4 p(\tfrac12) + 2 p(1) . $$
每个值的绝对值最多为 $\lVert p \rVert_\infty$，因此 $N(p) \le 8 \lVert p \rVert_\infty$。多项式 $q(x) = 1 - 8 x (1 - x) = 1 - 8x + 8x^2$ 在 $0$、$\frac12$、$1$ 处的取值分别为 $1$、$-1$、$1$。由于 $0 \le 8 x (1 - x) \le 2$ 在 $[0, 1]$ 上成立，$\lVert q \rVert_\infty = 1$，而 $N(q) = 8$。所以
$$ \tfrac18 N(p) \le \lVert p \rVert_\infty \le 3 N(p) \quad \text{for all } p \in P_2 , $$
且这两个常数都无法改进。在所有多项式空间中，以$N(p)$表示系数的最大绝对值时，这两个范数不等价。多项式$(1 - x)^n$在$[0, 1]$上的上确界范数为$1$，其最大系数$\binom{n}{\lfloor n/2 \rfloor}$至少为$2^n/(n + 1)$，因为$n + 1$项的$\binom{n}{k}$系数相加得到$2^n$。
:::

在无限维空间中，这些命题均不成立。在$c_{00}$上以上确界范数定义时，线性泛函$f(x) = \sum_k k x_k$具有$f(e_k) = k$和$\lVert e_k \rVert_\infty = 1$，因此它不是有界的。范数$\lVert \cdot \rVert_1$和$\lVert \cdot \rVert_\infty$在$c_{00}$上不等价，因为$x = e_1 + \dots + e_n$具有$\lVert x \rVert_1 = n$和$\lVert x \rVert_\infty = 1$。且$c_{00}$是$c_0$的一个子空间，但它不闭。

## 里斯引理

设 $M$ 是 $X$ 中包含 $M \ne X$ 的闭子空间，且设 $0 < \theta < 1$。Riesz 引理给出一个单位向量 $x$，其到 $M$（@thm:nsp-riesz-lemma）的距离至少为 $\theta$。@fig:bsp-riesz-lemma 在平面中以范数 $\lVert (a, b) \rVert_1 = |a| + |b|$ 和过点 $(2, 1)$ 的直线 $M$ 展示了该引理。从 $(a, b)$ 到 $M$ 的距离是 $|a - 2t| + |b - t|$ 的最小值。这是关于 $t$ 的凸函数，其顶点位于 $t = a/2$ 和 $t = b$，因此距离为 $|a - 2b|/2$。

::: figure fig:bsp-riesz-lemma {fig=n7-bsp-riesz-lemma width=0.5}
单位球面$\lVert (a, b) \rVert_1 = |a| + |b|$与过$(2, 1)$的直线$M$。阴影带包含距离$M$小于$\theta = 0.9$的所有点。球面上的粗弧位于该带之外。单位向量$x = (0, 1)$和$-x$到$M$的距离为$1$。
:::

图中粗线是引理允许的单位向量$\theta = 0.9$。在有限维情况下，单位球是紧致的，因此存在距离恰好为$1$的单位向量，如$x = (0, 1)$所示。在无限维情况下，该引理给出紧致球定理：闭单位球紧致当且仅当维度有限（@cor:nsp-compact-ball）。在$\ell^p$中关于$p < \infty$，这直接成立：$\lVert e_n - e_m \rVert_p = 2^{1/p}$对于$n \ne m$，因此单位向量没有收敛子列。

::: example ex:bsp-hats-ball ($C[0, 1]$中的帽子)
对于$n \ge 1$，设$f_n$为在$[2^{-n}, 2^{1-n}]$之外为$0$、在该区间中点处为$1$，并在每一段上为线性的函数。每个$f_n$都是$C[0, 1]$的单位向量。对于$n \ne m$，两个区间最多仅在端点处相交，且在该端点处两个函数均为$0$，因此$\lVert f_n - f_m \rVert_\infty = 1$。没有子列是柯西列，所以$C[0, 1]$的闭单位球不是紧集。在每个点$x$处，对所有充分大的$n$都有$f_n(x) = 0$。因此在每个点$f_n \to 0$成立，但不成立于范数意义下。
:::

在无限维情况下，该引理对$\theta = 1$可能不成立，如下例所示。

::: example ex:bsp-riesz-sharp (不存在距离为$1$的单位向量)
设$X = \{ f \in C[0, 1] : f(0) = 0 \}$配备上确界范数，设$\varphi(f) = \int_0^1 f$。则$|\varphi(f)| \le \lVert f \rVert_\infty$，因此$\varphi$是有界的，其核$M$是闭子空间且满足$M \ne X$。从$f \in X$到$M$的距离为$|\varphi(f)|$。

1. 对于$m \in M$，$|\varphi(f)| = |\varphi(f - m)| \le \lVert f - m \rVert_\infty$。
2. 设 $h_n(x) = \min(n x, 1)$。则 $h_n \in X$、$\lVert h_n \rVert_\infty = 1$ 和 $\varphi(h_n) = 1 - \frac1{2n}$。函数 $m = f - (\varphi(f)/\varphi(h_n)) \, h_n$ 属于 $M$，且 $\lVert f - m \rVert_\infty = |\varphi(f)|/(1 - \frac1{2n})$。设 $n \to \infty$。

现在设 $f \in X$ 为一个单位向量。由于 $f(0) = 0$，存在一个 $\eta > 0$ 使得 $|f| \le \frac12$ 在 $[0, \eta]$ 上。因此有 $|\varphi(f)| \le \int_0^1 |f| \le 1 - \frac{\eta}2 < 1$。$X$ 的每个单位向量到 $M$ 的距离都小于 $1$。对于每一个 $\theta < 1$，具有 $1 - \frac1{2n} \ge \theta$ 的单位向量 $h_n$ 的距离至少为 $\theta$，正如引理所述。
:::

## 不存在可数的哈默尔基

哈梅尔基将每个向量表示为有限线性组合，且仅有一种方式。在无限维的巴拿赫空间中，哈梅尔基绝不会是可数的（@exr:baire-hamel）。该证明使用博雷尔范畴定理：如果$e_1, e_2, \ldots$是哈梅尔基，则该空间将是$e_1, \dots, e_n$的闭包的可数并集，而每个闭包的内部为空。因此，具有哈梅尔基$(e_n)$的$c_{00}$没有完备范数，巴拿赫空间中实用的基属于另一种类型（@sec:bsp-bases）。

::: check chk:bsp-finite-dim
1. 求出在$\mathbb{R}^n$上的最佳常数$a$、$b$，并满足$a \lVert x \rVert_2 \le \lVert x \rVert_1 \le b \lVert x \rVert_2$。
2. 在平面内，已知$\lVert \cdot \rVert_1$，求$(1, 1)$到过$(2, 1)$的直线$M$的距离。
3. 为何证明$c_{00}$不存在完备范数对$\ell^2$不成立？
:::
