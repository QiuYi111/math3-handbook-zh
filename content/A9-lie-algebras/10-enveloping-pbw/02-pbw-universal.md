---
title: 泛性质
---

## 定义

::: definition def:pbw-enveloping (万有包络代数)
设$L$是$k$上的李代数，$J$是$T(L)$中由元素$x \otimes y - y \otimes x - [x, y]$（其中$x, y \in L$）生成的理想。 $L$的**万有包络代数**是代数
$$ U(L) = T(L)/J . $$
映射 $\iota \colon L \to U(L)$ 将 $x$ 映到 $x$ 的类。
:::

::: lean def:pbw-enveloping
:::

映射$\iota$是线性的；由$J$的取法，
$$ \iota([x, y]) = \iota(x)\iota(y) - \iota(y)\iota(x) . $$ {#eq:pbw-iota}
所以$\iota$是从$L$到以交换子为括号的李代数$U(L)$的同态。元素$\iota(x)$作为代数生成$U(L)$，因为$L$生成$T(L)$。我们目前还不知道$\iota$是单射。

::: theorem thm:pbw-universal ($U(L)$的普遍性质)
设$A$为代数，$f \colon L \to A$为线性映射，且对一切$x, y \in L$都有$f([x, y]) = f(x)f(y) - f(y)f(x)$。存在唯一的代数同态$F \colon U(L) \to A$，满足$F \circ \iota = f$。
:::

::: proof
由@thm:talg-universal可知，存在一个代数同态$\tilde f \colon T(L) \to A$，它在$L$上与$f$一致。它将$x \otimes y - y \otimes x - [x, y]$映射为$f(x)f(y) - f(y)f(x) - f([x, y]) = 0$。$\tilde f$的核是一个双边理想，因此包含$J$。所以$\tilde f$给出一个同态$F \colon U(L) \to A$，满足$F(\iota(x)) = f(x)$。它是唯一的，因为元素$\iota(x)$生成$U(L)$。
:::

::: lean thm:pbw-universal
:::

@fig:pbw-universal展示了该定理中的三角形。与每个泛性质一样，数对$(U(L), \iota)$在差一个同构的意义下是确定的。

::: figure fig:pbw-universal {fig=a9-pbw-universal width=0.8}
泛性质。实线箭头$f$是从李代数到结合代数$A$的代数同态。虚线箭头$F$是使该三角形成立的唯一代数同态。
:::

李代数的同态$\varphi \colon L \to M$给出代数的同态$U(\varphi) \colon U(L) \to U(M)$：将定理应用于$\iota_M \circ \varphi$。由唯一性$U(\psi \circ \varphi) = U(\psi) \circ U(\varphi)$。

::: example ex:pbw-counit (标量属于$U(L)$)
取$A = k$和$f = 0$。定理给出同态$\varepsilon \colon U(L) \to k$，满足$\varepsilon(1) = 1$和$\varepsilon(\iota(x)) = 0$。所以$1 \neq 0$在$U(L)$中，并且$k$位于$U(L)$中，是$1$的倍数。$U(L)$中的每个元素都是一个标量加上至少含一个$\iota(x)$的乘积的组合。所以$\varepsilon$的核是由$\iota(L)$生成的理想。
:::

## 模

::: proposition prop:pbw-modules ($L$上的模与$U(L)$上的模)
设$V$为一个向量空间。

1. $V$上的每个$L$-模结构，都恰好对应于$V$上的一个左$U(L)$-模结构，使得对所有$x \in L$、$v \in V$，都有$\iota(x)v = xv$。$V$上每个左$U(L)$-模结构，只要$k$的标量作用与在$V$上一致，都是以这种方式得到的。
2. $V$在$L$上的子模与在$U(L)$上的子模是相同的子空间。两个模之间的线性映射在$L$上是同态，当且仅当它在$U(L)$上是同态。
:::

::: proof
1. 向量空间$V$（@def:lmod-left-module）上的左$U(L)$-模结构是一个代数同态$U(L) \to \operatorname{End}(V)$。$L$-模结构是满足规则@eq:pbw-rule的线性映射$\rho \colon L \to \operatorname{End}(V)$。由@thm:pbw-universal（取$A = \operatorname{End}(V)$）可知，与$\iota$的复合是从前者到后者的双射。
2. 元素$\iota(x)$生成$U(L)$。所以，若子空间$W$对所有$x \in L$满足$xW \subseteq W$，则对所有$u \in U(L)$满足$uW \subseteq W$。同样地，若线性映射$T$对所有$x \in L$满足$T(xv) = xT(v)$，则对所有$u \in U(L)$满足$T(uv) = uT(v)$。逆命题由$u = \iota(x)$得出。
:::

::: lean prop:pbw-modules
:::

所以，$L$上的模论是环上模论的一部分。特别地，$U(L)$本身是一个$L$-模，其中$x$通过左乘$\iota(x)$作用。对模$V$中的$v$，映射$u \mapsto uv$是一个同态$U(L) \to V$。若$V$不可约且$v \neq 0$，则它是满射。所以，$L$的每个不可约模都是商模$U(L)/I$，由一个左理想$I$得到。第11章由此开始。

## 乘积与符号的变化

两个李代数的乘积 $L \times M$ 的括号为 $[(x, y), (x', y')] = ([x, x'], [y, y'])$。两个代数的张量积 $A \otimes B$ 的乘积为 $(a \otimes b)(a' \otimes b') = aa' \otimes bb'$（@thm:tnsm-algebra）。

::: proposition prop:pbw-products (乘积与反自同态) {lean="none: needs the antiautomorphism of the enveloping algebra, which Mathlib does not have"}
1. 存在代数同构$U(L \times M) \cong U(L) \otimes U(M)$，由$\iota(x, y) \mapsto \iota(x) \otimes 1 + 1 \otimes \iota(y)$给出。
2. 存在唯一的线性双射$S \colon U(L) \to U(L)$，使得$S(1) = 1$、$S(\iota(x)) = -\iota(x)$和$S(uv) = S(v)S(u)$成立。它满足$S \circ S = \mathrm{id}$。
:::

::: proof
1. 令$f(x, y) = \iota(x) \otimes 1 + 1 \otimes \iota(y)$。元素$a \otimes 1$和$1 \otimes b$可交换，所以
$$ [f(x, y), f(x', y')] = [\iota(x), \iota(x')] \otimes 1 + 1 \otimes [\iota(y), \iota(y')] = f([x, x'], [y, y']) . $$
所以$f$给出一个同态$F \colon U(L \times M) \to U(L) \otimes U(M)$。另一方面，把$L$和$M$嵌入$L \times M$，得到同态$\alpha \colon U(L) \to U(L \times M)$和$\beta \colon U(M) \to U(L \times M)$。由于$[(x, 0), (0, y)] = 0$，元素$\alpha(\iota(x))$和$\beta(\iota(y))$可交换。因此$\alpha$和$\beta$的像可交换，$G(u \otimes v) = \alpha(u)\beta(v)$是代数同态。复合映射$G \circ F$和$F \circ G$固定生成元$\iota(x, y)$、$\iota(x) \otimes 1$和$1 \otimes \iota(y)$，所以它们都是恒等映射。
2. 设$U(L)^{\mathrm{op}}$为同一个向量空间，配备乘积$u * v = vu$。映射$s(x) = -\iota(x)$满足
$$ s(x) * s(y) - s(y) * s(x) = \iota(y)\iota(x) - \iota(x)\iota(y) = -\iota([x, y]) = s([x, y]) . $$
由@thm:pbw-universal可知，它唯一地延拓为同态$S \colon U(L) \to U(L)^{\mathrm{op}}$。这说明$S(uv) = S(v)S(u)$。映射$S \circ S$是$U(L) \to U(L)$的同态，且固定每个$\iota(x)$，所以它是恒等映射。
:::

像$S$那样把乘积反向的线性双射，称为反自同构。例如$S(\iota(x)\iota(y)\iota(z)) = -\iota(z)\iota(y)\iota(x)$。这两部分都解释了@prop:lalg-new-modules的构造。在模的对偶$V^*$上，$u \in U(L)$的作用为$(u\varphi)(v) = \varphi(S(u)v)$。张量积$V \otimes W$是$U(L) \otimes U(L)$上的模；同态$L \to L \times L$，$x \mapsto (x, x)$，使它成为$L$上的模（@exr:pbw-products）。

::: check chk:pbw-universal
1. 设$L$为一个李代数，$F \colon U(L) \to k$为一个代数同态。证明$F \circ \iota$在$[L, L]$上是$0$。
2. 设$e, h, f$为$\mathfrak{sl}_2$的基。在$\mathbb{C}$上计算$U(\mathfrak{sl}_2)$中的$S(ef)$和$S(ef + fe + \tfrac12 h^2)$，其中$e$表示$\iota(e)$。
3. 设 $V$ 是一个模，其中 $L$ 通过 $0$ 作用。$u \in U(L)$ 如何作用？
:::
