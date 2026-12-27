---
title: 答案与解法
---

## 自我检测

::: answer chk:exc-examples
1. 在$B$处正合，说明$B$是$f$的余核，因此$B \cong \mathbb{Z} / m \mathbb{Z}$。
2. 群 $\mathbb{Z}$是自由群，因此序列分裂，且 $\mathbb{Z}^3 \cong A \oplus \mathbb{Z}$成立。所以 $A$是 $\mathbb{Z}^3$的子群，是有限生成且无挠的，根据有限生成阿贝尔群的结构定理，它是自由群。在直和中秩相加，因此 $A$的秩为 $3 - 1 = 2$。
3. 每个边界都是一个循环，因为 $\partial \partial = 0$。链 $\partial u$ 位于 $U$ 中，并且它等于 $-\partial v$，而后者位于 $V$ 中。所以它是 $U \cap V$ 的带的一个循环。
:::

::: answer chk:exc-long-exact
1. 序列 $H_n(A_\bullet) \to H_n(B_\bullet) \to H_n(C_\bullet) \to H_{n-1}(A_\bullet)$由 @thm:exc-long-exact正合，其两端群为 $0$。因此 $j_*$是单射且满射的。
2. 空集没有奇异单形，所以$C_\bullet(\varnothing) = 0$和$C_\bullet(X, \varnothing) = C_\bullet(X)$。所以$H_n(X, \varnothing) = H_n(X)$。
3. 对的序列末尾是 $H_0(A) \to H_0(X) \to H_0(X, A) \to 0$。群 $H_0(X)$是 $\mathbb{Z}$，由任意一点（@thm:shom-h0）的类生成。点 $A$ 给出一个 $H_0(A)$ 的类，它映到这个生成元上。因此 $i_*$是满射，由正合性得 $H_0(X, A) = 0$。
:::

::: answer chk:exc-excision
1. 是的。$A$在$S^1$中的内部是开上半圆弧，它包含闭集 $Z$。切除后剩下的对是$S^1$去掉北极，即一条开弧，其子空间是 $A \setminus Z$，即两端的两条不相交的弧。两者都是直线的一部分，于是对的序列给出 $H_1(S^1, A) \cong \tilde{H}_0(A \setminus Z) \cong \mathbb{Z}$ 以及 $H_n(S^1, A) = 0$（对 $n \ne 1$）。
2. 一列面 $\sigma_0 \subset \sigma_1 \subset \sigma_2 \subset \sigma_3$ 就是这 $4$ 个顶点的一个排列，所以 $4! = 24$ 维单形有 $3$ 个。
3. 不对。好对 $(X, A)$ 要求 $A$ 是 $X$ 中的闭集，而 $\mathbb{Q}$ 不是 $\mathbb{R}$ 中的闭集。
:::

::: answer chk:exc-spheres
1. 空间$S^1 \times \mathbb{R}^5$形变收缩到$S^1 \times \{ 0 \}$，因此它具有$S^1$的同调（@thm:shom-homotopy-invariance）。所以$H_0 \cong H_1 \cong \mathbb{Z}$，且对$k \ge 2$有$H_k = 0$。
2. 由@prop:exc-suspension，对每个$k \ge 0$有$\tilde{H}_{k+1}(S X) \cong \tilde{H}_k(X) = 0$。悬垂是道路连通的，所以$\tilde{H}_0(S X) = 0$也成立。$S X$的所有约化群都是$0$。
3. 不对。映射$f(x) = \frac{1}{2} (x + e_1)$将开圆盘映射到自身，因为$|f(x)| < \frac{1}{2} (1 + 1) = 1$。固定点会满足$x = e_1$，但该点不在开圆盘内。布劳威尔定理需要闭圆盘。
:::

::: answer chk:exc-mayer-vietoris
1. 弧$U$和$V$都可缩，而$U \cap V$是两条不相交的弧，所以$\tilde{H}_0(U \cap V) \cong \mathbb{Z}$。约化序列中含有$0 \to \tilde{H}_1(S^1) \xrightarrow{\partial} \tilde{H}_0(U \cap V) \to 0$，因为$U$和$V$的群是$0$。所以$H_1(S^1) \cong \mathbb{Z}$，其余约化群是$0$。
2. 这里$X$是一个圆，满足$H_1(X) \cong \mathbb{Z}$和$H_2(X) = 0$，并且$[\varphi] = 2$。所以@eq:exc-two-cell是$0 \to H_2(\mathbb{R}P^2) \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to H_1(\mathbb{R}P^2) \to 0$。乘以$2$是单射，余核为$\mathbb{Z}/2$。所以$H_2(\mathbb{R}P^2) = 0$和$H_1(\mathbb{R}P^2) \cong \mathbb{Z}/2$。
3. 球面上一点有闭圆盘作为邻域，所以@eq:exc-wedge适用。它给出$\tilde{H}_n(S^1 \vee S^2) \cong \tilde{H}_n(S^1) \oplus \tilde{H}_n(S^2)$。所以$H_0 \cong H_1 \cong H_2 \cong \mathbb{Z}$，且对$n \ge 3$有$H_n = 0$。
:::

::: answer chk:exc-invariance
1. $\mathbb{R}$的每一点都有邻域$\mathbb{R}$，所以由@prop:exc-manifold-local的第1部分，该群在度$1$时是$\mathbb{Z}$，在其他度时是$0$。半直线是$\mathbb{H}^1$，而$0$位于它的边界上，所以由第2部分，它在$0$处的所有局部群都是$0$。直接看：$[0, \infty)$和$(0, \infty)$都可缩。
2. 由@prop:exc-complements的第2部分，取$n = 4$和$k = 1$，唯一的非零约化群是$\tilde{H}_2 \cong \mathbb{Z}$。所以$H_0 \cong H_2 \cong \mathbb{Z}$，其余群为$0$。
3. 不是。由@thm:exc-invariance-domain，像集应是$\mathbb{R}^2$中的开集。点 $0$ 在 $\mathbb{H}^2$ 中，其附近有满足 $t > 0$ 的点 $(0, -t)$，这些点不在 $\mathbb{H}^2$ 中，所以 $\mathbb{H}^2$ 不是开集。
:::

## 练习题

::: solution exr:exc-disc-pair
空间$S^{n-1}$对$n \ge 1$不是空集，所以这对的约化序列适用：
$$ \tilde{H}_k(D^n) \to H_k(D^n, S^{n-1}) \xrightarrow{\partial} \tilde{H}_{k-1}(S^{n-1}) \to \tilde{H}_{k-1}(D^n) . $$
圆盘可缩，所以两端群是$0$，且$\partial$是同构。由@thm:exc-spheres，对$k = n$有$H_k(D^n, S^{n-1})$是$\mathbb{Z}$，对 $k \ne n$ 它是$0$。

对$(D^n, S^{n-1})$是好对，且$D^n / S^{n-1} \cong S^n$。所以由@prop:exc-good-pair-quotient得$H_k(D^n, S^{n-1}) \cong \tilde{H}_k(S^n)$，答案相同。
:::

::: solution exr:exc-wedge-mv
把第二个圆的开弧收缩到$x_0$。这个形变收缩把$U$收缩到第一个圆上，所以$U$与$S^1$同伦等价，$V$也如此。交集$U \cap V$是两条开弧的并，即以$x_0$为中心的十字。它形变收缩到$x_0$，所以可缩。

$U$和$V$的内部覆盖$X$，且$U \cap V$非空。在简化序列中，$U \cap V$的群为$0$，所以
$$ \Psi \colon \tilde{H}_n(U) \oplus \tilde{H}_n(V) \to \tilde{H}_n(X) $$
是同构。所以$H_1(X) \cong \mathbb{Z}^2$、$H_0(X) \cong \mathbb{Z}$，且对$n \ge 2$有$H_n(X) = 0$。这与@eq:exc-wedge一致，而$\Psi$正是那里由两个包含映射诱导的映射。
:::

::: solution exr:exc-euler-sphere
对于$n \ge 1$，$b_0(S^n) = b_n(S^n) = 1$，而其他贝蒂数都是$0$。所以$\chi(S^n) = 1 + (-1)^n$。对于$n = 0$，其和是$b_0 = 2$，这与上述公式相同。

$(n + 1)$-单纯形的边界有$n + 2$个顶点，其中每$k + 1$个顶点张成一个$k$-单形（$0 \le k \le n$）。因此，这些计数交替求和得到
$$ \sum_{k=0}^{n} (-1)^k \binom{n + 2}{k + 1} = - \sum_{j=1}^{n+1} (-1)^j \binom{n + 2}{j} = 1 + (-1)^{n+2} = 1 + (-1)^n , $$
因为 $j$ 从$0$到$n + 2$求和为 $(1 - 1)^{n+2} = 0$。
:::

::: solution exr:exc-pair-point
该对的序列是
$$ 0 \to H_1(S^1) \to H_1(S^1, A) \xrightarrow{\partial} H_0(A) \xrightarrow{i_*} H_0(S^1) \to H_0(S^1, A) \to 0 , $$
因为 $H_1(A) = 0$。这里 $H_0(A) \cong \mathbb{Z}^2$，每个点对应一个生成元，且 $i_*(a, b) = a + b$。这个映射是满射，所以 $H_0(S^1, A) = 0$。它的核由 $(1, -1)$ 生成。因此 $0 \to \mathbb{Z} \to H_1(S^1, A) \to \mathbb{Z} \to 0$ 是正合的。它分裂，因为 $\mathbb{Z}$ 是自由群，且 $H_1(S^1, A) \cong \mathbb{Z}^2$。对于 $n \ge 2$，群 $H_n(S^1)$ 和 $H_{n-1}(A)$ 都是 $0$，所以 $H_n(S^1, A) = 0$。

这对空间是良对的：$A$ 是围绕其各点的两个小闭弧的形变收缩核。商空间 $S^1 / A$ 是一个把两点粘成一点的圆，即楔积 $S^1 \vee S^1$。由 @prop:exc-good-pair-quotient 和 @eq:exc-wedge，得 $H_1(S^1, A) \cong \tilde{H}_1(S^1 \vee S^1) \cong \mathbb{Z}^2$，如前所述。
:::

::: solution exr:exc-lean-exact
展开定义。对每一个`y`，我们证明两个方向。`y`约化为`0`当且仅当`2`整除`y`，此时`y = 2 * k`。

```lean
import Mathlib.Algebra.Exact.Basic
import Mathlib.Data.ZMod.Basic

example : Function.Exact (fun n : ℤ => 2 * n) (fun n : ℤ => (n : ZMod 2)) := by
  intro y
  constructor
  · intro h
    obtain ⟨k, hk⟩ := (ZMod.intCast_zmod_eq_zero_iff_dvd y 2).mp h
    exact ⟨k, hk.symm⟩
  · rintro ⟨k, rfl⟩
    exact (ZMod.intCast_zmod_eq_zero_iff_dvd _ 2).mpr ⟨k, rfl⟩
```

第一个映射是单射，第二个是满射。因此序列 $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ 是短正合的，且不分裂，因为 $\mathbb{Z}$ 中没有阶为 $2$ 的元素。
:::

::: solution exr:exc-punctured-space
对$k$归纳。对于$k = 1$，$X$ 的同伦型为 $S^{n-1}$（@prop:htpy-punctured-space），@thm:exc-spheres 给出这些群。

设$k \ge 2$。旋转空间，使点$p_1, \dots, p_k$的第一坐标互不相同，且$p_k$最大。选取$c$和$\delta > 0$，使得薄层$c - \delta < x_1 < c + \delta$中没有点$p_i$，并且只有$p_k$满足$x_1 > c$。令
$$ A = \{ x_1 > c - \delta \} \setminus \{ p_k \} , \qquad B = \{ x_1 < c + \delta \} \setminus \{ p_1, \dots, p_{k-1} \} . $$
这些开集覆盖$X$。开半空间同胚于$\mathbb{R}^n$，所以$A$是$\mathbb{R}^n$去掉一个点，而$B$是$\mathbb{R}^n$去掉$k - 1$个点。交集是开薄层，它是凸的且非空。它的约化群为$0$，所以约化序列给出$\tilde{H}_i(X) \cong \tilde{H}_i(A) \oplus \tilde{H}_i(B)$。由归纳法，当$i = n - 1$时它为$\mathbb{Z} \oplus \mathbb{Z}^{k-1}$，否则为$0$。

对于$n = 1$，同样的论证成立，结论为：$\tilde{H}_0(X) \cong \mathbb{Z}^k$。但现在这个群位于$0$次，所以它计数道路连通分支。直线去掉$k$个点后是$k + 1$个开区间。
:::

::: solution exr:exc-knot-complement
由@prop:exc-complements的第2部分，取$n = 3$和$k = 1$，得$H_0(S^3 \setminus C) \cong H_1(S^3 \setminus C) \cong \mathbb{Z}$，其余群为$0$。这对每一个嵌入圆都成立。

取$S^3 = \{ (z, w) \in \mathbb{C}^2 : |z|^2 + |w|^2 = 1 \}$和无结$\{ w = 0 \}$。它的补集是集合$w \ne 0$。同伦$((z, w), t) \mapsto ((1 - t) z, w) / |((1 - t) z, w)|$始终留在该集合中，并将它形变收缩到圆$z = 0$上。因此无结的群是$\mathbb{Z}$。

由@prop:svk-trefoil，三叶结的群是$G = \langle x, y \mid x^2 = y^3 \rangle$。它满射到$\mathbb{Z}/2 \ast \mathbb{Z}/3$，其中$x$和$y$映到生成元。在这个自由积中，$x y$和$y x$是不同的约化词，所以$G$不是阿贝尔群，也不同构于$\mathbb{Z}$。$G$的阿贝尔化是$\mathbb{Z}^2 / \langle (2, -3) \rangle$。向量$(2, -3)$是$\mathbb{Z}^2$的基$(2, -3), (1, -1)$的一部分，因为行列式为$1$。因此商群是$\mathbb{Z}$，这正是@thm:shom-hurewicz所要求的。
:::

::: solution exr:exc-four-lemma
1. 这是@prop:exc-five-lemma证明的后半部分。设$z \in B_3$。由于$f_4$是满射，有$\beta_3 z = f_4(y)$。于是$f_5(\alpha_4 y) = \beta_4 \beta_3 z = 0$，所以$\alpha_4 y = 0$，因为$f_5$是单射；且$y = \alpha_3 x$。现在$\beta_3 (z - f_3 x) = 0$，所以$z - f_3 x = \beta_2 f_2(v)$，因为$f_2$是满射。因此$z = f_3(x + \alpha_2 v)$。
2. 这是前半部分。设$f_3(x) = 0$。于是$f_4(\alpha_3 x) = 0$，所以$\alpha_3 x = 0$，因为$f_4$是单射；且$x = \alpha_2 y$。现在$\beta_2 f_2(y) = 0$，所以$f_2(y) = \beta_1 f_1(w)$，因为$f_1$是满射。于是$f_2(y - \alpha_1 w) = 0$，所以$y = \alpha_1 w$，因为$f_2$是单射；且$x = \alpha_2 \alpha_1 w = 0$。
3. 五项引理需要中间项之间的同态$f_3$，且所有方块都可交换。端项之间的抽象同构并不能给出这样的映射。事实上，这里不存在这样的$f_3$：每一行的两端都是$0$时，由引理它应是同构，但$\mathbb{Z}$与$\mathbb{Z} \oplus \mathbb{Z}/2$不同构。
:::

::: solution exr:exc-disc-local
设$|x| < 1$。开球$\{ |y| < 1 \}$是$x$的一个邻域，同胚于$\mathbb{R}^n$。所以由@prop:exc-manifold-local的第1部分，$H_k(D^n, D^n - x)$在$k = n$时为$\mathbb{Z}$，其余情形为$0$。

设$|x| = 1$。圆盘是可缩的。集合$D^n - x$关于$0$是星形的：对$D^n$中的任意点$y \ne x$和$0 \le t < 1$，有$|t y| < 1$，所以从$y$到$0$的线段避开$x$。因此$D^n - x$也是可缩的，而$(D^n, D^n - x)$的约化序列对所有$k$给出$H_k(D^n, D^n - x) = 0$。

$D^n$的同胚$h$保持局部同调。因此它把$S^{n-1}$中的点映到$S^{n-1}$，而$h^{-1}$也如此，所以$h(S^{n-1}) = S^{n-1}$。$\mathbb{R}^n$的每个点在$n$次处的群是$\mathbb{Z}$，而$S^{n-1}$中位于$D^n$的点则不是。所以$D^n$与$\mathbb{R}^n$不同胚。（紧致性也说明了这一点。）
:::

::: solution exr:exc-rp2-mv
莫比乌斯带$U$和圆环$U \cap V$分别与其核心圆的同伦型相同。圆环的核心与带的边界圆平行，所以它绕$U$的核心转两圈（@ex:exc-mv-klein）。圆盘$V$是可缩的。约化序列是
$$ 0 \to H_2(\mathbb{R}P^2) \to H_1(U \cap V) \xrightarrow{\Phi} H_1(U) \oplus H_1(V) \xrightarrow{\Psi} H_1(\mathbb{R}P^2) \to \tilde{H}_0(U \cap V) = 0 , $$
其中$H_2(U) = H_2(V) = 0$。在核心的基下，$\Phi(1) = (2, 0)$位于$\mathbb{Z} \oplus 0$中。这个映射是单射，余核为$\mathbb{Z}/2$。所以$H_2(\mathbb{R}P^2) = 0$且$H_1(\mathbb{R}P^2) \cong \mathbb{Z}/2$。对于$n \ge 3$，序列中的所有群都是$0$。这是@eq:exc-two-cell取$[\varphi] = 2$的结果。
:::

::: solution exr:exc-subdivide-compute
以复形的面`k`，从循环`k = Subdivide(k)`出发，依次执行`c := New(k)`、`c.Counts()`、`Betti(c)`和`c.Euler()`，得到下表。环面的三角形$\{ i, i + 1, i + 3 \}$和$\{ i, i + 2, i + 3 \}$是模$7$的。射影平面有半二十面体的$10$个三角形。

| 复形 | 0级 | 1级 | 2级 | 贝蒂数 | $\chi$ |
| --- | --- | --- | --- | --- | --- |
| 四面体的边界 | $4, 6, 4$ | $14, 36, 24$ | $74, 216, 144$ | $1, 0, 1$ | $2$ |
| 环面 | $7, 21, 14$ | $42, 126, 84$ | $252, 756, 504$ | $1, 2, 1$ | $0$ |
| 射影平面 | $6, 15, 10$ | $31, 90, 60$ | $181, 540, 360$ | $1, 0, 0$ | $1$ |

每一级都由上一级按@alg:exc-subdivide中的计数$f_0 + f_1 + f_2$、$2 f_1 + 6 f_2$和$6 f_2$得到。各级的贝蒂数相同。细分不改变空间，且单纯同调就是奇异同调（@thm:shom-simplicial-singular）。欧拉示性数不变：$\chi(\operatorname{Sd} \mathcal{K}) = (f_0 + f_1 + f_2) - (2 f_1 + 6 f_2) + 6 f_2 = f_0 - f_1 + f_2$。
:::

::: solution exr:exc-mv-compute
设顶点为$0$。它的星$A$是围绕$0$的$5$个三角形，是一个圆盘。其余$5$个三角形构成$B$，即莫比乌斯带，而$A \cap B$是$0$的链环，即由$5$条边组成的圈。`Sequence`返回下面的各行。

| $n$ | $b_n(A \cap B)$ | $b_n(A)$ | $b_n(B)$ | $\varphi_n$ | $b_n(X)$ 由 @eq:exc-mv-ranks |
| --- | --- | --- | --- | --- | --- |
| $0$ | $1$ | $1$ | $1$ | $1$ | $1 + 1 - 1 = 1$ |
| $1$ | $1$ | $0$ | $1$ | $1$ | $0 + 1 - 1 + 1 - 1 = 0$ |
| $2$ | $0$ | $0$ | $0$ | $0$ | $0 + 0 - 0 + 1 - 1 = 0$ |

预测结果与$X$的贝蒂数$1, 0, 0$一致。链接绕带的芯转两圈，因此$\varphi_1 = 1$：在$\mathbb{Q}$处，映射$1 \mapsto 2$是同构。在$\mathbb{Z}$处，它的余核是$\mathbb{Z}/2$，即$H_1(\mathbb{R}P^2)$。在$\mathbb{Q}$处，余核是$\mathbb{Q} / 2 \mathbb{Q} = 0$。贝蒂数只计群的自由部分，而挠率在$\mathbb{Q}$处消失。
:::

::: solution exr:exc-natural
对于链映射$f$，$f_* [z] = [f z]$。所以$(g f)_* = g_* f_*$，而$\beta i = i' \alpha$给出$\beta_* i_* = i'_* \alpha_*$。同样，$\gamma j = j' \beta$给出$\gamma_* j_* = j'_* \beta_*$。

设$c$是$C_n$的一个循环，按@eq:exc-connecting选取$b$和$a$，使得$j(b) = c$、$i(a) = \partial b$和$\partial [c] = [a]$成立。则$\gamma(c)$是$C'_n$的一个循环。元素$\beta(b)$满足$j' \beta(b) = \gamma j(b) = \gamma(c)$。并且
$$ \partial \beta(b) = \beta(\partial b) = \beta i(a) = i' \alpha(a) . $$
所以$\beta(b)$和$\alpha(a)$是用于$\gamma(c)$的第二行构造@eq:exc-connecting的一组选择。第7.2节表明，这个类不依赖于选择。因此$\partial' [\gamma(c)] = [\alpha(a)]$，即$\partial' \gamma_* [c] = \alpha_* \partial [c]$。
:::

::: solution exr:exc-mv-from-excision
把两个对的序列写成两行，映射由包含诱导：
$$ \begin{array}{ccccccc} H_n(A \cap B) & \xrightarrow{a} & H_n(B) & \xrightarrow{b} & H_n(B, A \cap B) & \xrightarrow{c} & H_{n-1}(A \cap B) \\ \downarrow f & & \downarrow g & & \downarrow h & & \downarrow f \\ H_n(A) & \xrightarrow{a'} & H_n(X) & \xrightarrow{b'} & H_n(X, A) & \xrightarrow{c'} & H_{n-1}(A) \end{array} $$
各方块由@prop:exc-pair-sequence的第4部分可交换。映射$h$由@thm:exc-excision可知是同构。这里$f = i_*$、$a = j_*$、$a' = k_*$和$g = l_*$。定义
$$ \Phi(x) = (f x, -a x) , \qquad \Psi(y, z) = a' y + g z , \qquad \Delta = c h^{-1} b' \colon H_n(X) \to H_{n-1}(A \cap B) . $$
这里$\Phi$和$\Psi$是@thm:exc-mayer-vietoris和$\Delta = -\partial$的映射。符号不影响正合性。我们在三个位置检查正合性。每一步使用一个方块和正合的行。

在$H_n(A) \oplus H_n(B)$处：$\Psi \Phi(x) = a' f x - g a x = 0$。反过来，设$a' y + g z = 0$。则$h b z = b' g z = -b' a' y = 0$，所以有$b z = 0$和$z = a x_0$，其中$x_0$取某个值。现在$a'(y + f x_0) = a' y + g a x_0 = 0$，所以有$y + f x_0 = c' e'$，其中$e'$取某个值。记$e' = h e$。则$c' h e = f c e$，所以$y = f(c e - x_0)$。取$x = c e - x_0$，可得$\Phi(x) = (y, a x_0) = (y, z)$，因为$a c = 0$。

在$H_n(X)$处：$\Delta(a' y) = c h^{-1} b' a' y = 0$，且$\Delta(g z) = c h^{-1} h b z = c b z = 0$。反过来，设$\Delta w = 0$。则$h^{-1} b' w = b z$，其中$z$取某个值，所以$b'(w - g z) = b' w - h b z = 0$。因此有$w - g z = a' y$，其中$y$取某个值，且$w = \Psi(y, z)$。

在$H_{n-1}(A \cap B)$处：令$e = h^{-1} b' w$。则$a \Delta w = a c e = 0$且$f \Delta w = f c e = c' h e = c' b' w = 0$，所以$\Phi \Delta = 0$。反过来，令$\Phi(x) = 0$，所以$f x = 0$且$a x = 0$。则$x = c e$，其中$e$取某个值。由于$c' h e = f c e = 0$，有$h e = b' w$，其中$w$取某个值，且$\Delta w = c e = x$。
:::

::: solution exr:exc-brouwer-variant
1. 设$D$是包含$Y$的闭球，令$r \colon D \to Y$把$x$映到$Y$中离$x$最近的点。这个点存在，因为$Y$是紧的；它也是唯一的，因为$Y$是凸的。它是点$r(x) \in Y$，满足：对所有$q \in Y$，都有$(x - r(x)) \cdot (q - r(x)) \le 0$。在该不等式中取$q = r(y)$，在$y$的不等式中取$q = r(x)$，相加。得到$|r(x) - r(y)|^2 \le (x - y) \cdot (r(x) - r(y))$，所以$|r(x) - r(y)| \le |x - y|$，从而$r$连续。对映射$f \colon Y \to Y$，映射$f r \colon D \to D$由@cor:exc-brouwer有不动点$x$，因为$D$与$D^n$同胚。于是$x = f(r(x))$属于$Y$，所以$r(x) = x$且$f(x) = x$。这里并不需要是内点。
2. 假设对所有$x$都有$g(x) \ne 0$。则$x \mapsto g(x) / |g(x)|$是映射$D^n \to S^{n-1}$，且固定$S^{n-1}$中的每个点。这是一个收缩，而@cor:exc-brouwer的第1部分排除了它。
3. 再假设$g$没有零点。对$x \in S^{n-1}$和$t \in [0, 1]$，令$H(x, t) = (1 - t) x + t g(x)$。则$H(x, t) \cdot x = (1 - t) + t \, g(x) \cdot x > 0$，所以$H(x, t) \ne 0$。定义$F \colon D^n \to \mathbb{R}^n \setminus \{ 0 \}$：在$|y| \le \frac{1}{2}$上，用$F(y) = g(2 y)$；在$\frac{1}{2} \le |y| \le 1$上，用$F(y) = H(y / |y|, 2 - 2 |y|)$。两个公式在$|y| = \frac{1}{2}$处一致，所以由粘贴引理，$F$连续。对$|y| = 1$，有$F(y) = y$。所以$F / |F|$是$D^n$到$S^{n-1}$上的收缩，这是不可能的。
:::

::: solution exr:exc-boundary-maps
1. 设$x$是内点，有坐标图$h \colon U \to h(U) \subseteq \mathbb{H}^n$，且$h(x)_n > 0$。开集$h^{-1}(\{ y_n > 0 \})$中的点都是内点，所以内点集是开的。由@cor:exc-boundary，$\partial M$是它的补集，所以$\partial M$是闭的。现在设$x \in \partial M$，有坐标图$h$，使$h(x)$位于超平面上。再由@cor:exc-boundary，$U$中的点是边界点，当且仅当$h$把它映到超平面上。所以$h$限制为从$U \cap \partial M$到超平面$\mathbb{R}^{n-1}$的一个开子集的同胚。由$M$的豪斯多夫性质，这说明$\partial M$是$(n - 1)$维流形。它的每一点都有同胚于$\mathbb{R}^{n-1}$的一个开子集的邻域，从而同胚于$\mathbb{R}^{n-1}$。由@prop:exc-manifold-local，它没有边界点。
2. 由@cor:exc-boundary、$f(\partial M) \subseteq \partial N$及$f^{-1}(\partial N) \subseteq \partial M$可知。因此$f$将$\partial M$映射到$\partial N$。紧致空间的限制是其像上的同胚。
3. 在圆环中，第二个坐标为$0$或$1$的点有半平面坐标图，这些坐标图把它们映到边界线上；其余的点周围有圆盘。所以它的边界是$S^1 \times \{ 0, 1 \}$，即两个圆周，不连通。把莫比乌斯带写成$[0, 1] \times [-1, 1]$，将$(0, y)$粘到$(1, -y)$。同样地，它的边界是边$y = 1$和$y = -1$的像。粘合把第一条边的端点$(1, 1)$与第二条边的起点$(0, -1)$相连，并把$(1, -1)$与$(0, 1)$相连。所以边界是一个圆周，连通。由第2部分，同胚会把一个边界映到另一个边界上，所以这两个空间不同胚。
:::

::: solution exr:exc-brouwer-domain
1. 设$V \subseteq M$是开的，且$x \in V$。选取$N$在$f(x)$附近的坐标图$\psi$，它是从开集$W$到$\mathbb{R}^n$的开子集上的同胚。再选取$M$在$x$附近的坐标图$\phi$，其定义域$U$包含在$V \cap f^{-1}(W)$中。映射$\psi f \phi^{-1} \colon \phi(U) \to \mathbb{R}^n$连续且是单射，所以由@thm:exc-invariance-domain，它的像是开的。因此$f(U) = \psi^{-1}(\psi f \phi^{-1}(\phi(U)))$在$W$中是开的，从而在$N$中也是开的。它包含$f(x)$，且包含于$f(V)$。所以$f(V)$是开的，从而$f$是开的。开的连续单射是到其像上的同胚。
2. 像$f(M)$是紧的，因此在豪斯多夫空间$N$中是闭的。由第1部分，它是开的，而且非空。由于$N$连通，$f(M) = N$。
3. 假设$f \colon S^n \to \mathbb{R}^n$是连续且单射的。球面是紧$n$维流形，$\mathbb{R}^n$是连通的，因此由第2部分可知$f$是满射。但$\mathbb{R}^n$不是紧致的，而紧空间的像是紧致的。现在令$f \colon M \to N$是连续且单射的，其中$M$是一个非空的$n$维流形，$N$是一个$m$维流形，$m < n$。映射$x \mapsto (f(x), 0)$映入$n$维流形$N \times \mathbb{R}^{n-m}$，是连续且单射的。由第1部分可知它的像是开集，但它包含于$N \times \{ 0 \}$中，而该集合不含非空开集。
:::

::: solution exr:exc-eilenberg-steenrod
记$\tilde{h}_n(X)$为映射$h_n(X) \to h_n(\text{point})$的核。如果$X$可缩，同伦公理表明$h_n(X) \to h_n(\text{point})$是同构。

1. *两点。* 设$X = \{ p, q \}$，$A = \{ p \}$。对$\{ p \}$作割补，它是开且闭的，得到$h_n(X, A) \cong h_n(\{ q \})$。常值映射$X \to A$是包含映射的左逆，所以对每个$n$，$h_n(A) \to h_n(X)$都是单射且可裂。于是每个$\partial$都是$0$，且$h_n(X) \cong h_n(A) \oplus h_n(X, A)$。所以$h_0(S^0) \cong G^2$，$\tilde{h}_0(S^0) \cong G$，且对$n \ne 0$，$h_n(S^0) = 0$。

*圆盘。* 设$k \ge 1$，并令$p \in S^{k-1}$。复合映射$\{ p \} \to S^{k-1} \to D^k$诱导同构，所以$h_n(S^{k-1}) \to h_n(D^k)$是满射且可裂，其核为$\tilde{h}_n(S^{k-1})$。每个映射$h_n(D^k) \to h_n(D^k, S^{k-1})$都是$0$，而配对的长正合序列给出$h_n(D^k, S^{k-1}) \cong \tilde{h}_{n-1}(S^{k-1})$。

*球面。* 设$N$是$S^k$的北极，$A = S^k \setminus N$，且$Z = \{ x_{k+1} < 0 \}$。$Z$的闭包包含在开集$A$中。割补给出$h_n(D_+, D_+ \setminus N) \cong h_n(S^k, A)$，其中$D_+$是闭的上半球。集合$A$可缩，所以和圆盘一样，有$h_n(S^k, A) \cong \tilde{h}_n(S^k)$。包含映射$(D_+, S^{k-1}) \to (D_+, D_+ \setminus N)$在$D_+$上是恒等映射，且是$S^{k-1} \to D_+ \setminus N$的同伦等价。对两个配对的长正合序列应用五项引理，得到$h_n(D_+, S^{k-1}) \cong h_n(D_+, D_+ \setminus N)$。所以$\tilde{h}_n(S^k) \cong h_n(D^k, S^{k-1}) \cong \tilde{h}_{n-1}(S^{k-1})$。

由归纳法，当$n = k$时$h_n(D^k, S^{k-1}) \cong G$，否则为$0$。对$k \ge 1$，当$n = 0$和$n = k$时$h_n(S^k) \cong G$，否则为$h_n(S^k) = 0$。这就是第7.4节的证明，只是用公理代替了链。

2. @exr:exc-mv-from-excision的解答只用到三个事实：配对$(B, A \cap B)$和$(X, A)$的序列正合，包含映射给出可交换的阶梯，且割补映射是同构。公理给出了这三点。用$S^k$的两个开帽$U$和$V$，就得到正合序列$\cdots \to h_n(U \cap V) \to h_n(U) \oplus h_n(V) \to h_n(S^k) \to h_{n-1}(U \cap V) \to \cdots$。

3. *不交并。* 对$X = P \sqcup Q$，当$P$和$Q$是开集时，用$U \cap V = \varnothing$套用第2部分，得到$h_n(P \sqcup Q) \cong h_n(P) \oplus h_n(Q)$。这里$h_n(\varnothing) = 0$，这来自配对$(\varnothing, \varnothing)$的序列。对配对的长正合序列应用五项引理，可推广到配对$(P \sqcup Q, A \sqcup B)$。

*胞腔。* 设$V$为$X^k$去掉围绕$k$维单形重心的小开球$B_x$，设$B'_x$为半径加倍的开球。径向投影使$X^{k-1}$成为$V$的形变收缩核。所以由五项引理，$h_n(X^k, X^{k-1}) \cong h_n(X^k, V)$。割去$Z = X^k \setminus \bigcup_x B'_x$，它是闭的，且包含在$V$的内部。剩下配对$\bigsqcup_x (B'_x, B'_x \setminus B_x)$。特征映射$\sigma_x$在重心附近是同胚，所以在$(\Delta^k, \partial \Delta^k)$中作同样的步骤，得到$h_n(\Delta^k, \partial \Delta^k) \cong h_n(B'_x, B'_x \setminus B_x)$。利用不交并，$h_n(X^k, X^{k-1})$是每个$k$维单形对应的$h_n(\Delta^k, \partial \Delta^k) \cong h_n(D^k, S^{k-1})$的拷贝的直和。每一步都只用到同伦公理、正合性、割补或五项引理，没有用到链。
:::
