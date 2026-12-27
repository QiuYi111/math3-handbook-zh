---
title: 伴随
---

本节用三种方式定义伴随：通过同态集的自然双射、通过单位和余单位，以及通过泛箭头。这三种定义给出同一个概念，并且各自在某些例子中更好用。

## 同态集的自然双射

@prop:adj-free-group中的双射涉及两个方向的函子，以及一个在两侧都自然的同态集双射。它的一般形式如下。

::: definition def:adj-adjunction (伴随)
设$\mathcal{C}$和$\mathcal{D}$是局部小范畴，$F \colon \mathcal{C} \to \mathcal{D}$和$G \colon \mathcal{D} \to \mathcal{C}$是函子。$F$和$G$之间的**伴随**是一族双射
$$ \varphi_{X, Y} \colon \mathcal{D}(F(X), Y) \to \mathcal{C}(X, G(Y)) , $$
对每一对对象$X$∈$\mathcal{C}$和$Y$∈$\mathcal{D}$各有一个，并且它对$X$和$Y$是自然的：对所有$\mathcal{C}$中的态射$u \colon X' \to X$，以及$\mathcal{D}$中的$h \colon F(X) \to Y$和$k \colon Y \to Y'$，
$$ \varphi_{X', Y'}(k \circ h \circ F(u)) = G(k) \circ \varphi_{X, Y}(h) \circ u . $$ {#eq:adj-natural}
然后，$F$是$G$的**左伴随**，$G$是$F$的**右伴随**。记作$F \dashv G$。
:::

::: lean def:adj-adjunction
:::

映射$\varphi(h) \colon X \to G(Y)$是$h \colon F(X) \to Y$的转置，$\varphi^{-1}(f)$是$f$的转置。我们通常省略$\varphi$的下标。左伴随$F$出现在同态集合的左侧第一位置，右伴随$G$出现在第二位置。

方程@eq:adj-natural在$u = 1_X$或$k = 1_Y$下成立，而且这两种情形蕴含一般情形。因此，按第二章的意义，$\varphi$对$X$和$Y$分别是自然的：从$\mathcal{C}^{\mathrm{op}} \times \mathcal{D}$到$\mathsf{Set}$的两个函子$\mathcal{D}(F(-), -)$和$\mathcal{C}(-, G(-))$自然同构。逆双射也是自然的：将$\varphi^{-1}$作用于@eq:adj-natural的两边，得到
$$ \varphi^{-1}(G(k) \circ f \circ u) = k \circ \varphi^{-1}(f) \circ F(u) $$ {#eq:adj-natural-inverse}
对每一个$f \colon X \to G(Y)$。

现举三个例子。

1. 自由群函子是遗忘函子$U \colon \mathsf{Grp} \to \mathsf{Set}$的左伴随，由@prop:adj-free-group可得。
2. 自由模函子$S \mapsto R^{(S)}$是$U \colon \mathsf{Mod}_R \to \mathsf{Set}$的左伴随，$S \mapsto \mathbb{Z}[S]$是$U \colon \mathsf{CRing} \to \mathsf{Set}$的左伴随，由@ex:adj-free-three可得。
3. 自由幺半群函子$S \mapsto S^\ast$是$U \colon \mathsf{Mon} \to \mathsf{Set}$的左伴随。

@fig:adj-hom-sets展示了第三个例子中$S = \{a, b\}$与加法构成的$\mathbb{Z}/2$之间的双射。一个同态由其在$a$和$b$上的取值决定。四组取值对应四个同态：零映射、字母个数$a$模$2$、字母个数$b$模$2$，以及长度模$2$。

::: figure fig:adj-hom-sets {fig=f6-adj-hom-sets width=0.85}
这是自由幺半群伴随中同态集合的自然双射，用两列箭头表示。左列：从$S = \{a, b\}$上的自由幺半群到加法幺半群$\mathbb{Z}/2$的四个幺半群同态，其中$|w|_a$是词$w$中字母$a$的个数。右列：从$S$到$U(\mathbb{Z}/2)$的四个映射。该双射把同态$h$送到它在字母上的限制，即映射$U(h) \circ \eta_S$。程序列出从长度不超过$3$的词到$\mathbb{Z}/2$的所有映射，并保留把空词送到$0$、把拼接$uv$送到$h(u) + h(v)$的映射。程序检验恰好剩下四个，它们正是左列的四个映射，而且取限制得到的是到各映射$S \to \mathbb{Z}/2$的双射。
:::

## 单位和余单位

双射$\varphi$把恒等态射送到两类特殊的态射。对每个$X$，$F(X)$的恒等态射是一个态射$F(X) \to F(X)$，其转置是一个态射$X \to G(F(X))$。对每个$Y$，$G(Y)$的恒等态射是一个态射$G(Y) \to G(Y)$，其转置是一个态射$F(G(Y)) \to Y$。

::: definition def:adj-unit-counit (单位和余单位)
设$\varphi$是伴随$F \dashv G$。伴随的**单位**是这个族
$$ \eta_X = \varphi_{X, F(X)}(1_{F(X)}) \colon X \to G(F(X)) , $$
且**伴随的余单位**是这个族
$$ \varepsilon_Y = \varphi^{-1}_{G(Y), Y}(1_{G(Y)}) \colon F(G(Y)) \to Y . $$
**三角恒等式**是两个方程
$$ \varepsilon_{F(X)} \circ F(\eta_X) = 1_{F(X)} , \qquad G(\varepsilon_Y) \circ \eta_{G(Y)} = 1_{G(Y)} , $$
对所有对象$X$∈$\mathcal{C}$和$Y$∈$\mathcal{D}$。
:::

::: lean def:adj-unit-counit
:::

对于自由群，$\eta_S \colon S \to U(F(S))$把字母包含进去，如@sec:adj-free中所示。余单位$\varepsilon_G \colon F(U(G)) \to G$是这样一个同态：它在字母上的限制是$U(G)$的恒等映射。$F(U(G))$的字母是$G$的元素，所以$\varepsilon_G$把词$g_1^{\pm 1} \cdots g_n^{\pm 1}$送到乘积$g_1^{\pm 1} \cdots g_n^{\pm 1}$，该乘积在$G$中计算。它对词求值。对于自由模，$\varepsilon_N \colon R^{(N)} \to N$把形式组合$\sum r_n e_n$送到$N$中的元素$\sum r_n n$。对于自由幺半群，$\varepsilon_M$把由$M$的元素组成的词相乘展开。

下一个定理是本章的主要工具。它表明，单位和余单位决定了伴随；反过来，任何满足三角恒等式的两个自然变换都来自一个伴随。

::: theorem thm:adj-unit-counit (由单位和余单位构成的伴随关系)
设$F \colon \mathcal{C} \to \mathcal{D}$和$G \colon \mathcal{D} \to \mathcal{C}$为函子。

1. 设$\varphi$是伴随$F \dashv G$，单位为$\eta$，余单位为$\varepsilon$。那么$\eta \colon 1_{\mathcal{C}} \Rightarrow G \circ F$和$\varepsilon \colon F \circ G \Rightarrow 1_{\mathcal{D}}$是自然变换，三角恒等式成立，并且
$$ \varphi(h) = G(h) \circ \eta_X , \qquad \varphi^{-1}(f) = \varepsilon_Y \circ F(f) $$ {#eq:adj-transpose}
对所有$h \colon F(X) \to Y$和$f \colon X \to G(Y)$。
2. 反之，设$\eta \colon 1_{\mathcal{C}} \Rightarrow G \circ F$和$\varepsilon \colon F \circ G \Rightarrow 1_{\mathcal{D}}$是满足三角恒等式的自然变换。则映射$\varphi(h) = G(h) \circ \eta_X$构成一个伴随$F \dashv G$，其中单位为$\eta$，余单位为$\varepsilon$。
:::

::: proof
1. 把$u = 1_X$和$h = 1_{F(X)}$代入@eq:adj-natural，并把$k$改记为$h$：这就得到$\varphi(h) = G(h) \circ \varphi(1_{F(X)}) = G(h) \circ \eta_X$。同理，把@eq:adj-natural-inverse与$k = 1_Y$代入，用$1_{G(Y)}$代替$f$，用$f \colon X \to G(Y)$代替$u$，得到$\varphi^{-1}(f) = \varepsilon_Y \circ F(f)$。

为证明$\eta$的自然性，设$u \colon X \to X'$。在@eq:adj-transpose中取$h = F(u)$，得$\varphi(F(u)) = G(F(u)) \circ \eta_X$。在@eq:adj-natural中取$h = 1_{F(X')}$，得$\varphi(1_{F(X')} \circ F(u)) = \eta_{X'} \circ u$。所以$G(F(u)) \circ \eta_X = \eta_{X'} \circ u$。$\varepsilon$的自然性由第二个公式同理可得：对任意$k \colon Y \to Y'$，$k \circ \varepsilon_Y$和$\varepsilon_{Y'} \circ F(G(k))$都等于$\varphi^{-1}(G(k))$。

为证明三角恒等式，把公式用于恒等态射：
$$ 1_{F(X)} = \varphi^{-1}(\eta_X) = \varepsilon_{F(X)} \circ F(\eta_X) , \qquad 1_{G(Y)} = \varphi(\varepsilon_Y) = G(\varepsilon_Y) \circ \eta_{G(Y)} . $$

2. 设$\psi(f) = \varepsilon_Y \circ F(f)$对$f \colon X \to G(Y)$成立。对$h \colon F(X) \to Y$，由$\varepsilon$的自然性和第一个三角恒等式得
$$ \psi(\varphi(h)) = \varepsilon_Y \circ F(G(h)) \circ F(\eta_X) = h \circ \varepsilon_{F(X)} \circ F(\eta_X) = h . $$
对于$f \colon X \to G(Y)$，$\eta$的自然性以及第二个三角恒等式给出
$$ \varphi(\psi(f)) = G(\varepsilon_Y) \circ G(F(f)) \circ \eta_X = G(\varepsilon_Y) \circ \eta_{G(Y)} \circ f = f . $$
所以$\varphi$和$\psi$是互逆双射。为证明@eq:adj-natural，设$u \colon X' \to X$和$k \colon Y \to Y'$。由$\eta$的自然性，
$$ \varphi(k \circ h \circ F(u)) = G(k) \circ G(h) \circ G(F(u)) \circ \eta_{X'} = G(k) \circ G(h) \circ \eta_X \circ u = G(k) \circ \varphi(h) \circ u . $$
最后，$\varphi(1_{F(X)}) = \eta_X$和$\psi(1_{G(Y)}) = \varepsilon_Y$，所以$\varphi$的单位和余单位分别是$\eta$和$\varepsilon$。
:::

::: lean thm:adj-unit-counit
:::

所以，伴随是满足三角恒等式的四元组$(F, G, \eta, \varepsilon)$。验证伴随时不必写出任何双射。@fig:adj-triangles画出了这两个恒等式。对于集合$X$上的自由幺半群，态射$F(\eta_X)$把词$x_1 \cdots x_n$变成由单字母词组成的词$(x_1) \cdots (x_n)$，$\varepsilon_{F(X)}$再把它们拼接回$x_1 \cdots x_n$。对于幺半群$M$，映射$\eta_{U(M)}$把$m$变成单字母词$(m)$，$U(\varepsilon_M)$再把它相乘得到$m$。

::: figure fig:adj-triangles {fig=f6-adj-triangles width=0.9}
在自由幺半群伴随上验证两个三角恒等式。左图：$F(\eta_X)$接$\varepsilon_{F(X)}$是$F(X)$的恒等态射。右图：$\eta_{G(Y)}$接$G(\varepsilon_Y)$是$G(Y)$的恒等态射。这里$F$把集合送到它的自由幺半群，$G$是遗忘函子，$\eta_X$把字母送到长度为 1 的词，$\varepsilon_M$把幺半群$M$的元素组成的词相乘。程序在$X = \{a, b\}$上所有长度不超过$3$的词上验证左恒等式：$F(\eta_X)$把词变成由它的单字母词组成的词，$\varepsilon_{F(X)}$再把它们拼接回来。程序在加法下的幺半群$\mathbb{Z}/3$和乘法下的$\{0, 1\}$上验证右恒等式：元素$m$变成词$(m)$，相乘得到$m$。
:::

## 用机器检验三角恒等式

对于有限范畴，@thm:adj-unit-counit把问题“这是伴随吗？”变成有限次检验。包`galois`用@sec:cat-definition的表格存储有限范畴，用两个表格存储函子，用分量的列表存储自然变换。类型`Adjunction`的方法`Check`先检验$F$和$G$是不是函子。然后检验每个$\eta_x$是否从$x$到$G(F(x))$、每个$\varepsilon_y$是否从$F(G(y))$到$y$，检验$\eta$和$\varepsilon$是否自然，并检验两个三角恒等式是否成立。

::: algorithm alg:adj-triangles (有限范畴之间伴随关系的三角恒等式)
1. 检验$F$和$G$是函子，且$\eta$和$\varepsilon$各分量的端点正确
2. 对$\mathcal{C}$中的每个态射$f \colon x \to x'$，检验$G(F(f)) \circ \eta_x = \eta_{x'} \circ f$
3. 对$\mathcal{D}$中的每个态射$g \colon y \to y'$，检验$g \circ \varepsilon_y = \varepsilon_{y'} \circ F(G(g))$
4. 对$\mathcal{C}$中的每个对象$x$
5. | 检验$\varepsilon_{F(x)} \circ F(\eta_x) = 1_{F(x)}$
6. 对$\mathcal{D}$中的每个对象$y$
7. | 检验$G(\varepsilon_y) \circ \eta_{G(y)} = 1_{G(y)}$
:::

::: lean alg:adj-triangles
:::

最后两个循环是这个包的这几行代码。

```go file=examples/F6/galois/galois.go region=triangles
for x := 0; x < C.Objects; x++ {
    if D.Comp[a.Counit[F.Ob[x]]][F.Mor[a.Unit[x]]] != D.Id[F.Ob[x]] {
        return fmt.Errorf("galois: the left triangle fails at %d", x)
    }
}
for y := 0; y < D.Objects; y++ {
    if C.Comp[G.Mor[a.Counit[y]]][a.Unit[G.Ob[y]]] != C.Id[G.Ob[y]] {
        return fmt.Errorf("galois: the right triangle fails at %d", y)
    }
}
```

测验`TestTriangles`取一个范畴$\mathcal{C}$，其对象为$0$、$1$和$2$，其态射为$u \colon 0 \to 1$、$v \colon 0 \to 2$和$p, q \colon 1 \to 2$，并具有$p \circ u = q \circ u = v$。对象$0$是初始对象。设$\mathsf{1}$为只有一个对象和一个态射的范畴，设$F \colon \mathsf{1} \to \mathcal{C}$选取对象$0$，设$G \colon \mathcal{C} \to \mathsf{1}$为唯一的函子。在$y$处的余单位是态射$0 \to y$，且`Check`接受伴随结构$F \dashv G$。当$F$选取对象$1$时，没有态射$1 \to 0$可作为余单位，因此无法作出选择，于是`Check`拒绝测验所尝试的选择。一般而言，选取对象$X$的函子$\mathsf{1} \to \mathcal{C}$与$\mathcal{C} \to \mathsf{1}$左伴随，当且仅当$X$是初始对象。事实上，双射$\mathcal{C}(X, Y) \cong \mathsf{1}(\ast, \ast)$说明对每个$Y$，恰好存在一个态射$X \to Y$。

## 万有箭头

自由群$F(S)$与映射$\eta_S$构成万有箭头：从$S$到任意群的每个映射都恰好以一种方式通过它分解。左伴随是为每个对象选取一个万有箭头。

::: definition def:adj-universal-arrow (万有箭头)
设$G \colon \mathcal{D} \to \mathcal{C}$为函子，$X$为$\mathcal{C}$的对象。从$X$到$G$的**万有箭头**是一对$(A, \eta)$，由$\mathcal{D}$的对象$A$和态射$\eta \colon X \to G(A)$组成，具有如下性质：对每个$\mathcal{D}$的对象$Y$以及每个$f \colon X \to G(Y)$，都恰好存在一个$h \colon A \to Y$使$G(h) \circ \eta = f$成立。对偶地，从函子$F \colon \mathcal{C} \to \mathcal{D}$到$\mathcal{D}$的对象$Y$的万有箭头是一对$(B, \varepsilon)$，其中$\varepsilon \colon F(B) \to Y$，使得对每个$f \colon F(X) \to Y$都存在唯一的$h \colon X \to B$使$\varepsilon \circ F(h)$成立。
:::

::: lean def:adj-universal-arrow
:::

从$X$到$G$的万有箭头就是函子$\mathcal{C}(X, G(-)) \colon \mathcal{D} \to \mathsf{Set}$的万有元素，如@def:yon-universal-element所示：该元素是$\eta \in \mathcal{C}(X, G(A))$，函子把$h$映到$f \mapsto G(h) \circ f$。因此由@thm:yon-unique，从$X$到$G$的两个万有箭头$(A, \eta)$和$(A', \eta')$由恰好一个$h \colon A \to A'$联系，且满足$G(h) \circ \eta = \eta'$，于是$h$是同构。三个例子：

1. $(F(S), \eta_S)$是从集合$S$到$U \colon \mathsf{Grp} \to \mathsf{Set}$的万有箭头，依据@thm:pres-universal。
2. 对于群$G$，商映射$\pi \colon G \to G/G'$是从$G$到包含函子$\mathsf{Ab} \to \mathsf{Grp}$的万有箭头，由 A3 的@prop:hom-abelianization可知。
3. 对于完全正则空间$X$，嵌入$\iota \colon X \to \beta X$是从$X$到包含函子（紧豪斯多夫空间映入$\mathsf{Top}$）的万有箭头，由 G1 的@def:tych-stone-cech可知。

::: theorem thm:adj-universal-arrows (由万有箭头导出的左伴随)
设$G \colon \mathcal{D} \to \mathcal{C}$为函子。则$G$有左伴随，当且仅当$\mathcal{C}$的每个对象$X$都有到$G$的万有箭头$(A_X, \eta_X)$。此时，使$X \mapsto A_X$成为函子$F$且使$\eta \colon 1_{\mathcal{C}} \Rightarrow G \circ F$自然的方式恰好唯一，并且此时$F \dashv G$具有单位$\eta$。
:::

::: proof
设$\varphi$是伴随$F \dashv G$，单位为$\eta$。由@thm:adj-unit-counit可知，$\varphi(h) = G(h) \circ \eta_X$。由于$\varphi$是双射，每个$f \colon X \to G(Y)$都恰好等于一个$h$的$G(h) \circ \eta_X$。因此$(F(X), \eta_X)$是万有箭头。

反过来，对每个$X$选取万有箭头$(A_X, \eta_X)$，并令$F(X) = A_X$。对$u \colon X \to X'$，态射$\eta_{X'} \circ u \colon X \to G(F(X'))$可分解为$G(h) \circ \eta_X$，且这样的分解恰好对应唯一的$h \colon F(X) \to F(X')$，我们令$F(u) = h$。于是$G(F(u)) \circ \eta_X = \eta_{X'} \circ u$，这正是$\eta$的自然性；唯一性表明，没有其他$F(u)$的选择能使$\eta$自然。$F$是函子：$1_{F(X)}$分解为$\eta_X$，$F(u') \circ F(u)$分解为$\eta_{X''} \circ u' \circ u$，因此由唯一性，它们分别是$F(1_X)$和$F(u' \circ u)$。

设$\varphi(h) = G(h) \circ \eta_X$对$h \colon F(X) \to Y$成立。由万有性质它是双射。它在$Y$上是自然的，因为$\varphi(k \circ h) = G(k) \circ \varphi(h)$。它在$X$上是自然的：对$u \colon X' \to X$，
$$ \varphi(h \circ F(u)) = G(h) \circ G(F(u)) \circ \eta_{X'} = G(h) \circ \eta_X \circ u = \varphi(h) \circ u . $$
所以$\varphi$是一个伴随，而$\varphi(1_{F(X)}) = \eta_X$是它的单位。
:::

::: lean thm:adj-universal-arrows
:::

证明为每个对象选取一个万有箭头。当对象构成真类时，如$\mathsf{Set}$，这就需要对类使用一种选择公理形式，基础性书籍会讨论这一点。本章的例子中都有自然的选择，如约化词构成的群。由对偶性，$F \colon \mathcal{C} \to \mathcal{D}$有右伴随当且仅当每个$Y$都有来自$F$的万有箭头$(B_Y, \varepsilon_Y)$。

::: check chk:adj-definition
1. 对于自由阿贝尔群伴随结构$\mathbb{Z}^{(-)} \dashv U$，描述余单位$\varepsilon_A \colon \mathbb{Z}^{(U(A))} \to A$，并计算$\varepsilon_A(3 e_1 - 2 e_5)$在$A = \mathbb{Z}/7$上的值。
2. 验证自由群伴随在字母$s$上的第一个三角恒等式：计算$F(\eta_S)(s)$，再对它计算$\varepsilon_{F(S)}$。
3. 在自由群伴随中，设$f \colon S \to U(G)$为映射。证明$\varepsilon_G \circ F(f)$是@thm:pres-universal中的同态$\bar f$，正如@eq:adj-transpose所预测。
:::
