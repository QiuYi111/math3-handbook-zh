---
title: 答案与解法
---

## 自我检测

::: answer chk:rlr-opening
1. 两者皆是。令 $u = x - 4$、 $v = y - 8$，方程 $(8 + v)^2 = (4 + u)^3$ 就变成 $v(16 + v) = u(48 + 12u + u^2)$。由于 $16$ 和 $48$ 在 $\mathbb{Q}$ 中都不是 $0$，两个括号在该点都是单位。所以 $u$ 和 $v$ 互为倍数。
2. 二。方程 $xy = 0$ 没有一次项，因此它不给出 $x$ 与 $y$ 模 $\mathfrak{m}^2$ 的关系。
3. 元素 $x - 1$。在特征为 $3$ 的情况下，方程为 $v(2 + v) = u^3$，且 $2 + v$ 是一个单位。因此 $v = y - 1$ 是 $u$ 的倍数。事实上 $v \in \mathfrak{m}^2$，所以 $v$ 不能生成 $\mathfrak{m}$。
:::

::: answer chk:rlr-cotangent
1. $p$ 的类是 $\mathbb{F}_p$ 上的一组基。由于 $p(p + 1) = p + p^2$，它的类具有坐标 $1$。
2. 它是 $1$。线性部分分别是 $x$ 和 $0$，所以 $r = 1$，且 $\operatorname{edim} = 2 - 1$。这个环是 $k[y]/(y^3)$，其中 $x = -y^2$。
3. 这些域。若$\mathfrak{m} = \mathfrak{m}^2$，则由纳卡亚马引理可知$\mathfrak{m} = 0$，因为$\mathfrak{m}$是有限生成的。
:::

::: answer chk:rlr-regular
1. $\mathbb{Z}/p^2$ 不是：它的维数是 $0$，其极大理想 $(p)$ 不是 $0$。$\mathbb{Z}/p$ 是域，所以它是正则的。
2. 多项式 $x^2 - 2$ 和 $y - x$。由它们生成的商环是 $\mathbb{Q}[x]/(x^2 - 2) \cong \mathbb{Q}(\sqrt 2)$。
3. 对所有 $n \ge 1$ 成立。环 $k[x, y]/(y - x^n)$ 同构于 $k[x]$，它在 $(x)$ 处的局部化是一个离散赋值环。
:::

::: answer chk:rlr-domain
1. 条件 $x \notin \mathfrak{m}^2$ 给出 $\operatorname{edim} B = d - 1$。条件 $x \notin \mathfrak{p}$ 用了两次。对满足 $\dim A/\mathfrak{p} = d$ 的素理想 $\mathfrak{p}$，它给出 $\dim B = d - 1$。最后，它由 $xb \in \mathfrak{p}$ 得到 $b \in \mathfrak{p}$。
2. 幂零元 $x$ 属于每一个素理想。所以维数等于 $k[y]_{(y)}$ 的维数，即 $1$。这些方程没有线性部分，所以 $\operatorname{edim} A = 2$。由线性部分可知，$x$ 的类不是 $0$，并且 $x^2 = 0$。所以 $A$ 不是整环。
3. 不对。理想$(xz, yz)$是$(z) \cap (x, y)$，所以经过原点有两个极小素理想。该环不是整环。
:::

::: answer chk:rlr-graded
1. 它是 $\binom{2 + 2}{2} = 6$，即三个变量中次数为 $2$ 的单项式个数。
2. 当 $c \ne 0$ 时，最低次齐次部分是 $x$ 的倍数，分次环是 $k[x, y]/(x) \cong k[y]$。当 $c = 0$ 时，最低次齐次部分是 $y^2$，且 $k[x, y]/(y^2)$ 不是整环。
3. 不对。维数为 $1$ 的正则局部环，这两个数都是 $1$。
:::

::: answer chk:rlr-parameters
1. 前两个。$x + y$ 和 $x - y$ 的类线性无关，因为 $2 \ne 0$。$x + y^2$ 的类与 $x$ 的类相同。$xy$ 的类是 $0$，所以第三对不成立。
2. 元素 $p$ 和 $x$ 构成正则参数系。$x^2 - p$ 的类是 $-\bar p \ne 0$，所以第一个环对每个 $p$ 都是正则的。元素 $x^2 - p^2$ 非零且属于 $\mathfrak{m}^2$，所以第二个环对任何 $p$ 都不是正则的。
3. $0 \subset (p) \subset (p, x)$，商分别为$\mathbb{Z}[x]_{(p, x)}$、$\mathbb{F}_p[x]_{(x)}$和$\mathbb{F}_p$。
:::

::: answer chk:rlr-jacobian
1. 只有原点。在特征 $2$ 下，雅可比矩阵的一行是 $J = (y, x, 0)$。当 $x = y = 0$ 时它为零，此时 $z = 0$。
2. $J = (2x, 2y)$。在特征 $2$ 下，处处都是 $0$。此时 $x^2 + y^2 - 1 = (x + y + 1)^2$，所以这个多项式不生成 $I(X) = (x + y + 1)$。定理要求的是 $I(X)$ 的生成元。
3. 秩只能是 $0$、$1$ 和 $2$，因为秩至多为 $n - d = 2$。值 $3$ 不可能。对于曲线 $\{(t^3, t^4, t^5)\}$，其中 $I(X) = (xz - y^2, x^3 - yz, z^2 - x^2y)$，秩在原点为 $0$，在其他点为 $2$。
:::

::: answer chk:rlr-regular-rings
1. $\mathbb{Z}/6 \cong \mathbb{F}_2 \times \mathbb{F}_3$ 是正则的，因为它的局部化分别是域 $\mathbb{F}_2$ 和 $\mathbb{F}_3$。$\mathbb{Z}/4$ 是维数为 $0$ 的非域局部环。它在 $(2)$ 处的局部化就是它自己，且它不是正则的。
2. 第二种情况。$\mathfrak{q}$ 在 $\mathbb{F}_p[x]$ 中的像是 $(x^2 + 1) \ne 0$。该局部化是维数为 $2$ 的正则环。
3. 商环$B = A/(x)$是一个离散赋值环，因此$\mathfrak{p}$在$B$中的像是一个主理想。
:::

## 习题

::: solution exr:rlr-cusp
这里$A$是$k[x, y]/(y^2 - x^3)$在$(x, y)$处的局部化。$A$除以$\mathfrak{m}^2 = (x^2, xy, y^2)$得到$k[x, y]/(x^2, xy, y^2, y^2 - x^3)$。最后一个生成元位于$(x^2, y^2)$，因此它没有影响。商环的基是$1, x, y$。其极大理想$\mathfrak{m}/\mathfrak{m}^2$的基是$x, y$，所以$\operatorname{edim} A = 2$。

多项式 $y^2 - x^3$ 不可约：它作为 $y$ 上的多项式是首一的，次数为 $2$，且 $x^3$ 不是 $k(x)$ 中的平方。所以 $A$ 是整环，$0 \subset \mathfrak{m}$ 是长度为 $1$ 的素理想链。由克鲁尔高度定理，$\mathfrak{m}$ 在 $k[x, y]$ 中的高度至多为 $2$。若 $A$ 中有长度为 $2$ 的链，就会在 $k[x, y]_{(x, y)}$ 中得到长度为 $3$ 的素理想链，它从 $0$ 开始，接着是 $(y^2 - x^3)$。所以 $\dim A = 1$。
:::

::: solution exr:rlr-dvr-examples
这两个环都是局部主理想整环，且都不是域。$\mathbb{Z}_{(p)}$ 的极大理想是 $(p)$，$k[[x]]$ 的极大理想是 $(x)$。非零理想都是极大理想的幂，所以素理想是 $0$ 和 $\mathfrak{m}$，维数为 $1$。极大理想由一个元素生成，且它不是 $0$，所以也有 $\operatorname{edim} = 1$。

正则参数系就是一个生成 $\mathfrak{m}$ 的元素，例如 $\mathbb{Z}_{(p)}$ 中的 $p$ 和 $p(p + 1)$，其中 $p + 1$ 是单位。在 $k[[x]]$ 中取 $x$ 和 $x + x^2 = x(1 + x)$。
:::

::: solution exr:rlr-cone-vertex
在原点处，$xz - y^2$ 的线性部分是 $0$。因此由 @lem:rlr-linear，$r = 0$，且 $\operatorname{edim} = 3$。维数为 $2$，因为 $xz - y^2$ 是维数为 $3$ 的整环 $k[x, y, z]_{(x, y, z)}$ 中的非零元（@prop:hsam-hypersurface）。

在 $(1, 1, 1)$ 处令 $x = 1 + u$，$y = 1 + v$，$z = 1 + w$。那么
$$ xz - y^2 = u + w - 2v + uw - v^2 . $$
线性部分$u - 2v + w$在任一特征下均不$0$。因此$\operatorname{edim} = 3 - 1 = 2$。维数再次为$2$，该环是正则的。
:::

::: solution exr:rlr-table
对于$\mathbb{Z}/8$，极大理想是$(2)$，且它是唯一的素理想。所以$\dim = 0$。空间$(2)/(4)$有两个元素，且$\operatorname{edim} = 1$。该环不是正则的。

在 $(0, 0)$ 处，两坐标轴有 $\operatorname{edim} = 2$，因为 $xy$ 没有线性部分。该局部环的素理想是 $(x)$、$(y)$ 和 $(x, y)$，所以 $\dim = 1$。它不是正则的。在 $(1, 0)$ 处，元素 $x$ 是单位，所以由 $xy = 0$ 得 $y = 0$。该局部环是 $k[x]_{(x - 1)}$，是离散赋值环，且 $\dim = \operatorname{edim} = 1$。它是正则的。

对 $k[x, y]/(x^2, xy)$，在原点处的线性部分是 $0$ 和 $\operatorname{edim} = 2$。元素 $x$ 是幂零元，所以素理想就是 $k[y]_{(y)}$ 的素理想，且 $\dim = 1$。它不是正则的。
:::

::: solution exr:rlr-polynomial-local
1. 域 $K_1 = \mathbb{Q}[x]/(x^2 - 2)$ 就是 $\mathbb{Q}(\sqrt 2)$，所以 $h_1 = x^2 - 2$。多项式 $y^2 - 3$ 在 $\mathbb{Q}(\sqrt 2)$ 上不可约：若 $(a + b\sqrt 2)^2 = 3$ 且 $a, b \in \mathbb{Q}$，则 $ab = 0$，于是 $a^2 = 3$ 或 $2b^2 = 3$，这在 $\mathbb{Q}$ 中都不可能。所以 $h_2 = y^2 - 3$，且 $K_2 = \mathbb{Q}(\sqrt 2, \sqrt 3)$。由于 $\sqrt 6 = \sqrt 2\sqrt 3$ 属于 $K_2$，$\mathfrak{n}$ 在 $K_2[z]$ 中的像是 $(z - \sqrt 6)$。它提升为 $h_3 = z - xy$，且 $K_3 = K_2$。所以 $\mathfrak{n} = (x^2 - 2, y^2 - 3, z - xy)$。
2. $P_i$ 模 $\mathfrak{n}_{i-1}P_i$ 的商是 $K_{i-1}[x_i]$，它到 $K_i$ 的映射的核是 $\mathfrak{n}_i$ 的像。这就是在 $x_i$ 的类 $\alpha_i$ 处对多项式求值。它的核不是 $0$，因为它是 $K_{i-1}[x_i]$ 的一个极大理想，而该环不是域。由定义，首一生成元就是 $\alpha_i$ 在 $K_{i-1}$ 上的最小多项式。
3. $K_i = K_{i-1}(\alpha_i)$ 的次数是这个最小多项式在 $K_{i-1}$ 上的次数。在塔结构 $k = K_0 \subseteq K_1 \subseteq \dots \subseteq K_n = P/\mathfrak{n}$ 中，次数相乘。在第一部分中，乘积是 $2 \cdot 2 \cdot 1 = 4$。
:::

::: solution exr:rlr-dimension-one
1. 设 $a \ne 0$。由 @thm:acmp-krull-intersection 知 $\bigcap_n (\pi^n) = 0$。因此存在最大的 $r$，满足 $a \in (\pi^r)$。记 $a = u\pi^r$。若 $u \in \mathfrak{m}$，则 $a \in (\pi^{r+1})$，这与事实不符。所以 $u$ 是单位。
2. 由第1部分可知，非零理想 $I$ 由 $\pi^r$ 生成，其中 $r$ 是其元素中最小的。因此这些理想是 $(\pi^r)$，对应 $0 \le r \le n$。它们互不相同：若 $(\pi^r) = (\pi^{r+1})$ 且 $r < n$，则 $\pi^r = c\pi^{r+1}$ 且 $\pi^r(1 - c\pi) = 0$。第二个因子是单位，故 $\pi^r = 0$，这不成立。素理想包含幂零元 $\pi$，所以 $\mathfrak{m}$ 是唯一的素理想，且 $\dim A = 0$。$n + 1$ 个理想的链无法细化，故 $\ell(A) = n$。例子有 $k[x]/(x^n)$ 和 $\mathbb{Z}/p^n$。
3. 设 $A$ 是一个维数为 $1$ 的诺特局部环。若它是正则的，则由 @thm:rlr-domain 可知它是整环，且 $\mathfrak{m}$ 是主理想，因为 $\operatorname{edim} A = 1$。由 @thm:dede-dvr 知它是离散赋值环（DVR）。@thm:rlr-domain 的证明不依赖于 @prop:rlr-dimension-one，因此论证不是循环的。反之，DVR 的最大理想是主理想，所以 $\operatorname{edim} A \le 1$，且 $A$ 是正则的。
:::

::: solution exr:rlr-quotient
1. $x + yz$ 和 $y$ 的类是 $\bar x$ 和 $\bar y$。它们线性无关，因此第一个环是维数为 $1$ 的正则环。$z - xy$ 的类是 $\bar z \ne 0$，所以第二个环是维数为 $2$ 的正则环。第三个环是平面 $z = 0$ 中坐标轴 $xy = 0$ 的局部环。它不是整环，因此不是正则环。$x - y^2$ 和 $x + y^2$ 的类都是 $\bar x$。由于 $2 \ne 0$，理想为 $(x, y^2)$。如果最后一个环是正则的，由 @lem:rlr-cut 可知其维数为 $\operatorname{edim} = 3 - 1 = 2$。但 $y$ 在其中是幂零元，且不是 $0$，因此它不是整环，也不是正则环。
2. 由 @prop:rlr-quotient 的第1部分可知，环 $B/(x_1, \dots, x_i)$ 是正则环，所以由 @thm:rlr-domain 知它是整环，且 $\mathfrak{p}_i = (x_1, \dots, x_i)$ 是素理想。根据克鲁尔高度定理（@thm:kpit-height），其高度至多为 $i$。素理想 $\mathfrak{p}_0 \subset \dots \subset \mathfrak{p}_i$ 互不相同，因为 $\bar x_j$ 不在它前面那些类的线性组合中。所以其高度至少为 $i$。
3. 设 $V = \mathfrak{m}/\mathfrak{m}^2$，并设 $W_I$ 和 $W_J$ 分别为 $I$ 和 $J$ 的像。由 @lem:rlr-cut 知 $a = d - \dim W_I$ 和 $b = d - \dim W_J$。由 $I + J = \mathfrak{m}$ 得 $W_I + W_J = V$，所以 $\dim W_I + \dim W_J \ge d$。因此 $a + b = 2d - \dim W_I - \dim W_J \le d$。
:::

::: solution exr:rlr-node
矩阵是行$J = (-2x - 3x^2, \; 2y)$。

*特征 $2$。* 这里 $J = (x^2, 0)$，因为 $-3 = 1$。当 $x = 0$ 时它为零，此时由 $f = 0$ 得 $y = 0$。

*特征 $3$。* 这里 $J = (-2x, 2y)$，它只在 $x = y = 0$ 时为零。

*其他特征。* 需要 $y = 0$ 且 $x(2 + 3x) = 0$，所以 $x = 0$ 或 $x = -2/3$。在 $(-2/3, 0)$ 处，
$$ f = -x^2(1 + x) = -\frac{4}{9} \cdot \frac{1}{3} = -\frac{4}{27} \ne 0 . $$
所以这个点不在曲线上。

在每一种特征下，秩只在原点处为 $0$。多项式 $f$ 不可约，因为 $x^2(1 + x)$ 在 $k(x)$ 中不是平方。所以原点是唯一的奇点。

在$(3, 6)$中，我们有$36 = 9 + 27$和$J = (-33, 12)$。切线是$-33(x - 3) + 12(y - 6) = 0$，或$y - 6 = \frac{11}{4}(x - 3)$。
:::

::: solution exr:rlr-twisted-cubic
1. 设 $\theta : k[x, y, z] \to k[t]$ 把 $x, y, z$ 映到 $t, t^2, t^3$。模 $(y - x^2, z - x^3)$，每个多项式都同余于一个多项式 $g(x)$；而 $\theta(g(x)) = g(t)$ 为 $0$ 仅当 $g = 0$ 时成立。所以核是 $(y - x^2, z - x^3)$。多项式 $f$ 在 $X$ 上为零，当且仅当 $\theta(f)(t) = 0$ 对所有 $t \in k$ 成立。因为 $k$ 是无限的，这说明 $\theta(f) = 0$。所以 $I(X)$ 是核。映射 $\theta$ 是满射，所以 $k[X] \cong k[t]$。$X$ 的局部环是环 $k[t]_{(t - c)}$，它们是 DVR，因此是正则的。
2. 矩阵的第二行是 $2(z - x^3)$ 倍的 $z - x^3$ 的梯度，它等于 $0$ 在 $X$ 上。第一行是 $(-2x, 1, 0)$。所以秩处处为 $1$，小于 $n - d = 2$。这并不矛盾，因为 $z - x^3 \in I(X)$ 不在理想 $(y - x^2, (z - x^3)^2)$ 中。模 $y - x^2$，该理想在 $k[x, z]$ 中为 $((z - x^3)^2)$，且不包含 $z - x^3$。所以这两个多项式不生成 $I(X)$。
:::

::: solution exr:rlr-sqrt3
填入$\alpha = 1 + \sqrt{-3}$。

1. $A$ 的每个元素都可写成 $a + b\alpha$，其中 $a, b \in \mathbb{Z}$，且 $\alpha^2 = -2 + 2\sqrt{-3} = 2\alpha - 4$。所以 $A \cong \mathbb{Z}[X]/(X^2 - 2X + 4)$，且 $A/\mathfrak{p} \cong \mathbb{F}_2[X]/(X, X^2) = \mathbb{F}_2$。又因 $\alpha^2 = 2\alpha - 4$，有 $\mathfrak{p}^2 = (4, 2\alpha, \alpha^2) = (4, 2\alpha)$。这就是 $2(2, \alpha) = 2\mathfrak{p}$。
2. 作为群，$\mathfrak{p} = \mathbb{Z} \cdot 2 + \mathbb{Z}\alpha$：该群对乘以 $\alpha$ 封闭，因为 $2\alpha$ 和 $\alpha^2 = 2\alpha - 4$ 都在其中。所以 $\mathfrak{p} \cong \mathbb{Z}^2$，且 $\mathfrak{p}/2\mathfrak{p}$ 有 $4$ 个元素。它是 $\mathbb{F}_2$ 上的向量空间，维数为 $2$。$\mathfrak{p}$ 外的元素在其上的作用相当于单位，所以它在局部化下不变，且 $\operatorname{edim} A_{\mathfrak{p}} = 2$。环 $A$ 在 $\mathbb{Z}$ 上整，所以其维数为 $1$（@cor:intx-dimension）。由于 $A$ 是整环且 $\mathfrak{p} \ne 0$，有 $\dim A_{\mathfrak{p}} = 1$。
3. 设 $\beta = 1 + \sqrt{-5}$。则 $\beta^2 = -4 + 2\sqrt{-5} = 2\beta - 6$。所以 $\mathfrak{q}^2 = (4, 2\beta, 2\beta - 6) = (4, 6, 2\beta) = (2)$，因为 $6 - 4 = 2$。按第1部分，商模 $\mathfrak{q}$ 是 $\mathbb{F}_2$。作为群，$\mathfrak{q} = \mathbb{Z} \cdot 2 + \mathbb{Z}\beta$ 在环中的指数是 $2$，而 $(2)$ 的指数是 $4$。所以 $\mathfrak{q}/\mathfrak{q}^2$ 有 $2$ 个元素，嵌入维数是 $1$。维数也是 $1$，且局部化是正则的。
:::

::: solution exr:rlr-domain
1. 由 @thm:acmp-krull-intersection 知 $\bigcap_r \mathfrak{m}^r = 0$。所以 $a \ne 0$ 不在所有 $\mathfrak{m}^r$ 中，于是存在最大的 $r$ 满足 $a \in \mathfrak{m}^r$。首项形式 $a^*$ 不是 $0$。
2. 设$a, b \in A$非零，其首项形式为$a^*$，次数为$r$，及$b^*$，次数为$s$。乘积$a^*b^*$在$G$中是$ab$在$\mathfrak{m}^{r+s}/\mathfrak{m}^{r+s+1}$中的类。若$G$是整环，则此类不是$0$。因此$ab \notin \mathfrak{m}^{r+s+1}$，且$ab \ne 0$。对于正规局部环$G \cong k[X_1, \dots, X_d]$由@thm:rlr-graded给出，且这是一个整环。@thm:rlr-graded的证明不依赖于@thm:rlr-domain，因此该论证不是循环的。
3. 原点处尖点的局部环是整环，因为 $y^2 - x^3$ 不可约。$y^2 - x^3$ 的最低次形式是 $y^2$。所以由 @lem:hsam-lowest-form 得 $G \cong k[x, y]/(y^2)$，而这里 $y \ne 0$ 且 $y^2 = 0$。
:::

::: solution exr:rlr-graded
1. $\varphi$ 的核包含 $gS$。$gS$ 中次数为 $i$ 的部分是 $g$ 倍的次数为 $i - s$ 的形式，维数是 $\binom{i-s+d-1}{d-1}$（当 $i \ge s$ 时），而 $0$（当 $i < s$ 时）。映射 $\varphi$ 是满射，所以 $\mathfrak{m}^i/\mathfrak{m}^{i+1}$ 的维数至多为 $\binom{i+d-1}{d-1}$ 减去这个数。$\binom{i+d-1}{d-1}$ 对 $0 \le i < n$ 求和得 $\binom{n+d-1}{d}$，第二项对 $s \le i < n$ 求和得 $\binom{n-s+d-1}{d}$。这两者相等，即 @eq:rlr-too-small。取 $q(n) = \binom{n+d-1}{d}$，这是首项为 $n^d/d!$ 的多项式。在 $q(n) - q(n - s)$ 中，$n^d$ 次幂相互抵消，剩下的部分首项为
$$ \frac{s\, n^{d-1}}{(d-1)!} . $$
2. 设 $\bar F \in S$ 为 $F$ 的系数模 $\mathfrak{m}$ 所得的形式，次数为 $s$ 或 $0$。则 $\varphi(\bar F)$ 是 $F(x_1, \dots, x_d) = 0$ 在 $\mathfrak{m}^s/\mathfrak{m}^{s+1}$ 中的类，所以它是 $0$。环 $A$ 是正则的，因为其维数为 $d$，且 $\mathfrak{m}$ 有 $d$ 个生成元。所以由 @thm:rlr-graded 知 $\varphi$ 是单射，且 $\bar F = 0$。
3. 由@prop:rlr-quotient可知，$A/(x_1)$是维数为$1$的正则域，因此它是由@thm:rlr-domain构成的区域，其中$x_2$的类不是$0$。由$bx_2 = ax_1$可得$bx_2 = 0$在$A/(x_1)$中成立，故存在$c \in A$使得$b = cx_1$成立。然后有$x_1(a - cx_2) = 0$。由于$A$是区域且$x_1 \ne 0$，故有$a = cx_2$。这加强了第2部分的内容，该部分仅说明$a, b \in \mathfrak{m}$。
:::

::: solution exr:rlr-completion
设 $\hat{\mathfrak{m}} = \mathfrak{m}\hat A$。环 $\hat A$ 包含 $K$ 的像，且 $K \to \hat A/\hat{\mathfrak{m}} = k$ 是同构。

1. 把级数 $F$ 写成 $\sum_j F_j$，其中 $F_j$ 是 $K$ 上次数为 $j$ 的形式。则 $F_j(x) = F_j(x_1, \dots, x_d) \in \hat{\mathfrak{m}}^j$。所以部分和构成柯西序列，在完备环 $\hat A$ 中有极限 $\psi(F)$。和与积中次数小于 $r$ 的项，只依赖于因子中次数小于 $r$ 的项。所以 $\psi$ 模每个 $\hat{\mathfrak{m}}^r$ 与和、积相容，且这些幂的交为 $0$。因此 $\psi$ 是同态。
2. 设 $b \in \hat A$。我们找到形式 $F_0, F_1, \dots$，使对所有 $r$ 有 $b - \sum_{j<r} F_j(x) \in \hat{\mathfrak{m}}^r$。对于 $r = 0$，无需证明。已知 $j < r$ 的形式，称其差为 $c \in \hat{\mathfrak{m}}^r$。理想 $\hat{\mathfrak{m}}^r$ 由 $x_i$ 中次数为 $r$ 的单项式生成，因此 $c$ 是这些单项式的线性组合，系数在 $\hat A$ 中。每个系数是 $K$ 中的元素加上 $\hat{\mathfrak{m}}$ 中的元素。$K$ 中的元素给出形式 $F_r$，且 $c - F_r(x) \in \hat{\mathfrak{m}}^{r+1}$。现在 $\psi(\sum_j F_j) = b$。
3. 设 $F \ne 0$，其最低次形式为 $F_s \ne 0$。则 $\psi(F)$ 模 $\hat{\mathfrak{m}}^{s+1}$ 同余于 $F_s(x)$。由 @prop:rlr-completion，$\hat A$ 关于正则参数系 $x_1, \dots, x_d$ 是正则的。由 @thm:rlr-graded，$F_s(x)$ 在 $\hat{\mathfrak{m}}^s/\hat{\mathfrak{m}}^{s+1}$ 中的类不是 $0$。所以 $\psi(F) \ne 0$。从而 $\hat A \cong K[[X_1, \dots, X_d]]$。$A \to \hat A$ 的核是 $\bigcap_r \mathfrak{m}^r = 0$，因此 $A$ 嵌入这个环。
4. 这个方程是 $x^2 + y^2 - 2y = 0$，即 $y = \frac12(x^2 + y^2)$。它的线性部分是 $-2y$，所以 $x$ 是正则参数系，而 $y$ 是关于 $x$ 的级数。因为 $y \in (x^2)$，有 $y^2 \in (x^4)$。所以 $y = \frac12 x^2$ 在阶数为 $4$ 的项以内成立，而阶数为 $3$ 的项是 $0$。
:::

::: solution exr:rlr-hypersurface
1. 由零点定理，$I(X)$ 是 $(f)$ 的根理想，且 $(f)$ 是素理想，因为 $P$ 是唯一分解整环。所以 $I(X) = (f)$。令 $a \in X$。由 @prop:rlr-polynomial-local，环 $P_{\mathfrak{m}_a}$ 是维数为 $n$ 的正则环，所以它是整环。由 @prop:hsam-hypersurface，$\dim (P/(f))_{\mathfrak{m}_a} = n - 1$；由同一个命题在所有点上成立，得 $\dim k[X] = n - 1$。由 @cor:rlr-hypersurface，$X$ 在 $a$ 处的局部环正则，当且仅当 $f \notin \mathfrak{m}_a^2P_{\mathfrak{m}_a}$。理想 $\mathfrak{m}_a^2$ 是 $y_j = x_j - a_j$ 中不含次数为 $0$ 和 $1$ 的项的多项式构成的集合。$P$ 中 $\mathfrak{m}_a^2P_{\mathfrak{m}_a}$ 的元素属于 $\mathfrak{m}_a^2$，因为 $P/\mathfrak{m}_a^2$ 是局部环，且 $\mathfrak{m}_a$ 之外的元素已经是单位。由 @eq:rlr-taylor，$f \notin \mathfrak{m}_a^2$ 说明某个 $(\partial f/\partial x_j)(a)$ 不是 $0$，所以 $\operatorname{rank} J(a) = 1 = n - d$。现在令 $f_1, \dots, f_m$ 为 $(f)$ 的任意一组生成元。写出 $f_i = g_if$ 和 $f = \sum_i h_if_i$。则 $\sum_i h_ig_i = 1$，所以存在 $g_i(a) \ne 0$。因为 $f(a) = 0$，由乘积法则，它们矩阵的第 $i$ 行是 $f$ 的行的 $g_i(a)$ 倍。因此两个矩阵在 $a$ 处的秩相同。
2. 然后 $\partial f/\partial x_j \in I(X) = (f)$。如果它不是 $0$，则在 $x_j$中的次数小于 $f$，但 $f$的非零倍数在 $x_j$中的次数至少为 $f$。所以 $\partial f/\partial x_j = 0$。
3. 设 $\operatorname{char} k = 0$。若所有导数都是 $0$，则 $f$ 中不出现任何变量，所以 $f$ 是常数，但这是错的。因此 $\operatorname{char} k = p > 0$，且 $f$ 中每个变量的每个指数都是 $p$ 的倍数。所以 $f = \sum_e c_e x^{pe}$，指数向量为 $e$。由于 $k$ 是代数闭域，$c_e = b_e^p$，且 $f = (\sum_e b_e x^e)^p$。这不是不可约的。因此在 $X$ 的某个点上，某个导数不是 $0$，而 $X$ 在该点正则。
:::

::: solution exr:rlr-zariski
1. 多项式 $x^p - t$ 在 $k$ 上不可约。设 $\tau$ 是代数闭包中的一个根，所以 $x^p - t = (x - \tau)^p$。次数为 $j$ 且满足 $0 < j < p$ 的首一因式是 $(x - \tau)^j$，其中 $x^{j-1}$ 的系数是 $-j\tau$。因为 $j \ne 0$ 在 $k$ 中，这将推出 $\tau \in k$，但这是错的。所以 $P/\mathfrak{n} \cong k[x]/(x^p - t)$ 是域。我们有 $f = y^2 - (x^p - t) \in \mathfrak{n}$。在 $P/(f)$ 中，关系 $x^p - t = y^2$ 成立。所以 $A = (P/(f))_{\mathfrak{n}}$ 的极大理想是 $(y, x^p - t) = (y)$。由 @prop:rlr-polynomial-local，环 $P_{\mathfrak{n}}$ 是维数为 $2$ 的正则环。由于它是整环且 $f \ne 0$，有 $\dim A = 1$。所以 $A$ 是维数为 $1$ 的正则环，且由 @prop:rlr-dimension-one 它是离散赋值环，一致化元为 $y$。该论证对每个 $p$ 都成立，对 $p = 2$ 也是如此。
2. $\partial f/\partial x = -px^{p-1} = 0$和$\partial f/\partial y = 2y \in \mathfrak{n}$。因此两个条目在$P/\mathfrak{n}$中都是$0$。
3. 在 $K$ 上我们有 $f = y^2 - (x - \tau)^p$。取 $u = x - \tau$ 后它成为 $y^2 - u^p$，且 $p \ge 2$。所以 $f$ 是极大理想 $(u, y)$ 的平方中的非零元。由 @cor:rlr-hypersurface，该局部环不是正则的。
4. 环 $P_{\mathfrak{n}}$ 是维数为 $n$ 的正则环，所以 $\dim_\kappa \mathfrak{n}/\mathfrak{n}^2 = n$（局部化不改变 $\mathfrak{n}/\mathfrak{n}^2$，因为 $\mathfrak{n}$ 之外的元素在它上面起单位的作用）。设 $W$ 是 $I$ 在 $\mathfrak{n}/\mathfrak{n}^2$ 中的像。由 @lem:rlr-cut，$\operatorname{edim} A = n - \dim_\kappa W$。定义 $D : \mathfrak{n} \to \kappa^n$：“把 $f$ 送到其各偏导数的类。由乘积法则，因含 $f$ 的项在 $\kappa$ 中为零，对 $f \in \mathfrak{n}$ 有 $D(gf) = \bar gD(f)$。同理，对 $\mathfrak{n}^2$ 有 $D$ 为 $0$。所以 $D$ 给出一个 $\kappa$-线性映射 $\mathfrak{n}/\mathfrak{n}^2 \to \kappa^n$。它把 $W$ 映满矩阵各行张成的空间，因为 $f_i$ 的类张成 $W$。所以 $\dim_\kappa W \ge r$ 且 $\operatorname{edim} A \le n - r$。若 $r = n - \dim A$，则 $\operatorname{edim} A \le \dim A$，且 $A$ 是正则的。在第2部分中，映射 $D$ 不是单射，且逆命题不成立。
:::

::: solution exr:rlr-ufd
1. 由于 $d \ge 2$，$\mathfrak{m}$ 的高度为 $d \ne 1$，所以 $\mathfrak{p} \ne \mathfrak{m}$。又 $\operatorname{edim} A = d \ne 0$，所以 $\mathfrak{m} \ne \mathfrak{m}^2$。由 @lem:rlr-avoid，存在 $x \in \mathfrak{m}$ 不在 $\mathfrak{m}^2$ 中，且 $\mathfrak{p}$。由 @prop:rlr-quotient，$B = A/(x)$ 是维数为 $d - 1$ 的正则环。
2. 设 $\mathfrak{p}$ 在 $B$ 中的像由 $f \in \mathfrak{p}$ 的类生成。令 $a \in \mathfrak{p}$。则 $a = cf + xb$，其中 $b, c \in A$。所以 $xb \in \mathfrak{p}$，又因 $x \notin \mathfrak{p}$，得 $b \in \mathfrak{p}$。因此 $\mathfrak{p} = (f) + x\mathfrak{p}$。模 $M = \mathfrak{p}/(f)$ 是有限生成的，且 $M = xM$。所以由中山引理，$M = 0$，且 $\mathfrak{p} = (f)$。
3. 对于$d = 2$，环$B$是维数为$1$的正则环。由@prop:rlr-dimension-one可知它是离散赋值环，其所有理想都是主理想。因此，第2部分适用于每一个高度为$1$的素理想$\mathfrak{p}$，且每个这样的素理想都是主理想。环$A$由@thm:rlr-domain是诺特整域。由@prop:kpit-ufd可知它是唯一分解整域。
4. 环 $B$ 是维数为 $2$ 的正则环，其理想不必是主理想：其极大理想需要两个生成元。由第3部分，$B$ 是唯一分解整环，所以 $B$ 中高度为 $1$ 的每个素理想都是主理想。但 $\mathfrak{p}$ 在 $B$ 中的像不必是素理想，且第3部分对其他理想没有说明。Auslander–Buchsbaum 定理说明该像是主理想，但其证明走的是另一条路。
:::

::: solution exr:rlr-compute
1. 测验`TestSingular`在`examples/A7/regular`中运行，使用`go test -v`，在$y^2 = x^3 + x^2$上找到$6$个点，在$y^2 = x^3$上找到$7$个点。在这两条曲线上，秩在$0$处为$(0, 0)$，在其他点处为$1$。在$y^2 = x^3 - x$上找到$3$个点，且这些点的秩均为$1$。它们是$(0, 0)$、$(1, 0)$和$(-1, 0)$。
2. 在 $\mathbb{Q}$ 的代数闭包 $K$ 上考察。这三个方程都不可约，因为右边在 $K(x)$ 中不是平方。所以每个 $f$ 都生成其曲线的理想，且 @thm:rlr-jacobian 以 $n - d = 1$ 适用。奇点满足 $\partial f/\partial y = 2y = 0$，所以 $y = 0$。于是 $f = 0$ 说明 $x$ 是右边 $g(x)$ 的根，且 $\partial f/\partial x = 0$ 说明 $g'(x) = 0$。所以 $x$ 是 $g$ 的重根。$x^3 + x^2$ 的重根是 $0$，$x^3$ 的也是。多项式 $x^3 - x = x(x - 1)(x + 1)$ 没有重根。所以这次搜索没有漏掉任何奇点。
3. 若特征不为$2$，则第2部分的论点成立，且$0, 1, -1$互不相同。因此在特征$3$时也不存在奇点。在特征$2$时，该行是$(-3x^2 + 1, 2y) = (x^2 + 1, 0)$，且对$x = 1$成立。该方程给出$y^2 = 0$。所以$(1, 0)$是唯一的奇点。在那里$x^3 - x = x(x + 1)^2$。
:::

::: solution exr:rlr-lean
Mathlib 有这个关于任意诺特局部环的陈述。

```lean
import Mathlib

open IsLocalRing

example (R : Type*) [CommRing R] [IsLocalRing R] [IsNoetherianRing R] :
    Module.finrank (ResidueField R) (CotangentSpace R) = 0 ↔ IsField R := by
  exact finrank_cotangentSpace_eq_zero_iff
```

书上的证明是 @prop:rlr-dim-edim 的第1部分。$\mathfrak{m}$ 的生成元个数是 $0$，当且仅当 $\mathfrak{m} = 0$，这说明 $R$ 是域。
:::
