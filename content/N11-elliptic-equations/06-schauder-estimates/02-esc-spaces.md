---
title: 霍尔德空间
---

## 空间的尺度

本章需要的是**霍尔德空间** $C^{m,\gamma}(\bar U)$，见 @def:esm-holder-space。$C^{m,\gamma}(\bar U)$ 中的函数有界导数直到 $m$ 阶；且当 $|\alpha| = m$ 时，$\partial^\alpha u$ 是指数为 $\gamma$ 的霍尔德连续函数。我们用 $[D^2 u]_\gamma$ 表示半范数 $[\partial_{ij} u]_\gamma$ 的最大值；若上确界在集合 $E$ 上取，就记作 $[u]_{\gamma; E}$。同样，$C^m(\bar U)$ 是那些直到 $m$ 阶的导数都能连续延拓到 $\bar U$ 的函数构成的空间，范数为这些上确界之和。

半范数能看出尺度。令 $v(x) = u(rx)$，则
$$ [v]_\gamma = r^\gamma \, [u]_\gamma , \qquad [D^2 v]_\gamma = r^{2+\gamma} \, [D^2 u]_\gamma , $$ {#eq:esc-seminorm-scaling}
左边半范数所在的区域较小或较大。本章所有估计都在单位球上证明，再用这条规则移到其他球上。@fig:esc-spaces 展示了各空间之间的包含关系。

::: figure fig:esc-spaces {fig=n11-esc-spaces width=0.8}
单位球上的函数空间，从大到小排列。每个画面旁边都有一个函数，它属于较大的空间，但不属于下一个较小的空间。
:::

::: proposition prop:esc-rules (霍尔德空间中的规则)
设 $U$ 有界，且 $0 < \gamma \le 1$。

1. $C^{m,\gamma}(\bar U)$ 是巴拿赫空间。
2. $[uv]_\gamma \le \sup |u| \, [v]_\gamma + \sup |v| \, [u]_\gamma$，且 $\lVert uv \rVert_{C^{0,\gamma}} \le \lVert u \rVert_{C^{0,\gamma}} \lVert v \rVert_{C^{0,\gamma}}$。若 $|u| \ge \delta > 0$，则 $\big[ \frac1u \big]_\gamma \le \delta^{-2} [u]_\gamma$。
3. 当 $0 < \beta < \gamma$ 时，$[u]_\beta \le \big( 2 \sup |u| \big)^{1 - \beta/\gamma} \, [u]_\gamma^{\beta/\gamma}$ 成立。
4. 若 $u_j$ 在 $C^{0,\gamma}(\bar U)$ 中有界，且逐点收敛于 $u$，则 $u \in C^{0,\gamma}(\bar U)$，且 $[u]_\gamma \le \liminf_j [u_j]_\gamma$。
:::

::: proof
第 4 部分：沿一个子列使 $j \to \infty$ 在 $|u_j(x) - u_j(y)| \le [u_j]_\gamma |x - y|^\gamma$ 中，且半范数收敛到下极限。

第 1 部分：柯西序列 $u_j$ 及其直到 $m$ 阶的导数一致收敛到一个函数 $u \in C^m(U)$。对 $|\alpha| = m$ 和固定 $j$，当 $k \to \infty$ 时把第 4 部分用于 $\partial^\alpha u_j - \partial^\alpha u_k$。所以当 $j$ 大时，$[\partial^\alpha u_j - \partial^\alpha u]_\gamma$ 很小。

第 2 部分：写出 $u(x)v(x) - u(y)v(y) = u(x)(v(x) - v(y)) + v(y)(u(x) - u(y))$ 和 $\frac{1}{u(x)} - \frac{1}{u(y)} = \frac{u(y) - u(x)}{u(x)u(y)}$。第二个结论由 $\sup |uv| \le \sup |u| \sup |v|$ 推出。

第 3 部分：$|u(x) - u(y)| = |u(x) - u(y)|^{1 - \beta/\gamma} \, |u(x) - u(y)|^{\beta/\gamma} \le (2 \sup |u|)^{1 - \beta/\gamma} \, [u]_\gamma^{\beta/\gamma} \, |x - y|^\beta$。
:::

光滑函数在 $C^{0,\gamma}(\bar U)$ 中不稠密（@exr:esc-not-dense）。所以我们不能先对光滑函数证明定理，再按范数取极限。第 4 部分取代了它：界在极限下保持，而且不需要按范数收敛。

## 紧性与插值

::: proposition prop:esc-compact (紧嵌入)
设 $U$ 为利普希茨区域，$m \ge 0$ 和 $0 < \beta < \gamma \le 1$。$C^{m,\gamma}(\bar U)$ 中每个有界序列都有子列在 $C^{m,\beta}(\bar U)$ 中收敛，因而也在 $C^m(\bar U)$ 中收敛。
:::

::: proof
设 $|\alpha| < m$。函数 $\partial^\alpha u_j$及其梯度有界。因此，对每个 $p$，$\partial^\alpha u_j$在 $W^{1,p}(U)$中有界，且在某个 $C^{0,\gamma'}(\bar U)$中对 $p > n$由 @thm:esm-embedding有界。对于 $|\alpha| = m$，函数在 $C^{0,\gamma}(\bar U)$中有界。在两种情况下，它们在紧集 $\bar U$上均有界且等连续。由 @thm:asc-arzela-ascoli可知，存在一个子列在所有 $|\alpha| \le m$上一致收敛。导数的极限是极限函数 $u$的导数。将 @prop:esc-rules的第3部分应用于 $\partial^\alpha u_j - \partial^\alpha u$，其中取 $|\alpha| = m$：上确界趋于 $0$，半范数 $[\cdot]_\gamma$有界。因此 $[\partial^\alpha u_j - \partial^\alpha u]_\beta \to 0$。
:::

下一个引理说明$\nabla u$和$D^2 u$介于$u$与$[D^2 u]_\gamma$之间。它们可以被一个较小倍数的较高项和一个较大倍数的较低项所界定。

::: lemma lem:esc-interpolation (插值)
1. 设$G$为球$B_1$或半球$B_1^+ = \{ x \in B_1 : x_n > 0 \}$，且设$G_r = rG$。存在一个仅依赖于$n$和$\gamma$的常数$C$，使得对$0 < \delta \le r$及所有$u \in C^{2,\gamma}(\bar G_r)$成立。
$$ \sup_{G_r} |\nabla u| \le \delta^{1+\gamma} [D^2 u]_\gamma + \frac{C}{\delta} \sup_{G_r} |u| , \qquad \sup_{G_r} |D^2 u| \le \delta^\gamma [D^2 u]_\gamma + \frac{C}{\delta^2} \sup_{G_r} |u| . $$ {#eq:esc-interpolation}
2. 设$U$为利普希茨域。对每个$\varepsilon > 0$，存在常数$C_\varepsilon$，使得对所有$u \in C^{2,\gamma}(\bar U)$有$\lVert u \rVert_{C^2(\bar U)} \le \varepsilon [D^2 u]_\gamma + C_\varepsilon \sup_U |u|$。
:::

::: proof
*第2部分。* 假设对某个 $\varepsilon$ 结论不成立。则存在 $u_j$，满足 $\lVert u_j \rVert_{C^2(\bar U)} = 1$ 和 $1 > \varepsilon [D^2 u_j]_\gamma + j \sup |u_j|$。因此 $u_j$ 在 $C^{2,\gamma}(\bar U)$ 中有界。由 @prop:esc-compact 可知，存在子列在 $C^2(\bar U)$ 中收敛到某个 $u$，且满足 $\lVert u \rVert_{C^2(\bar U)} = 1$。但 $\sup |u_j| < \frac1j$，故 $u = 0$。矛盾。

*第1部分。* 对 $\delta = r = 1$，将第2部分用于 $U = G$，取只依赖于 $n$ 的小量 $\varepsilon$。由 @eq:esc-seminorm-scaling，不等式对 $\delta = r$ 及每个 $r > 0$ 成立，对 $G_r$ 的平移也成立。现设 $\delta < r$ 和 $x \in G_r$。集合 $G_r$ 是凸集，因此它包含集合 $G' = \{ x + \frac\delta r (y - x) : y \in G_r \}$，后者是 $G_\delta$ 的平移，其中 $x \in G'$。对 $G'$ 的不等式给出 $x$ 处的界。
:::

第2部分的证明未给出$C_\varepsilon$的值。对于一个区间，可以计算出@exr:esc-interpolation-line。第1部分也无需具体数值，因为缩放表明$C_\varepsilon$随$\varepsilon \to 0$如何变化。

::: check chk:esc-spaces
1. 对于哪些$\gamma$和$m$，$|x|^{5/2}$在$C^{m,\gamma}(\bar B_1)$中？
2. 假设在连通开集上，$[u]_\gamma < \infty$带有某些$\gamma > 1$。$u$是什么？
3. 验证两个不等式@eq:esc-interpolation在$u(x) \to u(\lambda x)$下的正确量纲关系。
4. 证明@prop:esc-compact中哪一部分对$\beta = \gamma$不成立？
:::
