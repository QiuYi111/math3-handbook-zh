---
title: 再谈准素理想
---

我们回顾本书中 A4、@sec:noeth-primary的定义。设$A$为一个环。理想$\mathfrak{q} \neq A$是初级的，如果$ab \in \mathfrak{q}$且$a \notin \mathfrak{q}$能推出$b^n \in \mathfrak{q}$对某个$n \ge 1$成立（A4，@def:noeth-primary）。换句话说，$A/\mathfrak{q}$中的每个零因子都是幂零的。它的根$\mathfrak{p} = \operatorname{rad}(\mathfrak{q})$是素理想，并且是包含$\mathfrak{q}$的最小素理想（A4，@prop:noeth-primary-radical）。我们称$\mathfrak{q}$是$\mathfrak{p}$-初级的。A4 用$\sqrt{I}$表示根，而我们沿用$\operatorname{rad}(I)$的写法，如@def:prsp-radical所示。

## 两种工具

关于初级理想有两个事实会反复用到。第一个用到了「理想商」这个概念，
$$ (I : x) = \{ a \in A : ax \in I \} $$ {#eq:pdec-colon}
即理想$I$对元素$x$的理想商。它是一个包含$I$的理想，并且$(I : x) = A$当且仅当$x \in I$。在$A/I$中，它就是$x$所在类的零化子，再拉回到$A$。

::: lemma lem:pdec-colon-primary (初级理想的商环)
设$\mathfrak{q}$是$\mathfrak{p}$-初级的，且$x \in A$。

1. 如果 $x \in \mathfrak{q}$，那么 $(\mathfrak{q} : x) = A$。
2. 如果$x \notin \mathfrak{q}$，那么$(\mathfrak{q} : x)$是$\mathfrak{p}$-初级的。
3. 如果 $x \notin \mathfrak{p}$，那么 $(\mathfrak{q} : x) = \mathfrak{q}$。
:::

::: proof
第一部分由定义成立。对于第二部分，设$x \notin \mathfrak{q}$。如果$a \in (\mathfrak{q} : x)$，那么$ax \in \mathfrak{q}$且$x \notin \mathfrak{q}$，所以$a^n \in \mathfrak{q}$对某个$n$成立，从而$a \in \mathfrak{p}$。所以$\mathfrak{q} \subseteq (\mathfrak{q} : x) \subseteq \mathfrak{p}$，取根就得到$\operatorname{rad}(\mathfrak{q} : x) = \mathfrak{p}$。现在设$ab \in (\mathfrak{q} : x)$且$b \notin \mathfrak{p}$。那么$(ax) b \in \mathfrak{q}$，而$b$的任何次幂都不在$\mathfrak{q}$中。所以$ax \in \mathfrak{q}$且$a \in (\mathfrak{q} : x)$。这说明$(\mathfrak{q} : x)$是初级的。对于第三部分，设$ax \in \mathfrak{q}$。$x$的任何次幂都不在$\mathfrak{q}$中，所以$a \in \mathfrak{q}$。
:::

::: lean lem:pdec-colon-primary
:::

::: lemma lem:pdec-intersection (具有同一根的初级理想)
若$\mathfrak{q}_1, \dots, \mathfrak{q}_r$都是$\mathfrak{p}$-准素的，则$\mathfrak{q} = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$也是。
:::

::: proof
有限交集的根是各根的交集，所以 $\operatorname{rad}(\mathfrak{q}) = \mathfrak{p}$。设 $ab \in \mathfrak{q}$ 且 $a \notin \mathfrak{q}$。则 $a \notin \mathfrak{q}_j$ 对某个 $j$ 成立，故 $b^n \in \mathfrak{q}_j$ 对某个 $n$ 成立，且 $b \in \mathfrak{p} = \operatorname{rad}(\mathfrak{q})$。
:::

::: lean lem:pdec-intersection
:::

这里根很重要。$k[x, y]$中的理想$(x)$和$(y)$都是素理想，但$(x) \cap (y) = (xy)$不是初级的。

## 极大的根

第三章指出，理想$(x^2, xy, y^3)$夹在$(x, y)^3$和$(x, y)$之间（@ex:nart-staircase）。这样的理想总是初级的。

::: proposition prop:pdec-maximal-radical (根的极大性给出初级理想)
设$\mathfrak{q}$是$A$的理想，且它的根$\mathfrak{m}$是极大理想。那么$\mathfrak{q}$是$\mathfrak{m}$-初级的。特别地，极大理想$\mathfrak{m}^n$的任何次幂都是$\mathfrak{m}$-初级的。
:::

::: proof
$A/\mathfrak{q}$的素元与$A$的包含$\mathfrak{q}$的素元相匹配。这些素元都包含$\operatorname{rad}(\mathfrak{q}) = \mathfrak{m}$，因此等于$\mathfrak{m}$。故$A/\mathfrak{q}$恰好有一个素元$\mathfrak{m}/\mathfrak{q}$，由@cor:prsp-radical-primes知其nilradical即为此素元。位于$\mathfrak{m}/\mathfrak{q}$外的元素不在任何极大理想中，因此是单位。零因子不是单位，故位于$\mathfrak{m}/\mathfrak{q}$且是幂零元。也满足$\mathfrak{q} \neq A$，因为$\operatorname{rad}(\mathfrak{q}) \neq A$。对于最后的结论，$\operatorname{rad}(\mathfrak{m}^n) = \mathfrak{m}$，因为一个素理想包含$\mathfrak{m}^n$当且仅当它包含$\mathfrak{m}$。
:::

::: lean prop:pdec-maximal-radical
:::

@exr:pdec-maximal-radical要求补充细节。因此，$(x^2, xy, y^3)$、$(x^2, y)$和$(x, y)^n$都是$(x, y)$-初级的，而对素理想$p$，$(p^n, x)$在$\mathbb{Z}[x]$中是$(p, x)$-初级的。

根必须是极大理想，仅仅素还不够。在$k[x, y]$中，理想$(x^2, xy)$的根是素理想$(x)$，但它不是初级的：$x \cdot y \in (x^2, xy)$，而$x \notin (x^2, xy)$，且$y$的任何次幂都不在$(x)$中。

## 素理想的幂

A4、@pit:noeth-prime-power找到了一个平方后不是初级的素理想。下面是完整的情形，在锥面$xy = z^2$上（@fig:pdec-cone）。

::: proposition prop:pdec-power-not-primary (平方后不是初级的例子)
设 $A = k[x, y, z]/(xy - z^2)$，并用 $x, y, z$表示变量的类。设 $\mathfrak{p} = (x, z)$ 和 $\mathfrak{m} = (x, y, z)$。

1. 理想$\mathfrak{p}$是素的理想，且$\mathfrak{m}$是极大的理想。
2. 理想$\mathfrak{p}^2$不是初级的。
3. $\mathfrak{p}^2 = (x) \cap \mathfrak{m}^2$，其中$(x)$是$\mathfrak{p}$-初级的，$\mathfrak{m}^2$是$\mathfrak{m}$-初级的。
:::

::: proof
关系$xy - z^2$是次数为$2$的齐次关系，因此$A$是分次环，$x, y, z$是它在第$1$次部分的一组基。第一部分成立，因为$A/\mathfrak{p} \cong k[y]$且$A/\mathfrak{m} \cong k$。对于第二部分，$xy = z^2 \in \mathfrak{p}^2$。但$x \notin \mathfrak{p}^2$，因为$\mathfrak{p}^2$中每个元素的每一项次数都至少为$2$，且$y$的任何次幂都不在$\operatorname{rad}(\mathfrak{p}^2) = \mathfrak{p}$中。

对于第三部分，$\mathfrak{p}^2 = (x^2, xz, z^2) = (x^2, xz, xy) = x \mathfrak{m}$，因为$z^2 = xy$。商环$A/(x) \cong k[y, z]/(z^2)$的幂零根是$(z)$。不在$(z)$中的元素形如$f + zg$，其中$f, g \in k[y]$且$f \neq 0$。如果$(f + zg)(u + zv) = 0$且$u, v \in k[y]$，那么$fu = 0$且$fv + gu = 0$，所以$u = v = 0$。因此每个零因子都在$(z)$中，且$(x)$是初级的，其根为$(x, z) = \mathfrak{p}$。由@prop:pdec-maximal-radical，理想$\mathfrak{m}^2$是$\mathfrak{m}$-初级的。现在$x \mathfrak{m}$同时属于两者。反过来，设$xg \in \mathfrak{m}^2$，并写成$g = c + h$，其中$c \in k$且$h \in \mathfrak{m}$。那么$xh \in \mathfrak{m}^2$，所以$cx \in \mathfrak{m}^2$，由分次性得$c = 0$。所以$xg = xh \in x \mathfrak{m}$。
:::

::: lean prop:pdec-power-not-primary
:::

@exr:pdec-power-not-primary补充了其中的步骤。与@sec:pdec-opening中一样，$\mathfrak{p}$是一条直线，这里是锥面上的直线$x = z = 0$，而$\mathfrak{p}^2$是加粗的直线，其顶点处有一个嵌入点。

::: figure fig:pdec-cone {fig=a7-pdec-cone width=0.6}
实锥$xy = z^2$以及它上面的直线$x = z = 0$，即$\mathfrak{p} = (x, z)$的零点集。平方$\mathfrak{p}^2$是加粗的直线，顶点处有一个嵌入点，锥面在该点是奇异的。
:::

## 符号幂

上面$\mathfrak{p}^2$中好的部分是$(x)$。它有专门的名称。

::: definition def:pdec-symbolic-power (符号幂)
设$\mathfrak{p}$是$A$中的$n \ge 1$。$\mathfrak{p}$的$n$次**符号幂**为
$$ \mathfrak{p}^{(n)} = \{ a \in A : sa \in \mathfrak{p}^n \text{ for some } s \notin \mathfrak{p} \} . $$
:::

::: lean def:pdec-symbolic-power
:::

设$\iota : A \to A_{\mathfrak{p}}$是映射到局部环的映射。则$\mathfrak{p}^{(n)} = \iota^{-1}(\mathfrak{p}^n A_{\mathfrak{p}})$。确实，若$sa \in \mathfrak{p}^n$，则$a/1 = sa/s$属于$\mathfrak{p}^n A_{\mathfrak{p}}$。若$a/1 = b/s$且$b \in \mathfrak{p}^n$，则$tsa = tb \in \mathfrak{p}^n$对某个$t \notin \mathfrak{p}$成立。因此$\mathfrak{p}^{(n)}$包含$\mathfrak{p}^n$，且它属于$\mathfrak{p}$。

::: proposition prop:pdec-symbolic (符号幂是初级理想)
理想$\mathfrak{p}^{(n)}$是$\mathfrak{p}$-初级的，并且是包含$\mathfrak{p}^n$的最小$\mathfrak{p}$-初级理想。因此，$\mathfrak{p}^{(n)} = \mathfrak{p}^n$当且仅当$\mathfrak{p}^n$是初级的。
:::

::: proof
由@prop:lclz-operations的第4部分，$\mathfrak{p}^n A_{\mathfrak{p}}$的根是$\mathfrak{p} A_{\mathfrak{p}}$，即@prop:lclz-local中的极大理想。所以由@prop:pdec-maximal-radical，$\mathfrak{p}^n A_{\mathfrak{p}}$是初级的。初级理想在环同态下的收缩仍是初级的，其根为收缩后的根。事实上，若$\varphi : A \to B$且$\mathfrak{Q}$是$B$中的初级理想，则环$A/\varphi^{-1}(\mathfrak{Q})$是$B/\mathfrak{Q}$的非零子环，所以它的零因子都是幂零的。并且$a^n \in \varphi^{-1}(\mathfrak{Q})$当且仅当$\varphi(a)^n \in \mathfrak{Q}$。由@thm:lclz-prime-correspondence，$\mathfrak{p} A_{\mathfrak{p}}$的收缩是$\mathfrak{p}$，所以$\mathfrak{p}^{(n)}$是$\mathfrak{p}$-初级的。设$\mathfrak{q} \supseteq \mathfrak{p}^n$是$\mathfrak{p}$-初级的，且$a \in \mathfrak{p}^{(n)}$。那么$sa \in \mathfrak{q}$对某个$s \notin \mathfrak{p}$成立。$s$的任何次幂都不在$\mathfrak{q}$中，所以$a \in \mathfrak{q}$。
:::

::: lean prop:pdec-symbolic
:::

在锥面上，$y \notin \mathfrak{p}$且$yx = z^2 \in \mathfrak{p}^2$，所以$x \in \mathfrak{p}^{(2)}$。由于$(x)$是$\mathfrak{p}$-初级的且包含$\mathfrak{p}^2$，该命题给出$\mathfrak{p}^{(2)} \subseteq (x)$。所以$\mathfrak{p}^{(2)} = (x)$，它严格包含$\mathfrak{p}^2$（@exr:pdec-symbolic-square）。在$k$上的多项式环中，由变量生成的素理想的幂都是初级的，所以它们的符号幂就是普通的幂（@exr:pdec-variables）。

::: check chk:pdec-primary
1. $(x^3, y^2)$在$k[x, y]$中是初级的吗？它的根是什么？
2. 在$k[x, y]$中找出$((x^2, y) : x)$和$((x^2, y) : y + 1)$。
3. $(4, 2x)$在$\mathbb{Z}[x]$中是初级的吗？
:::
