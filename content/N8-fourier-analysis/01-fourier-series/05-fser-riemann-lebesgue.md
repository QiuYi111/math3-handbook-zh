---
title: 黎曼-勒贝格引理
---

光滑性会带来一定速率的衰减。完全没有光滑性时，系数仍趋向于$0$，但没有确定的速率。这便是**黎曼-勒贝格引理**。黎曼于1854年[@riemann1867]用他的积分证明了这一点，勒贝格则用他的[@lebesgue1906]证明了这一点。

::: theorem thm:fser-riemann-lebesgue (黎曼-勒贝格引理)
对每个$f \in L^1(\mathbb{T})$，
$$ \hat f(n) \to 0 \qquad \text{as } |n| \to \infty . $$
:::

::: proof
先设$f = \mathbf{1}_{[a, b]}$在$[-\pi, \pi]$上，其中$-\pi \le a < b \le \pi$。对$n \ne 0$，
$$ \hat f(n) = \frac{1}{2\pi} \int_a^b e^{-i n \theta} \, d\theta = \frac{e^{-i n a} - e^{-i n b}}{2\pi i n} , \qquad |\hat f(n)| \le \frac{1}{\pi |n|} . $$
所以对每个定义在$[-\pi, \pi]$上的分段常数函数$s = \sum_i c_i \mathbf{1}_{[a_i, b_i]}$，由线性性可得$\hat s(n) \to 0$。

现设$f \in L^1(\mathbb{T})$，$\varepsilon > 0$。用$0$把$f|_{[-\pi, \pi]}$延拓成$L^1(\mathbb{R})$中的函数。由@thm:lsp-dense，存在$\mathbb{R}$上的阶梯函数$s$，使$\int_{\mathbb{R}} |f - s| < \varepsilon$。它在$[-\pi, \pi]$上的限制是阶梯函数，且$\lVert f - s \rVert_1 < \varepsilon / 2\pi$在$L^1(\mathbb{T})$中成立。由@eq:fser-coefficient-bound，
$$ |\hat f(n)| \le |\widehat{(f - s)}(n)| + |\hat s(n)| \le \lVert f - s \rVert_1 + |\hat s(n)| < \varepsilon $$
对所有充分大的$|n|$。
:::

::: lean thm:fser-riemann-lebesgue
:::

N1 对黎曼可积函数$f$的积分$\int_a^b f(x) \sin \lambda x \, dx$证明了同样的结论，其中$\lambda \to \infty$取实数（@exr:ftc-riemann-lebesgue）。@exr:fser-riemann-lebesgue-translation从平移的连续性给出了第二个证明。

@fig:fser-riemann-lebesgue说明其机制。$f(\theta) \cos n\theta$的平均值是$\hat f(n)$的实部（$f$为实值）。当$n$变大时，$f$在$\cos n\theta$的一个周期内变化很小，正负瓣相互抵消。

::: figure fig:fser-riemann-lebesgue {fig=n8-fser-riemann-lebesgue width=0.95}
函数$e^{\theta/2} \cos n\theta$在$(-\pi, \pi)$上，对应$n = 1$、$5$和$20$，位于虚线包络$\pm e^{\theta/2}$之间。这些均值依次为$-0.2930$、$-0.01451$和$0.000915$，即$(-1)^n \sinh(\pi/2) / (2\pi (\frac14 + n^2))$的值。
:::

## 傅里叶映射

由@eq:fser-coefficient-bound及引理可知，映射$f \mapsto \hat f$是有界线性映射
$$ L^1(\mathbb{T}) \to c_0(\mathbb{Z}) , \qquad \sup_n |\hat f(n)| \le \lVert f \rVert_1 , $$
该空间由$\mathbb{Z}$上两端都趋于$0$的序列组成，范数为上确界范数。N7 在实形式下研究了这个映射，系数为$a_k$和$b_k$（@prop:omap-fourier-not-onto）。它在 N7 中证明了：由上面的论证，该映射映入$c_0$；它是单射；由有界逆定理，它不是满射。第1.7节给出了单射性的第二个证明。

## 没有衰减率

::: example ex:fser-slow-decay (系数可以任意缓慢地衰减)
设$\varepsilon_n > 0$且$\varepsilon_n \to 0$。选取$n_1 < n_2 < \dots$，使$\varepsilon_{n_k} \le 2^{-k}$，并令
$$ f(\theta) = \sum_{k = 1}^{\infty} 2^{-k} e^{i n_k \theta} . $$
由界$2^{-k}$和 M 判别法，级数一致收敛，所以$f$在$\mathbb{T}$上连续。按@prop:fser-poisson-coefficients逐项积分，得$\hat f(n_k) = 2^{-k} \ge \varepsilon_{n_k}$对所有$k$成立。所以对无穷多个$n$有$|\hat f(n)| \ge \varepsilon_n$：没有任何趋于$0$的序列能控制每个连续函数的系数。
:::

::: check chk:fser-riemann-lebesgue
1. 求$\mathbf{1}_{[0, \pi/2]}$的系数，并验证它们趋近于$0$。
2. $|\theta|^{-1/2}$是否在$L^1(\mathbb{T})$中？引理对其系数说了什么？
3. 是否存在一个$f \in L^1(\mathbb{T})$，对所有$n$都具有$\hat f(n) = 1$？
:::
