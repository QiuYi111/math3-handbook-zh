---
title: 分支覆盖与monodromy
---

在分支点之外，紧致曲面之间的非常量全纯映射是广义意义下的覆叠映射（G5）。因此，避开分支点的闭合曲线会交换纤维上的点。本节说明，这些置换决定了各片如何在每个分支点处相接。

## 分支点之外的覆盖

::: definition def:brc-branched-covering (分支覆盖)
设$X$和$Y$为紧致黎曼面。$Y$的一个**分支覆盖**是某个非常数全纯映射$f \colon X \to Y$。其片数为$\deg f$，其分支集是其分支点的有限集合$B \subset Y$。
:::

::: lean def:brc-branched-covering
:::

由于$B$是有限的，而$X$和$Y$是连通曲面，集合$Y \setminus B$和$X \setminus f^{-1}(B)$是连通且开集。

::: proposition prop:brc-covering-off-branch (一个覆盖分支点的结构) {lean="none: the proof uses the degree of a holomorphic map between compact surfaces, which Mathlib does not have"}
设$f \colon X \to Y$是分支覆盖，度数为$n$，分支集合为$B$。则$f$限制为一个@def:covr-covering意义下的覆叠映射$X \setminus f^{-1}(B) \to Y \setminus B$，有$n$片。
:::

::: proof
设 $q \in Y \setminus B$，纤维为 $\{ p_1, \dots, p_r \}$。每一个 $e_{p_i}$都是 $1$，因此 $r = n$。取证明@thm:brc-degree中的集合 $U_i$ 和 $V$，其中 $V$是图 $w$中的一个开圆盘，且不包含 $B$的任何点。每一个 $k_i$都是 $1$，因此 $f$将 $U_i \cap f^{-1}(V)$同胚地映射到 $V$。这些 $n$集合互不相交，其并集为 $f^{-1}(V)$。所以 $V$是均匀覆盖的。
:::

在靠近分支点的一个小圆盘上，其图像为@fig:brc-opening，并重复出现。设$b \in B$，在$b$处有坐标图$w$，$w(b) = 0$，且设$D$为圆盘$|w| < \delta$，其中不含$B$的其他点。若$\delta$足够小，则@thm:brc-degree的证明给出
$$ f^{-1}(D) = U_1 \sqcup \dots \sqcup U_r , $$ {#eq:brc-over-disc}
其中$U_i$是围绕点$p_i$在$b$上的一个圆盘，带有坐标图$z_i$，而$f$是$z_i \mapsto z_i^{k_i}$在$U_i$上的部分，具有$k_i = e_{p_i}$。

## 单值化

固定一个基点$y_0 \in Y \setminus B$，并将其纤维上的点编号为$F = f^{-1}(y_0)$，记作$1, \dots, n$。对于在$Y \setminus B$中以$y_0$为基点的循环$\gamma$，以及一个点$x \in F$，令$x \cdot [\gamma]$为从$x$出发的$\gamma$的提升的终点（@cor:covr-path-lifting）。由@eq:covr-fiber-action可知，这是$\pi_1(Y \setminus B, y_0)$对$F$的右作用。我们同样让置换作用于右侧，并记$x^\sigma$为$x$在$\sigma$下的像。乘积$\sigma \tau$表示先做$\sigma$，再做$\tau$。

::: definition def:brc-monodromy (单值化)
**单值表示** of $f$是同态
$$ \rho \colon \pi_1(Y \setminus B, y_0) \to S_n , \qquad x^{\rho [\gamma]} = x \cdot [\gamma] . $$ {#eq:brc-monodromy}
它的像就是$f$的**单值群**。
:::

::: lean def:brc-monodromy
:::

由于循环的乘积提升为提升后的乘积，$\rho([\gamma][\delta]) = \rho[\gamma] \, \rho[\delta]$。另一个编号的$F$通过一个置换与$\rho$共轭。一条路径到另一基点，通过提升也能实现同样的效果。单值化群是传递的，因为$X \setminus f^{-1}(B)$是路径连通的，如同在@prop:covr-sheets的证明中所示。

现在设$Y = \mathbb{P}^1$和$B = \{ b_1, \dots, b_m \}$。选取不相交的闭盘$D_i$围绕$b_i$，以及从$y_0$到圆$\partial D_i$上一点的弧$c_i$。这些弧仅在$y_0$相交，它们按$c_1, \dots, c_m$顺序逆时针离开$y_0$，且仅在端点处与闭盘相交。令$\gamma_i$为沿$c_i$绕$\partial D_i$逆时针一圈后再沿$c_i$返回的回路。这些是$B$（@fig:brc-monodromy）的标准回路。在$b_i$处的局部单值化是$\sigma_i = \rho[\gamma_i]$。

::: proposition prop:brc-monodromy-product (局部单值性) {lean="none: Mathlib does not make the Riemann sphere a complex manifold and has no generators of the fundamental group of a punctured sphere"}
设$f \colon X \to \mathbb{P}^1$是分支覆盖，次数为$n$，分支点位于$B = \{ b_1, \dots, b_m \}$，其局部单值化为$\sigma_1, \dots, \sigma_m$。

1. 排列$\sigma_i$对每个点$p$在$b_i$上的循环长度为$e_p$。
2. $\sigma_1 \sigma_2 \cdots \sigma_m = 1$.
3. 这些置换$\sigma_1, \dots, \sigma_m$生成单值群，因此生成$S_n$的一个传递子群。
:::

::: proof
1. 将$D_i$带入盘$D$中，如@eq:brc-over-disc所示，设$y_1$为$c_i$的终点，且满足$w(y_1) = c \ne 0$。在$U_j$中，位于$y_1$上方的点是$k_j$的$z_j^{k_j} = c$根。当$w$绕圆周$|w| = |c|$运行时，根$a$的提升趋向于$a e^{2 \pi i / k_j}$。因此，围绕$\partial D_i$的环将$y_1$上方的纤维以每$j$一个长度为$k_j$的循环进行置换。提升$c_i$将$y_0$上方的纤维带到$y_1$上方的纤维，因此$\sigma_i$与此置换共轭，并具有相同的循环长度。

2. 设$E$是$\mathbb{P}^1$中的一个闭合圆盘，包含$D_i$及其弧段，且$y_0$位于其边界圆上。循环$\gamma_1 \cdots \gamma_m$在$E \setminus B$中同伦于$E$的边界，从$y_0$出发：将其向外推过$E$中相邻弧之间的区域。$E$的边界也是闭合圆盘$\mathbb{P}^1 \setminus \operatorname{int} E$的边界，该圆盘不含$B$中的任何点。因此它在$\mathbb{P}^1 \setminus B$中是零同伦的，故$\sigma_1 \cdots \sigma_m = \rho(1) = 1$成立。

3. 集合$\mathbb{P}^1 \setminus B$与平面去掉$m - 1$个点位似，通过一个莫比乌斯变换将$b_m$映射到$\infty$。如同@ex:svk-figure-eight所述，平面去掉$m - 1$个点具有自由基本群，由依次围绕各点的环路生成（@prop:svk-wedge）。在同伦意义下，这些环路是$\gamma_1, \dots, \gamma_{m-1}$，因此$\sigma_i$生成了$\rho$的像。
:::

证明显示了更多内容：$\pi_1(\mathbb{P}^1 \setminus B, y_0)$在$\gamma_1, \dots, \gamma_{m-1}$和$\gamma_m = (\gamma_1 \cdots \gamma_{m-1})^{-1}$上是自由的，第1部分对任意$Y$成立：在$b$处的局部单值化循环类型列出了在$b$上的重数。

::: figure fig:brc-monodromy {fig=g6-brc-monodromy width=0.62}
$x$在$y^2 = x^5 - 1$表面的六个分支点，从$x$平面可见：五个单位根，以及$\infty$位于图外。标准闭合曲线$\gamma_1, \dots, \gamma_5$从$y_0 = 0$出发，绕行各个根，而$\gamma_6$绕行$\infty$。每一条曲线交换$y$的两个值。
:::

::: example ex:brc-monodromy-examples (四张映射的单值性)
对于$z \mapsto z^n$，以$B = \{ 0, \infty \}$为基准，且将$1$上的纤维编号为$\zeta^j \mapsto j + 1$时，围绕$0$的环产生一个$n$-循环$\sigma_0 = (1 \, 2 \, \cdots \, n)$，如第2.1节所述。第二部分给出$\sigma_\infty = \sigma_0^{-1}$。

对于曲面$y^2 = x^5 - 1$上的$x$，$y_0 = 0$上的纤维是$\{ (0, i), (0, -i) \}$。在六个分支点中，每一个上方都有一个满足$e = 2$的点，因此每个$\sigma_i$都是对换$(1 \, 2)$，确实$(1 \, 2)^6 = 1$。函数$\wp$在四个分支点处也有$\sigma_i = (1 \, 2)$。

对于费马曲线$C_d$，过$x = 0$的纤维是$\{ (0 : \omega^j : 1) \}$，具有$\omega = e^{2 \pi i / d}$。在接近$x = \zeta$且满足$\zeta^d = 1$的地方，函数$1 - x^d$有一个简单零点。因此沿着$\gamma_k$绕行$\zeta^k$时，值$y = (1 - x^d)^{1/d}$被乘以$\omega$。每一个$\sigma_k$都是模$d$的移位$j \mapsto j + 1$，是一个$d$循环，所有$d$个移位的乘积是$1$。
:::

Go 包`monodromy`沿回路$\gamma_i$追踪$F(x, y) = 0$的根$y$，并延续@alg:rsurf-continue，从而计算这些置换。

::: algorithm alg:brc-monodromy (用延拓法求单值化) {lean="none: the proof that the method is correct needs bounds on the distance between the roots along the path, which Mathlib does not have"}
输入：关于$y$的$n$次多项式$F(x, y)$、基点$x_0$，以及位于$x_0$处、避开分支值的折线回路$\gamma$。

1. 求 $n$ 的 $y_1, \dots, y_n$ 根 $F(x_0, y) = 0$，并设 $Y_j = y_j$。
2. 沿$\gamma$从$x$走到$x'$，步长要足够小，使得根的变化小于其最小距离的一半。在每一步中，将每个$Y_j$替换为最接近它的$F(x', y) = 0$的根，并用牛顿法进行精炼。
3. 最后，$Y_j$是$y_{\sigma(j)}$的根$F(x_0, y) = 0$。输出排列$j \mapsto \sigma(j)$。
:::

```go file=examples/G6/monodromy/monodromy.go region=loop
// Monodromy follows the roots of F(x, y) = 0 along the closed polygon
// loop[0], loop[1], ..., loop[0] and returns the permutation sigma with
// sigma[j] = k when the root roots[j] at loop[0] ends at roots[k].
func Monodromy(F Curve, loop []complex128) (sigma []int, roots []complex128, err error) {
    roots, err = Roots(F(loop[0]))
    if err != nil {
        return nil, nil, err
    }
    Y := append([]complex128(nil), roots...)
    for s := range loop {
        p, q := loop[s], loop[(s+1)%len(loop)]
        for t, h := 0.0, 1.0/16; t < 1; {
            h = math.Min(h, 1-t)
            a := F(p + complex(t+h, 0)*(q-p))
            Z, ok := make([]complex128, len(Y)), true
            for j := range Y {
                Z[j], ok = newton(a, Y[j])
                if !ok || cmplx.Abs(Z[j]-Y[j]) >= minDist(Y)/2 {
                    ok = false
                    break
                }
            }
            if !ok {
                if h /= 2; h < 1e-12 {
                    x := p + complex(t, 0)*(q-p)
                    return nil, nil, fmt.Errorf("monodromy: the loop meets a branch value near %v", x)
                }
                continue
            }
            Y, t, h = Z, t+h, 2*h
        }
    }
    return match(Y, roots)
}
```

::: check chk:brc-coverings
1. 在哪些点上，$z \mapsto z^2 + 1/z^2$是@chk:brc-degree的覆叠映射？它的局部单值化循环类型是什么？
2. 一个分支覆盖的度为$3$，覆盖$\mathbb{P}^1$，其局部单值化为$(1 \, 2)$、$(2 \, 3)$和$\sigma_3$。求$\sigma_3$以及第三个分支点处的重数。
3. 为何分支覆盖的单值化群是度为$n$且有$m = 2$个分支点的循环群？
:::
