---
title: GMRES 与多项式逼近
---

$\mathcal{K}_k(A, r_0)$中的每个向量都是$q(A) r_0$，其中$q$是次数小于$k$的多项式。所以$x_0 + \mathcal{K}_k$的每个残差都可以写成$r_0 - A q(A) r_0 = p(A) r_0$，其中$p(z) = 1 - z q(z)$。

::: definition def:gmr-residual-polynomial (残差多项式)
设$\mathcal{P}_k^0$为所有次数不超过$k$、且满足$p(0) = 1$的实系数多项式$p$的集合。GMRES 第$k$步的**残差多项式**是$p_k \in \mathcal{P}_k^0$，满足$r_k = p_k(A) r_0$。
:::

所以GMRES解决了一个近似问题。
$$ \lVert r_k \rVert = \min_{p \in \mathcal{P}_k^0} \lVert p(A) r_0 \rVert . $$ {#eq:gmr-minpoly}
共轭梯度法求解的是同一个问题，不过用的是误差的$A$-范数（@prop:itm-cg-polynomial）。

::: proposition prop:gmr-finite (单调且有限)
GMRES 的残差范数不会增加。如果 $d$是 $r_0$关于 $A$的最小多项式的次数，则 $r_d = 0$。
:::

::: proof
$\mathcal{P}_{k - 1}^0 \subseteq \mathcal{P}_k^0$，所以@eq:gmr-minpoly中的最小值随$k$增大不增。设$\mu$是次数为$d$、满足$\mu(A) r_0 = 0$的首一多项式。若$\mu(0) = 0$，则$\mu(z) = z \nu(z)$；由$A \nu(A) r_0 = 0$得$\nu(A) r_0 = 0$，而$\deg \nu < d$，这与$d$的选择矛盾。因此$p = \mu / \mu(0)$属于$\mathcal{P}_d^0$，并且$p(A) r_0 = 0$。
:::

## 用特征值给出界限

::: theorem thm:gmr-diagonalizable (特征值界)
设$A = X \Lambda X^{-1}$，其中$\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$，并设$\kappa(X) = \lVert X \rVert \lVert X^{-1} \rVert$。则
$$ \frac{\lVert r_k \rVert}{\lVert r_0 \rVert} \le \kappa(X) \min_{p \in \mathcal{P}_k^0} \max_{i} \lvert p(\lambda_i) \rvert . $$ {#eq:gmr-eigbound}
:::

::: proof
对任意$p \in \mathcal{P}_k^0$，有$p(A) = X p(\Lambda) X^{-1}$和$\lVert p(\Lambda) \rVert = \max_i \lvert p(\lambda_i) \rvert$，所以$\lVert r_k \rVert \le \lVert p(A) r_0 \rVert \le \kappa(X) \max_i \lvert p(\lambda_i) \rvert \, \lVert r_0 \rVert$。再对$p$取最小值。
:::

对于正规矩阵，$X$可以取酉矩阵，因此$\kappa(X) = 1$，该界只依赖于特征值。对于非正规矩阵，$\kappa(X)$可能非常大，例如@sec:gmr-opening中的矩阵$A_2$，这时该界说明不了什么。

对于正规矩阵，只有当$p$在每个$r_0$分量较大的特征值处都很小时，$\lVert p(A) r_0 \rVert$才小，并且$p(0) = 1$。@fig:gmr-polynomial展示了带有 40 个均匀分布在$[1, 4]$上的特征值的对角矩阵$A$所对应的$\lvert p_k \rvert$：在谱上，当$k = 2, 4, 8$时，$\lvert p_k \rvert$分别保持在 0.32、0.048 和$5.1 \cdot 10^{-4}$以下。$p_k$的根都位于$[1, 4]$中。

::: figure fig:gmr-polynomial {fig=c3-gmr-polynomial width=0.85}
GMRES 的残差多项式$p_2$、$p_4$和$p_8$，对应$A = \operatorname{diag}(\lambda_1, \dots, \lambda_{40})$。其中$\lambda_i$在$[1, 4]$上等间距分布（圆点处），且$b$的各分量相等。曲线在根处下探到 0。
:::

对$p$作一个简单选择，就能得到收敛速率。

::: proposition prop:gmr-disc (特征值位于圆盘内)
若可对角化的$A$的每个特征值都位于圆盘$\lvert z - c \rvert \le \rho$内，且$\rho < \lvert c \rvert$，则$\lVert r_k \rVert / \lVert r_0 \rVert \le \kappa(X) (\rho / \lvert c \rvert)^k$。
:::

证明时在@eq:gmr-eigbound中取$p(z) = (1 - z / c)^k$（@exr:gmr-disc）。这个$p$的所有根都位于中心$c$处。若$c$不是实数，则$\operatorname{Re} p \in \mathcal{P}_k^0$，$\lVert (\operatorname{Re} p)(A) r_0 \rVert \le \lVert p(A) r_0 \rVert$，所以该界仍成立。若圆盘包含 0，则得不到界，因为对每个$p \in \mathcal{P}_k^0$都有$\lvert p(0) \rvert = 1$。@fig:gmr-discs说明该速率可以是精确的：对于特征值分布在以 1 为中心、半径为 0.5 和 0.9 的圆$\lvert z - 1 \rvert = 0.5$和$0.9$上的正规矩阵，残差仍略低于$0.5^k$和$0.9^k$。

::: figure fig:gmr-discs {fig=c3-gmr-discs width=0.9}
(a) 两个 200 阶正规矩阵的特征值，分别位于以 1 为中心、半径为 0.5 和 0.9 的圆上。(b) GMRES 的残差，以及@prop:gmr-disc给出的速率$0.5^k$和$0.9^k$（虚线），其中$\kappa(X) = 1$。它们分别在第 20 步和第 124 步达到$10^{-6}$。
:::

## 值域

$A$的值域是$W(A) = \{ x^{*} A x : x \in \mathbb{C}^n, \lVert x \rVert = 1 \}$。它是一个包含全部特征值的凸集（@thm:ept-toeplitz-hausdorff）。它的实部由对称部分$M = (A + A^{\mathsf T}) / 2$决定：对实向量$x$，有$x^{\mathsf T} A x = x^{\mathsf T} M x$。

::: theorem thm:gmr-elman (埃尔曼界)
若$M = (A + A^{\mathsf T}) / 2$正定，且最小特征值为$\mu$，则
$$ \lVert r_k \rVert \le \Bigl( 1 - \frac{\mu^2}{\lVert A \rVert^2} \Bigr)^{k / 2} \lVert r_0 \rVert . $$ {#eq:gmr-elman}
:::

::: proof
只需证明$\lVert r_k \rVert^2 \le (1 - \mu^2 / \lVert A \rVert^2) \lVert r_{k - 1} \rVert^2$，因为 GMRES 在第$k$步可以取$x_{k - 1} + \alpha r_{k - 1}$。该向量属于$x_0 + \mathcal{K}_k$，所以
$$ \lVert r_k \rVert^2 \le \lVert r - \alpha A r \rVert^2 = \lVert r \rVert^2 - 2 \alpha \, r^{\mathsf T} A r + \alpha^2 \lVert A r \rVert^2 , \qquad r = r_{k - 1} . $$
这里$r^{\mathsf T} A r = r^{\mathsf T} M r \ge \mu \lVert r \rVert^2$，并且$\lVert A r \rVert \le \lVert A \rVert \lVert r \rVert$。取$\alpha = \mu / \lVert A \rVert^2$，则右端至多为$(1 - 2 \mu^2 / \lVert A \rVert^2 + \mu^2 / \lVert A \rVert^2) \lVert r \rVert^2$。
:::

埃尔曼在论文 [@elman1982] 中证明了这个界。证明每次只前进一步，所以该界对重启 GMRES 也成立（@exr:gmr-elman-restart）。数$\mu$是当$W(A)$位于右半平面时，0 到$W(A)$左侧边界的距离。

@fig:gmr-elman展示了一个典型情形。这里$\mu = 0.313$，$\lVert A \rVert = 1.715$，所以埃尔曼的速率是每步$0.983$。实测残差在第 10 步为$7.2 \cdot 10^{-4}$，在第 20 步为$2.6 \cdot 10^{-7}$，速率约为$0.5$。取$\kappa(X) = 204$的圆盘界给出了正确的速率。埃尔曼界是安全的，但离精确值很远。

::: figure fig:gmr-elman {fig=c3-gmr-elman width=0.9}
100 阶矩阵$A = I + 0.5 G$，其中$G$的元素是方差为$1/100$的随机数。(a) 值域、位于圆盘$\lvert z - 1 \rvert \le 0.52$内的 100 个特征值，以及直线$\operatorname{Re} z = \mu$。(b) GMRES 残差，与埃尔曼界以及@prop:gmr-disc的界$\kappa(X) \, 0.52^k$作对比。
:::

## 伪谱

对于$\varepsilon > 0$，$\varepsilon$伪谱是$\Lambda_\varepsilon(A) = \{ z \in \mathbb{C} : \lVert (z I - A)^{-1} \rVert > 1 / \varepsilon \}$，在特征值处有$\lVert (z I - A)^{-1} \rVert = \infty$。它是所有$A + E$满足$\lVert E \rVert < \varepsilon$[@trefethen2005]的特征值的集合。

::: theorem thm:gmr-pseudospectral (伪谱界)
设$\Gamma$为若干条闭合曲线的有限并集，总长度为$L$，围成$\Lambda_\varepsilon(A)$，并在$\lVert (z I - A)^{-1} \rVert \le 1 / \varepsilon$上。则
$$ \frac{\lVert r_k \rVert}{\lVert r_0 \rVert} \le \frac{L}{2 \pi \varepsilon} \min_{p \in \mathcal{P}_k^0} \max_{z \in \Gamma} \lvert p(z) \rvert . $$ {#eq:gmr-pseudo}
:::

::: proof
$\Gamma$包含每一个特征值，因此对于每个多项式 $p$，矩阵的柯西积分公式给出
$$ p(A) = \frac{1}{2 \pi i} \oint_\Gamma p(z) (z I - A)^{-1} \, dz . $$
积分的范数不超过范数的积分，所以$\lVert p(A) \rVert \le \frac{L}{2 \pi} \max_{\Gamma} \lvert p \rvert \cdot \frac{1}{\varepsilon}$。把它用于$\lVert r_k \rVert \le \lVert p(A) \rVert \lVert r_0 \rVert$，再对$p$取最小值。
:::

$\varepsilon$小会使常数变大，$\varepsilon$大又会使集合变大。要在这两项之间权衡 [@trefethenbau1997]。

@fig:gmr-pseudospectra展示了一个对流-扩散型矩阵。它的特征值$2 + 1.6 \cos(j \pi / 41)$是实数，位于$[0.4, 3.6]$内。区间上的切比雪夫多项式给出速率$0.5$（@thm:itm-cg-chebyshev），但$\kappa(X) > 10^{11}$。残差在前 30 步里始终高于$0.45$。伪谱解释了原因：当$\varepsilon = 10^{-2}$时，$\Lambda_\varepsilon$是一个椭圆，它从$0.1$一直延伸到$3.9$，靠近 0，并且位于圆盘$\lvert z - 2 \rvert \le 1.93$内。取这条曲线为$\Gamma$，并取$p(z) = (1 - z / 2)^k$，界按$0.965^k$衰减，与 GMRES 的实际表现接近。

::: figure fig:gmr-pseudospectra {fig=c3-gmr-pseudospectra width=0.9}
40阶的矩阵$\operatorname{tridiag}(-1.6, 2, -0.4)$。（a）其特征值在$[0.4, 3.6]$中，以及$\Lambda_\varepsilon$的边界对应于$\varepsilon = 10^{-2}, 10^{-4}, 10^{-6}, 10^{-8}$。（b）GMRES残差相对于$0.5^k$，符合特征值所指示的收敛速率。
:::

::: check chk:gmr-polynomial
1. 为什么$x_0 + \mathcal{K}_k(A, r_0)$的每个残差都可以写成$p(A) r_0$的形式，其中$p(0) = 1$？
2. 为什么以 0 为中心的特征值圆盘不提供界限？
3. 在@thm:gmr-pseudospectral中，当$\varepsilon \to 0$时，哪里出了问题？
:::
