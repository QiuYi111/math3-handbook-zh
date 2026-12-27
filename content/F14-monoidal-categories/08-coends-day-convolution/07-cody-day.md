---
title: Day 卷积
---

两个数列有柯西积，其第 n 项为$\sum_{i + j = n} a_i b_j$。两个集合序列也有这样的积。定义
$$ (F * G)_n = \coprod_{i + j = n} F_i \times G_j . $$ {#eq:cody-cauchy-product}
如果所有$F_i$和$G_j$都只有一个元素，那么$(F * G)_n$的元素就是满足$i + j = n$的$(i, j)$，共有$n + 1$个。用数字表示，$(1, 1, 1, \ldots) * (1, 1, 1, \ldots) = (1, 2, 3, \ldots)$。我们只用了$\mathbb{N}$的加法。能否用单子范畴来代替？

## 定义

::: definition def:cody-day (Day 卷积)
设$\mathcal{A}$为小单子范畴，$F, G \colon \mathcal{A} \to \mathsf{Set}$为函子。它们的**Day 卷积**是函子
$$ (F * G)(c) = \int^{a, b} \mathcal{A}(a \otimes b, c) \times F(a) \times G(b) . $$ {#eq:cody-day}
单位是函子 $J = \mathcal{A}(I, -)$。
:::

$(F * G)(c)$的一个元素是带有$[h; x, y]$、$x \in F(a)$、$y \in G(b)$和态射$h \colon a \otimes b \to c$（见@fig:cody-day）的类。用一个映射代替等式$i + j = n$。记作$x * y = [1_{a \otimes b}; x, y] \in (F * G)(a \otimes b)$。于是$[h; x, y] = h (x * y)$，因此$x * y$生成$F * G$。余端（coend）的粘合规则变为
$$ (f x) * (g y) = (f \otimes g)(x * y) . $$ {#eq:cody-day-rule}

::: figure fig:cody-day {fig=f14-cody-day width=0.9}
一个顶点由有限集合和双射标记的树，表示 Day 卷积的一个元素。树$x$和$y$分别带有标签$a = \{1, 2, 3\}$和$b = \{1, 2\}$。从不相交并集到$c = \{p, q, r, s, t\}$的双射$h$给出新的标签。
:::

::: lemma lem:cody-day-maps (从 Day 卷积出发的映射)
设$H \colon \mathcal{A} \to \mathsf{Set}$为函子。规则$\psi(x, y) = t(x * y)$给出从自然变换$t \colon F * G \to H$到映射族的双射：
$$ \psi_{a, b} \colon F(a) \times G(b) \to H(a \otimes b) , \quad \text{natural in } a \text{ and } b . $$ {#eq:cody-day-maps}
:::

::: proof
由@eq:cody-day-rule可知，$\psi$是自然的。它决定$t$，因为$t(h (x * y)) = h \, \psi(x, y)$。反过来，给定$\psi$，用这个公式定义$t$。它满足粘合条件：$h (f \otimes g) \psi(x, y) = h \, \psi(f x, g y)$。它在$c$上是自然的，因为$k$把$h (x * y)$映到$(k h)(x * y)$。
:::

## 单子结构

::: theorem thm:cody-day (日子)
设$\mathcal{A}$为一个小型单子范畴。

1. 范畴$[\mathcal{A}, \mathsf{Set}]$是单子范畴，乘法为$*$，单位为$J$。其结构由以下公式确定：
$$ \alpha((x * y) * z) = \alpha^{-1}_{a, b, c} (x * (y * z)) , \quad \lambda(1_I * x) = \lambda_a^{-1} x , \quad \rho(x * 1_I) = \rho_a^{-1} x $$ {#eq:cody-day-structure}
对于$x \in F(a)$、$y \in G(b)$和$z \in H(c)$。
2. 它在两边都是闭的。我们有$\operatorname{Nat}(F * G, H) \cong \operatorname{Nat}(F, [G, H])$，其中$[G, H](a) = \operatorname{Nat}(G, H(a \otimes -))$；并且函子$F * -$有右伴随$H \mapsto \operatorname{Nat}(F, H(- \otimes b))$，这是$b$的函子。
3. 如果$\mathcal{A}$是辫状的，那么$[\mathcal{A}, \mathsf{Set}]$通过$\sigma(x * y) = \sigma_{b, a}(y * x)$也是辫状的。如果$\mathcal{A}$是对称的，那么$[\mathcal{A}, \mathsf{Set}]$也是对称的。
4. 函子$\mathsf{y} \colon \mathcal{A}^{\mathrm{op}} \to [\mathcal{A}, \mathsf{Set}]$，即$a \mapsto \mathcal{A}(a, -)$，是单子函子。其结构映射$\mathcal{A}(a, -) * \mathcal{A}(b, -) \to \mathcal{A}(a \otimes b, -)$把$u * v$映到$u \otimes v$。
:::

::: proof
*结合子。* 使用@lem:cody-day-maps两次。对每个$z \in H(c)$，从$(F * G) * H$到$K$的映射给出一个映射$F * G \to K(- \otimes c)$。因此，映射$(F * G) * H \to K$就是自然族$F(a) \times G(b) \times H(c) \to K((a \otimes b) \otimes c)$。同样，映射$F * (G * H) \to K$是取值于$K(a \otimes (b \otimes c))$的自然族。双射$K(\alpha_{a, b, c}^{-1})$把二者联系起来，并且对$K$是自然的。由 Yoneda 引理（@cor:yon-iso），这两个函子是同构的。当$K = F * (G * H)$时，恒等映射对应于自然族$x * (y * z)$，从而对应于$\alpha^{-1}_{a, b, c}(x * (y * z))$。这就是第一个公式。

*单位映射。* 一个对$a$和$b$都自然的族$\mathcal{A}(I, a) \times F(b) \to K(a \otimes b)$，由 Yoneda 引理，在变量$a$上等同于一个自然族$F(b) \to K(I \otimes b)$，其值为$1_I$处的值。结合$\lambda_b$，这给出映射$F \to K$。因此$J * F \cong F$，而当$K = F$时，恒等映射给出$1_I * x \mapsto \lambda_b^{-1} x$。映射$\rho$可用同样方法得到。这些公式表明$\alpha$、$\lambda$和$\rho$对$F$、$G$和$H$都是自然的，因为变换$t * t'$把$x * y$映到$t(x) * t'(y)$。

*五边形与三角形。* 自然变换与态射的作用可交换，因此只需在生成元上检验。每个元素$((F * G) * H) * L$都是$h (((x * y) * z) * w)$，其中$h$是某个态射。沿五边形的两条路径分别将$((x * y) * z) * w$送到$k (x * (y * (z * w)))$。这里$k$是从$a \otimes (b \otimes (c \otimes d))$到$((a \otimes b) \otimes c) \otimes d$的两个逆结合子的复合之一。在步骤$\alpha * 1$中，用到了@eq:cody-day-rule的$\alpha^{-1}(u) * w = (\alpha^{-1} \otimes 1)(u * w)$形式。由$\mathcal{A}$的五边形，这两个复合相等。

对于三角形，设$u \in J(a')$。则$x * u = (1 \otimes u)(x * 1_I)$，因此元素$(x * 1_I) * y$生成$(F * J) * G$。映射$\rho * 1$将这样的元素送到$(\rho_a^{-1} \otimes 1)(x * y)$。映射$\alpha$再接$1 * \lambda$，得到$\alpha^{-1}_{a, I, b} (1 \otimes \lambda_b^{-1})(x * y)$。由$\mathcal{A}$的三角形，两者相等。

*闭合。* 如@eq:cody-day-maps所示的族，对$x \in F(a)$给出变换$\psi(x, -) \colon G \to H(a \otimes -)$，且对$a$自然。这是一个映射$F \to [G, H]$，每个这样的映射都来自一个族。另一方面，固定$y$而非$x$。

*编织。* 族$(x, y) \mapsto \sigma_{b, a}(y * x) \in (G * F)(a \otimes b)$是自然的，因此它定义了$\sigma \colon F * G \to G * F$。其逆映射将$y * x$映到$\sigma_{b, a}^{-1}(x * y)$。对于六边形@eq:mcc-hexagon，取$(x * y) * z$。两边是
$$ \alpha^{-1}_{a, b, c} \, \sigma_{b \otimes c, a} \, \alpha^{-1}_{b, c, a} (y * (z * x)) \quad \text{and} \quad (\sigma_{b, a} \otimes 1) \, \alpha^{-1}_{b, a, c} \, (1 \otimes \sigma_{c, a}) (y * (z * x)) . $$
由@def:mcc-braided的另一个六边形，对对象$b, c, a$可知它们相等。因此，$*$的每个六边形都可由$\mathcal{A}$中的另一个六边形推出。在对称情形下，$\sigma \sigma (x * y) = \sigma_{b, a} \sigma_{a, b} (x * y) = x * y$。

*米田。* 由二变量的米田引理，自然族$\mathcal{A}(a, a') \times \mathcal{A}(b, b') \to K(a' \otimes b')$是$K(a \otimes b)$的元素，即映射$\mathcal{A}(a \otimes b, -) \to K$。因此映射$u * v \mapsto u \otimes v$是同构。单位$J$是$\mathsf{y}(I)$。在$\mathcal{A}^{\mathrm{op}}$中，结合子是$\mathcal{A}$的态射$\alpha^{-1}$。沿正方形@eq:mnct-lax-assoc的两条路径都将$(1_a * 1_b) * 1_c$送到$\alpha^{-1}_{a, b, c}$。沿单位方块的两条路径分别将生成元送到$\lambda^{-1}_a$和$\rho^{-1}_a$。
:::

## 卷积的幺半群

::: theorem thm:cody-day-monoids (幺半群是松弛幺半函子)
设$\mathcal{A}$是小幺半范畴。范畴$([\mathcal{A}, \mathsf{Set}], *, J)$中的幺半群范畴，同构于松弛幺半函子$\mathcal{A} \to \mathsf{Set}$与幺半变换构成的范畴。幺半群$(M, \mu, \eta)$对应于函子$M$，满足$\varphi(x, y) = \mu(x * y)$和$\varphi_0 = \eta(1_I) \in M(I)$。
:::

::: proof
由@lem:cody-day-maps，映射$\mu \colon M * M \to M$是自然族$\varphi \colon M(a) \times M(b) \to M(a \otimes b)$。由米田引理，映射$\eta \colon J \to M$是$M(I)$中的元素$\varphi_0$。我们在生成元上比较公理。

在$(x * y) * z$上，$\mu (\mu * 1) = \mu (1 * \mu) \alpha$的两边是$\varphi(\varphi(x, y), z)$和$\alpha^{-1}_{a, b, c} \, \varphi(x, \varphi(y, z))$。应用$\alpha_{a, b, c}$，得@eq:mnct-lax-assoc。在$1_I * x$上，$\mu (\eta * 1) = \lambda$的两边是$\varphi(\varphi_0, x)$和$\lambda_a^{-1} x$。这是@eq:mnct-lax-unit的一半，$\rho$给出另一半。变换$t \colon M \to M'$是幺半群的态射，当且仅当$t(\varphi(x, y)) = \varphi'(t x, t y)$和$t(\varphi_0) = \varphi'_0$成立。这就是@eq:mnct-transformation。
:::

::: example ex:cody-graded (分次幺半群、代数与空间)
设$\mathcal{A} = \mathbb{N}$，只取加法和恒等态射。@eq:cody-cauchy-product的幺半群是一个*分次幺半群*：集合$M_n$带有结合乘积$M_i \times M_j \to M_{i + j}$，以及$M_0$中的单位。例如，长度为$n$的所有词构成集合$M_n$。以$M_n$为基的空间$K[M_n]$构成分次代数（@prop:mnct-compose）。

若用向量空间，在@eq:cody-day中取$\otimes_K$和$\oplus$，并取群$G$只取恒等态射用于$\mathcal{A}$，则得到$(V * W)_c = \bigoplus_{a b = c} V_a \otimes W_b$。这是@def:mnct-graded中$G$-分次空间的张量积。
:::

## 物种

设$\mathsf{Bij}$为有限集与双射构成的范畴，积为不交并。函子$F \colon \mathsf{Bij} \to \mathsf{Set}$称为*物种*@joyal1981。把$F(U)$看作$U$上的结构之集，例如带标签$U$的树。双射改变标签。范畴$\mathsf{Bij}$不是小范畴，但每个对象都同构于某集合$\{1, \ldots, n\}$，因此余端存在。

::: proposition prop:cody-species (物种的乘积)
对物种$F$和$G$以及有限集$U$，存在自然双射
$$ (F * G)(U) \cong \coprod_{S \subseteq U} F(S) \times G(U \setminus S) . $$ {#eq:cody-species}
设$E(U) = \{\ast\}$，令$\operatorname{Per}(U)$为$U$的置换之集，$\operatorname{Der}(U)$为无不动点的置换之集。则$\operatorname{Per} \cong E * \operatorname{Der}$。
:::

::: proof
设$h \colon A \amalg B \to U$是双射。将$[h; x, y]$送到子集$S = h(A)$，连同结构$h|_A x$和$h|_B y$。对双射$f$和$g$，三元组$(h (f \amalg g); x, y)$和$(h; f x, g y)$有相同的像，因此该映射良定义。逆映射将$(S, x, y)$送到$[\mathrm{id}; x, y]$，其中$\mathrm{id}$是映射$S \amalg (U \setminus S) \to U$。确实，@eq:cody-day-rule给出$[h; x, y] = [\mathrm{id}; h|_A x, h|_B y]$。

$U$的一个置换，由不动点集$S$和$U \setminus S$上一个无不动点的置换给出。标签变换保持这一结构。
:::

设$d_k$为$k$个元素的无不动点置换数。对$n$个元素，计数为$n! = \sum_{k} \binom{n}{k} d_{n - k}$。取$d_0, \ldots, d_4 = 1, 0, 1, 2, 9$时，得$24 = 1 \cdot 9 + 4 \cdot 2 + 6 \cdot 1 + 4 \cdot 0 + 1 \cdot 1$，即@fig:cody-species中的五行。乘积$*$变为幂级数乘积$\sum_n |F(\{1, \ldots, n\})| \, t^n / n!$。

该程序遵循@eq:cody-species。

```go file=examples/F14/species/species.go region=product
// Species lists the structures of one kind on a list of labels.
type Species func(labels []int) []string

// Product is the Day convolution: a structure of f on a part of the labels
// and a structure of g on the rest.
func Product(f, g Species) Species {
    return func(labels []int) (out []string) {
        for mask := range 1 << len(labels) {
            part, rest := split(labels, mask)
            for _, x := range f(part) {
                for _, y := range g(rest) {
                    out = append(out, x+" * "+y)
                }
            }
        }
        return out
    }
}
```

::: check chk:cody-day
1. 对给定大小的序列计算$(1, 0, 2) * (0, 3, 1)$，末项之后补零。
2. 设$\mathcal{A} = \mathbb{N}$。$J$和$\mathsf{y}(n)$是什么？@thm:cody-day的第4部分说了什么？
3. 对$n$个元素的集合$U$计算$(E * E)(U)$。一个元素描述什么？
:::
