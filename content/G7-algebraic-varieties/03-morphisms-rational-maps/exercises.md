---
title: 练习
---

与本书一贯的约定相同，$k$是一个代数闭域。

::: exercise exr:mrat-conic {level=1}
证明$[s : t] \mapsto [s^2 : st : t^2]$是从$\mathbb{P}^1$到$\mathbb{P}^2$中的二次曲线$xz = y^2$的同构，对任意特征都成立。写出逆映射的两个公式。其中一个公式是否在整个二次曲线上定义了逆映射？
:::

::: exercise exr:mrat-cusp-domain {level=1}
设 $Y = V(y^2 - x^3) \subseteq \mathbb{A}^2$。求有理函数 $y/x$ 在 $Y$ 上的定义域。$(y/x)^2$ 在更多点上有定义吗？
:::

::: exercise exr:mrat-segre-image {level=1}
设$\sigma$为$\mathbb{P}^1 \times \mathbb{P}^1$到$\mathbb{P}^3$的塞雷嵌入，其像为$xw = yz$。求$\{ [1 : 2] \} \times \mathbb{P}^1$、$\mathbb{P}^1 \times \{ [1 : 2] \}$及对角线的像的方程。其中哪些是直线？
:::

::: exercise exr:mrat-node-inverse {level=1}
映射$\varphi(t) = (t^2 - 1, t^3 - t)$从$\mathbb{A}^1$到结点三次曲线$C = V(y^2 - x^3 - x^2)$。求一个有理映射$C \dashrightarrow \mathbb{A}^1$，它是$\varphi$的逆映射。设$\operatorname{char} k \ne 2$。证明该逆映射在$(0, 0)$处未定义。
:::

::: exercise exr:mrat-line-minus-point {level=2}
证明$\mathbb{A}^1 \setminus \{ 0 \}$是仿射的，且不与$\mathbb{A}^1$同构。然后求出从$\mathbb{A}^1 \setminus \{ 0 \}$到自身的所有同构。
:::

::: exercise exr:mrat-line-to-affine {level=2}
不要在本练习中使用@thm:mrat-complete。

1. 证明在$\mathbb{P}^1$上的每一个正则函数都是常数。利用其在两个标准仿射片上的限制来证明。
2. 推出从$\mathbb{P}^1$到仿射簇的每一个态射都是常数。
3. 证明从$\mathbb{P}^n$到仿射簇的每一个态射都是常数。
:::

::: exercise exr:mrat-graph {level=2}
证明@prop:mrat-graph。
:::

::: exercise exr:mrat-cremona-line {level=2}
设$\kappa$为二次Cremona变换，设$L$为$ax + by + cz = 0$在$\mathbb{P}^2$中的直线。求$L \cap \operatorname{dom} \kappa$及其在以下情况下的像与闭包：$abc \ne 0$；恰好一个$a, b, c$是$0$；恰好两个是$0$。哪些直线的像的闭包是一条直线？
:::

::: exercise exr:mrat-complement {level=2}
设$F$为$S = k[x_0, \dots, x_n]$中次数为$d \ge 1$的非零齐次多项式，且设$X = \mathbb{P}^n \setminus V(F)$。

1. 设$n = 2$和$F = xy - z^2$。由@eq:mrat-hyperplane-section知，$\nu_2$将$X$映为$\mathbb{P}^5 \setminus H_F \cong \mathbb{A}^5$的一个闭子集。在这个$\mathbb{A}^5$上选取坐标，把它们写成$X$上的函数，并求出该闭子集的方程。
2. 证明$X$上的正则函数是商$G/F^m$，其中$m \ge 0$，且$G$是次数为$md$的齐次多项式。
3. 设 $n \ge 1$ 和 $F = x_0x_1$。证明 $X$ 不同构于 $\mathbb{A}^n$。
:::

::: exercise exr:mrat-quadric-plane {level=3}
1. 设$F, G \in k[x, y, z]$是次数为$m, n \ge 1$的齐次多项式。证明$V(F, G) \subseteq \mathbb{P}^2$非空。提示：假设它是空的，并对大的$d$，估计理想$(F, G)$中次数为$d$的部分的维数。
2. 证明$\mathbb{P}^1 \times \mathbb{P}^1$与$\mathbb{P}^2$是双有理等价的。
3. 证明$\mathbb{P}^1 \times \mathbb{P}^1$与$\mathbb{P}^2$不同构。
:::

::: exercise exr:mrat-to-affine {level=3}
证明@prop:mrat-to-affine。
:::

::: exercise exr:mrat-curve-extend {level=3}
1. 设$X \subseteq \mathbb{P}^m$为射影簇。证明每个有理映射$\mathbb{P}^1 \dashrightarrow X$都是态射，即其定义域是$\mathbb{P}^1$。
2. 说明此结论不成立：把$\mathbb{P}^1$换成$\mathbb{P}^2$，或把$X$换成$\mathbb{A}^1$。
:::

::: exercise exr:mrat-pgl2 {level=3}
证明从$\mathbb{P}^1$到自身的每个同构都具有形式$[s : t] \mapsto [as + bt : cs + et]$，其中$ae - bc \ne 0$。不得使用@exr:mrat-pgln。
:::

::: exercise exr:mrat-resultant {level=3}
设$m, n \ge 1$。二元型$F = \sum a_is^{m - i}t^i$和$G = \sum b_js^{n - j}t^j$构成的有序对是$\mathbb{A}^{m + n + 2}$的一个点。设$R$为在$\mathbb{P}^1$中有公共零点的所有有序对的集合。

1. 用@thm:mrat-complete证明$R$是闭集。
2. 设$\operatorname{Res}(F, G)$为线性映射$S_{n - 1} \times S_{m - 1} \to S_{m + n - 1}$，$(A, B) \mapsto AF + BG$在单项式基下的行列式。证明$R$是超曲面$\operatorname{Res} = 0$，对满足$a_0 = 0$或$b_0 = 0$的数对也成立。
3. 将$\operatorname{Res}$与A5中两个多项式的结式（@def:splf-resultant）作比较。$F(s, 1)$和$G(s, 1)$的结式可能会漏掉什么？
:::

::: exercise exr:mrat-pgln {level=4 source=harris1992}
1. 设$\varphi : \mathbb{P}^n \dashrightarrow \mathbb{P}^m$为一个有理映射。证明存在同次的齐次多项式$F_0, \dots, F_m$，它们没有公因子，并在某个非空开集上给出$\varphi$，且它们在相差一个常数倍的意义下唯一。证明$\operatorname{dom} \varphi$是它们不全为零的集合。
2. 证明每一个从$\mathbb{P}^n$到自身的同构都由一个可逆矩阵给出，因此这些同构组成的群是$\mathrm{PGL}_{n + 1}(k)$。
:::

::: exercise exr:mrat-cubic-threefold {level=4 source=clemensgriffiths1972}
设$\operatorname{char} k \ne 2$，设$X = V(F) \subseteq \mathbb{P}^4$为三次超曲面，且它是光滑的：次数为$3$的齐次多项式$F$及其五个一阶偏导数没有公共零点。假设$X$包含一条直线$L$。（每个三次三维簇都包含直线。）按以下步骤证明$X$是单有理的。

1. 证明$X$不可约且不含平面。
2. 选取坐标$[s : t : y]$，其中$y = (y_1, y_2, y_3)$，使得$L$由$y = 0$给出。证明
$$ F = a s^2 + b st + c t^2 + d s + e t + f , $$ {#eq:mrat-threefold}
其中$a, b, c$是$y$的线性形式，$d, e$是次数为$2$的齐次多项式，$f$是次数为$3$的齐次多项式。证明对任意$p = [s : t] \in L$，$\ell_p = as^2 + bst + ct^2$都不是$y$中的零多项式。
3. 设$p \in L$和$\ell_p(y) = 0$，其中$y \ne 0$。证明过$p$和一点$[u : v : y]$的直线与$X$至少交于$p$两次，并求出它与$X$的第三个公共点。由此构造一个有理映射$\mathbb{A}^4 \dashrightarrow X$。
4. 包含$L$的平面与$X$的交是$L$加一条二次曲线。证明至少有一个平面，其对应的这条二次曲线不可约。
5. 证明第3步中的映射是支配的。
:::

::: exercise exr:mrat-quadric-f7 {level=2 compute=true}
编写程序，实现@eq:mrat-segre-plane中$\pi$和$\rho$对$\mathbb{F}_7$的映射。对平面上的每个点，列出二次曲面$xw = yz$上被$\pi$映射到该点的所有点，以及该点在$\rho$下的像。这些映射在哪些点上不是双射？用手计算检验结果。
:::

::: exercise exr:mrat-segre-lean {level=2 lean=true}
证明塞格映射$\mathbb{P}^1 \times \mathbb{P}^1$在任意域上的坐标表示是单射的：若对所有$i, j \in \{ 0, 1 \}$都有$a'_ib'_j = c\,a_ib_j$，其中$c \ne 0$，且$a, a', b, b'$是非零向量，则$a'$是$a$的非零倍数。然后用 Lean 证明。

```lean
import Mathlib.Algebra.Field.Basic
import Mathlib.Tactic

example {k : Type*} [Field k] {a a' b b' : Fin 2 → k} (ha' : a' ≠ 0) (hb' : b' ≠ 0)
    {c : k} (h : ∀ i j, a' i * b' j = c * (a i * b j)) :
    ∃ r : k, r ≠ 0 ∧ ∀ i, a' i = r * a i := by
  sorry
```
:::

## 谈谈它

- 向朋友解释：为什么在$\mathbb{P}^1$上没有极点的函数是常数，而$\mathbb{A}^1$上却有许多这样的函数？你在哪里用到了无穷远点？
- 与小组讨论：态射在每一点都有定义，而有理映射可能遗漏某些点。找出一些例子，其中第二个公式可以补上被遗漏的值；也找出一些例子，其中没有任何公式能补上该值。如何证明后者？
- 用自己的话讲一讲主要思路：为什么有理函数域几乎知道一个簇的一切，又忘掉了什么？请用直线、圆和尖点三次曲线来说明。
- 项目：选择一个具有有理点的二次曲面，例如双曲面 $x^2 + y^2 = z^2 + 1$。编写一个程序，利用 @alg:mrat-param列出其上的有理点，并绘制这些点。向他人展示图像，并标出三个他们可以手动验证的点。
