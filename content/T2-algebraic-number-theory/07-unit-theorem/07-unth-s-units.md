---
title: 分母中只有有限多个素因子的单位
---

在$\mathbb{Z}$中，唯一的单位是$1$和$-1$。如果我们允许素数$2$出现在分母中，那么$2, \frac12, 4, \frac14, \dots$也变成单位。新的单位通过类群找到，此时单位定理再次成立，但秩更大。

## S-单位群

设$S$是$\mathcal{O}_K$的有限个非零素点构成的集合。第6章定义了S整数环$\mathcal{O}_{K,S}$（@def:fcls-s-integers）：即满足$\alpha = 0$，或对所有素点$\mathfrak{p} \notin S$都有$v_{\mathfrak{p}}(\alpha) \geq 0$的元素$\alpha \in K$。

::: definition def:unth-s-unit (S-单位)
一个$K$的**S单位**是环$\mathcal{O}_{K,S}$中的单位。也就是说，是一个元素$u \in K^{\times}$，对每一个素数$\mathfrak{p} \notin S$都有$v_{\mathfrak{p}}(u) = 0$。$S$-单位群记作$\mathcal{O}_{K,S}^{\times}$。
:::

::: lean def:unth-s-unit
:::

换句话说，理想$(u)$是$S$中素因子的幂的乘积，指数在$\mathbb{Z}$中。对于$K = \mathbb{Q}$和$S = \{2, 3\}$，$S$-单位是$\pm2^a3^b$。对于$S = \emptyset$，它们是$K$的单位。

::: theorem thm:unth-s-units (S单位定理) {lean="none: Mathlib does not have the theorem on S-units, whose proof extends the unit theorem by the primes in S"}
设 $K$ 是一个签名为 $(r_1, r_2)$ 的数域，$S$ 是 $\mathcal{O}_K$ 中有限个非零素数的集合。则
$$ \mathcal{O}_{K,S}^{\times} \cong \mu_K \times \mathbb{Z}^{r_1+r_2-1+\lvert S\rvert} . $$
:::

::: proof
设 $S = \{\mathfrak{p}_1, \dots, \mathfrak{p}_s\}$。映射
$$ v \colon \mathcal{O}_{K,S}^{\times} \to \mathbb{Z}^s, \qquad v(u) = (v_{\mathfrak{p}_1}(u), \dots, v_{\mathfrak{p}_s}(u)) $$
是一个同态。如果$v(u) = 0$，则所有$u$的赋值都是$0$，所以$(u) = (1)$和$u$是$\mathcal{O}_K$中的单位。因此核是$\mathcal{O}_K^{\times}$。对于像，设$h = h_K$为类数（@def:fcls-class-number）。它由@thm:fcls-finite可知是有限的。$\mathfrak{p}_i$的类的阶整除$h$，所以$\mathfrak{p}_i^h = (\pi_i)$是主类。因此$\pi_i$是$S$-单位，且$v(\pi_i)$是$h$乘以$i$-次标准向量。所以$h\mathbb{Z}^s \subseteq v(\mathcal{O}_{K,S}^{\times}) \subseteq \mathbb{Z}^s$。由A3，@thm:fab-subgroup-free，像群是自由群，其秩为$s$。

选取$S$-单位$\eta_1, \dots, \eta_s$，使它们的像是$v(\mathcal{O}_{K,S}^{\times})$的一个基。对每个$S$-单位$u$，存在唯一的整数$l_i$，满足$v(u) = \sum_il_iv(\eta_i)$。于是$u\eta_1^{-l_1}\cdots\eta_s^{-l_s}$属于核$\mathcal{O}_K^{\times}$。所以$\mathcal{O}_{K,S}^{\times} \cong \mathcal{O}_K^{\times} \times \mathbb{Z}^s$，而@thm:unth-dirichlet给出第一个因子。
:::

证明展示了如何求出生成元：基本单位，以及像的一个基中每个向量所对应的一个$S$-单位。当$S$中每个素理想都是主理想时，像恰好是整个$\mathbb{Z}^s$。

::: example ex:unth-s-units (两组S-单位)
1. 设$K = \mathbb{Q}(\sqrt2)$，并设$S$由$(\sqrt2)$与$7$上方的两个素理想$(3 + \sqrt2)$、$(3 - \sqrt2)$组成。它们全是主理想。因此$S$-单位是$\pm(1 + \sqrt2)^a(\sqrt2)^b(3 + \sqrt2)^c(3 - \sqrt2)^d$，秩为$4$。
2. 设$K = \mathbb{Q}(\sqrt{-5})$，$S = \{\mathfrak{p}_2\}$，其中$\mathfrak{p}_2 = (2, 1 + \sqrt{-5})$。秩为$0 + 1$。理想$\mathfrak{p}_2$不是主理想，因为$x^2 + 5y^2 = 2$没有整数解。但$\mathfrak{p}_2^2 = (2)$。所以像是$2\mathbb{Z}$，$S$-单位是$\pm2^a$。
:::

对$K = \mathbb{Q}$，我们可以画出这个群，如@fig:unth-s-units所示。向量$(\log\lvert u\rvert, v_2(u), v_3(u))$由它的后两个坐标决定。因此，当$S = \{2, 3\}$时，正的$S$-单位就是$\mathbb{Z}^2$中的点。

::: figure fig:unth-s-units {fig=t2-unth-s-units width=0.72}
对$S = \{2, 3\}$，$\mathbb{Q}$的正$S$-单位$2^a3^b$就是秩为$2$的格的格点$(a, b)$。在直线$a\log2 + b\log3 = 0$上，$2^a3^b$的值会是$1$。除原点外，没有别的点在这条线上。标出的点$(3, 0)$和$(0, 2)$分别是$8$和$9$，它们位于与该直线平行的两条相距很近的直线上。
:::

## 方程$x + y = 1$

图中的点$8$和$9$是$S$-单位，差值$1$。这种情况会出现多少次？用$8 + 1 = 9$除以$9$，就得到$x + y = 1$的一个解。**S-单位方程**是方程
$$ x + y = 1, \qquad x, y \in \mathcal{O}_{K,S}^{\times} . $$ {#eq:unth-s-unit-equation}
许多问题都会归结到它，因为单位之和若为$0$，就可以除以其中一项。

::: example ex:unth-two (情形$K = \mathbb{Q}$，情形$S = \{2\}$)
设$x = \pm2^a$，$y = \pm2^b$，且$x + y = 1$。若两者都为正，则都小于$1$。所以都不超过$\frac12$，从而$x = y = \frac12$。若其中一个为负，不妨设是$y$，则$x = 1 + \lvert y\rvert$且$2^a = 1 + 2^b$。所以$2^a > 1$是偶整数，$2^b$是奇数，且$b = 0$，$a = 1$。解为
$$ (\tfrac12, \tfrac12), \quad (2, -1), \quad (-1, 2) . $$
:::

::: proposition prop:unth-two-three (情形$S = \{2, 3\}$) {lean="none: the 21 solutions for the primes 2 and 3 need a full case analysis that Mathlib does not have"}
当$S = \{2, 3\}$时，方程$x + y = 1$在$\mathbb{Q}$的$S$-单位中恰有$21$个解$(x, y)$。它们来自四个方程
$$ 1 + 1 = 2, \qquad 1 + 2 = 3, \qquad 1 + 3 = 4, \qquad 1 + 8 = 9 $$
只需除以其中一项并改变符号。
:::

证明是@exr:unth-two-three。消去公因子后，必须解$2^a - 3^b = \pm1$，这只需要同余和因式分解。例如，$1 + 8 = 9$给出六个解$(\frac19, \frac89)$、$(\frac89, \frac19)$、$(9, -8)$、$(-8, 9)$、$(\frac98, -\frac18)$和$(-\frac18, \frac98)$。

对于更大的域和集合$S$，这样的初等论证不够用。但有限性是普遍成立的。

::: theorem thm:unth-s-unit-equation (有限性：不予证明) {lean="none: the finiteness of the S-unit equations needs the theory of Baker or of Schmidt, which Mathlib does not have"}
设$K$是一个数域，$S$是$\mathcal{O}_K$的有限个非零素理想组成的集合。方程$x + y = 1$在$K$的$S$-单位中只有有限多个解。
:::

Siegel 1921年的工作给出了$K$的单位的情形[@siegel1921a]，Mahler 1933年处理了任取$K = \mathbb{Q}$的情形$S$[@mahler1933]。一般情形由 Parry 1950年的定理[@parry1950]推出，[@evertsegyory2013]的引言对此有说明。我们不使用该定理。早期的证明没有给出解的大小的上界，所以不能提供找出所有解的方法。后来的证明可以。集合$S$必须固定。每个有理数$x \neq 0, 1$都给出$x + (1 - x) = 1$中的一个解，对某个有限集合$S$而言。

::: check chk:unth-s-units
1. 求当$S$包含所有$2$和$5$上的素理想时，$K = \mathbb{Q}(\sqrt[3]2)$的$S$-单位群的秩。
2. 设$K = \mathbb{Q}(\sqrt{-5})$，并设$S$由$3$上方的两个素理想组成。求$S$-单位的生成元。
3. $x + y = 1$在$S = \{2, 3\}$中的哪些解来自$1 + 1 = 2$和$1 + 2 = 3$？
:::
