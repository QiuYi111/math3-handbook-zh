---
title: 环与仿射方案
---

## 一个函数是到直线的映射

在 G7 中，从簇$X$到$\mathbb{A}^n$的态射等同于$X$上的$n$个正则函数（@prop:mrat-to-affine）。我们寻找仿射方案的类似陈述。同态$\varphi : A \to B$给出连续映射$\mathfrak{q} \mapsto \varphi^{-1}(\mathfrak{q})$，从$\operatorname{Spec} B$到$\operatorname{Spec} A$（@prop:prsp-functorial）。我们先看一个情形。

::: example ex:aff-squaring (平方映射)
设$\varphi : \mathbb{C}[t] \to \mathbb{C}[x]$是$\mathbb{C}$-代数的同态，且$\varphi(t) = x^2$。多项式$g(t)$映到$g(x^2)$。素理想$(x - a)$映到$\{ g : g(a^2) = 0 \} = (t - a^2)$。所以在闭点上，映射是$a \mapsto a^2$，而函数$g$被拉回到$g(x^2)$，即它与平方映射的复合。一般点映到一般点，因为$\varphi$是单射。
:::

在反方向上，每个环的箭头对应于空间的一个箭头（@fig:aff-duality）。

::: figure fig:aff-duality {fig=g13-aff-duality width=0.95}
左边：由环和同态构成的方形。右边：它们的谱构成的方形，所有箭头反向。$i$在$\mathbb{F}_5 \times \mathbb{F}_5$中的类是$(2, 3)$。$\operatorname{Spec}(\mathbb{F}_5 \times \mathbb{F}_5)$的两个点映到$\operatorname{Spec}\mathbb{Z}[i]$在$(5)$上方的两个点。
:::

## 映射到仿射方案

::: theorem thm:aff-adjunction (映射到仿射方案)
设$A$为一个环，$X$为一个局部环空间。该映射
$$ \operatorname{Hom}(X, \operatorname{Spec} A) \to \operatorname{Hom}(A, \Gamma(X, \mathcal{O}_X)) , \qquad f \mapsto f^\flat_{\operatorname{Spec} A} $$ {#eq:aff-adjunction}
从局部环空间的态射到环同态之间存在双射。属于$\varphi : A \to \Gamma(X, \mathcal{O}_X)$的态射$f$在点上的定义为
$$ \mathfrak{p}_{f(x)} = \{ a \in A : \varphi(a)(x) = 0 \} . $$ {#eq:aff-point-map}
:::

::: proof
我们写出$Y = \operatorname{Spec} A$。我们首先证明$\varphi$决定$f$，然后构建$f$。

唯一性。设$f : X \to Y$是局部环空间上的态射，且$f^\flat_Y = \varphi$。设$x \in X$和$a \in A$。由@prop:lrs-vanish，$a$在$f(x)$处取值为$0$当且仅当$\varphi(a) = f^\flat(a)$在$x$处取值为$0$。这即是@eq:aff-point-map，它决定了点$f(x)$。这里我们用了同态$\mathcal{O}_{Y,f(x)} \to \mathcal{O}_{X,x}$是局部的性质。

基本开集上的同态$f^\flat$也得以确定。$\varphi(a)$在$f^{-1}(D(a))$上的限制是单位，因为$a$在$A_a$中是单位。正方形
$$ \begin{array}{ccc} A & \xrightarrow{\ \varphi\ } & \Gamma(X, \mathcal{O}_X) \\ \downarrow & & \downarrow \\ A_a & \xrightarrow{\ f^\flat\ } & \mathcal{O}_X(f^{-1}(D(a))) \end{array} $$ {#eq:aff-square}
可交换。由泛性质（@thm:lclz-universal），下方同态是使图交换的唯一同态。层的态射由它在基上的值决定，因为每个截面都由它在基本集合上的限制粘合而成。所以$\varphi$决定$f^\flat$。

*点上的映射。* 设$\varphi$已给定。对于$x \in X$，设$\varphi_x : A \to \mathcal{O}_{X,x}$为$\varphi$与指向茎的映射的复合。环$\mathcal{O}_{X,x}$是局部环，因此具有素理想$\mathfrak{m}_x$，且$\varphi_x^{-1}(\mathfrak{m}_x)$是$A$的素理想。设$f(x)$为此$Y$的点。这就是规则@eq:aff-point-map。对于$a \in A$，我们有
$$ f^{-1}(D(a)) = \{ x \in X : \varphi(a)(x) \ne 0 \} = X_{\varphi(a)} , $$ {#eq:aff-preimage}
且此集合由@prop:lrs-invertible可知是开集。集合$D(a)$构成一个基，因此$f$是连续的。

*层的映射。* 由同一命题可知，$\varphi(a)$是$X_{\varphi(a)}$上的单位。因此恰好存在一个同态
$$ A_a \to \mathcal{O}_X(X_{\varphi(a)}) , \qquad b/a^n \mapsto \varphi(b) \varphi(a)^{-n} , $$ {#eq:aff-sheaf-map}
使方形@eq:aff-square可交换。设$D(b) \subseteq D(a)$。从$A_a$到$\mathcal{O}_X(X_{\varphi(b)})$的两条路径（先限制或后限制）都是与来自$A$的同态相容的同态。这样的同态只有一个，所以它们相等。同样的论证表明，该同态只依赖于集合$D(a)$。所以同态@eq:aff-sheaf-map与限制相容。由@thm:lrs-basis的第3部分，它们唯一地延拓为环层$f^\flat : \mathcal{O}_Y \to f_\ast\mathcal{O}_X$的态射。对于$a = 1$，我们得到$f^\flat_Y = \varphi$。

*茎。* 设$x \in X$且$\mathfrak{p} = \mathfrak{p}_{f(x)} = \varphi_x^{-1}(\mathfrak{m}_x)$。由@eq:aff-sheaf-map，茎上的同态是
$$ A_{\mathfrak{p}} \to \mathcal{O}_{X,x} , \qquad b/s \mapsto \varphi_x(b) \varphi_x(s)^{-1} . $$
对于$s \notin \mathfrak{p}$，芽$\varphi_x(s)$不在$\mathfrak{m}_x$中，因此它是单位。对于$b \in \mathfrak{p}$，芽$\varphi_x(b)$在$\mathfrak{m}_x$中。所以$\mathfrak{p}A_{\mathfrak{p}}$进入$\mathfrak{m}_x$，且该同态是局部的。因此$f$是局部环空间上的态射。
:::

::: lean thm:aff-adjunction
:::

局部环用在两处。$\mathcal{O}_{X,x}$是局部环，这给出一个素理想，从而给出一个点$f(x)$。态射在茎上的局部性迫使$f(x)$就是这个点。没有第二个条件，定理不成立。

::: pitfall pit:aff-not-local (不能由同态给出的环空间的态射)
设$R$为一个离散赋值环，其分式域为$K$。空间$\operatorname{Spec} R$有极大理想的闭点$s$和一般点$\eta$，其茎分别为$R$和$K$。这是@ex:lrs-not-local中只有两个点的空间。有两个从$\operatorname{Spec} K$到$\operatorname{Spec} R$的带环空间态射，它们在全局函数上都是包含$R \to K$。一个把一般点映到$\eta$，另一个映到$s$。由@eq:aff-point-map可知，只有第一个是局部环空间态射，因为$R \to K$的核是$(0)$。
:::

双射@eq:aff-adjunction保持复合运算。对于态射$h : X' \to X$，在全局函数上满足$(f \circ h)^\flat = h^\flat \circ f^\flat$；对于同态$\psi : A' \to A$，$X \to \operatorname{Spec} A$与$\operatorname{Spec} A \to \operatorname{Spec} A'$的复合属于$\varphi \circ \psi$。因此$\Gamma$和$\operatorname{Spec}$是伴随函子。在@exr:aff-unit-counit中可找到单位和余单位。

## 对偶性

::: corollary cor:aff-duality (仿射方案与环互为对偶。)
1. 设$A$和$B$为环。局部环空间态射$\operatorname{Spec} B \to \operatorname{Spec} A$与环同态$A \to B$之间存在双射。态射$\varphi$把$\mathfrak{q}$映到$\varphi^{-1}(\mathfrak{q})$，在$D(a)$上通过$A_a \to B_{\varphi(a)}$把函数拉回，在茎上是$A_{\varphi^{-1}(\mathfrak{q})} \to B_{\mathfrak{q}}$。
2. $\operatorname{Spec}$是交换环范畴与仿射方案范畴之间的对偶等价。其逆是$X \mapsto \Gamma(X, \mathcal{O}_X)$。
:::

::: proof
1. 取$X = \operatorname{Spec} B$为@thm:aff-adjunction中的对象，并令$\Gamma(X, \mathcal{O}_X) = B$。元素$\varphi(a) \in B$在$\mathfrak{q}$处的值为$0$，当且仅当$\varphi(a) \in \mathfrak{q}$。因此@eq:aff-point-map表示$\mathfrak{p}_{f(\mathfrak{q})} = \varphi^{-1}(\mathfrak{q})$，另外两个结论是@eq:aff-sheaf-map和茎上的公式。
2. 函子$\operatorname{Spec}$把$\varphi$映为第一部分中的态射，并反转方向。由第一部分可知，它是全忠实函子。按定义，每个仿射方案都同构于某个$\operatorname{Spec} A$。所以由@thm:eqv-criterion（@def:eqv-dual），它是范畴对偶等价。对于仿射方案$X \cong \operatorname{Spec} A$，环$\Gamma(X, \mathcal{O}_X)$同构于$A$，而$f \mapsto f^\flat$是态射上的逆。
:::

::: lean cor:aff-duality
:::

::: corollary cor:aff-canonical-map (到仿射方案的典范映射)
设$X$为局部环空间，且$B = \Gamma(X, \mathcal{O}_X)$。$B$的恒等映射给出一个态射$u_X : X \to \operatorname{Spec} B$。空间$X$是仿射方案，当且仅当$u_X$是同构。此外，每个局部环空间到$\operatorname{Spec}\mathbb{Z}$恰好有一个态射，$\operatorname{Spec} 0 = \varnothing$到每个局部环空间也恰好有一个态射。
:::

::: proof
若$u_X$是同构，则按定义$X$是仿射的。反之，设$g : X \to \operatorname{Spec} A$是同构。则$\varphi = g^\flat : A \to B$是环的同构，并且它给出同构$h : \operatorname{Spec} B \to \operatorname{Spec} A$。复合$h \circ u_X$属于$\varphi$，正如$g$一样。因此$h \circ u_X = g$，并且$u_X = h^{-1} \circ g$是同构。

对每个环，从$\mathbb{Z}$到它恰好有一个同态，所以从每个局部环空间到$X \to \operatorname{Spec}\mathbb{Z}$恰好有一个态射。空空间到每个空间$Y$恰好有一个连续映射，而$f^\flat$的唯一目标是零环。
:::

::: lean cor:aff-canonical-map
:::

所以每个局部环空间都以一种方式位于$\operatorname{Spec}\mathbb{Z}$之上。点$x$映到素理想$(p)$，其中$p = \operatorname{char}\kappa(x)$；若特征为$0$，则映到$(0)$。对$\operatorname{Spec}\mathbb{Z}[x]$来说，这些就是@fig:aff-zx中的纤维。

::: example ex:aff-line-maps (映射到一条线上和一条曲线上)
设$X$为局部环空间。

1. 同态$\mathbb{Z}[t] \to B$由$t$的像决定，它可以取任意元素。所以态射$X \to \operatorname{Spec}\mathbb{Z}[t]$就是$X$上的全局函数。
2. 从$X$到$\operatorname{Spec}\mathbb{Z}[x, y]/(x^2 + y^2 - 1)$的态射是$X$上函数对$(a, b)$，满足$a^2 + b^2 = 1$。对于$X = \operatorname{Spec}\mathbb{Q}$，其中一个是$(3/5, 4/5)$。
:::

::: check chk:aff-duality
1. 从$\operatorname{Spec}\mathbb{F}_5$到$\operatorname{Spec}\mathbb{Z}[i]$有多少个态射？从$\operatorname{Spec}\mathbb{F}_3$呢？
2. 由局部环空间 $X$ 到 $\operatorname{Spec}\mathbb{Z}[t, t^{-1}]$ 的态射，可通过 $X$ 上的函数来描述。
3. 同态 $\mathbb{Z} \to \mathbb{Q}$ 给出一个态射 $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$。它的像是什么？是开集还是闭集？
4. 有没有从$\operatorname{Spec}\mathbb{F}_2$到$\operatorname{Spec}\mathbb{Q}$的态射？有没有从$\operatorname{Spec} 0$出发的态射？
:::
