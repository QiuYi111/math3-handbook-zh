---
title: 练习
---

::: exercise exr:hndl-annulus-mobius {level=1}
1. 求出环面$S^1 \times [0, 1]$和莫比乌斯带所需的最少纽孔分解。
2. 找出将环面相对于一个边界圆圈、以及相对于两个圆圈进行分解的方法。
:::

::: exercise exr:hndl-extreme-index {level=1}
一个索引为$0$的柄的连接球和带球分别是什么？一个索引为$n$的柄的连接球和带球又是什么？在两种情况下，上边界成分的数量如何变化？对于$n = 1$有什么特殊之处？
:::

::: exercise exr:hndl-count {level=1}
设$c_\lambda$为分解中的柄的数量。

1. 一个闭连通3-流形有一种分解，含一个0-柄、五个1-柄和一个3-柄。2-柄有多少个？
2. 一个闭的4维流形具有一个0柄、$b$个索引为$2$的柄以及一个4柄的分解。求$\chi$和所有同调群。
3. 一个闭定向曲面，其亏格为$g$时，最少需要多少个柄？
:::

::: exercise exr:hndl-dual-projective {level=1}
取带有一个柄的$\mathbb{R}P^2$的分解，该柄对应下标$0$、$1$、$2$。

1. 描述对偶分解及其矩阵。
2. 将矩阵代入@eq:hndl-dual-matrix。为何该公式不成立？在哪些系数下它成立？
:::

::: exercise exr:hndl-sphere-product {level=2}
设 $p, q \geq 1$。

1. 求$S^p \times S^q$的一种分解，它有四个柄，指标分别为$0$、$p$、$q$和$p + q$。中间两个柄的附着球面是什么？它们如何位于0-柄的边界$S^{p+q-1}$中？
2. 证明此分解中的所有矩阵$D_\lambda$均为$0$，并求其上同调。
:::

::: exercise exr:hndl-torus-slope {level=2}
沿环面$\partial V$上一条在$V$方向绕$p \geq 0$圈、在子午线方向绕$q$圈的直线曲线，把 2-柄附着到实心环面$V = S^1 \times D^2$上，其中$p$与$q$互素。把结果记作$W$。

1. 证明$\partial W$是球面。
2. 计算$\pi_1(W)$和$H_2(W)$。
3. 证明$W$在$p = 1$时是球，描述$W$在$p = 0$和$p \geq 2$（闭流形）时的情形。
:::

::: exercise exr:hndl-surface-one-disc {level=2}
在不用正文的情况下证明@prop:hndl-one-zero-handle对闭连通曲面成立。为每一步画图：一个圆盘带一条导向另一个圆盘的带子，所有圆盘和带子的图，以及同样图形的俯视图。
:::

::: exercise exr:hndl-simply-connected {level=2}
1. 用@thm:hndl-surfaces证明：一个闭合连通曲面，若其基本群为平凡群，则与$S^2$微分同胚。
2. 设$F$是边界非空的紧致连通曲面，且$\pi_1(F)$平凡。证明$F$与$D^2$微分同胚。
:::

::: exercise exr:hndl-boundary-sum {level=2}
设$W$和$W'$是带边界的紧致连通定向$4k$维流形，且$k \geq 1$。证明边界连通和$W \natural W'$的相交形式是$Q_W \oplus Q_{W'}$的正交和，且$\sigma(W \natural W') = \sigma(W) + \sigma(W')$。哪个带框架的链环给出$W_L \natural W_{L'}$？
:::

::: exercise exr:hndl-free-group {level=2}
1. 一个紧致连通流形$W$的维数为$n \geq 2$，它有一个由一个 0-柄和$g$个指标为$1$的柄组成的分解。证明$\pi_1(W)$是自由群，有$g$个生成元。
2. 证明厚环面$T^2 \times [0, 1]$和闭的三维流形都不存在这种分解。
:::

::: exercise exr:hndl-lens-sum {level=2}
设$M = L(p, q) \# L(p', q')$，其中$p, p' \geq 2$。

1. 求$M$的一个分解，含一个 0-柄和一个 3-柄，并求其矩阵和同调群。
2. 设$p = 2$和$p' = 3$。找出@eq:hndl-slide-action形式的一系列列与行变换，把$D_2$变成元素取自$1$和$6$的矩阵。比较$M$与$L(6, 1)$的同调群。
3. $M$与$L(6, 1)$同伦等价吗？
:::

::: exercise exr:hndl-heegaard-genus {level=3}
1. 证明每个闭连通三维流形，无论是否定向，都满足$\chi = 0$。使用一个把它分割开的曲面。
2. 设$M$有一个亏格为$g$的海格尔分解。证明$\pi_1(M)$有$g$个生成元。因此当$g \geq 3$时，对环面$T^3$成立。
3. 求$T^3$的一个亏格为$3$的海格尔分解。
:::

::: exercise exr:hndl-hopf-attaching {level=3}
设$p_2 = [0, 0, 1] \in \mathbb{C}P^2$，并设$W$为$\mathbb{C}P^2$去掉$p_2$周围一个小开球后的结果。

1. 证明$W$以直线$\mathbb{C}P^1 = \{ z_2 = 0 \}$为形变收缩核。证明 4-柄的附着映射再复合这个收缩，就是霍普夫映射$h \colon S^3 \to \mathbb{C}P^1$，$h(z_0, z_1) = [z_0, z_1]$。
2. 考察@eq:hndl-unknot-framing中 2-柄的附着映射$\varphi_1$，即$\varphi_1(z, y)$，其中$y$固定。证明这些圆是$h$的纤维。因此$h$的任意两条纤维链接数为 1。
3. 证明$h$不同伦于常值映射。
:::

::: exercise exr:hndl-surgery-product {level=3}
设$p \geq 0$，设$q \geq 1$，并设$S^p \times D^q \subset S^{p+q}$为球面$S^p \subset \mathbb{R}^{p+1} \times 0$的标准管状邻域。

1. 证明对它作手术得到$S^{p+1} \times S^{q-1}$。
2. 沿$S^{p+q} \times 0$把球粘到迹上。这是哪个流形？
3. 设$A \colon S^p \to \mathrm{SO}(q)$为光滑的，并使用框架$(x, y) \mapsto (x, A(x)y)$。证明手术结果是总空间为$S^{p+1}$上的纤维为$S^{q-1}$的纤维丛。
:::

::: exercise exr:hndl-unimodular {level=3}
1. 证明每个对称整数矩阵$Q$都是某个带框架的链环的链接矩阵。
2. 对哪些$Q$，该 4 维流形的边界具有与$S^3$相同的同调群？找出所有两行矩阵中对应变于的这类矩阵。
3. 对每个有限循环群作为$H_1(\partial W_L)$，找出一个两分支的带框架链环，链接数为$1$，框架分别为$n_1$和$n_2$。
:::

::: exercise exr:hndl-poincare-sphere {level=4 source=gompfstipsicz1999}
设$M = \partial W$为@ex:hndl-e8的 4 维流形的边界。设$P$为$S^2$去掉三个开圆盘后的结果。

1. 证明$M$是$P \times S^1$与三个实心环面$T_1$、$T_2$、$T_3$的并。证明圆$t = x \times S^1$的同调类分别是$H_1(T_1)$、$H_1(T_2)$、$H_1(T_3)$中生成元的$\pm 2$、$\pm 3$、$\pm 5$倍。
2. 求$M$的一个亏格为$2$的海格尔分解。（用一个管子把$T_1$和$T_2$连接起来。）
3. 证明$\pi_1(M)$有一个满同态到交错群$A_5$。因此$M$具有与$S^3$相同的同调群，但不与$S^3$同伦等价。
:::

::: exercise exr:hndl-random-links {level=2 compute=true}
随机选取$100$个共有四行、元素取值在$-s$与$s$之间的对称矩阵。由@exr:hndl-unimodular，每个矩阵都对应一个四分支的带框架链环。

1. 对每个矩阵，用@alg:hndl-homology计算其边界的$H_1$。用行列式检验每个有限群的阶。
2. 对$s = 1$和$s = 3$，数出有限群的个数和平凡群的个数。对$s = 1$也计算在所有矩阵中的精确比例。当$s$很大时，你预期会怎样？
:::

::: exercise exr:hndl-lean-matrices {level=2 lean=true}
用 Lean 证明两个代数事实。若整数矩阵$A$的行列式为$\pm 1$，则每个整数向量都是$Aw$，其中$w$为某个整数向量，因此余核为$0$。对于$\mathbb{Q}$上有限维向量空间的有限复形，维数的交错和等于同调维数的交错和。在代码中，空间`C (k + 1)`位于位置$k$，复形终止于位置$n$，两端的映射都是$0$。

```lean
example {n : ℕ} (A : Matrix (Fin n) (Fin n) ℤ) (h : A.det = 1 ∨ A.det = -1)
    (v : Fin n → ℤ) : ∃ w, A.mulVec w = v := by
  sorry

/-- The dimension of the homology at `B` for `A → B → C`. -/
noncomputable def homologyDim {A B C : Type} [AddCommGroup A] [Module ℚ A]
    [AddCommGroup B] [Module ℚ B] [AddCommGroup C] [Module ℚ C]
    (f : A →ₗ[ℚ] B) (g : B →ₗ[ℚ] C) : ℕ :=
  finrank ℚ (LinearMap.ker g ⧸ (LinearMap.range f).submoduleOf (LinearMap.ker g))

example (C : ℕ → Type) [∀ k, AddCommGroup (C k)] [∀ k, Module ℚ (C k)]
    [∀ k, FiniteDimensional ℚ (C k)] (d : ∀ k, C (k + 1) →ₗ[ℚ] C k)
    (hd : ∀ k, d k ∘ₗ d (k + 1) = 0) (n : ℕ) (h0 : d 0 = 0) (hn : d (n + 1) = 0) :
    ∑ k ∈ Finset.range (n + 1), (-1 : ℤ) ^ k * finrank ℚ (C (k + 1)) =
      ∑ k ∈ Finset.range (n + 1), (-1 : ℤ) ^ k * homologyDim (d (k + 1)) (d k) := by
  sorry
```
:::

## 谈谈它

- 一位朋友说：“矩阵告诉我关于流形的一切。”本章的哪些例子说明这句话不对？矩阵能告诉你什么，哪些东西只在图中出现？
- 剪一条长纸带，扭若干整圈后把两端粘起来。如何用一根沿边缘的线测量圈的数目？这个数与框架有什么关系？
- 你有一团黏土、一些黏土条和一些黏土板。你会按什么顺序建造一个空心环面？陶匠又是按什么顺序建造的？把这两种顺序与按指标排列的柄的顺序比较。

*项目* 选一座小房子或一个机器零件，把它的表面描述为一个带柄实体的边界。数出该实体的 0-柄、1-柄和 2-柄的个数，并由这些数算出每个边界曲面的亏格。然后写出矩阵，运行@sec:hndl-computing中的程序，并把同调群与你看到的结果作比较。
