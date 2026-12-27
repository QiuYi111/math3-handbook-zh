---
title: 盒计数维数
---

哈代-德布罗意维数取所有覆盖的下确界，因此计算机无法从数据中求出它。一种更简单的计数方法是使用一个网格。对于$\delta > 0$，边长为$\delta$的网格立方体位于$\mathbb{R}^n$中，是集合$[k_1 \delta, (k_1 + 1)\delta) \times \dots \times [k_n \delta, (k_n + 1)\delta)$满足$k_1, \dots, k_n \in \mathbb{Z}$。

::: definition def:haus-box-dimension (盒计数维数)
设$E \subseteq \mathbb{R}^n$非空且有界，设$N_\delta(E)$为边长为$\delta$的网格立方体中与$E$相交的个数。$E$的**下盒维数和上盒维数**为
$$ \underline{\dim}_B E = \liminf_{\delta \to 0} \frac{\log N_\delta(E)}{\log(1/\delta)} , \qquad \overline{\dim}_B E = \limsup_{\delta \to 0} \frac{\log N_\delta(E)}{\log(1/\delta)} . $$
如果它们相等，它们的公共值就是盒计数维数 $\dim_B E$。
:::

所以$N_\delta(E)$的增长大致类似于$\delta^{-\dim_B E}$。只需取$\delta = \rho^k$作为一个$\rho \in (0, 1)$即可。事实上，若$\delta' \le \delta$，边长为$\delta'$的立方体最多与$2^n$个边长为$\delta$的立方体相接，因此$N_\delta(E) \le 2^n N_{\delta'}(E)$。对于$\rho^{k+1} \le \delta < \rho^k$，这给出$2^{-n} N_{\rho^k}(E) \le N_\delta(E) \le 2^n N_{\rho^{k+1}}(E)$。由于$\log(1/\delta)/\log(\rho^{-k}) \to 1$，因子$2^{\pm n}$不会改变极限。

::: theorem thm:haus-box-compare (哈代-博克斯维数与盒维数)
对于每一个非空有界$E \subseteq \mathbb{R}^n$，
$$ \dim_H E \le \underline{\dim}_B E \le \overline{\dim}_B E \le n . $$
:::

::: proof
$N_\delta(E)$ 个立方体覆盖 $E$，每个立方体的直径为 $\sqrt n \, \delta$。因此有 $\mathcal{H}^s_{\sqrt n \delta}(E) \le N_\delta(E) (\sqrt n \, \delta)^s$。令 $s > t > \underline{\dim}_B E$。存在 $\delta_k \to 0$ 满足 $N_{\delta_k}(E) \le \delta_k^{-t}$，于是 $\mathcal{H}^s_{\sqrt n \delta_k}(E) \le n^{s/2} \delta_k^{s - t} \to 0$。因此有 $\mathcal{H}^s(E) = 0$ 和 $\dim_H E \le s$。对于最后一个不等式，若 $E$ 位于边长为 $R$ 的立方体中，则有 $N_\delta(E) \le (R/\delta + 2)^n$。
:::

第一个不等式可以是严格的。每个与 $[0, 1]$ 相交的网格区间都包含一个 $[0, 1]$ 中的有理数，因此 $N_\delta(\mathbb{Q} \cap [0, 1]) = N_\delta([0, 1]) \ge 1/\delta$。集合 $\mathbb{Q} \cap [0, 1]$ 的盒维数为 $1$，但豪斯多夫维数为 $0$，因为它可数。所以盒维数不具备可数稳定性：$\mathbb{Q} \cap [0, 1]$ 是盒维数为 $0$ 的可数个点集的并。

对于自相似集，两个维数一致。设 $F$ 为 $q$ 个相似比为 $r$ 的相似变换的吸引子。@thm:haus-self-similar 的证明用 $q^k$ 个直径为 $\delta = r^k \operatorname{diam} F$ 的集合覆盖 $F$，而直径不超过 $\delta$ 的集合最多与 $2^n$ 个边长为 $\delta$ 的网格立方体相交。因此有 $N_\delta(F) \le 2^n q^k$，且 $\overline{\dim}_B F \le \log q/\log(1/r) = s$。在开集条件下，@thm:haus-self-similar 和 @thm:haus-box-compare 推出 $\dim_H F = \dim_B F = s$。对于不等的相似比也成立[@falconer2014，第9章]。

## 从点出发数盒子

N3 中的混沌游戏（@alg:cmap-chaos-game）给出吸引子上的许多点。我们统计若干个 $\delta$ 下包含点的网格方块数，并对 $\log N_\delta$ 关于 $\log(1/\delta)$ 作直线拟合。

::: algorithm alg:haus-box-count (从点出发的盒计数维数)
1. 给定混沌游戏的点 $(x_1, y_1), \dots, (x_N, y_N)$，一个底数 $\beta > 1$，以及层级列表 $k$
2. 对每个层级 $k$
3. | 令 $\delta = \beta^{-k}$，并设 $N_\delta$ 为不同的数对 $(\lfloor x_i/\delta \rfloor, \lfloor y_i/\delta \rfloor)$ 的个数
4. 返回经过点 $(\log(1/\delta), \log N_\delta)$ 的最小二乘直线的斜率
:::

```go file=examples/N6/hausdorff/hausdorff.go region=count
seen := make(map[[2]int64]bool)
for _, p := range pts {
    i := int64(math.Floor(p.X / delta))
    j := int64(math.Floor(p.Y / delta))
    seen[[2]int64{i, j}] = true
}
return len(seen)
```

由 $P$ 个点组成的集合满足 $N_\delta \le P$，所以层级必须在吸引子的每个盒子仍包含许多点时停止。Go 测试使用 $2 \times 10^5$ 到 $10^6$ 个点。它们得到康托尔集的斜率 $0.6309$（$\delta = 3^{-k}$，$k = 2, \dots, 7$）和谢尔宾斯基三角形的斜率 $1.6091$（$\delta = 2^{-k}$，$k = 3, \dots, 8$）。科赫曲线的斜率是 $1.2956$，@exr:haus-carpet 的谢尔宾斯基地毯的斜率是 $1.8928$。每个斜率与相似维数之差都在 $0.05$ 以内。@fig:haus-box-loglog 展示了这样的拟合。

::: figure fig:haus-box-loglog {fig=n6-haus-box-loglog width=0.8}
$\log N_\delta$ 对 $\log(1/\delta)$ 的图，基于混沌游戏的 $2 \times 10^5$ 个点，其中 $\delta = 3^{-k}$ 用于康托尔集和科赫曲线，$\delta = 2^{-k}$ 用于谢尔宾斯基三角形。本次运行使用了与 Go 测试不同的随机数生成器。拟合略去了前几个层级，并用 $k \ge 2$ 表示康托尔集和科赫曲线，用 $k \ge 3$ 表示谢尔宾斯基三角形。拟合的斜率是 $0.63$、$1.29$ 和 $1.60$，对应的维数是 $0.6309$、$1.2619$ 和 $1.5850$。
:::

@fig:haus-dimensions 汇总了本章各集合的维数。

::: figure fig:haus-dimensions {fig=n6-haus-dimensions width=0.8}
本章各集合的豪斯多夫维数（用横条表示；三个可数集则在 $0$ 处用实心点表示）。圆圈标出两者不同时的盒计数维数：$\{1/n : n \ge 1\}$ 的盒计数维数为 $\frac12$（@exr:haus-one-over-n），$\mathbb{Q} \cap [0, 1]$ 的盒计数维数为 $1$。
:::

::: check chk:haus-box
1. 求线段 $[0, 1] \times \{0\}$ 在 $\mathbb{R}^2$ 中的 $N_{1/4}$。
2. 有限集的盒维数是多少？
3. 为什么 $\delta$ 很小时不能用混沌游戏？
:::
