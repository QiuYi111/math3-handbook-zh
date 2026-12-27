---
title: 复合域
---

设$K$和$L$是位于$\mathbb{C}$中的数域，且我们已知它们的整数。本节在两个判别式互素的情况下，求出复合域$KL$的整数。

## 定理

如果$x_1, \dots, x_k$和$w_1, \dots, w_l$是$K$和$L$的整数基，则乘积$x_iw_j$在$\mathbb{Q}$上张成$KL$。它们恰好构成基当且仅当$[KL : \mathbb{Q}] = kl$。这些乘积是整数，但不一定张成整个$\mathcal{O}_{KL}$。

::: theorem thm:nrmd-composite (复合域的整数) {lean="none: this library has the discriminant formula only up to sign, and not the integral basis of products"}
设$K$和$L$是次数分别为$k$和$l$的数域，且$[KL : \mathbb{Q}] = kl$和$\gcd(d_K, d_L) = 1$成立。设$x_1, \dots, x_k$是$K$的整数基，$w_1, \dots, w_l$是$L$的整数基。则这$kl$个乘积$x_iw_j$构成$KL$的整数基，且
$$ d_{KL} = d_K^{\,l}\, d_L^{\,k} . $$ {#eq:nrmd-composite}
:::

::: proof
设 $z \in \mathcal{O}_{KL}$。这些乘积是 $KL$ 关于 $\mathbb{Q}$ 的一组基，所以
$$ z = \sum_{i,j} \frac{c_{ij}}{r}\, x_iw_j $$
其中$c_{ij}$是整数，$r \ge 1$。我们可以假设$r$以及所有$c_{ij}$没有大于$1$的公因数。我们必须证明$r = 1$；为此，我们证明$r$整除$d_K$和$d_L$。

*嵌入。*$KL$到$\mathbb{C}$的嵌入由它在$K$和$L$上的限制决定。$KL$有$kl$个嵌入；$K$的嵌入与$L$的嵌入共有$kl$对（@prop:nfld-embeddings）。因此，每一对都恰好来自$KL$的一个嵌入。特别地，设$\sigma_1, \dots, \sigma_k$为$K$的嵌入，设$\tau_h$为$KL$的嵌入，它在$K$上等于$\sigma_h$，并固定$L$的每个元素。

*线性方程组。*令$y_i = \sum_j \frac{c_{ij}}{r}w_j \in L$，则$z = \sum_i y_ix_i$。我们应用$\tau_1, \dots, \tau_k$，得到$k$个方程
$$ \tau_h(z) = \sum_{i=1}^{k} \tau_h(x_i)\, y_i , \qquad h = 1, \dots, k . $$
设 $D = \det(\tau_h(x_i)) = \det(\sigma_h(x_i))$。由 @prop:nrmd-square得 $D^2 = \operatorname{disc}(x_1, \dots, x_k) = d_K \ne 0$。由克莱姆法则 $D y_i = D_i$，其中 $D_i$是将矩阵中第 $i$列的元素替换为 $\tau_h(z)$后所得矩阵的行列式。所有元素 $\tau_h(x_i)$和 $\tau_h(z)$均为代数整数，因此 $D$和 $D_i$也是代数整数。故
$$ d_K\, y_i = D^2y_i = D\,D_i $$
它【应该是指 D y_i】是一个代数整数，且它在$L$中。所以$d_Ky_i = \sum_j \frac{d_Kc_{ij}}{r}w_j$在$\mathcal{O}_L$中。由于$w_1, \dots, w_l$是整数基，所有数$d_Kc_{ij}/r$都是整数。

*证毕。*所以对所有的$i$和$j$，$r$整除$d_Kc_{ij}$，且$r$也整除$d_Kr$。$r$和所有$c_{ij}$的公因数是$1$，所以$r$整除$d_K$。将$K$和$L$互换后，假设条件不变，所以$r$也整除$d_L$。因此$r = 1$，这些乘积构成整数基。

*判别式。*设$\rho_1, \dots, \rho_l$为$L$的嵌入。对$x, x' \in K$和$w, w' \in L$，对所有数对求和得到
$$ \operatorname{Tr}_{KL/\mathbb{Q}}(xw \cdot x'w') = \sum_{h,g} \sigma_h(xx')\,\rho_g(ww') = \operatorname{Tr}_{K/\mathbb{Q}}(xx')\operatorname{Tr}_{L/\mathbb{Q}}(ww') . $$
所以这些乘积的迹矩阵是两个迹矩阵$A$和$B$的克罗内克积$A \otimes B$，大小分别为$k$和$l$。我们有$A \otimes B = (A \otimes I_l)(I_k \otimes B)$。第二个因子是分块对角矩阵，有$k$个块$B$。经过同样的行列重排后，第一个也是分块对角矩阵，有$l$个块$A$。所以行列式是$\det(A)^l\det(B)^k = d_K^{\,l}d_L^{\,k}$。这就是@eq:nrmd-composite。
:::

证明的最后部分没有使用$\gcd(d_K, d_L) = 1$。所以当$[KL : \mathbb{Q}] = kl$成立时，这些乘积的判别式总是$d_K^{\,l}d_L^{\,k}$，而$d_{KL}$是它除以一个平方数得到的商。中间部分还给出了更多结论：数$r$总是整除$\gcd(d_K, d_L)$。

::: example ex:nrmd-i-sqrt5 (i 的域与 5 的平方根)
设$K = \mathbb{Q}(i)$和$L = \mathbb{Q}(\sqrt5)$，且$d_K = -4$和$d_L = 5$。$KL$的次数是$4$，因为$i$不在实数域$L$中。所以$1, i, \omega, i\omega$与$\omega = \frac{1 + \sqrt5}{2}$是$\mathbb{Q}(i, \sqrt5)$的整数基，且
$$ d_{KL} = (-4)^2 \cdot 5^2 = 400 . $$
该域还有第三个二次子域$\mathbb{Q}(\sqrt{-5})$，其判别式为$-20$。三个二次判别式的乘积又是$(-4) \cdot 5 \cdot (-20) = 400$。示意图见@fig:nrmd-composite。
:::

::: figure fig:nrmd-composite {fig=t2-nrmd-composite width=0.62}
域$\mathbb{Q}(i, \sqrt5)$，它的三个二次子域及其判别式。判别式$-4$和$5$互素，定理用的是这两个判别式。
:::

## 当判别式有公因数时

**双二次域**是次数为$4$的数域$\mathbb{Q}(\sqrt d, \sqrt e)$，其中$d, e \in \mathbb{Z}$。它恰有三个二次子域：$\mathbb{Q}(\sqrt d)$、$\mathbb{Q}(\sqrt e)$和$\mathbb{Q}(\sqrt{de})$。证明同A5中关于$\mathbb{Q}(\sqrt2, \sqrt3)$的证明，即@prop:ftgt-v4。

::: example ex:nrmd-sqrt2-sqrt3 (2 和 3 的平方根构成的域)
设$M = \mathbb{Q}(\sqrt2, \sqrt3)$。$\mathbb{Q}(\sqrt2)$和$\mathbb{Q}(\sqrt3)$的判别式分别为$8$和$12$，其公因数为$4$。该定理不适用，乘积$1, \sqrt2, \sqrt3, \sqrt6$不是整数基。数
$$ \beta = \frac{\sqrt2 + \sqrt6}{2} , \qquad \beta^2 = \frac{8 + 4\sqrt3}{4} = 2 + \sqrt3 , $$
它是$(x^2 - 2)^2 - 3 = x^4 - 4x^2 + 1$的根，因此是代数整数。这些乘积的判别式是$8^2 \cdot 12^2 = 9216$。用$\beta$代替$\sqrt6$后，它变为$9216/4 = 2304$。@exr:nrmd-biquadratic表明$1, \sqrt2, \sqrt3, \beta$是整数基，所以$d_M = 2304$。

第三个子域是$\mathbb{Q}(\sqrt6)$，其判别式为$24$，且$8 \cdot 12 \cdot 24 = 2304$。所以这里$d_M$同样是三个二次判别式的乘积。
:::

::: pitfall pit:nrmd-linearly-disjoint (必须检查次数)
条件$[KL : \mathbb{Q}] = kl$是假设的一部分。当$K = L = \mathbb{Q}(\sqrt5)$时，$1$与$\omega$的四个乘积线性相关，也就没有判别式。当域$K$、$L$中的一个是$\mathbb{Q}$的伽罗瓦扩张时，该条件等价于$K \cap L = \mathbb{Q}$（A5，@prop:ftgt-compositum）。
:::

对塔$F \subseteq K$，有一个更一般的公式，其中$d_K$能被$d_F^{[K : F]}$整除。它需要用到理想范数，第四章证明了它。在例子中可以看出：$400 = (-4)^2 \cdot 25$、$400 = 5^2 \cdot 16$和$400 = (-20)^2 \cdot 1$。

::: check chk:nrmd-composite
1. 求$\mathbb{Q}(\sqrt5, \sqrt{13})$的整数基及其判别式。
2. 求$\mathbb{Q}(\sqrt[3]{2}, \sqrt5)$的判别式。
3. 为何该定理未能由$\mathbb{Q}(i)$和$\mathbb{Q}(\sqrt3)$得出$\mathbb{Q}(i, \sqrt3)$中的整数？它涉及哪两个子域？
:::
