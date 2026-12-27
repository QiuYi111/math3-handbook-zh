---
title: $\mathbb{R}^n$中的压缩原理
---

要在某点附近求反函数，当$\mathbf{y}$接近$\mathbf{f}(\mathbf{a})$时，必须把方程$\mathbf{f}(\mathbf{x}) = \mathbf{y}$对$\mathbf{x}$解出来。一般没有解的公式。我们把这个方程写成不动点问题$\mathbf{x} = \mathbf{g}(\mathbf{x})$，并用N1（@thm:contraction-fixed-point）中的压缩原理。在N1中，该原理用于闭区间。这里我们在$\mathbb{R}^n$的闭集上证明它。证明相同，只把绝对值换成范数。

## 定理

设 $E \subseteq \mathbb{R}^n$。映射 $\mathbf{g} \colon E \to \mathbb{R}^n$ 是压缩映射，当且仅当存在一个数 $L$，使得 $0 \le L < 1$。
$$ \lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert \quad \text{for all } \mathbf{x}, \mathbf{y} \in E . $$ {#eq:inv-contraction}
这就是@def:contraction，范数取$\mathbb{R}^n$中的范数。$L$是$\mathbf{g}$的压缩常数。压缩映射连续：若$\mathbf{x}_k \to \mathbf{x}$，则$\lVert \mathbf{g}(\mathbf{x}_k) - \mathbf{g}(\mathbf{x}) \rVert \le L \lVert \mathbf{x}_k - \mathbf{x} \rVert \to 0$。

::: theorem thm:contraction-rn ($\mathbb{R}^n$中的压缩映射定理)
设$E$是$\mathbb{R}^n$的非空闭集，设$\mathbf{g} \colon E \to E$是常数为$L < 1$的压缩映射。则：

1. 映射$\mathbf{g}$在$E$中恰好有一个不动点$\mathbf{p}$；
2. 对每个$E$中的$\mathbf{x}_0$，序列$\mathbf{x}_{k+1} = \mathbf{g}(\mathbf{x}_k)$收敛到$\mathbf{p}$；
3. 误差满足
$$ \lVert \mathbf{x}_k - \mathbf{p} \rVert \le \frac{L^k}{1 - L} \, \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert \quad \text{for all } k \ge 0 . $$ {#eq:inv-contraction-error}
:::

::: proof
映射$\mathbf{g}$把$E$映入$E$，所以所有点$\mathbf{x}_k$都在$E$中。由@eq:inv-contraction，有$\lVert \mathbf{x}_{j+1} - \mathbf{x}_j \rVert \le L \lVert \mathbf{x}_j - \mathbf{x}_{j-1} \rVert$，归纳可得$\lVert \mathbf{x}_{j+1} - \mathbf{x}_j \rVert \le L^j d$，其中$d = \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert$。当$m > k$时，三角不等式给出
$$ \lVert \mathbf{x}_m - \mathbf{x}_k \rVert \le \sum_{j=k}^{m-1} \lVert \mathbf{x}_{j+1} - \mathbf{x}_j \rVert \le d \, (L^k + L^{k+1} + \dots + L^{m-1}) \le \frac{L^k}{1 - L} \, d . $$
右边当$k \to \infty$时趋近于$0$，所以$(\mathbf{x}_k)$是柯西序列。由@prop:top-cauchy-complete可知它收敛于$\mathbb{R}^n$中的点$\mathbf{p}$，由于$E$是闭集，因此$\mathbf{p}$在$E$中（@prop:top-closed-sequences）。映射$\mathbf{g}$是连续的，所以
$$ \mathbf{g}(\mathbf{p}) = \lim_{k \to \infty} \mathbf{g}(\mathbf{x}_k) = \lim_{k \to \infty} \mathbf{x}_{k+1} = \mathbf{p} . $$
所以$\mathbf{p}$是不动点。若$\mathbf{q}$是$E$中的另一个不动点，则$\lVert \mathbf{p} - \mathbf{q} \rVert = \lVert \mathbf{g}(\mathbf{p}) - \mathbf{g}(\mathbf{q}) \rVert \le L \lVert \mathbf{p} - \mathbf{q} \rVert$。由于$L < 1$，必有$\lVert \mathbf{p} - \mathbf{q} \rVert = 0$。这就证明了第1和第2部分。对第3部分，在$\lVert \mathbf{x}_m - \mathbf{x}_k \rVert$的界中令$m \to \infty$。范数连续，所以$\lVert \mathbf{p} - \mathbf{x}_k \rVert \le L^k d/(1 - L)$。
:::

::: lean thm:contraction-rn
:::

界@eq:inv-contraction-error只用到第一步和常数$L$。所以在计算之前，你就知道达到给定精度需要多少步。定理的两个条件都重要。集合$E$必须闭：映射$\mathbf{x} \mapsto \mathbf{x}/2$把集合$\{\mathbf{x} : 0 < \lVert \mathbf{x} \rVert \le 1\}$压缩到自身，但在其中没有不动点，因为它的迭代极限$\mathbf{0}$不在集合里。并且$\mathbf{g}$必须把$E$映入$E$，否则迭代可能离开界成立的集合。

## 导数的界

怎样求压缩常数？在N1中，区间上的界$|g'| \le L$给出一个（@prop:num-derivative-contraction）。在$\mathbb{R}^n$中，雅可比矩阵的算子范数代替$|g'|$，第五章的中值不等式（@thm:mean-value-inequality）代替中值定理。它需要凸集，而闭球是凸的。

::: proposition prop:inv-derivative-contraction (导数的界给出压缩映射)
设$U \subseteq \mathbb{R}^n$是开集，设$\mathbf{g} \colon U \to \mathbb{R}^n$可微，且闭球$\bar B = \bar B(\mathbf{c}, r)$含于$U$。假设存在数$L < 1$，满足
$$ \lVert D\mathbf{g}(\mathbf{x}) \rVert \le L \quad \text{for all } \mathbf{x} \in \bar B, \qquad \text{and} \qquad \lVert \mathbf{g}(\mathbf{c}) - \mathbf{c} \rVert \le (1 - L) \, r . $$
则$\mathbf{g}$把$\bar B$映入$\bar B$，并且是$\bar B$上常数为$L$的压缩映射。所以$\mathbf{g}$在$\bar B$中恰有一个不动点。
:::

::: proof
对$\bar B$中的$\mathbf{x}, \mathbf{y}$，线段$[\mathbf{x}, \mathbf{y}]$含于$\bar B$，因为球是凸的。中值不等式给出$\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$。对$\bar B$中的$\mathbf{x}$，
$$ \lVert \mathbf{g}(\mathbf{x}) - \mathbf{c} \rVert \le \lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{c}) \rVert + \lVert \mathbf{g}(\mathbf{c}) - \mathbf{c} \rVert \le L r + (1 - L) r = r . $$
所以$\mathbf{g}(\mathbf{x})$在$\bar B$中。闭球是一个闭集，而@thm:contraction-rn给出了不动点。
:::

::: lean prop:inv-derivative-contraction
:::

第二个条件说的是中心移动不太远。如果$\mathbf{g}$把中心移动超过$(1 - L)r$，球就可能太小，装不下不动点。

::: example ex:inv-contraction-system (用迭代求解的方程组)
我们来解方程组
$$ x = \tfrac12 \sin(x + y), \qquad y = \tfrac12 \cos(x - y) . $$
它说的是对$\mathbf{g}(x, y) = \big(\tfrac12 \sin(x + y), \ \tfrac12 \cos(x - y)\big)$有$\mathbf{x} = \mathbf{g}(\mathbf{x})$。雅可比矩阵是
$$ D\mathbf{g}(x, y) = \frac12 \begin{bmatrix} c & c \\ s & -s \end{bmatrix}, \qquad c = \cos(x + y), \quad s = \sin(x - y) . $$
对于一个向量 $\mathbf{h} = (h_1, h_2)$，
$$ \lVert D\mathbf{g}(x, y)\mathbf{h} \rVert^2 = \tfrac14 \big( c^2 (h_1 + h_2)^2 + s^2 (h_1 - h_2)^2 \big) \le \tfrac14 \big( (h_1 + h_2)^2 + (h_1 - h_2)^2 \big) = \tfrac12 \lVert \mathbf{h} \rVert^2 . $$
因此，在每一点处都有$\lVert D\mathbf{g}(x, y) \rVert \le 1/\sqrt{2}$。用各元素平方和的平方根来估计@prop:operator-norm-bound，只能得到$\big(\tfrac14(2c^2 + 2s^2)\big)^{1/2} \le 1/\sqrt2 \cdot \sqrt2 = 1$，它不小于$1$。这里需要的是算子范数本身。

平面$\mathbb{R}^2$是闭的，也是凸的，所以由$L = 1/\sqrt2 \approx 0.7071$中的平均不等式，$\mathbf{g}$是$\mathbb{R}^2$上的压缩映射。@thm:contraction-rn说明该方程组恰有一个解$\mathbf{p}$。由$\mathbf{x}_0 = (0, 0)$，迭代序列为

| $k$ | $x_k$ | $y_k$ |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 0.5 |
| 2 | 0.23971 | 0.43879 |
| 3 | 0.31381 | 0.49012 |
| 4 | 0.36005 | 0.49225 |
| 5 | 0.37640 | 0.49564 |

且它们收敛到$\mathbf{p} \approx (0.386451, 0.496951)$。这里$\lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert = 0.5$，因此由@eq:inv-contraction-error得$\lVert \mathbf{x}_k - \mathbf{p} \rVert \le 1.7071 \cdot 0.7071^k$。要使误差小于$10^{-6}$，需要$k \ge 42$。从$k = 15$起，实际误差小于$10^{-6}$：上界可靠，但并非最优。@fig:inv-contraction-balls画出了这个上界给出的闭球。每个球都包含其后所有的迭代点和不动点。
:::

::: figure fig:inv-contraction-balls {fig=n2-contraction-balls width=0.6}
这是兰兰从$\mathbf{x}_0 = (0, 0)$出发，对压缩映射$\mathbf{g}(x, y) = \big(\tfrac12\sin(x + y), \tfrac12\cos(x - y)\big)$在$k = 0, \dots, 4$时的迭代，以及以$\mathbf{x}_k$为心、半径为$L^k \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert/(1 - L)$的闭球，其中$L = 1/\sqrt2$。这些球层层嵌套，并逼近不动点$\mathbf{p}$。
:::

::: check chk:inv-contraction
1. 设$\mathbf{g}(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$，其中$A = \begin{bmatrix} 0.3 & 0.4 \\ 0 & 0.3 \end{bmatrix}$，$\mathbf{b} = (1, 1)$。证明$\lVert A \rVert < 1$，并求出$\mathbf{g}$的不动点。
2. $\mathbb{R}^n$上的一个压缩映射有$L = 0.5$，它的第一步长度为$\lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert = 2$。要满足@eq:inv-contraction-error中误差小于$10^{-3}$，需要多少步？
:::
