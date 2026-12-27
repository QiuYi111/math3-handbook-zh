---
title: 迹形式与不变性
---

本节中$k$是任意域。李代数$L$上的模$V$由一个同态$\rho \colon L \to \mathfrak{gl}(V)$给出，并用$x_V$表示映射$\rho(x)$。

## 一个模的迹形式

::: definition def:kill-trace-form (迹形式)
设$V$是李代数$L$上的一个模。$V$的**迹形式**是$L$上的双线性型（@def:form-bilinear），满足
$$ \beta_V(x, y) = \operatorname{tr}(x_V y_V) . $$
:::

::: lean def:kill-trace-form
:::

它是对称的，因为$\operatorname{tr}(ab) = \operatorname{tr}(ba)$。对于矩阵代数$L \subseteq \mathfrak{gl}_n$及其自然模$k^n$，它就是$\operatorname{tr}(xy)$。

::: definition def:kill-killing-form (Killing 形式)
李代数$L$的**Killing 形式**是伴随模的迹形式：
$$ \kappa(x, y) = \operatorname{tr}(\operatorname{ad} x \operatorname{ad} y) \qquad (x, y \in L) . $$
当涉及多个李代数时，我们写作$\kappa_L$。
:::

::: lean def:kill-killing-form
:::

## 不变性

::: definition def:kill-invariant (不变双线性型)
李代数$L$上的双线性型$(\ ,\ )$称为**不变双线性型**，当
$$ ([x, y], z) = (x, [y, z]) \qquad \text{for all } x, y, z \in L . $$
:::

::: lean def:kill-invariant
:::

在左边写上$[x, y] = -[y, x]$。然后规则变为
$$ (\operatorname{ad} y \, x, z) + (x, \operatorname{ad} y \, z) = 0 . $$ {#eq:kill-skew}
所以，当每个映射$\operatorname{ad} y$对该形式都是反对称时，该形式恰好是不变的。在$\mathbb{R}^3$上取叉积时，点积是不变的：规则是$(u \times v) \cdot w = u \cdot (v \times w)$，而两边都是$u$、$v$、$w$的行列式。

::: proposition prop:kill-invariant (迹形式是不变的)
对$L$上的每一个模$V$，迹形式$\beta_V$都是对称的不变双线性型。特别地，Killing 形式是不变的。
:::

::: proof
写出$a = x_V$、$b = y_V$和$c = z_V$。由于$\rho$是同态，因此$[x, y]_V = ab - ba$和$[y, z]_V = bc - cb$。所以
$$ \beta_V([x, y], z) = \operatorname{tr}(abc) - \operatorname{tr}(bac), \qquad \beta_V(x, [y, z]) = \operatorname{tr}(abc) - \operatorname{tr}(acb) . $$
把因子$b$从$bac$的前面移到末尾：$\operatorname{tr}(bac) = \operatorname{tr}(acb)$。所以两边相等。对称性已在上面证明。
:::

::: lean prop:kill-invariant
:::

不变性不用迹就能求出$\kappa$的值。在特征为$0$的$\mathfrak{sl}_2$上，由@eq:kill-skew取$y = h$可得$4\kappa(e, e) = 0$。又有$\kappa(h, h) = \kappa([e, f], h) = \kappa(e, [f, h]) = 2\kappa(e, f)$。@exr:kill-invariant就是用这种方法找出$\mathfrak{sl}_2$上的所有不变形式。

## 理想的正交空间

设$(\ ,\ )$是定义在$L$上的对称双线性形式。对于$L$的子空间$U$，我们记
$$ U^{\perp} = \{x \in L : (x, u) = 0 \text{ for all } u \in U\} . $$
它是一个子空间，而$L^{\perp}$是该形式的根。对$\kappa$，用$\operatorname{rad} \kappa$表示$L^{\perp}$。要把它和$\operatorname{Rad} L$（最大的可解理想）区分开。

::: proposition prop:kill-perp-ideal (理想的正交空间)
设$(\ ,\ )$是$L$上的对称不变双线性型，$I$是$L$的理想。那么$I^{\perp}$是$L$的理想。特别地，该形式的根是一个理想。
:::

::: proof
设$x \in I^{\perp}$、$y \in L$、$u \in I$。则$([x, y], u) = (x, [y, u]) = 0$，因为$[y, u] \in I$。所以$[x, y] \in I^{\perp}$。取$I = L$时，这就是关于根的断言。
:::

::: lean prop:kill-perp-ideal
:::

一个理想可以与它自己的正交空间相交：对于$\mathfrak{b}_2$上的$\kappa$，理想$I = \operatorname{rad} \kappa$满足$I^{\perp} = \mathfrak{b}_2$。@fig:kill-perp给出了$\mathfrak{gl}_2$的一个与它的正交空间不相交的理想。

::: figure fig:kill-perp {fig=a9-kill-perp width=0.5}
不变形式$\operatorname{tr}(xy)$定义在$\mathfrak{gl}_2$上$\mathbb{R}$上的对角矩阵$\operatorname{diag}(a, b)$上，画成坐标为$a$和$b$的平面。直线$a = b$是理想$\mathbb{R}I$。直线$a + b = 0$是$(\mathbb{R}I)^{\perp} = \mathfrak{sl}_2$的对角部分，它包含$h$。标出的点是$I$和$h$。
:::

## 限制到理想上

::: proposition prop:kill-ideal-restriction (理想的 Killing 形式)
设$I$是$L$的理想。那么对所有$x, y \in I$都有$\kappa_I(x, y) = \kappa_L(x, y)$。
:::

::: proof
取$I$的一个基，并把它扩充为$L$的基。对$x, y \in I$，映射$\varphi = \operatorname{ad}_L x \operatorname{ad}_L y$把$L$映入$I$，因为$[x, L] \subseteq I$。所以$\varphi$的矩阵在$I$的那些行下面全是零行，它的迹等于限制映射$\varphi|_I$的迹。该限制是$\operatorname{ad}_I x \operatorname{ad}_I y$，其迹为$\kappa_I(x, y)$。
:::

::: lean prop:kill-ideal-restriction
:::

::: pitfall
该命题对不是理想的子代数不成立。在$\mathfrak{sl}_2$中，令$B$是$h$和$e$张成的空间。在$B$上，映射$\operatorname{ad} h$的特征值是$0$和$2$，所以$\kappa_B(h, h) = 4$。但在$\mathfrak{sl}_2$上，$\kappa(h, h) = 8$，因为$f$多出了一个特征值$-2$。
:::

::: check chk:kill-trace-forms
1. 设$V$是维度为$1$的$L$-模。证明当其两个分量之一属于$[L, L]$时，$\beta_V$为零。
2. 证明中心$Z(L)$位于$\operatorname{rad} \kappa$内。
3. 是否每个包含$[L, L]$的子空间都是理想？请用这一点给出$\mathfrak{b}_2$的一个维数为$2$、且不同于$\operatorname{rad} \kappa$的理想。
:::
