---
title: 答案与解法
---

## 自我检测

::: answer chk:fcls-opening
1. 列$-d$中的值$1$位于$d = 2, 3, 7, 11, 19, 43$处。
2. $6 = 2 \cdot 3 = -(\sqrt{-6})^2$。范数分别为$4$、$9$和$6$。范数为$2$或$3$的元素将给出$x^2 + 6y^2 = 2$或$3$的解，而它们无解。因此$2$、$3$和$\sqrt{-6}$不可约。
3. 解为$1^2 + 26 = 3^3$。这里$(1 + \sqrt{-26})$是某个非主理想的立方，因此存在一个阶为$3$的类，且$3$整除$h_K = 6$。
:::

::: answer chk:fcls-finite
1. 对$\mathbb{Q}(\sqrt{-11})$，我们有$d_K = -11$和$M_K = \frac2\pi\sqrt{11} = 2.111\ldots$。多项式$t^2 - t + 3$在模$2$下无根，其中$\frac12(1 + \sqrt{-11})$是它的生成元，所以$2$是惯性素理想，不存在范数为$2$的理想。因此$\mathcal{O}_K$是唯一范数不超过该界的理想。对$\mathbb{Q}(\sqrt{13})$，我们有$M_K = \frac12\sqrt{13} = 1.802\ldots < 2$。
2. 然后 $\mathfrak{c}$属于类别 $c^{-1}$。每一个类别都是某个类别的逆，因此当 $c$遍历所有类别时，$c^{-1}$也相应遍历所有类别。所以小理想仍然与每一个类别相交。
3. 阶整除$4$和$6$，所以它整除$2$。它等于$1$或$2$。
:::

::: answer chk:fcls-by-hand
1. $2$和$\omega$都在$\mathfrak{p}_2$中，所以$2 + \omega \in \mathfrak{p}_2$。范数为$4 + 2 + 6 = 12$。该数不能被$2$整除，所以$\mathfrak{p}_2^2$整除其理想，而$\mathfrak{p}_2'$不整除。由于$2 + \omega = 3 - (1 - \omega)$，它属于$\mathfrak{p}_3'$。所以$(2 + \omega) = \mathfrak{p}_2^2\mathfrak{p}_3'$。该类为$c^2 \cdot c = c^3 = 1$，这是必然的。
2. 这个数在$\mathfrak{p}_3$中，不能被$3$整除。所以$(1 + \sqrt{10}) = \mathfrak{p}_3^2$。
3. 由$(5) = \mathfrak{p}_5\mathfrak{p}_{25}$得$[\mathfrak{p}_{25}] = [\mathfrak{p}_5]^{-1} = c^{-1} = c^2$。
:::

::: answer chk:fcls-machine
1. 第二个生成元是第一个生成元的$-2$倍，因此第一个生成元生成$G$，而$3 \cdot (-2) = -6$给出$G \cong \mathbb{Z}/6$。阶为$2$的元素是$(3, 0)$。阶为$3$的元素是$(2, 0)$及其逆元。所以我们必须证明$\mathfrak{p}_1^3$和$\mathfrak{p}_1^2$不是主理想。由于$(2, 1)$是一个关系，可以用$\mathfrak{p}_2$代替$\mathfrak{p}_1^2$。
2. 类数整除$12$，所以它是$1$、$2$、$3$、$4$、$6$或$12$。在没有进一步证明的情况下，这些值都未被排除。
3. $\operatorname{Cl}(K)$是$G$的一个商群，而平凡群的唯一商群是平凡群。
:::

::: answer chk:fcls-equations
1. 形如$3a^2 \pm 1$且不超过$30$的数是$2, 4, 11, 13, 26, 28$。$4$和$28$不是无平方因子数，$11 \equiv 3 \pmod 4$，而$26$的类数是$6$。所以答案是$d = 2$和$d = 13$。
2. 它被使用了两次。整数环是$\mathbb{Z}[\sqrt{-d}]$仅当$d$为无平方因子数时成立。若一个奇素数同时整除两个因数，则该素数的平方会整除$d$。
3. 这个环是$\mathbb{Z}[i]$，其中$h_K = 1$。如前所述，$y$是奇数，且两因子互素。单位现在是$\pm1$和$\pm i$，它们都是立方数，因为$i = (-i)^3$。所以$b(3a^2 - b^2) = 1$再次成立。对$b = 1$，我们得到$3a^2 = 2$，这不可能。对$b = -1$，我们得到$3a^2 = 0$。因此$a = 0$，唯一的解是$(0, 1)$。
:::

::: answer chk:fcls-s-integers
1. $\mathcal{O}_{K,S} = \mathbb{Z}[\frac16]$，即分母的质因数只有$2$和$3$的分数。单位是$\pm2^a3^b$，其中$a, b \in \mathbb{Z}$。
2. $S = \{\mathfrak{p}_3\}$，因为$[\mathfrak{p}_3]$生成类群（@ex:fcls-minus-14）。$\mathfrak{p}_2$的类阶为$2$，不能生成阶为$4$的群。事实上，当$S = \{\mathfrak{p}_2\}$时，$\mathfrak{p}_3$不会变为主理想。若存在生成元，就会使某个整数$k$下的$\mathfrak{p}_3\mathfrak{p}_2^k$成为主理想，但它的类是$c^{1 + 2k} \neq 1$。
3. 是的。这是$S = \{\mathfrak{p}_3, \mathfrak{p}_3'\}$的环，而$[\mathfrak{p}_3] = [\mathfrak{p}_2]$生成类群，因为$\mathfrak{p}_2\mathfrak{p}_3 = (1 + \sqrt{-5})$。
:::

::: answer chk:fcls-second-proof
1. $C = 1 + 1 = 2$，所以$m = 2$和$T = 4$。但$\mathbb{Z}[i]$对范数有带余除法，所以$T = 1$是可能的。
2. 这个数$t$取决于$a$。我们需要一个对所有$a \in \mathfrak{a}$都成立的整数，而$T!$是每个$t \leq T$的倍数。
3. 在步骤$ta - wb \in \mathfrak{a}$中，因子$w$是$\mathcal{O}_K$中的任意元素，而不只是$\mathbb{Z}$中的整数。
:::

## 练习题

::: solution exr:fcls-minus-7
这里$d_K = -7$和$M_K = \frac2\pi\sqrt7 = 1.684\ldots < 2$。所以范数不超过$M_K$的唯一理想是$\mathcal{O}_K$，由@thm:fcls-finite得$h_K = 1$。
:::

::: solution exr:fcls-minus-6
我们有$\mathcal{O}_K = \mathbb{Z}[\sqrt{-6}]$、$d_K = -24$和$M_K = \frac2\pi\sqrt{24} = 3.118\ldots$。素数$2$和$3$整除$d_K$，所以它们分歧，生成元是$\mathfrak{p}_2 = (2, \sqrt{-6})$和$\mathfrak{p}_3 = (3, \sqrt{-6})$的类。

*关系。*$\mathfrak{p}_2^2 = (2)$和$\mathfrak{p}_3^2 = (3)$。数$\sqrt{-6}$的范数为$6$，且同时属于两个素理想，所以$(\sqrt{-6}) = \mathfrak{p}_2\mathfrak{p}_3$。因此$[\mathfrak{p}_3] = [\mathfrak{p}_2]$，且$h_K \leq 2$。

*阶不会更小。*$x + y\sqrt{-6}$若生成$\mathfrak{p}_2$，就满足$x^2 + 6y^2 = 2$。这迫使$y = 0$和$x^2 = 2$，这是不可能的。所以$h_K = 2$。
:::

::: solution exr:fcls-minus-two
数$2$无平方因子，且$2 \not\equiv 3 \pmod 4$。$\mathbb{Q}(\sqrt{-2})$的类数是$1$，因为$M_K < 2$。又$2 = 3 \cdot 1^2 - 1$，所以$a = 1$。于是$y = 1 + 2 = 3$和$x = \pm1(1 - 6) = \mp5$。没有其他解。

T1中的证明是同一个证明，只是用数代替了理想。环$\mathbb{Z}[\sqrt{-2}]$具有唯一分解性，所以一个立方数的互素因子在相差单位的意义下都是立方数，也不需要$\mathfrak{a}$那一步。方程$b(3a^2 - 2b^2) = 1$相同。
:::

::: solution exr:fcls-minus-163
这里$d_K = -163$和$M_K = \frac2\pi\sqrt{163}$。由于$163 < 169$和$\pi > 3$，我们有$M_K < \frac23 \cdot 13 < 9$。所以只需找出范数不超过$8$的素理想。它们位于$2$、$3$、$5$和$7$之上。$\omega = \frac12(1 + \sqrt{-163})$的最小多项式是$t^2 - t + 41$。对$t = 0, 1, 2, 3, 4, 5, 6$，其值为$41, 41, 43, 47, 53, 61, 71$。这些值都不能被$2$、$3$、$5$或$7$整除。所以该多项式模这些素数无根，这些素数惯性（@thm:ramk-kummer-dedekind）。它们的范数为$4$、$9$、$25$和$49$。范数不超过$8$的唯一素理想是主理想$(2)$。由@prop:fcls-generators得$h_K = 1$。
:::

::: solution exr:fcls-generators
1. 设$c$为一个类。由@thm:fcls-finite知，它包含$\mathcal{O}_K$的一个理想$\mathfrak{c}$，且满足$\operatorname{N}\mathfrak{c} \leq M_K$。将$\mathfrak{c} = \mathfrak{q}_1\cdots\mathfrak{q}_r$用素因子$\mathfrak{q}_i$表示，其中$r = 0$对$\mathfrak{c} = \mathcal{O}_K$成立。范数是乘性的，且每个$\operatorname{N}\mathfrak{q}_i$都是正整数。因此$\operatorname{N}\mathfrak{q}_i \leq \operatorname{N}\mathfrak{c} \leq M_K$，且每个$\mathfrak{q}_i$都是$\mathfrak{p}_j$之一。所以$c = [\mathfrak{q}_1]\cdots[\mathfrak{q}_r]$是类$[\mathfrak{p}_j]$的乘积。
2. 从分数理想到$\operatorname{Cl}(K)$的类映射是一个同态，因此左边是$\mathfrak{p}_1^{e_1}\cdots\mathfrak{p}_k^{e_k}$的类。一个分数理想的类是$1$当且仅当该理想是$(\alpha)$与$\alpha \in K^\times$（@def:dede-class-group）的乘积。
:::

::: solution exr:fcls-minus-21
由于$-21 \equiv 3 \pmod 4$，我们有$\mathcal{O}_K = \mathbb{Z}[\sqrt{-21}]$、$d_K = -84$和$M_K = \frac2\pi\sqrt{84} = 5.834\ldots$。素数$2$和$3$是分歧的，满足$\mathfrak{p}_2 = (2, 1 + \sqrt{-21})$和$\mathfrak{p}_3 = (3, \sqrt{-21})$。由于$-21 \equiv 2^2 \pmod 5$，素数$5$分裂为$\mathfrak{p}_5 = (5, 2 + \sqrt{-21})$和$\mathfrak{p}_5' = (5, 2 - \sqrt{-21})$。

*关系。* $\mathfrak{p}_2^2 = (2)$和$\mathfrak{p}_3^2 = (3)$。数$2 + \sqrt{-21}$的范数是$25$，属于$\mathfrak{p}_5$，且不能被$5$整除。因此$(2 + \sqrt{-21}) = \mathfrak{p}_5^2$，且$[\mathfrak{p}_5'] = [\mathfrak{p}_5]^{-1} = [\mathfrak{p}_5]$。数$3 + \sqrt{-21}$的范数是$30$。所以它的理想是$\mathfrak{p}_2$、$\mathfrak{p}_3$以及$5$上的两个素理想之一的乘积。因此$[\mathfrak{p}_5] = [\mathfrak{p}_2][\mathfrak{p}_3]$。该群由$1$、$[\mathfrak{p}_2]$、$[\mathfrak{p}_3]$和$[\mathfrak{p}_2\mathfrak{p}_3]$组成，所有平方元素都是$1$。

*阶不是更小。* $21$以下的$x^2 + 21y^2$的值是平方数$0, 1, 4, 9, 16$。所以$2$、$3$和$6$不是范数，$\mathfrak{p}_2$、$\mathfrak{p}_3$和$\mathfrak{p}_2\mathfrak{p}_3$也不是主理想。因此这四个类互不相同，该群是$\mathbb{Z}/2 \times \mathbb{Z}/2$。
:::

::: solution exr:fcls-minus-47
我们有$\omega^2 - \omega + 12 = 0$、$\operatorname{N}(x + y\omega) = x^2 + xy + 12y^2$和$M_K = \frac2\pi\sqrt{47} = 4.364\ldots$。多项式$t^2 - t + 12$在模$2$和模$3$下是$t(t - 1)$，因此两个素数都分裂。生成元是$2$和$3$上的素数的类，而同一个素数上的两个素数的类互为逆元。

*关系。* $\operatorname{N}(\omega) = 12$。数$\omega$不能被$2$整除，因此$2$上的两个素数中只有一个能整除$(\omega)$。所以$(\omega) = \mathfrak{q}^2\mathfrak{r}$，其中$\mathfrak{q}$是$2$上的一个素数，$\mathfrak{r}$是$3$上的一个素数。因此$[\mathfrak{r}] = [\mathfrak{q}]^{-2}$，且$c = [\mathfrak{q}]$生成该群。接下来，$\operatorname{N}(4 + \omega) = 16 + 4 + 12 = 32$，且$4 + \omega$不能被$2$整除。所以$(4 + \omega)$是$2$上的一个素数的五次方，且$c^5 = 1$。

*阶不是更小。* 若$\mathfrak{q}$是主理想，则$x^2 + xy + 12y^2 = 2$，即$(2x + y)^2 + 47y^2 = 8$。所以$y = 0$和$4x^2 = 8$，这不可能。因此$c \neq 1$。由于$5$是素数，$c$的阶是$5$。
:::

::: solution exr:fcls-minus-146
数$146 = 2 \cdot 73$是无平方因子的，且$146 \equiv 2 \pmod 4$。类数$16$不能被$3$整除。因此@thm:fcls-cubes适用。我们有$146 = 3 \cdot 49 - 1$，所以$a = 7$。然后$y = 49 + 146 = 195$且$x = \pm7(49 - 438) = \mp2723$。所以整数解是$(\pm2723, 195)$。验证：$2723^2 + 146 = 7414729 + 146 = 7414875 = 195^3$。
:::

::: solution exr:fcls-cbrt-2
设$\theta = \sqrt[3]{2}$。由于$2 \not\equiv \pm1 \pmod 9$，整数环是$\mathbb{Z}[\theta]$，且$d_K = -108$（@prop:nrmd-pure-cubic）。存在一对复嵌入，所以
$$ M_K = \frac4\pi \cdot \frac{6}{27}\sqrt{108} = 2.940\ldots . $$
不超过该界的唯一素数是$2$，且$x^3 - 2 \equiv x^3 \pmod 2$。因此$(2) = (2, \theta)^3 = (\theta)^3$，范数不超过$2$的唯一素数是主理想$(\theta)$。所以$h_K = 1$。
:::

::: solution exr:fcls-sqrt-82
1. 我们有$\mathcal{O}_K = \mathbb{Z}[\sqrt{82}]$、$d_K = 328$和$M_K = \frac12\sqrt{328} = 9.055\ldots$。素数$2$是分歧的。由于$82 \equiv 1 \pmod 3$，素数$3$分裂为$\mathfrak{p}_3$和$\mathfrak{p}_3' = (3, 1 - \sqrt{82})$。由于$82 \equiv 2 \pmod 5$和$82 \equiv 5 \pmod 7$不是平方数，$5$和$7$是惰性的，范数分别为$25$和$49$。所以生成元是$\mathfrak{p}_2$、$\mathfrak{p}_3$和$\mathfrak{p}_3'$的类，以及$[\mathfrak{p}_3'] = [\mathfrak{p}_3]^{-1}$。

 数$1 + \sqrt{82}$的范数是$-81$。它属于$\mathfrak{p}_3$且不能被$3$整除，所以$(1 + \sqrt{82}) = \mathfrak{p}_3^4$。数$10 + \sqrt{82} = 9 + (1 + \sqrt{82})$的范数是$18$。它也属于$\mathfrak{p}_3$且不能被$3$整除，所以$(10 + \sqrt{82}) = \mathfrak{p}_2\mathfrak{p}_3^2$。因此$[\mathfrak{p}_2] = [\mathfrak{p}_3]^{-2}$。所以$[\mathfrak{p}_3]$生成该群，它的四次方是$1$。
2. 只需证明$\mathfrak{p}_3^2$不是主理想。它的范数是$n = 9$。数$\varepsilon = 9 + \sqrt{82} = 18.05\ldots$的范数是$81 - 82 = -1$，所以它是单位。若$\mathfrak{p}_3^2$是主理想，则它有生成元$\gamma = x + y\sqrt{82}$，满足$2\lvert y\rvert\sqrt{82} < 2\sqrt{9\varepsilon}$。因此$\lvert y\rvert < \sqrt{9 \cdot 18.06/82} < 1.41$，且$y \in \{-1, 0, 1\}$。对于$y = \pm1$，我们需要$x^2 = 82 \pm 9$，即$91$或$73$，而它们都不是平方数。对于$y = 0$，得到$x^2 = 9$和$\gamma = \pm3$。但$(3) = \mathfrak{p}_3\mathfrak{p}_3'$不同于$\mathfrak{p}_3^2$。所以$\mathfrak{p}_3^2$不是主理想，$[\mathfrak{p}_3]$的阶是$4$，且$\operatorname{Cl}(K)$是阶为$4$的循环群。
3. 元素$3$的范数是$9$。因此方程$x^2 - 82y^2 = 9$在整数中有解，且对每一个模数都有解。范数无法察觉到$3$生成另一个理想。
:::

::: solution exr:fcls-hurwitz
设$\omega_1, \dots, \omega_n$是一组整基，设$m \geq C$是整数，且设$T = m^n$。置$\gamma = a/b \in K$。这里$C$如@eq:fcls-hurwitz-constant所述。

*鸽巢原理。* 对$k = 0, 1, \dots, m^n$写出$k\gamma = w_k + \rho_k$，其中$w_k \in \mathcal{O}_K$是$k\gamma$各坐标的整数部分，$\rho_k = \sum_i r_{k,i}\omega_i$是有理数$0 \leq r_{k,i} < 1$。点$(r_{k,1}, \dots, r_{k,n})$在立方体$[0, 1)^n$内。把这个立方体分成$m^n$个边长为$1/m$的小立方体，每个小立方体的形式为$\prod_i[j_i/m, (j_i + 1)/m)$。共有$m^n + 1$个点，因此有两个点，设为$k < l$，落在同一个小立方体中。置$t = l - k$和$w = w_l - w_k$。则$1 \leq t \leq m^n = T$且
$$ t\gamma - w = \rho_l - \rho_k = \sum_i s_i\omega_i \quad \text{with} \quad \lvert s_i\rvert < \frac1m . $$

*范数*。对于每个将 $K$ 映入 $\mathbb{C}$ 的嵌入 $\sigma$，我们有
$$ \lvert\sigma(t\gamma - w)\rvert \leq \sum_i\lvert s_i\rvert\,\lvert\sigma(\omega_i)\rvert < \frac1m\sum_i\lvert\sigma(\omega_i)\rvert \leq \frac Cm \leq 1 . $$
中间的不等式是严格的，因为$\sigma(\omega_i) \neq 0$对所有$i$成立。范数是$n$个共轭的乘积（@prop:nrmd-embeddings），所以$\lvert\operatorname{N}(t\gamma - w)\rvert < 1$。乘以$\lvert\operatorname{N}(b)\rvert$得到$\lvert\operatorname{N}(ta - wb)\rvert < \lvert\operatorname{N}(b)\rvert$。数$T$只依赖于基，不依赖于$a$和$b$。
:::

::: solution exr:fcls-all-principal
有限阿贝尔群$\operatorname{Cl}(K)$是循环群的乘积。因此$\mathcal{O}_K$中有理想$\mathfrak{a}_1, \dots, \mathfrak{a}_r$，其类的阶为$m_1, \dots, m_r$，满足$m_1\cdots m_r = h_K$，且每个类都是乘积$\prod_i[\mathfrak{a}_i]^{k_i}$。设$\mathfrak{a}_i^{m_i} = (\alpha_i)$，其中$\alpha_i \in \mathcal{O}_K$。我们把$K$看作$\mathbb{C}$的子域，在$\mathbb{C}$中选取$x^{m_i} - \alpha_i$的一个根$\beta_i$，并置$L = K(\beta_1, \dots, \beta_r)$。每一步的次数至多为$m_i$，所以$[L : K] \leq m_1\cdots m_r = h_K$。

*理想$\mathfrak{a}_i$。* 由@thm:idfn-ideal-numbers得$\mathfrak{a}_i\mathcal{O}_{K(\beta_i)} = \beta_i\mathcal{O}_{K(\beta_i)}$，从而$\mathfrak{a}_i\mathcal{O}_L = \beta_i\mathcal{O}_L$。我们重复这一理由。在$\mathcal{O}_L$中有$(\mathfrak{a}_i\mathcal{O}_L)^{m_i} = \alpha_i\mathcal{O}_L = (\beta_i\mathcal{O}_L)^{m_i}$。对$L$的每个素理想$\mathfrak{P}$，指数满足$m_iv_{\mathfrak{P}}(\mathfrak{a}_i\mathcal{O}_L) = m_iv_{\mathfrak{P}}(\beta_i)$。约去$m_i$，由唯一分解可知，这些理想本身相等，而不只是它们的幂相等。

*所有理想。* 设$\mathfrak{a}$是$\mathcal{O}_K$的理想。零理想是主理想。否则$\mathfrak{a} = \alpha\prod_i\mathfrak{a}_i^{k_i}$，其中$\alpha \in K^\times$且$k_i \geq 0$。所以$\mathfrak{a}\mathcal{O}_L = \alpha\prod_i\beta_i^{k_i}\mathcal{O}_L$是主理想。生成元在$\mathcal{O}_L$中，因为该理想包含于$\mathcal{O}_L$。
:::

::: solution exr:fcls-fails-26
1. 我们有$a = 3$，所以$y = 9 + 26 = 35$和$x = \pm3(9 - 78) = \mp207$。确实$207^2 + 26 = 42849 + 26 = 42875 = 35^3$。
2. 类数是$6$，且$3 \mid 6$，所以假设$3 \nmid h_K$不成立。对于数对$(1, 3)$，前几步是正确的：$(1 + \sqrt{-26}) = \mathfrak{a}^3$，其中$\operatorname{N}\mathfrak{a} = 3$。错误的一句是“所以$\mathfrak{a}$是主理想”。生成元$u + v\sqrt{-26}$的范数应为$u^2 + 26v^2 = 3$，这不可能。所以$[\mathfrak{a}]$的阶是$3$。
3. 此句之前的步骤未使用班级编号。因此每一个解都给出$(x + \sqrt{-d}) = \mathfrak{a}^3$和$[\mathfrak{a}]^3 = 1$。若$[\mathfrak{a}] = 1$，则其余证明适用，解由@eq:fcls-cubes-solution给出。所以对于任何其他解$[\mathfrak{a}] \neq 1$，其阶为$3$。
:::

::: solution exr:fcls-zeta-11
1. 对于$p \neq 11$，素数在$p$上的残差次数$f$是$p$对$11$的阶（@thm:ramk-cyclotomic）。它整除$10$。若$f = 1$，则$p \equiv 1 \pmod{11}$。至$58$为止，唯一的此类素数是$23$，因为$12$、$34$、$45$和$56$都不是素数。若$f = 2$，则$p \equiv -1 \pmod{11}$且$p^2 \leq 58$，所以$p \leq 7$，因此不存在这样的素数。若$f \geq 5$，则$p^f \leq 58$得出$p = 2$和$f = 5$，因为$2^{10}$和$3^5$过大。但$2^5 = 32 \equiv -1 \pmod{11}$，所以$2$的阶是$10$。在$11$上有一个素数$(1 - \zeta)$，其范数为$11$。在$23$上有十个素数，它们的范数均为$23$。
2. 设$r_1, r_2, r_3$为$f = x^3 + x + 1$的根。范数是$f(\zeta^k)$在$k = 1, \dots, 10$上的乘积。所以
$$ \operatorname{N}(1 + \zeta + \zeta^3) = \prod_{k=1}^{10}\prod_{j=1}^3(\zeta^k - r_j) = \prod_{j=1}^3\frac{r_j^{11} - 1}{r_j - 1} , $$
因为 $\prod_k(r - \zeta^k) = (r^{11} - 1)/(r - 1)$ 和 $10$ 是偶数。分母的乘积是 $\prod_j(r_j - 1) = -f(1) = -3$。令 $s_j = r_j^{11}$。由 $r^3 = -r - 1$ 知，幂和 $P_n = \sum_jr_j^n$ 满足 $P_{n+3} = -P_{n+1} - P_n$，其中 $P_0 = 3$、$P_1 = 0$ 和 $P_2 = -2$。向上推得 $P_{11} = 0$，向下推得 $P_{-11} = -67$。$s_j$ 的乘积是 $(r_1r_2r_3)^{11} = -1$。所以 $\sum_{i<j}s_is_j = s_1s_2s_3\sum_js_j^{-1} = 67$，和
$$ \prod_j(s_j - 1) = s_1s_2s_3 - \sum_{i<j}s_is_j + \sum_js_j - 1 = -1 - 67 + 0 - 1 = -69 . $$
所以范数是 $-69/-3 = 23$。
3. 范数为素数的理想是素理想。所以$(1 + \zeta + \zeta^3)$是$23$上的一个素理想。伽罗瓦群对$23$上的素理想进行传递置换（@thm:ramk-transitive），且将主理想映射到主理想。因此所有十个素理想都是主理想。$11$上的素理想也是主理想。所以@prop:fcls-generators的所有生成元都是平凡的，且$h_K = 1$。
:::

::: solution exr:fcls-nagell
1. 我们有 $D \equiv 7 \pmod 8$，所以 $-D \equiv 1 \pmod 8$。因此 $\alpha$是 $K$的整数。它的范数是 $(1 + D)/4 = 2^m$。$\alpha$在基 $1, \alpha$下的坐标是 $0$和 $1$，所以 $\alpha$不能被 $2$整除。素数 $2$分裂，$(2) = \mathfrak{p}\mathfrak{p}'$（@prop:ramk-quadratic）。$(\alpha)$的所有素因子都落在 $2$之上，且并非两个素因子同时出现，否则 $2$会整除 $\alpha$。所以 $(\alpha)$是其中一个的幂，设为 $\mathfrak{p}$的幂，范数表明指数为 $m$。
2. 由第1部分，$[\mathfrak{p}]$的阶$k$整除$m$。假设$k < m$，并设$\mathfrak{p}^k = (\beta)$，其中$\beta = \frac12(x + y\sqrt{-D})$。那么$x^2 + Dy^2 = 4 \cdot 2^k = 2^{k+2} \leq 2^{m+1}$。但$D = 2^{m+2} - 1 > 2^{m+1}$，所以$y = 0$，从而$\beta = x/2$是有理整数。于是$(\beta) = \mathfrak{p}^k$等于它的共轭$\mathfrak{p}'^k$。这与唯一分解矛盾，因为$\mathfrak{p} \neq \mathfrak{p}'$且$k \geq 1$。所以阶是$m$。这里的半整数很关键：$\alpha$本身不在$\mathbb{Z}[\sqrt{-D}]$中，而$\beta$的方程右边是$4 \cdot 2^k$。
3. 这些域是$\mathbb{Q}(\sqrt{-15})$、$\mathbb{Q}(\sqrt{-31})$和$\mathbb{Q}(\sqrt{-127})$。因此$2 \mid h_K$、$3 \mid h_K$和$5 \mid h_K$，其类数至少为$2$、$3$和$5$。这些是真实值。在每种情况下，超过$2$的素数生成了类群。对于更大的$m$，类数可能是$m$的真倍数。对于$m = 6$，域$\mathbb{Q}(\sqrt{-255})$的类数是$12$。
:::

::: solution exr:fcls-cohen-lenstra
1. 积小于其第一个因子 $1 - \frac1p$，所以 $c_p > \frac1p$。对于另一个上界，令 $x_k = p^{-k}$，令 $P_n = \prod_{k \leq n}(1 - x_k)$，并令 $g_n = P_n - (1 - x_1 - \dots - x_n)$。则 $g_1 = 0$ 且 $g_n = g_{n-1} + x_n(1 - P_{n-1}) > g_{n-1}$。因此 $g_n$ 的极限为正，且 $c_p < \sum_{k \geq 1}p^{-k} = \frac{1}{p - 1}$。该乘积收敛很快。对于 $p = 3$，前 $k = 8$ 项因子给出 $c_3 = 0.440$。同样地，$c_5 = 0.240$ 和 $c_7 = 0.163$。
2. 函数`Classes`或第八章的简化形式给出以下数值。

| $\lvert d_K\rvert$的界 | 数域 | $3 \mid h_K$ | $5 \mid h_K$ | $7 \mid h_K$ |
| --- | --- | --- | --- | --- |
| $10^3$ | $305$ | $84$，或$0.275$ | $52$，或$0.170$ | $30$，或$0.098$ |
| $10^4$ | $3043$ | $1041$，或$0.342$ | $617$，或$0.203$ | $411$，或$0.135$ |
| $3 \cdot 10^4$ | $9125$ | $3290$，或$0.361$ | $1942$，或$0.213$ | $1236$，或$0.135$ |
| 猜想 | | $0.440$ | $0.240$ | $0.163$ |

 这些数值仍低于预期值，且从$10^3$到$10^4$，三个数值均在增加。这并不违背猜想，但也不能作为证明。
3. 设 $D = \lvert d_K\rvert$，设 $p$为能整除 $d_K$的最小素数。它被分裂，因此 $(p) = \mathfrak{p}^2$含有一个素数 $\mathfrak{p}$，其范数为 $p$。我们证明 $\mathfrak{p}$不是主理想的。于是 $[\mathfrak{p}]$的阶为 $2$，且 $h_K$是偶数。若存在生成元 $\frac12(x + y\sqrt{d_K})$，则会得到 $x^2 + Dy^2 = 4p$。情形 $y = 0$不可能成立，因为 $4p$不是平方数。所以 $D \leq 4p$。设 $q > p$为 $d_K$的另一个素因子。若 $p = 2$，则 $d_K$是 $4q$的倍数，且满足 $q \geq 3$，故有 $D \geq 12 > 8$。若 $p \geq 3$，则有 $q \geq 5$，从而得到 $D \geq pq \geq 5p > 4p$。两种情形均与 $D \leq 4p$矛盾。

 所以对于$p = 2$，其行为由$d_K$的素因子个数决定，具有偶类数的域所占比例趋近于$1$。该猜想涉及无法由上述规则解释的类群部分。
:::

::: solution exr:fcls-compute
该程序在`Group`中实现，在@alg:fcls-class-group中调用，搜索规模不断翻倍，直到群变为有限群且其阶由`Classes`给出。共有$243$个域，其中$122$个是虚域（带有$d = -1$），还有$121$个实域。除以下$37$种情况外，所有群均为循环群。

| 组别 | $d$ |
| --- | --------- |
| $\mathbb{Z}/2 \times \mathbb{Z}/2$ | $-195$, $-190$, $-177$, $-133$, $-130$, $-102$, $-93$, $-85$, $-78$, $-70$, $-57$, $-42$, $-33$, $-30$, $-21$, $130$, $170$, $195$ |
| $\mathbb{Z}/2 \times \mathbb{Z}/4$ | $-154$, $-145$, $-141$, $-138$, $-114$, $-77$, $-69$, $-66$, $-65$ |
| $\mathbb{Z}/2 \times \mathbb{Z}/6$ | $-186$, $-182$, $-174$, $-170$, $-129$, $-110$ |
| $\mathbb{Z}/2 \times \mathbb{Z}/8$ | $-185$, $-161$ |
| $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/2$ | $-165, -105$ |

订单使用第8章的简化形式，在`ClassNumber`函数中通过`quadratic`包进行检验。两个程序没有共享代码，且在所有$243$域上结果一致。`classgroup`包的测试`TestTable`重复了这一过程。
:::

::: solution exr:fcls-lean
```lean
import Mathlib.NumberTheory.Zsqrtd.Basic
import Mathlib.RingTheory.PrincipalIdealDomain

/-- Every element of the ideal `(2, 1 + √-5)` has an even sum of coordinates. -/
lemma even_of_mem (z : ℤ√(-5)) (hz : z ∈ Ideal.span {(2 : ℤ√(-5)), ⟨1, 1⟩}) :
    Even (z.re + z.im) := by
  rcases Ideal.mem_span_pair.mp hz with ⟨a, b, rfl⟩
  refine ⟨a.re + a.im + b.re - 2 * b.im, ?_⟩
  simp
  ring

example : ¬ (Ideal.span {(2 : ℤ√(-5)), ⟨1, 1⟩}).IsPrincipal := by
  rintro ⟨g, hg⟩
  have hgI : g ∈ Ideal.span {(2 : ℤ√(-5)), ⟨1, 1⟩} := by
    rw [hg]; exact Submodule.mem_span_singleton_self g
  have h2 : (2 : ℤ√(-5)) ∈ Submodule.span (ℤ√(-5)) {g} := by
    rw [← hg]; exact Ideal.subset_span (by simp)
  have h1 : (⟨1, 1⟩ : ℤ√(-5)) ∈ Submodule.span (ℤ√(-5)) {g} := by
    rw [← hg]; exact Ideal.subset_span (by simp)
  obtain ⟨u, hu⟩ := Submodule.mem_span_singleton.mp h2
  obtain ⟨v, hv⟩ := Submodule.mem_span_singleton.mp h1
  -- the norms: N(u) N(g) = 4 and N(v) N(g) = 6
  have n2 := congrArg Zsqrtd.norm hu
  have n1 := congrArg Zsqrtd.norm hv
  simp only [smul_eq_mul, Zsqrtd.norm_mul] at n2 n1
  have e2 : Zsqrtd.norm (2 : ℤ√(-5)) = 4 := rfl
  have e1 : Zsqrtd.norm (⟨1, 1⟩ : ℤ√(-5)) = 6 := rfl
  rw [e2] at n2
  rw [e1] at n1
  have hn : ∀ z : ℤ√(-5), Zsqrtd.norm z = z.re ^ 2 + 5 * z.im ^ 2 := by
    intro z; simp [Zsqrtd.norm_def]; ring
  rw [hn, hn] at n2 n1
  have hev := even_of_mem g hgI
  obtain ⟨k, hk⟩ := hev
  -- the norm of g divides 2, so it is 1 or 2
  have hg1 : g.re ^ 2 + 5 * g.im ^ 2 ∣ 2 := by
    have a : g.re ^ 2 + 5 * g.im ^ 2 ∣ 4 := ⟨u.re ^ 2 + 5 * u.im ^ 2, by linarith⟩
    have b : g.re ^ 2 + 5 * g.im ^ 2 ∣ 6 := ⟨v.re ^ 2 + 5 * v.im ^ 2, by linarith⟩
    have := dvd_sub b a
    norm_num at this
    exact this
  have hpos : 0 ≤ g.re ^ 2 + 5 * g.im ^ 2 := by positivity
  have hle := Int.le_of_dvd (by norm_num) hg1
  have him : g.im = 0 := by nlinarith [sq_nonneg g.re, sq_nonneg g.im]
  rw [him] at hg1 hle hk
  have hre : g.re ^ 2 ≤ 2 := by simpa using hle
  have : g.re = 1 ∨ g.re = -1 ∨ g.re = 0 := by
    have : -1 ≤ g.re ∧ g.re ≤ 1 := by constructor <;> nlinarith
    omega
  rcases this with h | h | h <;> simp [h] at hg1 hk <;> omega
```

引理说明，对于理想中的每一个 $x + y\sqrt{-5}$，$x + y$ 都是偶数。如果 $g$ 生成该理想，那么 $\operatorname{N}(g)$ 整除两个生成元的范数 $4$ 和 $6$，因此也整除 $2$。由 $x^2 + 5y^2 \leq 2$ 可得 $y = 0$ 和 $\lvert x\rvert \leq 1$。接着 $x + y$ 也给出 $x = 0$，而 $0$ 不整除 $2$。
:::
