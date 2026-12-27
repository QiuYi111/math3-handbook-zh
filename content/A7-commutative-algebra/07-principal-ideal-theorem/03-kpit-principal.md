---
title: 主理想定理
---

一个方程至多把维数降低 1。用素理想的语言来说，这就是**克鲁尔主理想定理**。

::: theorem thm:kpit-principal (克鲁尔主理想定理)
设$A$为诺特环，$x \in A$，$\mathfrak{p}$是包含$(x)$的极小素理想。则$\operatorname{ht}(\mathfrak{p}) \le 1$。
:::

::: lean thm:kpit-principal
:::

证明用到第 4 章的符号幂，以及第 3 章的阿廷局部环的长度。

::: proof
*归约到局部环。* 由@prop:lclz-noetherian知环$A_{\mathfrak{p}}$是诺特环，由@prop:lclz-local知它是局部环，极大理想为$\mathfrak{p} A_{\mathfrak{p}}$。由@thm:lclz-prime-correspondence知，它的素理想与$A$中包含于$\mathfrak{p}$的素理想一一对应。所以$\mathfrak{p} A_{\mathfrak{p}}$是包含$(x/1)$的极小素理想，再由@prop:lclz-height知它的高度与$\mathfrak{p}$相同。把$A$换成$A_{\mathfrak{p}}$后，可以设$A$是局部环，极大理想为$\mathfrak{m} = \mathfrak{p}$。

*证明思路。* 完成归约后，设$\mathfrak{q} \subsetneq \mathfrak{m}$为素理想。我们分四步证明$\operatorname{ht}(\mathfrak{q}) = 0$。（1）$A/(x)$的长度有限。（2）因此理想链$\mathfrak{q}^{(n)} + (x)$会稳定。（3）在$A$中使用中山引理，消去$x$：符号幂$\mathfrak{q}^{(n)}$本身也会稳定。（4）在$A_{\mathfrak{q}}$中使用中山引理，可知$\mathfrak{q}A_{\mathfrak{q}}$的某个幂等于$0$。于是对链$\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_r = \mathfrak{m}$有$r \le 1$，否则$\mathfrak{p}_{r - 1}$的高度至少为$1$。注意$x \notin \mathfrak{q}$，因为$\mathfrak{m}$是包含$(x)$的极小素理想。

*阿廷环。* $A$的每个素理想都包含在$\mathfrak{m}$中。所以包含$x$的素理想只有$\mathfrak{m}$，而$A/(x)$是维数为$0$的诺特环。由@thm:nart-akizuki知它是阿廷环；又因为它是局部环，由@prop:nart-local-length知它作为$A$-模的长度$\ell(A/(x))$有限。

*符号幂。* 设$\mathfrak{q}^{(n)}$是@def:pdec-symbolic-power的符号幂。它们递减，且由@prop:pdec-symbolic知每个都是$\mathfrak{q}$-准素理想。理想$J_n = \mathfrak{q}^{(n)} + (x)$也递减。每个$A/J_n$都是$A/(x)$的商，所以由@thm:flen-length-additive知长度$\ell(A/J_n)$递增，并以$\ell(A/(x))$为上界。因此当$n$充分大时，$\ell(J_n/J_{n + 1}) = 0$。取这样的$n$，便有$J_n = J_{n + 1}$。

设 $a \in \mathfrak{q}^{(n)}$。则 $a = b + cx$，其中 $b \in \mathfrak{q}^{(n + 1)}$ 且 $c \in A$。所以 $cx = a - b$ 在 $\mathfrak{q}^{(n)}$ 中。这个理想是 $\mathfrak{q}$-准素的，且 $x \notin \mathfrak{q}$，因此 $c \in \mathfrak{q}^{(n)}$。从而
$$ \mathfrak{q}^{(n)} = \mathfrak{q}^{(n + 1)} + x \mathfrak{q}^{(n)} . $$
有限生成模 $M = \mathfrak{q}^{(n)}/\mathfrak{q}^{(n + 1)}$ 满足 $M = xM \subseteq \mathfrak{m} M$。由中山引理（A6，@thm:jrad-nakayama），得 $M = 0$ 和 $\mathfrak{q}^{(n)} = \mathfrak{q}^{(n + 1)}$。

回到局部环。设 $\iota : A \to A_{\mathfrak{q}}$。则 $\mathfrak{q}^{(n)} = \iota^{-1}(\mathfrak{q}^n A_{\mathfrak{q}})$，且由 @lem:lclz-ideals 可知，理想 $\mathfrak{q}^n A_{\mathfrak{q}}$ 是 $\mathfrak{q}^{(n)}$ 的扩张。对 $n + 1$ 也成立。因此，结合 $\mathfrak{n} = \mathfrak{q} A_{\mathfrak{q}}$，
$$ \mathfrak{n}^n = \mathfrak{q}^{(n)} A_{\mathfrak{q}} = \mathfrak{q}^{(n + 1)} A_{\mathfrak{q}} = \mathfrak{n}^{n + 1} = \mathfrak{n} \cdot \mathfrak{n}^n . $$
对局部环 $A_{\mathfrak{q}}$ 应用中山引理，得 $\mathfrak{n}^n = 0$。幂零理想包含于每个素理想中，所以 $\mathfrak{n}$ 是 $A_{\mathfrak{q}}$ 的唯一素理想。因此 $\operatorname{ht}(\mathfrak{q}) = \dim A_{\mathfrak{q}} = 0$。
:::

::: example ex:kpit-symbolic-stop (一个例题的证明)
设 $A = k[u, v]_{(u, v)}/(u^2 v)$，其中用元素 $u + v$ 代替 $x$，素理想为 $\mathfrak{q} = (u)$。这里 $A/(u + v) \cong k[u]_{(u)}/(u^3)$ 的长度为 $3$，所以 $\mathfrak{m} = (u, v)$ 是 $(u + v)$ 上的极小素理想。在 $A_{\mathfrak{q}}$ 中，元素 $v$ 是单位，因此在其中 $u^2 = 0$。于是 $\mathfrak{q}^{(1)} = (u)$，而对 $n \ge 2$，理想 $\mathfrak{q}^{(n)}$ 是 $A \to A_{\mathfrak{q}}$ 的核，即为 $(u^2)$。理想 $\mathfrak{q}^{(n)} + (u + v)$ 在 $n = 1$ 时为 $(u, v)$，在 $n \ge 2$ 时为 $(u^2, u + v)$，其商模的长度为 $1, 2, 2, \dots$。最后一步给出 $(\mathfrak{q}A_{\mathfrak{q}})^2 = 0$，因此 $\operatorname{ht}(\mathfrak{q}) = 0$。

将 $k[u, v]_{(u, v)}$ 与元素 $v$ 和 $\mathfrak{q} = (u)$ 比较。在那里 $\mathfrak{q}^{(n)} + (v) = (u^n, v)$ 永远下落。由 $(v)$ 得到的商模有无限长度，因为 $\mathfrak{m}$ 不是 $(v)$ 上的极小素理想。
:::

在整环中可以达到这个上界。

::: proposition prop:kpit-principal-prime (主素理想的高度为 1)
设 $A$ 为诺特整环，$x \neq 0$ 为非单位。包含 $(x)$ 的每个极小素理想的高度为 $1$。特别地，$A$ 中的非零主素理想的高度为 $1$。
:::

::: lean prop:kpit-principal-prime
:::

证明见 @exr:kpit-principal-prime。对域上的非恒定多项式 $f$∈$A = k[x_1, \dots, x_n]$，$(f)$ 的极小素理想是理想 $(g)$，其中 $g$ 取遍 $f$ 的不可约因子。因此 @cor:nlst-polynomial-dimension 在那种情形已给出结论，且 $f$ 的零点集是若干超曲面的并（@fig:kpit-hypersurface）。该定理适用于没有唯一分解的环。

::: figure fig:kpit-hypersurface {fig=a7-kpit-hypersurface width=0.6}
$f = z(x^2 + y^2 - 1)$ 在 $\mathbb{R}^3$ 中的零点集。它有两个分支：平面 $z = 0$ 和柱面 $x^2 + y^2 = 1$，两者交于一个圆。两者都是曲面，且 $(f)$ 的极小素理想 $(z)$ 和 $(x^2 + y^2 - 1)$ 的高度为 $1$。
:::

::: example ex:kpit-quadric-cone (四元多项式环中的一个锥面)
设 $A = k[x, y, z, w]/(xw - yz)$，这是维数为 $3$ 的整环，因为 $xw - yz$ 不可约。$A$ 中包含 $x$ 的素理想来自 $k[x, y, z, w]$ 中包含 $(x, yz)$ 的素理想。因此 $(x)$ 在 $A$ 中的极小素理想是 $(x, y)$ 和 $(x, z)$，由 @prop:kpit-principal-prime 可知两者的高度都是 $1$。在 $k[x, y, z, w]$ 中它们的高度为 $2$。@sec:kpit-consequences 表明它们在 $A$ 中不是主理想。
:::

::: check chk:kpit-principal
1. 在 $\mathbb{Z}$ 中，求 $(12)$ 上的极小素理想及其高度。
2. 设 $A$ 为诺特环，$x \in A$ 为幂零元。$(x)$ 上的极小素理想有哪些？它们的高度是多少？
:::
