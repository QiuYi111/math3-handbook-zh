---
title: Baker-Campbell-Hausdorff 公式
---

我们寻找 $Z$ 与 $\exp Z = \exp X \exp Y$。计划是沿曲线 $\exp(sX) \exp(sY)$ 从 $s = 0$ 到 $s = 1$。上一节将速度转化为关于 $Z(s)$ 的微分方程，该方程仅包含括号。

## 符合括号的范数

选择一个在$\mathfrak{g}$上的范数和一个常数$C > 0$，使得
$$ |[X, Y]| \le C \, |X| \, |Y| \qquad \text{for all } X, Y \in \mathfrak{g} . $$ {#eq:gexp-norm}
每一个范数都有这样的常数，因为括号是双线性的，并且$\mathfrak{g}$是有限维的。范数$C|\cdot|$具有常数$1$。由@eq:gexp-norm可知，算子$\operatorname{ad} X$的范数至多为$C|X|$。

::: example ex:gexp-constants (两个常数)
1. 在$\mathfrak{so}(3) \cong \mathbb{R}^3$中，向量的长度为$|\mathbf{a} \times \mathbf{b}| \le |\mathbf{a}| \, |\mathbf{b}|$，因此得到$C = 1$。当向量互相垂直时成立等式，所以不存在更小的常数。
2. 设$\mathfrak{g}$是矩阵的李代数，其范数满足$|AB| \le |A| |B|$。则$|AB - BA| \le 2|A||B|$成立，因此$C = 2$有效。对于$M(2, \mathbb{R})$上的算子范数，不存在更小的常数。矩阵$S = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$和$D = \operatorname{diag}(1, -1)$的范数为$1$，矩阵$SD - DS = 2\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$的范数为$2$。
:::

## 积分

这个级数
$$ \ell(w) = \frac{\log w}{w - 1} = \sum_{k \ge 0} \frac{(-1)^k (w - 1)^k}{k + 1} $$ {#eq:gexp-ell}
对$|w - 1| < 1$收敛。对于$|z| < \ln 2$，我们有$|e^z - 1| \le e^{|z|} - 1 < 1$和$\log e^z = z$，所以
$$ \ell(e^z) \cdot \frac{e^z - 1}{z} = 1 . $$ {#eq:gexp-inverse-series}
这是一个关于收敛幂级数的恒等式$z$，因此，若线性映射的范数小于$\ln 2$，它也适用于$z$。同样地，当$|A| < \ln 2$成立时，有$\log(e^A) = A$；当$|W - 1| < 1$成立时，有$e^{\log W} = W$。

::: theorem thm:gexp-bch-integral (积作为积分) {lean="none: the statement uses the local product X * Y of the Baker, Campbell and Hausdorff formula, which this library has not defined yet"}
设$X, Y \in \mathfrak{g}$与$C(|X| + |Y|) < \ln 2$，且设$W(s) = e^{s \operatorname{ad} X} e^{s \operatorname{ad} Y}$。则$|W(s) - 1| < 1$对$0 \le s \le 1$成立，该元素
$$ X * Y = \int_0^1 \ell\big( W(s) \big) \big( X + e^{s \operatorname{ad} X} Y \big) \, ds $$ {#eq:gexp-bch-integral}
$\mathfrak{g}$满足$\exp(X * Y) = \exp X \exp Y$。
:::

::: proof
设$r = C(|X| + |Y|)$和$R(s) = X + e^{s \operatorname{ad} X} Y$。若$r = 0$，则$X = Y = 0$成立，且一切皆为$0$。因此设$r > 0$。

*第一步：幂级数。* 若我们将 $W(s) - 1$按 $s$的幂展开，并逐项取范数，则和至多为 $e^{r|s|} - 1$。当 $|s| < \rho = \frac{\ln 2}{r}$和 $\rho > 1$时，该值小于 $1$。因此，$\ell(W(s))$、$\log W(s)$和 $R(s)$在 $(-\rho, \rho)$上由关于 $s$的收敛幂级数给出，$Z(s) = \int_0^s \ell(W) R \, d\sigma$也是如此。我们必须证明 $\exp Z(1) = \exp X \exp Y$。

*第 2 步：小$s$。* 设$g(s) = \exp(sX) \exp(sY)$。由@eq:gexp-ad，$\operatorname{Ad}(g(s)) = W(s)$。由@lem:gexp-left-velocity，$g$的左速度是$e^{-s \operatorname{ad} Y} X + Y$，并且
$$ W(s) \big( e^{-s \operatorname{ad} Y} X + Y \big) = e^{s \operatorname{ad} X} X + e^{s \operatorname{ad} X} e^{s \operatorname{ad} Y} Y = R(s) , $$ {#eq:gexp-velocity}
因为$[X, X] = [Y, Y] = 0$。对于小的 $s$，在 $\mathfrak{g}$ 中存在光滑曲线 $Z_1(s)$，满足 $Z_1(0) = 0$ 和 $\exp Z_1(s) = g(s)$。于是 $e^{\operatorname{ad} Z_1} = \operatorname{Ad}(g) = W$，所以对于小的 $s$，有 $\operatorname{ad} Z_1 = \log W$。$\exp Z_1$ 的左速度是 $\beta(\operatorname{ad} Z_1) Z_1'$。对它应用 $W = e^{\operatorname{ad} Z_1}$，并与 @eq:gexp-velocity 比较。由此得到 $\frac{e^{\operatorname{ad} Z_1} - 1}{\operatorname{ad} Z_1} \, Z_1' = R$。由 @eq:gexp-inverse-series，得 $Z_1' = \ell(W) R = Z'$。所以对于小的 $s$，有 $Z = Z_1$。

*步骤3：所有 $s$。* 由步骤2，对于小的 $s$，有 $\operatorname{ad} Z(s) = \log W(s)$。两边都是关于 $s$ 的幂级数，在 $(-\rho, \rho)$ 上收敛，所以它们在该区间上相等，从而 $e^{\operatorname{ad} Z(s)} = W(s)$。根据 $Z$ 和 @eq:gexp-inverse-series 的定义，
$$ W \beta(\operatorname{ad} Z) Z' = \frac{e^{\operatorname{ad} Z} - 1}{\operatorname{ad} Z} \, \ell(W) R = R . $$
这里$\ell(w) \cdot (w - 1)/\log w = 1$被当作$w - 1$中幂级数的恒等式使用。因此$\exp Z(s)$与$g(s)$在$(-\rho, \rho)$上具有相同的左导数$W^{-1} R$，且两者都在$s = 0$处$e$。由@lem:gexp-left-velocity可知二者相等。代入$s = 1$。
:::

积分中只含 $X$、$Y$ 和 $\operatorname{ad}$，不含群的其他东西。这个条件是充分的，但不是必要的。对于 $\mathfrak{so}(3)$，这个条件是说两角之和小于 $\ln 2$，即 $39.7^\circ$。对于矩阵，用算子范数时该条件为 $|X| + |Y| < \frac{1}{2} \ln 2$（@fig:gexp-domain）。

::: figure fig:gexp-domain {fig=g12-gexp-domain width=0.8}
正文证明收敛所依据的范数 $(|X|, |Y|)$：满足 $C = 1$ 的范数在外线以下，满足 $C = 2$ 的范数在内线以下。虚线和点线分别是对应于 $C = 1$ 时，@thm:gexp-dynkin 对 $10$ 次项之后误差的界为 $0.1$ 和 $0.01$ 的点对。标记的点是 @ex:gexp-small-turns 对应的点对。
:::

## Dynkin 级数

对于由字母 $X$ 和 $Y$ 组成的词，其括号向右嵌套。因此 $[XYX] = [X, [Y, X]]$，长度为 1 个字母的词，其括号就是它自身；而 $[X^p Y^q]$ 表示先有 $p$ 个 $X$，再接着 $q$ 个 $Y$ 的词。

::: theorem thm:gexp-dynkin (Dynkin 级数) {lean="none: the statement uses the local product X * Y of the Baker, Campbell and Hausdorff formula, which this library has not defined yet"}
设 $r = C(|X| + |Y|) < \ln 2$。则
$$ X * Y = \sum_{k \ge 1} \frac{(-1)^{k - 1}}{k} \sum \frac{[X^{p_1} Y^{q_1} X^{p_2} Y^{q_2} \cdots X^{p_k} Y^{q_k}]}{(p_1 + q_1 + \dots + p_k + q_k) \; p_1! \, q_1! \cdots p_k! \, q_k!} , $$ {#eq:gexp-dynkin}
其中内层求和是对满足 $p_i + q_i \ge 1$ 的整数 $p_i, q_i \ge 0$ 求和。该级数绝对收敛。设 $Z_n$ 为其中含 $n$ 个字母的项之和。则
$$ C \, \Big| X * Y - \sum_{n \le N} Z_n \Big| \le \frac{\pi^2}{6} \Big( \frac{r}{\ln 2} \Big)^{N + 1} . $$ {#eq:gexp-remainder}
:::

::: proof
展开@eq:gexp-bch-integral中的两个因式。首先，
$$ W(s) - 1 = \sum_{p + q \ge 1} \frac{s^{p + q}}{p! \, q!} (\operatorname{ad} X)^p (\operatorname{ad} Y)^q , \qquad \ell(W) = \sum_{k \ge 1} \frac{(-1)^{k - 1}}{k} (W - 1)^{k - 1} . $$
其次，$X + e^{s \operatorname{ad} X} Y = \sum_{p + q \ge 1} \frac{s^{p + q - 1}}{p! \, q!} [X^p Y^q]$，因为当 $q \ge 2$ 时 $[X^p Y^q] = 0$，而当 $q = 0$ 和 $p \ge 2$ 时也是如此。在乘积中，含 $n$ 个字母的项带有因子 $s^{n - 1}$，且 $\int_0^1 s^{n - 1} ds = \frac{1}{n}$。这就是 @eq:gexp-dynkin。

还需估计范数之和。由$a$个$X$和$b$个$Y$组成的字的括号，其范数至多为$C^{a + b - 1} |X|^a |Y|^b$。所以$C$乘以具有给定$k$的各项的范数之和，至多为$\frac{1}{k} \int_0^1 (e^{rs} - 1)^k \frac{ds}{s}$。令$u = e^{rs} - 1$。则$\frac{ds}{s} = \frac{du}{(1 + u) \ln(1 + u)} \le \frac{du}{u}$，因为$(1 + u) \ln(1 + u) \ge u$。因此这个和至多为$(e^r - 1)^k / k^2$，且$\sum_k \frac{1}{k^2} = \frac{\pi^2}{6}$。这就证明了绝对收敛，从而可以自由交换求和与积分的顺序。

次数为$n$的各项的范数之和乘以$C$，至多为$c_n r^n$，其中数$c_n \ge 0$不依赖于$X$、$Y$。上面的界给出对每个$x < \ln 2$的$\sum_n c_n x^n \le \frac{\pi^2}{6}$，因而对$x = \ln 2$也成立。对$n \ge N + 1$，我们有$r^n \le (r/\ln 2)^{N + 1} (\ln 2)^n$，于是@eq:gexp-remainder随之成立。
:::

两种形式都称为 **Baker-Campbell-Hausdorff 公式**。其最低次齐次部分为
$$ Z_1 = X + Y , \quad Z_2 = \tfrac{1}{2} [X, Y] , \quad Z_3 = \tfrac{1}{12} \big( [X, [X, Y]] + [Y, [Y, X]] \big) , \quad Z_4 = -\tfrac{1}{24} [Y, [X, [X, Y]]] . $$ {#eq:gexp-low}
见习题 @exr:gexp-degree-two 和 @exr:gexp-degree-four。

::: example ex:gexp-rotation-series (两个小转动（小转角）又是如此。)
在 @ex:gexp-small-turns 中，各项为 $Z_1 = (0.3, 0.4, 0)$、$Z_2 = (0, 0, 0.06)$ 和 $Z_3 = (-0.004, -0.003, 0)$，部分和的误差为 $0.0602$、$0.00503$ 和 $0.0000307$。这里 $C = 1$ 和 $|X| + |Y| = 0.7$，以及 $\ln 2 = 0.6931$。所以该点略在定理的定义域之外（@fig:gexp-domain）。级数在那里仍然收敛：@exr:gexp-radius 的解用旋转的论证说明了这一点。@fig:gexp-bch 给出了直到 $12$ 次的误差。
:::

::: figure fig:gexp-bch {fig=g12-gexp-bch width=0.9}
$X * Y$ 的部分和按次数排列的误差，取对数尺度。下曲线：@ex:gexp-small-turns 中转角为 $0.3$ 和 $0.4$ 弧度的两次转动。上曲线：两次 $90^\circ$ 的转动。
:::

## 有限级数

如果长括号为零，则不需要界 $\ln 2$。第 11 章用到了这种情况。

::: proposition prop:gexp-nilpotent (幂零李代数) {lean="none: the statement uses the local product X * Y of the Baker, Campbell and Hausdorff formula, which this library has not defined yet"}
设 $\mathfrak{g}$ 为幂零李代数，且 $c + 1$ 个元素的所有括号 $[X_1, [X_2, \dots, [X_c, X_{c + 1}] \dots ]]$ 都为 $0$。

1. $Z_n = 0$对于$n > c$，所以$X * Y = Z_1 + \dots + Z_c$是一个多项式映射，且$\exp(X * Y) = \exp X \exp Y$对所有$X, Y \in \mathfrak{g}$成立。
2. 以乘积 $*$ 为乘法，向量空间 $\mathfrak{g}$ 是一个李群，且 $\exp \colon (\mathfrak{g}, *) \to G$ 是同态，并且在每一点都是局部微分同胚。若 $G$ 连通，则它是满射。
:::

::: proof
1. @eq:gexp-dynkin 中 $n > c$ 个字母的项为 $0$。固定 $X$ 和 $Y$，并令 $Z(s) = \sum_{n \le c} s^n Z_n$。对于小的 $s$，定理给出 $\operatorname{ad} Z(s) = \log W(s)$ 和 $Z' = \ell(W) R$，如同 @thm:gexp-bch-integral 的证明中那样。由 $c$ 个 $\operatorname{ad} X$ 和 $\operatorname{ad} Y$ 映射组成的所有乘积都是 $0$。所以 $(W - 1)^c = 0$，而 $\log W$、$\ell(W)$ 和 $R$ 都是 $s$ 的多项式。两个多项式若在小的 $s$ 处相等，则对所有 $s$ 都相等。因此该证明的步骤3对所有 $s \in \mathbb{R}$ 都成立。
2. 乘积 $(X * Y) * Z$ 和 $X * (Y * Z)$ 是多项式。对于小的 $X$、$Y$、$Z$，它们都很小，且经 $\exp$ 的像相同，所以相等。于是这两个多项式相等。元素 $0$ 是单位元，$-X$ 是 $X$ 的逆元。所以 $(\mathfrak{g}, *)$ 是一个李群，且 $\exp$ 由第 1 部分可知是同态。映射 $\operatorname{ad} X$ 是幂零的，它的所有特征值都是 $0$。所以由 @cor:gexp-regular，$\exp$ 是局部微分同胚。它的像包含 $e$ 的一个邻域。由 @lem:lgp-generated，若 $G$ 连通，则 $G$ 成立。
:::

对于海森堡代数（@eq:gliea-heisenberg），$c = 2$，并且 $X * Y = X + Y + \frac{1}{2} [X, Y]$ 精确成立。

## 李代数决定单位元 e 附近的群

::: definition def:gexp-locally-isomorphic (局部同构的群)
两个李群$G$和$H$称为**局部同构群**：若存在从$G$中$e$的邻域到$H$中某邻域的微分同胚$f \colon U \to V$，使得对所有满足$gh \in U$的$g, h \in U$，均有$f(gh) = f(g) f(h)$。
:::

::: lean def:gexp-locally-isomorphic
:::

::: corollary cor:gexp-local-group (局部同构) {lean="none: the proof needs the Baker, Campbell and Hausdorff formula, which Mathlib does not have"}
两个李群局部同构，当且仅当它们的李代数同构。
:::

::: proof
设 $\varphi \colon \mathfrak{g} \to \mathfrak{h}$ 为同构。在 $\mathfrak{g}$ 上取一个范数，并通过 $\varphi$ 把它搬到 $\mathfrak{h}$ 上，使两者的常数 $C$ 相同。在 $\mathfrak{g}$ 中选取以 $0$ 为中心的球 $B'$，使其足够小，使 $G$ 在 $B'$ 上的指数映射和 $H$ 在 $\varphi(B')$ 上的指数映射都是到开集上的微分同胚。再取更小的球 $B$，使 $C(|X| + |Y|) < \ln 2$ 且对 $X, Y \in B$ 有 $X * Y \in B'$。令 $U = \exp B$ 和 $f(\exp X) = \exp \varphi(X)$。假设 $g = \exp X$、$h = \exp Y$ 和 $gh = \exp Z$，且满足 $X, Y, Z \in B$。则 $\exp(X * Y) = \exp Z$，并且 $X * Y$ 和 $Z$ 都在 $B'$ 中，所以 $Z = X * Y$。该级数只含括号，所以 $\varphi(X * Y) = \varphi(X) * \varphi(Y)$，且 $f(gh) = f(g) f(h)$。

反过来，设 $f \colon U \to V$ 如定义中所述。则 $f(e) = f(e)^2$，所以 $f(e) = e$。对于 $g \in U$，在 $e$ 附近有 $f \circ L_g = L_{f(g)} \circ f$。所以取 $\varphi = df_e$ 时，$U$ 上的场 $X^L$ 与 $\varphi(X)^L$ 是 $f$ 相关的。由 @thm:vff-bracket-jacobi 的第 4 项，$\varphi([X, Y]) = [\varphi(X), \varphi(Y)]$，且 $\varphi$ 是双射，因为 $f$ 是微分同胚。
:::

所以 $SU(2)$ 和 $SO(3)$ 局部同构，$T^n$ 和 $\mathbb{R}^n$ 也局部同构。对于 $n \ge 1$，每一对中的群都不同构。第 4 章问哪些群属于给定的李代数。

::: check chk:gexp-bch
1. 对 $\mathfrak{sl}(2, \mathbb{R})$ 中的 $X = tE$ 和 $Y = tF$，计算 $X * Y$ 到 $2$ 次项。
2. 为何两个关于垂直轴的旋转的合成是$Z_4 = 0$？使用@eq:gexp-low和叉积来说明。
3. 李代数有一个满足 $C = 3$ 的范数。对哪些 $|X| + |Y|$，@thm:gexp-dynkin 能给出收敛性？
:::
