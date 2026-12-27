---
title: 练习
---

::: exercise exr:mrse-cosines {level=1}
设$f(x, y) = \cos x + \cos y$在环面$(\mathbb{R}/2\pi\mathbb{Z})^2$上。

1. 求临界点、它们的函数值和指标。验证@eq:mrse-euler。
2. 下水平集流形$M_{-1}$和$M_1$是什么？@thm:mrse-cell在水平$0$处附着多少个胞？
:::

::: exercise exr:mrse-cusp {level=1}
设$f(x, y) = x^2 + y^3$在$\mathbb{R}^2$上。

1. 证明$f$不是莫尔斯函数。
2. 求$f - \varepsilon y$的临界点及其指标，分别就$\varepsilon > 0$和$\varepsilon < 0$两种情况。
3. 在两种情况下，所有临界点处$(-1)^\lambda$的和是多少？
:::

::: exercise exr:mrse-genus {level=1}
1. 闭可定向曲面$M_g$（亏格为$g$）上的莫尔斯函数至少有多少个临界点？
2. 对带$h$个交叉帽的曲面$N_h$回答同一个问题。哪个域给出的界更好，$\mathbb{Q}$还是$\mathbb{Z}/2$？
:::

::: exercise exr:mrse-negative {level=1}
设$f$是定义在无边界的流形$M$上的梅尔函数，其维度为$n$，且$p$是索引为$\lambda$的临界点。

1. $p$在$-f$中的指标是多少？
2. 设$\varphi \colon \mathbb{R} \to \mathbb{R}$光滑，且$\varphi' > 0$。比较$f$和$\varphi \circ f$的临界点，以及它们的指标。
3. 设$f$没有零点。$f^2$是莫尔斯函数吗？它的指标有哪些？在$f$的零点处会出什么问题？
:::

::: exercise exr:mrse-one-variable {level=2}
设$f$在包含$0$的开区间上光滑，且具有$f(0) = f'(0) = 0$和$f''(0) > 0$。

1. 证明$f(x) = x^2 g(x)$，其中$g(x) = \int_0^1 (1 - t) f''(tx) \, dt$。并证明$y = x\sqrt{g(x)}$在$0$附近是一个坐标，且$f = y^2$。
2. 在$0$附近，还有哪些坐标满足$f = y^2$？
3. 用简短的公式求$y$在$f(x) = 1 - \cos x$和$f(x) = \cosh x - 1$两种情况下的表达式。在$0$附近的哪个区间上，$y$是一个坐标？
:::

::: exercise exr:mrse-odd {level=2}
设$f$是闭流形$M$上的一个莫尔斯函数，其维数为$n$。

1. 比较$f$和$-f$的临界点个数。由此在不使用庞加莱对偶的情况下推出：当$n$为奇数时，$\chi(M) = 0$。
2. 证明当$n$为奇数时，临界点的个数是偶数。
3. 哪些闭曲面的临界点个数是奇数？
:::

::: exercise exr:mrse-product {level=2}
设$f$和$g$是闭流形$M$和$N$上的莫尔斯函数，分别有$c_i(f)$和$c_j(g)$个临界点。设$h(x, y) = f(x) + g(y)$在$M \times N$上。

1. 证明$h$是莫尔斯函数，且$c_k(h) = \sum_{i + j = k} c_i(f) \, c_j(g)$。由此推出$\chi(M \times N) = \chi(M)\chi(N)$。
2. 设$f$和$g$关于域$F$是完美的。证明$h$关于$F$也是完美的。
3. 环面$T^n = (S^1)^n$上的每个莫尔斯函数至少有多少个临界点？
:::

::: exercise exr:mrse-spheres {level=2}
设 $p, q \geq 1$，设 $f(x, y) = x_0 + 2y_0$在 $S^p \times S^q$上，其中 $x_0$和$y_0$是单位向量 $x \in \mathbb{R}^{p+1}$和$y \in \mathbb{R}^{q+1}$的第一个坐标。

1. 求$f$的临界点、它们的函数值和指标。
2. 对于哪些$p$和$q$，@cor:mrse-lacunary给出同调？
3. 求所有$p, q \geq 1$下的$H_k(S^p \times S^q; \mathbb{Z})$。投影到各因子会有所帮助。
:::

::: exercise exr:mrse-three {level=2}
设$M$是一个闭曲面，其上存在一个仅有三个临界点的莫尔斯函数。

1. 证明$M$是连通的。
2. 证明指标分别是$0$、$1$和$2$。
3. 证明$M$与$\mathbb{R}P^2$同胚。给出$\mathbb{R}P^2$上的一个函数，它有三个临界点。
:::

::: exercise exr:mrse-focal {level=2}
设$M \subseteq \mathbb{R}^N$为无边界的子流形，$\nu_M = \{ (x, v) : x \in M, v \perp T_xM \}$为其法丛，$E \colon \nu_M \to \mathbb{R}^N$为映射$E(x, v) = x + v$。设$L_p(x) = |x - p|^2$。

1. 证明$x$是$L_p$在$M$上的临界点当且仅当$(x, p - x) \in \nu_M$。
2. 证明这个临界点是退化的，当且仅当$(x, p - x)$是$E$的临界点。由萨尔德定理可推得，对于几乎所有的$p$，$L_p$是一个莫尔斯函数。
3. 设$M$是平面上的一条曲线，$x(s)$是以弧长为参数的参数化，满足$x''(s) = \kappa(s) n(s)$，其中$n(s)$是单位法向量，且$\kappa(s) \neq 0$。对于$p = x(s) + \rho n(s)$，求$L_p$在$x(s)$处的海森矩阵。当$\rho$取何值时，它是退化的？在什么位置指标为$1$？
4. 设$M$是抛物线$y = x^2$，且$p = (0, t)$。对每个使$L_p$为莫尔斯函数的$t$，求$L_p$的临界点及其指标。
:::

::: exercise exr:mrse-strong {level=3}
设$c_0, c_1, \dots$和$b_0, b_1, \dots$是整数，且当$k > n$时$c_k = b_k = 0$。

1. 假设强不等式@eq:mrse-strong对所有$k \geq 0$成立。推导出弱不等式$c_k \geq b_k$以及公式$\sum (-1)^k c_k = \sum (-1)^k b_k$。
2. 证明：强不等式对所有$k$成立，当且仅当存在整数$r_k \geq 0$，使得@eq:mrse-polynomial。
3. 设$f$是@thm:mrse-cw中所述的满足$c_{k-1} = c_{k+1} = 0$的莫尔斯函数。证明$c_k = b_k$。
4. 设$f$是连通流形上@thm:mrse-cw中所述的莫尔斯函数。证明$c_1 \geq c_0 - 1$。
:::

::: exercise exr:mrse-grassmannian {level=3}
设$X$是$2$维复子空间$S \subset \mathbb{C}^4$的集合。它是实维数为$8$的闭流形：它的坐标图就是@def:smf-grassmannian的坐标图，其中的映射是复线性的：$A$。对于$S \in X$，设$P_S$是到$S$的正交投影的矩阵，并设$f(S) = \operatorname{tr}(DP_S)$，其中$D = \operatorname{diag}(1, 2, 3, 4)$。

1. 设$Y$是斜埃尔米特矩阵，$Y^* = -Y$。在$t = 0$处对$f(e^{tY}S)$求导。证明在临界点处$P_S$与$D$可交换，并找出满足这一条件的六个子空间。
2. 设$S_0$是由$i \in I$中的$\mathbf{e}_i$张成的空间，设$J$是$I$在$\{1, 2, 3, 4\}$中的补空间。证明在$S_0$附近，对于$A = (a_{ji})$的图像$S$，当$j \in J$且$i \in I$时，
$$ f(S) = f(S_0) + \sum_{i \in I, \, j \in J} (j - i) \, |a_{ji}|^2 + O(|A|^3) . $$
3. 求索引，$X$在整数系数下的上同调，以及$\chi(X)$。
4. 设$X'$为实格拉斯曼流形$\mathrm{Gr}(2, \mathbb{R}^4)$。相同的计算对$X'$会得出什么结果？
:::

::: exercise exr:mrse-orthogonal {level=3}
设$D$为一个实$3 \times 3$矩阵，$f(X) = \operatorname{tr}(DX)$在群$O(3)$上，该群有两个分支。

1. 通过奇异值分解 $D = U\Sigma V$ 与 $U, V \in O(3)$ 和 $\Sigma = \operatorname{diag}(\sigma_1, \sigma_2, \sigma_3)$，得到 $0 \leq \sigma_1 \leq \sigma_2 \leq \sigma_3$。证明只需研究 $D = \Sigma$。
2. 证明$f$是莫尔斯函数，当且仅当三个数$\sigma_i$互不相同。
3. 在这种情况下，求出$O(3)$上的所有临界点及其指标。比较两个连通分支。
4. 给出$O(n)$的结果。分支$SO(4)$的每个指标各有多少个临界点？
:::

::: exercise exr:mrse-fundamental-group {level=3}
设$M$是闭连通流形，$f$是它上的莫尔斯函数，有$c_k$个指标为$k$的临界点。

1. 证明$\pi_1(M)$有一个由$c_1 - c_0 + 1$个生成元和$c_2$个关系组成的表示。特别地，$\pi_1(M)$是有限表示的。
2. 证明：若$f$有一个局部极小值，且没有指标为$1$的临界点，则$M$是单连通的。
3. 设$\dim M = 3$，且$f$有一个局部极小值和一个局部极大值。证明$\pi_1(M)$有一个表示，其中关系个数与生成元个数一样多。
:::

::: exercise exr:mrse-hypersurface {level=3}
1. 设$V \subset \mathbb{C}^3$是非奇异仿射超曲面。证明$H_3(V; \mathbb{Z}) = H_4(V; \mathbb{Z}) = 0$，且$H_2(V; \mathbb{Z})$是自由的。
2. 设$g$是$z_1$和$z_2$的多项式，但不是常数，且设$U = \{ (z_1, z_2) : g(z_1, z_2) \neq 0 \}$。证明$U$与$\mathbb{C}^3$中的超曲面$w\,g(z_1, z_2) = 1$微分同胚。$U$的同调会怎样？
3. 利用$g = z_1z_2$证明$H_2(U)$可以与$0$不同。证明$\mathbb{C}^2 \setminus \{ \mathbf{0} \}$不是任何多项式$g$的$U$形式。
4. $\mathbb{R}^3$中的实超曲面$x_1^2 + x_2^2 + x_3^2 = 1$是由多项式给出的闭集。它有$H_2 \neq 0$，尽管$n = 2$是它的维数，而非其一半。@prop:mrse-half-index的证明中，哪一步没有实形式？
:::

::: exercise exr:mrse-lefschetz {level=4 source=andreottifrankel1959}
设$W \subset \mathbb{C}P^N$是实维数为$2n$的闭子流形，$P$是超平面，例如$z_0 = 0$，并设$A = W \cap P$。假设$V = W \setminus P$是$\mathbb{C}P^N \setminus P = \mathbb{C}^N$中维数为$n$的非奇异仿射簇，且$A$是$W$的子流形。证明勒夫谢茨的超平面截面定理：$H_k(W, A; \mathbb{Z}) = 0$对$k < n$成立。因此$H_k(A) \to H_k(W)$对$k < n - 1$是同构，对$k = n - 1$是满射。

1. 设$L_p$是$V$上的恰当莫尔斯函数，且$W_a = A \cup \{ x \in V : L_p(x) \geq a \}$。证明$W_a$是$W$的闭子集，且是$A$的邻域；并且，当$a$充分大时，$A$的每个邻域都包含$W_a$。
2. $-L_p$的临界点可以有哪些指标？利用@thm:mrse-cell和切除，推出：若$a$大于所有临界值，则对$k < n$有$H_k(W, W_a) = 0$。
3. 设$T$是围绕$A$的闭管状邻域（@thm:tubn-tubular）。求$a < a'$，使其满足$W_{a'} \subseteq T \subseteq W_a$。证明包含映射$A \to T$和$W_{a'} \to W_a$是同伦等价，并由此推出：对任意$k$，$H_k(A) \to H_k(W_a)$都是同构。
4. 完成证明。对不包含在$P$中的线性子空间$W = \mathbb{C}P^n$检验该定理。对于$\mathbb{C}P^3$中与$\mathbb{C}P^1 \times \mathbb{C}P^1$微分同胚的曲面$z_0z_3 = z_1z_2$，以及其中的一条二次曲线$A$，该定理说明什么？
:::

::: exercise exr:mrse-random {level=2 compute=true}
取环面上的随机三角多项式：对满足$|j|, |k| \leq 2$的每一对$(j, k) \neq (0, 0)$，把$a_{jk}\cos(jx + ky + \varphi_{jk})$求和，每一对相反的数对只取一项。振幅$a_{jk}$服从正态分布，相位$\varphi_{jk}$服从均匀分布。

1. 用@alg:mrse-critical-points求出这类函数（$200$个）的所有临界点，并检验莫尔斯不等式。
2. 共有多少个临界点？每个临界点各出现多少次？为什么这个数总是偶数？
3. 比较极小值点、鞍点和极大值点的平均个数。解释你看到的现象。
:::

::: exercise exr:mrse-lean {level=3 lean=true}
在Lean中证明一元情形的莫尔斯引理：若光滑函数$f$满足$f(0) = f'(0) = 0$和$f''(0) > 0$，则在$0$附近，它是某个光滑函数$y$的平方，且满足$y(0) = 0$和$y'(0) > 0$。由反函数定理，$y$此时是一个局部坐标。

```lean
import Mathlib.Analysis.Calculus.ContDiff.Deriv
import Mathlib.Analysis.Calculus.ParametricIntervalIntegral
import Mathlib.Analysis.SpecialFunctions.Sqrt
import Mathlib.MeasureTheory.Integral.IntervalIntegral.FundThmCalculus

open scoped ContDiff Topology

example (f : ℝ → ℝ) (hf : ContDiff ℝ ∞ f) (h0 : f 0 = 0) (h1 : deriv f 0 = 0)
    (h2 : 0 < deriv (deriv f) 0) :
    ∃ y : ℝ → ℝ, ContDiffAt ℝ ∞ y 0 ∧ y 0 = 0 ∧ 0 < deriv y 0 ∧
      ∀ᶠ x in 𝓝 0, f x = y x ^ 2 := by
  sorry
```
:::

## 讨论一下

- 拿起一个带把手的杯子并转动它。高度是杯面（一个环面）上的函数。在哪些位置，它有许多临界点？临界点最少可以有多少个？你能找到一个使高度不是莫尔斯函数的位置吗？
- 在一张岛屿地图上，一位朋友数了山峰、山口和盆地最低点的个数。他发现山口和山峰一样多，而且没有盆地。海岸是一条闭曲线，其上高度为$0$，且没有临界点。这个计数哪里有问题，或者哪个假设不成立？
- 两个人对同一个流形有不同的莫尔斯函数。一个函数有$4$个临界点，另一个有$30$个。两人都知道关于这个流形的什么？只有第一人知道什么？

*项目*。取真实地球某一区域（例如某个免费数字高程模型的一部分）的高程网格。把它的边界连到一个比所有其他顶点都低的新顶点，使曲面成为球面。用@alg:mrse-discrete-gradient计算离散梯度，并统计临界顶点、边和方格。它们中有多少属于真实的山峰和山口，有多少来自数据噪声？把高程平滑后再统计一次。
