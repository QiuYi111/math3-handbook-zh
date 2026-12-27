---
title: 卡西米尔元素
---

把基中的每个向量与其对偶向量相乘，再把所有乘积相加。每个模上都由此得到一个算子。

## 定义

::: definition def:ssla-casimir (卡西米尔元素)
设$L$是域$k$上的有限维李代数，配备非退化的对称不变双线性型$\beta$。设$x_1, \dots, x_d$是$L$的一组基，$y_1, \dots, y_d$是其在$\beta$下的对偶基。在$L$-模$W$上，$\beta$的**卡西米尔元素**是算子
$$ c_\beta = \sum_{i=1}^{d} (x_i)_W(y_i)_W . $$
对于在$\mathbb{C}$上的半单$L$及一个忠实模$V$，我们记$c_V$为迹形式$\beta_V$的卡西米尔元。
:::

::: lean def:ssla-casimir
:::

该算子与基无关。设$x'_i = \sum_j P_{ij}x_j$为另一组基，其对偶基为$y'_i = \sum_l R_{il}y_l$。则$\delta_{ij} = \beta(x'_i, y'_j) = \sum_l P_{il}R_{jl}$，因此$PR^T = I$，进而$P^TR = I$。所以
$$ \sum_i x'_iy'_i = \sum_{j,l}\left(\sum_i P_{ij}R_{il}\right)x_jy_l = \sum_j x_jy_j . $$
这取决于形式：对于$t \neq 0$，在$t\beta$下的对偶基是$t^{-1}y_i$，因此$c_{t\beta} = t^{-1}c_\beta$。产物$x_iy_i$是作用于$W$上的算子的乘积。它们不是括号，且$c_\beta$一般不是$L$中元素的作用。

::: algorithm alg:ssla-casimir (Casimir 元素的矩阵)
输入：模$W$上$L$的一组基的矩阵$X_1, \dots, X_d$，以及@alg:ssla-dual-basis的矩阵$Q$。输出：$c_\beta$在$W$上的矩阵。

1. 从$C = 0$开始。
2. 对每一个$i$，计算$Y = \sum_j Q_{ij}X_j$，并将$X_iY$加到$C$上。
3. 返回 $C$。
:::

```go file=examples/A9/casimir/casimir.go region=casimir
c := algebras.Zero(n, n)
for i := range w {
    y := algebras.Zero(n, n) // the matrix of y_i on w
    for j := range w {
        scaledAdd(y, w[j], q[i][j])
    }
    c = algebras.Add(c, algebras.Mul(w[i], y), 1)
}
return c
```

## 它与该作用可交换

::: proposition prop:ssla-casimir-commutes (卡西米尔元素与$L$可交换) {lean="none: Mathlib has no Casimir element of a module of a semisimple Lie algebra"}
设$L$和$\beta$如@def:ssla-casimir中所述，定义在域$k$上。则对每个$L$-模$W$和每个$x \in L$，都有$x_Wc_\beta = c_\beta x_W$。
:::

::: proof
对于算子，$[a, bc] = abc - bca = [a, b]c + b[a, c]$。设$[x, x_i] = \sum_j a_{ij}x_j$。由@lem:ssla-dual-action，得$[x, y_i] = -\sum_j a_{ji}y_j$。我们记$x$为$x_W$。然后
$$ [x, c_\beta] = \sum_i [x, x_i]y_i + \sum_i x_i[x, y_i] = \sum_{i,j} a_{ij}x_jy_i - \sum_{i,j} a_{ji}x_iy_j . $$
交换第二项中$i$和$j$的名称，它就变成了第一项。所以差为$0$。
:::

所以$c_\beta$是从$W$到$W$的$L$-模同态。它的核、像和特征子空间都是子模。

::: proposition prop:ssla-casimir-scalar (卡西米尔元素的标量) {lean="none: Mathlib has no Casimir element of a module of a semisimple Lie algebra"}
设 $L$ 是一个在 $\mathbb{C}$ 上的半单李代数，设 $V$ 是一个有限维的 $L$-模，且是忠实的。

1. $c_V$在$V$上的迹是$\dim L$。
2. 如果$V$不可约，则$c_V$在$V$上作用为标量$\dim L/\dim V$。
:::

::: proof
1. 迹是 $\sum_i \operatorname{tr}(x_iy_i) = \sum_i \beta_V(x_i, y_i) = \dim L$。
2. 设$\lambda$是$c_V$的一个特征值。其特征子空间是一个子模且不等于$0$，因此是$V$。所以$c_V = \lambda \operatorname{id}$，且由第1部分可知$\lambda \dim V = \dim L$。
:::

第2部分的证明借用了舒尔引理的思想，并需要$\mathbb{C}$中存在特征值。对任意非退化的不变$\beta$，同样的论证表明$c_\beta$在每个不可约模上都作用为标量。

## $\mathfrak{sl}_2$和$\mathfrak{sl}_3$的值

::: example ex:ssla-casimir-sl2 ($\mathfrak{sl}_2$的卡西米尔元素)
取$\mathbb{C}^2$上的形式$\operatorname{tr}(xy)$。由@ex:ssla-dual-sl2可知，其卡西米尔元素为
$$ c = ef + \tfrac12h^2 + fe, $$
即@prop:sltw-c-central的算子。在$V(m)$上，它是一个数（@prop:sltw-c-scalar）。我们在$v_0$上再求一次这个数：$efv_0 = mv_0$，$\tfrac12h^2v_0 = \tfrac12m^2v_0$，$fev_0 = 0$。所以
$$ c = \tfrac12m(m + 2) \quad \text{on } V(m) . $$
在$V(1)$上，这是$\tfrac32 = \dim L/\dim V$。基灵型是$4\operatorname{tr}(xy)$，因此其卡西米尔元素是$\tfrac14c$，在$V(m)$上的值为$\tfrac18m(m + 2)$。在伴随模$V(2)$上，它是$1$，正如@prop:ssla-casimir-scalar所述，因为此时$\dim L = \dim V$。

以$V(m)$的形式，得到$c_{V(m)} = 3/(m + 1)$。这与@eq:ssla-trace-vm一致：我们有$\tfrac12m(m + 2)$除以$\tfrac16m(m + 1)(m + 2)$。
:::

不同的$\tfrac12m(m + 2)$对应不同的$m \ge 0$（@fig:ssla-casimir-values）。因此，一个算子可以区分$\mathfrak{sl}_2$的不可约模。

::: figure fig:ssla-casimir-values {fig=a9-ssla-casimir-values width=0.85}
$\mathfrak{sl}_2$的卡西米尔元素在$V(m)$上的值，其中$m = 0, \dots, 6$。上方的点是$\mathbb{C}^2$在迹形式下的值$\tfrac12m(m + 2)$。下方的点是基灵型下的值$\tfrac18m(m + 2)$。在$V(2)$上，第一个形式的值是$4$，第二个形式的值是$1$。
:::

::: example ex:ssla-casimir-sl3 ($\mathfrak{sl}_3$的卡西米尔元素)
取$\mathbb{C}^3$上的$\operatorname{tr}(xy)$，以及@ex:ssla-dual-sl3的对偶基。在$\mathbb{C}^3$上，
$$ c = \sum_{i \neq j} E_{ij}E_{ji} + \tfrac13H_1(2H_1 + H_2) + \tfrac13H_2(H_1 + 2H_2) . $$
第一个和是$2I$，因为每个$E_{ii}$来自两个$j$。接下来两项是$\tfrac13\operatorname{diag}(2, 1, 0)$和$\tfrac13\operatorname{diag}(0, 1, 2)$，和为$\tfrac23I$。所以$c = \tfrac83I$，即$\dim L/\dim V = 8/3$。

在伴随模上，由@prop:ssla-casimir-scalar，$\kappa$的卡西米尔元素为$1$。由于$\kappa = 6\operatorname{tr}(xy)$（@prop:kill-sl-n），$\operatorname{tr}(xy)$在该处的卡西米尔元素为$6$。
:::

::: example ex:ssla-casimir-tensor ($\mathfrak{sl}_3$的张量积)
设$V = \mathbb{C}^3$的标准基为$e_1, e_2, e_3$，并沿用形式$\operatorname{tr}(xy)$。$c$在$V \otimes V$上的矩阵，特征值$\tfrac{20}{3}$出现六次，$\tfrac83$出现三次。这些特征子空间都是子模。它们分别是对称张量与斜对称张量，因为$c = \tfrac{14}{3} + 2\tau$，其中$\tau(v \otimes w) = w \otimes v$。在$V \otimes V^*$上，特征值$6$出现八次，$0$出现一次。这些特征子空间是$\mathfrak{gl}(V) \cong V \otimes V^*$的子模$\mathfrak{sl}_3$和$\mathbb{C}\operatorname{id}$。程序包`examples/A9/casimir`可计算这些数。
:::

因此，卡西米尔元素能把取值不同的不可约子模区分开。下一节将用到这一点。

::: check chk:ssla-casimir
1. 对于哪些$V(m)$，$\mathfrak{sl}_2$的基灵型的卡西米尔元素等于$3$？
2. 设$W$是平凡的$L$-模。$c_\beta$在$W$上是什么？
3. 不使用该命题，计算$ef + \tfrac12h^2 + fe$在$v_m \in V(m)$上的作用，并加以比较。
:::
