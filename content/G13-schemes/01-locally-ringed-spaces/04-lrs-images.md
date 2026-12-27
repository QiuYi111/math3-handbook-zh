---
title: 沿映射平移层
---

## 直接像与逆像

设$f : X \to Y$连续。$X$上的层$\mathcal{F}$的直接像（@def:shv-images）是$Y$上的层$f_\ast \mathcal{F}$，满足
$$ (f_\ast \mathcal{F})(V) = \mathcal{F}(f^{-1}(V)) . $$
$Y$上的层$\mathcal{G}$的逆像$f^{-1}\mathcal{G}$是预层$U \mapsto \operatorname{colim}_{V \supseteq f(U)} \mathcal{G}(V)$的层化。直接像保持阿贝尔群或环的结构。逆像也保持，因为滤过余极限和层化都保持。

正像对截面容易处理，逆像对茎容易处理：由@eq:shv-inverse-stalk可知，存在一个在$\mathcal{G}$上自然的同构。
$$ (f^{-1}\mathcal{G})_x \cong \mathcal{G}_{f(x)} \quad \text{for } x \in X . $$ {#eq:lrs-pullback-stalk}
逆像在像点处带有一个茎的副本（@fig:lrs-stalks）。

::: figure fig:lrs-stalks {fig=g13-lrs-stalks width=0.9}
映射$f(x) = x^2$将直线$X$映到直线$Y$。$f^{-1}\mathcal{G}$在$x$处和$-x$处的茎是$\mathcal{G}$在$x^2$处的茎。反方向上，$f_\ast\mathcal{F}$在区间$V$上的截面是$\mathcal{F}$在$f^{-1}(V)$的两个区间上的截面。
:::

这两个函子互为伴随（@thm:shv-image-adjunction）：$Y$上的态射$\beta : \mathcal{G} \to f_\ast\mathcal{F}$等同于$X$上的态射$f^{-1}\mathcal{G} \to \mathcal{F}$。在茎上得到如下映射。设$x \in X$，并设$t \in \mathcal{G}(V)$满足$f(x) \in V$。截面$\beta(t)$属于$\mathcal{F}(f^{-1}(V))$，且$x \in f^{-1}(V)$。令
$$ \beta_x : \mathcal{G}_{f(x)} \to \mathcal{F}_x , \qquad \beta_x(t_{f(x)}) = \beta(t)_x . $$ {#eq:lrs-stalk-map}
如果两个截面在$f(x)$周围的某个开集$V'$上相等，则它们的像在$f^{-1}(V')$上相等，所以$\beta_x$是良定义的。映射$\beta_x$决定了截面$\beta(t)$的所有芽，因此决定了$\beta$。

## 直接像的例子

::: example ex:lrs-skyscraper (作为直接像的摩天大楼层)
设 $i : \{x\} \to X$ 为一点的包含映射。阿贝尔群 $A$ 是 $\{x\}$ 上的层，且若 $x \in U$ 则 $(i_\ast A)(U)$ 为 $A$，若 $x \notin U$ 则 $0$。这就是 @def:shv-skyscraper 的摩天大楼层。若 $y$ 的每个开集都包含 $x$，即若 $y$ 属于 $\{x\}$ 的闭包，则它在 $y$ 处的茎为 $A$；否则为 $0$。若 $\{x\}$ 是闭的，则茎在 $x$ 处为 $A$，在其他处为 $0$。若 $x$ 不是闭的，则此名称具有误导性：在 @ex:lrs-two-point 的空间 $\{s, \eta\}$ 上，位于 $\eta$ 的摩天大楼层在两个点处的茎均为 $A$。
:::

::: example ex:lrs-square-map (两张纸，一张纸，没有纸)
设$f : \mathbb{R} \to \mathbb{R}$，$f(x) = x^2$。我们考察$y$周围的小区间$V$上，$f_\ast\underline{\mathbb{Z}}$在$y$处的茎。

- 对于$y > 0$，$V$的原像为两个区间，因此茎是$\mathbb{Z}^2$。
- 对于$y = 0$，$(-r^2, r^2)$的原像是一段区间$(-r, r)$，所以茎是$\mathbb{Z}$。
- 对于$y < 0$，原像为空，所以茎是$0$。

$\mathbb{Z}$的副本数在$y = 0$处跃变，这里两个点合并成了一个。在@ex:lrs-parabola中，一个环在这个位置保留了$2$个。
:::

## 正合性

::: proposition prop:lrs-exact (像与正合列) {lean="none: the proof is long and is left to a later pass"}
设$f : X \to Y$连续。

1. 函子$f^{-1}$在阿贝尔群层上是正合的：它把$Y$上的层正合列映为$X$上的正合列。
2. 函子$f_\ast$是左正合的：若$0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}''$在$X$上正合，则$0 \to f_\ast\mathcal{F}' \to f_\ast\mathcal{F} \to f_\ast\mathcal{F}''$在$Y$上正合。特别地，$\Gamma(X, -)$是左正合的。
3. 如果$f$是从$X$到$Y$的一个闭子集的同胚，则$f_\ast$是精确的。$f_\ast\mathcal{F}$在$f(x)$处的茎是$\mathcal{F}_x$，在$f(X)$以外的点处是$0$。
:::

::: proof
阿贝尔群层序列正合，当且仅当它在每个茎上都正合（@thm:shv-abelian）。

1. 由@eq:lrs-pullback-stalk，$f^{-1}\mathcal{G}' \to f^{-1}\mathcal{G} \to f^{-1}\mathcal{G}''$在$x$处的茎序列$\mathcal{G}'_{f(x)} \to \mathcal{G}_{f(x)} \to \mathcal{G}''_{f(x)}$是正合的。
2. 层态射的核，其截面就是各开集上该态的核（@thm:shv-abelian）。所以$0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}''$的正合性意味着$0 \to \mathcal{F}'(U) \to \mathcal{F}(U) \to \mathcal{F}''(U)$对每个开集$U \subseteq X$都正合。集合$U = f^{-1}(V)$给出了$f_\ast$的结论。对于$\Gamma(X, -)$，设$Y$为一个点。
3. 我们可以假设 $X$ 是 $Y$ 的闭子集。如果 $y \notin X$，则 $V = Y \setminus X$ 是围绕 $y$ 的开集，且具有 $f_\ast\mathcal{F}(V) = \mathcal{F}(\varnothing) = 0$。因此在 $y$ 处的茎是 $0$。如果 $y \in X$，则在 $X$ 中围绕 $y$ 的开集是形如 $V \cap X$ 的集合，其中 $V$ 是围绕 $y$ 在 $Y$ 中的开集，以及 $f_\ast\mathcal{F}(V) = \mathcal{F}(V \cap X)$。因此茎是 $\mathcal{F}_y$。故精确序列在每一茎处仍保持精确。
:::

::: example ex:lrs-not-exact (一个不正合的直接像)
设$X = \mathbb{C} \setminus \{0\}$，且设$f$是从$X$到一个点的映射。则$f_\ast\mathcal{F}$是群$\Gamma(X, \mathcal{F})$。由@prop:shv-exponential，序列
$$ 0 \to \underline{2 \pi i \mathbb{Z}} \to C(-, \mathbb{C}) \to C(-, \mathbb{C}^\times) \to 0 $$
以映射$g \mapsto \exp \circ g$构成的序列在$X$上正合。取$f_\ast$之后，最后一个映射不再满射，因为函数$z$在$X$上没有连续对数。
:::

@exr:lrs-flasque给出了使最后一个映射保持满射的关于$\mathcal{F}'$的条件。

::: check chk:lrs-images
1. 设$j : U \to X$为开集的包含映射。$j^{-1}\mathcal{F}$的茎是什么？对于$X = \mathbb{R}$中的$U = \mathbb{R} \setminus \{0\}$，$j_\ast\underline{\mathbb{Z}}$在$0$处的茎是什么？
2. 设$f$是映射到闭点$y \in Y$的常值映射。描述$f_\ast\mathcal{F}$。
3. 为什么@prop:lrs-exact的第3部分需要闭集？看$\{\eta\}$包含于$\{s, \eta\}$以及在$s$处的茎。
:::
