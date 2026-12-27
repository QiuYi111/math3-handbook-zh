---
title: 外尔维数公式
---

$V(\lambda)$的维数是$\chi_\lambda(e)$。但在$e$处，特征公式之商为$\frac00$。所以我们沿正则元素的曲线前往$e$。

::: corollary cor:wint-dimension (Weyl 维数公式) {lean="none: the proof needs the Weyl character formula, which this library has not stated yet"}
设$\lambda \in X^*(T)$是支配的。对于$i\mathfrak{t}^*$上每个$W$保持不变的标量积，
$$ d_{V(\lambda)} = \prod_{\alpha \in \Phi^+} \frac{(\lambda + \rho, \alpha)}{(\rho, \alpha)} = \prod_{\alpha \in \Phi^+} \frac{(\lambda + \rho)(\alpha^\vee)}{\rho(\alpha^\vee)} . $$ {#eq:wint-dimension}
:::

::: proof
两个标量积相同，因为对所有$\mu \in i\mathfrak{t}^*$有$\mu(\alpha^\vee) = 2(\mu, \alpha)/(\alpha, \alpha)$。（由$s_\alpha\mu = \mu - \mu(\alpha^\vee)\alpha$，且由于$s_\alpha$保持标量积，两边给出同一个反射。）对$\nu \in i\mathfrak{t}^*$，设$H_\nu \in i\mathfrak{t}$是满足$\mu(H_\nu) = (\mu, \nu)$对所有$\mu$成立的元素。

*一种对称性。* 对实数$s$和$\nu, \nu' \in \rho + X^*(T)$
$$ A_\nu(isH_{\nu'}) = \sum_{w \in W} \det(w)\, e^{is(w\nu, \nu')} = \sum_{w \in W} \det(w)\, e^{is(w\nu', \nu)} = A_{\nu'}(isH_\nu) . $$ {#eq:wint-swap}
中间一步使用$(w\nu, \nu') = (\nu, w^{-1}\nu')$，并用$w$表示$w^{-1}$。

*极限。* 我们沿单参数群$s \mapsto \exp(isH_\rho)$趋于$e$。由在$\nu = \lambda + \rho$和$\nu' = \rho$处的@eq:wint-swap，以及由@eq:wint-a-rho，
$$ A_{\lambda + \rho}(isH_\rho) = A_\rho(isH_{\lambda + \rho}) = \prod_{\alpha \in \Phi^+} \big( e^{is(\lambda + \rho, \alpha)/2} - e^{-is(\lambda + \rho, \alpha)/2} \big) = \prod_{\alpha \in \Phi^+} 2i\sin\frac{s(\lambda + \rho, \alpha)}{2} . $$
对于$\lambda = 0$这是$A_\rho(isH_\rho)$。数字$(\rho, \alpha)$为正数，因此对于小的$s > 0$，$A_\rho(isH_\rho)$没有$0$因数。故
$$ \chi_\lambda(\exp(isH_\rho)) = \prod_{\alpha \in \Phi^+} \frac{\sin(s(\lambda + \rho, \alpha)/2)}{\sin(s(\rho, \alpha)/2)} . $$ {#eq:wint-principal}
对于$s \to 0$，左边趋近于$\chi_\lambda(e) = d_{V(\lambda)}$，每个因子趋近于$(\lambda + \rho, \alpha)/(\rho, \alpha)$。
:::

::: example ex:wint-dimensions (四个群)
*$SU(3)$。* 正根是$\alpha_1$、$\alpha_2$和$\alpha_1 + \alpha_2$，最后一个的余根是$\alpha_1^\vee + \alpha_2^\vee$。所以
$$ \dim V(a, b) = \tfrac12(a + 1)(b + 1)(a + b + 2) . $$ {#eq:wint-su3-dimension}

| 维数 | $1$ | $3$ | $6$ | $8$ | $10$ | $15$ | $21$ | $24$ | $27$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $(a, b)$ | $(0,0)$ | $(1,0)$ | $(2,0)$ | $(1,1)$ | $(3,0)$ | $(2,1)$, $(4,0)$ | $(5,0)$ | $(3,1)$ | $(2,2)$ |

当$(a, b)$给定时，$(b, a)$也具有表中的维数。所以维数为$15$的表示有四个。

*$U(n)$.* 对于$\alpha = \theta_j - \theta_k$我们有$\rho(\alpha^\vee) = k - j$，所以
$$ d_{V(\lambda)} = \prod_{j < k} \frac{\lambda_j - \lambda_k + k - j}{k - j} . $$ {#eq:wint-un-dimension}

*$Sp(2)$。* 正根是$\theta_1 \pm \theta_2$、$2\theta_1$和$2\theta_2$。所以$\rho = 2\theta_1 + \theta_2$；对带有$\lambda_1 \ge \lambda_2 \ge 0$的$\lambda = \lambda_1\theta_1 + \lambda_2\theta_2$，维数是$\frac16(\lambda_1 - \lambda_2 + 1)(\lambda_1 + \lambda_2 + 3)(\lambda_1 + 2)(\lambda_2 + 1)$。最小的维数是$1$、$4$、$5$、$10$、$14$、$16$和$20$。

*$G_2$.* 设$G$为一个紧致连通群，其根系为$G_2$，设$\alpha_1$为基底中的短根。这里$\mathbb{Z}\Phi = P$，因此对每个$(a, b) = a\omega_1 + b\omega_2$都存在一个表示。维度依次为$1$、$7$、$14$、$27$、$64$、$77$和$77$（@fig:wint-g2）。
:::

::: figure fig:wint-g2 {fig=g12-wint-g2 width=0.8}
$G_2$的支配权及相应表示的维数。阴影锥是闭室，它的夹角是$30^\circ$。箭头是基中的两个根。
:::

## 一个公式的两种证明

对于半单复李代数，A9 有特征公式（@thm:wchf-character-formula）和维数公式（@thm:wchf-dimension）。

A9 中的证明是代数证明。它把$L(\lambda)$的特征写成 Verma 模特征的组合，而 Verma 模是无限维的。Casimir 元以及在$W$下的对称性确定了系数。这个证明不需要群，不需要积分，也不需要拓扑。它还为每个支配的$\lambda \in P$构造了$L(\lambda)$。

这里的证明是关于紧群的分析。它需要 Haar 测度、映射$q$的度数，以及为证明$V(\lambda)$的存在性所需的 Peter-Weyl 定理。作为回报，关键一步只有一行：一组整数的平方和是$1$。该结果覆盖中心为正维数的群，例如$U(n)$。它还说明了哪些权属于该群。但它不构造$V(\lambda)$。

两个证明都使用分母恒等式，将交错和$A_\rho$转化为乘积。对于半单$G$，结果一致，因为$V(\lambda)$的导数为$L(\lambda)$。

::: check chk:wint-dimension
1. 证明当$\rho \in X^*(T)$时，$d_{V(\rho)} = 2^N$且$N = |\Phi^+|$。
2. 求$U(3)$的$V(2, 1, 0)$和$V(5, 4, 3)$的维数。
3. 用@eq:wint-principal代入$SU(2)$。你会得到哪个公式？
:::
