---
title: 经典群与奇异集
---

## 五族

我们也用 $\theta_j$ 表示 $i\mathfrak{t}$ 上的线性函数，它给出 @ex:mtor-classical-tori 中环面的第 $j$ 个角数。因此 $e^{\theta_j}(t) = e^{i\theta_j}$。

::: proposition prop:mtor-classical (经典群的根与韦伊群) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
设 $n \ge 1$，并设 $T$ 如 @ex:mtor-classical-tori 所述。指标 $j, k$ 介于 $1$ 和 $n$ 之间。

| $G$ | $\dim T$ | 根，带 $j < k$ | $\lvert\Phi\rvert$ | $\lvert W\rvert$ | 中心 |
| --- | --- | --- | --- | --- | --- |
| $U(n)$ | $n$ | $\pm(\theta_j - \theta_k)$ | $n(n-1)$ | $n!$ | 标量 $zI$，$\lvert z\rvert = 1$ |
| $SU(n)$ | $n - 1$ | $\pm(\theta_j - \theta_k)$ | $n(n-1)$ | $n!$ | 满足 $z^n = 1$ 的 $zI$ |
| $SO(2n+1)$ | $n$ | $\pm\theta_j \pm \theta_k$ 和 $\pm\theta_j$ | $2n^2$ | $2^nn!$ | $\{I\}$ |
| $Sp(n)$ | $n$ | $\pm\theta_j \pm \theta_k$ 和 $\pm2\theta_j$ | $2n^2$ | $2^nn!$ | $\{\pm I\}$ |
| $SO(2n)$ | $n$ | $\pm\theta_j \pm \theta_k$ | $2n(n-1)$ | $2^{n-1}n!$ | 当 $n \ge 2$ 时的 $\{\pm I\}$ |

$W$ 通过各种排列作用于 $U(n)$ 和 $SU(n)$ 的角度。对 $SO(2n+1)$ 和 $Sp(n)$，它通过所有排列和所有变号来作用。对 $SO(2n)$，它通过所有排列和偶数个变号来作用。
:::

::: proof
*根.* 对于$U(n)$和$SU(n)$参见@ex:mtor-su3-roots。对于其他群，我们考察$T$在矩阵作用的空间$V = \mathbb{C}^N$上的权重。映射$R(\theta)$将$\mathbf{e}_1 - i\mathbf{e}_2$映射到$e^{i\theta}(\mathbf{e}_1 - i\mathbf{e}_2)$，并将$\mathbf{e}_1 + i\mathbf{e}_2$映射到$e^{-i\theta}(\mathbf{e}_1 + i\mathbf{e}_2)$。因此，在$\mathbb{C}^{2n}$上的权重为$\theta_1, -\theta_1, \dots, \theta_n, -\theta_n$（对应$SO(2n)$），而在$\mathbb{C}^{2n+1}$上，$SO(2n+1)$也有权重$0$。由@eq:gliea-quaternionic可知，$Sp(n)$作用于$\mathbb{C}^{2n}$，且$\operatorname{diag}(e^{i\theta_1}, \dots, e^{i\theta_n})$变为对角矩阵，其元素为$e^{i\theta_j}$和$e^{-i\theta_j}$。因此，这里的权重也是$\pm\theta_1, \dots, \pm\theta_n$。

$\mathfrak{so}(N)$ 的复化是复斜对称矩阵的空间。对 $u, v \in \mathbb{C}^N$，矩阵 $uv^{\mathsf T} - vu^{\mathsf T}$ 是斜对称的，$g \in SO(N)$ 通过共轭把它送到 $(gu)(gv)^{\mathsf T} - (gv)(gu)^{\mathsf T}$。设 $u_1, \dots, u_N$ 是一组权向量的基。满足 $p < q$ 的矩阵 $u_pu_q^{\mathsf T} - u_qu_p^{\mathsf T}$ 线性无关，且共有 $\dim\mathfrak{so}(N)$ 个。因此它们是一组权向量基，$\operatorname{Ad}$ 的权是两个不同基向量的权之和。和 $\theta_j + (-\theta_j) = 0$ 出现 $n$ 次。其余的和就是表中的根。

对 $Sp(n)$，写 $J_0 = \begin{pmatrix} 0 & I \\ -I & 0 \end{pmatrix}$。$\mathfrak{sp}(n)$ 的复化是满足 $X^{\mathsf T}J_0 + J_0X = 0$ 的 $X \in M(2n, \mathbb{C})$ 构成的代数，因为对 $X$ 而言，$X^*$ 也满足这个方程。这个方程说明 $XJ_0$ 是对称的。对 $g \in Sp(n)$，有 $gJ_0g^{\mathsf T} = J_0$，因此 $gXg^{-1}J_0 = g(XJ_0)g^{\mathsf T}$。所以这些权就是对称矩阵在作用 $M \mapsto gMg^{\mathsf T}$ 下的权。它们以 $u_pu_q^{\mathsf T} + u_qu_p^{\mathsf T}$（$p \le q$）为基。现在基向量可以与自身配对，这就给出根 $\pm2\theta_j$。

*韦伊群。* 由 @thm:mtor-weyl-roots，$W$ 由反射 $s_\alpha$ 生成。形式 $-\operatorname{tr}(XY)$ 在 $\mathfrak{g}$ 上给出一个被 $\operatorname{Ad}(G)$ 保持的标量积，而在 $i\mathfrak{t}$ 上它等于 $\sum \theta_j\theta'_j$ 乘以一个常数。所以 $s_\alpha$ 就是关于超平面 $\alpha = 0$ 的通常反射。对 $\theta_j - \theta_k$，它交换两个角。对 $\theta_j + \theta_k$，它交换这两个角并把两者的符号都改变。对 $\theta_j$ 和 $2\theta_j$，它改变一个角的符号。这些交换生成全部排列。再加上一个变号，它们生成全部变号；再加上两个变号，它们生成偶数个变号的变换。由此得到表中的群，它们的阶分别为 $n!$、$2^nn!$ 和 $2^{n-1}n!$。对 $U(1)$、$SU(1)$ 和 $SO(2)$，没有根，且 $W$ 是平凡的。

*中心。* 用 @eq:mtor-center-roots。对 $U(n)$ 和 $SU(n)$，所有 $e^{i\theta_j}$ 都相等。对 $SO(2n+1)$，所有 $e^{i\theta_j}$ 都是 $1$。对 $Sp(n)$，有 $e^{2i\theta_j} = 1$ 和 $e^{i\theta_j} = e^{i\theta_k}$。对 $SO(2n)$，当 $n \ge 2$ 时，有 $e^{i\theta_j} = e^{i\theta_k} = e^{-i\theta_k}$，所以所有 $e^{i\theta_j}$ 都是同一个数，为 $1$ 或 $-1$。
:::

群 $SO(2n+1)$ 和 $Sp(n)$ 有相同的维数、相同的秩，韦伊群也同构。对 $n \ge 2$，它们的根不同：只含一个角的根对 $SO(2n+1)$ 是短根，对 $Sp(n)$ 是长根。对 $n = 2$，两套根都构成一个正方形的顶点和各边中点。旋转 $45^\circ$ 并伸缩 $\sqrt2$ 倍，把 $SO(5)$ 的根送到 $Sp(2)$ 的根。群 $SO(2)$ 是环面，它的中心就是整个群。

## 正则元素与奇异元素

::: definition def:mtor-regular (正则元素)
紧群$G$的**正则元**（其中$G$是连通李群）是指恰位于$G$的一个极大环面中的元素。其余元素为[奇异元]{.idx}。
:::

::: lean def:mtor-regular
:::

::: lemma lem:mtor-regular (环面的正则元素) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
对 $x \in T$，以下条件等价：$x$ 是正则的；对所有 $\alpha \in \Phi$ 有 $e^\alpha(x) \ne 1$；$Z_G(x)$ 的单位分支是 $T$。
:::

::: proof
设 $K$ 是 $Z_G(x)$ 的单位分支。由 @cor:gsub-centralizer，$Z_G(x)$ 的李代数由满足 $\operatorname{Ad}(x)X = X$ 的 $X$ 构成。由 @eq:mtor-root-spaces，它的复化是 $\mathfrak{t}_{\mathbb{C}}$ 与满足 $e^\alpha(x) = 1$ 的 $\mathfrak{g}_\alpha$ 的直和。因为 $T \subseteq K$，第二和第三个陈述等价。包含 $x$ 的 $G$ 的极大环面位于 $K$ 中，并且是 $K$ 的极大环面。若 $K = T$，这样的极大环面只有一个。现在设 $x$ 是正则的。每个满足 $h \in K$ 的共轭 $hTh^{-1}$ 都包含 $x$，所以它就是 $T$。由 @thm:mtor-conjugacy，这些共轭填满 $K$。因此 $K = T$。
:::

::: pitfall pit:mtor-regular (正则并不意味着中心化子是 $T$)
在 $SO(3)$ 中绕 $z$ 轴转 $180^\circ$ 的元素是正则的，因为它位于一个极大环面中。它的中心化子有两个分支（@ex:mtor-centralizer-so3）。一般地，$W$ 中可能存在满足 $w \ne e$ 的元素，它们保持 $T$ 的正则元素 $x$。但由 @thm:mtor-weyl-roots 的证明，没有满足 $w \ne e$ 的元素能保持满足 $\alpha(H) \ne 0$（对所有 $\alpha$）的向量 $H \in i\mathfrak{t}$。
:::

::: proposition prop:mtor-singular-codimension (奇异集余维至少为 3) {lean="none: the proof is long and is left to a later pass"}
设 $G$ 是紧连通李群。奇异元素之集是若干个维数为 $\dim G - 3$ 的紧流形在光滑映射下的像的有限并。所以它是闭集，测度为 $0$。若 $G$ 是环面，则该集合为空。
:::

::: proof
设 $r = \dim T$，并设 $\alpha \in \Phi$。群 $U_\alpha = \{ t \in T : e^\alpha(t) = 1 \}$ 是闭的，维数为 $r - 1$，但不一定连通。它的单位分支 $S_\alpha$ 是环面，其李代数为 $\{ H \in \mathfrak{t} : \alpha(H) = 0 \}$。设 $K_\alpha = Z_G(S_\alpha)$。由 @thm:mtor-centralizer，它是连通的。一个根在 $S_\alpha$ 的李代数上取值为 $0$，当且仅当它是 $\alpha$ 的倍数，而由 @prop:mtor-roots-a9，这样的根是 $\pm\alpha$。所以 $K_\alpha$ 的复化李代数是 $\mathfrak{t}_{\mathbb{C}} \oplus \mathfrak{g}_\alpha \oplus \mathfrak{g}_{-\alpha}$，并且 $\dim K_\alpha = r + 2$。

设 $s \in U_\alpha$。则 $\operatorname{Ad}(s)$ 是此李代数上的恒等映射。所以 $s$ 与其中所有 $X$ 的 $\exp X$ 都可交换，从而也与连通群 $K_\alpha$ 可交换（@lem:lgp-generated）。所以映射
$$ G/K_\alpha \times U_\alpha \to G , \qquad (gK_\alpha, s) \mapsto gsg^{-1} $$ {#eq:mtor-singular-map}
是良定义的，并且是光滑的。左边的空间是紧的，维数为
$$ (\dim G - r - 2) + (r - 1) = \dim G - 3 . $$
由 @thm:mtor-conjugacy，每个奇异元素都可写成 $gsg^{-1}$，其中 $s \in T$，且 $s$ 也是奇异的。由 @lem:mtor-regular，对某个 $\alpha$ 有 $s \in U_\alpha$。反过来，这些像中的所有点都是奇异的。所以奇异集是这些像对 $\alpha \in \Phi$ 的并。紧集的像是闭的，而来自较低维数的像测度为 $0$（@prop:pou-mini-sard）。
:::

::: example ex:mtor-singular (两个奇异集)
*$SU(2)$。* 这里 $\alpha = 2\theta$，且 $U_\alpha = \{I, -I\}$。群 $S_\alpha$ 是平凡的，且 $K_\alpha = G$。所以奇异集由 $\pm I$ 这两个点组成，且 $0 = 3 - 3$。

*$SU(3)$.* 当$\alpha = \theta_1 - \theta_2$时，群$U_\alpha$由矩阵$\operatorname{diag}(z, z, z^{-2})$组成。它是一个圆，且$K_\alpha \cong U(2)$。空间$G/K_\alpha$是维数为$4$的复射影平面。因此，奇异矩阵是至少有两个相等特征值的矩阵，它们构成维数为$5 = 8 - 3$的集合。在环面$T$中，奇异元素形成三个圆（@fig:mtor-singular）。
:::

::: figure fig:mtor-singular {fig=g12-mtor-singular width=0.95}
左图：$SU(2) = S^3$的奇异点集有两个点，它们是图中$S^3$部分的极点。右图：$SU(3)$的极大环面，其角度为$\theta_1$和$\theta_2$，画成一个对边粘合的方块。三条曲线分别是奇异元素$\theta_1 = \theta_2$、$\theta_2 = \theta_3$和$\theta_1 = \theta_3$。它们在中心元的三个元素处相交。
:::

余维$3$很关键。余维为$2$的集合能阻止环路缩成一点，就像$\mathbb{R}^3$中的直线那样。余维为$3$的集合则不能。因此，正则元素集合与$G$具有相同的基本群。

::: check chk:mtor-classical
1. $SO(5)$中的元素$R(\pi, 0)$和$R(\pi, \frac\pi2)$哪些是正则的？
2. 求$SO(3)$的$S_\alpha$、$U_\alpha$和$K_\alpha$，并求奇异集。
3. 比较$SO(5)$和$Sp(2)$的$\dim G$与$|W|$。表格的哪一列表明这两个群不同构？
:::
