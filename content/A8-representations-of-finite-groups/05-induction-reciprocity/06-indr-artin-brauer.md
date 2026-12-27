---
title: Artin 和 Brauer 的定理
---

循环子群是最简单的子群，因为它们的特征是已知的。每个特征$G$能否用来自循环子群的诱导特征来表示？考虑$G = V_4$。它的循环子群是$1$以及三个阶为$2$的子群$\langle a \rangle$，每个由它们诱导出的特征都是偶度的。因此，平凡特征不能由这些特征通过整数线性组合得到。但用有理系数时可以表示为：
$$ 1 = \tfrac{1}{2}\Bigl(\sum_{a \ne 1}\operatorname{Ind}_{\langle a \rangle}^{V_4}1 - \operatorname{Ind}_1^{V_4}1\Bigr), $$
因为该和在$1$处为$6$，在其他处为$2$，且$\operatorname{Ind}_1 1$在$1$处为$4$，在其他处为$0$。

## 阿廷定理

::: theorem thm:indr-artin (阿廷诱导定理) {lean="none: Artin's induction theorem is not in Mathlib, and its proof is long and left to a later pass"}
设$\chi$是$G$的一个特征。则$|G|\chi$是特征$\operatorname{Ind}_A^G\lambda$的整数线性组合，其中$A$是$G$的一个循环子群，且$\lambda$是$A$的一个线性特征。因此$\chi$是这类特征的有理线性组合。
:::

我们称这个结果为**阿廷诱导定理**。证明首先构造平凡特征，然后乘以$\chi$。

::: proof
设$A$为循环群，若$x$生成$A$，令$\theta_A(x) = |A|$，否则令$\theta_A(x) = 0$。对$B \le A$和$x \in A$，当$x \in B$时，共轭类公式给出$\operatorname{Ind}_B^A\theta_B(x) = [A : B]\theta_B(x)$，否则为$0$，因为$A$是阿贝尔的。这恰好当$x$生成$B$时为$|A|$。每个$x$恰好生成$A$的一个子群，所以
$$ |A| \cdot 1_A = \sum_{B \le A}\operatorname{Ind}_B^A\theta_B. $$
我们通过关于$|A|$的归纳法证明$\theta_A \in R(A)$。对于$A = 1$，有$\theta_A = 1$。一般情况下，$\theta_A = |A| \cdot 1_A - \sum_{B < A}\operatorname{Ind}_B^A\theta_B$，且每一项属于$R(A)$，因为$\operatorname{Ind}$将特征映射为特征。

现在设 $g \in G$。根据定义，$\operatorname{Ind}_A^G\theta_A(g)$是使得 $x^{-1}gx$生成 $A$的 $x \in G$的个数。对于每一个 $x$，元素 $x^{-1}gx$恰好生成一个循环子群。所以
$$ |G| \cdot 1_G = \sum_{A}\operatorname{Ind}_A^G\theta_A, $$
其中求和遍历$G$的循环子群。乘以$\chi$，并用@prop:indr-push-pull：
$$ |G|\chi = \sum_A \operatorname{Ind}_A^G(\theta_A \cdot \operatorname{Res}\chi). $$
每个$\theta_A \cdot \operatorname{Res}\chi$都属于$R(A)$，因为特征标的乘积仍是特征标。由@thm:rgal-abelian-degree-one，$R(A)$的每个元素都是$A$的线性特征标的整数线性组合。由于$\operatorname{Ind}$是线性的，命题成立。
:::

@fig:indr-artin仿照$\operatorname{sgn}$在$S_3$上的证明。在阶为$2$的子群上，$\theta_{C_2} \cdot \operatorname{Res}\operatorname{sgn} = 0, -2$为$\varepsilon - 1$。在$C_3$上，$\theta_{C_3} = 0, 3, 3$为$2 - \lambda - \bar\lambda$，而在那里$\operatorname{sgn} = 1$。五个诱导特征标之和为$6\operatorname{sgn}$。

::: figure fig:indr-artin {fig=a8-indr-artin width=0.95}
兰兰为$\chi = \operatorname{sgn}$在$S_3$中的阿廷定理所作的证明，画在$1$、$(1\ 2)$和$(1\ 2\ 3)$的共轭类上。每个条形图是一项$\operatorname{Ind}_A(\theta_A \cdot \operatorname{Res}\operatorname{sgn})$：来自$A = 1$的$6, 0, 0$，来自阶为$2$的子群的三项$0, -2, 0$，以及来自$C_3$的$0, 0, 6$。它们的和是$6, -6, 6 = 6\operatorname{sgn}$。
:::

## Brauer 定理

如$V_4$所示，在阿廷定理中，只用循环子群无法避免分母。Brauer 表明，稍大一些的子群族可以得到整数系数。群$E$称为初等群，若$E = C \times P$，其中$P$是素数$p$的$p$-群，$C$是阶与$p$互素的循环群。

::: theorem thm:indr-brauer (Brauer 诱导定理) {lean="none: Brauer's induction theorem is not in Mathlib, and its proof is long and left to a later pass"}
$G$的每个特征标都是$\operatorname{Ind}_E^G\lambda$的整数线性组合，其中$E$是$G$的初等子群，$\lambda$是$E$的线性特征标。
:::

我们称这个结果为**Brauer 诱导定理**，这里不证明它。证明见[@serre1977, 第10章]。@exr:indr-brauer-reduction完成了第一步：把定理化归为平凡特征标的情形，以及每次只考虑一个素数的情形。

系数可能为负，所以定理把$\chi$写成虚特征标，而不是和。对$V_4$，群本身是初等群，且$1 = \operatorname{Ind}_{V_4}^{V_4}1$。对$S_3$，子群$C_2$和$C_3$是初等群，且
$$ \operatorname{sgn} = \operatorname{Ind}_{C_2}^{S_3}\varepsilon - \operatorname{Ind}_{C_3}^{S_3}\lambda = (3, -1, 0) - (2, 0, -1). $$

设$m$为$G$的指数。子群的线性特征标取值于$\mathbb{Q}(\zeta_m)$。由 Brauer 定理，$G$的每个表示都等价于一个所有矩阵元素都在$\mathbb{Q}(\zeta_m)$中的表示[@serre1977, 第12.3节]。

::: check chk:indr-artin-brauer
1. 证明$S_3$不是初等群。
2. 设 $C_4 = \langle g \rangle$，且设 $\lambda_2(g) = -1$。证明 $\theta_{C_4} = 2 \cdot 1 - 2\lambda_2$。
3. 在阿廷定理的证明中，当$\theta_B \in R(B)$时，为什么$\operatorname{Ind}_B^A\theta_B$属于$R(A)$？
:::
