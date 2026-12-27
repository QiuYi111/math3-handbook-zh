---
title: 充裕关系的定理
---

corrugation 修复了一个方向上的导数。本节依次对一个坐标进行处理，再依次对一个坐标图进行处理。结果是关于所有提供足够空间以形成环的关系的定理。

## 丰富的关系

::: definition def:hpri-ample (丰富关系) {lean="none: Mathlib has no jets and no ample relations; the Lean project on the sphere eversion defines them outside of Mathlib"}
设$\mathcal{R} \subseteq J^1(M, N)$。设$x \in M$和$y \in N$，设$L \colon T_xM \to T_yN$为线性映射，设$H \subset T_xM$为一个超平面，设$v \in T_xM$为位于$H$外的一个向量。*切片*$\mathcal{R}(L, H, v)$是所有满足线性映射$L'$在$L'|_H = L|_H$和$L'(v) = w$下的条件$(x, y, L') \in \mathcal{R}$的$w \in T_yN$的集合。

关系$\mathcal{R}$是**丰富的关系**，如果对所有这些数据，$\mathcal{R}(L, H, v)$的每个分量的凸包都是$T_yN$。空切片没有分量，因此是允许的。
:::

该切片仅依赖于$L|_H$。$v$的选择无关紧要。另一个位于$H$外的向量是$v' = av + z$与$a \neq 0$和$z \in H$的组合，且为$L'(v') = a L'(v) + L(z)$。因此，$v'$的切片是$v$的切片在仿射双射$w \mapsto aw + L(z)$下的像。此映射将分量映射到分量，将凸包映射到凸包。

::: example ex:hpri-slices (三片)
@fig:hpri-ample展示了三个扇形。

- 曲线在平面中的浸入，$m = 1$和$n = 2$。这里$H = \{0\}$，切片是$\mathbb{R}^2 \setminus \{\mathbf{0}\}$。它连通，其包络是平面。
- 曲面在空间中的浸入，$m = 2$和$n = 3$。若$L$在直线$H$上是单射的，则该切片是$\mathbb{R}^3$中去掉直线$L(H)$的部分。它连通，其包络为$\mathbb{R}^3$。
- 表面在平面上的浸入，$m = n = 2$。切片是$\mathbb{R}^2$中一条直线的补集。它有两个组成部分，每个部分都是一个半平面及其自身的包络。因此这个关系不是充分的。

对于圆上的函数，若$f' \neq 0$则切片为$\mathbb{R} \setminus \{0\}$，它由两条射线组成。这一关系同样不充分。
:::

::: figure fig:hpri-ample {fig=g9-hpri-ample width=1.0}
关系浸入的三个切片。（a）对于平面上的一条曲线，其切片是平面去掉一个点：充分的。（b）对于空间中的一张曲面，其切片是空间去掉一条直线：充分的。（c）对于平面上的一张曲面，其切片是平面去掉一条直线。两个半平面都是凸的，因此该关系不充分。
:::

## 定理

::: theorem thm:hpri-ample (开放充裕关系的 h-原理) {lean="none: Mathlib does not have it; the Lean project on the sphere eversion proves it outside of Mathlib"}
设$P$、$M$和$N$为无边界的流形，可能是紧致的，也可能是非紧致的，其中$N$是某个$\mathbb{R}^K$的子流形，并且作为子集是闭集。设$\mathcal{R} \subseteq J^1(M, N)$为开集且充分大。设$F_p = (f_p, A_p)$、$p \in P$为$\mathcal{R}$的正式解族，在$(p, x)$上光滑。设$C \subseteq P \times M$为闭集，且对所有$(p, x)$在$C$邻域内，$F_p$在$x$处是全纯的。设$\delta \colon P \times M \to (0, \infty)$为连续的。

然后存在形式解 $F_{p,t} = (f_{p,t}, A_{p,t})$  of $\mathcal{R}$ 对于 $p \in P$ 和 $0 \leq t \leq 1$，在 $(p, x, t)$ 上光滑，使得

1. $F_{p,0} = F_p$，且$F_{p,1}$对每个$p$是齐次的；
2. $F_{p,t} = F_p$在$x$上，对所有$t$和所有$(p, x)$在$C$的邻域内成立；
3. 对所有$(p, x, t)$都有$|f_{p,t}(x) - f_p(x)| < \delta(p, x)$。
:::

一个开的充分关系满足所有版本的@def:hpri-h-principle中的h-原理。这种解决关系的方法称为格罗莫夫的**凸积分法**[@gromov1973]。对于单个形式解，取$P$的一个点。证明包含局部步骤和全局步骤。我们记$Q = P \times M$的点为$q = (p, x)$，并将该族视为一个映射$f \colon Q \to N$，其伴随线性映射为$A_q \colon T_xM \to T_{f(q)}N$。在$P$方向上对导数不施加任何条件。

::: proposition prop:hpri-local (本地步长) {lean="none: Mathlib does not have it; the Lean project on the sphere eversion has a local statement of this kind outside of Mathlib"}
在@thm:hpri-ample的情形下，设$U \subseteq Q$是开集，且它上面的一个图卡是$P$的图卡和$M$的图卡的乘积。假设$f(U)$位于$N$的某个图卡的区域内。令$K \subset U$是紧集，且$\varepsilon > 0$。于是存在形式解族之间的同伦$F^t = (f^t, A^t)$（$0 \leq t \leq 1$），满足$F^0 = F$，使得

1. $F^1$在$C \cup K$附近的所有点上都是齐次的；
2. $F^t = F$附近 $C$且在 $U$的一个紧致子集之外，对所有 $t$；
3. $|f^t - f| < \varepsilon$.
:::

::: proof
*计划。* 在图卡中，我们依次处理方向$1, \dots, m$。每一步，我们都从旧导数$A_j$出发、以均值$\partial_jf$构造环路，并使其起皱。线性映射的同伦沿这些环路进行。

*图表中。* 现在 $U$是$\mathbb{R}^d \times \mathbb{R}^m$的一个开子集，包含点$q = (p, x)$，以及$f$和$A_1, \dots, A_m$列的$A$，它们是从$U$到$\mathbb{R}^n$的光滑映射。喷子$(q, f(q), A(q))$位于一个开集内，我们仍称其为$\mathcal{R}$。协调意味着$A_i = \partial_i f$对$i = 1, \dots, m$成立。选取紧致集合
$$ K = K_m \subset \operatorname{int} K_{m-1} \subset \dots \subset \operatorname{int} K_0 \subset K_0 \subset U . $$
我们构造从$F = F^{(0)}$到$F^{(1)}$、从$F^{(1)}$到$F^{(2)}$，以此类推直到$F^{(m)}$的同伦。它们在$C$附近及$K_0$之外是常数的，并且
$$ A^{(j)}_i = \partial_i f^{(j)} \quad \text{near } K_j \text{ for } i = 1, \dots, j . $$ {#eq:hpri-induction}
对于$j = m$这是靠近$K$的第一个断言。靠近$C$没有任何变化，因此$F^{(m)}$在那里也是全纯的。

*第$j$步。* 设$F^{(j-1)}$已知，记为$(f, A)$。对于$q \in U$，设$\Omega_q$是满足$A(q)$的向量$w$的集合，其中将列$A_j(q)$替换为$w$后得到的映射属于$\mathcal{R}$。这是$\mathcal{R}$的一个切片，其中$H$由方向$i \neq j$张成。集合$\Omega = \{(q, w) : w \in \Omega_q\}$是开集，且$b(q) = A_j(q) \in \Omega_q$。由于$\mathcal{R}$是充分的，$b(q)$在$\Omega_q$中的分量具有凸包$\mathbb{R}^n$。因此它包含$g(q) = \partial_j f(q)$，且在$C$附近有$g = b$。由@lem:hpri-loop可知，存在在$(q, s)$中光滑的环路$\gamma_q$，位于$\Omega_q$中，
$$ \gamma_q(0) = A_j(q), \qquad \overline{\gamma_q} = \partial_j f(q), \qquad \gamma_q \text{ constant for } q \text{ near } C . $$
选取在$\operatorname{int} K_{j-1}$内具有紧支集的光滑函数$\chi_1, \chi \colon U \to [0, 1]$，使得$\chi_1 = 1$在$K_j$附近成立，且$\chi = 1$在$\chi_1$的支集附近成立。令$f_N$为具有$\chi$的褶皱@eq:hpri-corrugation。对于$0 \leq t \leq 1$，定义
$$ \begin{aligned} f^t &= f + t (f_N - f) , \\ A_j^t &= \gamma_q(t \chi_1 N x_j) + t \chi_1 \bigl( \partial_j f_N - \gamma_q(N x_j) \bigr) , \\ A_i^t &= A_i + t \chi_1 (\partial_i f_N - \partial_i f) \quad \text{for } i < j , \qquad A_i^t = A_i \quad \text{for } i > j . \end{aligned} $$ {#eq:hpri-step}

*两端的情况。* 在$t = 0$处有$A_j^0 = \gamma_q(0) = A_j$，因此我们从$(f, A)$开始。在$t = 1$附近且满足$K_j$的地方，其中$\chi_1 = 1$，可得$A_j^1 = \partial_j f_N$。对于$i < j$，在$K_{j-1}$附近有$A_i = \partial_i f$，由@eq:hpri-induction对$j - 1$成立，因此$A_i^1 = \partial_i f_N$在$K_j$附近成立。这是@eq:hpri-induction对$j$而言的结论。当$\chi = 0$时，也有$\chi_1 = 0$，情况不变。对于$q$在$C$附近的环路是常数，因此$\Gamma(q, u) = 0$、$f_N = f$和$A_j^t = A_j + t\chi_1(\partial_j f - A_j) = A_j$。所以在$C$附近没有变化。

喷管保持在$\mathcal{R}$中。在$\chi_1$的支持上，有$\chi = 1$。因此，将@prop:hpri-corrugation应用于$\chi$的紧支撑，得到一个常数$c$，与
$$ |f_N - f| \leq \frac{c}{N}, \qquad \chi_1 |\partial_i f_N - \partial_i f| \leq \frac{c}{N} \ (i < j), \qquad \chi_1 |\partial_j f_N - \gamma_q(N x_j)| \leq \frac{c}{N} . $$
所以喷流$(q, f^t, A^t)$可以任意接近喷流$\bigl(q, f(q), A(q) \text{ with the column } \gamma_q(t\chi_1 N x_j) \text{ in place of } A_j \bigr)$。所有喷流$(q, f(q), A(q)$的集合，其中柱体$\gamma_q(s)$代替了$A_j)$，对于$q \in \operatorname{supp} \chi$和$s \in [0, 1]$而言，是紧集，并且位于开集$\mathcal{R}$内。因此，当$N$足够大时，喷流$(q, f^t, A^t)$对所有$q$和$t$都位于$\mathcal{R}$内。当$N$足够大时，我们也得到$|f^t - f| < \varepsilon/m$。

最后我们将$m$的同伦与@eq:pou-step的第$h$步合并为一个光滑同伦。
:::

两个截断函数解决了上一节的问题。在$\chi_1$位于$0$与$1$之间的区域中，新列不是$A_j$与$\gamma_q(Nx_j)$的混合。它是某一早期时刻的环上的一个点，因此会一直保留在$\Omega_q$中，直到$O(1/N)$。在此区域内，该对不是哈隆尼的，也不必是。

::: proof (定理的证明)
*计划。* 我们用小图表覆盖$Q$，并在每个图表中应用局部步骤。后续步骤必须不离开属于它的$N$的图表，且不得破坏先前步骤已完成的内容。

*封面。* $Q$的每个点都有一个开邻域，其闭包是紧的，包含在某个乘积坐标图内，且$f$把这个邻域映入$N$的某个坐标图的定义域。像@lem:hpri-loop的证明中的第2步那样，由单位分解得到$Q$的一个局部有限覆盖，该覆盖由可数多个这样的开集$U_1, U_2, \dots$及闭集$K_i \subset U_i$组成，它们仍覆盖$Q$。这些$K_i$都是紧的。设$V_i$是$N$的坐标图的定义域，其中$f(\overline{U_i}) \subset V_i$。由于$f(\overline{U_i})$是紧的，存在一个$\varepsilon_i > 0$，使得每个在$\overline{U_i}$上满足$|\tilde{f} - f| < \varepsilon_i$的映射$\tilde{f} \colon Q \to N$都满足$\tilde{f}(\overline{U_i}) \subset V_i$。我们还取$\varepsilon_i \leq \delta$在$\overline{U_i}$上成立。于是$Q$的每个点都有一个邻域只与有限多个$\overline{U_i}$相交。因此，由@lem:trnv-small-function可得$Q$上的连续函数$\eta > 0$，使得对所有$i$，$\eta \leq \varepsilon_i$在$\overline{U_i}$上成立。

*各个阶段。* 令$F^{(0)} = F$。设$F^{(i-1)}$是一族在$C_i = C \cup K_1 \cup \dots \cup K_{i-1}$附近全纯的形式解，当$i > 1$时满足$|f^{(i-1)} - f| < (1 - 2^{1-i}) \eta$。则$f^{(i-1)}$把$U_i$映入$V_i$。对$F^{(i-1)}$、开集$U_i$、紧集$K_i$、闭集$C_i$和数$\varepsilon = 2^{-i} \min_{\overline{U_i}} \eta$应用@prop:hpri-local。所得$F^{(i)}$在$C_i \cup K_i$附近全纯，且$|f^{(i)} - f| < (1 - 2^{-i})\eta$。该同伦在$C_i$附近及$U_i$的某个紧子集之外保持不变。

*极限。* 对$i$阶段中$t$的同伦，在区间$[1 - 2^{1-i}, 1 - 2^{-i}]$内按步长$h$进行，使其在两端附近保持不变。$Q$的每个点都有一个邻域只与有限多个$U_i$相交。只有有限多个阶段会改变什么，所以族$F_{p,t}$在$1$附近对$t$是不变的。它延拓到$t = 1$，并在$(p, x, t)$上光滑。若$q \in K_i$，则$F^{(i)}$在$q$附近全纯，且后面的阶段不会在$q$附近改变它。因此$F_{p,1}$处处全纯。在$C$附近所有阶段都不变。更确切地说，在$C$的每个点附近只有有限多个阶段起作用，且每个阶段在该点附近都不变。距离小于$\eta \leq \delta$。
:::

若$P \times M$是紧致的，则有限个阶段就足够了。该定理对有边流形没有说明，我们也不需要它们。

::: pitfall pit:hpri-order (选择的顺序)
在步骤$j$中，数$N$是在环路之后选定的，而环路是在步骤$j - 1$之后选定的。沿方向$i < j$的导数在之后的每一步中都会略有变化。因此，$A_i$必须跟随这些变化，正如@eq:hpri-step所做的那样。如果忽略这一点，则这一对只在最后一个方向上是全纯的。
:::

::: check chk:hpri-ample
1. 设$\mathcal{R}$为定义在映射$f \colon \mathbb{R}^2 \to \mathbb{R}^2$上的关系$\partial_1 f \neq 0$。它是充分的吗？
2. 短映射$\mathbb{R} \to \mathbb{R}^2$的关系是充分的吗？
3. 在@prop:hpri-local的证明中，为何$A_j^t$定义时使用$\gamma_q(t \chi_1 N x_j)$而不是$\gamma_q(tNx_j)$？
:::
