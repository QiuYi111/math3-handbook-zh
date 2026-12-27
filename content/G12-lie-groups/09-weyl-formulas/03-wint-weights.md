---
title: 权重与格点
---

环面$T$的不可约表示是$e^\lambda$，其中$\lambda \in X^*(T)$。现在我们把$G$的一个表示限制到$T$上，并考察出现的权。

## torus 的两个晶格

::: definition def:wint-cocharacter-lattice (余权格)
$T$的**余权格**是$X_*(T) = \{H \in i\mathfrak{t} : \exp(2\pi iH) = e\}$。
:::

::: lean def:wint-cocharacter-lattice
:::

::: definition def:wint-integral-weights (整数权重)
一个**解析整数权重**$T$是某个元素的
$$ X^*(T) = \{\lambda \in i\mathfrak{t}^* : \lambda(H) \in \mathbb{Z} \text{ for all } H \in X_*(T)\} . $$ {#eq:wint-integral}
如果对所有$\alpha \in \Phi^+$都有$\lambda(\alpha^\vee) \ge 0$，则称为显性。
:::

::: lean def:wint-integral-weights
:::

这些是@eq:mtor-lattices的晶格，且它们的秩都是$\dim T$。在A9中，若一个权重在基本根上的取值为整数，则称该权重为整数权重。我们记
$$ P = \{\lambda \in i\mathfrak{t}^* : \lambda(\alpha^\vee) \in \mathbb{Z} \text{ for all } \alpha \in \Phi\} . $$ {#eq:wint-algebraic}
若$G$是半单的，则这是A9的权重格。它仅取决于李代数。格$X^*(T)$则取决于群。

::: proposition prop:wint-lattices (三个晶格) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
设$G$是半单的。则$\mathbb{Z}\Phi \subseteq X^*(T) \subseteq P$，三个都是$i\mathfrak{t}^*$中秩为$\dim T$的格，且每一个格在下一个格中具有有限指数。
:::

::: proof
根是表示的权重$\operatorname{Ad}$，所以$\Phi \subset X^*(T)$。余根位于$X_*(T)$中，由@thm:mtor-su2-root得出。因此$\lambda \in X^*(T)$在它们上的取值是整数，且$\lambda \in P$。

因为$G$是半单的，$\mathfrak{z} = 0$，且基$\alpha_1, \dots, \alpha_\ell$是$i\mathfrak{t}^*$的一组基（@prop:mtor-roots-a9）。所以$\mathbb{Z}\Phi$是秩为$\ell = \dim T$的格。在$\alpha_i$的反射镜中的反射会生成基中的每一个根（@thm:wgrp-generated），以及$s_i\beta = \beta - \beta(\alpha_i^\vee)\alpha_i$。共轭根$\alpha_1^\vee, \dots, \alpha_\ell^\vee$是$i\mathfrak{t}$的一组基。因此，取这些共轭根上整数值的$\lambda$构成一个秩为$\ell$的格，且$P$包含于其中。所以$P$是一个格，它是$P$的一个同秩子群，且在$P$中具有有限指数。
:::

若$G$有正维中心，则两个包含关系仍然成立，但$\mathbb{Z}\Phi$的秩更小，且$P$不是格。对于$U(n)$，其根张成的空间维数为$n - 1$。所有实数$c$的倍数$c(\theta_1 + \dots + \theta_n)$均属于$P$。格$X^*(T)$由具有整数$\lambda_j$的$\lambda = \lambda_1\theta_1 + \dots + \lambda_n\theta_n$构成，且$\lambda$是主导的当且仅当$\lambda_1 \ge \dots \ge \lambda_n$。允许负值。我们也写作$\lambda = (\lambda_1, \dots, \lambda_n)$。

::: example ex:wint-lattices (一阶和二阶)
$SU(2)$和$SO(3)$。两组均有一对根$\pm\alpha$，和$P = \mathbb{Z}\frac\alpha2$。对于$SU(2)$，其余根$\operatorname{diag}(1, -1)$是$X_*(T)$的一组基，因此$X^*(T) = P$。对于$SO(3)$，余根是基元素的两倍，因此$X^*(T) = \mathbb{Z}\alpha$。这里$\rho = \frac\alpha2$，而对于$SO(3)$，这并不在$X^*(T)$中。

*$SU(3)$。* 余根$\operatorname{diag}(1, -1, 0)$和$\operatorname{diag}(0, 1, -1)$是$X_*(T)$的一组基，所以$X^*(T) = P$。基本权是$\omega_1 = \theta_1$和$\omega_2 = \theta_1 + \theta_2$。优势权是具有整数$a, b \ge 0$的$a\omega_1 + b\omega_2$，并且$\rho = \omega_1 + \omega_2 = \alpha_1 + \alpha_2$。权$a\omega_1 + b\omega_2$属于$\mathbb{Z}\Phi$，当且仅当$a - b$能被$3$整除（@fig:wint-lattices）。
:::

::: figure fig:wint-lattices {fig=g12-wint-lattices width=0.75}
$SU(3)$的权重。大点是根格点$\mathbb{Z}\Phi$，小点是$P = X^*(T)$的其他点。阴影锥包含主导权重，这些权重从$0$、$\omega_1$和$\omega_2$开始。箭头是根$\alpha_1$和$\alpha_2$。
:::

## 一个表示的权重

设$V$是$G$的表示。$T$中的元素由交换的酉算子作用，因此$V$是这些空间的正交和。
$$ V_\mu = \{v \in V : tv = e^\mu(t)v \text{ for all } t \in T\} , \qquad \mu \in X^*(T) . $$ {#eq:wint-weight-spaces}
$\mu$与$V_\mu \ne 0$是$V$的权重，$\dim V_\mu$是$\mu$的重数。因此在$T$处，特征是一个具有整数系数的有限和。
$$ \chi_V|_T = \sum_{\mu} (\dim V_\mu)\, e^\mu , \qquad \dim V_{w\mu} = \dim V_\mu \;\; \text{for } w \in W . $$ {#eq:wint-character-sum}
对于第二个方程，设 $w = nT$。则 $nV_\mu = V_{w\mu}$，因为 $tnv = n(n^{-1}tn)v = e^\mu(w^{-1}t)nv = e^{w\mu}(t)nv$。

由@thm:mtor-conjugacy可知，当它在$G$上已知时，便知其在$T$上的情况。因此，由@cor:pewe-characters可知，$V$的权重及其重数决定了$V$直至同构。$\mathbb{C}^n$在$U(n)$下的权重为$\theta_1, \dots, \theta_n$。$\mathfrak{g}_{\mathbb{C}}$在$\operatorname{Ad}$下的权重是根，每个根出现一次，以及$0$，其重数为$\dim T$。

## 顺序

对于$\mu, \lambda \in i\mathfrak{t}^*$，我们写$\mu \le \lambda$，如果$\lambda - \mu = k_1\alpha_1 + \dots + k_\ell\alpha_\ell$，其中$k_i \ge 0$为整数。这是A9的部分序。对于$U(n)$的权重$\mu, \lambda \in X^*(T)$，这意味着所有项的和相等，且对每个$j$有$\mu_1 + \dots + \mu_j \le \lambda_1 + \dots + \lambda_j$。如果$G$是一个圈群，则$\mu \le \lambda$仅当$\mu = \lambda$成立。

::: lemma lem:wint-dominant (主导权重与轨道) {lean="none: the statement uses dominant weights, which this library has not defined yet"}
1. 每个轨道$W$在$X^*(T)$中恰好包含一个主导权重。
2. 如果$\lambda \in X^*(T)$占优势，则对所有$w \in W$有$w\lambda \le \lambda$。
3. $\lambda \in X^*(T)$恰好主导当且仅当$(\lambda + \rho)(\alpha_i^\vee) > 0$对所有$i$成立。此时，$w(\lambda + \rho)$与$w \in W$是$|W|$个不同的点。
:::

::: proof
*第一部分.* 标量积 @eq:mtor-form将 $i\mathfrak{t}^*$与 $i\mathfrak{t}$关联起来。它将 $\lambda$映射到 $\overline{C}$上的一个点，当且仅当 $\lambda$是主导的。$W$在 $i\mathfrak{t}$中的每一个轨道恰好与 $\overline{C}$相交于一点（@prop:wgrp-fundamental-domain）。

*第二部分.* 设$\mu$在$\lambda$的轨道中，设$\mu'$是该轨道中的极大元，且满足$\mu \le \mu'$。对每个$i$，数$\mu'(\alpha_i^\vee)$为整数，且$s_i\mu' = \mu' - \mu'(\alpha_i^\vee)\alpha_i$。若该整数为负，则$s_i\mu' > \mu'$，与$\mu'$的选择矛盾。因此$\mu'$是主导的。由第一部分知$\mu' = \lambda$。

*第三部分。* 我们有$\rho(\alpha_i^\vee) = 1$，这是由@lem:wint-denominator的证明得出的，且$\lambda(\alpha_i^\vee)$是整数。每个正共根都是简单共根的和，因此只需考察$\alpha_i^\vee$。所以$\lambda(\alpha_i^\vee) \ge 0$等价于$(\lambda + \rho)(\alpha_i^\vee) > 0$。这样的点对应于室$C$中的一个点，且仅有$w = e$固定它。
:::

::: check chk:wint-weights
1. 求$S^2\mathbb{C}^3$在$U(3)$下的权重，并说明其中哪一个最大。
2. $\rho \in X^*(T)$是否等于$U(2)$？是否等于$U(3)$？
3. 哪些$a\omega_1 + b\omega_2$具有$e^{a\omega_1 + b\omega_2}$在$SU(3)$中心上的$1$性质？
:::
