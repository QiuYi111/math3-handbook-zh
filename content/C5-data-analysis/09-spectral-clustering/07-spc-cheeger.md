---
title: 切赫不等式
---

@sec:spc-cuts证明了$\lambda_2(L_{\mathrm{sym}})$从下方界定每个归一化割值。下界并不能说明特征向量能找到一个好的割。本节证明逆命题：从特征向量读出的集合，其电导至多为$\sqrt{2 \lambda_2}$。这两个界共同构成切赫不等式，说明了为什么第二特征值能衡量图的分裂程度。

## 电导

::: definition def:spc-conductance (电导)
设$W$为所有度数均为正的相似性图。集合$S$在$\emptyset \ne S \ne V$条件下的**电导**为
$$ \varphi(S) = \frac{w(S, \bar S)}{\min(\operatorname{vol} S, \operatorname{vol} \bar S)} , $$
该图的电导为$\varphi(G) = \min_S \varphi(S)$。
:::

::: lean def:spc-conductance
:::

电导是一种只计算较小一侧的归一化割。因为对$a, b > 0$有$1 / \min(a, b) \le 1/a + 1/b \le 2 / \min(a, b)$，所以$\varphi(S) \le \operatorname{Ncut}(S, \bar S) \le 2 \varphi(S)$。对于@sec:spc-laplacians的随机游走，$\varphi(S)$是“从平稳分布出发走一步，起点在较小一侧时离开该侧”的概率。电导小意味着游走存在瓶颈[@sinclair1989]。

::: lemma lem:spc-cheeger-easy (容易的一半)
$\lambda_2(L_{\mathrm{sym}}) \le 2 \varphi(G)$.
:::

::: proof
对每一个$S$，@thm:spc-ncut-relaxation给出$\lambda_2(L_{\mathrm{sym}}) \le \operatorname{Ncut}(S, \bar S) \le 2 \varphi(S)$。取$S$与$\varphi(S) = \varphi(G)$。
:::

::: lean lem:spc-cheeger-easy
:::

## 扫切

困难的一半通过阈值把向量舍入为集合。向量$y$和数$t$给出水平集$\{ i : y_i > t \}$。当$t$减小时，水平集按分量顺序每次增加一个顶点。

::: proposition prop:spc-sweep (一个良好的水平集) {lean="none: Mathlib has no volume or conductance of a vertex set of a weighted graph, and no sweep over the level sets of a vector"}
设$y \in \mathbb{R}^n$满足$y \ge 0$、$y \ne 0$和$\operatorname{vol} \{ i : y_i > 0 \} \le \operatorname{vol} V / 2$。则存在水平集$S_t = \{ i : y_i^2 > t \}$，满足$0 \le t < \max_i y_i^2$，且有$\varphi(S_t) \le \sqrt{2 R(y)}$，其中$R$是@eq:spc-lambda2的雷利商。
:::

::: proof
当$y$缩放时$R$不变，因此设$\max_i y_i^2 = 1$。对$0 < t < 1$，集合$S_t$非空，且包含在$y$的支撑内，所以$\min(\operatorname{vol} S_t, \operatorname{vol} \bar S_t) = \operatorname{vol} S_t$。我们比较$t \in (0, 1)$上的两个积分。顶点$i$在$t < y_i^2$时属于$S_t$，所以
$$ \int_0^1 \operatorname{vol} S_t \, dt = \sum_i d_i y_i^2 = y^{\mathsf T} D y . $$
当$t$位于$y_i^2$与$y_j^2$之间时，一条边$\{i, j\}$被剪断，所以
$$ \int_0^1 w(S_t, \bar S_t) \, dt = \sum_{i < j} w_{ij} \lvert y_i^2 - y_j^2 \rvert = \sum_{i < j} w_{ij} \lvert y_i - y_j \rvert \, (y_i + y_j) . $$
由柯西-施瓦茨不等式和$(y_i + y_j)^2 \le 2 y_i^2 + 2 y_j^2$，最后一项之和至多为
$$ \Big( \sum_{i < j} w_{ij} (y_i - y_j)^2 \Big)^{1/2} \Big( 2 \sum_{i < j} w_{ij} (y_i^2 + y_j^2) \Big)^{1/2} = \sqrt{y^{\mathsf T} L y} \, \sqrt{2 \, y^{\mathsf T} D y} = \sqrt{2 R(y)} \; y^{\mathsf T} D y . $$
所以$\int_0^1 \big( w(S_t, \bar S_t) - \sqrt{2 R(y)} \operatorname{vol} S_t \big) \, dt \le 0$。被积函数在相邻的$y_i^2$值之间的每个区间上为常数，因此它在其中某个区间上至多为0。在该区间上取$t$，有$w(S_t, \bar S_t) \le \sqrt{2 R(y)} \operatorname{vol} S_t$，这就是要证的结论。
:::

## 不等式

::: theorem thm:spc-cheeger (切赫不等式) {lean="none: this library has only the lower bound, not the upper bound"}
设$W$为所有度数均为正的相似性图，并设$\lambda_2 = \lambda_2(L_{\mathrm{sym}})$。则
$$ \frac{\lambda_2}{2} \le \varphi(G) \le \sqrt{2 \lambda_2} . $$
此外，设$g$是$L_{\mathrm{rw}}$属于$\lambda_2$的特征向量，且满足$g^{\mathsf T} D \mathbf{1} = 0$，并将顶点按$g_{v_1} \le \dots \le g_{v_n}$排序。则存在集合$\{v_1, \dots, v_j\}$且$1 \le j < n$，其电导至多为$\sqrt{2 \lambda_2}$。
:::

::: proof
左边不等式是 @lem:spc-cheeger-easy。右边不等式由第二个结论得出，我们现在来证明它。

由@thm:spc-laplacians第2部分，$L g = \lambda_2 D g$，故$R(g) = \lambda_2$。由于$g^{\mathsf T} D \mathbf{1} = 0$和$g \ne 0$，$g$不是常数。当$\lambda_2 > 0$时，条件$g^{\mathsf T} D \mathbf{1} = 0$对每个特征向量成立，因为$D^{1/2} g$和$D^{1/2} \mathbf{1}$是$L_{\mathrm{sym}}$对应不同特征值的特征向量。设$m = g_{v_r}$为$g$的加权中位数，其中$r$是满足$\operatorname{vol} \{v_1, \dots, v_r\} \ge \operatorname{vol} V / 2$的最小序号。则集合$\{ i : g_i < m \}$和$\{ i : g_i > m \}$的体积均至多为$\operatorname{vol} V / 2$。

设$z = g - m \mathbf{1}$。分式$R$的分子只含差值，因此不变。分母增大：$z^{\mathsf T} D z = g^{\mathsf T} D g - 2 m \, g^{\mathsf T} D \mathbf{1} + m^2 \operatorname{vol} V \ge g^{\mathsf T} D g$。所以$R(z) \le \lambda_2$，且$z \ne 0$。

将$z = z^+ - z^-$写成$z^+_i = \max(z_i, 0)$与$z^-_i = \max(-z_i, 0)$之差。对每条边，
$$ (z_i - z_j)^2 \ge (z^+_i - z^+_j)^2 + (z^-_i - z^-_j)^2 . $$
当$z_i$和$z_j$同号时，右边一项为0，另一项等于左边。当$z_i > 0 > z_j$时，左边为$(z_i + \lvert z_j \rvert)^2 \ge z_i^2 + z_j^2$，也就是右边。对边求和得$z^{\mathsf T} L z \ge (z^+)^{\mathsf T} L z^+ + (z^-)^{\mathsf T} L z^-$。$z^+$和$z^-$的支撑不相交，所以$z^{\mathsf T} D z = (z^+)^{\mathsf T} D z^+ + (z^-)^{\mathsf T} D z^-$。对$a_1, a_2 \ge 0$和$b_1, b_2 > 0$，有$(a_1 + a_2) / (b_1 + b_2) \ge \min(a_1 / b_1, a_2 / b_2)$。因此$z^+$和$z^-$中有一个非零，且其雷利商至多为$R(z) \le \lambda_2$。若其中一个为零，则另一个等于$\pm z$。

称这个向量为$y$。它的支撑体积至多为$\operatorname{vol} V / 2$，因此@prop:spc-sweep适用，并给出水平集$S$，满足$\varphi(S) \le \sqrt{2 \lambda_2}$。当$y = z^+$时，水平集为$\{ i : g_i > m + \sqrt t \}$，即排序中最后的顶点。当$y = z^-$时，水平集为$\{ i : g_i < m - \sqrt t \}$，即排序中最前的顶点。由于$\varphi(S) = \varphi(\bar S)$，两种情形下都有集合$\{v_1, \dots, v_j\}$，其电导至多为$\sqrt{2 \lambda_2}$。
:::

不等式两边在常数范围内都是紧的。对于超立方体$Q_d$，左边可以取到：$\lambda_2 = 2/d$和$\varphi = 1/d$。对于偶数$n$的环图$C_n$，$\lambda_2 = 1 - \cos(2\pi/n)$约为$2 \pi^2 / n^2$，而$\varphi = 2/n$约为$\sqrt{2 \lambda_2} / \pi$。所以平方根不能去掉（@exr:spc-cheeger-tight）。

对于无权$k$-正则图，$L_{\mathrm{sym}} = L / k$，且$\operatorname{vol} S = k \lvert S \rvert$。所以$\lambda_2(L_{\mathrm{sym}}) = \mu_2 / k$和$\varphi(G) = h(G) / k$，其中$\mu_2$是代数连通性，$h(G)$是D3的边扩张。该定理变为$\mu_2 / 2 \le h(G) \le \sqrt{2 k \mu_2}$，这是@thm:gmx-cheeger的$k$-正则情形。其前半部分对任意图都成立。

## 扫过

证明给出了一个算法，即**扫切法**。它需要$g = D^{-1/2} u$，其中$u$是$L_{\mathrm{sym}}$的特征向量，并需要每个集合$\{v_1, \dots, v_j\}$的电导。

::: algorithm alg:spc-sweep (扫切)
1. $u \leftarrow$取$L_{\mathrm{sym}}$属于$\lambda_2$的一个特征向量，并令$g_i \leftarrow u_i / \sqrt{d_i}$
2. 将顶点排序，使得$g_{v_1} \le \dots \le g_{v_n}$
3. $\mathit{cut} \leftarrow 0$, $\mathit{vol} \leftarrow 0$
4. 对于$j = 1, \dots, n - 1$：
5. | $\mathit{cut} \leftarrow \mathit{cut} + d_{v_j} - 2 w(v_j, \{v_1, \dots, v_{j - 1}\})$, $\mathit{vol} \leftarrow \mathit{vol} + d_{v_j}$
6. | $\varphi_j \leftarrow \mathit{cut} / \min(\mathit{vol}, \operatorname{vol} V - \mathit{vol})$
7. 返回最小集合$\{v_1, \dots, v_j\}$及其最小值$\varphi_j$
:::

第5行将$v_j$加入集合。该顶点与集合之间的边不再被切断，其余边开始被切断。每条边被读取两次，因此排序后第3至第7行共需$O(n + \lvert E \rvert)$次操作。包`spectral`中的函数`Sweep`执行第2至第7行。

```go file=examples/C5/spectral/cuts.go region=spc-sweep
in := make([]bool, g.N)
cut, vol := 0.0, 0.0
phi = make([]float64, g.N-1)
for j, v := range order[:g.N-1] {
    inside := 0.0
    for t, u := range g.Nbr[v] {
        if in[u] {
            inside += g.Wt[v][t]
        }
    }
    in[v] = true
    cut += d[v] - 2*inside
    vol += d[v]
    phi[j] = cut / math.Min(vol, total-vol)
    if phi[j] < phi[best] {
        best = j
    }
}
```

@fig:spc-cheeger对空手道俱乐部和100个随机图进行扫描。在俱乐部中，最佳扫描集合有18名成员，即俱乐部的17名军官加上第9号成员，其导纳为$10/76 = 0.1316$。定理的界限是$\lambda_2 / 2 = 0.0661$和$\sqrt{2 \lambda_2} = 0.5143$。扫描集合优于按符号划分的分割（导纳为$0.1515$），也优于成员们自己做出的分割（导纳为$0.1467$）。在@fig:spc-cuts的图上，扫描方法找到了两个群体，其导纳为$1/11 = \varphi(G)$。

::: figure fig:spc-cheeger {fig=c5-spc-cheeger width=0.95}
左图：空手道俱乐部上扫描集合$\{v_1, \dots, v_j\}$的导纳，在18名成员组成的集合处取最小值$0.1316$，Cheeger界限$0.0661$和$0.5143$以虚线表示。右图：100个模拟的连通图，每个图有10个顶点，每对顶点以概率0.4相连，边权在$[0.1, 1]$上均匀分布（种子为20261909）。导纳$\varphi(G)$（实心）和最佳扫描集合的导纳（空心）随$\lambda_2$的变化，位于曲线$\lambda / 2$与$\sqrt{2 \lambda}$之间。扫描方法在62个图中找到了$\varphi(G)$，并且在所有图中，其结果最多是$\varphi(G)$的$1.5055$倍。
:::

随机图始终远在界限之内。其中$\varphi(G)$与$\lambda_2 / 2$的比值最小为$1.1385$，而扫描结果远低于$\sqrt{2 \lambda_2}$。该定理是一个最坏情况的上界。在使用聚类的图中，扫描结果常常接近最优集合，且只需计算一个特征向量和一次排序，而寻找$\varphi(G)$是NP难问题。

本章未涉及三个问题：如何根据理论选择图、谱聚类在点数增多时的表现，以及Cheeger不等式如何推广到$k$个群。von Luxburg[@vonluxburg2007]的教程综述了前两个问题。Chung[@chung1997]的著作深入讨论了图的导纳和特征值。

::: check chk:spc-cheeger
1. 证明 $\varphi(S) \le \operatorname{Ncut}(S, \bar S) \le 2 \varphi(S)$。
2. 为什么必须在证明@thm:spc-cheeger中，先用加权中位数$m$平移$g$，再把它分成$z^+$和$z^-$？
3. 一个图满足$\lambda_2(L_{\mathrm{sym}}) = 0.02$。关于$\varphi(G)$，Cheeger不等式说了什么？
:::
