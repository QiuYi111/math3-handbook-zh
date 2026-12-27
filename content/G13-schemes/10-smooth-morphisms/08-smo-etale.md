---
title: 平展态射与无分歧态射
---

## 相对维数为 0

$z \mapsto z^2$的映射是$\mathbb{C}$在$0$外的覆叠：每个小圆盘上方有两个副本。在扎里斯基拓扑中，这样的副本并不存在，因为开集太大。导数仍能察觉到没有发生折叠。

::: definition def:smo-etale (平展与无分歧)
态射$f : X \to S$在$x$处是*平展的*，如果它在$x$处光滑，且相对维数为$0$。它在$x$处是*无分歧的*，如果它在$x$附近局部有限型，并且$(\Omega_{X/S})_x = 0$。如果它在每一点处都如此，就称为**平展态射**或**无分歧方案态射**。
:::

::: lean def:smo-etale
:::

所以平展意味着：$X$局部由$n$个方程给出，其中涉及$n$个未知量，且雅可比行列式可逆。由@prop:smo-locally-free可知，平展态射是无分歧的。对于“无分歧”，Stacks 项目要求“局部有限型”，与我们相同[@stacksproject2026]；而[@grothendieck1967]要求“局部有限表示”。在局部诺特基上，两者相同。

::: proposition prop:smo-unramified (在一点处无分歧) {lean="none: the proof is long and is left to a later pass"}
设$f : X \to S$局部有限型，$x \in X$且$s = f(x)$。则$f$在$x$处无分歧，当且仅当$\mathfrak{m}_x = \mathfrak{m}_s\mathcal{O}_{X,x}$成立，且$\kappa(x)$是$\kappa(s)$的有限可分扩张。若$S$是域的谱，则在$x$处无分歧与在$x$处平展是同一回事。
:::

::: proof
设$X_s$为纤维。层$\Omega_{X/S}$是有限型的。所以由@prop:qcoh-nakayama和@prop:smo-sheaf-rules可知，$f$在$x$处无分歧，当且仅当$\operatorname{rk}_x\Omega_{X_s/\kappa(s)} = 0$。还有$\mathcal{O}_{X_s,x} = \mathcal{O}_{X,x}/\mathfrak{m}_s\mathcal{O}_{X,x}$。因此对域$k$，可以取$S = \operatorname{Spec} k$，并取$X = X_s$。

若$\operatorname{rk}_x\Omega_{X/k} = 0$，则@eq:smo-jacobian-criterion的两边都是$0$。所以$X$在$x$处光滑，相对维数为$0$，且$\mathcal{O}_{X,x}$是维数为$0$的正则环，也就是一个域。这个域是$\kappa(x)$，并且$\Omega_{\kappa(x)/k} = 0$。由@prop:smo-fields可知，$\kappa(x)/k$是有限可分扩张。反之，若$\mathcal{O}_{X,x} = \kappa(x)$是$k$的有限可分扩张，则$(\Omega_{X/k})_x = \Omega_{\kappa(x)/k} = 0$。
:::

数论中使用“无分歧”一词来表示$\mathfrak{m}_x$和$\kappa(x)$所描述的条件，且二者含义相同。

::: example ex:smo-etale (平展与分歧)
1. *域。* 设$K/k$有限且可分，$K = k[x]/(g)$。导数$g'$是$K$中的单位。因此$\operatorname{Spec} K \to \operatorname{Spec} k$是 étale 的。
2. *高斯整数。* $\mathbb{Z}[i] = \mathbb{Z}[x]/(x^2 + 1)$，其导数为$2i$。因此$\operatorname{Spec}\mathbb{Z}[i] \to \operatorname{Spec}\mathbb{Z}$在$2$上的点之外是 étale 的。在$2$上，极大理想是$(1 + i)$，且$2 = -i(1 + i)^2$。所以$\mathfrak{m}_x \neq 2\mathcal{O}$，该映射在此处是分支的（@ex:smo-gaussian）。
3. *幂。* 设 $n \ge 1$ 和 $f : \mathbb{G}_{m, A} \to \mathbb{G}_{m, A}$，$x \mapsto x^n$。源是 $A[t, 1/t][x]/(x^n - t)$，其导数为 $nx^{n - 1}$。因此 $f$ 是étale当且仅当 $n$ 是 $A$ 中的单位。在 $\mathbb{A}^1_A$ 上，该态射沿 $x = 0$ 发生分岔，对于 $n \ge 2$ 和 $A \neq 0$（@fig:smo-etale）。
:::

::: figure fig:smo-etale {fig=g13-smo-etale width=0.8}
直线的二重覆盖$x \mapsto x^2 = t$，包含实点$t > 0$。在（a）中，移除了点$0$，此时覆盖是étale的。在（b）中，该点被恢复。两片覆盖在$t = 0$处相交，该处的切线是竖直的。
:::

闭浸入是无分支的，因为$\Omega = 0$。只有当它在每个点附近也是开浸入时，它才是 étale 的（@exr:smo-open-diagonal）。因此，对于基不是域的概形，无分支比 étale 弱。

## 平展坐标

光滑流形具有局部坐标。在光滑方案上，我们有具备这一性质的函数，但它们所定义的映射是étale的，并不一定是一一对应的。

::: theorem thm:smo-etale-local (平展坐标) {lean="none: the proof is long and is left to a later pass"}
设$f : X \to S$为一个态射，且$x \in X$。

1. 设$f$在$x$处光滑，相对维数为$d$。设$g_1, \dots, g_d$是$x$某邻域上的函数，使得$dg_1, \dots, dg_d$构成$\Omega_{X/S} \otimes \kappa(x)$的一组基。则存在$x$的一个开邻域$U$，在其上$g = (g_1, \dots, g_d) : U \to \mathbb{A}^d_S$是 étale 的。
2. 态射$f$在$x$处光滑且相对维数为$d$，当且仅当$x$有一个邻域$U$，使得存在一个$S$上的 étale 态射$U \to \mathbb{A}^d_S$。
:::

::: proof
1. 我们可以取$S = \operatorname{Spec} A$和$X = \operatorname{Spec} B$与$B$如@eq:smo-standard、$n - r = d$和$g_i \in B$所示。设$G_i \in A[x_1, \dots, x_n]$是$g_i$的一个提升。态射$g$使$B$成为$A' = A[t_1, \dots, t_d]$上的代数，且
$$ B = A'[x_1, \dots, x_n]/(f_1, \dots, f_r,\ G_1 - t_1, \dots, G_d - t_d) . $$
有$r + d = n$个方程、$n$个未知数。雅可比矩阵的行是向量$df_1, \dots, df_r, dG_1, \dots, dG_d$。在$\kappa(x)^n$中，向量$df_i$线性无关，它们张成的子空间的商是$\Omega_{X/S} \otimes \kappa(x)$。$dG_i$构成该商的一组基。因此行列式在$x$处不为$0$，由@lem:smo-minor可知$g$在$x$附近是 étale 的。
2. 设$f$在$x$处光滑。在$dx_i$中存在$\Omega_{X/S} \otimes \kappa(x)$的一组基，因此命题 1 适用于坐标函数。反之，由@prop:smo-permanence，étale 态射与$\mathbb{A}^d_S \to S$的复合是相对维数为$0 + d$的光滑态射。
:::

函数$g_i$称为$x$处的*étale 坐标*。在域上光滑概形的有理点$x$处，我们可以取$g_i$为一组正则参数系，因为此时$\mathfrak{m}_x/\mathfrak{m}_x^2 \to \Omega_{X/k} \otimes \kappa(x)$是双射。

::: example ex:smo-cubic-coordinates (三次曲线上的坐标)
设$k$的特征不同于$2$，且$X$是曲线$y^2 = x^3 - x$。该关系为$2y\,dy = (3x^2 - 1)\,dx$。其中$y \neq 0$，$dx$是$\Omega_{X/k}$的一个基，而$x$是平展坐标。其中$3x^2 - 1 \neq 0$，$y$是另一个平展坐标。该形式
$$ \omega = \frac{dx}{2y} = \frac{dy}{3x^2 - 1} $$
$\Omega_{X/k}$在两个集合上都是基，因此$\Omega_{X/k}$是秩为$1$的自由模。étale 映射$x$不是单射的：点$(x, y)$和$(x, -y)$有相同的像。
:::

::: check chk:smo-etale
1. 映射$x \mapsto x^3 - 3x$作为态射$\mathbb{A}^1_{\mathbb{C}} \to \mathbb{A}^1_{\mathbb{C}}$，在哪些点上是 étale 的？求出其余各点的像。
2. $\operatorname{Spec}\mathbb{F}_p[x]/(x^p - x) \to \operatorname{Spec}\mathbb{F}_p$是 étale 的吗？$\mathbb{F}_p[x]/(x^p - 1)$呢？
3. 找出所有满足$x^2 - x + 5$在$\mathbb{F}_p$上为étale态射的素数$p$。
4. 在$xy = 1$上以及$k$上的无原点平面上给出 étale 坐标。
:::
