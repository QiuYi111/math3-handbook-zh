---
title: 正定矩阵的空间
---

协方差矩阵和可逆的 Gram 矩阵，以及扩散张量，都是正定对称$n \times n$矩阵所成空间$\mathcal{P}_n$中的点。对$V, W \in \operatorname{Sym}(n) = T_A\mathcal{P}_n$，令
$$ \langle V, W \rangle_A = \operatorname{tr} (A^{-1} V A^{-1} W) . $$ {#eq:rsym-spd-metric}
这就是**仿射不变度量**，其范数由@ex:rsym-inverse给出。这个名称来自它在$\mathbb{R}^n$的每种坐标变换下不变，这类变换作用为$A \mapsto gAg^{\mathsf{T}}$。

::: theorem thm:rsym-spd (正定矩阵)
设$n \ge 1$，设$G$为$1$在$\mathrm{GL}(n, \mathbb{R})$上的分量。

1. 映射$A \mapsto gAg^{\mathsf{T}}$（其中$g \in \mathrm{GL}(n, \mathbb{R})$）是等距映射，且$G$是传递的。$\mathcal{P}_n = G/\mathrm{SO}(n)$是对称空间，其对称映射为$s_P(A) = PA^{-1}P$。
2. 对于$\exp_1(V) = e^V$，恰好存在一条测地线$A, B \in \mathcal{P}_n$，满足$\gamma$与$\gamma(0) = A$及$\gamma(1) = B$：
$$ \gamma(t) = A^{1/2} \big( A^{-1/2} B A^{-1/2} \big)^t A^{1/2} , \qquad d(A, B) = \Big( \sum_{i=1}^n (\log \lambda_i)^2 \Big)^{1/2} , $$ {#eq:rsym-spd-distance}
其中$\lambda_1, \dots, \lambda_n$是$A^{-1}B$的特征值。
3. 在点$1$处有$R(V, W)Z = -\frac{1}{4}[[V, W], Z]$，所以对正交规范基$V, W$有$K(V, W) = \frac{1}{4} \operatorname{tr} \big( [V, W]^2 \big) \le 0$。空间$\mathcal{P}_n$是哈达玛流形。
:::

::: proof
*第一部分。* 对$A' = gAg^{\mathsf{T}}$和$V' = gVg^{\mathsf{T}}$可知$A'^{-1}V' = (g^{\mathsf{T}})^{-1}A^{-1}Vg^{\mathsf{T}}$。因此迹相等。每个$A \in \mathcal{P}_n$可写成$gg^{\mathsf{T}}$，其中$g = A^{1/2} = \exp(\frac{1}{2}\log A) \in G$。由@ex:rsym-inverse可知$s_1(A) = A^{-1}$是点$1$处的对称映射。由@eq:rsym-conjugate和$\varphi(A) = P^{1/2}AP^{1/2}$可得$s_P(A) = PA^{-1}P$。

设$\sigma(g) = (g^{\mathsf{T}})^{-1}$在$G$上。在$G$上行列式为正，因此$G^\sigma = G \cap \mathrm{O}(n) = \mathrm{SO}(n)$。这同时也是$1$的稳定子。所以$(G, \mathrm{SO}(n))$是一个对称对，$\mathfrak{p} = \operatorname{Sym}(n)$，且$G/\mathrm{SO}(n) \to \mathcal{P}_n$、$g \mapsto gg^{\mathsf{T}}$由@thm:lgp-homogeneous构成微分同胚。元素$X \in \mathfrak{p}$是切向量。
$$ \tfrac{d}{dt}\Big|_{t=0} e^{tX} \cdot 1 \cdot (e^{tX})^{\mathsf{T}} = 2X . $$ {#eq:rsym-two}

*第三部分：曲率。* 设 $V = 2X$，$W = 2Y$ 和 $Z = 2T$。由 @eq:rsym-curvature 得 $R(V, W)Z = -2[[X, Y], T] = -\frac{1}{4}[[V, W], Z]$。对于正交归一的 $V, W$
$$ K(V, W) = -\tfrac{1}{4}\operatorname{tr}([[V, W], W]V) = -\tfrac{1}{4}\operatorname{tr}([V, W][W, V]) = \tfrac{1}{4}\operatorname{tr}([V, W]^2) . $$
矩阵$C = [V, W]$是反对称的，因此$\operatorname{tr}(C^2) = -\operatorname{tr}(CC^{\mathsf{T}}) \le 0$。由齐次性可知，不存在正的截曲率。

*第二部分。* 由@thm:rsym-curvature和@eq:rsym-two可知，从$1$出发、速度为$V = 2X$的测地线是$e^{tX}e^{tX} = e^{tV}$。因此$\exp_1(V) = e^V$。由谱定理，$V \mapsto e^V$是从$\operatorname{Sym}(n)$到$\mathcal{P}_n$的双射，逆映射为$\log$。因此从$1$到$B$恰有一条测地线，即$B^t$。它是最短路径，且$d(1, B) = |\log B|$是$(\log \lambda_i)^2$（即$B$的特征值的平方和）的根。由$g = A^{1/2}$给出的等距变换把它移到$A$上。矩阵$A^{-1/2}BA^{-1/2}$与$A^{-1}B$有相同的特征值。由@thm:chad-cartan-hadamard知，$\exp_1$是覆叠映射。它是单射，因此$\mathcal{P}_n$是单连通的，且是哈达玛流形。
:::

曲率中的数值$\frac{1}{4}$来自@eq:rsym-two中的因子$2$。@fig:rsym-cone展示了$n = 2$的空间。

::: figure fig:rsym-cone {fig=g8-rsym-cone width=0.85}
锥面$\mathcal{P}_2$，坐标为$x = \frac{1}{2}(a_{11} - a_{22})$、$y = a_{12}$、$z = \frac{1}{2}(a_{11} + a_{22})$，因此$\det A = z^2 - x^2 - y^2$。表面为$\det A = 1$，延伸至距基点$1$的距离$1.6$为止。曲线是$e^{tV}$从$1$出发的测地线。对于$\operatorname{tr} V = 0$（蓝色）的曲线，它们保持在表面内。虚线表示$e^t \cdot 1$。锥面的前部被去掉。
:::

## 分离行列式

::: proposition prop:rsym-spd-one (行列式为 1)
设 $n \ge 2$ 和 $\mathcal{P}_n^1 = \{A \in \mathcal{P}_n : \det A = 1\}$。

1. 映射$(t, A) \mapsto e^{t/\sqrt{n}}A$是从$\mathbb{R} \times \mathcal{P}_n^1$到$\mathcal{P}_n$的等距映射。
2. $\mathcal{P}_n^1 = \mathrm{SL}(n, \mathbb{R})/\mathrm{SO}(n)$是一个非紧型对称空间且是哈达玛流形。
:::

::: proof
*第一部分。* 逆映射是$B \mapsto (\frac{1}{\sqrt{n}}\log\det B, (\det B)^{-1/n}B)$。$\mathcal{P}_n^1$在$A$处的切向量是满足$\operatorname{tr}(A^{-1}V) = 0$的$V$。该映射的导数把$(r, V)$映为$A' = e^{t/\sqrt{n}}A$处满足$A'^{-1}V' = \frac{r}{\sqrt{n}} + A^{-1}V$的向量$V'$。其平方的迹是$r^2 + |V|_A^2$。

*第二部分。* 乘积的因子是全测地的，在这里是闭的，并且对满足$\det P = 1$的$s_P$，$\mathcal{P}_n^1$映到自身。因此$\mathcal{P}_n^1$是对称空间。它通过$\log$与$\{V \in \operatorname{Sym}(n) : \operatorname{tr} V = 0\}$微分同胚，因此是哈达玛流形。每个$g \in \mathrm{SL}(n, \mathbb{R})$都形如$(gg^{\mathsf{T}})^{1/2}k$，其中$k \in \mathrm{SO}(n)$。因此该群是连通的，而@thm:rsym-spd的证明给出了满足$\mathfrak{p} = \{X \in \operatorname{Sym}(n) : \operatorname{tr} X = 0\}$的配对。由于没有正截面曲率，$\operatorname{Ric}(X, X) = 0$成立当且仅当对所有$Y \in \mathfrak{p}$都有$[X, Y] = 0$。此时$X$是$1$的倍数，迹为$0$，所以$X = 0$。因此$\operatorname{Ric} < 0$。
:::

::: example ex:rsym-spd2 (二阶情形)
在$\mathcal{P}_2^1$的点$1$处，令$V = \frac{1}{\sqrt{2}}\operatorname{diag}(1, -1)$和$W = \frac{1}{\sqrt{2}}\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$。它们正交归一，因为$\operatorname{tr} V^2 = \operatorname{tr} W^2 = 1$。$[V, W] = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$的平方的迹是$-2$。因此$K(V, W) = -\frac{1}{2}$，且$\mathcal{P}_2^1$是所有长度都乘以$\sqrt{2}$的双曲平面。

距离一致。矩阵$g = \operatorname{diag}(e^{1/2}, e^{-1/2})$将$i$移到$ei$，在$\mathbb{H}^2$中移动的距离为$1$。在$\mathcal{P}_2^1$中，它将$1$移到$\operatorname{diag}(e, \frac{1}{e})$，移动的距离为$\sqrt{1 + 1} = \sqrt{2}$。
:::

沿测地线，行列式为 $\det \gamma(t) = (\det A)^{1-t}(\det B)^t$（@exr:rsym-determinant）。从 $A$ 到 $B$ 的直线段中间的行列式更大，如 @fig:rsym-ellipses 所示。

::: figure fig:rsym-ellipses {fig=g8-rsym-ellipses width=1.0}
从$A$到$B$，画成椭圆$\{A^{1/2}u : |u| = 1\}$。两者面积都是$\pi$，半轴为$2$和$\frac{1}{2}$，长轴夹角为$60°$。上图：@eq:rsym-spd-distance在$t = 0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1$处的测地线。所有面积都是$\pi$。下图：线段$(1 - t)A + tB$。其中间椭圆的面积是$1.907\pi$。
:::

## 其他矩阵空间

同样的步骤给出表中的各个空间。在$G/K$一列中，对合是$g \mapsto DgD$，其中$D$是对角符号矩阵；或是$g \mapsto \bar{g}$；或是交换两个因子。

| 空间 | $G/K$ | 维数 | 秩 | 对偶空间 |
| --- | --- | --- | --- | --- |
| 球面 $S^n$ | $\mathrm{SO}(n + 1)/\mathrm{SO}(n)$ | $n$ | $1$ | $\mathbb{H}^n$ |
| $\mathbb{C}P^n$ | $\mathrm{SU}(n + 1)/\mathrm{S}(\mathrm{U}(1) \times \mathrm{U}(n))$ | $2n$ | $1$ | $\mathrm{SU}(1, n)/K$ |
| $\mathbb{R}^{p+q}$ 中的有向 $p$维平面 | $\mathrm{SO}(p + q)/(\mathrm{SO}(p) \times \mathrm{SO}(q))$ | $pq$ | $\min(p, q)$ | $\mathrm{SO}(p, q)_0/K$ |
| 群 $\mathrm{SU}(n)$ | $\mathrm{SU}(n)^2/\mathrm{SU}(n)$ | $n^2 - 1$ | $n - 1$ | $\mathrm{SL}(n, \mathbb{C})/\mathrm{SU}(n)$ |
| $\mathrm{SU}(n)/\mathrm{SO}(n)$ | 相同 | $\frac{(n - 1)(n + 2)}{2}$ | $n - 1$ | $\mathcal{P}_n^1$ |

下一节定义秩。最后一行是$\mathcal{P}_n^1$的$\mathfrak{g}^*$：由$U + iX$构成，其中$U$反对称、$X$对称、迹为$0$，它们构成$\mathfrak{su}(n)$。

::: check chk:rsym-spd
1. 计算 $\mathcal{P}_2$ 和 $\mathcal{P}_3$ 中的 $d(1, 4 \cdot 1)$。
2. 对于哪个$V, W \in \operatorname{Sym}(n)$，$K(V, W) = 0$在点$1$处？
3. 当 $B = 4 \cdot 1$ 时和当 $B = \operatorname{diag}(1, 4)$ 时，线段$(1 - t) \cdot 1 + tB$按参数是否是测地线？
:::
