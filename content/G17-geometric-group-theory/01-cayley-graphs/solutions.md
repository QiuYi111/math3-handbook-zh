---
title: 答案与解法
---

## 自我检测

::: answer chk:wmet-opening
1. $10 = 3 + 3 + 2 + 2$，共$4$步，且$\lceil \frac{10}{3} \rceil = 4$。
2. $4 \cdot 3^3 = 108$.
3. $5$步，例如$5 + 5 + 1 + 1 + 1$或$5 + 5 + 5 - 1 - 1$。
:::

::: answer chk:wmet-length
1. $7$. 字母$0$和$-1$毫无影响。
2. 每两个不同的元素之间的距离是$1$。
3. $(1\ 3) = (1\ 2)(2\ 3)(1\ 2)$的长度为$3$。它是奇置换，因此其长度为奇数，且它不是生成元。
:::

::: answer chk:wmet-graph
1. 如果$s \ne 1$的阶为$2$，或者如果$s^{-1}$是$S$中的另一个元素。
2. $3.5$.
3. $\binom{4}{2} = 6$.
4. $S = \{ 2, 3 \}$。生成元$2$给出两个三角形$\{0, 2, 4\}$和$\{1, 3, 5\}$，而$3$给出它们之间的三条边。
:::

::: answer chk:wmet-loops
1. 两个，即它两边上的方格。
2. $5$个顶点，$5$条边和$5$个盘面。
3. 它终止于$gr_i$，而$r$的其余部分又回到$g$。
4. 这里$\beta(u) = a^2$、$\beta(v) = a^3$和$\alpha(a) = u^{-1}v$。所以$\mathbb{Z} = \langle u, v \mid u^{-1}(u^{-1}v)^2, \ v^{-1}(u^{-1}v)^3 \rangle$。
:::

::: answer chk:wmet-dehn
1. $2$。由@eq:wmet-commutator-powers可知，两个关系式就够了。在@prop:wmet-area-square的证明中，该词变为$Z^2$，所以一个关系式不够。
2. $k$，其中$k \ge 0$。在自由群$\langle a \rangle$中，$N$个$a^{\pm 3}$的共轭之积是$a^{3j}$，其中$|j| \le N$。
3. 是的，由@thm:wmet-word-problem与$f(n) = 5n + 3$得出。
:::

::: answer chk:wmet-index
1. 一个由$3 \cdot 1 + 1 = 4$个生成元和$3$个关系式给出的群。
2. 否。在$\mathbb{Z}^2$中的有限指数子群同构于$\mathbb{Z}^2$，在$\mathbb{Z}$中同构于$\mathbb{Z}$。
3. 三个，即三个到$\mathbb{Z}/2$的同态的核。
:::

::: answer chk:wmet-gallery
1. 它是$z^2$：读$y$时，两个字母$x$给出$p = 2$。
2. $l = 0$、$r = 4$和$p = 0$，所以长度是$2 + 4 + 4 = 10$。
3. $u \mapsto \frac12(2u + 1) = u + \frac12$.
4. 不对。将$t$映到$1$，将$a$映到$0$，得到一个到$\mathbb{Z}$的同态，因此$|t^k| = |k|$。
:::

::: answer chk:wmet-residual
1. 例如$(\mathbb{Z}/4)^2$，因为$6$不能被$4$整除。
2. $\{0, 1, 2\}$的排列，满足$\sigma_a(1) = 0$和$\sigma_b(2) = 1$，例如对换$(0\ 1)$和$(1\ 2)$。
3. 不对。映射$(v_0, v_1, v_2, \dots) \mapsto (v_1, v_2, \dots)$是满射，但不是单射。
:::

::: answer chk:wmet-computing
1. $4 \cdot b(2) = 4 \cdot 17 = 68$.
2. 不同的词可以表示同一个元素。搜索会把它们都计算在内。
3. $l = -2$和$r = 5$，所以长度是$3 + 7 + \min(9, 5) = 15$。
:::

## 练习题

::: solution exr:wmet-two-five
这个球有$13$个元素：$0$、$\pm 2$、$\pm 5$（长度至多为$1$），以及$\pm 4$、$\pm 3$、$\pm 7$、$\pm 10$（长度为$2$）。$1$不在其中。它的长度是$3$，因为$1 = 5 - 2 - 2$。
:::

::: solution exr:wmet-plane-sphere
对于$(1, 0)$和$(0, 1)$，$(p, q)$的长度是$|p| + |q|$。具有$|p| + |q| = n$的点位于正方形的四条边上，每条边上有$n$个点（每个角算作一条边上的一个点）。因此共有$4n$个。

取$(1, 1)$时，每一步使$p$、$q$和$p - q$各自的变化至多为$1$。所以$(p, q)$的长度至少为$m = \max(|p|, |q|, |p - q|)$。它等于$m$：如果$p$和$q$同号，就尽量多用对角步，否则只用其他步。满足$m = n$且$p, q \ge 0$的点有$2n + 1$个；同样多的点满足$p, q \le 0$；有$2(n - 1)$个点的$p$和$q$异号。合计共有$6n$个。半径为$2$的球在第一种情形是有$13$个点的正方形，在第二种情形是有$1 + 6 + 12 = 19$个点的六边形。
:::

::: solution exr:wmet-six
取$(1, 0)$和$(0, 1)$时，图形是三棱柱：两个三角形分别对应第一个坐标的两个取值，它们之间有三条边相连。元素$(1, 1)$的阶为$6$，因此它生成该群，图形是一个六边形。
:::

::: solution exr:wmet-loop-eight
取$x^2y^2x^{-2}y^{-2}$。由@prop:wmet-area-square与$n = 2$可知其面积为$4$。
:::

::: solution exr:wmet-triangle-tree
对应$u$的边连接$g$、$gu$和$gu^2$，因此对每个陪集$g\langle u \rangle$形成一个三角形，不同的陪集互不相交。在每个顶点$g$处，还有一条额外的边，从$g$到$gc$。它通向另一个陪集，因为$c \notin \langle u \rangle$。

设$T$为三角形收缩后的图。它是连通的，因为凯莱图是连通的。假设$T$中有一条由$k \ge 1$条边构成的闭路，其中没有一条边紧接同一条边，但起点处可能例外。把它提升到凯莱图。在两条标签为$c$的边之间，提升路径沿三角形的一条边走，否则就会再次用到同一条边。因此它读作
$$ c \, u^{e_1} c \, u^{e_2} \cdots c \, u^{e_{k-1}} c , \quad e_i = \pm 1 , $$
并在开始的那个三角形处结束。所以这个词属于$\langle u \rangle$。但它是这个自由积的正规形式，首字母为$c$（@prop:svk-reduced-words），所以它不属于$\langle u \rangle$。这是矛盾，因此$T$是一棵树。
:::

::: solution exr:wmet-more-isometries
映射$n \mapsto -n$保持$|m - n|$，并固定$0$。若左乘$n \mapsto k + n$固定$0$，则$k = 0$，它就是恒等变换。

设$\varphi$为等距变换，且$c = \varphi(0)$。则$\varphi(1) = c + \varepsilon$，其中$\varepsilon = \pm 1$。映射$\psi(n) = \varepsilon(\varphi(n) - c)$是等距变换，它固定$0$和$1$。因此$|\psi(n)| = |n|$且$|\psi(n) - 1| = |n - 1|$。若$\psi(n) = -n$，由第二个等式得$n = 0$。所以$\psi(n) = n$，且$\varphi(n) = c + \varepsilon n$。所有等距变换都是映射$n \mapsto \pm n + c$。
:::

::: solution exr:wmet-heisenberg-plane
字母$x^{\pm 1}$或$y^{\pm 1}$使分量$p$的变化至多为$1$，所以$|x^k| \ge |k|$，且$|x^k| = |k|$。因此，对所有$\langle x \rangle$，有$\Delta(n) = n$。

元素$x$和$z$可交换，且$x^iz^j = (i, 0, j)$。因此$\langle x, z \rangle \cong \mathbb{Z}^2$，并且$z^k$关于生成元$x, z$的长度为$k$。在$H(\mathbb{Z})$中，由@prop:wmet-heisenberg-centre可得$|z^{n^2}| \le 4n$。所以$\Delta(4n) \ge n^2$，不存在$\Delta(n) \le Cn$这样的上界。
:::

::: solution exr:wmet-rationals
设$\varphi$是从$\mathbb{Q}$到一个有$m$个元素的有限群的同态。对$g \in \mathbb{Q}$，有$g = m \cdot \frac{g}{m}$，因此$\varphi(g) = \varphi(\frac{g}{m})^m = 1$。所以所有到有限群的同态都是平凡的，$\mathbb{Q}$不是残余有限的。

设$\varphi \colon \mathbb{Q} \to \mathbb{Q}$是同态，且$c = \varphi(1)$。由$n \varphi(\frac{m}{n}) = \varphi(m) = mc$得$\varphi(q) = cq$。若$\varphi$是满射，则$c \ne 0$，且$\varphi$是单射。因此$\mathbb{Q}$是霍普夫型的。@thm:wmet-malcev只在一个方向上成立：它并没有说霍普夫型的群是残余有限的。
:::

::: solution exr:wmet-finite-dehn
设$\langle S \mid R \rangle$为表示。对每个$g \in G$，选一个表示$g$的词$v_g$，并取$v_1$为空词。设$w = x_1 \cdots x_n$是一个在$G$中表示$w = 1$的词，并令$g_i$为$x_1 \cdots x_i$所表示的元素。则$g_0 = g_n = 1$，并且
$$ w = \prod_{i=1}^{n} v_{g_{i-1}} x_i v_{g_i}^{-1} \quad \text{in } F(S) . $$
每个因子都表示$1$，且它属于至多$2|S| \cdot |G|$个形如$v_g x v_{gx}^{-1}$的词之一，其中$g \in G$，$x$是一个字母。设$C$为这些词中最大的面积。则$\operatorname{Area}(w) \le Cn$，所以$\delta(n) \le Cn$。
:::

::: solution exr:wmet-extension
设$N = \langle X \mid P \rangle$和$G/N = \langle Y \mid Q \rangle$为有限表示。对每个$y \in Y$，在其$G$中的陪集里选一个元素，也把它记作$y$。对$q \in Q$，词$q$表示$N$中属于$G$的一个元素。选一个$X$中的词$v_q$来表示它。对$x \in X$、$y \in Y$和$\varepsilon = \pm 1$，选一个$X$中的词$w_{x,y,\varepsilon}$来表示$y^{\varepsilon} x y^{-\varepsilon} \in N$。设$\Gamma$为生成元是$X \cup Y$、关系式是下列有限多个关系式的群：
$$ P , \quad q v_q^{-1} , \quad y^{\varepsilon} x y^{-\varepsilon} w_{x,y,\varepsilon}^{-1} . $$
所有关系式在$G$中都表示$1$，所以存在同态$\pi \colon \Gamma \to G$。它是满射，因为$X$生成$N$，且$Y$在模$N$下生成$G$。

设$\pi(\gamma) = 1$，设$M$是$\Gamma$中由$X$生成的子群。由最后的生成关系可知$M$是正规的。群$\Gamma/M$由$Y$生成，且在其中满足关系式$Q$。因此由@thm:pres-dyck可知存在一个保持字母$y$的满同态$G/N \to \Gamma/M$。它与$\Gamma/M \to G/N$的复合是恒等映射，所以$\Gamma/M \to G/N$是同构。故$\gamma \in M$。同样地，在$M$中满足关系式$P$，所以存在一个保持字母$x$的满同态$N \to M$，且$\pi \colon M \to N$是同构。故$\gamma = 1$，且$\pi$是同构。

最后一点：设$H \le G$具有有限指数，且有有限呈现。由@lem:wmet-finitely-many可知它含有$G$的一个有限指数的正规子群$N$。由@thm:wmet-finite-index可知$N$是有限呈现的。有限群$G/N$也是有限呈现的，所以第一部分适用。
:::

::: solution exr:wmet-simple-group
设$G = \langle S \mid R \rangle$是单群，且$S$与$R$有限，因此$G \ne 1$。设$w$是一个字。群$\langle S \mid R \cup \{w\} \rangle$是$G$当且仅当$w = 1$属于$G$。若$w \ne 1$，它是平凡群，因为$w$在$G$中的正规闭包是$G$。因此轮流进行两次搜索。第一次列出$R$中元素的共轭及其逆元的乘积，当$w$的约化形式出现时停止。第二次列出$R \cup \{w\}$中元素的共轭及其逆元的乘积，当每个字母$s \in S$都出现时停止。若$w = 1$属于$G$，只有第一次停止。若$w \ne 1$，只有第二次停止。
:::

::: solution exr:wmet-automorphisms
设$\alpha \ne \mathrm{id}$是一个自同构。选取$g$使得$\alpha(g) \ne g$，并令$h = g^{-1}\alpha(g) \ne 1$。由于$G$是剩余有限的，存在一个有限指数子群$m$不包含$h$。令$K$为$G$中所有指数为$m$的子群的交。由@lem:wmet-finitely-many可知这样的子群只有有限个，所以$K$具有有限指数。每个$G$的自同构都会置换指数为$m$的子群，因此把$K$映到$K$上。特别地，由自同构$x \mapsto kxk^{-1}$可知$K$是正规子群。

所以$G$的每个自同构都给出有限群$G/K$的一个自同构，这是一个到有限群的同态$\operatorname{Aut}(G) \to \operatorname{Aut}(G/K)$。$\alpha$的像把$gK$映到$\alpha(g)K$。它不等于$gK$，因为$g^{-1}\alpha(g) = h \notin K$。所以$\alpha$不映到单位元。
:::

::: solution exr:wmet-heisenberg-spheres
`examples/G17/cayley/`中的程序使用了@alg:wmet-ball，其正规形式为$(p, q, r)$。

| 长度 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $x, y$ | 1 | 4 | 12 | 36 | 82 | 164 | 294 | 476 | 724 | 1052 |
| $x, y, z$ | 1 | 6 | 22 | 54 | 106 | 190 | 318 | 502 | 754 | 1086 |

从长度$1$起，第二个列表更大，因为$z$是一种新的捷径，但比值在长度$2$时最大，为$\frac{22}{12} \approx 1.83$，之后下降到$\frac{1086}{1052} \approx 1.03$。由于当$x$和$y$时$|z| = 4$成立，由@prop:wmet-change-generators可得$C = 4$。对于第一个列表的球$b$和第二个列表的球$b'$，这意味着$b(n) \le b'(n) \le b(4n)$。例如，半径为$2$的球分别有$17$和$29$个元素，并且$b(8) = 1793$。
:::

::: solution exr:wmet-lean-heisenberg
前三个定理用归纳法给出矩阵的幂。在每个`simp`的最后一步中，将两个矩阵相乘，并比较九个元素。第四个定理将幂相乘。

```lean
import Mathlib

abbrev M3 := Matrix (Fin 3) (Fin 3) ℤ
def X : M3 := !![1, 1, 0; 0, 1, 0; 0, 0, 1]
def Y : M3 := !![1, 0, 0; 0, 1, 1; 0, 0, 1]
def Z : M3 := !![1, 0, 1; 0, 1, 0; 0, 0, 1]

theorem X_pow (n : ℕ) : X ^ n = !![1, (n : ℤ), 0; 0, 1, 0; 0, 0, 1] := by
  induction n with
  | zero => ext i j; fin_cases i <;> fin_cases j <;> simp
  | succ n ih =>
    rw [pow_succ, ih, X]
    ext i j; fin_cases i <;> fin_cases j <;>
      simp [Matrix.mul_apply, Fin.sum_univ_three, add_comm]

theorem Y_pow (n : ℕ) : Y ^ n = !![1, 0, 0; 0, 1, (n : ℤ); 0, 0, 1] := by
  induction n with
  | zero => ext i j; fin_cases i <;> fin_cases j <;> simp
  | succ n ih =>
    rw [pow_succ, ih, Y]
    ext i j; fin_cases i <;> fin_cases j <;>
      simp [Matrix.mul_apply, Fin.sum_univ_three, add_comm]

theorem Z_pow (n : ℕ) : Z ^ n = !![1, 0, (n : ℤ); 0, 1, 0; 0, 0, 1] := by
  induction n with
  | zero => ext i j; fin_cases i <;> fin_cases j <;> simp
  | succ n ih =>
    rw [pow_succ, ih, Z]
    ext i j; fin_cases i <;> fin_cases j <;>
      simp [Matrix.mul_apply, Fin.sum_univ_three, add_comm]

theorem X_pow_mul_Y_pow (n m : ℕ) :
    X ^ n * Y ^ m = Z ^ (n * m) * Y ^ m * X ^ n := by
  rw [X_pow, Y_pow, Z_pow]
  ext i j; fin_cases i <;> fin_cases j <;>
    simp [Matrix.mul_apply, Fin.sum_univ_three]

theorem commutator_pow {G : Type*} [Group G] (x y z : G) (n m : ℕ)
    (h : x ^ n * y ^ m = z ^ (n * m) * y ^ m * x ^ n) :
    x ^ n * y ^ m * (x ^ n)⁻¹ * (y ^ m)⁻¹ = z ^ (n * m) := by
  rw [h]; group
```

这些矩阵的行列式为$1$，因此属于群$\mathrm{GL}(3, \mathbb{Z})$。在该群中，最后一项定理适用，结合第四项定理可得$X^nY^mX^{-n}Y^{-m} = Z^{nm}$。
:::
