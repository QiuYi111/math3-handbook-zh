---
title: 林德伯格-费勒定理
---

这是本章的主要定理：**林德伯格-费勒定理**。第一部分由林德伯格@lindeberg1922给出，第二部分由费勒@feller1936给出。在费勒条件——每个方差份额趋于$0$——下，它表明林德伯格条件正是中心极限定理所需要的。

::: theorem thm:lind-lindeberg-feller (林德伯格-费勒定理)
设$(X_{n,k})$为三角阵，行和为$S_n$，并设$Z$为标准正态变量。

1. 如果数组满足林德伯格条件，则 $S_n \Rightarrow Z$。
2. 若$\max_k \sigma_{n,k}^2 \to 0$和$S_n \Rightarrow Z$，则该数组满足林德伯格条件。
:::

::: proof
设$\varphi_{n,k}$为$X_{n,k}$的特征函数。由@prop:chf-sum，$S_n$的特征函数为$\prod_k \varphi_{n,k}$。取定$t \in \mathbb{R}$。

第一部分：由@prop:chf-taylor-bound与$n = 2$得$\lvert e^{iy} - 1 - iy + y^2/2 \rvert \le \min(\lvert y \rvert^3/6, y^2)$。代入$y = tX_{n,k}$并取平均值。由于$\mathbb{E} X_{n,k} = 0$，
$$ \Big\lvert \varphi_{n,k}(t) - \Big(1 - \frac{t^2 \sigma_{n,k}^2}{2}\Big) \Big\rvert \le \mathbb{E} \min\Big( \frac{\lvert t \rvert^3 \lvert X_{n,k} \rvert^3}{6}, \ t^2 X_{n,k}^2 \Big) . $$
取定$\varepsilon > 0$。在事件$\lvert X_{n,k} \rvert \le \varepsilon$上用第一个界，其中$\lvert X_{n,k} \rvert^3 \le \varepsilon X_{n,k}^2$；在补集上用第二个界。对$k$求和至多得到
$$ \frac{\lvert t \rvert^3 \varepsilon}{6} \sum_k \sigma_{n,k}^2 + t^2 L_n(\varepsilon) = \frac{\lvert t \rvert^3 \varepsilon}{6} + t^2 L_n(\varepsilon) . $$ {#eq:lind-sum-bound}
由@prop:lind-lyapunov-implies的第 2 部分，$m_n = \max_k \sigma_{n,k}^2 \to 0$。令$x_k = t^2 \sigma_{n,k}^2 / 2$。当$n$足够大时，每个$x_k$都落在$[0, 1]$内，所以数$1 - x_k$和$\varphi_{n,k}(t)$都在单位圆盘内。由@lem:chf-power-gap和@eq:lind-sum-bound，
$$ \Big\lvert \prod_k \varphi_{n,k}(t) - \prod_k (1 - x_k) \Big\rvert \le \frac{\lvert t \rvert^3 \varepsilon}{6} + t^2 L_n(\varepsilon) . $$
接下来比较$1 - x_k$与$e^{-x_k}$。对$x \ge 0$，$0 \le e^{-x} - 1 + x \le x^2/2$。再次由@lem:chf-power-gap，
$$ \Big\lvert \prod_k (1 - x_k) - \prod_k e^{-x_k} \Big\rvert \le \sum_k \frac{x_k^2}{2} \le \frac{\max_k x_k}{2} \sum_k x_k = \frac{t^2 m_n}{4} \cdot \frac{t^2}{2} \to 0 . $$
最后一个乘积是$e^{-\sum_k x_k} = e^{-t^2/2}$。合并起来，对每个$\varepsilon > 0$，都有$\limsup_n \lvert \varphi_{S_n}(t) - e^{-t^2/2} \rvert \le \lvert t \rvert^3 \varepsilon / 6$，所以$\varphi_{S_n}(t) \to e^{-t^2/2}$。由@thm:chf-levy-continuity得$S_n \Rightarrow Z$。

第二部分。令$z_k = \varphi_{n,k}(t) - 1$。由@prop:chf-taylor-bound，结合$n = 1$和$\mathbb{E} X_{n,k} = 0$，得$\lvert z_k \rvert \le t^2 \sigma_{n,k}^2 / 2$。因此$\max_k \lvert z_k \rvert \le t^2 m_n / 2 \to 0$，且$\sum_k \lvert z_k \rvert \le t^2/2$。由于$\operatorname{Re} z_k \le 0$，数$e^{z_k}$位于单位圆盘内。对$\lvert z \rvert \le 1$，$\lvert e^z - 1 - z \rvert \le \lvert z \rvert^2 \sum_{j \ge 2} 1/j! \le \lvert z \rvert^2$。由@lem:chf-power-gap，当$n$充分大时，
$$ \Big\lvert \prod_k \varphi_{n,k}(t) - e^{\sum_k z_k} \Big\rvert \le \sum_k \lvert z_k \rvert^2 \le \max_k \lvert z_k \rvert \cdot \frac{t^2}{2} \to 0 . $$
由于$S_n \Rightarrow Z$，且$\cos$和$\sin$有界且连续，故$\prod_k \varphi_{n,k}(t) \to e^{-t^2/2}$。因此$e^{\sum_k z_k} \to e^{-t^2/2}$，取模得$\sum_k \operatorname{Re} z_k \to -t^2/2$，即
$$ \sum_k \mathbb{E}\big[ 1 - \cos(t X_{n,k}) \big] \to \frac{t^2}{2} . $$
现在固定$\varepsilon > 0$，并在事件$\lvert X_{n,k} \rvert \le \varepsilon$上拆分每个均值。在该事件上，由$1 - \cos y \le y^2/2$得界$(t^2/2) \mathbb{E}[X_{n,k}^2 \mathbf{1}\{\lvert X_{n,k} \rvert \le \varepsilon\}]$，这些项对$k$求和得$(t^2/2)(1 - L_n(\varepsilon))$。在补集上，$1 - \cos y \le 2$，由切比雪夫不等式，对$k$求和至多为$2 \sum_k \sigma_{n,k}^2 / \varepsilon^2 = 2/\varepsilon^2$。所以
$$ \frac{t^2}{2} - o(1) \le \frac{t^2}{2} \big(1 - L_n(\varepsilon)\big) + \frac{2}{\varepsilon^2} , \qquad \text{so} \qquad \limsup_n L_n(\varepsilon) \le \frac{4}{t^2 \varepsilon^2} . $$
这对每个$t$都成立，所以$L_n(\varepsilon) \to 0$。
:::

第二部分需要费勒条件。没有这个条件，一个大的项可以恰好是正态的，此时和为正态分布的原因与林德伯格条件无关。@sec:lind-examples给出了这样的数组。

## 林德伯格的替换证明

林德伯格没有使用特征函数。他把各项逐个替换为方差相同的正态变量，并界定每一步的变化量。一个算例展示了这些步骤。

::: example ex:lind-replacement-steps (二十个符号，一个一个地替换)
设$X_1, \ldots, X_{20}$为公平符号乘以$1/\sqrt{20}$，$Z_1, \ldots, Z_{20}$为独立的$N(0, 1/20)$变量。令$H_j = Z_1 + \cdots + Z_j + X_{j+1} + \cdots + X_{20}$，则$H_0 = S_{20}$，且$H_{20}$服从标准正态分布。对$f(x) = \cos(tx)$，由独立性得
$$ \mathbb{E} f(H_j) = e^{-t^2 j/40} \cos\Big(\frac{t}{\sqrt{20}}\Big)^{20 - j} . $$
对$t = 2$，它从$j = 0$处的$0.12613$上升到$j = 20$处的$e^{-2} = 0.13534$，每一步的变化最多为$0.00048$。@fig:lind-replacement绘出了$t = 1, 2, 3$的步骤。
:::

::: figure fig:lind-replacement {fig=p3-lind-replacement width=1.0 panels=3}
@ex:lind-replacement-steps的均值$\mathbb{E} \cos(t H_j)$随被替换为正态项的项数$j$的变化，对应 (a) $t = 1$、(b) $t = 2$和 (c) $t = 3$（圆点）。每条路径以小步从符号和的值$j = 0$移到正态值$e^{-t^2/2}$（$j = 20$，虚线）。
:::

::: theorem thm:lind-replacement (林德伯格的替换界)
设$X_1, \ldots, X_m$相互独立，均值为$0$，方差为$\sigma_k^2$，且$\sum_k \sigma_k^2 = 1$，又设$S = X_1 + \cdots + X_m$。设$f : \mathbb{R} \to \mathbb{R}$有界，且其三阶导数有界连续，设$Z$为标准正态变量。对每个$\varepsilon > 0$，
$$ \lvert \mathbb{E} f(S) - \mathbb{E} f(Z) \rvert \le \lVert f''' \rVert \Big( \frac{\varepsilon}{6} + 0.27 \max_k \sigma_k \Big) + \lVert f'' \rVert \sum_k \mathbb{E}\big[ X_k^2 \, \mathbf{1}\{\lvert X_k \rvert > \varepsilon\} \big] , $$
其中 $\lVert g \rVert = \sup_x \lvert g(x) \rvert$。
:::

::: proof
在乘积空间上取独立的$Z_k \sim N(0, \sigma_k^2)$，与$X_k$独立。由@prop:chf-sum，$Z_1 + \cdots + Z_m$的特征函数为$\prod_k e^{-\sigma_k^2 t^2/2} = e^{-t^2/2}$，因此其分布为$Z$。令
$$ U_j = Z_1 + \cdots + Z_{j-1} + X_{j+1} + \cdots + X_m . $$
于是$U_1 + X_1 = S$，$U_j + Z_j = U_{j+1} + X_{j+1}$，且$U_m + Z_m = Z_1 + \cdots + Z_m$。求和可逐项相消：
$$ \mathbb{E} f(S) - \mathbb{E} f(Z) = \sum_{j=1}^{m} \big( \mathbb{E} f(U_j + X_j) - \mathbb{E} f(U_j + Z_j) \big) . $$
根据泰勒定理，$f(u + x) = f(u) + f'(u) x + f''(u) x^2/2 + R(u, x)$，其中
$$ \lvert R(u, x) \rvert \le \min\Big( \lVert f'' \rVert x^2, \ \frac{\lVert f''' \rVert \lvert x \rvert^3}{6} \Big) . $$
第一个界来自余项形式$R = (f''(\xi) - f''(u)) x^2/2$，第二个来自含$f'''$的形式。变量$U_j$与$X_j$和$Z_j$都独立，且$X_j$与$Z_j$的均值和方差都相同（均值$0$）。由@thm:expectation-product-independent，含$f'(U_j)$和$f''(U_j)$的项在差中相消。
$$ \lvert \mathbb{E} f(U_j + X_j) - \mathbb{E} f(U_j + Z_j) \rvert \le \mathbb{E} \lvert R(U_j, X_j) \rvert + \mathbb{E} \lvert R(U_j, Z_j) \rvert . $$
对$X_j$，在事件$\lvert X_j \rvert \le \varepsilon$上用含$f'''$的界，其中$\lvert X_j \rvert^3 \le \varepsilon X_j^2$；在补集上用含$f''$的界：
$$ \mathbb{E} \lvert R(U_j, X_j) \rvert \le \frac{\lVert f''' \rVert \varepsilon \sigma_j^2}{6} + \lVert f'' \rVert \mathbb{E}\big[ X_j^2 \, \mathbf{1}\{\lvert X_j \rvert > \varepsilon\} \big] . $$
对于$Z_j$，使用$f'''$和$\mathbb{E} \lvert Z_j \rvert^3 = \sigma_j^3 \cdot 4/\sqrt{2\pi}$的界：
$$ \mathbb{E} \lvert R(U_j, Z_j) \rvert \le \frac{\lVert f''' \rVert}{6} \cdot \frac{4}{\sqrt{2\pi}} \, \sigma_j^3 \le 0.27 \lVert f''' \rVert \sigma_j^2 \max_k \sigma_k . $$
将$j$相加，并使用$\sum_j \sigma_j^2 = 1$。
:::

在@ex:lind-replacement-steps中取$t = 2$，一步的界为$\lVert f''' \rVert (\mathbb{E} \lvert X_j \rvert^3 + \mathbb{E} \lvert Z_j \rvert^3)/6 = 8 \cdot (1 + 1.596) \cdot 20^{-3/2} / 6 = 0.0387$。实际步长要小$80$倍。原因是公平符号与正态变量的三阶矩相同，都是$0$，所以每步的变化是四阶量。

::: corollary cor:lind-replacement-clt (第1部分的替换证明)
如果一个三角阵满足林德伯格条件，则对每个$x$有$\mathbb{P}(S_n \le x) \to \Phi(x)$，因此$S_n \Rightarrow Z$。
:::

::: proof
令$g(u) = 1$对应$u \le 0$，$g(u) = 0$对应$u \ge 1$，且$g(u) = 1 - 140 \int_0^u v^3 (1 - v)^3 \, dv$对应$0 \le u \le 1$。常数使$g(1) = 0$成立，且$g'$、$g''$与$g'''$在$0$和$1$处为零，因此$g$具有三个有界连续导数。固定$x$和$\delta > 0$，并令$f(y) = g((y - x)/\delta)$。则$\mathbf{1}\{y \le x\} \le f(y) \le \mathbf{1}\{y \le x + \delta\}$、$\lVert f'' \rVert = \lVert g'' \rVert / \delta^2$和$\lVert f''' \rVert = \lVert g''' \rVert / \delta^3$成立。由@thm:lind-replacement，
$$ \mathbb{P}(S_n \le x) \le \mathbb{E} f(S_n) \le \Phi(x + \delta) + \frac{\lVert g''' \rVert}{\delta^3} \Big( \frac{\varepsilon}{6} + 0.27 \sqrt{m_n} \Big) + \frac{\lVert g'' \rVert}{\delta^2} L_n(\varepsilon) . $$
这里 $m_n \to 0$由 @prop:lind-lyapunov-implies和 $L_n(\varepsilon) \to 0$得出。由于 $\varepsilon$是任意的，因此 $\limsup_n \mathbb{P}(S_n \le x) \le \Phi(x + \delta)$成立。函数 $y \mapsto g((y - x + \delta)/\delta)$介于 $\mathbf{1}\{y \le x - \delta\}$与 $\mathbf{1}\{y \le x\}$之间，同样的步骤可得 $\liminf_n \mathbb{P}(S_n \le x) \ge \Phi(x - \delta)$。令 $\delta \to 0$，并使用 @prop:wconv-cdf。
:::

::: check chk:lind-theorem
1. 在@thm:lind-lindeberg-feller证明的第一部分中，Lindeberg条件用于何处，Feller条件用于何处？
2. 在@thm:lind-replacement中，设$S = Z$为一个标准正态项。该界说明了什么？左边的真实值是多少？
3. 函数$g$的@cor:lind-replacement-clt需要幂$3$在$v^3 (1 - v)^3$中，是因为只有这样才符合其数学定义。幂$1$则不符合要求，因为它无法满足该函数的运算特性。
:::
