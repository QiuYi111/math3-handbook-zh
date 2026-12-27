---
title: 一个无法有界的算子
---

直线上的粒子有波函数$f \in L^2(\mathbb{R})$，且$\lVert f \rVert_2 = 1$。它的位置是算子$Q$，动量是算子$P$，定义如下：
$$ (Q f)(x) = x f(x) , \qquad (P f)(x) = -i f'(x) . $$ {#eq:ubd-position-momentum}
两个公式都不是对每个$f \in L^2(\mathbb{R})$都有意义。它们在施瓦茨空间$\mathcal{S}(\mathbb{R})$（@def:ftr-schwartz）上都有意义，并把该空间映到自身。由@prop:ftr-schwartz-dense，该空间在$L^2(\mathbb{R})$中稠密。

对于$f \in \mathcal{S}(\mathbb{R})$，乘积法则给出$P Q f = -i (x f)' = -i f - i x f'$和$Q P f = -i x f'$。所以
$$ (PQ - QP) f = -i f \qquad \text{for every } f \in \mathcal{S}(\mathbb{R}) . $$ {#eq:ubd-ccr}
这就是海森堡对易关系，取$\hbar = 1$的单位。

## 一个初等障碍：迹

在有限维情况下，这种关系是不可能成立的，原因很简单。如果$P$和$Q$是$m \times m$矩阵，则$\operatorname{tr}(PQ) = \operatorname{tr}(QP)$，所以$\operatorname{tr}(PQ - QP) = 0$，而$\operatorname{tr}(-iI) = -im$。

::: example ex:ubd-truncation
设$B$为$m \times m$矩阵，其中$B_{k+1, k} = \sqrt{k}$对$k = 1, \dots, m-1$成立，其余元素为$0$，并设
$$ Q_m = \tfrac{1}{\sqrt 2} (B + B^T) , \qquad P_m = \tfrac{i}{\sqrt 2} (B - B^T) . $$
这些是$Q$和$P$在由前$m$个尺度为$e^{-x^2/2}$的埃尔米特函数张成的空间上的矩阵，已截断到该空间上。直接计算可得$B^T B = \operatorname{diag}(1, 2, \dots, m-1, 0)$和$B B^T = \operatorname{diag}(0, 1, \dots, m-1)$，所以
$$ P_m Q_m - Q_m P_m = i (B B^T - B^T B) = -i \operatorname{diag}(1, \dots, 1, 1 - m) . $$
该关系除最后一个对角元素外都成立，该元素为$i(m - 1)$。这个元素是被迫的：它使迹为$0$。
:::

迹的论证在无限维中不成立，因为$I$在那里没有迹。范数则提供了有效的论证。

## Wielandt 定理

::: theorem thm:ubd-wielandt (Wielandt 定理)
设$X \ne \{0\}$为赋范空间，$P$和$Q$为作用于$X$上的有界算子。则$PQ - QP \ne c I$对任意$c \ne 0$成立。
:::

::: proof
假设$PQ - QP = cI$成立且$c \ne 0$成立。我们通过数学归纳法证明
$$ P Q^n - Q^n P = n c \, Q^{n-1} \qquad (n \ge 1) . $$ {#eq:ubd-wielandt-step}
对于$n = 1$这是假设。如果它对$n$成立，则
$$ P Q^{n+1} - Q^{n+1} P = (P Q^n - Q^n P) Q + Q^n (P Q - Q P) = n c \, Q^n + c \, Q^n = (n + 1) c \, Q^n . $$

首先假设$Q^n \ne 0$对每一个$n$成立。由@eq:ubd-wielandt-step，
$$ n |c| \lVert Q^{n-1} \rVert \le \lVert P \rVert \lVert Q^n \rVert + \lVert Q^n \rVert \lVert P \rVert \le 2 \lVert P \rVert \lVert Q \rVert \lVert Q^{n-1} \rVert . $$
除以$\lVert Q^{n-1} \rVert > 0$。则对每个$n$都有$n |c| \le 2 \lVert P \rVert \lVert Q \rVert$，这对大的$n$不成立。

否则设$m \ge 1$为满足$Q^m = 0$的最小整数。由于$X \ne \{0\}$，$Q^0 = I \ne 0$。由@eq:ubd-wielandt-step，$m c \, Q^{m-1} = P Q^m - Q^m P = 0$，可知$Q^{m-1} = 0$，与$m$的选择矛盾。
:::

对于@ex:ubd-truncation的矩阵，证明中的商值保持在$2 \lVert P_m \rVert \lVert Q_m \rVert$之下，而非像$n$（@fig:ubd-opening）那样增长。

## 物理算子为何有定义域？

::: corollary cor:ubd-no-bounded-ccr (没有有界的动量和位置)
设$D$是$\mathcal{H}$的稠密子空间，设$P$和$Q$是从$D$到$D$的线性映射，且对$x \in D$满足$(PQ - QP) x = -i x$。则$P$和$Q$不可能同时在$D$上有界。若$P$和$Q$在整个$\mathcal{H}$上有定义，则它们不可能都是对称的。
:::

::: proof
假设两者在$D$上有界。由一致连续性，稠密子空间上的有界线性映射到$\mathcal{H}$的有界延拓是唯一的。称这两个延拓为$\tilde P$和$\tilde Q$。则$\tilde P \tilde Q - \tilde Q \tilde P$和$-iI$有界，且在$D$上相等，因此在$\mathcal{H}$上相等，与@thm:ubd-wielandt矛盾。若$P$和$Q$在$\mathcal{H}$上有定义且对称，则两者都由@thm:omap-hellinger-toeplitz有界，这已被第一部分排除。
:::

量子力学中的可观测量是对称的：$\langle P f, g \rangle = \langle f, P g \rangle$。对$\mathcal{S}(\mathbb{R})$上的$P$和$Q$，这可由分部积分得到。因此@cor:ubd-no-bounded-ccr说明至少有一个无界，且它们不能延拓为整个$L^2(\mathbb{R})$上的对称算子。事实上两者都无界。对$f \in \mathcal{S}(\mathbb{R})$和$s > 0$，$f_s(x) = \sqrt{s} f(s x)$满足$\lVert f_s \rVert_2 = \lVert f \rVert_2$，而$\lVert P f_s \rVert_2 = s \lVert P f \rVert_2$和$\lVert Q f_s \rVert_2 = s^{-1} \lVert Q f \rVert_2$。

::: check chk:ubd-opening
1. 检查$f(x) = e^{-x^2/2}$是否满足@eq:ubd-ccr。
2. @thm:ubd-wielandt的证明在哪里用到了$P$和$Q$有界？
3. 在@ex:ubd-truncation中取$m = 2$。写出$Q_2$和$P_2$，并计算$P_2 Q_2 - Q_2 P_2$。
:::
