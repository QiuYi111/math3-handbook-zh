---
title: 紧致性
---

解方程时，我们常取一列近似解 $u_j$，在 $H^1(U)$ 中给出范数界，再取某个子列的弱极限 $u$。对于线性方程，这就够了。$u_j^3$ 或 $\lVert u_j \rVert_{L^2}$ 这样的项不能通过弱极限传递。为此，我们需要在某个 $L^q$ 的范数下收敛。如果 $q$ 不超过索博列夫指数，梯度有界就能给出这种收敛。

## 定理

线性映射若使每个有界序列的像都有收敛子列，就称为紧算子。若映射 $u \mapsto u$ 是紧算子，则称该嵌入是*紧的*。

::: theorem thm:esm-rellich-kondrachov (Rellich-Kondrachov 定理)
设$U \subset \mathbb{R}^n$为 Lipschitz 域，且$1 \le p < \infty$。由**Rellich-Kondrachov 定理**，以下嵌入是紧的：

1. 若$p < n$，则对$1 \le q < p^*$有$W^{1,p}(U) \to L^q(U)$；
2. 若$p = n$，则对$1 \le q < \infty$有$W^{1,p}(U) \to L^q(U)$；
3. 若$p > n$，则$W^{1,p}(U) \to C(\bar U)$，并赋予最大范数。

对每个有界开集$U$，$W_0^{1,p}(U)$也有同样的结论。特别地，$W^{1,p}(U) \to L^p(U)$对所有$p$都是紧的。
:::

::: proof
设对所有$j$都有$\lVert u_j \rVert_{W^{1,p}(U)} \le M$。思路如下：梯度有界，故平移后在$L^1$中很接近；由 Kolmogorov-Riesz 定理可得到在$L^1$中收敛的子列。更高阶的$L^b$有界，可将此提升到$L^q$。

*延拓。* 设$v_j = E u_j$，其中算子来自@thm:esb-extension。对$W_0^{1,p}(U)$，设$v_j$是$u_j$经$0$延拓得到的。这些$v_j$在$W^{1,p}(\mathbb{R}^n)$中有界，且它们都在球$B_R$外为$0$。在$B_R$上应用 Hölder 不等式，可得它们在$W^{1,1}(\mathbb{R}^n)$中有界。

*平移。* 对检验函数$v$和$h \in \mathbb{R}^n$，有$v(x + h) - v(x) = \int_0^1 h \cdot \nabla v(x + th) \, dt$。我们在$x$上积分，并利用 Tonelli 定理：
$$ \int_{\mathbb{R}^n} |v(x + h) - v(x)| \, dx \le |h| \, \lVert \nabla v \rVert_{L^1(\mathbb{R}^n)} . $$ {#eq:esm-translates}
由密度可知，这对所有$v \in W^{1,1}(\mathbb{R}^n)$成立。因此，$\lVert v_j(\cdot + h) - v_j \rVert_{L^1} \le C |h|$在某个$C$下对所有$j$成立。

*在$L^1$中收敛。* 集合$\{v_j\}$在$L^1(\mathbb{R}^n)$中有界，其平移一致接近，且在$B_R$外的尾部为$0$。由@thm:lsp-kolmogorov-riesz，子列（仍记为$v_j$）在$L^1(\mathbb{R}^n)$中收敛。

*当$p \le n$时，在$L^q$中收敛。* 设$q > 1$如第 1 部分或第 2 部分所示。当$p < n$时取$b = p^*$，当$p = n$时取任意有限的$b > q$。由@thm:esm-embedding，这些$u_j$也在$L^b(U)$中有界，对$W_0^{1,p}(U)$亦然。再取$a = 1$，由@eq:esm-between可得
$$ \lVert u_j - u_k \rVert_{L^q(U)} \le \lVert u_j - u_k \rVert_{L^1(U)}^\theta \, \lVert u_j - u_k \rVert_{L^b(U)}^{1-\theta} \le (C M)^{1-\theta} \, \lVert u_j - u_k \rVert_{L^1(U)}^\theta $$
其中$\theta > 0$。所以$(u_j)$是$L^q(U)$中的柯西序列。

*当$p > n$时收敛。* 由@thm:esm-embedding，这些$u_j$在$C^{0,\gamma}(\bar U)$中有界。故它们在紧集$\bar U$上有界且等度连续，由@thm:asc-arzela-ascoli可得一致收敛的子列。该子列在$L^p(U)$中也收敛。
:::

我们最常用的是下面这种形式。设$1 < p < \infty$，且$(u_j)$在$W^{1,p}(U)$中有界，其中$U$为 Lipschitz 域。则存在子列和$u \in W^{1,p}(U)$，使得
$$ u_j \to u \ \text{ in } L^p(U) , \qquad \nabla u_j \rightharpoonup \nabla u \ \text{ weakly in } L^p(U) . $$ {#eq:esm-weak-strong}
由@thm:wtop-reflexive-ball，弱极限存在；紧算子把弱极限映为极限（@prop:fred-weak-to-norm）。这些函数按范数收敛，但它们的梯度一般不收敛。

## 失去紧致性的三种方式

每个假设都排除了一种逃逸方式。@fig:esm-concentration展示了第一种，也是最重要的一种。

::: example ex:esm-lost (集中、平移、振荡)
1. *在$q = p^*$处集中。* 设$\varphi \ne 0$是$B_1 \subset \mathbb{R}^3$上的检验函数，且$u_k(x) = k^{1/2} \varphi(kx)$。由@eq:esm-scaling，
$$ \lVert \nabla u_k \rVert_{L^2} = \lVert \nabla \varphi \rVert_{L^2} , \qquad \lVert u_k \rVert_{L^6} = \lVert \varphi \rVert_{L^6} , \qquad \lVert u_k \rVert_{L^2} = k^{-1} \lVert \varphi \rVert_{L^2} . $$ {#eq:esm-bubbles}
该序列在$H_0^1(B_1)$中有界，并在$L^2$中趋于$0$。因此，任一子列在$H_0^1(B_1)$或$L^6(B_1)$中的弱极限都是$0$，整个序列弱收敛到$0$。但$L^6$中的范数不变。所以没有子列在$L^6(B_1)$中收敛。
2. *平移到无穷远。* 设$\varphi \ne 0$是$\mathbb{R}^n$上的检验函数，且$u_k(x) = \varphi(x - k e_1)$。所有范数都不变。当$|j - k|$很大时，支撑集互不相交，且$\lVert u_j - u_k \rVert_{L^q}^q = 2 \lVert \varphi \rVert_{L^q}^q$。因此，对任何$q$，$W^{1,p}(\mathbb{R}^n)$的嵌入都不紧。
3. *振荡。* 在$U = (0, 1)$上令$u_k(x) = \sin k \pi x$。则$\lVert u_k \rVert_{L^2}^2 = \frac12$，且对$j \ne k$有$\lVert u_j - u_k \rVert_{L^2}^2 = 1$。没有子列在$L^2$中收敛。梯度无界：$\lVert u_k' \rVert_{L^2} = \frac{k \pi}{\sqrt 2}$。
:::

::: figure fig:esm-concentration {fig=n11-esm-concentration width=0.95}
函数$u_k(x) = k^{1/2} \varphi(kx)$在$\mathbb{R}^3$中，其中$\varphi(x) = (1 - |x|^2)_+^2$，$k = 1, 2, 4$。(a) 曲线作为$r = |x|$的函数。(b) 积分$u_k^6$的密度$4 \pi r^2 u_k^6$。每条曲线下的面积相同，且曲线向$r = 0$移动。(c) 密度$4 \pi r^2 u_k^2$。其面积是$k = 1$的面积的$k^{-2}$倍。
:::

函数$u_k$称为*气泡*。取极限时，$u_k^6$的积分集中在点$0$，弱极限看不到它。第 8 章会再讨论它们，因为方程$-\Delta u = u^5$有同样的问题。

## 中间的导数

作为第一个应用，我们用二阶导数和函数本身来估计梯度。第一项的系数可以任意小。

::: lemma lem:esm-interpolation (插值)
设$U$为 Lipschitz 域，且$1 \le p < \infty$。对每个$\varepsilon > 0$，存在常数$C_\varepsilon$，它只依赖于$\varepsilon$、$p$和$U$，使得
$$ \lVert \nabla u \rVert_{L^p(U)} \le \varepsilon \lVert D^2 u \rVert_{L^p(U)} + C_\varepsilon \lVert u \rVert_{L^p(U)} \qquad\text{for all } u \in W^{2,p}(U) . $$ {#eq:esm-interpolation}
:::

::: proof
假设对某个$\varepsilon$不成立。那么对每个$j$，存在一个$u_j$，使得$\lVert \nabla u_j \rVert_{L^p} = 1$且
$$ 1 > \varepsilon \lVert D^2 u_j \rVert_{L^p} + j \lVert u_j \rVert_{L^p} . $$
所以$u_j \to 0$在$L^p(U)$中，且每个$\partial_i u_j$在$W^{1,p}(U)$中有界。由@thm:esm-rellich-kondrachov可知，可提取一个子列，使得$\partial_i u_j \to g_i$在$L^p(U)$中对所有$i$成立。对一个测试函数$\varphi$，有$\int_U g_i \varphi \, dx = \lim_j \int_U \partial_i u_j \, \varphi \, dx = - \lim_j \int_U u_j \, \partial_i \varphi \, dx = 0$。因此$g = 0$。这与$\lVert g \rVert_{L^p} = \lim_j \lVert \nabla u_j \rVert_{L^p} = 1$矛盾。
:::

证明很简短，但并未给出$C_\varepsilon$的值。这是紧致性证明的典型特征，下一节也有同样的特点。

::: check chk:esm-compactness
对 Lipschitz 域$U \subset \mathbb{R}^2$，嵌入$H^1(U) \to L^6(U)$是紧的吗？对$U \subset \mathbb{R}^3$呢？
:::
