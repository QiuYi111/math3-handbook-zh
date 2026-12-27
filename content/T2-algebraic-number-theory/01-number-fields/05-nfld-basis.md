---
title: 一组整基
---

$\mathbb{Q}(\sqrt d)$的整数是形如$a + b\omega$的和，其中$a$和$b$都是整数。现在我们来证明，每个数域的整数都有这种形式。这样，$K$的一个整数就可以用一个由$n$个有理整数组成的向量来表示。

::: definition def:nfld-integral-basis (整基)
数域$K$的一组**整基**，是一列$K$中的整数$\omega_1, \dots, \omega_n$，使得每个$\alpha \in \mathcal{O}_K$都能唯一地写成$a_1\omega_1 + \dots + a_n\omega_n$，其中$a_1, \dots, a_n \in \mathbb{Z}$。
:::

::: lean def:nfld-integral-basis
:::

一个整数基是阿贝尔群$\mathcal{O}_K$的一个基。$K$关于$\mathbb{Q}$的基若由整数构成，并不一定就是。列表$1, \sqrt{-3}$是$\mathbb{Q}(\sqrt{-3})$的一个基，但$(1 + \sqrt{-3})/2$不是由它通过整数系数线性组合得到的。

::: theorem thm:nfld-integral-basis (整基的存在性)
设$K$是次数为$n$的数域。则$\mathcal{O}_K$是秩为$n$的自由阿贝尔群。$K$的每一组整基也是$K$在$\mathbb{Q}$上的一组基。
:::

::: proof
取$K$在$\mathbb{Q}$上的一组基。由@prop:nfld-fractions，它的每个元素乘以一个正整数后都属于$\mathcal{O}_K$。所以存在$e_1, \dots, e_n$，它是$K$在$\mathbb{Q}$上的一组基，且对每个 i 都有$e_i \in \mathcal{O}_K$。

对$\alpha \in \mathcal{O}_K$，乘积$\alpha e_i$是$K$中的整数，所以它们在$\mathbb{Q}$上的迹属于$\mathbb{Z}$（见 A7，@lem:intx-trace-integral）。这给出阿贝尔群的一个同态
$$ T \colon \mathcal{O}_K \to \mathbb{Z}^n, \qquad T(\alpha) = (\operatorname{Tr}(\alpha e_1), \dots, \operatorname{Tr}(\alpha e_n)) . $$ {#eq:nfld-trace-map}
我们来证明$T$是单射。设$T(\alpha) = 0$。迹$\mathbb{Q}$线性，而$e_i$是一组基，所以对所有$\beta \in K$，都有$\operatorname{Tr}(\alpha\beta) = 0$。若$\alpha \neq 0$，取$\beta = \alpha^{-1}$，则由上式得$\operatorname{Tr}(1) = 0$。但$\operatorname{Tr}(1) = n \neq 0$。所以$\alpha = 0$。

则$\mathcal{O}_K$同构于$\mathbb{Z}^n$的一个子群，并且是秩为$r \leq n$的自由阿贝尔群（A4，@thm:snf-submodule-free）。$\mathcal{O}_K$中的$n$个元素$e_1, \dots, e_n$在$\mathbb{Z}$上线性无关。在秩为$r$的自由阿贝尔群中，任意$r + 1$个元素都线性相关，所以$r = n$。

设$\omega_1, \dots, \omega_n$是一组整基。$\omega_i$之间有有理系数关系时，乘以公分母就得到整系数关系。所以$\omega_i$在$\mathbb{Q}$上线性无关，而$n$个线性无关的元素构成$K$的一组基。
:::

::: lean thm:nfld-integral-basis
:::

这个证明给出了比命题本身更多的内容。单射$T$把$e_1, \dots, e_n$映为线性无关的向量，这些向量生成$\mathbb{Z}^n$的一个有限指数子群。所以$e_i$的整系数线性组合在$\mathcal{O}_K$中构成有限指数子群，而且可能的分母只有有限多个。第二章把它变成一个算法，并用矩阵$(\operatorname{Tr}(e_ie_j))$的行列式来度量。

::: corollary cor:nfld-ideal-rank (理想都是秩为$n$的自由阿贝尔群)
设$I$是$\mathcal{O}_K$的一个非零理想。则$I$是秩为$n$的自由阿贝尔群，并且环$\mathcal{O}_K/I$是有限的。
:::

::: proof
根据@prop:nfld-fractions，理想$I$包含一个正整数$m$，故$m\mathcal{O}_K \subseteq I \subseteq \mathcal{O}_K$。作为秩为$n$的自由群的子群，$I$是秩为$r \leq n$的自由群。它包含$m\mathcal{O}_K$，后者是秩为$n$的自由群，故$r = n$。商群$\mathcal{O}_K/I$是$\mathcal{O}_K/m\mathcal{O}_K$的商群，而该群同构于$(\mathbb{Z}/m\mathbb{Z})^n$，有$m^n$个元素。
:::

::: lean cor:nfld-ideal-rank
:::

::: example ex:nfld-ideal-basis (理想的基)
在$\mathbb{Z}[\sqrt{-5}]$中，令$I = (2, 1 + \sqrt{-5})$。$I$的元素是$2$、$2\sqrt{-5}$、$1 + \sqrt{-5}$和$\sqrt{-5}(1 + \sqrt{-5}) = -5 + \sqrt{-5}$的整系数线性组合。这四项都能用$2$和$1 + \sqrt{-5}$线性表示，因为$2\sqrt{-5} = 2(1 + \sqrt{-5}) - 2$，$-5 + \sqrt{-5} = (1 + \sqrt{-5}) - 3 \cdot 2$。所以$2, 1 + \sqrt{-5}$是群$I$的一组基，而$I$由所有满足$a \equiv b \pmod 2$的$a + b\sqrt{-5}$组成。这个商有两个元素。
:::

在这个例子里，理想的两个生成元同时也是群的一组基。这只是巧合。理想$(3)$有一个生成元，它的基是$3, 3\sqrt{-5}$。

## 更换基

一个域有很多组整基。设$\omega_1, \dots, \omega_n$是其中一组，设$\eta_j = \sum_i c_{ij}\omega_i$，其中$c_{ij} \in \mathbb{Z}$。列表$\eta_j$是一组整基，当且仅当矩阵$C = (c_{ij})$有整数元素组成的逆矩阵，即$\det C = \pm 1$。在$\mathbb{Q}(\sqrt{-5})$中，列表$1, \sqrt{-5}$和$1, 7 + \sqrt{-5}$都是整基。列表$1, 2 + 3\sqrt{-5}$的行列式为$3$，它是一组基，生成指标为$3$的子群。

## 用一个生成元生成整数环

对于二次域，$1, \omega$是一组整基，所以$\mathcal{O}_K = \mathbb{Z}[\omega]$。这个域有本原元；在这里，整数环也有一个本原元。

::: definition def:nfld-power-basis (幂积分基)
$K$的一组**幂整基**，是形如$1, \alpha, \dots, \alpha^{n-1}$的一组整基。它存在，当且仅当存在$\alpha \in \mathcal{O}_K$，使得$\mathcal{O}_K = \mathbb{Z}[\alpha]$。有幂整基的域称为单生成域。
:::

::: lean def:nfld-power-basis
:::

这两个条件之所以等价，原因如下。若$\mathcal{O}_K = \mathbb{Z}[\alpha]$，则$\alpha$生成$K$，并且它的极小多项式是次数为$n$的首一整系数多项式。用它作除法，就能把$\mathbb{Z}[\alpha]$中每个元素写成不超过$\alpha^{n-1}$的幂的线性组合。

::: example ex:nfld-power-basis ($\mathbb{Q}(\sqrt[3]{10})$中的环$R$)
在@ex:nfld-cbrt10和@eq:nfld-cbrt10-products中，我们遇到了环$R = \mathbb{Z} + \mathbb{Z}\theta + \mathbb{Z}b$与$\theta = \sqrt[3]{10}$。既非$\mathbb{Z}[\theta]$，也非$b$的分母提示$R$有一个生成元。但$b^2 = b + 2 + \theta$，所以$\theta = b^2 - b - 2$在$\mathbb{Z}[b]$中，且$R = \mathbb{Z}[b]$。第二章表明$R = \mathcal{O}_K$，所以$1, b, b^2$是幂整数基。
:::

分圆域也是单生成的。数$1, \zeta_5, \zeta_5^2, \zeta_5^3$都是整数，并且构成$\mathbb{Q}(\zeta_5)$在$\mathbb{Q}$上的一组基；第九章证明，对每个$m$，$\mathbb{Z}[\zeta_m]$都是$\mathbb{Q}(\zeta_m)$的整数环。一列整数即使构成$\mathbb{Q}$上的基，也永远不足以作为证明，正如$1, \sqrt{-3}$所示。

每个数域都有幂整基吗？我们计算过的每个整数环都有。但答案是否定的：$x^3 - x^2 - 2x - 8$的一个根生成的数域没有幂整基。这是戴德金的一个例子，第四章通过计数$2$上方的素理想来说明它。所以，我们不能把理论建立在一个生成元上；上面的定理给出群的$n$个生成元，它才是恰当的一般性陈述。

::: check chk:nfld-basis
1. $1, \sqrt 2, \sqrt 3, \sqrt 6$是$\mathbb{Q}(\sqrt 2, \sqrt 3)$的一个整数基吗？看$(\sqrt 2 + \sqrt 6)/2$。
2. 一个立方域中$\mathcal{O}_K/2\mathcal{O}_K$有多少个元素？
3. 对哪些整数 $a, b$，$1, a + bi$是$\mathbb{Q}(i)$的一个整数基？
:::
