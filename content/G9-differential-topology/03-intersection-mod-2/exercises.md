---
title: 练习
---

::: exercise exr:mint-great-circles {level=1}
设$C_1 \neq C_2$是$S^2$上的两个大圆。

1. 证明它们是横截的，并求出$C_1 \cdot C_2$和$C_1 \cdot C_1$。
2. 它们在$\mathbb{R}P^2$中的像相交于一点。为什么这不与第1部分矛盾？
:::

::: exercise exr:mint-circle-plane {level=1}
$\mathbb{R}^3$中的一个圆和一个平面最多能有几个公共点？在哪些情形下它们横截？与@ex:mint-plane-curves比较。
:::

::: exercise exr:mint-torus-self {level=1}
设$f$是环面上属于类$(2, 1)$的闭路。

1. 计算$I_2(f, f)$，并为直线$f$找一个同伦于$f$且不经过$f$的闭路。
2. 对哪些类$(c, d)$，$f$与类$(c, d)$的闭路的相交次数等于$1$？
3. 哪些闭路与每个闭路的相交次数都是$0$？
:::

::: exercise exr:mint-two-colours {level=1}
闭合曲线$f \colon S^1 \to \mathbb{R}^2$是光滑的，满足$f' \neq \mathbf{0}$，且只在有限多个点自交。给补集的每个区域染上红色或蓝色，使曲线每段弧两侧的区域颜色不同。证明你的规则有效。
:::

::: exercise exr:mint-lean-parity {level=1 lean=true}
在Lean中证明端点数量的两个事实。

1. 在一个有限图中，若每个顶点的度为$1$或$2$，则度为$1$的顶点个数为偶数。
2. 有限多个互不相交的闭区间$[a_i, b_i]$，满足$a_i < b_i$，其端点总数为偶数。

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Combinatorics.SimpleGraph.DegreeSum
import Mathlib.Order.Interval.Set.Basic

example {V : Type*} [Fintype V] (G : SimpleGraph V) [DecidableRel G.Adj]
    (h : ∀ v, G.degree v = 1 ∨ G.degree v = 2) :
    Even (Finset.univ.filter fun v => G.degree v = 1).card := by
  sorry

example {n : ℕ} (a b : Fin n → ℝ) (hab : ∀ i, a i < b i)
    (hd : Pairwise fun i j => Disjoint (Set.Icc (a i) (b i)) (Set.Icc (a j) (b j))) :
    Even (Finset.univ.image a ∪ Finset.univ.image b).card := by
  sorry
```
:::

::: exercise exr:mint-homotopy-point {level=2}
设紧致无边集为$X$，$\dim X = \dim N$，又设$y$为同伦光滑映射$g_0, g_1 \colon X \to N$的正则值。

1. 不用@cor:trnv-fixed-boundary，证明@thm:mint-homotopy的第1部分对$Z = \{y\}$成立。用@lem:pou-stack和萨德定理，改为移动点$y$，而不是移动同伦。
2. 对于$X = S^1$、$N = \mathbb{R}$和$y = 0$，找出一个光滑同伦$G$，使得$0$是$g_0$和$g_1$的正则值，但$G^{-1}(0)$不是流形。
:::

::: exercise exr:mint-core-complement {level=2}
1. 证明：莫比乌斯带$E_1$中，核心的补集是连通的。
2. 设$C$是连通曲面$N$中的一条单侧曲线。证明$N \setminus C$是连通的。
:::

::: exercise exr:mint-mobius-sphere {level=2}
1. 设$S \subset S^3$为一个无边界的紧致曲面。假设$S$包含一条单侧曲线$C$。将$C$沿$S$在$S^3$中的法丛方向推向一个与$S$恰好相交一次的闭合曲线，并得出矛盾。不使用@thm:mint-separation。
2. 证明$S^1 \times S^2$有一个子流形，它是克莱因瓶。
:::

::: exercise exr:mint-loops {level=2}
设$N$是无边界的曲面，$f, g \colon S^1 \to N$是满足$I_2(f, g) = 1$的闭路。证明：

1. $f$和$g$都不同伦于常值映射；
2. 不存在闭路$h$，使$f$同伦于$z \mapsto h(z^2)$。
:::

::: exercise exr:mint-no-antipode {level=2}
设$n \geq 1$，又设$f \colon S^n \to S^n$连续，且对所有$\mathbf{x}$都有$f(\mathbf{x}) \neq -\mathbf{x}$。证明$\deg_2 f = 1$。逆命题成立吗？
:::

::: exercise exr:mint-antipodal {level=2}
设$n \geq 1$。证明$S^n$的对径映射不同伦于常值映射。由此推出：对每个连续映射$f \colon S^n \to S^n$，若$\deg_2 f = 0$，则必有点使$f(\mathbf{x}) = \mathbf{x}$，也有点使$f(\mathbf{x}) = -\mathbf{x}$。
:::

::: exercise exr:mint-square-root {level=2}
设$m \geq 2$为整数。证明：若$m$为偶数，则不存在连续映射$s \colon S^1 \to S^1$使对所有$z$都有$s(z)^m = z$。该论证对$m = 3$能得出什么？
:::

::: exercise exr:mint-ray-torus {level=2 compute=true}
设$T$为满足$(\sqrt{x^2 + y^2} - 2)^2 + z^2 = 1$的所有点构成的环面。将两个角的方形区域分成$n \times k$个矩形，再把每个矩形分成两个三角形。这样就得到一个闭合网格，其顶点都在$T$上。

1. 在盒子$|x|, |y| \leq 3.2$、$|z| \leq 1.2$中任取$10000$个随机点。对网格$12 \times 6$、$24 \times 12$和$48 \times 24$，比较@alg:mint-ray-parity的结果与$(\sqrt{x^2 + y^2} - 2)^2 + z^2 - 1$的符号。有多少个点处两者不同？
2. 这个网格不是环面。为每个网格找出一个$\delta$，使得在距$T$超过$\delta$的每一点上，两个结果必须一致，并证明这一点。
:::

::: exercise exr:mint-diagonal-euler {level=3}
设$M$是$1$维或$2$维无边界紧致流形，对角线为$\Delta \subset M \times M$。证明$\Delta \cdot \Delta \equiv \chi(M) \pmod 2$。对曲面取光滑三角剖分，并在每个三角形上用重心坐标$b_0, b_1, b_2$定义如下向量场：
$$ \dot b_i = b_i (b_i - b_0^2 - b_1^2 - b_2^2) . $$
:::

::: exercise exr:mint-projective-boundary {level=3}
设$n \geq 2$为偶数。证明$\mathbb{R}P^n$不是紧致流形的边界。假设$\mathbb{R}P^n = \partial W$，将两个$W$沿边界粘合，并应用@prop:pdual-odd-euler。那么$n = 1$和$n = 3$的情形如何？
:::

::: exercise exr:mint-odd-polynomial {level=3}
1. 由@prop:mint-bezout推出：奇次实系数多项式有实根。
2. 设$q_1, \dots, q_n$是$n$个变量的奇次实系数多项式，次数分别为$d_1, \dots, d_n$。设这些最高次齐次部分在$\mathbb{R}^n$中只有公共零点$\mathbf{0}$。证明$q_1, \dots, q_n$在$\mathbb{R}^n$中有公共零点。
3. 举一个例子说明，对最高次部分的条件是必要的。
:::

::: exercise exr:mint-lusternik {level=3}
1. 设$S^2 = F_1 \cup F_2 \cup F_3$，其中$F_i$为闭集。证明其中至少有一个集合包含两个对径点。对$S^n$和$n + 1$个闭集陈述并证明同样的结论。
2. 用四个闭集覆盖$S^2$，使得没有一个集合包含两个对径点。
:::

::: exercise exr:mint-necklace {level=4 source=matousek2003}
一条开项链的珠子有$m$种颜色，每种颜色的珠子都是偶数个。两个小偷要沿珠子之间的缝隙剪开项链，并分配各段，使两人得到每种颜色的珠子数都相同。证明剪$m$次就够了。先允许从珠子中间剪开：点$\mathbf{x} \in S^m$给出$m + 1$段，长度分别为$x_0^2, \dots, x_m^2$（项链长为$1$），而$x_j$的符号决定各段归谁。
:::

## 讨论

- 你的朋友画了一条又长又乱的闭合曲线，并在某处放了一枚硬币。你可以在纸上放一根直棍。怎样判断硬币在曲线里面？如果直棍碰到曲线，或落在交叉点上，怎么办？
- 把一张纸做的莫比乌斯带沿中心线剪开，再把一个圆环带沿中心线剪开。你会得到几块？用$C \cdot C$解释这两个结果。
- 一个三明治有面包、奶酪和火腿。如果允许弯曲的切割，例如两个共边的半平面，关于平分的陈述中哪一部分会改变？你预计能平分多少组？给出理由，并说明证明这一点需要什么。

*项目.* 为平面多边形编写一个程序：用射线法逐像素给闭合曲线的各个区域着色，与@fig:mint-winding一样。对顶点位于像素上的多边形，比较精确推进法和浮点数法在时间和误差上的表现。
