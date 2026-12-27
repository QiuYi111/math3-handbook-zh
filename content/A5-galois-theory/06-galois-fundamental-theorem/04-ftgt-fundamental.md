---
title: 基本定理
---

所有组成部分现已齐备。对于群为$G$的伽罗瓦扩张$L/K$，@sec:ftgt-fixed给出的$G$的子群与$L/K$的中间域之间的两个映射互为逆映射。这对映射就是 **Galois 对应**。

## 该陈述

我们首先说明$G$中的共轭如何作用于域。这个引理本身也很有用。

::: proposition prop:ftgt-conjugate-fields (共轭域与共轭子群)
设$L/K$是伽罗瓦扩张，其伽罗瓦群为$G$，设$E$为中间域，$H$是$G$的子群，且$\sigma \in G$。则
$$ \operatorname{Gal}(L/\sigma(E)) = \sigma\operatorname{Gal}(L/E)\sigma^{-1}, \qquad L^{\sigma H\sigma^{-1}} = \sigma(L^H) . $$
:::

::: proof
设$\tau \in G$。则$\tau$固定每一个满足$a \in E$的$\sigma(a)$，当且仅当$\sigma^{-1}\tau\sigma$固定每一个$a \in E$；也就是当且仅当$\sigma^{-1}\tau\sigma \in \operatorname{Gal}(L/E)$，也就是当且仅当$\tau \in \sigma\operatorname{Gal}(L/E)\sigma^{-1}$。关于第二个等式，$\sigma h\sigma^{-1}$固定$b \in L$，当且仅当$h$固定$\sigma^{-1}(b)$。所以，$b$被所有$\sigma H\sigma^{-1}$固定，当且仅当$\sigma^{-1}(b) \in L^H$，也就是当且仅当$b \in \sigma(L^H)$。
:::

::: lean prop:ftgt-conjugate-fields
:::

所以，与$\operatorname{Gal}(L/E)$（A3，@def:hom-conjugation）共轭的子群对应域$\sigma(E)$，即$E$的共轭域。下面给出定理。

::: theorem thm:ftgt-fundamental (伽罗瓦理论的基本定理)
设$L/K$为有限的伽罗瓦扩张，其群为$G = \operatorname{Gal}(L/K)$。

1. 映射$H \mapsto L^H$和$E \mapsto \operatorname{Gal}(L/E)$是$G$的子群$H$与$L/K$的中间域$E$之间的互逆双射。它们反转包含关系。
2. 对每个中间域$E$，$[L : E] = \lvert\operatorname{Gal}(L/E)\rvert$和$[E : K] = [G : \operatorname{Gal}(L/E)]$。
3. $E/K$是伽罗瓦扩张，当且仅当$\operatorname{Gal}(L/E)$是$G$的正规子群。此时限制映射$\sigma \mapsto \sigma|_E$是满射同态$G \to \operatorname{Gal}(E/K)$，其核为$\operatorname{Gal}(L/E)$，所以
$$ \operatorname{Gal}(E/K) \cong G/\operatorname{Gal}(L/E) . $$
:::

::: proof
1. 设$E$为中间域。由@prop:ftgt-galois-over-intermediate，$L/E$是伽罗瓦扩张，所以@thm:ftgt-galois-equiv中关于$L/E$的条件（d）给出$L^{\operatorname{Gal}(L/E)} = E$。设$H$是$G$的一个子群。它是有限群，由@thm:ftgt-artin的第2部分可得$\operatorname{Gal}(L/L^H) = H$。所以这两个映射互为逆映射。我们在@sec:ftgt-fixed中看到，两者都反转包含关系。

2. 由于$L/E$是伽罗瓦扩张，条件（c）给出$\lvert\operatorname{Gal}(L/E)\rvert = [L : E]$。由层叠律和拉格朗日定理（A3，@thm:cos-lagrange），
$$ [E : K] = \frac{[L : K]}{[L : E]} = \frac{\lvert G\rvert}{\lvert\operatorname{Gal}(L/E)\rvert} = [G : \operatorname{Gal}(L/E)] . $$

3. 设$H = \operatorname{Gal}(L/E)$。先假设$E/K$是伽罗瓦扩张，并设$\sigma \in G$。对$a \in E$，$\sigma(a)$是$m_a$的一个根，且它的所有根都在$E$中，因为$E/K$是正规的。所以$\sigma(E) \subseteq E$；又因为两者在$K$上的次数相同，所以$\sigma(E) = E$。由@prop:ftgt-conjugate-fields，$\sigma H\sigma^{-1} = \operatorname{Gal}(L/\sigma(E)) = H$。所以$H$是正规的。

反过来，假设$H$是正规的，并设$\sigma \in G$。由@prop:ftgt-conjugate-fields，$\sigma(E) = \sigma(L^H) = L^{\sigma H\sigma^{-1}} = L^H = E$。设$a \in E$。由@prop:ftgt-orbit-minpoly，$m_a$是各个不同$\sigma(a)$对应的$x - \sigma(a)$的乘积，这些因子都在$E$中。所以$m_a$在$E$上分裂，且根互不相同。因此$E/K$是正规且可分的（即伽罗瓦扩张）。

在两种情况下都有$\sigma(E) = E$对所有$\sigma \in G$成立，所以限制映射$\sigma|_E$属于$\operatorname{Gal}(E/K)$。限制映射保持复合，所以它是同态$G \to \operatorname{Gal}(E/K)$。它的核是固定$E$的所有$\sigma$，即$H$。由第一同构定理（A3，@thm:hom-first-isomorphism），像的阶为$\lvert G\rvert/\lvert H\rvert = [E : K]$。由于$E/K$是伽罗瓦扩张，$\lvert\operatorname{Gal}(E/K)\rvert = [E : K]$也成立，所以限制映射是满射，故$\operatorname{Gal}(E/K) \cong G/H$。
:::

::: lean thm:ftgt-fundamental
:::

该定理把中间域的格变成$G$的子群格（A3，@def:cos-subgroup-lattice），而且是倒过来的。平凡群对应$L$，$G$对应$K$。在$K$上次数为$d$的域对应指数为$d$的子群。域链中次数为$d$的一步，变成子群链中指数为$d$的一步。

## 商

第3部分在一个例子中最清楚。取$L = \mathbb{Q}(\theta, \omega)$，其中$\theta = \sqrt[3]{2}$、$G = S_3$及$E = \mathbb{Q}(\omega)$。自同构$\rho$固定$\omega$，所以$\operatorname{Gal}(L/E) = \langle\rho\rangle = A_3$，即偶排列构成的交错群。它的指数为2，所以是正规子群；$E/\mathbb{Q}$是伽罗瓦扩张，它是$x^2 + x + 1$的分裂域。限制到$E$上，会把$A_3$的三个元素都送到恒等映射，把三个反射$\kappa, \rho\kappa, \rho^2\kappa$送到$\mathbb{Q}(\omega)$上的复共轭（@fig:ftgt-quotient）。

::: figure fig:ftgt-quotient {fig=a5-ftgt-quotient width=0.8}
从$S_3 = \operatorname{Gal}(\mathbb{Q}(\theta, \omega)/\mathbb{Q})$到$\mathbb{Q}(\omega)$的限制。余集$A_3 = \{1, \rho, \rho^2\}$固定$\omega$并映射到单位元；余集$\kappa A_3$将$\omega$映射到$\omega^2$并映射到复共轭。核是$A_3 = \operatorname{Gal}(L/\mathbb{Q}(\omega))$。
:::

现在取$E = \mathbb{Q}(\theta)$，由@ex:ftgt-fixed-kappa得$\operatorname{Gal}(L/E) = \langle\kappa\rangle$。这个子群不是正规的：$\rho\kappa\rho^{-1} = \rho^2\kappa$。所以$\mathbb{Q}(\theta)/\mathbb{Q}$不是伽罗瓦扩张，这我们已经知道。@prop:ftgt-conjugate-fields告诉我们更多。共轭子群$\langle\rho^2\kappa\rangle$对应域$\rho(\mathbb{Q}(\theta)) = \mathbb{Q}(\omega\theta)$。三个阶为2的子群彼此共轭，三个三次域$\mathbb{Q}(\theta)$、$\mathbb{Q}(\omega\theta)$和$\mathbb{Q}(\omega^2\theta)$也彼此共轭。它们是互不相同的域，但在$\mathbb{Q}$上同构，各自由$x^3 - 2$的一个根生成。

::: example ex:ftgt-abelian (阿贝尔群)
如果$G$是阿贝尔群，则每个子群都是正规的。所以$L/K$的每个中间域在$K$上都是伽罗瓦扩张，其群是$G$的商群。这适用于群为$G = V_4$的$\mathbb{Q}(\sqrt 2, \sqrt 3)$，适用于群$G$为循环群的有限域，也适用于$\mathbb{Q}(\zeta_7)$与其群$G \cong (\mathbb{Z}/7)^\times$。例如$\operatorname{Gal}(\mathbb{Q}(\sqrt{-7})/\mathbb{Q}) \cong (\mathbb{Z}/7)^\times/\{1, 2, 4\}$，其阶为2。
:::

## 交点与连线

对应关系反转包含关系，所以它交换格的两个运算。对于中间域$E_1, E_2$，两者内部包含的最大域是$E_1 \cap E_2$，包含两者的最小域是复合域$E_1E_2$（@def:fext-compositum）。对于子群，这两个运算分别是$H_1 \cap H_2$和$\langle H_1, H_2\rangle$，即由两者生成的子群。设$H_i = \operatorname{Gal}(L/E_i)$，则
$$ \operatorname{Gal}(L/E_1E_2) = H_1 \cap H_2, \qquad \operatorname{Gal}(L/E_1 \cap E_2) = \langle H_1, H_2\rangle . $$
对于第一点，一个自同构固定$E_1E_2$当且仅当它固定$E_1$和$E_2$，因为$E_1E_2$由这两个生成。对于第二点，$E_1 \cap E_2$是同时包含在两者中的最大域。根据第一点，它对应于包含$H_i$的最小子群。

例如，在$\mathbb{Q}(\theta, \omega)$中，域$\mathbb{Q}(\theta)$和$\mathbb{Q}(\omega)$的群分别是$\langle\kappa\rangle$和$\langle\rho\rangle$。这两个群交于$\{1\}$，并生成$S_3$，所以得到$\mathbb{Q}(\theta)\mathbb{Q}(\omega) = L$和$\mathbb{Q}(\theta) \cap \mathbb{Q}(\omega) = \mathbb{Q}$。

::: pitfall pit:ftgt-needs-galois (对应需要一个伽罗瓦扩张)
对于非伽罗瓦扩张，这两个映射不是互为逆的双射。$\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$有两个中间域，$\mathbb{Q}$和$\mathbb{Q}(\sqrt[3]{2})$，但它的群是平凡的，只有一个子群。解决方法是转到正规闭包，也就是$\mathbb{Q}(\sqrt[3]{2}, \omega)$。$\mathbb{Q}(\sqrt[3]{2})$的域便是位于它内部的域，它们与包含$\langle\kappa\rangle$的子群相对应。
:::

::: check chk:ftgt-fundamental
1. 一个伽罗瓦扩张的群是$S_3$。它有多少个中间域？其中又有多少个是基域上的伽罗瓦扩张？
2. 设 $L/K$ 是伽罗瓦扩张，次数为 12，$E$ 是 $K$ 上次数为 3 的中间域。$\lvert\operatorname{Gal}(L/E)\rvert$ 是什么？
3. 在$\mathbb{Q}(\sqrt 2, \sqrt 3)$中，从子群计算$\mathbb{Q}(\sqrt 2) \cap \mathbb{Q}(\sqrt 6)$和$\mathbb{Q}(\sqrt 2)\mathbb{Q}(\sqrt 6)$。
:::
