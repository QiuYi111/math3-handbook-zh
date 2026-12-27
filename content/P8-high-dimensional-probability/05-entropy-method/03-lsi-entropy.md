---
title: 函数的熵
---

方差是$Y^2$的平均值减去平均值的平方。控制$\mathbb{E} e^{\lambda Z}$的量形式相同，只是把$y^2$换成凸函数$y \log y$。

::: definition def:lsi-entropy (随机变量的熵)
设$Y \ge 0$是可积随机变量。它的**熵泛函**是
$$ \operatorname{Ent}(Y) = \mathbb{E}[Y \log Y] - \mathbb{E}Y \, \log \mathbb{E}Y . $$ {#eq:lsi-entropy}
:::

由于$y \log y \ge -\frac1e$，第一个平均值存在，且可以$+\infty$。由$\log x \le x - 1$可得$y \log \frac ym \ge y - m$适用于$y \ge 0$和$m > 0$。若$\mathbb{E}Y = 0$，则$Y = 0$以概率$1$成立，且$\operatorname{Ent}(Y) = 0$。对于$m = \mathbb{E}Y > 0$，该不等式的平均值为$\operatorname{Ent}(Y) \ge 0$。仅当$Y$以概率$1$为常数时取等号。熵与平均值成比例：$\operatorname{Ent}(cY) = c \operatorname{Ent}(Y)$适用于$c \ge 0$。@fig:lsi-entropy以一个仅有两个取值的变量为例说明了这一点。

::: figure fig:lsi-entropy {fig=p8-lsi-entropy width=0.72 panels=1}
曲线 $y \log y$ 以及连接其上 $y = 0.2$ 和 $y = 2$ 两点的弦。若 $Y$ 同时具有这两个值的概率均为 $\frac12$，则 $\operatorname{Ent}(Y)$ 是在均值 $1.1$（粗线段）处的垂直间距，其值为 $0.427$。
:::

$Z$的方差是变量$T$在条件$\mathbb{E}T = 0$下，函数$2\mathbb{E}[ZT] - \mathbb{E}T^2$的上确界。熵也有对偶公式，且关于$Y$是线性的。

::: theorem thm:lsi-entropy-dual (熵的对偶公式) {lean="none: not in Mathlib in this form"}
设$Y \ge 0$可积。则
$$ \operatorname{Ent}(Y) = \sup \big\{ \mathbb{E}[YT] : T \text{ a bounded random variable with } \mathbb{E}e^T = 1 \big\} , $$ {#eq:lsi-entropy-dual}
只需取$Y$的增函数$T$。
:::

::: proof
若$\mathbb{E}Y = 0$，则两边均为$0$。令$m = \mathbb{E}Y > 0$。对于$y > 0$和$s \in \mathbb{R}$，将$x = m e^s / y$代入$\log x \le x - 1$，并乘以$y$。这得到
$$ ys \le y \log \frac ym - y + m e^s , $$
而且它对$y = 0$也成立。代入$y = Y$、$s = T$，取平均值。则得$\mathbb{E}[YT] \le \operatorname{Ent}(Y) - m + m\,\mathbb{E}e^T = \operatorname{Ent}(Y)$。

对于$T = \log \frac Ym$会取等号，但它无界。因此令$T_k$，在$\log \frac Ym$较大处换成$k$，较小处换成$-k$。则$e^{T_k} \le \frac Ym + 1$，由控制收敛定理得$\mathbb{E} e^{T_k} \to \mathbb{E} \frac Ym = 1$。$Y T_k$在$\{Y < m\}$上的部分取值于$[-\frac me, 0]$，并收敛到$Y \log \frac Ym$；在$\{ Y \ge m \}$上的部分单调递增到$Y \log \frac Ym$。所以$\mathbb{E}[YT_k] \to \operatorname{Ent}(Y)$，即使它等于$\infty$。允许$T_k - \log \mathbb{E}e^{T_k}$出现在@eq:lsi-entropy-dual中，它们与$Y$的乘积的均值有相同的极限。
:::

记$\operatorname{Ent}^{(i)}(Y)$为只对$X_i$取熵、其余坐标固定时的熵。

::: theorem thm:lsi-tensorization (函数的熵（独立变量）) {lean="none: not in Mathlib"}
设$Y = f(X) \ge 0$可积。则
$$ \operatorname{Ent}(Y) \le \sum_{i=1}^n \mathbb{E} \operatorname{Ent}^{(i)}(Y) . $$ {#eq:lsi-tensorization}
:::

::: proof
设$T$是$X$的有界函数，具有$\mathbb{E}e^T = 1$。以$\mathbb{E}_k$在$X_{k+1}, \ldots, X_n$上的平均值为基准，
$$ T_k = \log \frac{\mathbb{E}_k e^T}{\mathbb{E}_{k-1} e^T} \qquad (k = 1, \ldots, n) . $$
这些变量有界，且$T_1 + \cdots + T_n = \log e^T - \log \mathbb{E}e^T = T$。由 Fubini 定理，$\mathbb{E}^{(k)} \mathbb{E}_k e^T = \mathbb{E}_{k-1} e^T$。分母不含$X_k$，所以$\mathbb{E}^{(k)} e^{T_k} = 1$。现在对变量$X_k$用@thm:lsi-entropy-dual，其余坐标固定，得到$\mathbb{E}^{(k)}[Y T_k] \le \operatorname{Ent}^{(k)}(Y)$。因此
$$ \mathbb{E}[YT] = \sum_{k=1}^n \mathbb{E} \, \mathbb{E}^{(k)} [Y T_k] \le \sum_{k=1}^n \mathbb{E} \operatorname{Ent}^{(k)}(Y) . $$
$T$的上确界是$\operatorname{Ent}(Y)$。
:::

因此，各因子$S_i$上的熵不等式给出乘积上的不等式，维度只以项数出现。对离散变量，@eq:lsi-tensorization包含信息论中的不等式$H(X) \le \sum H(X_i)$（@exr:lsi-subadditivity）。

::: check chk:lsi-entropy
1. 计算标准正态变量 $g_1$ 的 $\operatorname{Ent}(e^{\lambda g_1})$。
2. 对于哪些$T$，当$a \le Y \le b$满足$0 < a \le b$时，@eq:lsi-entropy-dual中的上确界被取得？
:::
