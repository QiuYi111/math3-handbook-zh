---
title: 特征函数展开
---

大小为$n$的对称矩阵具有一组正交归一的特征向量，每个向量都是其在这些特征向量上的分量之和。对于一个正规的斯蒂尔-刘维尔问题，归一化的特征函数$\varphi_1, \varphi_2, \dots$构成$\langle \cdot , \cdot \rangle_w$的一个无穷正交归一集合。本节证明它们是完备的：每一个连续函数都可以表示为其在这些特征函数上的分量之和$\langle f, \varphi_k \rangle_w \varphi_k$，在平均意义下成立，当$f$足够光滑时，还能一致收敛。所使用的工具是第七章的格林函数，它将微分算子转化为一个紧积分算子。本节中所有函数均为实函数。

## 格林算子

我们可以假设$0$不是特征值，甚至假设$\lambda_1 > 0$。事实上，把$q$换成$q + c w$（其中$c$为常数），方程就变为$L y + c w y = (\lambda + c) w y$。这样特征函数不变，每个特征值平移$c$；对于$c > -\lambda_1$，平移后的特征值全为正。于是由@thm:bvp-alternative，问题$L y = g$连同条件@eq:strm-conditions，对每个连续的$g$都有唯一解。把@prop:bvp-green-symmetric用于算子$-L = (p y')' - q y$的形式@eq:bvp-self-adjoint，得到
$$ y(t) = \int_a^b G(t, s) \, g(s) \, ds $$
正方形$[a, b]^2$上有连续核$G(t, s) = G(s, t)$。

::: proposition prop:strm-green-compact (格林算子)
设 $\lambda_1 > 0$，对于在 $[a, b]$ 上连续的 $f$，令
$$ K f(t) = \int_a^b G(t, s) \, f(s) \, w(s) \, ds . $$ {#eq:strm-green-operator}
于是：

1. $y = K f$是满足$L y = w f$及条件@eq:strm-conditions的解。因此，当且仅当$\varphi$是特征值为$1/\mu$的特征函数时，$K \varphi = \mu \varphi$在$\mu \ne 0$和$\varphi \ne 0$下成立，且$K f = 0$仅在$f = 0$时成立。
2. $K$是对称的：$\langle K f, g \rangle_w = \langle f, K g \rangle_w$。
3. 存在常数$M$，使得$\max |K f| \le M \| f \|_w$；而且，每个满足$\| f_n \|_w \le 1$的序列$f_n$都有子列，使$K f_n$在$[a, b]$上一致收敛。
:::

::: proof
第一部分是解公式，取$g = w f$。若$K f = 0$，则$w f = L(K f) = 0$；由于$w > 0$，又有$f = 0$。第二部分由Fubini定理和$G(t, s) = G(s, t)$推出：两边都等于$\int\!\!\int G(t, s) f(s) g(t) w(s) w(t) \, ds \, dt$。

第三部分，将@thm:cip-cauchy-schwarz应用于$G(t, \cdot)$与$f$的加权内积：
$$ \begin{gathered} |K f(t)| \le \Big( \int_a^b G(t, s)^2 \, w(s) \, ds \Big)^{1/2} \| f \|_w , \\[6pt] |K f(t) - K f(t')| \le \Big( \int_a^b \big( G(t, s) - G(t', s) \big)^2 w(s) \, ds \Big)^{1/2} \| f \|_w . \end{gathered} $$
第一个估计给出$M$。由于$G$在正方形上一致连续，当$|t - t'|$很小时，第二个积分很小，且与$s$无关（一致地）。因此函数$K f_n$有界且等度连续，由@thm:asc-arzela-ascoli得到所需子列。
:::

第三部分是@thm:asc-integral-operator的加强形式。在那里，算子作用于$C[a, b]$，用上确界范数。这里在$f$一侧，用较弱的范数$\| \cdot \|_w$就够了。这一点很重要，因为对于一般的连续$f$，特征函数展开在$\| \cdot \|_w$中收敛，但在上确界范数下不一定收敛。

## 完备性

在有限维对称情形中，特征向量是$\langle K f, f \rangle$在单位球面上的最大点。同样的方法对$K$也适用，只是用紧性代替紧球面。

::: theorem thm:strm-expansion (按特征函数展开)
设$\varphi_1, \varphi_2, \dots$为一个正规斯蒂尔-刘维尔问题的特征函数，按$\| \varphi_k \|_w = 1$归一化，对于在$[a, b]$上连续的$f$，定义$c_k = \langle f, \varphi_k \rangle_w$。

1. 若 $c_k = 0$ 对所有 $k$ 成立，则 $f = 0$。
2. 部分和$S_N f = \sum_{k \le N} c_k \varphi_k$在范数$\| \cdot \|_w$下收敛于$f$，且$\sum_k c_k^2 = \| f \|_w^2$成立。
3. 若$f$属于$C^2$类并满足条件@eq:strm-conditions，则$\sum_k c_k \varphi_k$在$[a, b]$上绝对且一致收敛于$f$。
:::

::: proof
平移$q$，使$\lambda_1 > 0$成立。这不改变$\varphi_k$，且由@prop:strm-green-compact，有$K \varphi_k = \varphi_k / \lambda_k$。

第一部分：设$V$为连续函数$f$的集合，且对所有$k$满足$\langle f, \varphi_k \rangle_w = 0$。对于$f \in V$、$\langle K f, \varphi_k \rangle_w = \langle f, K \varphi_k \rangle_w = \langle f, \varphi_k \rangle_w / \lambda_k = 0$，有$K$将$V$映射到$V$。设
$$ m = \sup \big\{ |\langle K f, f \rangle_w| : f \in V , \ \| f \|_w = 1 \big\} , $$
由估计$M$，它是有限的。对满足$1$的$f, g \in V$，$K$的对称性给出$4 \langle K f, g \rangle_w = \langle K(f + g), f + g \rangle_w - \langle K(f - g), f - g \rangle_w \le m \big( \| f + g \|_w^2 + \| f - g \|_w^2 \big) = 4 m$。结合$g = K f / \| K f \|_w$，这表明在$V$上有$\| K f \|_w \le m \| f \|_w$。若$m = 0$，则$K f = 0$，从而对每个$f \in V$都有$f = 0$，于是第一部分成立。

假设$m > 0$，选取$f_n \in V$，使$\| f_n \|_w = 1$和$\langle K f_n, f_n \rangle_w \to \mu$成立，其中$|\mu| = m$。由@prop:strm-green-compact，可假设$K f_n \to g$一致成立。现在
$$ \| K f_n - \mu f_n \|_w^2 = \| K f_n \|_w^2 - 2 \mu \langle K f_n, f_n \rangle_w + \mu^2 \le 2 m^2 - 2 \mu \langle K f_n, f_n \rangle_w \to 0 . $$
所以在$\| \cdot \|_w$中有$\mu f_n \to g$，且$\| g \|_w = |\mu| = m > 0$。估计$M$给出$K(\mu f_n) \to K g$一致成立，而$K(\mu f_n) = \mu K f_n \to \mu g$。因此$K g = \mu g$，结合$g \ne 0$，$g$是特征值为$1/\mu$的特征函数。此外，对所有$k$都有$\langle g, \varphi_k \rangle_w = \lim \mu \langle f_n, \varphi_k \rangle_w = 0$。但由@thm:strm-oscillation和@prop:strm-simple，$g$是某个$\varphi_j$的倍数，而$\langle g, \varphi_j \rangle_w = 0$迫使$g = 0$。这个矛盾表明$m = 0$。

第三部分。设$h = L f / w$，它连续。由@prop:strm-green-compact的第一部分，$f = K h$，且$c_k = \langle K h, \varphi_k \rangle_w = \langle h, \varphi_k \rangle_w / \lambda_k = d_k / \lambda_k$。由@prop:cip-bessel，$\sum_k d_k^2 \le \| h \|_w^2$。对固定的$t$，$G(t, \cdot)$的系数是$\langle G(t, \cdot), \varphi_k \rangle_w = K \varphi_k(t) = \varphi_k(t) / \lambda_k$，贝塞尔不等式再次给出
$$ \sum_k \frac{\varphi_k(t)^2}{\lambda_k^2} \le \int_a^b G(t, s)^2 \, w(s) \, ds \le M^2 . $$
由求和的柯西–施瓦茨不等式，$\sum_{k \ge N} |c_k \varphi_k(t)| \le \big( \sum_{k \ge N} d_k^2 \big)^{1/2} M$，它在$t$上一致趋于$0$。所以级数绝对且一致收敛到连续函数$u$。逐项积分得$\langle u, \varphi_k \rangle_w = c_k$，因此$u - f$属于$V$，由第一部分得$u = f$。

第二部分。和$S_N f$是$f$在$\varphi_1, \dots, \varphi_N$的张成空间上的正交投影，所以它是这个张成空间中离$f$最近的点（@thm:best-approximation），且$\| f - S_N f \|_w^2 = \| f \|_w^2 - \sum_{k \le N} c_k^2$。设$\varepsilon > 0$。存在$C^2$类函数$u$，它在$a$和$b$附近为零，且满足$\| f - u \|_w < \varepsilon$：由@thm:sw-weierstrass，取一个在上确界范数下接近$f$的多项式。再把它乘以取值于$[0, 1]$的$C^2$函数，该函数在两端附近为$0$，在两端两个短区间外为$1$。这样的$u$满足所有条件@eq:strm-conditions，所以由第三部分，$S_N u \to u$一致成立。对于大的$N$，
$$ \| f - S_N f \|_w \le \| f - S_N u \|_w \le \| f - u \|_w + \| u - S_N u \|_w < 2 \varepsilon . $$
所以 $\| f - S_N f \|_w \to 0$，上面的公式给出 $\sum_k c_k^2 = \| f \|_w^2$。
:::

级数$\sum_k c_k \varphi_k$是$f$的**特征函数展开**，第二部分是它的帕塞瓦尔等式。对$[0, 1]$上满足狄利克雷条件的$-y'' = \lambda y$，$\varphi_k = \sqrt2 \sin k\pi t$，该定理给出了第7章在@ex:bvp-sine-series中假定的傅里叶正弦级数的收敛性。在诺伊曼条件下，它给出余弦级数。周期条件不是分离型的，其特征值未必是单重的，但类似的证明对它们也成立。N8单独讨论傅里叶级数。

## 变密度弦的展开

对于@ex:strm-euler中的弦，特征函数$y_k = \sqrt{1 + t} \sin\big( k\pi \ln(1 + t) / \ln 2 \big)$满足$\| y_k \|_w^2 = \frac{\ln 2}{2}$，这是通过代换$s = \ln(1 + t)/\ln 2$得到的。@fig:strm-expansion显示了帐篷函数$f(t) = \min(t, 1 - t)$的展开，系数为$c_k = \langle f, y_k \rangle_w / \| y_k \|_w^2$。前四个是$0.3279$、$-0.0436$、$-0.0266$和$0.0188$。与帐篷函数的正弦级数不同，偶数系数不是$0$，因为特征函数不关于$t = \frac12$对称。部分和的最大误差在$N = 1$时为$0.113$，在$N = 3$时为$0.063$，在$N = 15$时为$0.014$，总是出现在角点处。帐篷函数有角点，所以不属于$C^2$类，第三部分不适用。但收敛仍是一致的，如同@exr:bvp-fourier-tent中帐篷函数的正弦级数。

::: figure fig:strm-expansion {fig=n4-strm-expansion width=1.0}
帐篷函数$f(t) = \min(t, 1 - t)$（灰色）及其按弦$-y'' = \lambda y / (1 + t)^2$的特征函数展开的部分和，满足$y(0) = y(1) = 0$；分别为$N = 1$（点线）、$3$（虚线）和$15$（实线）。最大误差为$0.113$、$0.063$和$0.014$；当$N = 15$时，范数$\| \cdot \|_w$中的误差低于$0.003$。
:::

## 用展开法解方程

展开能对角化$L$，因为一组特征向量构成的基能对角化一个对称矩阵。设$\lambda$不是特征值，且$g$是连续的。若$y$是满足$L y - \lambda w y = w g$的解，并满足初始条件，则拉格朗日恒等式给出$\langle y, \varphi_k \rangle_w (\lambda_k - \lambda) = \langle g, \varphi_k \rangle_w$，所以
$$ y = \sum_k \frac{\langle g, \varphi_k \rangle_w}{\lambda_k - \lambda} \, \varphi_k . $$ {#eq:strm-resolvent}
同样地，端点为@eq:strm-conditions的杆，其热方程$c(t) u_\tau = (k(t) u_t)_t$的解为$u(t, \tau) = \sum_k a_k e^{-\lambda_k \tau} \varphi_k(t)$，其中$a_k$是初始温度在权$c$下的系数。每个模态按各自的速率衰减；时间很长时，没有零点的第一模态会压过其他模态。这就是分离变量法，N9在此基础上展开。

::: check chk:strm-expansion
1. 为什么可以把$q$平移为$q + c w$，而不改变本征函数？
2. 求$f = \sin \pi t + 3 \sin 2\pi t$在狄利克雷弦的特征函数$\sqrt2 \sin k\pi t$下的系数。
3. 对于含$\lambda_1 > 0$的问题，算子$K$的本征值是什么？
:::
