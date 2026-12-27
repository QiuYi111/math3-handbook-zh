---
title: 闭范畴
---

在$\mathsf{Set}$中，映射$X \times A \to B$与映射$X \to B^A$相同（@prop:adj-exponential）。本节要在单子范畴中寻求同样的性质：函子$- \otimes A$必须有右伴随。

## 内部 hom

::: definition def:mcc-closed (闭单子范畴)
单子范畴$\mathcal{C}$是**闭单子范畴**，当对每个对象$A$，函子$- \otimes A \colon \mathcal{C} \to \mathcal{C}$都有右伴随$[A, -]$。因此存在双射
$$ \mathcal{C}(X \otimes A, Y) \cong \mathcal{C}(X, [A, Y]) , $$ {#eq:mcc-closed}
关于$X$和$Y$自然。对象$[A, Y]$是$A$和$Y$的**内部 hom**。伴随的余单位是求值映射$\operatorname{ev} \colon [A, Y] \otimes A \to Y$。
:::

::: lean def:mcc-closed
:::

由@thm:adj-unique可知，右伴随在同构意义下唯一，因此“是闭的”是单子范畴的一个性质。对于态射$u \colon A' \to A$，$\operatorname{ev} \circ (1_{[A, Y]} \otimes u) \colon [A, Y] \otimes A' \to Y$的转置是态射$[A, Y] \to [A', Y]$。因此内部 hom 是函子$\mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathcal{C}$，就像 hom 函子一样。Mathlib 要求的是$A \otimes -$的右伴随。在对称单子范畴中，编织同构可以把一种形式变成另一种形式。

::: theorem thm:mcc-vect-closed (向量空间范畴是闭的)
设$K$为一个域。单子范畴$(\mathsf{Vect}_K, \otimes, K)$是闭的，其内部 hom 为$[V, W] = \operatorname{Hom}(V, W)$，即线性映射的空间，求值为$\operatorname{ev}(f \otimes v) = f(v)$。
:::

::: proof
由张量积的泛性质（@thm:tp-universal），线性映射$U \otimes V \to W$与双线性映射$\beta \colon U \times V \to W$一一对应，由$h \mapsto (u, v) \mapsto h(u \otimes v)$给出。映射$\beta$是双线性的，当且仅当每个$\beta(u, -)$是线性的，且$u \mapsto \beta(u, -)$是线性映射$U \to \operatorname{Hom}(V, W)$。复合所得的双射是
$$ \varphi(h)(u)(v) = h(u \otimes v) . $$
对于线性映射$a \colon U' \to U$和$k \colon W \to W'$，$\varphi(k \circ h \circ (a \otimes 1_V))(u')(v)$和$(k \circ \varphi(h)(a(u')))(v)$都等于$k(h(a(u') \otimes v))$。这就是@eq:adj-natural，所以$\varphi$是一个伴随。它的余单位是$\varphi^{-1}(1_{\operatorname{Hom}(V, W)})$，即映射$f \otimes v \mapsto f(v)$。
:::

::: lean thm:mcc-vect-closed
:::

同样的证明也适用于取$\operatorname{Hom}(A, B)$的阿贝尔群和交换环上的模。@fig:mcc-evaluation展示了$\mathbb{Q}^2$的求值映射，以矩阵形式表示。

::: figure fig:mcc-evaluation {fig=f6-mcc-evaluation width=0.95}
（a）$\mathsf{Set}$中指数对象的求值态射，随机单元在$\mathsf{Vect}_{\mathbb{Q}}$中的求值态射。$\operatorname{ev} \colon Z^Y \times Y \to Z$是$Y = \{0, 1\}$和$Z = \{0, 1\}$的求值映射。一行是映射$g \colon Y \to Z$，写作有序对$(g(0), g(1))$，第$y$列的元素是$\operatorname{ev}(g, y) = g(y)$。（b）线性映射$\operatorname{ev} \colon \operatorname{Hom}(\mathbb{Q}^2, \mathbb{Q}^2) \otimes \mathbb{Q}^2 \to \mathbb{Q}^2$表示为一个$2 \times 8$矩阵。当$j = k$时，基向量$E_{ij} \otimes e_k$映到$e_i$，否则映到$0$；这里$E_{ij}$是矩阵单位。程序验证$\operatorname{ev}(A \otimes v) = A v$对所有整数矩阵$A$和分量在$-2$到$2$之间的向量$v$都成立。它还在$\mathsf{Set}$中验证$f = \operatorname{ev} \circ (\hat{f} \times 1_Y)$对所有$16$个映射$f \colon Y \times Y \to Z$都成立。
:::

并非每个单子范畴都是闭的。在$(\mathsf{Set}, +, \varnothing)$中，函子$- + A$若是左伴随，就会保持余极限（@thm:adj-preserves-limits），例如初始对象。但当$A$非空时，$\varnothing + A \cong A$不是初始对象。

带有最大元$1$和交$a \wedge b$的偏序集是单子范畴，因为在偏序集中所有图示都可交换。当对任意$a$和$b$都存在元素$a \Rightarrow b$使得
$$ c \wedge a \le b \iff c \le (a \Rightarrow b) . $$
若偏序集还有有限并，它就是 Heyting 代数。在布尔代数中$a \Rightarrow b = \neg a \vee b$。一个空间的开集构成 Heyting 代数，其中$U \Rightarrow V$是$(X \setminus U) \cup V$的内部。

## 笛卡尔闭范畴

在$\mathsf{Set}$中和 Heyting 代数中，张量积都是乘积。这种情形有专门的名称。

::: definition def:mcc-cartesian-closed (笛卡尔闭范畴)
具有有限乘积的范畴$\mathcal{C}$称为**笛卡尔闭范畴**，如果对每个对象$A$，函子$- \times A$都有右伴随。它在对象$B$处的值$B^A$是**指数对象**，余单位是$\operatorname{ev} \colon B^A \times A \to B$。具体地说，对每个态射$f \colon X \times A \to B$，恰有一个态射$\hat{f} \colon X \to B^A$使得
$$ \operatorname{ev} \circ (\hat{f} \times 1_A) = f . $$ {#eq:mcc-transpose}
:::

::: lean def:mcc-cartesian-closed
:::

具体形式是伴随（@thm:adj-universal-arrows）的泛箭头形式的对偶。因此笛卡尔闭范畴就是张量积为乘积的闭单子范畴。

::: theorem thm:mcc-set-ccc (集合范畴是笛卡尔闭的)
类别 $\mathsf{Set}$ 是笛卡尔闭的，其中 $B^A$ 是所有从 $A \to B$ 到 $\operatorname{ev}(g, a) = g(a)$ 的映射集合。
:::

::: proof
@prop:adj-exponential的第 1 部分由$f \mapsto \hat{f}$给出伴随$- \times A \dashv (-)^A$，其中$\hat{f}(x)(a) = f(x, a)$。由@eq:adj-transpose，其余单位是$1_{B^A}$的转置，即映射$(g, a) \mapsto g(a)$。
:::

::: lean thm:mcc-set-ccc
:::

@exr:mcc-prove-set-ccc用元素验证@eq:mcc-transpose。计算机把有限集之间的映射存储为取值表，算法在两个表之间转换。

::: algorithm alg:mcc-curry (柯里化与去柯里化)
1. 设$f$是映射$X \times Y \to Z$的表，在位置$x |Y| + y$处为$f(x, y)$
2. 对每个$x$（取自$X$）
3. | 设$\hat{f}(x)$是映射$y \mapsto f(x, y)$的编码$\sum_y f(x, y) |Z|^y$
4. 返回$\hat{f}$；求逆时，对所有$x$和$y$列出$\operatorname{ev}(g(x), y)$
:::

::: lean alg:mcc-curry
:::

```go file=examples/F6/monoidal/monoidal.go region=curry
g := make([]int, nx)
for x := 0; x < nx; x++ {
    g[x] = Code(f[x*ny:(x+1)*ny], nz) // the map y ↦ f(x, y), as an element of Z^Y
}
```

代码是数字$g(0) + g(1) |Z| + g(2) |Z|^2 + \dots$，所以$Z^Y$是集合$\{0, \dots, |Z|^{|Y|} - 1\}$。测试验证`Curry`在@fig:mcc-curry的$81$映射上对`Uncurry`的逆运算。

小范畴的范畴$\mathsf{Cat}$是笛卡尔闭的。指数$\mathcal{B}^{\mathcal{A}}$是函子范畴$[\mathcal{A}, \mathcal{B}]$（@def:fnt-functor-category），且$\operatorname{ev}(F, a) = F(a)$（@exr:mcc-cat-ccc）。

## 预层

小范畴$\mathcal{C}$上的预层（@def:yon-presheaf）是第三种情形。它们的积在每个对象上计算（@thm:lim-pointwise）。假定指数$G^F$存在。由Yoneda引理（@thm:yon-lemma）和伴随关系，
$$ G^F(c) \cong \operatorname{Nat}(y(c), G^F) \cong \operatorname{Nat}(y(c) \times F, G) . $$
所以只有一个候选人。

::: theorem thm:mcc-presheaf-ccc (预层是笛卡尔闭的)
设$\mathcal{C}$为小范畴。范畴$\mathcal{C}$上的预层范畴是笛卡尔闭的，且$G^F(c) = \operatorname{Nat}(y(c) \times F, G)$、$\operatorname{ev}_c(\theta, s) = \theta_c(1_c, s)$。态射$u \colon c' \to c$通过$\theta \mapsto \theta \circ (y(u) \times 1_F)$作用于$G^F$。
:::

::: proof
对于$x \in X(c)$，设$\tilde{x} \colon y(c) \to X$为具有$\tilde{x}_c(1_c) = x$（@thm:yon-lemma）的自然变换。对于$h \colon X \times F \to G$，设$\hat{h}_c(x) = h \circ (\tilde{x} \times 1_F)$。对于$g \colon X \to G^F$，设$\check{g}_c(x, s) = g_c(x)_c(1_c, s)$。这两个映射互为逆映射，由Yoneda引理可知，且$\check{g} = \operatorname{ev} \circ (g \times 1_F)$。@exr:mcc-prove-presheaf负责验证细节。
:::

::: lean thm:mcc-presheaf-ccc
:::

对只有一个对象和一个态射的$\mathcal{C}$，这又是$\mathsf{Set}$。对作为范畴的群$H$，预层是$H$在集合上的右作用$x \mapsto x h$。规则$h \cdot x = x h^{-1}$将其变为左作用，因此预层就是$H$-集。两个$H$-集的指数是它们之间所有映射的集合，$h$通过$x \mapsto h f(h^{-1} x)$作用于映射$f$。

## 空间

范畴$\mathsf{Top}$不是笛卡尔闭的。证明用到把整数压缩为一点$\ast$的商映射$q \colon \mathbb{R} \to \mathbb{R}/\mathbb{Z}$。它是包含映射$\mathbb{Z} \to \mathbb{R}$和常值映射$0$的余等化子（@ex:lim-coequalizers）。

::: proposition prop:mcc-top-not-ccc (空间不是笛卡尔闭的) {lean="none: the proof that the product of the quotient map with the identity of the rationals is not a quotient map builds an explicit open set that is a union of fibres, which is long"}
函子$- \times \mathbb{Q} \colon \mathsf{Top} \to \mathsf{Top}$没有右伴随，因为$q \times 1_{\mathbb{Q}}$不是商映射。
:::

::: proof
一个左伴随保持余等化（@thm:adj-preserves-limits）。因此，如果 $- \times \mathbb{Q}$ 有右伴随，那么 $q \times 1$ 在 $\mathsf{Top}$ 中就是一个余等化，从而是 @ex:lim-coequalizers 的商映射。只需找到一个开集 $U \subseteq \mathbb{R} \times \mathbb{Q}$，它是 $q \times 1$ 的纤维的并集，且其像不是开集即可。令 $c_n = \sqrt{2} / (2 n)$ 为 $n \ge 1$，一个无理数，且令
$$ U_n = \{ (x, y) : |x - n| < 1/4 \text{ and } |x - n| < |y - c_n| \} , \qquad U = ((-\infty, 1/2) \times \mathbb{Q}) \cup \bigcup_{n \ge 1} U_n . $$
对每个$(n, y)$，若$y$是有理数，则它属于$U_n$，因为$y \ne c_n$。所以$U$包含$\mathbb{Z} \times \mathbb{Q}$，且$U$是纤维之并。它是开集，因为它由严格不等式定义。

它的像包含$(\ast, 0)$。若像是开集，它会包含集合$V \times ((-\delta, \delta) \cap \mathbb{Q})$，其中$V$是开集且$\ast \in V$。那么$q^{-1}(V)$是开集，且包含每个整数$n$，因此包含区间$(n - \varepsilon_n, n + \varepsilon_n)$。选取$n$使$c_n < \delta / 2$，并选取有理数$y$使$|y - c_n|$小于$\varepsilon_n$、$1/4$且$\delta / 2$。令$x = n + |y - c_n|$。

于是$x \in q^{-1}(V)$，且$|y| < \delta$，所以$(q(x), y)$在像中。但$x$不是整数，所以$(x, y)$本身必在$U$中。它不在$U_n$中，因为$|x - n| = |y - c_n|$。它也不在$U_m$（$m \ne n$）中，也不在$(-\infty, 1/2) \times \mathbb{Q}$中，因为$x \in (n, n + 1/4)$。这一矛盾说明像不是开集。
:::

@fig:mcc-not-ccc画出靠近四个整数的$U$。

::: figure fig:mcc-not-ccc {fig=f6-mcc-not-ccc width=0.95}
商映射与$\mathbb{Q}$的乘积不一定是商映射，略述如下。（a）把整数压缩为一点$\ast$的商映射$q \colon \mathbb{R} \to \mathbb{R}/\mathbb{Z}$。空间$\mathbb{R}/\mathbb{Z}$是圆周束，每个区间$[n, n + 1]$对应一个圆。（b）$\mathbb{R} \times \mathbb{Q}$中包含$\mathbb{Z} \times \mathbb{Q}$的开集$U$，画的是$n = 1, 2, 3, 4$的情形。在$\{n\} \times \mathbb{Q}$附近，集合$U$是区域$|x - n| < |y - c_n|$（$c_n = \sqrt{2}/(2n)$），并在无理高度$c_n$处收拢。集合$U$是$q \times 1$的纤维之并，但其像在$(\ast, 0)$附近不是开集：每个带$|y| < \delta$都含有点$(x, y)$（$|y - c_n| \le |x - n| < 1/4$），它们在$U$之外。程序用精确有理数运算检查采样高度上$U$包含$\{n\} \times \mathbb{Q}$，并对直到$6$的$k$，找到这样的点在$U$之外（$\delta = 1/2^k$）。
:::

由G1的指数律，有些空间仍有指数。

::: proposition prop:mcc-exponential-law (局部紧空间可指数化)
设$A$为局部紧Hausdorff空间。则$- \times A \colon \mathsf{Top} \to \mathsf{Top}$有右伴随$C(A, -)$，带紧开拓扑，其余单位是求值映射。
:::

::: proof
这是@prop:adj-exponential的第2部分，它依赖G1，即@thm:fsp-exponential-law。余单位把$(g, a)$送到$g(a)$，由G1，即@thm:fsp-evaluation，它连续。
:::

::: lean prop:mcc-exponential-law
:::

为得到笛卡尔闭的空间范畴，拓扑学家把$\mathsf{Top}$换成@exr:lim-compactly-generated中的紧生成空间，并修改乘积。

## 乘积对和分配

::: proposition prop:mcc-distributive (分配性)
设$\mathcal{C}$是有有限余积的笛卡尔闭范畴。则由$i_1 \times 1_C$和$i_2 \times 1_C$给出的态射$(A \times C) + (B \times C) \to (A + B) \times C$是同构，且$0 \times C$是初始对象。
:::

::: proof
函子$- \times C$是左伴随，所以保持余积和初始对象（@thm:adj-preserves-limits）。因此$(A + B) \times C$连同$i_1 \times 1_C$和$i_2 \times 1_C$是$A \times C$与$B \times C$的余积。命题中的态射比较两个余积，所以是同构。
:::

::: lean prop:mcc-distributive
:::

在有零对象$0$的范畴中，终对象是$0$，所以$C \cong 0 \times C$，那么$0 \times C$就是初始对象。因此$\mathsf{Vect}_K$、$\mathsf{Ab}$和$\mathsf{Grp}$都不是笛卡尔闭的。向量空间对$\otimes$是闭的，对积$\oplus$则不是。

::: check chk:mcc-closed
1. 设$h \colon K^2 \otimes K^2 \to K$是满足$h(u \otimes v) = u_1 v_1 + u_2 v_2$的线性映射。求其转置$\varphi(h) \colon K^2 \to \operatorname{Hom}(K^2, K)$。
2. 设$f \colon \{0, 1, 2\} \times \{0, 1\} \to \{0, 1, 2\}$为$f(x, a) = x + a \bmod 3$。将$\hat{f}(x)$写成每项对应的数对$x$。
3. 在$\mathbb{R}$的开集构成的Heyting代数中，求$U = (0, \infty)$的$U \Rightarrow \varnothing$，并验证$U \cup (U \Rightarrow \varnothing) \ne \mathbb{R}$。
:::
