---
title: 变分法中的流形
---

设$\mathbf{G}(n, m)$是$\mathbb{R}^n$中全体$m$维子空间构成的集合。对$S \in \mathbf{G}(n, m)$，令$P_S$为到$S$的正交投影。把$S$与矩阵$P_S$等同起来。满足$P^T = P$、$P^2 = P$且迹为$m$的矩阵$P$构成一个闭且有界的矩阵集合，所以$\mathbf{G}(n, m)$是紧度量空间。我们使用范数$|A| = \sqrt{\operatorname{tr}(A^T A)}$。于是$|P_S|^2 = m$，并且
$$ |P_S - P_T|^2 = 2m - 2 \operatorname{tr}(P_S P_T) = 2 \operatorname{tr}(P_S P_{T^\perp}) . $$ {#eq:vrfd-plane-distance}
对平面内夹角为$\beta$的两条直线，这个值等于$2 \sin^2 \beta$。

::: definition def:vrfd-varifold (变分法中的流) {lean="none: Mathlib has no varifolds"}
$U$中的一个$m$维**变分流形**，是$U \times \mathbf{G}(n, m)$上的Radon测度$V$。它的*权*是$U$上的Radon测度$\lVert V \rVert$，满足
$$ \lVert V \rVert(A) = V(A \times \mathbf{G}(n, m)) . $$ {#eq:vrfd-weight}
序列$V_j$收敛于$V$，是指$\int \psi \, dV_j \to \int \psi \, dV$对每个$\psi \in C_c(U \times \mathbf{G}(n, m))$都成立。
:::

集合的权就是它的*质量*。$\lVert V \rVert$的支集是$U$中承载这个权的最小相对闭集。因子$\mathbf{G}(n, m)$是紧的，所以当$V_j \to V$时，$\lVert V_j \rVert \to \lVert V \rVert$弱*收敛：取不依赖于$S$的函数$\psi$。

曲面的测度给出变分流形。设$M \subset U$是$m$-可求长的，$\theta \colon M \to (0, \infty)$可测，并且对每个紧集$K \subset U$，有$\int_{M \cap K} \theta \, d\mathcal{H}^m < \infty$。集合$M$几乎处处有切平面。为此，把$M$分成可数多个部分，每部分都包含在$U$的紧子集内，并且对某个$i$有$\theta \ge \frac1i$。每部分的测度有限，@thm:rcfb-tangent对它适用；各部分的切平面在重叠处相同，即@cor:rcfb-locality成立。

::: definition def:vrfd-rectifiable (可求长变分流形与整系数变分流形) {lean="none: Mathlib has no varifolds"}
设$M$和$\theta$如上所述。测度$V = \mathbf{v}(M, \theta)$与
$$ \int \psi \, dV = \int_M \psi(x, T_xM) \, \theta(x) \, d\mathcal{H}^m(x) \qquad \text{for } \psi \in C_c(U \times \mathbf{G}(n, m)) $$ {#eq:vrfd-rectifiable}
是一个**可度量变分集**，其*重数*为$\theta$。若$\theta(x)$在$\mathcal{H}^m$-几乎处处对$x \in M$是正整数，则称为*积分变分集*。我们记$\mathbf{v}(M)$为$\theta = 1$。
:::

它的权是$\lVert V \rVert = \theta \, \mathcal{H}^m \llcorner M$。权决定变分流形。由@thm:rcfb-tangent以及$\theta$的勒贝格点，@def:hcov-density的密度$\Theta^m(\lVert V \rVert, x)$在几乎每个$x \in M$处等于$\theta(x)$。所以，除去一个零测集，$M$就是密度为正的点的集合。可求长变分流形除多重曲面外不再包含别的信息。一般的变分流形则包含更多信息，取极限就会得到这样的变分流形。

::: example ex:vrfd-zigzag (锯齿线的极限)
设$Z_k \subset \mathbb{R}^2$是锯齿函数在$[0, 1]$上的图像，锯齿的斜率为$\pm 1$，齿数为$k$，齿高为$\frac{1}{2k}$，如图@fig:vrfd-zigzag所示。设$S_+$和$S_-$是过点$0$的直线，它们与水平方向的夹角分别为$45°$和$-45°$。集合$Z_k$逼近线段$I = [0, 1] \times \{0\}$。每个集合的长度都是$\sqrt2$，其中一半沿方向$S_+$，一半沿方向$S_-$。对$\psi \in C_c(\mathbb{R}^2 \times \mathbf{G}(2, 1))$，有
$$ \int \psi \, d\mathbf{v}(Z_k) \to \int_I \sqrt2 \cdot \frac{\psi(x, S_+) + \psi(x, S_-)}{2} \, d\mathcal{H}^1(x) , $$ {#eq:vrfd-zigzag}
因为$\psi$一致连续。所以极限$V$的权是$\sqrt2 \, \mathcal{H}^1 \llcorner I$，并且在$I$的每一点处，它有两个方向$S_+$和$S_-$，各占一半。数$\sqrt2$和这两个方向记下了锯齿的信息。极限不可求长，因为在几乎每一点处，可求长变分流形只有一个方向，即它的集合的切方向。在这里，这个方向应取$I$的方向，它的份额是$0$。
:::

::: figure fig:vrfd-zigzag {fig=n20-vrfd-zigzag width=0.95}
齿数分别为$2$、$4$、$8$、斜率为$\pm 1$的三条锯齿线，以及它们的极限。这些集合趋于一条线段，但每条锯齿线的长度都是$\sqrt2$。在极限中，线段上的每一点都带有两个方向。
:::

把它与其他极限比较。锯齿函数一致收敛到$0$，它的导数只有弱极限。作为有限周长集合，锯齿线以下的区域趋于$I$以下的区域，极限的周长缩小为原来的$\sqrt2$倍。变分流形保留了全部质量。对紧集$K \subset U$和开集$W \Subset U$，@prop:hcov-weak-limits给出
$$ \limsup_j \lVert V_j \rVert(K) \le \lVert V \rVert(K) , \qquad \liminf_j \lVert V_j \rVert(W) \ge \lVert V \rVert(W) , $$ {#eq:vrfd-weights-limit}
若集合的边界携带权$0$，即权由$V$给出，那么两种情况都取等号。

::: pitfall pit:vrfd-cancel (变分流形不会相互抵消)
取一个圆盘两次，方向相反。这两个流的和是$0$。这两个变分流形的和是一个重数为$2$的圆盘。对两层薄膜来说，这是对的。代价是变分流形没有边界算子。下一节中，我们通过一阶变分来确定变分流形的边界。
:::

## 在微分同胚下的像

设$\varphi \colon U \to U'$是$C^1$类的微分同胚。在点$x$处，它把平面$S$映射到平面$D\varphi(x) S$，并把$S$中的$m$维体积乘以
$$ J_S \varphi(x) = \sqrt{\det \big( D\varphi(x) \tau_i \cdot D\varphi(x) \tau_j \big)_{i, j \le m}} , $$ {#eq:vrfd-jacobian}
其中$\tau_1, \dots, \tau_m$是$S$的正交归一基（@def:arco-jacobian）。*像*$\varphi_\# V$是$U'$中的变分流形，由
$$ \int \psi \, d(\varphi_\# V) = \int \psi \big( \varphi(x), D\varphi(x) S \big) \, J_S \varphi(x) \, dV(x, S) . $$ {#eq:vrfd-image}

::: proposition prop:vrfd-image (曲面的图像) {lean="none: Mathlib has no varifolds"}
如果$V = \mathbf{v}(M, \theta)$是可求长的，那么$\varphi_\# V = \mathbf{v}(\varphi(M), \theta \circ \varphi^{-1})$。
:::

::: proof
把$M$分成可数多个部分，每部分都包含在$U$的紧子集内，且测度有限。在每一部分上，$\varphi$是Lipschitz的，并且可以延拓为$\mathbb{R}^n$上的Lipschitz映射（@thm:lipf-kirszbraun）。所以$\varphi(M)$是$m$-可求长的，我们可以在每一部分上使用面积公式。由@thm:rcfb-c1，除去一个零测集，$M$可以被可数多个$C^1$类子流形$M_i$覆盖。由@thm:rcfb-tangent，对几乎每个$x \in M \cap M_i$，$M$的切平面是$T_xM_i$。子流形$\varphi(M_i)$在$\varphi(x)$处的切平面是$D\varphi(x) T_xM_i$。所以对几乎每个$x \in M$，$\varphi(M)$在$\varphi(x)$处的切平面是$D\varphi(x) T_xM$。对$S = T_xM$，数$J_S\varphi(x)$是@thm:rcfb-area的雅可比行列式$J^M\varphi(x)$。由于$\varphi$是单射，应用$h(x) = \theta(x) \psi(\varphi(x), D\varphi(x)T_xM)$的定理即得结论；对于正负交错的函数$\psi$，分别考虑它的正部和负部。
:::

对伸缩$\eta_{x,r}(y) = \frac{y - x}{r}$，平面保持不变，且$J_S \eta_{x,r} = r^{-m}$。变分流形$(\eta_{x,r})_\# V$是$V$在点$x$处的放大图。

::: check chk:vrfd-varifolds
1. 求平面内两条正交直线的$|P_S - P_T|$。对$m = 1$，这个值能更大吗？
2. 把锯齿的斜率由$\pm a$改为$\pm 1$。此时极限的质量是多少？
3. 变分流形$V = \mathcal{H}^1 \llcorner I \otimes \delta_S$的权是线段$I$上的@ex:vrfd-zigzag，在每一点处的方向都是竖直直线$S$。它是变分流形吗？它可求长吗？
:::
