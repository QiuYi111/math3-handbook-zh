---
title: 对数嵌入
---

如同@def:geon-embedding所述，设$\sigma_1, \dots, \sigma_{r_1}$为$K$的实嵌入，设$\sigma_{r_1+1}, \dots, \sigma_{r_1+r_2}$为复嵌入，每对复嵌入取一个。由@eq:geon-norm可知，$\alpha$的范数（符号除外）等于$\lvert\sigma_i(\alpha)\rvert$的乘积，其中每个复嵌入的绝对值出现两次。我们将这个因子$2$纳入定义中。

::: definition def:unth-log (对数嵌入) {lean="none: Mathlib has the logarithmic map only on units, with one coordinate left out"}
**对数嵌入**为$K$的映射$\operatorname{Log}_K \colon K^{\times} \to \mathbb{R}^{r_1+r_2}$，其
$$ \operatorname{Log}_K(\alpha) = \bigl( e_1\log\lvert\sigma_1(\alpha)\rvert, \dots, e_{r_1+r_2}\log\lvert\sigma_{r_1+r_2}(\alpha)\rvert \bigr) , $$
其中，对于实嵌入 $\sigma_i$，$e_i = 1$；对于复嵌入，$e_i = 2$。
:::

映射将乘积转化为和：$\operatorname{Log}_K(\alpha\beta) = \operatorname{Log}_K(\alpha) + \operatorname{Log}_K(\beta)$。它不依赖于每对中的选择，因为$\lvert\bar z\rvert = \lvert z\rvert$。名称“嵌入”是传统用法，但该映射不是单射的：$\alpha$和$-\alpha$有相同的像。由@eq:geon-norm可知，$\operatorname{Log}_K(\alpha)$的坐标之和为$\log\lvert\operatorname{N}(\alpha)\rvert$。对于单位，这个和是$0$。因此，单位被映到
$$ H = \{ (x_1, \dots, x_{r_1+r_2}) \in \mathbb{R}^{r_1+r_2} : x_1 + \dots + x_{r_1+r_2} = 0 \} , $$ {#eq:unth-hyperplane}
一个实向量空间，其维数为$r = r_1 + r_2 - 1$。这就是数字$r$的原因。

::: pitfall pit:unth-factor (因子 2)
有些书籍在复嵌入时忽略了 $\log\lvert\sigma_i(\alpha)\rvert$ 中的 $2$ 因子。此时单位会进入另一个子空间，其中坐标按权重 $e_i$ 相加。一个如 @sec:unth-regulator 的余子式则会因所去掉的列类型而按因子 $2$ 变化。在本书中，该因子始终存在。
:::

::: example ex:unth-log-cubic (单位 $\sqrt[3]2 - 1$)
设 $\theta = \sqrt[3]2$，$\varepsilon = 1 + \theta + \theta^2 = 3.847\ldots$ 在 $K = \mathbb{Q}(\theta)$ 中，其符号为 $(1, 1)$。实嵌入处的坐标是 $\log\varepsilon = 1.347\ldots$。另一个坐标必须是 $-1.347\ldots$，因为坐标之和为 $0$。所以 $\lvert\sigma_2(\varepsilon)\rvert^2 = 1/\varepsilon$，我们不需要复数 $\sigma_2(\varepsilon)$。对于 $\theta - 1 = 1/\varepsilon$，两个坐标的符号都改变。
:::

单位的像是什么样子？两个单位可以彼此接近于$\mathbb{R}$：$\sqrt2 - 1$的幂可以无限接近于$0$。但在接近$0$时，另一个嵌入值很大。当$\operatorname{Log}_K$的所有坐标有界时，所有共轭值也有界，第一章说明这样的整数只有有限多个。

::: proposition prop:unth-discrete (单位的像为离散的)
设 $\Lambda_K = \operatorname{Log}_K(\mathcal{O}_K^{\times})$。

1. 对 $B \geq 0$，只有有限个单位 $u$ 的向量 $\operatorname{Log}_K(u)$ 的所有坐标绝对值都不超过 $B$。
2. 满足 $\operatorname{Log}_K(u) = 0$ 的单位 $u$ 是 $K$ 的单位根，即 $\mu_K$ 中的元素。
3. $\Lambda_K$是$H$的一个离散子群。所以$\Lambda_K = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_s$包含线性无关的向量$v_1, \dots, v_s$，属于$H$，且$s \leq r$。
:::

::: proof
1. 如果 $\operatorname{Log}_K(u)$ 的坐标至多为 $B$，那么对每个嵌入 $\sigma$ of $K$，都有 $\lvert\sigma(u)\rvert \leq e^B$。$u$ 的共轭属于 $\sigma(u)$ 中的元素。由 @thm:nfld-bounded 可知，这样的 $u$ 只有有限多个。
2. 一个单位根在每个嵌入下的绝对值为 $1$，因此其像为 $0$。若 $\operatorname{Log}_K(u) = 0$，则 $u$ 的所有共轭的绝对值均为 $1$，且 $u$ 是一个单位根（根据克罗内克定理 @thm:nfld-kronecker）。
3. $\operatorname{Log}_K$是$\mathcal{O}_K^{\times}$上的同态，其值域在$H$中。因此$\Lambda_K$是$H$的一个子群。由第1部分可知，每一个有界集合都只包含其有限多个元素，所以它是离散的。@thm:geon-discrete给出了$\Lambda_K \subseteq H$中的向量$v_1, \dots, v_s$。它们线性无关，所以$s \leq \dim H = r$。
:::

::: lean prop:unth-discrete
:::

群 $\Lambda_K$是 $K$的**单位格点**。此时名称是一种承诺。我们知道 $\Lambda_K$至多有 $r$个独立方向，但它可能更少。

我们已经得到了单位群的结构。选取单位 $\varepsilon_1, \dots, \varepsilon_s$ 与 $\operatorname{Log}_K(\varepsilon_i) = v_i$。对于一个单位 $u$，存在唯一的整数 $k_i$ 满足 $\operatorname{Log}_K(u) = \sum_i k_iv_i$，然后 $u\varepsilon_1^{-k_1}\cdots\varepsilon_s^{-k_s}$ 属于核 $\mu_K$。所以
$$ u = \zeta\,\varepsilon_1^{k_1}\cdots\varepsilon_s^{k_s}, \qquad \zeta \in \mu_K, \ k_1, \dots, k_s \in \mathbb{Z} , $$ {#eq:unth-form}
具有唯一的$\zeta$和$k_i$。正如第一章所宣布的，$\mu_K$是答案的有限部分。

对于 $r = 0$，该命题就是全部内容。这时 $H = \{0\}$，每个单位都是单位根。条件 $r_1 + r_2 = 1$ 对 $\mathbb{Q}$ 成立，其单位为 $\pm1$，对虚二次域也成立。由 @eq:nfld-w-quadratic 可知，虚二次域有 $2$ 个单位，除了 $\mathbb{Q}(i)$ 有 $4$ 个，以及 $\mathbb{Q}(\sqrt{-3})$ 有 $6$ 个。

::: check chk:unth-log
1. 计算 $\operatorname{Log}_K(\eta)$ 对于 $K = \mathbb{Q}(\sqrt2)$ 和 $\eta = 1 + \sqrt2$。在平面内画出 $H$ 和 $\Lambda_K$。
2. 求 $\operatorname{Log}_K(1 + i)$ 对于 $K = \mathbb{Q}(i)$。为何 $K^{\times}$ 的像不在 $H$ 中？
3. $\operatorname{Log}_K(\mathcal{O}_K \setminus \{0\})$是一个群吗？$\operatorname{Log}_K(K^{\times})$对于$K = \mathbb{Q}$而言是一个离散集合吗？
:::
