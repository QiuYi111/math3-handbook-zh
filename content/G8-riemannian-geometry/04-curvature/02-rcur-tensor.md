---
title: 曲率张量
---

设$(M, g)$是黎曼流形，其列维-奇维塔联络为$\nabla$。

::: definition def:rcur-tensor (黎曼曲率张量)
$M$的**黎曼曲率张量**是$\nabla$的曲率，
$$ R(X, Y) Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z . $$ {#eq:rcur-tensor}
我们用同一个字母表示$4$-线性形式$R(X, Y, Z, W) = \langle R(X, Y) Z, W \rangle$。它在坐标卡中的分量为$R_{ijkl} = \langle R(\partial_i, \partial_j) \partial_k, \partial_l \rangle$。
:::

在$p$处的取值只依赖于$p$处的向量（@def:lcc-curvature）。局部等距把一个流形的列维-奇维塔联络映到另一个流形的列维-奇维塔联络，因为@thm:lcc-levi-civita说这样的联络只有一个。因此，它把曲率张量相互映成。

## 图表中的组成部分

设$\Gamma_{l,ij} = \langle \nabla_{\partial_i} \partial_j, \partial_l \rangle = \frac{1}{2} (\partial_i g_{jl} + \partial_j g_{il} - \partial_l g_{ij})$。场$\partial_i$彼此可交换，所以@eq:rcur-tensor中的括号为零。联络是度量的，所以
$$ \langle \nabla_{\partial_i} \nabla_{\partial_j} \partial_k, \partial_l \rangle = \partial_i \Gamma_{l,jk} - \langle \nabla_{\partial_j} \partial_k, \nabla_{\partial_i} \partial_l \rangle = \partial_i \Gamma_{l,jk} - g^{mp} \, \Gamma_{m,jk} \Gamma_{p,il} . $$
交换$i$和$j$并相减。项$\partial_i \partial_j g_{kl}$抵消，得到
$$ R_{ijkl} = \tfrac{1}{2} \big( \partial_i \partial_k g_{jl} + \partial_j \partial_l g_{ik} - \partial_i \partial_l g_{jk} - \partial_j \partial_k g_{il} \big) + g^{mp} \big( \Gamma_{m,ik} \Gamma_{p,jl} - \Gamma_{m,jk} \Gamma_{p,il} \big) . $$ {#eq:rcur-chart}
在满足$g_{ij} = \delta_{ij}$和$\partial_k g_{ij} = 0$的点处，分量$R_{1221}$就是@eq:rcur-brioschi的右边。因此对$n = 2$，数$R_{1221}$就是该点的高斯曲率。

::: pitfall pit:rcur-sign (两个符号与两种顺序)
有些书用$-R(X, Y)Z$，另一些书用$R_{ijkl}$表示这里写成$R_{ijlk}$的东西。对单位球面检验每个公式。在单位球面上，对标准正交的$X$，有$\langle R(X, Y)Y, X \rangle = +1$，而在我们的约定下$Y$（@eq:lcc-sphere-curvature）。
:::

## 对称性

::: proposition prop:rcur-symmetries (曲率张量的对称性)
对于任意一个点处的向量$X, Y, Z, W$：

1. $R(X, Y, Z, W) = -R(Y, X, Z, W)$和$R(X, Y, Z, W) = -R(X, Y, W, Z)$；
2. $R(X, Y) Z + R(Y, Z) X + R(Z, X) Y = 0$;
3. $R(X, Y, Z, W) = R(Z, W, X, Y)$.
:::

::: proof
由@eq:rcur-tensor可直接得出第 1 条的前半部分。对后半部分，取一组标准正交标架。联络是度量的，所以由@prop:lcc-metric可知其矩阵$\omega$是反对称的。曲率矩阵是$\Omega = d\omega + \omega \wedge \omega$（@thm:lcc-structure），并且
$$ \Omega^j_i = d\omega^j_i + \omega^j_k \wedge \omega^k_i = -d\omega^i_j + \omega^k_j \wedge \omega^i_k = -\big( d\omega^i_j + \omega^i_k \wedge \omega^k_j \big) = -\Omega^i_j . $$

对于第2点，只需取坐标场，因为两边都是张量。三个项的和是
$$ \nabla_i (\nabla_j \partial_k - \nabla_k \partial_j) + \nabla_j (\nabla_k \partial_i - \nabla_i \partial_k) + \nabla_k (\nabla_i \partial_j - \nabla_j \partial_i) , $$
其中$\nabla_i = \nabla_{\partial_i}$。每个括号都是$0$，因为$\nabla$没有挠率。

对第 3 条看@eq:rcur-chart。交换$i$和$k$，交换$j$和$l$。前两个二阶导数不变，后两个交换位置，两个符号的乘积都不变，因为$\Gamma_{m,ij} = \Gamma_{m,ji}$和$g^{mp} = g^{pm}$。
:::

第 2 条是 **Bianchi 恒等式**中的第一个；第二个是@thm:rcur-bianchi。第 3 条也可由 1 和 2 经代数推导得出（@exr:rcur-pair-symmetry）。现在可以与@eq:rcur-count比较。设$V$是维数为$n$的实向量空间，设$\mathcal{R}(V)$是$V$上满足性质 1、2、3 的$4$-线性形式空间。

::: proposition prop:rcur-dimension (分量的个数)
$\mathcal{R}(V)$的维度是$\frac{1}{12} n^2(n^2 - 1)$。
:::

::: proof
由 1 和 3，这样的形式是 $\Lambda^2 V$ 上的对称双线性形式，一个维数为 $N = \frac{1}{2} n(n-1)$ 的空间。这些形式构成的空间 $S$ 的维数为 $\frac{1}{2} N(N+1)$。对于 $T \in S$，令
$$ b(T)(x, y, z, w) = T(x, y, z, w) + T(y, z, x, w) + T(z, x, y, w) . $$
这种形式关于$x, y, z$是反对称的，关于$z, w$也是反对称的：当$z = w$时，第一项是$0$，其余两项由 3 和 1 相互抵消。所以$b$把$S$映到$\Lambda^4 V^*$。若$T$属于$\Lambda^4 V^*$，则$T \in S$且$b(T) = 3T$，所以$b$是满射。其核为$\mathcal{R}(V)$，且$\frac{1}{2} N(N+1) - \binom{n}{4} = \frac{1}{12} n^2(n^2-1)$。
:::

## 平坦度量

::: theorem thm:rcur-flat (平坦度量)
$M$的曲率张量为零，当且仅当$M$的每一点都有一个邻域与$\mathbb{R}^n$的某个开集等距。
:::

::: proof
常函数的导数$\delta_{ij}$为零，所以$\mathbb{R}^n$有$R = 0$，而局部等距保持$R$。

设$R = 0$，且$p \in M$。由@thm:lcc-flat，在$p$的邻域上存在平行标架。经过常数标架变换，可使它在$p$处标准正交。函数$\langle e_i, e_j \rangle$在连通邻域上是常数，因为$\nabla$是度量的且$\nabla e_i = 0$。所以标架在该邻域上标准正交。其联络形式为$0$。由@eq:lcc-cartan-first，对偶形式满足$d\theta^i = 0$。在$p$的邻域$U$上，若存在一张坐标卡把它映到球内，则闭的$1$-形式都是恰当形式（@thm:drc-poincare-lemma），所以$\theta^i = dx^i$，其中函数为$x^1, \dots, x^n$。微分$dx^i$在$p$处线性无关。因此$x = (x^1, \dots, x^n)$是从一个更小邻域到$\mathbb{R}^n$的某个开集的微分同胚，并且$g = \sum_i (\theta^i)^2 = \sum_i (dx^i)^2$。
:::

该定理是局部的。第 1.5 节中的平坦环面满足$R = 0$，而且是紧致的，所以它们不与$\mathbb{R}^n$等距。

## 沿小回路的平移

在$p$附近取一张坐标卡，沿边长分别为$s \, \partial_1$和$t \, \partial_2$的正方形绕行，先沿$\partial_1$走。由@exr:lcc-small-square，绕行一周的平移是$P_{s,t} = 1 - st \, R(\partial_1, \partial_2) + {}$，其中含关于$(s, t)$的$3$阶项。所以$-R(\partial_1, \partial_2) w$是$\frac{1}{st} (P_{s,t} w - w)$的极限。@fig:rcur-loop在单位球面上展示了这一点，其中$s = t = h$是在纬度、经度坐标中给出的。

::: figure fig:rcur-loop {fig=g8-rcur-loop width=1.0}
绕单位球面上的一个小正方形移动。(a) 向量$w$绕正方形一周后回到$P w$（带撇），转了一个角度。(b) 坐标中边长为$h$的正方形，$\frac{1}{h^2}(Pw - w)$与$-R(\partial_1, \partial_2)w$之差的长度按$h$的比例趋于$0$。
:::

::: check chk:rcur-tensor
1. 下列组成部分$R_{1212}$、$R_{1221}$、$R_{1122}$、$R_{1123}$中，哪些在每一个黎曼流形上都是$0$？
2. 设 $n = 3$。列出六个决定其他所有部分的 $R$ 的组成部分。
3. 一个没有顶点的锥体$\mathbb{R}^3$是平的。它是否与平面的一个开集等距？
:::
