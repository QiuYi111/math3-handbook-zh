---
title: 茎与芽
---

本节对一个点附近的开集上的预层取滤过余极限。得到的结果叫“茎”，它只反映该点附近的情况，并且茎可以检测层的同构。

## 某点处的茎

设 $x$ 是 $X$ 中的一个点。包含 $x$ 的开集，以反向包含关系构成一个滤过范畴（@def:lim-filtered）。其中任意两个对象 $U$ 和 $V$ 都包含 $U \cap V$，且每对对象之间至多有一个态射。

::: definition def:shv-stalk (茎与芽)
设 $F$ 是定义在 $X$ 上的预层，且 $x \in X$。$F$ 在 $x$ 处的**茎**是包含 $x$ 的开集 $U$ 上的滤过余极限 $F_x = \operatorname{colim}_{U \ni x} F(U)$。截面 $s \in F(U)$ 在 $F_x$ 中的像称为 $s$ 在 $x$ 处的**芽** $[s]_x$。
:::

::: lean def:shv-stalk
:::

由 @prop:lim-filtered-set，茎是包含 $x$ 的开集上的截面全体，差别只在 $x$ 附近是否一致：
$$ [s]_x = [t]_x \iff s|_W = t|_W \text{ for some open set } W \text{ with } x \in W \subseteq U \cap V , \qquad s \in F(U), \ t \in F(V) . $$ {#eq:shv-germ}
$F_x$ 的每个元素都是芽，且当 $x \in W \subseteq U$ 时有 $[s|_W]_x = [s]_x$。态射 $\varphi \colon F \to G$ 给出映射 $\varphi_x \colon F_x \to G_x$，满足 $\varphi_x([s]_x) = [\varphi_U(s)]_x$，这由自然性保证良定义。所以 $x$ 处的茎是函子 $\mathsf{PSh}(X) \to \mathsf{Set}$。对阿贝尔群预层，茎是阿贝尔群，因为阿贝尔群的滤过余极限在底层集合上计算。

::: example ex:shv-stalks (三种茎)
1. *函数的芽。* 对 $\mathbb{R}$ 上的层 $C$，两个函数在 $0$ 处的芽相同，当且仅当它们在包含 $0$ 的某个开区间上相等。取值 $[f]_0 \mapsto f(0)$ 给出良定义的映射 $C_0 \to \mathbb{R}$。它是满射但不是单射，如 @fig:shv-stalk 所示。
2. *常值预层。* 对常值预层 $P_A$，每个包含 $x$ 的开集都非空，且它们之间的映射都是恒等映射。所以在任何空间上，对每个 $x$ 都有 $(P_A)_x = A$。
3. *有限空间。* 在有限空间中，开集 $U_x$ 包含在包含 $x$ 的每个开集中，所以它是索引范畴的终对象。有终对象的范畴上的余极限就是该对象处的值，所以 $F_x = F(U_x)$，且 $[s]_x = s|_{U_x}$。对张量积空间上的预层 $O$，其 $a$、$b$ 和 $c$ 处的茎分别有 $2$、$2$ 和 $5$ 个元素。
:::

::: figure fig:shv-stalk {fig=f6-shv-stalk width=0.95}
连续函数在 $0$ 处的芽。左图：函数 $|x|$ 和 $h(x) = \max(|x|, 2|x| - 1/2)$ 在开区间 $(-1/2, 1/2)$ 上相等，所以它们在 $0$ 处的芽相同，尽管在区间外不同。右图：函数 $|x|$ 和 $x^2$ 在 $0$ 处都取值 $0$，但 $|x| > x^2$ 对 $0 < |x| < 1$ 成立。所以它们在任何包含 $0$ 的开区间上都不相等，它们在 $0$ 处的芽也不同。
:::

在有限空间中，程序用函数 `Stalk` 和 `Germ` 按第三种情形计算茎和芽。

::: algorithm alg:shv-stalks (有限空间上的茎与芽)
1. 对于一点 $x$，设 $U_x$为包含 $x$的最小开集。
2. 返回茎 $F_x = F(U_x)$
3. 对截面 $s \in F(U)$，若 $x \in U$，返回芽 $[s]_x = s|_{U_x}$
:::

::: lean alg:shv-stalks
:::

## 截面由芽决定

在层中，一个截面由它的芽决定。在预层中，这不一定成立。

::: proposition prop:shv-germs-equal (芽决定截面)
设$F$是定义在$X$上的层，且对每个$x \in U$，有$s, t \in F(U)$与$[s]_x = [t]_x$。则$s = t$。
:::

::: proof
对于每一个$x \in U$，@eq:shv-germ给出一个开集$W_x$，满足$x \in W_x \subseteq U$和$s|_{W_x} = t|_{W_x}$。集合$W_x$覆盖$U$，因此局部性给出$s = t$。
:::

::: lean prop:shv-germs-equal
:::

对 @ex:shv-non-sheaves 中离散空间 $\{p, q\}$ 上的预层 $F$，若 $F(\{p, q\}) = \{0, 1\}$，其茎都是点。所以两个全局截面处处有相同的芽，却仍然不同。

::: theorem thm:shv-stalks-iso (茎检测同构)
设$\varphi \colon F \to G$是定义在$X$上的层态射。每个$\varphi_U$是单射当且仅当每个$\varphi_x$是单射。态射$\varphi$是同构当且仅当每个$\varphi_x$是双射。
:::

::: proof
令每个 $\varphi_U$ 是单射的。若 $\varphi_x([s]_x) = \varphi_x([t]_x)$，则在 $x$ 附近的开集 $W$ 上有 $\varphi_W(s|_W) = \varphi_W(t|_W)$，因此有 $s|_W = t|_W$ 和 $[s]_x = [t]_x$。反之，若每个 $\varphi_x$ 是单射的，且 $\varphi_U(s) = \varphi_U(t)$，则有 $\varphi_x([s]_x) = \varphi_x([t]_x)$，因此对每个 $x \in U$ 有 $[s]_x = [t]_x$，并由 @prop:shv-germs-equal 得到 $s = t$。

同构在茎上给出双射，因为茎是一个函子。反之，设每个$\varphi_x$都是双射。则每个$\varphi_U$都是单射，并且我们证明它也是满射。设$t \in G(U)$。对每个$x \in U$，存在一个在$x$附近定义的截面$s$，使得$[t]_x = \varphi_x([s]_x)$成立。由@eq:shv-germ可知，存在一个包含$x$和$s^x \in F(W_x)$的开集$W_x$，使得$\varphi_{W_x}(s^x) = t|_{W_x}$成立。在$W_x \cap W_y$上，$s^x$和$s^y$都映射到$t$的限制，因此在该区域由单射性可知二者相等。将$F$粘合得到$s \in F(U)$，且满足$s|_{W_x} = s^x$。然后$\varphi_U(s)$和$t$在每个$W_x$上一致，因此由$G$中的局部性可知二者相等。逆映射构成一个自然变换，由@thm:fnt-componentwise-iso得出。
:::

::: lean thm:shv-stalks-iso
:::

::: example ex:shv-stalks-iso (在茎上检验态射)
1. 可微函数到连续函数的包含映射$D \to C$在$\mathbb{R}$上诱导的茎映射是单射，且每个$D(U) \to C(U)$都是单射。但它在$0$处的茎上不是满射，因为$|x|$的芽不包含任何可微函数。
2. 在跨度空间上，取值为$\{0, 1\}$的常值预层$P$到@prop:shv-finite的层$Q$有映射，对每个$x$有$Q(U_x) = \{0, 1\}$。该映射在每个$U_x$上都是恒等映射，因此在茎上是双射。然而$P(\{a, b\})$有$2$个元素，$Q(\{a, b\})$有$4$个元素，所以该定理要求$P$必须是层。
3. 对于上面定义在$\{p, q\}$上的预层$F$，从$F$到“每个开集上恰有一个点的层”的态射在茎上是双射，但在全局截面上不是双射。
:::

层的态射在茎上满射，未必在截面上满射。@prop:shv-exponential给出了标准例子，即复函数的指数映射。

::: check chk:shv-stalks
1. 预层$B$（$\mathbb{R}$上的有界连续函数）在$0$处的茎，与$C$的茎相比如何？
2. 在谢尔宾斯基空间上，层 $F$ 在 $0$ 和 $1$ 处的茎分别是什么？
3. 函数$0$和$x \mapsto \max(0, x)$在$0$处有相同的芽吗？在$-1$处呢？
:::
