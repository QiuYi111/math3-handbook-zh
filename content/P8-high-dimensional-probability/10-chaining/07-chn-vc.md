---
title: 无需对数的 VC 类
---

@thm:vcu-uniform 给出集合类的最大误差的阶为 $\sqrt{(d \log N)/N}$。对数来自对所有在样本上取值不同的集合只用一次并集界。但这些集合大多彼此接近，所以链式法更好。

::: theorem thm:chn-vc (VC 类的均匀定律) {lean="none: it rests on thm:chn-dudley and thm:vcu-covering"}
设 $\mathcal{A}$ 是 VC 维数为 $d \ge 1$ 且 $d < \infty$ 的集合类，它遵循第 9 章关于上确界的规则。则对每个概率分布 $P$ 和每个 $N \ge 1$
$$ \mathbb{E} \sup_{A \in \mathcal{A}} \lvert P_N(A) - P(A) \rvert \le 48 \sqrt{\frac dN} . $$ {#eq:chn-vc}
:::

链条应使用哪种距离？在上确界范数下，两个不同的集合之间的距离为$1$，因此不存在网。我们先引入随机符号。对于固定的样本，带符号的和在距离$L^2(P_N)$下具有亚高斯增量，而@thm:vcu-covering界定了所有概率分布下的覆盖数，因此对$P_N$也成立。

::: proof
由@thm:vcu-symmetrization，@eq:chn-vc的左端至多为
$$ \frac{2}{\sqrt N} \, \mathbb{E} \sup_{A \in \mathcal{A}} \lvert Y_A \rvert , \qquad Y_A = \frac{1}{\sqrt N} \sum_{i=1}^N \varepsilon_i \mathbf{1}_A(\xi_i) , $$
其中随机符号$\varepsilon_i$与样本$\xi_1, \ldots, \xi_N$相互独立。固定样本，只对符号求平均。则
$$ \mathbb{E} e^{\lambda(Y_A - Y_{A'})} = \prod_{i=1}^N \cosh\Big( \frac{\lambda}{\sqrt N} ( \mathbf{1}_A - \mathbf{1}_{A'} )(\xi_i) \Big) \le \exp\Big( \frac{\lambda^2}{2N} \sum_{i=1}^N \mathbf{1}_{A \mathbin{\triangle} A'}(\xi_i) \Big) = e^{\lambda^2 d_{P_N}(A, A')^2/2} $$
对于概率分布$P_N$，距离为@eq:vcu-distance。因此$(Y_A)$是中心化的过程，满足@eq:chn-exponential，且该过程所在的集合的直径至多为$1$。它至多有$2^N$个不同的成员。由@thm:chn-dudley和@thm:vcu-covering
$$ \mathbb{E} \sup_{A \in \mathcal{A}} Y_A \le 4 \sqrt 2 \int_0^{1/2} \sqrt{7 d \log(2/\varepsilon)} \, d\varepsilon = 4 \sqrt{14 d} \int_0^{1/2} \sqrt{\log(2/\varepsilon)} \, d\varepsilon \le 11.4 \sqrt d , $$
因为最后的积分是$0.7587$。固定集合$B \in \mathcal{A}$。则
$$ \sup_A \lvert Y_A \rvert \le \lvert Y_B \rvert + \sup_A ( Y_A - Y_B ) + \sup_A ( Y_B - Y_A ) . $$
过程$(Y_A)$与$(-Y_A)$同分布，且$\mathbb{E} Y_B = 0$和$\mathbb{E} \lvert Y_B \rvert \le ( \mathbb{E} Y_B^2 )^{1/2} \le 1$成立。因此对每个样本，左端的平均至多为$1 + 22.8 \sqrt d \le 23.8 \sqrt d$。对样本取平均，再乘以因子$2/\sqrt N$，即证@eq:chn-vc。
:::

假设$d \ge 1$是必要的。只含一个集合$A$的类的维数为$0$，但当$0 < P(A) < 1$时，其平均误差不为$0$。由@exr:vcu-lower，对于$d \ge 2$和$N \ge d$，不可能得到比$\sqrt{d/N}$更好的阶。

::: example ex:chn-vc-half-lines (半直线和半平面)
对于半直线$(-\infty, t]$，有$d = 1$，定理给出的阶为$1/\sqrt N$。这就是 Dvoretzky、Kiefer 和 Wolfowitz 定理的速率，其精确形式给出的界是$\sqrt{\pi/(2N)} = 1.25/\sqrt N$（@eq:vcu-dkw-mean）。对于半平面，$d = 3$，界为$83.1/\sqrt N$。@ex:vcu-ten-thousand中含对数的界在$N = 10{,}000$时为$12.4/\sqrt N$，因此在那里更优。但其因子$12.4$随$N$增长。
:::

::: check chk:chn-vc
1. $N$必须增大多少倍，才能使@eq:chn-vc给出的界减半？
2. 为什么我们不能像在@ex:chn-processes中那样，不使用符号而直接用 Hoeffding 引理？
3. 结合@eq:chn-vc和@eq:vcu-tail。要使最大误差至多为$\eta$的概率至少为$1 - \rho$，$N$需要多大？
:::
