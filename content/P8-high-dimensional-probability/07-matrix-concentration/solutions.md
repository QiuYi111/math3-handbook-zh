---
title: 答案与解法
---

## 自我检测

::: answer chk:mci-opening
1. $f(A) = Q \operatorname{diag}(\lambda_i^2) Q^{\mathsf T} = Q \operatorname{diag}(\lambda_i) Q^{\mathsf T} \, Q \operatorname{diag}(\lambda_i) Q^{\mathsf T} = AA$，因为 $Q^{\mathsf T} Q = I$。
2. 当$\lambda < 0$时，函数$e^{\lambda x}$递减。此时事件$\lambda_{\max}(S) \ge t$就是$e^{\lambda \lambda_{\max}(S)} \le e^{\lambda t}$，而马尔可夫不等式对这种事件不提供任何信息。
3. $e^S$的所有特征值必须相等，所以$S = cI$，其中$c$是一个数。
:::

::: answer chk:mci-order
1. $A = \operatorname{diag}(1, 0)$和$B = \operatorname{diag}(0, 1)$。矩阵$B - A$的特征值为$1$和$-1$。
2. 第一个不等式由@prop:mci-trace-monotone成立，因为$x^3$在$\mathbb{R}$上递增。第二个不等式对$A = -I$和$B = 0$不成立。当$A \succeq 0$时它成立。
3. 兰兰和本对每一个对称的$A$都成立：由@lem:mci-order-rules的第3部分，对$x \le \lVert A \rVert$在特征值上成立，以及$1 + x \le e^x$。
:::

::: answer chk:mci-golden-thompson
1. 是的，它是$e^{A/2} e^B e^{A/2}$的迹，且为正定矩阵。
2. 对于对称的$U$和$V$，$UV - VU$的转置是$VU - UV$。所以$0 \le \lVert UV - VU \rVert_F^2 = \operatorname{tr}\big( (VU - UV)(UV - VU) \big) = 2 \operatorname{tr}(U^2 V^2) - 2 \operatorname{tr}\big( (UV)^2 \big)$。
3. 从$k$到$k - 1$的步骤中，它将$Z^{2q}$写成$(Z^2)^{2r}$加上$r = q/2$，且这一过程必须结束于$q = 1$。
:::

::: answer chk:mci-ahlswede-winter
1. 两边都是 $n$。
2. $\sum_i X_i$对角线上的元素是独立数的和。所以$\mathbb{E} \operatorname{tr} \exp(\sum_i X_i) = \sum_j \prod_i \mathbb{E} e^{(X_i)_{jj}} = \operatorname{tr} \exp\big( \sum_i \log \mathbb{E} e^{X_i} \big)$，且这是一个等式。
3. 如果不行，矩阵$\mathbb{E} e^{X_i}$未定义。
:::

::: answer chk:mci-lieb
1. $D(a \Vert b) = a \log \frac ab - a + b$。关于$\tau > 0$的函数$\tau h + a - D(\tau \Vert a) = \tau h - \tau \log \frac{\tau}{a} + \tau$的导数是$h - \log \frac \tau a$。因此它在$\tau = a e^h$处取得最大值，取值为$a e^h = e^{h + \log a}$。
2. $f(A) = \operatorname{tr} A$，一个线性函数。
3. 不对。对于$n = 1$而言，它是$e^{h + a}$，在$a$上是严格凸的。@thm:mci-lieb中的对数不可少。
:::

::: answer chk:mci-bernstein
1. $\sigma^2 = N \lVert \mathbb{E} X_1^2 \rVert$。除以$N$后，界为$\sqrt{2 \lVert \mathbb{E} X_1^2 \rVert \log(2n)/N} + \frac{M \log(2n)}{3N}$。
2. 对于这些$t$，指数至少为$-\frac{t^2}{2\sigma^2} \ge -\log(2n)$，所以界至少为$1$。
3. 于是$\mu_+ = 0$。事件$\lambda_{\max}(S) \ge 0$的概率为$1$，界为$n$。
:::

::: answer chk:mci-logarithm
1. $r(I) = n$。对于秩为$k \ge 1$的投影，它是$k$。对于第三个矩阵，它是$1 + \frac12 + \frac14 + \frac18 = 1.875$。
2. 剩下的是矩阵$D$。因此$\sigma$从$\sqrt n$降到$1$，范数的均值在数量级上从$\sqrt n$降到$\sqrt{\log n}$。两者的比值从常数增长到$\sqrt{2 \log n}$。
3. 两种情况下都有$\lVert V \rVert = \sigma^2$，所以指数相等。对于$\sigma^2 I$，因子是$8n$，比$2n$差。对于$\sum_i \mathbb{E} X_i^2$，若有效秩小于$n/4$，它比$2n$好，但该界只对$t \ge \sigma + \frac M3$成立。
:::

::: answer chk:mci-uses
1. $A - \mathbb{E} A$对角线外的元素是$\pm \frac12$，因此$M = \frac12$和$\sigma^2 = \frac{n-1}{4}$。均值是$\frac12 (J - I)$，其中$J$的所有元素都是$1$，其范数是$\frac{n-1}{2}$。
2. $P$是$N$个独立矩阵的均值，这些矩阵的均值为$BC$。这种均值的误差取决于一项的方差和$N$，而不是可能取值的个数。$K$项的大小取决于概率$p_k$以及$\lVert B \rVert_F$和$\lVert C \rVert_F$。
3. $Y = A$和$\hat A = A$，所以误差是$0$。这个上界是正数，因为证明将$\frac1q - 1$替换为$\frac1q$。
:::

::: answer chk:mci-computing
1. 这里 $\theta = 0$、$\tau = 1$ 和 $\phi = \frac \pi4$。向量 $Re_1 = (1, -1)/\sqrt2$ 和 $Re_2 = (1, 1)/\sqrt2$ 是特征向量，且 $R^{\mathsf T} A R = \operatorname{diag}(1, 3)$。
2. 平方和为 $0$，因此循环不会启动。算法返回 $\operatorname{diag}(f(a_{11}), \ldots, f(a_{nn}))$。
3. 因子$1 - \frac{2}{n(n-1)}$是$0$。所以一次旋转就够了。
:::

## 练习题

::: solution exr:mci-signs
所有$A_i^2 = e_i e_i^{\mathsf T}$，所以$\sigma^2 = \lVert I \rVert = 1$。矩阵$S$是对角矩阵，对角元素为$\pm 1$，所以$\lVert S \rVert = 1$。第一个界是$\sqrt{2 \log(2n)}$。第二个中$M = 1$，且它比$\frac13 \log(2n)$大。两者都含有对数，而本例不需要对数。
:::

::: solution exr:mci-projection
$P$的特征值为$1$，重数为$k$，以及$0$，重数为$n - k$。这两个数都满足$e^{sx} = 1 + (e^s - 1)x$，因此@eq:mci-function得到$e^{sP} = I + (e^s - 1)P$。迹为$n - k + k e^s$。同样地，$\log(1 + ax) = x \log(1 + a)$适用于$x \in \{0, 1\}$，所以$\log(I + aP) = \log(1 + a) \, P$。
:::

::: solution exr:mci-congruence
是的。半正定矩阵是对称的，所以$CAC = CAC^{\mathsf T}$，且@lem:mci-order-rules的第1部分适用。证明只用到$C$是对称的。
:::

::: solution exr:mci-number
对于$n = 100$，我们有$\log 200 = 5.298$。界是$\sqrt{10.597} + 1.766 = 3.255 + 1.766 = 5.021$。对于$n = 10^6$，界是$5.387 + 4.836 = 10.223$。维度增大到$10^4$倍，界大约增大到$2$倍。
:::

::: solution exr:mci-trace-monotone
设$\alpha_1 \ge \cdots \ge \alpha_n$和$\beta_1 \ge \cdots \ge \beta_n$为$A$和$B$的特征值。由@lem:mci-order-rules的第2部分，对每个$k$都有$\alpha_k \le \beta_k$。所以$\operatorname{tr} f(A) = \sum_k f(\alpha_k) \le \sum_k f(\beta_k) = \operatorname{tr} f(B)$。
:::

::: solution exr:mci-inverse
令$z = A^{-1} x$。则$\langle x, y \rangle = \langle Az, y \rangle$，并且
$$ 2 \langle x, y \rangle - \langle y, Ay \rangle = \langle z, Az \rangle - \langle y - z, A(y - z) \rangle \le \langle z, Az \rangle = \langle x, A^{-1} x \rangle , $$
当且仅当$y = z$时取等。若$A \preceq B$，则$B$正定，且对每个$y$，$B$的表达式不超过$A$的表达式。所以$B$的最大值不超过$A$的最大值，即$\langle x, B^{-1} x \rangle \le \langle x, A^{-1} x \rangle$。
:::

::: solution exr:mci-rectangular
$X^\ast$的平方是
$$ (X^\ast)^2 = \begin{bmatrix} XX^{\mathsf T} & 0 \\ 0 & X^{\mathsf T} X \end{bmatrix} , $$
所以$\lVert X^\ast \rVert = \lVert X \rVert$。若$(u, v)$是$X^\ast$关于特征值$\mu$的特征向量，则$(u, -v)$是$-\mu$关于【?】的特征向量。所以特征值关于$0$对称，且$\lambda_{\max}(X^\ast) = \lVert X^\ast \rVert = \lVert X \rVert$。

矩阵$X_i^\ast$相互独立、对称，阶为$m + n$。它们的均值为$0$，范数至多为$M$。矩阵$\sum_i \mathbb{E} (X_i^\ast)^2$的对角块为$\sum_i \mathbb{E} X_i X_i^{\mathsf T}$和$\sum_i \mathbb{E} X_i^{\mathsf T} X_i$，所以它的范数为$\sigma^2$。$X_i^\ast$的和为$S^\ast$，且$\lVert S \rVert = \lambda_{\max}(S^\ast)$。所以@eq:mci-bernstein-one成立，而@cor:mci-expectation中关于$\mathbb{E} \lambda_{\max}$的界，两者都在维度$m + n$下，给出结论。
:::

::: solution exr:mci-expectation
1. 若$\sigma = 0$，则$S = 0$几乎必然成立。令$\sigma > 0$，所以$M > 0$。若$n = 1$，则$\mathbb{E} \lambda_{\max}(S) = \mathbb{E} S = 0$，这就是上界。令$n \ge 2$和$L = \log n > 0$。对于凸函数$e^{\lambda x}$及@eq:mci-bernstein-moment，应用詹森不等式（@prop:lsp-jensen）得
$$ e^{\lambda \mathbb{E} \lambda_{\max}(S)} \le \mathbb{E} e^{\lambda \lambda_{\max}(S)} \le \mathbb{E} \operatorname{tr} e^{\lambda S} \le n e^{g \sigma^2} . $$
取对数并除以$\lambda$。对于$\frac1\lambda = \frac M3 + \frac{\sigma}{\sqrt{2L}}$，有$\lambda < \frac3M$和$1 - \frac{\lambda M}{3} = \frac{\lambda \sigma}{\sqrt{2L}}$。所以
$$ \frac L\lambda + \frac{\lambda \sigma^2}{2(1 - \lambda M/3)} = \frac{ML}{3} + \frac{\sigma \sqrt{2L}}{2} + \frac{\sigma \sqrt{2L}}{2} = \sigma \sqrt{2L} + \frac M3 L . $$

2. 设$\tilde X_i$为阶$2n$的矩阵，对角块为$X_i$和$-X_i$。这些矩阵相互独立，均值为$0$，范数至多为$M$，且$\sum_i \mathbb{E} \tilde X_i^2$有两个相同的块，所以$\sigma$不变。它们之和的最大特征值为$\max(\lambda_{\max}(S), \lambda_{\max}(-S)) = \lVert S \rVert$。现在维度$2n$下的第1部分是@eq:mci-expectation。
:::

::: solution exr:mci-commuting
1. 若$Ax = \alpha x$，则$A(Bx) = BAx = \alpha Bx$。因此$B$将$A$的每个特征子空间映射到自身，并且在此子空间上是对称的。根据谱定理（@thm:spectral-real），$A$的每个特征子空间都有一个由$B$的特征向量构成的正交归一基。它们共同构成一个正交归一基$u_1, \ldots, u_n$，包含$Au_i = \alpha_i u_i$和$Bu_i = \beta_i u_i$。$e^{A+B}$和$e^A e^B$均将$u_i$映射到$e^{\alpha_i + \beta_i} u_i$。
2. 矩阵$e^A e^B$现在是对称的，所以$e^A e^B = (e^A e^B)^{\mathsf T} = e^B e^A$。矩阵$A = \log e^A$是$e^A$的多项式，而$B$是$e^B$的多项式。因此$A$和$B$可交换。
:::

::: solution exr:mci-three
设$A = sa$，$B = sb$和$C = sc$。则$a^2 = b^2 = c^2 = I$，且$a + b + c = 0$。所以$e^A = (\cosh s) I + (\sinh s) a$，对$b$和$c$同理。三个矩阵的迹都是$0$，行列式都是$-1$。通过计算对角线元素可得，乘积的迹为$\operatorname{tr}(ab) = \operatorname{tr}(ac) = \operatorname{tr}(bc) = -1$。

矩阵$abc$正交，行列式为$-1$，所以它是反射，特征值为$1$和$-1$，迹为$0$。三个指数之积的迹为
$$ 2 \cosh^3 s + \cosh s \sinh^2 s \, (-1 - 1 - 1) = \cosh s \, (2 \cosh^2 s - 3 \sinh^2 s) = \cosh s \, (2 - \sinh^2 s) . $$

由于$A + B + C = 0$，另一个迹是$2$。令$y = \cosh s \ge 1$。我们需要$\lvert y(3 - y^2) \rvert < 2$。对于$y > 1$，有$2 - y(3 - y^2) = (y - 1)^2 (y + 2) > 0$；对于$y < 2$，有$2 + y(3 - y^2) = (2 - y)(y + 1)^2 > 0$。所以答案是$1 < \cosh s < 2$，即$0 < \lvert s \rvert < \log(2 + \sqrt3) = 1.317$。$s = 1.146$在此范围内。
:::

::: solution exr:mci-variational
设$P = e^{H + \log A}$，则$\log P = H + \log A$。对于正定矩阵$T$
$$ D(T \Vert P) = \operatorname{tr}(T \log T - TH - T \log A - T + P) . $$
所以
$$ \operatorname{tr}(TH) + \operatorname{tr} A - D(T \Vert A) = \operatorname{tr}(TH - T \log T + T \log A + T) = \operatorname{tr} P - D(T \Vert P) . $$
由@thm:mci-joint-convexity可知，此值至多为$\operatorname{tr} P$，且仅当$T = P$时取等。
:::

::: solution exr:mci-root
先设$B$正定。由@lem:mci-order-rules的第1部分，$B^{-1/2} A B^{-1/2} \preceq I$。对于$K = A^{1/2} B^{-1/2}$，这表示$K^{\mathsf T} K \preceq I$，所以$\lVert K \rVert \le 1$。矩阵$D = B^{-1/4} A^{1/2} B^{-1/4}$对称，且$B^{1/4} D B^{-1/4} = A^{1/2} B^{-1/2} = K$。所以$D$和$K$的特征值相同。每个特征值的绝对值至多为$\lVert K \rVert \le 1$，所以$D \preceq I$。取$C = B^{1/4}$，引理第1部分给出$A^{1/2} \preceq B^{1/2}$。

一般地，$A \preceq B + \eta I$对于$\eta > 0$，且该矩阵是正定的。所以$A^{1/2} \preceq (B + \eta I)^{1/2}$。右边包含$B$的特征向量和特征值$\sqrt{\beta_i + \eta}$，因此当$\eta \to 0$趋近于无穷大时，它趋于$B^{1/2}$。由于二次型收敛，顺序在极限下得以保持。
:::

::: solution exr:mci-coupons
1. 设 $I_j$ 等于 $1$ 当且仅当优惠券 $j$ 不出现，否则等于 $0$，因此为 $Z = \sum_j I_j$。对于 $j \ne k$
$$ \mathbb{E} I_j I_k = \Big( 1 - \frac2n \Big)^N \le \Big( 1 - \frac1n \Big)^{2N} = \mathbb{E} I_j \, \mathbb{E} I_k . $$
所以协方差最多为 $0$，且 $\operatorname{Var} Z \le \sum_j \operatorname{Var} I_j \le \mathbb{E} Z$。对于 $n \ge 2$，有 $\log(1 - \frac1n) \ge -\frac1n - \frac{1}{n^2}$。所以
$$ \mathbb{E} Z = n \Big( 1 - \frac1n \Big)^N \ge n \exp\Big( - (1 - \eta) \Big( 1 + \frac1n \Big) \log n \Big) = n^{\eta - (1 - \eta)/n} \to \infty . $$
由切比雪夫不等式（@thm:chebyshev-inequality）得 $\mathbb{P}(Z = 0) \le \operatorname{Var} Z/(\mathbb{E} Z)^2 \le 1/\mathbb{E} Z \to 0$。

2. 假设第二行中以常数$C$代替$n$成立。取$\delta = \frac12$和$N = \lfloor \frac12 n \log n \rfloor$。则$\mu_-/M = N/n \to \infty$，且底数$e^{-1/2}/(1/2)^{1/2} = 0.858$小于$1$。所以$\mathbb{P}(\lambda_{\min}(S) \le \frac{N}{2n}) \to 0$。但由第1部分以$\eta = \frac12$为条件，$\lambda_{\min}(S) = 0$的概率趋于$1$。这是矛盾的。
:::

::: solution exr:mci-khinchin
设 $\lambda > 0$。对于符号，$\mathbb{E} e^{\lambda \varepsilon_i A_i} = \cosh(\lambda A_i) \preceq e^{\lambda^2 A_i^2/2}$由 @lem:mci-order-rules的第3部分得出，因为 $\cosh x \le e^{x^2/2}$。对于 $g_i$，根据法则 $N(0, 1)$，我们有 $\mathbb{E} e^{\lambda g_i x} = e^{\lambda^2 x^2/2}$，对每个特征值 $x$  of $A_i$ 成立，因此 $\mathbb{E} e^{\lambda g_i A_i} = e^{\lambda^2 A_i^2/2}$。在两种情况下，各项都是可积的，且由 @thm:mci-log-monotone可知，平均值的对数是 $\preceq \frac{\lambda^2}{2} A_i^2$。设 $S$为和。则 @thm:mci-master与 @prop:mci-trace-monotone给出
$$ \mathbb{E} \operatorname{tr} e^{\lambda S} \le \operatorname{tr} \exp\Big( \frac{\lambda^2}{2} \sum_i A_i^2 \Big) \le n e^{\lambda^2 \sigma^2/2} . $$

*尾部。* 对于 $t > 0$，在 @prop:mci-laplace 中取 $\lambda = t/\sigma^2$。这得到 $\mathbb{P}(\lambda_{\max}(S) \ge t) \le n e^{-t^2/(2\sigma^2)}$。矩阵 $-S$ 与 $S$ 服从相同的分布，并用并集界得到因子 $2n$。对于 $t = 0$，其界为 $2n \ge 1$。

*平均值。* 将$A_i$替换为对角线上包含块$A_i$和$-A_i$、阶数为$2n$的矩阵。这不会改变$\sigma$，新和的最大特征值是$\lVert S \rVert$。如同@exr:mci-expectation所示，詹森不等式给出$\mathbb{E} \lVert S \rVert \le \frac{\log(2n)}{\lambda} + \frac{\lambda \sigma^2}{2}$。对于$\lambda = \sqrt{2 \log(2n)}/\sigma$，结果是$\sigma \sqrt{2 \log(2n)}$。
:::

::: solution exr:mci-lower
设$v_i = A_i x$和$s = \sum_i \lvert v_i \rvert^2$。则$\lvert Sx \rvert^2 = \sum_{i,j} \varepsilon_i \varepsilon_j \langle v_i, v_j \rangle = s + 2 \sum_{i<j} \varepsilon_i \varepsilon_j \langle v_i, v_j \rangle$。不同数对$i < j$的乘积$\varepsilon_i \varepsilon_j$具有平均值$0$、平方$1$以及两者的乘积的平均值$0$。所以$\mathbb{E} \lvert Sx \rvert^2 = s$和
$$ \mathbb{E} \lvert Sx \rvert^4 = s^2 + 4 \sum_{i<j} \langle v_i, v_j \rangle^2 \le s^2 + 2 \sum_{i \ne j} \lvert v_i \rvert^2 \lvert v_j \rvert^2 \le 3s^2 . $$

对于随机变量 $Y \ge 0$，Hölder 不等式（@thm:lsp-holder）以指数 $\frac32$ 和 $3$ 给出 $\mathbb{E} Y^2 = \mathbb{E} Y^{2/3} Y^{4/3} \le (\mathbb{E} Y)^{2/3} (\mathbb{E} Y^4)^{1/3}$。当 $Y = \lvert Sx \rvert$ 成立时，这变为 $s \le (\mathbb{E} Y)^{2/3} (3s^2)^{1/3}$，因此 $\mathbb{E} \lvert Sx \rvert \ge \sqrt{s/3}$。设 $x$ 为矩阵 $\sum_i A_i^2$ 对应最大特征值 $\sigma^2$ 的单位特征向量。则 $s = \sum_i \langle x, A_i^2 x \rangle = \sigma^2$，且 $\mathbb{E} \lVert S \rVert \ge \mathbb{E} \lvert Sx \rvert \ge \sigma/\sqrt3$。
:::

::: solution exr:mci-schatten
1. 对于$q = 1$两边都是$2 \operatorname{tr} A^2$。令$q \ge 3$。级数相消求和得$W^q - Z^q = \sum_{j=0}^{q-1} W^j (W - Z) Z^{q-1-j} = 2 \sum_j W^j A Z^{q-1-j}$。令$w_k$、$u_k$为$W$的特征值和正交归一的特征向量，$z_l$、$v_l$为$Z$的特征值和正交归一的特征向量。则
$$ \operatorname{tr}(A W^j A Z^{q-1-j}) = \sum_{k,l} w_k^j \, z_l^{q-1-j} \, \langle u_k, A v_l \rangle^2 . $$
由加权平均不等式$\lvert w \rvert^j \lvert z \rvert^{q-1-j} \le \frac{j}{q-1} \lvert w \rvert^{q-1} + \frac{q-1-j}{q-1} \lvert z \rvert^{q-1}$。第一组权重的和为$j$，第二组权重的和也为$\frac q2$。由于$q - 1$是偶数，我们可以省略绝对值，且
$$ \operatorname{tr}\big( A(W^q - Z^q) \big) \le 2 \cdot \frac q2 \sum_{k,l} (w_k^{q-1} + z_l^{q-1}) \langle u_k, A v_l \rangle^2 = q \operatorname{tr}\big( A^2 (W^{q-1} + Z^{q-1}) \big) . $$

2. 设 $q = 2p - 1$。则 $\operatorname{tr} S^{2p} = \sum_i \varepsilon_i \operatorname{tr}(A_i S^q)$。固定 $i$及其他符号，令 $W$ 和 $Z$ 分别为 $S$ 在 $\varepsilon_i = 1$ 和 $\varepsilon_i = -1$ 处的取值。因此 $W - Z = 2A_i$，且由第1部分可知，对 $\varepsilon_i$ 的平均值为
$$ \frac12 \operatorname{tr}\big( A_i (W^q - Z^q) \big) \le q \cdot \frac12 \operatorname{tr}\big( A_i^2 (W^{q-1} + Z^{q-1}) \big) , $$
这就是$q$乘以$\operatorname{tr}(A_i^2 S^{q-1})$除以$\varepsilon_i$。对其他符号取平均，并对$i$求和。

3. 设$V$和$T$为半正定矩阵，其特征值分别为$\nu_k$和$\tau_l$，对应的正交归一化特征向量为$x_k$和$y_l$。权重$c_{kl} = \langle x_k, y_l \rangle^2$在$k$和$l$上的和为$1$。对于$p > 1$和$p' = \frac{p}{p-1}$，在具有这些权重的有限对集$(k, l)$上，@thm:lsp-holder成立。
$$ \operatorname{tr}(VT) = \sum_{k,l} c_{kl} \nu_k \tau_l \le \Big( \sum_{k,l} c_{kl} \nu_k^p \Big)^{1/p} \Big( \sum_{k,l} c_{kl} \tau_l^{p'} \Big)^{1/p'} = (\operatorname{tr} V^p)^{1/p} (\operatorname{tr} T^{p'})^{1/p'} . $$
$p = 1$ 第2部分是命题。对于 $p > 1$，取 $T = S^{2p-2}$，因此得到 $T^{p'} = S^{2p}$。由 $m = \mathbb{E} \operatorname{tr} S^{2p}$ 和凹函数的 Jensen 不等式，$x^{1/p'}$ 的第2部分得到 $m \le (2p - 1) (\operatorname{tr} V^p)^{1/p} m^{1/p'}$。若 $m > 0$，除以 $m^{1/p'}$ 并取 $p$ 次幂。若 $m = 0$，则无需证明。

4. 由于$\lVert S \rVert^{2p} \le \operatorname{tr} S^{2p}$和$\operatorname{tr} V^p \le n \sigma^{2p}$，得到$\mathbb{E} \lVert S \rVert \le m^{1/(2p)} \le \sqrt{2p - 1} \; n^{1/(2p)} \sigma$。对于$p = \max(1, \lceil \log n \rceil)$，有$n^{1/(2p)} \le \sqrt e$和$2p - 1 \le 1 + 2 \log n$。所以$\mathbb{E} \lVert S \rVert \le \sqrt{e(1 + 2 \log n)} \, \sigma$。

兰兰证明了$(2p - 1)^p$可以被$(2p - 1)!! = 1 \cdot 3 \cdots (2p - 1)$替代，对于高斯变量@buchholz2001以及符号@buchholz2005成立。不存在对所有$N$都成立的更小常数。取$n = 1$和$A_i = N^{-1/2}$。由于$N \to \infty$，左边趋向于一个$N(0, 1)$变量的阶为$2p$的矩，其值为$(2p - 1)!!$。
:::

::: solution exr:mci-families
对软件包进行测试需要 $100$ 次抽样。对于 Toeplitz 矩阵族，$\sigma = 3.317, 4.796, 6.856$；对于完整矩阵族，$\sigma = \sqrt n$。

| $n$ | 对角矩阵族 | Toeplitz 矩阵族 | 完整矩阵族 | 界 $\sqrt{2 \log(2n)}$ |
| --- | --- | --- | --- | --- |
| $8$ | $1$ | $1.56$ | $1.63$ | $2.35$ |
| $16$ | $1$ | $1.67$ | $1.78$ | $2.63$ |
| $32$ | $1$ | $1.80$ | $1.85$ | $2.88$ |

对于对角矩阵族，范数在每次抽样中都是 $\sigma$。因此，该族对符号变量不需要对数因子，但对高斯变量需要一个（@ex:mci-gaussian-diagonal）。对于完整矩阵族，比值是有界的；这一点由 @ex:mci-gaussian-full 的符号版本的证明得出。Toeplitz 矩阵族的数值接近完整矩阵族的数值，因此这些数值无法告诉我们，当 $n$ 很大时，Toeplitz 矩阵族的比值是否有界。事实上，它并不有界。根据 Mark Meckes 的一个定理 [@meckes2007]，范数的均值量级为 $\sqrt{n \log n}$，且 $\sigma \le \sqrt{2n}$。
:::

::: solution exr:mci-lean-congruence
该顺序表示 $B - A$ 是半正定的。Mathlib 中有一种合同关系：左边是 $C$，右边是共轭转置。对于实对称矩阵，这又变成了 $C$。

```lean
open scoped MatrixOrder

example {n : Type*} [Fintype n] (A B C : Matrix n n ℝ) (hC : C.IsSymm) (h : A ≤ B) :
    C * A * C ≤ C * B * C := by
  rw [Matrix.le_iff] at h ⊢
  have h1 := h.mul_mul_conjTranspose_same C
  rw [Matrix.conjTranspose_eq_transpose_of_trivial, hC.eq] at h1
  rwa [Matrix.mul_sub, Matrix.sub_mul] at h1
```
:::
