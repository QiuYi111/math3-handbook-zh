---
title: 卡坦可解性判据
---

从现在起，$k$是$\mathbb{C}$的子域。我们问：算子构成的李代数$L$何时可解？李定理说，可解的$L$在$\mathbb{C}$上可三角化。在三角基下，$[L, L]$中的元素是严格三角的，所以它与$L$中任意元素的乘积的迹为$0$。卡坦准则说，这些迹为零就足够了。

## 迹引理

::: lemma lem:kill-trace-lemma (迹引理) {lean="none: Mathlib has only an auxiliary form of the trace lemma for Cartan's criterion"}
设$V$为$\mathbb{C}$上的有限维向量空间，设$A \subseteq B$是$\mathfrak{gl}(V)$的子空间。令
$$ M = \{x \in \mathfrak{gl}(V) : [x, B] \subseteq A\} . $$
若$x \in M$和$\operatorname{tr}(xy) = 0$对所有$y \in M$成立，则$x$是幂零的。
:::

::: proof
不妨设$V \neq 0$。由@thm:minp-jordan-chevalley，$x = s + n$，其中$s$可对角化，$n$幂零，且$sn = ns$。选取$V$的基，使$s = \operatorname{diag}(a_1, \dots, a_m)$。我们证明每个$a_i$都是$0$。设$E \subseteq \mathbb{C}$为$a_1, \dots, a_m$在$\mathbb{Q}$上的张成空间。只需证明每个$\mathbb{Q}$线性映射$f \colon E \to \mathbb{Q}$都是$0$。

*测试算子。* 给定$f$，在同一基下取$y = \operatorname{diag}(f(a_1), \dots, f(a_m))$。对矩阵单位，
$$ [s, E_{ij}] = (a_i - a_j)E_{ij}, \qquad [y, E_{ij}] = (f(a_i) - f(a_j))E_{ij} . $$ {#eq:kill-test}
由于$f$是线性的，$f(a_i) - f(a_j) = f(a_i - a_j)$仅依赖于数值$a_i - a_j$。通过插值可知，存在一个多项式$r \in \mathbb{C}[t]$，使得对所有$i$和$j$都有$r(a_i - a_j) = f(a_i - a_j)$。当$i = j$成立时，得到$r(0) = 0$。由@eq:kill-test可知$\operatorname{ad} y = r(\operatorname{ad} s)$。

*算子$y$属于$M$。* 有$\operatorname{ad} x = \operatorname{ad} s + \operatorname{ad} n$。映射$\operatorname{ad} s$由@eq:kill-test可对角化，$\operatorname{ad} n$由@lem:nsol-ad-of-nilpotent幂零。二者可交换，因为$[\operatorname{ad} s, \operatorname{ad} n] = \operatorname{ad}[s, n] = 0$。所以这是$\operatorname{ad} x$的 Jordan-Chevalley 分解，且$\operatorname{ad} s = p(\operatorname{ad} x)$，其中$p$是多项式。将两边作用于$x$。由$[s, x] = 0$和$[x, x] = 0$得$0 = p(0)x$。若$x = 0$，则无须再证；否则$p(0) = 0$。所以$\operatorname{ad} y = r(p(\operatorname{ad} x))$是$\operatorname{ad} x$的多项式，且没有常数项。由于$x \in M$，$\operatorname{ad} x$将$B$映入$A \subseteq B$，每个满足$j \ge 1$的幂$(\operatorname{ad} x)^j$也如此。因此$[y, B] \subseteq A$，且$y \in M$。

*迹。* 由插值，$y$是$s$的多项式，所以$y$与$n$可交换，$ny$幂零，其迹为$0$。由假设得
$$ 0 = \operatorname{tr}(xy) = \operatorname{tr}(sy) = \sum_{i=1}^{m} a_i f(a_i) . $$
数$f(a_i)$都是有理数。所以可以把$\mathbb{Q}$线性映射$f$作用到这个和上，得到$\sum_i f(a_i)^2 = 0$。因此对一切$i$都有$f(a_i) = 0$，而在$E$上$f = 0$。
:::

映射$f$起到复共轭的作用，它在每个特征为$0$的域中都存在。

::: example ex:kill-trace-lemma (测试算子)
设$x = \operatorname{diag}(\sqrt2, 1, -1 - \sqrt2)$。空间$E$在$\mathbb{Q}$上有基$1, \sqrt2$。取$f$，使$f(1) = 0$，$f(\sqrt2) = 1$。则$y = \operatorname{diag}(1, 0, -1)$，且$\operatorname{tr}(xy) = 1 + 2\sqrt2 \neq 0$。对这条迹作用$f$，得到$2 = 1^2 + 0^2 + (-1)^2$，即证明中的平方和。
:::

## 判别法

::: theorem thm:kill-cartan-solvable (卡坦可解性判据) {lean="none: Mathlib has only an auxiliary form of Cartan's criterion, not the criterion for solvability"}
设$V$是$k \subseteq \mathbb{C}$上的有限维向量空间，$L$是$\mathfrak{gl}(V)$的李子代数。若对所有$x \in [L, L]$和$y \in L$有$\operatorname{tr}(xy) = 0$，则$L$可解。
:::

这个定理是**卡坦可解性准则**。

::: proof
我们可以取 $V \neq 0$。我们证明每一个 $x \in [L, L]$都是幂零的。那么 $[L, L]$是幂零李代数，由 @cor:nsol-strict-triangular，所以它是可解的，由 @prop:nsol-nilpotent-solvable。由于 $L/[L, L]$是阿贝尔的，因此 $L$是可解的，由 @prop:nsol-solvable-closed。

首先令 $k = \mathbb{C}$。使用 @lem:kill-trace-lemma与 $A = [L, L]$和 $B = L$。然后 $M = \{z : [z, L] \subseteq [L, L]\}$包含 $L$，因而也包含 $x$。我们必须证明 $\operatorname{tr}(xz) = 0$对每一个 $z \in M$成立。这里 $M$可以大于 $L$。但 $x$是括号 $[u, v]$的和，带有 $u, v \in L$，且在 $\mathfrak{gl}(V)$上的迹形式不变：$\operatorname{tr}([u, v]z) = \operatorname{tr}(u[v, z])$。这里 $[v, z] = -[z, v] \in [L, L]$和 $u \in L$，因此假设说明这等于 $0$。由引理可知 $x$是幂零的。

现在设$k$是$\mathbb{C}$的任意子域。$V$的一组基使$L$成为定义在$k$上的矩阵李代数。设$L' \subseteq \mathfrak{gl}_m(\mathbb{C})$为$L$中所有复线性组合的集合。它是一个李代数，且$[L', L']$是$[L, L]$的复张成，因为括号运算是双线性的。同样地，$\operatorname{tr}(xy) = 0$对$x \in [L', L']$和$y \in L'$也成立。由第一种情形可知，每个$x \in [L, L] \subseteq [L', L']$都是幂零的。
:::

@fig:kill-proof-chain展示了其中的步骤，以及所用到的A2和第三章的结果。

::: figure fig:kill-proof-chain {fig=a9-kill-proof-chain width=0.95}
用五个方框和箭头自上而下展示@thm:kill-cartan-solvable的证明，右侧标出每一步用到的结果。带虚线边框的方框是逆命题，它用到李定理。
:::

::: corollary cor:kill-solvable-killing (由基灵型判定可解性)
设$L$是$k \subseteq \mathbb{C}$上的李代数。若对一切$x \in [L, L]$和$y \in L$都有$\kappa(x, y) = 0$，则$L$是可解的。特别地，当$\kappa = 0$时，$L$是可解的。
:::

::: proof
代数$\operatorname{ad} L \subseteq \mathfrak{gl}(L)$的导出代数是$\operatorname{ad} [L, L]$，且有$\operatorname{tr}(\operatorname{ad} x \operatorname{ad} y) = \kappa(x, y)$。因此由@thm:kill-cartan-solvable，$\operatorname{ad} L$是可解的。$\operatorname{ad}$的核是$Z(L)$，它是阿贝尔的，且$L/Z(L) \cong \operatorname{ad} L$。因此由@prop:nsol-solvable-closed，$L$是可解的。
:::

::: lean cor:kill-solvable-killing
:::

逆命题要用到李定理。它对每个模都成立。

::: proposition prop:kill-solvable-converse (可解代数的迹形式) {lean="none: needs Lie's theorem in flag form, which Mathlib does not state"}
设$L$是$k \subseteq \mathbb{C}$上的可解李代数，$V$是一个$L$-模。则对所有$x \in [L, L]$和$y \in L$，有$\beta_V(x, y) = 0$。特别地，$L$可解当且仅当$\kappa([L, L], L) = 0$。
:::

::: proof
我们可以取$V \neq 0$。$L$在$\mathfrak{gl}(V)$中的像是可解的，由@prop:nsol-solvable-closed。在$V$的一组基下，它是$k$上的矩阵李代数。令$L' \subseteq \mathfrak{gl}_m(\mathbb{C})$为它的复线性张成。$L'$的导出列由像的导出列各成员的复线性张成组成，所以$L'$是可解的。由@cor:nsol-triangular，存在可逆复矩阵$P$，使$P^{-1}L'P$中每个矩阵都是上三角矩阵。两个上三角矩阵的交换子是严格上三角矩阵。因此对$x \in [L, L]$和$y \in L$，矩阵$P^{-1}x_Vy_VP$是严格上三角矩阵与上三角矩阵的乘积。它的对角元为$0$，且$\beta_V(x, y) = 0$。最后一条结论就是把这一结论用于$V = L$，并取@cor:kill-solvable-killing。
:::

在$\mathfrak{b}_2$上，型$\kappa$在$[L, L] \times L$上为零，这是应该的，但在$L \times L$上不为零。所以可解代数可以有$\kappa \neq 0$。每个幂零代数都有$\kappa = 0$（@exr:kill-heisenberg）。

::: pitfall
迹引理在特征$p > 0$下不成立。设$K$为特征$p$的域。取$V = K^p$、$A = 0$和$B = \mathfrak{gl}(V)$。则$M$是标量矩阵构成的一维子空间，且对所有$c$有$\operatorname{tr}(I \cdot cI) = pc = 0$。但$I$不是幂零的。
:::

::: check chk:kill-solvability
1. 在迹引理的证明中，设$x = \operatorname{diag}(2, -2)$。哪些$f$是可能的？对于$f(2) = 1$，$y$是什么？
2. $\mathfrak{gl}_2$中的对角矩阵构成阿贝尔李代数$L$。$\operatorname{tr}(xy) = 0$在$L \times L$上是否成立？这是否与@prop:kill-solvable-converse矛盾？
3. 证明当$n \ge 2$时，$\mathfrak{sl}_n$不是可解的，只需取一个$\kappa$的值。
:::
