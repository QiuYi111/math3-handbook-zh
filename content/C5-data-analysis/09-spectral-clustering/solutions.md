---
title: 答案与解法
---

## 自我检测

::: answer chk:spc-opening
1. 度数之和是边数的两倍，$2 \cdot 78 = 156$。$L = D - A$的对角元就是度数，所以$L$的迹也是156。
2. 费德勒向量$f$与$\lambda_1 = 0$的特征向量$\mathbf{1}$正交，所以$\sum_i f_i = 0$。由于$f \ne 0$，它的分量有正也有负。
3. 如果仍然规定负分量表示教练的俱乐部，这种符号恰好把所有成员都放错了，只有成员3和9例外。但分成两个集合的结果相同。当我们把每一侧对应到其多数成员所在的俱乐部时，这种符号仍然只把成员3和9放错。
:::

::: answer chk:spc-graphs
1. $\sum_i d_i = \sum_i \sum_j w_{ij}$。对角元都是0，而且每一对$i < j$都出现两次，即$w_{ij}$和$w_{ji} = w_{ij}$。
2. 在$k$最近邻图中，每个点与它最近的$k$个点相连。在互最近邻图中，点$j$要加入，仅当它也是$j$最近的$k$个点之一。如果一个点远离所有其他点，它就不在任何点的最近邻之中，因此其度为0。
3. 当$\sigma \to 0$时，每个权重都趋于0，最近点对的权重越来越主导其他权重。当$\sigma \to \infty$时，每个权重都趋于1，$W$趋于完全图，不再包含关于数据的任何信息。
:::

::: answer chk:spc-laplacians
1. $D^{-1/2} L_{\mathrm{sym}} D^{1/2} = D^{-1/2} D^{-1/2} L D^{-1/2} D^{1/2} = D^{-1} L = L_{\mathrm{rw}}$.
2. 维数是 3。一组基是 $D^{1/2} \mathbf{1}_{A_1}$、$D^{1/2} \mathbf{1}_{A_2}$、$D^{1/2} \mathbf{1}_{A_3}$，对应三个分量 $A_j$。
3. 连通图只有一个连通分量，因此由@thm:spc-laplacians的第4部分可知，特征值0的重数为1，且$\lambda_2 > \lambda_1 = 0$。
:::

::: answer chk:spc-cuts
1. 集合$\{1, 2\}$和$\{3, 4\}$之间的割的权重为1，两边大小分别为2和2，体积分别为3和3。因此比率割为$\frac12 + \frac12 = 1$，归一化割为$\frac13 + \frac13 = \frac23$。
2. 单个顶点的割就是它的度数，边少的顶点度数小。如果图中包含稠密的小组，而把图分成两个大集合，除非沿小组的边界来分，否则必然要割断许多边。
3. $L_{\mathrm{rw}}$对应于特征值$\lambda_2$的特征向量$g$，也就是说，对于$L_{\mathrm{sym}}$的特征向量$u$，有$g = D^{-1/2} u$。它满足$L g = \lambda_2 D g$。
:::

::: answer chk:spc-algorithm
1. 另一个基是$U Q$，其中$Q$是正交矩阵，它把$t_i$映为$Q^{\mathsf T} t_i$。所有点之间的距离都不变，所以每个划分的目标值相同，k 均值++也以相同的概率进行选择。
2. 对于$i \in A_j$，各行是$u_i = \sqrt{d_i / \operatorname{vol} A_j} \, q_j$。当$d_i$较小时，这些行的长度$\sqrt{d_i / \operatorname{vol} A_j}$也小。
3. 每一步 Lanczos 迭代需要一次与$L_{\mathrm{sym}}$的乘积，代价是$O(nk)$次运算，几百步就能得到我们需要的特征向量。稠密求解器的代价是$O(n^3)$次运算，并要存储$n^2$个数。
:::

::: answer chk:spc-perturbation
1. 度矩阵和$W$都关于权重是线性的，因此$W_0 + W_1$的拉普拉斯矩阵为$(D_0 + D_1) - (W_0 + W_1) = L_0 + E$。
2. $\lambda_{k + 1}(L_0)$是各组中最小的非零特征值，因此它衡量最差的一组结合得有多紧密。间隙满足$\delta \ge \lambda_{k + 1}(L_0) - \lVert E \rVert$，所以$\lambda_{k + 1}(L_0)$小时，间隙也小，而上述界则大。
3. 什么都没有，因为任何角的正弦值都不超过1。
:::

::: answer chk:spc-cheeger
1. 对于$a, b > 0$，有$\frac{1}{\min(a, b)} \le \frac1a + \frac1b \le \frac{2}{\min(a, b)}$。两边同乘以$w(S, \bar S)$，其中$a = \operatorname{vol} S$、$b = \operatorname{vol} \bar S$。
2. @prop:spc-sweep需要一个体积至多为$\operatorname{vol} V / 2$的支撑集。按加权中位数平移后，$z^+$和$z^-$的支撑集都足够小，而且瑞利商不会增大。
3. $0.01 \le \varphi(G) \le \sqrt{0.04} = 0.2$.
:::

## 练习题

::: solution exr:spc-path-laplacian
$D = \operatorname{diag}(1, 2, 2, 1)$。$L$的各行是$(1, -1, 0, 0)$、$(-1, 2, -1, 0)$、$(0, -1, 2, -1)$、$(0, 0, -1, 1)$。$L_{\mathrm{sym}}$的对角元为1，边$\{1, 2\}$和$\{3, 4\}$对应的元素为$-1/\sqrt 2$，$\{2, 3\}$对应的元素为$-\frac12$。对于$L_{\mathrm{rw}} g = \lambda g$，前两行分别是$g_1 - g_2 = \lambda g_1$和$g_2 - (g_1 + g_3)/2 = \lambda g_2$。对于$g = (a, b, b, a)$，它们给出$b = (1 - \lambda) a$，以及$\lambda = 0$或$\lambda = \frac32$。对于$g = (a, b, -b, -a)$，它们给出$\lambda = \frac12$或$\lambda = 2$。对应于$0$、$\frac12$、$\frac32$、$2$，特征向量分别是$(1, 1, 1, 1)$、$(2, 1, -1, -2)$、$(2, -1, -1, 2)$和$(1, -1, 1, -1)$。由@thm:spc-laplacians可知，$L_{\mathrm{sym}}$与$L_{\mathrm{rw}}$的特征值相同。
:::

::: solution exr:spc-conductance-hand
顶点0、2、3、7、8的度数为5，顶点1、4、5、6、9的度数为4，叶子的度数为1，所以$\operatorname{vol} V = 46$。叶子的$\varphi = 1/1 = 1$。右边一组的割为2，体积为22，所以$\varphi = 2/22 = 1/11 = 0.0909$。集合$\{0, \dots, 4\}$的割为3，来自两座桥和叶子，体积为23，所以$\varphi = 3/23 = 0.1304$。三者都大于$\lambda_2 / 2 = 0.0695$。
:::

::: solution exr:spc-star
中心点的度为$m$，每个叶节点的度都是1，所以$M = D^{-1/2} W D^{-1/2}$在中心与每个叶节点之间的条目都是$1/\sqrt m$。一个在中心处为0、在叶节点上总和为0的向量满足$M x = 0$，由此得到$L_{\mathrm{sym}} = I - M$的特征值1，重数为$m - 1$。在由中心向量$e_c$和叶节点指示向量$v$张成的空间中，$M e_c = v / \sqrt m$，且$M v = \sqrt m \, e_c$。因此$M$在这两个向量上的特征值为$\pm 1$，而$L_{\mathrm{sym}}$的特征值为0和2。一组$a$个叶节点的割为$a$，体积为$a \le m$，所以$\varphi = 1$。包含中心的集合，其叶节点补集有相同的割率。因此$\varphi(K_{1, m}) = 1$。
:::

::: solution exr:spc-incidence
$B$的第$e$行在$i$处为$+1$，在$j$处为$-1$，所以$(B f)_e = f_i - f_j$，且$f^{\mathsf T} B^{\mathsf T} \Omega B f = \sum_e w_e (f_i - f_j)^2$。$B^{\mathsf T} \Omega B$的第$(i, i)$个元素是$\sum_{e \ni i} w_e = d_i$，第$(i, j)$个元素是$-w_{ij}$。所以$B^{\mathsf T} \Omega B = L$，这个形式是所有边上的求和。
:::

::: solution exr:spc-gershgorin
$L_{\mathrm{rw}} = I - D^{-1} W$的第$i$行对角元为1，其余元素为$-w_{ij} / d_i$，其绝对值之和为1。因此每个圆盘的中心是1，半径是1，它与实轴的交集为$[0, 2]$。由@thm:spc-laplacians知特征值为实数，所以落在$[0, 2]$中。对于$L$，第$i$行的圆盘中心为$d_i$，半径为$d_i$，由此得到$[0, 2 d_{\max}]$。
:::

::: solution exr:spc-d-inner
$\langle L_{\mathrm{rw}} x, y \rangle_D = (D^{-1} L x)^{\mathsf T} D y = x^{\mathsf T} L y$关于$x$和$y$是对称的，因为$L$是对称的。所以$L_{\mathrm{rw}}$在内积$\langle \cdot, \cdot \rangle_D$下是自伴的，该内积空间中的谱定理给出实特征值，以及一组关于该内积标准正交的特征向量基。
:::

::: solution exr:spc-bipartite
设一个组件$C$是二部图，两部分为$X$和$Y$，并设$g = \mathbf{1}_X - \mathbf{1}_Y$。$C$的每条边都满足$(g_i - g_j)^2 = 4 = 2 g_i^2 + 2 g_j^2$，其余边在两边都给出0。所以$g^{\mathsf T} L g = 2 g^{\mathsf T} D g$，且$R(g) = 2$。$L_{\mathrm{sym}}$的最大特征值是$R(D^{-1/2} v)$的最大值，至多为2，这里等于2，所以2是特征值。反之，设$R(g) = 2$。$(g_i - g_j)^2 \le 2 g_i^2 + 2 g_j^2$中等号成立意味着$(g_i + g_j)^2 = 0$，所以每条边上都有$g_j = -g_i$。在$g$并非处处为0的组件中，$\lvert g \rvert$为常数且为正，集合$g > 0$与$g < 0$将其分成两部分，各部分内部都没有边。
:::

::: solution exr:spc-kway-ratio
1. 各列的支集互不相交，且每列的范数都是1。对于第$j$列，当边连接$A_j$到$\bar A_j$时，边上的贡献为$(h_{ij} - h_{lj})^2 = 1 / \lvert A_j \rvert$，否则为0。所以$h_j^{\mathsf T} L h_j = w(A_j, \bar A_j) / \lvert A_j \rvert$，迹就是各项之和。
2. 由@eq:eym-trace-max，$\operatorname{tr}(H^{\mathsf T} (-L) H)$的最大值是$-L$的最大的$k$个特征值之和，即$-(\lambda_1 + \dots + \lambda_k)$，在对应的特征向量处取到。
3. $\lambda_1 = 0$，所以 $\operatorname{RatioCut} = \operatorname{tr}(H^{\mathsf T} L H) \ge \lambda_2 + \dots + \lambda_k$。
:::

::: solution exr:spc-kway-ncut
现在$h_j^{\mathsf T} D h_j = \operatorname{vol} A_j / \operatorname{vol} A_j = 1$，且$H^{\mathsf T} D H$的其他条目都是0。如前所述，$h_j^{\mathsf T} L h_j = w(A_j, \bar A_j) / \operatorname{vol} A_j$。令$T = D^{1/2} H$，则$T^{\mathsf T} T = I_k$，且$\operatorname{tr}(H^{\mathsf T} L H) = \operatorname{tr}(T^{\mathsf T} L_{\mathrm{sym}} T)$。对$-L_{\mathrm{sym}}$应用@eq:eym-trace-max，得到$L_{\mathrm{sym}}$的界$\lambda_1 + \dots + \lambda_k$，其中$\lambda_1 = 0$。在所有列标准正交的$T$中，最小值在特征向量处取到，为$U$。
:::

::: solution exr:spc-perturbation-rows
1. $\lVert \hat U - Z Q \rVert_F^2 = \operatorname{tr}(\hat U^{\mathsf T} \hat U) + \operatorname{tr}(Q^{\mathsf T} Z^{\mathsf T} Z Q) - 2 \operatorname{tr}(Q^{\mathsf T} Z^{\mathsf T} \hat U) = 2k - 2 \operatorname{tr}(R P^{\mathsf T} P \cos \Theta \, R^{\mathsf T}) = 2k - 2 \sum_i \cos \theta_i$。对于$c \in [0, 1]$，$1 - c \le 1 - c^2$。
2. 以$\theta_{\max}$为最大角，$\sum_i \sin^2 \theta_i \le k \sin^2 \theta_{\max} = k \lVert \sin \Theta \rVert^2 \le k \lVert E \rVert^2 / \delta^2$由@thm:spc-perturbation得出。
3. 如果$N$行两两之间的距离至少为$r$，则$N r^2 \le \lVert \hat U - Z Q \rVert_F^2 \le 2k \lVert E \rVert^2 / \delta^2$。
:::

::: solution exr:spc-cheeger-tight
1. $Q_d$的顶点是向量$x \in \{0, 1\}^d$。对于$s \subseteq \{1, \dots, d\}$，令$\chi_s(x) = (-1)^{\sum_{b \in s} x_b}$。当$b \in s$时，改变坐标$b$会使$\chi_s$变号，所以$L \chi_s = 2 \lvert s \rvert \chi_s$。该图是$d$-正则的，所以$L_{\mathrm{sym}} = L / d$，且$\lambda_2 = 2/d$。集合$\{x_1 = 0\}$有$2^{d - 1}$个顶点，体积为$d \, 2^{d - 1}$，割为$2^{d - 1}$，所以其电导为$1/d = \lambda_2 / 2$。于是$\varphi(Q_d) \le 1/d$，而@thm:spc-cheeger的左边给出$\varphi(Q_d) \ge \lambda_2 / 2 = 1/d$。
2. 向量$\cos(2 \pi j v / n)$和$\sin(2 \pi j v / n)$是$L$对应于$2 - 2 \cos(2 \pi j / n)$和$L_{\mathrm{sym}} = L / 2$的特征向量，因此$\lambda_2 = 1 - \cos(2\pi/n)$。一个由$r \ge 1$段弧组成的集合具有割$2r \ge 2$，且较短一边的体积至多为$n$，所以$\varphi \ge 2/n$，当弧的顶点数为$n/2$时取等。由于$\sqrt{2 \lambda_2} = 2 \sin(\pi/n)$，比值为$(2/n) / (2 \sin(\pi / n)) \to 1/\pi$。
:::

::: solution exr:spc-ncut-assoc
$\operatorname{vol} A = w(A, A) + w(A, B)$，所以$w(A, B) / \operatorname{vol} A = 1 - w(A, A) / \operatorname{vol} A$，对$B$也一样。两式相加得$\operatorname{Ncut} = 2 - \operatorname{Nassoc}$。割比没有这样的恒等式：$\lvert A \rvert$与边无关，而两个大小相同、割也相同的划分，其内部权重可能相差很大。
:::

::: solution exr:spc-ncut-walk
$(\pi P)_j = \sum_i (d_i / \operatorname{vol} V) (w_{ij} / d_i) = d_j / \operatorname{vol} V$，所以$\pi$是平稳的。$\Pr(X_0 \in A, X_1 \in \bar A) = \sum_{i \in A} \sum_{j \in \bar A} (d_i / \operatorname{vol} V)(w_{ij} / d_i) = w(A, \bar A) / \operatorname{vol} V$，且$\Pr(X_0 \in A) = \operatorname{vol} A / \operatorname{vol} V$。因此第一个条件概率为$w(A, \bar A) / \operatorname{vol} A$，第二个为$w(A, \bar A) / \operatorname{vol} \bar A$，两者之和为$\operatorname{Ncut}(A, \bar A)$。电导$\varphi(A)$是两者中较大的一个。
:::

::: hint exr:spc-karate-lanczos
取@sec:spc-algorithm的起始向量时，17步就够用。$\lambda_2$的误差在16步后为$5.3 \cdot 10^{-10}$，17步后为$3.0 \cdot 10^{-11}$。向量的收敛较慢，正如@thm:arn-kaniel-paige所预言的：16步后其最大分量误差为$1.0 \cdot 10^{-5}$。最佳扫描集合是包含成员9的军官俱乐部，电导为$10/76 = 0.1316$。
:::

::: hint exr:spc-moons-graph
先数连通分量。连通分量超过两个的图会把一个月亮分割开；而两个月亮尖端附近有边时，它们可以连在一起。高斯图总是连通的，所以只有月亮之间的权重大小起作用。
:::

::: hint exr:spc-digits-variants
对每个图都用带完全再正交化的Lanczos方法，共200步，并检查Ritz对的残差。根据列联表，找出为1的Ritz对的簇，如@fig:spc-digits所示。
:::

::: hint exr:spc-blobs-gap
对每个$\sigma$用稠密求解器计算最小的六个特征值。当$\sigma$较小时，图会分裂成三块以上；当$\sigma$较大时，三个组会合并。
:::

::: solution exr:spc-lean-ones
经过`ext i`之后，目标是$L \mathbf{1}$的第$i$行。行公式把它化为$\sum_{j \sim i} (1 - 1)$，而`simp`把它化简为0。

```lean
import Mathlib.Combinatorics.SimpleGraph.LapMatrix

open Matrix

theorem spc_lap_ones {V : Type*} [Fintype V] [DecidableEq V] (G : SimpleGraph V) [DecidableRel G.Adj] :
    G.lapMatrix ℝ *ᵥ (fun _ => (1 : ℝ)) = 0 := by
  ext i
  rw [SimpleGraph.lapMatrix_mulVec_apply']
  simp
```
:::
