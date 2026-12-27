---
title: 练习
---

::: exercise exr:spc-path-laplacian {level=1}
设$P_4$为路径图，顶点为1、2、3、4，边为$\{1, 2\}$、$\{2, 3\}$、$\{3, 4\}$，权值均为1。写出$D$、$L$和$L_{\mathrm{sym}}$。证明$L_{\mathrm{sym}}$的特征值为$0$、$\frac12$、$\frac32$和$2$，并给出$L_{\mathrm{rw}}$对应于每个特征值的特征向量。
:::

::: exercise exr:spc-conductance-hand {level=1}
对于图@fig:spc-cuts，顶点0到4构成左边的$K_5$，顶点5到9构成右边的部分，顶点10是叶子。求叶子$\{10\}$、右组$\{5, \dots, 9\}$和集合$\{0, 1, 2, 3, 4\}$的导纳。已知$\lambda_2(L_{\mathrm{sym}}) = 0.1390$，验证每个值都大于$\lambda_2 / 2$。
:::

::: exercise exr:spc-star {level=1}
设 $K_{1, m}$ 为一个中心点连接到 $m \ge 2$ 条支路的星形结构。证明 $L_{\mathrm{sym}}$ 的本征值为 $0$、$1$，其重数分别为 $m - 1$ 和 $2$，并求该星形结构的电导。
:::

::: exercise exr:spc-incidence {level=2}
给出@prop:spc-quadratic-forms的另一种证明。给每条边$e = \{i, j\}$定向，设$B$为@def:lap-incidence的关联矩阵，其行按边编号。设$\Omega$为边权的对角矩阵。证明$L = B^{\mathsf T} \Omega B$，如@prop:lap-incidence中那样，并读出相应的二次型。
:::

::: exercise exr:spc-gershgorin {level=2}
给出@prop:spc-spectrum-range的另一种证明。证明$L_{\mathrm{rw}}$（@thm:man-gershgorin）的格尔施戈林圆盘的中心都是1，半径都是1，并由此得出$L_{\mathrm{rw}}$的实特征值位于$[0, 2]$。$L$的圆盘是什么？它们给出什么上界？
:::

::: exercise exr:spc-d-inner {level=2}
设$\langle x, y \rangle_D = x^{\mathsf T} D y$。证明$\langle L_{\mathrm{rw}} x, y \rangle_D = \langle x, L_{\mathrm{rw}} y \rangle_D$。用另一种方法推出@thm:spc-laplacians的第2部分：$L_{\mathrm{rw}}$有实特征值，且有一组关于$\langle \cdot, \cdot \rangle_D$标准正交的特征向量基。
:::

::: exercise exr:spc-bipartite {level=2}
证明：2是$L_{\mathrm{sym}}$的特征值，当且仅当图的某个连通分支是二部图。对于逆命题，使用@prop:spc-spectrum-range的证明中$(a - b)^2 \le 2 a^2 + 2 b^2$的等号成立情形。
:::

::: exercise exr:spc-kway-ratio {level=3}
对于划分$A_1, \dots, A_k$，设$H$为@sec:spc-cuts中的矩阵，其中当$i \in A_j$时，$h_{ij} = 1 / \sqrt{\lvert A_j \rvert}$。

1. 证明 $H^{\mathsf T} H = I_k$ 和 $\operatorname{RatioCut}(A_1, \dots, A_k) = \operatorname{tr}(H^{\mathsf T} L H)$。
2. 用@eq:eym-trace-max表示$-L$，可证明$\operatorname{tr}(H^{\mathsf T} L H) \ge \lambda_1 + \dots + \lambda_k$对$L$成立，对每组具有正交列向量的$H$成立，且当为特征向量时取等号。
3. 由此得出，分成$k$个集合的每个划分都满足$\operatorname{RatioCut} \ge \lambda_2 + \dots + \lambda_k$，其中$L$是相应的矩阵（拉普拉斯矩阵）。
:::

::: exercise exr:spc-kway-ncut {level=3}
对归一化割重复@exr:spc-kway-ratio，并使用$h_{ij} = 1 / \sqrt{\operatorname{vol} A_j}$、$T = D^{1/2} H$。证明$\operatorname{Ncut}(A_1, \dots, A_k) \ge \lambda_2 + \dots + \lambda_k$、$L_{\mathrm{sym}}$。再证明松弛后的最优解是$U$，它是@alg:spc-njw中的矩阵。
:::

::: exercise exr:spc-perturbation-rows {level=3}
设$Z$和$\hat U$为$n \times k$矩阵，其列标准正交，并设$Z^{\mathsf T} \hat U = P \cos \Theta \, R^{\mathsf T}$是一个奇异值分解，如@def:ept-canonical-angles中那样。

1. 用$Q = P R^{\mathsf T}$证明$\lVert \hat U - Z Q \rVert_F^2 = 2 \sum_i (1 - \cos \theta_i) \le 2 \sum_i \sin^2 \theta_i$。
2. 在@thm:spc-perturbation的设定下，推导出$\lVert \hat U - Z Q \rVert_F \le \sqrt{2k} \, \lVert E \rVert / \delta$。
3. 证明$\hat U$中至多有$2 k \lVert E \rVert^2 / (\delta^2 r^2)$行的行与$Z Q$中相应行的距离不小于$r$。
:::

::: exercise exr:spc-cheeger-tight {level=3}
1. 证明超立方体$Q_d$满足$\lambda_2(L_{\mathrm{sym}}) = 2/d$，且固定第一个坐标的半数顶点组成的集合其导纳为$1/d$。由@thm:spc-cheeger推出$\varphi(Q_d) = 1/d$，从而定理左边等号成立。
2. 证明：当$n$为偶数时，圈$C_n$满足$\lambda_2(L_{\mathrm{sym}}) = 1 - \cos(2 \pi / n)$，且$\varphi(C_n) = 2 / n$。证明：当$n \to \infty$时，$\varphi(C_n) / \sqrt{2 \lambda_2} \to 1 / \pi$。
:::

::: exercise exr:spc-ncut-assoc {level=4 source=shimalik2000}
Shi 和 Malik 定义了分裂 $V = A \cup B$ 的归一化关联 $\operatorname{Nassoc}(A, B) = w(A, A) / \operatorname{vol} A + w(B, B) / \operatorname{vol} B$。证明 $\operatorname{Ncut}(A, B) = 2 - \operatorname{Nassoc}(A, B)$。因此，归一化割同时使各组彼此远离且内部紧密。比率割是否也是如此？
:::

::: exercise exr:spc-ncut-walk {level=4 source=vonluxburg2007}
设$X_0, X_1$为以矩阵$P = D^{-1} W$描述的随机游走的两步过程，初始状态为$\pi_i = d_i / \operatorname{vol} V$。证明$\pi$是平稳的，并且
$$ \operatorname{Ncut}(A, \bar A) = \Pr(X_1 \in \bar A \mid X_0 \in A) + \Pr(X_1 \in A \mid X_0 \in \bar A) . $$
因此，归一化割较小的分割，是一对随机游走很少离开的集合。用同样的方式表达$\varphi(A)$。
:::

::: exercise exr:spc-karate-lanczos {level=2 compute=true}
对于空手道俱乐部，用完全重正交化的Lanczos方法和稠密特征值求解器计算$L_{\mathrm{sym}}$的Fiedler向量，选定符号后比较二者。列出按符号分割和最佳扫描集合各自的成员，并求扫描集合的导纳。需要多少次Lanczos迭代才能使$\lambda_2$达到$10^{-10}$？
:::

::: exercise exr:spc-moons-graph {level=2 compute=true}
取@sec:spc-algorithm中的200个模拟月牙形点（种子20261901）。对@alg:spc-njw运行三次：在$k = 3, \dots, 15$的$k$近邻图上，在同样$k$的相互近邻图上，以及在$\sigma = 0.05, 0.1, \dots, 0.4$的高斯图上。画出调整兰德指数随参数变化的图，并用各图的连通分支数解释其形状。
:::

::: exercise exr:spc-digits-variants {level=2 compute=true}
在@sec:spc-graphs的数字图上，将@alg:spc-njw与两种变体比较：$D^{-1/2} U$的行不缩放（Shi和Malik），以及$L$的特征向量。然后将近邻数从5变到20。报告每种情况的调整兰德指数，以及包含数字1的聚类。
:::

::: exercise exr:spc-blobs-gap {level=2 compute=true}
对于@fig:spc-spectrum中的三个模拟组，对$\sigma$从0.1到4，画出$L_{\mathrm{sym}}$的$\lambda_4 - \lambda_3$的变化图。在哪些$\sigma$处，特征间隙法则选择$k = 3$？在把各组的标准差从0.7提高到1.2后，重复上述操作。
:::

::: exercise exr:spc-lean-ones {level=2 lean=true}
在Lean的Mathlib中，简单图的拉普拉斯矩阵是`SimpleGraph.lapMatrix`，而`SimpleGraph.lapMatrix_mulVec_apply'`表明$L f$的第$i$行是$\sum_{j \sim i} (f_i - f_j)$。对这些图证明@thm:spc-laplacians的第3部分：$L \mathbf{1} = 0$。Mathlib已有该结果，记为`SimpleGraph.lapMatrix_mulVec_one_eq_zero`；请从行公式出发证明它。

```lean
import Mathlib.Combinatorics.SimpleGraph.LapMatrix

open Matrix

theorem spc_lap_ones {V : Type*} [Fintype V] [DecidableEq V] (G : SimpleGraph V) [DecidableRel G.Adj] :
    G.lapMatrix ℝ *ᵥ (fun _ => (1 : ℝ)) = 0 := by
  sorry
```
:::

::: lean exr:spc-lean-ones
:::

## 谈谈它

- 空手道俱乐部的成员剪断了11条联系，而谱分割剪断了10条。是成员们选错了吗？还是联系图漏掉了他们真正在意的东西？
- 谱聚类之所以能找到环状结构，是因为图只在近邻点之间连边。由谁来决定什么算“近邻”？这一选择能在多大程度上决定结果？
- 特征间隙法则在数字数据上失效。对于一种需要预先给出组数的方法，你会信任它吗？对于没有标签的数据，你会怎样选择组数？
