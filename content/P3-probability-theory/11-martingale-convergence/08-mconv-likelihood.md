---
title: 似然比与Kakutani定理
---

设$X_1, X_2, \ldots$在分布律$\mathbb{P}$下是独立标准正态的。在第二个分布律$\mathbb{Q}$下，设它们是独立的$X_k$正态变量，均值为$a_k$，方差为$1$。似然比
$$ L_n = \prod_{k=1}^n \frac{\varphi(X_k - a_k)}{\varphi(X_k)} = \exp\Big( \sum_{k=1}^n \big(a_k X_k - \tfrac12 a_k^2\big) \Big) $$ {#eq:mconv-gauss-ratio}
是一个$\mathbb{P}$-鞅，其期望为$1$，如@exr:mart-likelihood所示，其中$\varphi$是标准正态密度。在$\mathbb{P}$下，$\log L_n$服从均值为$-\frac12 s_n$、方差为$s_n = \sum_{k \le n} a_k^2$的正态分布。Go函数`Likelihood`在$\mathbb{P}$下绘制了$100\,000$条路径，对应于两种$(a_k)$的选择。

1. $a_k = 1/k$，种子$7$，$n = 1000$。这里$s_n = 1.6439$。运行给出$\log L_n$的均值$-0.8291$和方差$1.6323$，对照值分别为$-0.8220$和$1.6439$；还给出$L_n$的样本均值$0.9885$，接近$1$。
2. $a_k = \frac12$，种子$8$，$n = 100$。这里$s_n = 25$。运行给出$\log L_n$的均值$-12.4934$和方差$24.91$，对照值分别为$-12.5$和$25$。$L_n$的样本均值是$0.2814$，而$n = 1000$时是$3.6 \cdot 10^{-30}$。

在第一种情形，$L_n$稳定在一个正随机极限上，其均值为$1$。在第二种情形，$L_n \to 0$，而均值$1$落在太罕见、无法画出的路径上。@fig:mconv-kakutani展示了这两种情形。平方根决定出现哪种情形：$\mathbb{E}\sqrt{L_n} = e^{-s_n/8}$，第一种情形为$0.8142$，第二种为$0.04394$，与样本均值$0.8103$和$0.04143$相对照。

::: figure fig:mconv-kakutani {fig=p3-mconv-kakutani width=1.0 panels=2}
$\mathbb{P}$下$\log L_n$的二十条路径，numpy随机种子$9$。（a）$a_k = 1/k$：每条路径稳定在有限水平。（b）$a_k = \frac12$：各路径沿直线$-n/8$下降，所以$L_n \to 0$。
:::

::: theorem thm:mconv-kakutani (Kakutani乘积定理)
设$\xi_1, \xi_2, \ldots$相互独立，满足$\xi_k \ge 0$和$\mathbb{E}[\xi_k] = 1$，令$M_n = \xi_1 \cdots \xi_n$，并令$\rho_k = \mathbb{E}\sqrt{\xi_k}$。则$M_n \to M_\infty$几乎必然成立，并且：

1. 若$\prod_k \rho_k > 0$，则$(M_n)$一致可积，$M_n \to M_\infty$在$L^1$中成立，且$\mathbb{E}[M_\infty] = 1$；
2. 若$\prod_k \rho_k = 0$，则$M_\infty = 0$几乎必然成立。
:::

::: proof
$(M_n)$是非负鞅（@prop:mart-examples），因此由@prop:mconv-supermartingale知它几乎必然收敛。由Jensen不等式$\rho_k \le \sqrt{\mathbb{E}[\xi_k]} = 1$，所以乘积$\prod_{k \le n} \rho_k$递减至$\rho = \prod_k \rho_k$。每个$\rho_k > 0$，因为$\xi_k \ge 0$且$\mathbb{E}[\xi_k] = 1$，所以$\xi_k$并非几乎必然等于$0$。令$N_n = \prod_{k \le n} \sqrt{\xi_k} / \rho_k$。由@prop:mart-examples的第3部分知它是非负鞅，且$\mathbb{E}[N_n^2] = \prod_{k \le n} \rho_k^{-2}$。

1. 现在 $\mathbb{E}[N_n^2] \le \rho^{-2}$，所以由 @prop:mconv-lp得 $\mathbb{E}[\sup_n N_n^2] \le 4 \rho^{-2}$。由于 $M_n = N_n^2 \prod_{k \le n} \rho_k^2 \le N_n^2$，族 $(M_n)$被一个可积变量支配，且是一致可积的（@prop:pexp-bounded-lp-ui）。@thm:mconv-ui给出了在 $L^1$中的收敛性，因此 $\mathbb{E}[M_\infty] = \lim_n \mathbb{E}[M_n] = 1$。
2. 由@prop:mconv-supermartingale可知，$N_n$几乎必然收敛到有限极限。所以$\sqrt{M_n} = N_n \prod_{k \le n} \rho_k \to 0$几乎必然成立。
:::

对于高斯比，$\xi_k = \varphi(X_k - a_k)/\varphi(X_k)$，配方得
$$ \rho_k = \int \sqrt{\varphi(x - a_k) \, \varphi(x)} \, dx = e^{-a_k^2 / 8} . $$
所以$\prod_k \rho_k > 0$当且仅当$\sum_k a_k^2 < \infty$。于是该定理说明了整个序列的两个分布律$\mathbb{P}$和$\mathbb{Q}$之间的关系。

::: proposition prop:mconv-kakutani-measures (乘积分布律要么等价，要么奇异)
设$\mathbb{P}$和$\mathbb{Q}$是$\mathbb{R}^{\mathbb{N}}$上的两个分布律，在其下坐标$X_k$相互独立；在$\mathbb{P}$下各坐标的分布律为$\mu_k$，在$\mathbb{Q}$下为$\nu_k$。假设$\nu_k = g_k \, \mu_k$，密度为$g_k > 0$，并令$\rho_k = \int \sqrt{g_k} \, d\mu_k$和$L_n = \prod_{k \le n} g_k(X_k)$。

1. 若$\prod_k \rho_k > 0$，则$\mathbb{Q} \ll \mathbb{P}$，密度为$L_\infty = \lim_n L_n$。
2. 如果 $\prod_k \rho_k = 0$，那么 $\mathbb{Q} \perp \mathbb{P}$。
:::

::: proof
设$\mathcal{F}_n = \sigma(X_1, \ldots, X_n)$。在$\mathbb{P}$下，因子$\xi_k = g_k(X_k)$相互独立，且$\mathbb{E}[\xi_k] = 1$和$\mathbb{E}\sqrt{\xi_k} = \rho_k$。对$A \in \mathcal{F}_n$，$\mathbb{Q}(A) = \mathbb{E}_{\mathbb{P}}[L_n ; A]$，因为两边都是前$n$个坐标的乘积分布律。此恒等式也说明$(L_n)$是$(\mathcal{F}_n)$下关于$\mathbb{P}$的鞅，因为对$A \in \mathcal{F}_n$有$\mathbb{E}_{\mathbb{P}}[L_{n+1} ; A] = \mathbb{Q}(A) = \mathbb{E}_{\mathbb{P}}[L_n ; A]$。

1. 由@thm:mconv-kakutani，在$L^1(\mathbb{P})$中代入$L_n \to L_\infty$，所以由@thm:mconv-ui得$L_n = \mathbb{E}_{\mathbb{P}}[L_\infty \mid \mathcal{F}_n]$。因此在π-系统$\bigcup_n \mathcal{F}_n$中，对$A$有$\mathbb{Q}(A) = \mathbb{E}_{\mathbb{P}}[L_\infty ; A]$。两边都是$A$中的概率测度，故在产品σ-代数（N6，@thm:salg-pi-lambda）上一致。
2. 由 @thm:mconv-kakutani、$L_n \to 0$、$\mathbb{P}$ 几乎必然成立。在 $\mathbb{Q}$ 下，因子 $1/g_k(X_k)$ 与均值 $\int g_k^{-1} \, d\nu_k = 1$ 和 $\int g_k^{-1/2} \, d\nu_k = \rho_k$ 相互独立。因此，由定理再次可知，$1/L_n \to 0$ $\mathbb{Q}$ 几乎必然成立。事件 $\{L_n \to 0\}$ 在 $\mathbb{P}$ 下的概率为 $1$，而在 $\mathbb{Q}$ 下的概率为 $0$。
:::

这就是**卡库塔尼二分法**[@kakutani1948]：两个因子的乘积分布要么等价，要么奇异，不存在中间情形。对于高斯平移，当$\sum_k a_k^2 < \infty$时，有$\mathbb{Q} \ll \mathbb{P}$，由对称性也有$\mathbb{P} \ll \mathbb{Q}$。当$\sum_k a_k^2 = \infty$时，两个分布落在不相交的序列集合上，一个能观测整个序列的检验可以无误差地区分它们。在第一种情形下，无论序列多长，都没有检验能做到这一点。

## 用鞅证明拉东–尼科迪姆定理

情形 1 的密度$L_\infty$是有限 σ-代数上密度的极限。同样的思想可以证明：当 σ-代数由一列有限划分生成时，拉东–尼科迪姆定理（N6，@thm:radn-radon-nikodym）成立，正如$[0, 1)$的博雷尔 σ-代数由二进区间生成一样。

::: proposition prop:mconv-radon-nikodym (用鞅证明拉东–尼科迪姆定理)
设$\mathbb{P}$和$\mathbb{Q}$是$(\Omega, \mathcal{F})$上的概率测度，且$\mathbb{Q} \ll \mathbb{P}$。设$\mathcal{F} = \sigma\big(\bigcup_n \mathcal{F}_n\big)$，其中$\mathcal{F}_n$由有限划分$\pi_n$生成，且$\pi_{n+1}$细化$\pi_n$。在每个块$A \in \pi_n$上设$X_n = \mathbb{Q}(A)/\mathbb{P}(A)$且$\mathbb{P}(A) > 0$，在其他块上设$X_n = 0$。那么$X_n$在$\mathbb{P}$-几乎必然意义下且在$L^1(\mathbb{P})$中收敛到极限$X_\infty$，并且对每个$A \in \mathcal{F}$有$\mathbb{Q}(A) = \mathbb{E}_{\mathbb{P}}[X_\infty ; A]$。
:::

::: proof
对于一个块 $A \in \pi_n$，$\mathbb{E}_{\mathbb{P}}[X_n ; A] = \mathbb{Q}(A)$。当 $\mathbb{P}(A) = 0$时也成立，因为此时 $\mathbb{Q}(A) = 0$。每个 $A \in \mathcal{F}_n$都是若干块的有限并集，所以 $\mathbb{Q}(A) = \mathbb{E}_{\mathbb{P}}[X_n ; A]$对 $A \in \mathcal{F}_n$成立。对于 $A \in \mathcal{F}_n \subseteq \mathcal{F}_{n+1}$，这给出 $\mathbb{E}[X_{n+1} ; A] = \mathbb{E}[X_n ; A]$，因此 $(X_n)$是一个 $\mathbb{P}$-鞅。

设$\varepsilon > 0$，从 N6 中取$\delta$，@thm:radn-epsilon-delta，使得由$\mathbb{P}(A) < \delta$推出$\mathbb{Q}(A) < \varepsilon$。由马尔可夫不等式，$\mathbb{P}(X_n > K) \le \mathbb{E}[X_n] / K = 1/K$。对于$K > 1/\delta$，事件$\{X_n > K\}$属于$\mathcal{F}_n$，所以对每个$n$有$\mathbb{E}[X_n ; X_n > K] = \mathbb{Q}(X_n > K) < \varepsilon$。因此$(X_n)$是一致可积的。由@thm:mconv-ui，它几乎必然收敛，也在$L^1$中收敛，并且$X_n = \mathbb{E}[X_\infty \mid \mathcal{F}_n]$。于是$\mathbb{Q}(A) = \mathbb{E}_{\mathbb{P}}[X_\infty ; A]$在 π-系统$\bigcup_n \mathcal{F}_n$上成立，再由 π-λ 定理（N6，@thm:salg-pi-lambda），把它推广到$\mathcal{F}$。
:::

证明计算了密度：$X_n$是两个数的比值，定理说明这些比值收敛。对于$\mathbb{P}$，是$[0, 1)$上的勒贝格测度与二进划分，$X_n$是$\mathbb{Q}$在二进区间上分布函数的斜率。

::: check chk:mconv-likelihood
1. 求$\rho_k$，对于$\mu_k$一枚公平硬币在$\{0, 1\}$的情况，以及$\nu_k$一枚$\nu_k(\{1\}) = \frac12 + \varepsilon_k$的硬币。
2. 设 $\mu_k = \nu_k$ 对每个 $k$ 成立。$L_n$ 和 $L_\infty$ 是什么？
3. 在@thm:mconv-kakutani的第二种情形中，$M_n$的均值对每个$n$都是$1$。为什么这不违背$M_\infty = 0$？
:::
