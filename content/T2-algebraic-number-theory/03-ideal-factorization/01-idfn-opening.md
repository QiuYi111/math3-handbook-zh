---
title: 遗漏的解
---

在@sec:nfld-opening中，方程
$$ y^2 + 26 = x^3 $$ {#eq:idfn-26}
解为$(3, \pm 1)$和$(35, \pm 207)$。该证明假设了$\mathbb{Z}[\sqrt{-26}]$中的唯一分解性，并仅得到第二组解。解$(3, 1)$属于@eq:nfld-27的两种分解形式。
$$ 3 \cdot 3 \cdot 3 = 27 = \beta\beta', \qquad \beta = 1 + \sqrt{-26}, \quad \beta' = 1 - \sqrt{-26} , $$
其中所有因子都是不可约的（@ex:nfld-27）。

## 不是数的公因子

数$3$和$\beta$都不可约，且互不整除。所以它们在$\mathbb{Z}[\sqrt{-26}]$中的公因子是$1$和$-1$。然而，它们表现得像是共享了什么，因为$\beta\beta'$的因子$3$既不能整除$\beta$，也不能整除$\beta'$。

在$\mathbb{Z}$中，$a$与$b$的最大公因数生成由所有$ra + sb$构成的理想。所以我们用理想本身来代替这个缺失的数：
$$ \mathfrak{q} = (3, \beta), \qquad \mathfrak{q}' = (3, \beta') . $$
生成元的乘积生成两个理想的积。利用$\beta + \beta' = 2$和$\beta\beta' = 27$，得到$\beta^2 = 2\beta - 27$。

- $\mathfrak{q}^2 = (9, 3\beta, \beta^2) = (9, 3\beta, 2\beta) = (9, \beta)$，因为$27$是$9$的倍数。
- $\mathfrak{q}^3 = (3, \beta)(9, \beta)$包含$3\beta$和$\beta^2 + 27 = 2\beta$，因此$\beta$。它所有的生成元$27, 3\beta, 9\beta, \beta^2$都是$\beta$的倍数。所以$\mathfrak{q}^3 = (\beta)$。
- $\mathfrak{q}\mathfrak{q}' = (9, 3\beta, 3\beta', 27) = 3(3, \beta, \beta', 9)$。最后的理想包含$3$，也包含$\beta + \beta' = 2$，因此包含$1$。所以$\mathfrak{q}\mathfrak{q}' = (3)$。

同样地，$\mathfrak{q}'^3 = (\beta')$。现在两个分解有了同一个来源：
$$ (3)(3)(3) = (\mathfrak{q}\mathfrak{q}')^3 = \mathfrak{q}^3\mathfrak{q}'^3 = (\beta)(\beta') . $$ {#eq:idfn-27}
@fig:idfn-opening展示了这两种分组方式。理想的$\mathfrak{q}$没有生成元。若存在生成元，它会同时整除$3$和$\beta$，因此它是$\pm 1$。那么$\mathfrak{q}$和$\mathfrak{q}^3 = (\beta)$就是整个环，但$\beta$不是单位。

## 错误的一步

原来的证明说：因数$y + \sqrt{-26}$和$y - \sqrt{-26}$没有公因数，且它们的乘积是一个立方数，因此每个因数都是立方数。我们将看到这一点对理想也成立。如果理想$(y + \sqrt{-26})$和$(y - \sqrt{-26})$没有公因式，那么
$$ (y + \sqrt{-26}) = \mathfrak{a}^3 $$ {#eq:idfn-cube}
对理想$\mathfrak{a}$而言。证明还需要一步：从“$\mathfrak{a}^3$有生成元”推到“$\mathfrak{a}$有生成元”。对$y = 1$来说，这一步是错的，因为$\mathfrak{a} = \mathfrak{q}$。

## 一个正确的答案，却有错误的解释。

取$y^2 + 5 = x^3$。同样的证明在$\mathbb{Z}[\sqrt{-5}]$中得到$y + \sqrt{-5} = (a + b\sqrt{-5})^3$。$\sqrt{-5}$的系数给出$b(3a^2 - 5b^2) = 1$。所以$b = \pm 1$和$3a^2 = 5 \pm 1$，而没有任何整数$a$满足它们。这个证明说无解，搜索也找不到解。但它的理由是错的，因为$\mathbb{Z}[\sqrt{-5}]$也不具备唯一分解性。T1在那里找到了$6$的两种分解（T1，@exr:sqs-sqrt-minus-5），理想也能解释它们。

::: example ex:idfn-six (6 的两种因式分解方式)
设$\alpha = 1 + \sqrt{-5}$和$\alpha' = 1 - \sqrt{-5}$，则$6 = 2 \cdot 3 = \alpha\alpha'$。置
$$ \mathfrak{p}_2 = (2, \alpha), \qquad \mathfrak{p}_3 = (3, \alpha), \qquad \mathfrak{p}_3' = (3, \alpha') . $$
于是$\mathfrak{p}_2\mathfrak{p}_3 = (6, 2\alpha, 3\alpha, \alpha^2)$。所有生成元都是$\alpha$的倍数，且$3\alpha - 2\alpha = \alpha$。所以$\mathfrak{p}_2\mathfrak{p}_3 = (\alpha)$。$\mathfrak{p}_2$的共轭是$(2, \alpha') = \mathfrak{p}_2$，因为$\alpha' = 2 - \alpha$。因此$\mathfrak{p}_2\mathfrak{p}_3' = (\alpha')$。由 A7 得@prop:dede-quadratic-primes、$\mathfrak{p}_2^2 = (2)$和$\mathfrak{p}_3\mathfrak{p}_3' = (3)$。$6$的两种分解都是$\mathfrak{p}_2\,\mathfrak{p}_2\,\mathfrak{p}_3\,\mathfrak{p}_3'$的分组。
:::

为什么@eq:idfn-cube之后的那一步对$-26$失效，对$-5$却无妨？答案是一个属于该域的有限群。它在$\sqrt{-26}$处的阶为$6$，在$\sqrt{-5}$处的阶为$2$，并且只有当$6$能被$3$整除时，这一点才成立。后面几节会讲清楚，然后@sec:idfn-equations再回到这两个方程。

::: check chk:idfn-opening
1. 证明 $\mathfrak{q} = (3, 2 - \sqrt{-26})$。
2. 理想$\mathfrak{q}^2\mathfrak{q}'$是$27$背后六个理想分成三组的第三种方式。它是主理想吗？
3. $3$和$7$在$\mathbb{Z}[\sqrt{-5}]$中不可约，且$21 = 3 \cdot 7 = (4 + \sqrt{-5})(4 - \sqrt{-5})$。计算$(3, 4 + \sqrt{-5})(7, 4 + \sqrt{-5})$。
:::
