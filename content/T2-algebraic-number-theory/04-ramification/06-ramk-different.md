---
title: 差
---

判别式是一个数。它说明$p$上方某个素数的$e > 1$，但没说明是哪一个；对于扩张$L$/$K$，它什么也没说。本节要找一个$\mathcal{O}_L$的理想，它的素因子恰好是分歧的素数$\mathfrak{P}$。当$K = \mathbb{Q}$时，它的范数为$\lvert d_L \rvert$。思路是问：当所有迹都必须取整数值时，一个集合能比$\mathcal{O}_L$大多少。

## 整数环的对偶

设$K \subseteq L$为数域。集合
$$ \mathcal{O}_L^{\vee} = \{x \in L : \operatorname{Tr}_{L/K}(xy) \in \mathcal{O}_K \text{ for all } y \in \mathcal{O}_L\} $$ {#eq:ramk-dual}
是$\mathcal{O}_L$关于迹的*对偶*。它包含$\mathcal{O}_L$，因为整数的迹是整数（@prop:nrmd-embeddings）。

::: lemma lem:ramk-dual (对偶是一个分式理想)
集合$\mathcal{O}_L^{\vee}$是$\mathcal{O}_L$的一个分式理想，并包含$\mathcal{O}_L$。
:::

::: proof
由定义可知，它对加法和乘以$\mathcal{O}_L$中的元素封闭。还需要一个公分母。取$L$在$K$上的一组基$w_1, \dots, w_r$，使所有$w_i$都在$\mathcal{O}_L$中，并令$D = \det(\operatorname{Tr}_{L/K}(w_iw_j))$。那么$D \in \mathcal{O}_K$；由A7，得@lem:intx-trace-form，且$D \neq 0$。设$x = \sum_j x_jw_j$在对偶中，且$x_j \in K$。数$\operatorname{Tr}_{L/K}(xw_i) = \sum_j x_j\operatorname{Tr}_{L/K}(w_jw_i)$都属于$\mathcal{O}_K$。由克拉默法则，对每个$j$都有$Dx_j \in \mathcal{O}_K$。所以$Dx \in \mathcal{O}_L$，并且$D\mathcal{O}_L^{\vee} \subseteq \mathcal{O}_L$。
:::

::: lean lem:ramk-dual
:::

::: definition def:ramk-different (差)
$L$在$K$上的*差*是$\mathcal{O}_L$的理想$\mathfrak{D}_{L/K} = (\mathcal{O}_L^{\vee})^{-1}$。当$K = \mathbb{Q}$时，它就是**数域的差**$L$，记作$\mathfrak{D}_L$。
:::

::: lean def:ramk-different
:::

它包含在$\mathcal{O}_L$中，因为对偶包含$\mathcal{O}_L$。这个名字来自根之差。若$\mathcal{O}_K = \mathbb{Z}[a]$，则该差由$f'(a) = \prod_{j > 1}(a - a_j)$生成，即$a = a_1$与其共轭之差的乘积。

::: proposition prop:ramk-different-derivative (差与导数)
设$\mathcal{O}_K = \mathbb{Z}[a]$，并设$f(x)$是$a$的最小多项式。则$\mathfrak{D}_K = f'(a)\mathcal{O}_K$。
:::

::: proof
设$a_1, \dots, a_n$是$a$的共轭。分式$1/f(x)$的部分分式为$\sum_i \frac{1}{f'(a_i)(x - a_i)}$。把两边按$1/x$的幂展开，比较$x^{-k-1}$的系数。由于$1/f(x) = x^{-n} + \dots$的系数都是整数，我们得到
$$ \operatorname{Tr}\Bigl(\frac{a^k}{f'(a)}\Bigr) = \sum_{i=1}^{n} \frac{a_i^k}{f'(a_i)} = \begin{cases} 0 & \text{for } 0 \leq k \leq n - 2, \\ 1 & \text{for } k = n - 1, \end{cases} $$ {#eq:ramk-euler}
且当$k \geq n$时也是整数。令$v_j = a^j/f'(a)$，其中$0 \leq j < n$。这些$v_j$生成群$f'(a)^{-1}\mathcal{O}_K$，且都在对偶中。以$\operatorname{Tr}(a^iv_j)$为元素的矩阵在第二条对角线上方只有$0$，在对角线上只有$1$，所以其行列式为$\pm 1$。设$x = \sum_j x_jv_j$在对偶中，且$x_j \in \mathbb{Q}$。这$n$个数$\operatorname{Tr}(a^ix)$是整数，而该矩阵的逆也有整数元素。所以$x_j$都是整数。因此对偶是$f'(a)^{-1}\mathcal{O}_K$。
:::

::: lean prop:ramk-different-derivative
:::

## 差的范数

::: theorem thm:ramk-different-norm (差的范数)
对每个数域$K$，有$\operatorname{N}\mathfrak{D}_K = \lvert d_K \rvert$。
:::

::: proof
设$\omega_1, \dots, \omega_n$是一组整基。迹形式非退化，所以有$K$的对偶基$\omega_1^\vee, \dots, \omega_n^\vee$，满足当$i = j$时$\operatorname{Tr}(\omega_i\omega_j^\vee) = 1$，当$i \neq j$时$0$。对$x = \sum_j x_j\omega_j^\vee$，有$\operatorname{Tr}(x\omega_j) = x_j$。所以$x \in \mathcal{O}_K^\vee$当且仅当所有$x_j$都是整数，并且$\omega_j^\vee$是群$\mathcal{O}_K^\vee$的一组基。特别地
$$ \omega_i = \sum_{j=1}^{n} \operatorname{Tr}(\omega_i\omega_j)\,\omega_j^\vee . $$
因此，迹矩阵用$\mathcal{O}_K^\vee$的一组基表示$\mathcal{O}_K$的一组基，而指数$[\mathcal{O}_K^\vee : \mathcal{O}_K]$等于其行列式$d_K$的绝对值。

这个指数也是一个范数。取正整数$m$，使$m\mathcal{O}_K^\vee \subseteq \mathcal{O}_K$。乘以$m$表明，$[\mathcal{O}_K^\vee : \mathcal{O}_K]$是$m\mathcal{O}_K^\vee$中$m\mathcal{O}_K$的指数。这就是$\operatorname{N}(m\mathcal{O}_K)/\operatorname{N}(m\mathcal{O}_K^\vee)$。由于$m\mathcal{O}_K = m\mathcal{O}_K^\vee \cdot \mathfrak{D}_K$，且范数具有乘法性，商为$\operatorname{N}\mathfrak{D}_K$。
:::

::: lean thm:ramk-different-norm
:::

::: example ex:ramk-different (两个域的差)
在$\mathbb{Q}(\sqrt{-5})$中，数$x + y\sqrt{-5}$属于对偶当且仅当$2x$和$-10y$都是整数。所以$\frac12, \frac{\sqrt{-5}}{10}$是对偶的一组基（@fig:ramk-different）。它是由$1/(2\sqrt{-5})$和$\mathfrak{D} = (2\sqrt{-5})$生成的分式理想；正如$f'(\sqrt{-5})$关于$f(x) = x^2 + 5$所说的那样，这也是成立的。它的范数是$20$。取$\mathfrak{p}_2^2 = (2)$和$\mathfrak{p}_5 = (\sqrt{-5})$，得到$\mathfrak{D} = \mathfrak{p}_2^2\,\mathfrak{p}_5$。

在$\mathbb{Q}(\theta)$中，取$\theta = \sqrt[3]{2}$，有$\mathfrak{D} = (3\theta^2)$，范数为$27 \cdot 4 = 108$。由@ex:ramk-cbrt2，这就是$\mathfrak{p}_3^3\,\mathfrak{p}_2^2$，其中$\mathfrak{p}_2 = (\theta)$，$\mathfrak{p}_3 = (\theta + 1)$。
:::

::: figure fig:ramk-different {fig=t2-ramk-different width=0.7}
在迹对偶中（所有点），环$\mathbb{Z}[\sqrt{-5}]$（大点）。环的一个格含有对偶的$20$个格，而$20 = \lvert d_K \rvert$是差的范数。
:::

在这两个例子中，两个素数在第一个域里的指数都是$e = 2$，在第二个域里都是$e = 3$。在$\mathfrak{D}$中的指数，第一个域中是$2$和$1$，第二个域中是$2$和$3$。下一个定理说明何时指数为$e - 1$。

## 素理想处的指数

::: theorem thm:ramk-different-exponent (差的指数)
设$\mathfrak{P}$是$L$中位于$K$的素数$\mathfrak{p}$之上的素数，分歧指数为$e$。则$\mathfrak{P}^{e-1}$整除$\mathfrak{D}_{L/K}$。$\mathfrak{P}$在$\mathfrak{D}_{L/K}$中的指数等于$e - 1$，当且仅当$e$不被$\mathcal{O}_K/\mathfrak{p}$的特征整除。
:::

::: proof
设$k = \mathcal{O}_K/\mathfrak{p}$和$\ell = \mathcal{O}_L/\mathfrak{P}$，并写出$\mathfrak{p}\mathcal{O}_L = \mathfrak{P}^e\mathfrak{q}$，其中$\mathfrak{P}$不能整除$\mathfrak{q}$。

*一个判据。* 对于$m \geq 0$，理想$\mathfrak{P}^m$整除$\mathfrak{D}_{L/K}$当且仅当$\mathfrak{P}^{-m} \subseteq \mathcal{O}_L^\vee$。由于$\mathfrak{P}^{-m}$在乘以$\mathcal{O}_L$下封闭，这说明$T = \operatorname{Tr}_{L/K}(\mathfrak{P}^{-m})$包含于$\mathcal{O}_K$。这里$T$是一个$\mathcal{O}_K$-模，而$\mathfrak{p}$可逆，因此这成立当且仅当$\mathfrak{p}T \subseteq \mathfrak{p}$。迹关于$K$是线性的，所以$\mathfrak{p}T$是$\mathfrak{p}\mathfrak{P}^{-m}$的迹的集合。因此
$$ \mathfrak{P}^m \mid \mathfrak{D}_{L/K} \iff \operatorname{Tr}_{L/K}(J) \subseteq \mathfrak{p} \quad \text{for } J = \mathfrak{P}^{e-m}\mathfrak{q} . $$ {#eq:ramk-trace-criterion}
对于$m \leq e$，$J$是$\mathcal{O}_L$的理想。根据@thm:ramk-fundamental证明的第1步和第2步，$\operatorname{Tr}_{L/K}(x)$在$k$中关于$x \in \mathcal{O}_L$的类，等于$x$在$k$上的向量空间$\mathcal{O}_L/\mathfrak{p}\mathcal{O}_L$中作乘法的迹。

*$m = e - 1$的情形。* 这里$J = \mathfrak{P}\mathfrak{q}$。对于$x \in J$，幂$x^e$在$\mathfrak{p}\mathcal{O}_L$中。因此乘以$x$在$\mathcal{O}_L/\mathfrak{p}\mathcal{O}_L$上的运算是幂零的，其迹为$0$。由@eq:ramk-trace-criterion可知，$\mathfrak{P}^{e-1}$整除$\mathfrak{D}_{L/K}$。

*$m = e$的情形。* 这里$J = \mathfrak{q}$。我们有$\mathcal{O}_L/\mathfrak{p}\mathcal{O}_L \cong \mathcal{O}_L/\mathfrak{P}^e \times \mathcal{O}_L/\mathfrak{q}$，且元素$x \in \mathfrak{q}$在第二个因子上作用为$0$。在第一个因子上有链$\mathfrak{P}^j/\mathfrak{P}^e$，并且由@eq:ramk-graded可知，$x$在它的$e$个步骤的每一步上，都通过乘以其在$\ell$上的类$\bar x$来作用。因此
$$ \operatorname{Tr}_{L/K}(x) \bmod \mathfrak{p} = e \cdot \operatorname{Tr}_{\ell/k}(\bar x) \quad \text{for } x \in \mathfrak{q} . $$ {#eq:ramk-e-times-trace}
由于$\mathfrak{q}$与$\mathfrak{P}$互素，$\bar x$取遍$\ell$中的所有值。有限域$k$的扩张$\ell$是可分离的，因此$\operatorname{Tr}_{\ell/k}$不是零映射。所以$\operatorname{Tr}_{L/K}(\mathfrak{q}) \subseteq \mathfrak{p}$成立当且仅当$e = 0$在$k$中成立。由@eq:ramk-trace-criterion可知，$\mathfrak{P}^e$整除$\mathfrak{D}_{L/K}$当且仅当$k$的特征整除$e$。
:::

::: lean thm:ramk-different-exponent
:::

对于$e = 1$，该定理说明$\mathfrak{P}$不整除$\mathfrak{D}_{L/K}$。对于$e \geq 2$，它整除。所以*$\mathfrak{D}_{L/K}$的素因子就是满足$e(\mathfrak{P}/\mathfrak{p}) \geq 2$的素数$\mathfrak{P}$*，并且$K$中只有有限多个素数在$L$中分歧。对于$K = \mathbb{Q}$，范数再次给出@thm:ramk-discriminant，而且更多：如果$p$不整除任何一个$e_i$，那么$p$在$d_K$中的指数为$\sum (e_i - 1)f_i$。对于$p = 503$，在 Dedekind 域中这等于$1$。当$e$与特征互素时，分歧称为驯分歧，否则称为野分歧。素数$2$在$\mathbb{Q}(\sqrt{-5})$中是野分歧的，在$\mathbb{Q}(\sqrt[3]{2})$中是驯分歧的。

## 塔

::: corollary cor:ramk-tower (塔中的差与判别式)
设$F \subseteq K \subseteq L$为数域。则
$$ \mathfrak{D}_{L/F} = \mathfrak{D}_{L/K} \cdot \mathfrak{D}_{K/F}\mathcal{O}_L , \qquad \lvert d_L \rvert = \lvert d_K \rvert^{[L : K]} \cdot \operatorname{N}\mathfrak{D}_{L/K} . $$ {#eq:ramk-tower}
所以 $d_K^{[L : K]}$整除 $d_L$。
:::

::: lean cor:ramk-tower
:::

证明见@exr:ramk-tower。这就是第二章在@ex:nrmd-i-sqrt5之后给出的公式。对于$L = \mathbb{Q}(i, \sqrt5)$，我们有$d_L = 400$，三个二次子域给出
$$ 400 = (-4)^2 \cdot 25 = 5^2 \cdot 16 = (-20)^2 \cdot 1 . $$ {#eq:ramk-400}
最后的因子是相对差的范数。因此在$\mathbb{Q}(\sqrt{-5})$上，差为$(1)$，且$\mathbb{Q}(\sqrt{-5})$中没有素数在$L$中分歧。

::: check chk:ramk-different
1. 根据定义求$\mathbb{Q}(\sqrt5)$的差，并检验其范数。
2. 设$p$为奇素数。由@thm:ramk-different-exponent求$(1 - \zeta_p)$在$\mathbb{Q}(\zeta_p)$的差中的指数，并将其范数与@eq:nrmd-cyclotomic比较。
3. 以$x^3 - x^2 + x + 1$的根生成的域满足$d_K = -44$。求$2$和$11$上素理想的$e$，以及它们在差中的指数。
:::
