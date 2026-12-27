---
title: 利用谱研究染色与独立数
---

色数和独立数很难计算，但特征值很容易计算，并且能给出两者的界。本节最后给出Turán定理的谱形式。

## 色数的上界

贪心算法能用$\Delta + 1$种颜色给每个图染色。H. S. Wilf把$\Delta$换成了$\lambda_1$，后者总不会更大[@wilf1967]。

::: theorem thm:gmx-wilf (Wilf界) {lean="none: needs the Rayleigh quotient for the largest eigenvalue and critical subgraphs; the proof is long"}
每个图$G$都满足$\chi(G) \le 1 + \lambda_1(G)$。
:::

::: proof
由塞凯赖什-威尔夫定理（@thm:vcol-szekeres-wilf），对图$G$的每个诱导子图$H$，都有$\chi(G) \le 1 + \max_H \delta(H)$。对每个这样的$H$，最小度不超过平均度，而由@thm:gmx-degree-bounds知，平均度不超过$\lambda_1(H)$。取$i = 1$并用@thm:gmx-interlacing，得$\lambda_1(H) \le \lambda_1(G)$。
:::

对$K_n$和奇圈，这个界是精确的：$\lambda_1 = n - 1$和$\lambda_1 = 2$。对星形图$K_{1,n-1}$，它给出$1 + \sqrt{n - 1}$，比$\Delta + 1 = n$好得多，但仍远高于$\chi = 2$。

## 下界

用$k$种颜色将$V$分成$k$个独立集。A. J. 霍夫曼证明了特征值限制了这种划分的效果[@hoffman1970]。

::: theorem thm:gmx-hoffman (霍夫曼界) {lean="none: rests on the interlacing of eigenvalues, which is not in Mathlib"}
每张至少含一条边的图$G$都满足
$$ \chi(G) \ge 1 - \frac{\lambda_1}{\lambda_n} . $$
:::

::: proof
因为$\operatorname{tr} A = 0$且$A \ne 0$，所以$\lambda_n < 0$。由@eq:gmx-perron-chain可知，$\lambda_1$有一个单位特征向量$\mathbf{x}$，对所有$v$满足$x_v \ge 0$。设$V_1, \dots, V_k$是用$k = \chi(G)$种颜色着色时得到的各个色类。设$S$为$n \times k$矩阵，其第$j$列在$V_j$上取$\mathbf{x}$，其余位置为 0。去掉零列后，还剩$k' \le k$列。这些列的支持集互不相交，所以$S^{\mathsf T}S$是对角矩阵$E$，其对角元都为正。矩阵$Q = SE^{-1/2}$的列相互正交，$C = Q^{\mathsf T}AQ$是$k'$阶对称矩阵。

每个$V_j$都是独立集，因此$C$的对角元为 0，且$\operatorname{tr} C = 0$。令$\mathbf{w} = E^{1/2}\mathbf{1}$。则$Q\mathbf{w} = S\mathbf{1} = \mathbf{x}$，所以$C\mathbf{w} = Q^{\mathsf T}A\mathbf{x} = \lambda_1 Q^{\mathsf T}Q\mathbf{w} = \lambda_1\mathbf{w}$。所以$\lambda_1$是$C$的特征值。对单位向量$\mathbf{y}$，向量$Q\mathbf{y}$也是单位向量，并且由@thm:rayleigh得$\mathbf{y}^{\mathsf T}C\mathbf{y} = (Q\mathbf{y})^{\mathsf T}A(Q\mathbf{y}) \ge \lambda_n$。所以$C$的另外$k' - 1$个特征值都不小于$\lambda_n$，并且
$$ 0 = \operatorname{tr} C \ge \lambda_1 + (k' - 1)\lambda_n . $$
除以$-\lambda_n > 0$：$k \ge k' \ge 1 - \lambda_1/\lambda_n$。
:::

对于二部图，$\lambda_n = -\lambda_1$，上界为 2。对于彼得森图，该界为$1 + 3/2$，因此$\chi \ge 3$。Brooks 定理（@thm:vcol-brooks）给出$\chi \le 3$，所以$\chi = 3$。

对于正则图，可以用一个简短的论证来估计独立数。这就是 **比值界**，同样归功于 Hoffman。

::: theorem thm:gmx-ratio-bound (比值界限) {lean="none: needs the Rayleigh quotient on the sorted eigenvalues of a graph; the proof is long"}
设$G$是含$n$个顶点的$k$-正则图，且至少有一条边。则
$$ \alpha(G) \le \frac{n\,(-\lambda_n)}{k - \lambda_n} . $$ {#eq:gmx-ratio-bound}
:::

::: proof
设$S$是含$s$个顶点的独立集，并令$\mathbf{x} = \mathbf{1}_S - \frac{s}{n}\mathbf{1}$，其中$\mathbf{1}_S$在$S$上取 1，其余位置为 0。因为$S$是独立集，所以$\mathbf{1}_S^{\mathsf T}A\mathbf{1}_S = 0$。因为$G$是$k$-正则图，所以$A\mathbf{1} = k\mathbf{1}$。因此
$$ \mathbf{x}^{\mathsf T}A\mathbf{x} = 0 - 2\frac{s}{n} \cdot ks + \frac{s^2}{n^2} \cdot kn = -\frac{ks^2}{n} , \qquad \mathbf{x}^{\mathsf T}\mathbf{x} = s - \frac{s^2}{n} = \frac{s(n - s)}{n} . $$
由@thm:rayleigh，得$\mathbf{x}^{\mathsf T}A\mathbf{x} \ge \lambda_n\mathbf{x}^{\mathsf T}\mathbf{x}$。所以$-ks \ge \lambda_n(n - s)$，即$s(k - \lambda_n) \le -\lambda_n n$。
:::

彼得森图有$n = 10$、$k = 3$和$\lambda_n = -2$。比值界给出$\alpha \le 20/5 = 4$，且$\alpha = 4$。对于$C_7$，有$\lambda_7 = 2\cos(6\pi/7) \approx -1.80$，将$3.32$代入该界得$\alpha \le 3$，这个界是精确的。由于$\chi \ge n/\alpha$，比值界对正则图给出$\chi \ge 1 - k/\lambda_n$，这再次是 Hoffman 界。

## 谱 Turán 定理

Turán 定理（@thm:tur-turan）给出了不含$K_{r+1}$的图的边数上界。Wilf 利用 Motzkin–Straus 定理（@thm:tur-motzkin-straus）证明了$\lambda_1 \le n\left(1 - \frac1\omega\right)$，其中$\omega$是团数 [@wilf1986]。V. Nikiforov 证明了更强的界$\lambda_1^2 \le 2m\left(1 - \frac1\omega\right)$ [@nikiforov2002]。我们不加证明地陈述这两个结果。由于$\lambda_1 \ge 2m/n$，两者都能推出$m \le \left(1 - \frac1\omega\right)\frac{n^2}{2}$，即 Turán 定理的界。

::: check chk:gmx-bounds
1. 计算立方体$Q_3$的比值界，取$\lambda_8 = -3$。这个界是精确的吗？
2. Hoffman 界对$K_{p,q}$给出 2。Wilf 界给出什么？
3. 证明 Wilf 界和 Hoffman 界对$K_n$一致。
:::
