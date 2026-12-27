---
title: 里斯变换
---

球面上最简单的奇函数是坐标$\theta_j$。它们为每个方向提供一个算子。

::: definition def:hcz-riesz-transform (里斯变换) {lean="none: Mathlib has no singular integrals"}
设$c_n = \Gamma(\frac{n+1}{2}) \, \pi^{-(n+1)/2}$。对于$j = 1, \dots, n$，**里斯变换**$R_j$定义为
$$ R_j f(x) = \lim_{\varepsilon \to 0} \, c_n \int_{|y| > \varepsilon} \frac{y_j}{|y|^{n+1}} \, f(x - y) \, dy , $$ {#eq:hcz-riesz-transform}
其中$f \in L^p(\mathbb{R}^n)$时$1 < p < \infty$的极限在$L^p$中取；$f \in L^1(\mathbb{R}^n)$时在测度下取极限。
:::

核是 $K(x) = \Omega(x / |x|) |x|^{-n}$ 与 $\Omega(\theta) = c_n \theta_j$ 的乘积，因此极限存在由 @thm:hcz-main 所保证。对于 $n = 1$、$2$、$3$，常数分别为 $c_1 = \frac1\pi = 0.3183$、$c_2 = \frac{1}{2\pi} = 0.1592$ 和 $c_3 = \frac{1}{\pi^2} = 0.1013$。对于 $n = 1$，算子 $R_1$ 是希尔伯特变换。

::: proposition prop:hcz-riesz-symbol (里斯变换的符号) {lean="none: new; Mathlib has the multipliers of tempered distributions, but no Riesz transforms"}
在$L^2(\mathbb{R}^n)$上，算子$R_j$的乘子为$-i \xi_j / |\xi|$。对于$1 < p < \infty$和$f \in L^p(\mathbb{R}^n)$
$$ \sum_{j=1}^n R_j^2 f = -f . $$ {#eq:hcz-riesz-squares}
:::

::: proof
由@prop:hcz-symbol，乘子为$-\frac{i\pi}{2} c_n V_j(\omega)$，其中向量$V(\omega) = \int \theta \operatorname{sgn}(\omega \cdot \theta) \, d\sigma$。每个固定$\omega$的正交映射也固定$V(\omega)$，这由$\sigma$的不变性可得。所以$V(\omega) = a_n \omega$，其中$a_n = \omega \cdot V(\omega) = \int |\omega \cdot \theta| \, d\sigma = \int |\theta_1| \, d\sigma$。为了求$a_n$，我们用两种方法在$\mathbb{R}^n$上积分$|x_1| e^{-\pi |x|^2}$：
$$ \frac1\pi = 2 \int_0^\infty t e^{-\pi t^2} dt = a_n \int_0^\infty r^n e^{-\pi r^2} dr = a_n \, \frac{\Gamma(\frac{n+1}{2})}{2 \pi^{(n+1)/2}} = \frac{a_n c_n}{2} . $$ {#eq:hcz-riesz-constant}
所以$a_n c_n = \frac2\pi$，乘子为$-i \omega_j$。乘子的平方和为$-1$。这给出@eq:hcz-riesz-squares在$L^2$上成立，并由连续性推广到$L^p$，其中$L^2 \cap L^p$是稠密的。
:::

::: corollary cor:hcz-riesz-norm (不依赖于维度的范数) {lean="none: new; Mathlib has no Riesz transforms and no bound for the Hilbert transform on Lp"}
设$1 < p < \infty$。对所有$n$和$j$，有$\lVert R_j f \rVert_p \le \lVert H \rVert_p \lVert f \rVert_p$，其中$f \in L^p(\mathbb{R}^n)$。对$u \in \mathcal{S}(\mathbb{R}^n)$及所有$i$和$j$，
$$ \partial_i \partial_j u = -R_i R_j \Delta u , \qquad \lVert \partial_i \partial_j u \rVert_p \le \lVert H \rVert_p^2 \, \lVert \Delta u \rVert_p . $$ {#eq:hcz-second-derivatives}
:::

::: proof
由@eq:hcz-riesz-constant和$\int |c_n \theta_j| \, d\sigma = c_n a_n = \frac2\pi$，并由@thm:hcz-rotations得到因子$\frac\pi2 \cdot \frac2\pi = 1$。$-R_i R_j$的乘子为$\xi_i \xi_j / |\xi|^2$，所以该恒等式为@eq:hcz-second-symbol。现在将第一个界使用两次。
:::

这解答了@eq:hcz-question。对于每个$p$，当满足$1 < p < \infty$时，所有二阶导数均被拉普拉斯算子所控制，且在所有维度下仅需一个常数。对于$p = 2$，该常数为$1$，如@eq:hcz-second-l2所示。

里斯变换是$H$在$\mathbb{R}^n$上的恰当类比，因为它们像坐标一样变换。回想$f_\rho(x) = f(\rho x)$。

::: proposition prop:hcz-riesz-rotation (随坐标变换的算子) {lean="none: new; Mathlib has no Riesz transforms"}
设 $n \ge 2$，设 $T_1, \dots, T_n$为作用于 $L^2(\mathbb{R}^n)$上的算子，其乘子有界。假设对每个数 $r > 0$及所有 $f$，有 $T_j (f_r) = (T_j f)_r$，且对每个正交矩阵 $\rho = (\rho_{jk})$
$$ T_j (f_\rho) = \sum_{k=1}^n \rho_{kj} \, (T_k f)_\rho \qquad (j = 1, \dots, n) . $$ {#eq:hcz-covariance}
然后存在一个$c \in \mathbb{C}$，对所有$j$有$T_j = c R_j$。瑞斯变换满足这些条件。
:::

在$L^2(\mathbb{R}^n)$上的有界算子具有有界乘子，当且仅当它与平移可交换，正如第3章在线上所用的那样。该命题的证明是@exr:hcz-riesz-rotation。以乘子而言，@eq:hcz-covariance表示$m(\rho\xi) = \rho \, m(\xi)$对$m = (m_1, \dots, m_n)$成立。因此，$m(\xi)$被所有固定$\xi$的$\rho$所固定，且它是$\xi$的倍数。在平面中需要反射：配对$(-R_2, R_1)$满足@eq:hcz-covariance对所有旋转成立。

::: example ex:hcz-square (正方形的里斯变换)
设$f$为$Q = [0, 1]^2$的指示函数。由于$\frac{x_1 - y_1}{|x - y|^3} = \partial_{y_1} \frac{1}{|x - y|}$，可以先对$y_1$积分。对于$x$在$Q$之外且满足$x_1 \ne 0, 1$的情形，
$$ R_1 f(x) = \frac{1}{2\pi} \big( S(x_1 - 1) - S(x_1) \big) , \qquad S(a) = \operatorname{arsinh} \frac{x_2}{|a|} + \operatorname{arsinh} \frac{1 - x_2}{|a|} . $$ {#eq:hcz-square}
同一公式在$Q$内也成立：在所截去的圆$|x - y| = \varepsilon$上，$\frac{1}{|x - y|}$是常数，所以该圆贡献$0$。设$a = |x_1 - 1|$很小且$0 < x_2 < 1$。由$\operatorname{arsinh} t = \log 2t + o(1)$，当$t \to \infty$时，有$R_1 f(x) = \frac1\pi \log \frac1a + O(1)$。所以$R_1 f$在正方形的两边无界，而$f$有界。在$(0.99, 0.5)$处的值为$1.31$，在中心处的值为$0$。@fig:hcz-riesz显示了这一点。
:::

::: figure fig:hcz-riesz {fig=n13-hcz-riesz width=0.95}
指示函数$f$的里斯变换$R_1 f$。左：平面上的值，蓝色为正，红色为负。颜色在高度$\pm 0.05$、$\pm 0.1$、$\pm 0.2$、$\pm 0.4$和$\pm 0.8$处变化。这些值关于直线$x_1 = \frac12$是奇函数。右：在直线$x_2 = \frac12$上的值。在$x_1 = 0$（竖直轴）和$x_1 = 1$（虚线）这两边上，它们像对数那样趋于$-\infty$和$\infty$。
:::

::: check chk:hcz-riesz
1. 证明在$L^2$上有$\langle R_j f, g \rangle = -\langle f, R_j g \rangle$，且当$f$为实数时$R_j f$为实数。
2. 设 $u \in \mathcal{S}(\mathbb{R}^n)$，且设 $\Lambda u$ 的变换为 $2\pi |\xi| \, \hat u(\xi)$。证明 $\partial_j u = -R_j \Lambda u$ 和 $\Lambda u = \sum_j R_j \partial_j u$。
3. 对$f \in L^2$计算$\lVert R_1 f \rVert_2^2 + \dots + \lVert R_n f \rVert_2^2$。
:::
