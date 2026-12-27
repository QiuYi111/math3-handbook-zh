---
title: 练习
---

如本书一贯所述，除非题目另有说明，$k$是任意特征的代数闭域。

::: exercise exr:grsm-two-lines {level=1}
求直线$x_0 = x_2$、$x_1 + x_3 = 0$及直线$x_0 = 0$、$x_1 + x_2 + x_3 = 0$在$\mathbb{P}^3$中的普吕克坐标。用形式$B$判断两条直线是否相交。
:::

::: exercise exr:grsm-dimension {level=1}
$\mathrm{Gr}(3, 7)$的维数是多少，它的普吕克坐标有多少个？还有哪些$r$使得$\mathrm{Gr}(r, 7)$具有相同的维数？
:::

::: exercise exr:grsm-point-plane {level=1}
设$a = [1 : 0 : 2 : 0]$。求$\Pi_a$在$\mathbb{P}^5$中的一个由$p_{ij}$表示的线性方程组，它由三个线性方程组成，并验证$Q$在其上等于$0$。过$a$、位于平面$x_1 = 0$中的直线，对应$\Pi_a$的哪个子集？
:::

::: exercise exr:grsm-f7 {level=1}
用舒伯特胞腔计算$\mathbb{F}_7$上$\mathbb{P}^3$中直线的条数。再通过数“一个点及其过该点的直线所组成的对”来算一次。
:::

::: exercise exr:grsm-dual {level=2}
设$0 < r < n$。对$W \in \mathrm{Gr}(r, n)$，令$W^\perp$为向量$y \in k^n$组成的空间，满足对所有$x \in W$都有$\sum_j x_jy_j = 0$。证明$W \mapsto W^\perp$是簇之间的同构$\mathrm{Gr}(r, n) \to \mathrm{Gr}(n - r, n)$。当$r = 2$和$n = 4$时，它把平面$\Pi_a$和$\Pi_h$映成什么？
:::

::: exercise exr:grsm-cone {level=2}
设$L$是$\mathbb{P}^3$中普吕克坐标为$p$的直线，设$Y \subset \mathrm{Gr}(2, 4)$是与$L$相交或等于$L$的直线组成的集合。证明$Y$不可约，维数为$3$，且点$p$是它唯一的奇点。
:::

::: exercise exr:grsm-incidence {level=2}
证明@prop:grsm-incidence的第2部分。
:::

::: exercise exr:grsm-quadric-line {level=2}
设$F \ne 0$为关于$x_0, \dots, x_3$的次数为$2$的形式。不用数维数，证明$V(F) \subset \mathbb{P}^3$包含一条直线。从$V(F)$中的一点$[p]$出发，利用$\beta(x, y) = F(x + y) - F(x) - F(y)$。
:::

::: exercise exr:grsm-full-flags {level=2}
设$n \ge 2$，并令$\mathrm{Fl}_n = \mathrm{Fl}(1, 2, \dots, n - 1; n)$为$k^n$中完全旗构成的簇。

1. 证明$\mathrm{Fl}_n$是不可约的，维数为$n(n - 1)/2$。
2. 证明$\mathbb{F}_q^n$有$\prod_{j = 1}^n (q^j - 1)/(q - 1)$个完全旗。
:::

::: exercise exr:grsm-ideal {level=3}
1. 证明形式$Q$在$R = k[p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}]$中不可约，并且$I(\mathrm{Gr}(2, 4)) = (Q)$。
2. 设$u_0, \dots, u_3, v_0, \dots, v_3$为变量，并令$\varphi : R \to k[u_0, \dots, v_3]$为满足$\varphi(p_{ij}) = u_iv_j - u_jv_i$的同态。证明$\ker \varphi = (Q)$。因此，六个子式之间的每个多项式关系都由普吕克关系推出。
3. 求$R$中次数为$d$的形式构成的空间，模去在$\mathrm{Gr}(2, 4)$上为$0$的形式后，所得商空间的维数。
:::

::: exercise exr:grsm-quadric-conics {level=3}
设$X = V(F) \subset \mathbb{P}^3$，其中$F$是次数为$2$的光滑形式。

1. 证明在适当的坐标$(u, v)$下，$X$的方程是$u_0v_1 = u_1v_0$。特征可以是$2$。
2. 证明$\mathcal{L}(X)$是两个不相交的二次曲线的并集，每条二次曲线各自位于$\mathbb{P}^5$中的一张平面内。
:::

::: exercise exr:grsm-chow {level=3}
设$C \subset \mathbb{P}^3$为一条不可约闭曲线，设$Z \subset \mathrm{Gr}(2, 4)$为与$C$相交的直线集合。设$R$为@exr:grsm-ideal的环。

1. 证明$Z$是形式$G \in R$在$\mathrm{Gr}(2, 4)$上的零点集，且$R$中每个在$Z$上为$0$的形式，模$Q$都是$G$的倍数。
2. 设$e$为$G$的次数。证明某个非空开集中的每个平面$h$与$C$恰好交于$e$个点。为此，把一般束$(a, h)$上的$G$与$C \cap h$的点作比较。
:::

::: exercise exr:grsm-f2-cubic {level=3}
求一个系数在$\mathbb{F}_2$中、含四个变量、次数为$3$的形式$F$，使$V(F)$在代数闭包上为光滑曲面，但不包含由两个$\mathbb{F}_2$中的点张成的直线。从一个系数在$x, y, z$中、次数为$3$、在$\mathbb{P}^2(\mathbb{F}_2)$中无零点的形式开始。
:::

::: exercise exr:grsm-closure {level=3}
证明@prop:grsm-closure的第2部分：在$\mathrm{Gr}(2, 4)$中，胞$C_I$的闭包$X_I$是满足$J \ge I$的胞$C_J$的并集。
:::

::: exercise exr:grsm-catalan {level=4 source=kleimanlaksov1972}
设$\operatorname{char} k = 0$且$n \ge 2$。对$n - 1 \ge a \ge b \ge 0$，令$\sigma_{a, b}$为$\mathbb{P}^n$中与$A$相交且位于$B$中的直线$L$的类。这里$A \subset B$是$\mathbb{P}^n$的线性子空间，满足$\dim A = n - 1 - a$和$\dim B = n - b$。利用@thm:grsm-schubert。

1. 证明这些是$\mathrm{Gr}(2, n + 1)$的所有舒伯特簇的类，并且余维数为$a + b$。
2. 证明规则$\sigma_{1, 0} \, \sigma_{a, b} = \sigma_{a + 1, b} + \sigma_{a, b + 1}$，其中若下角标不满足$n - 1 \ge a \ge b \ge 0$，则该符号为$0$。
3. 证明与$\mathbb{P}^n$中$2(n - 1)$个余维数为$2$的一般线性子空间相交的直线条数是卡塔兰数$\frac{1}{n} \binom{2n - 2}{n - 1}$。$n = 3$和$n = 4$时的数分别是多少？
:::

::: exercise exr:grsm-quintic {level=4 source=eisenbudharris2016}
设$\operatorname{char} k = 0$、$n \ge 3$和$d = 2n - 3$。在$\mathrm{Gr}(2, n + 1)$的@thm:grsm-schubert环中，按@exr:grsm-catalan写出$s = \sigma_{1, 0}$和$p = \sigma_{1, 1}$。以下内容直接取自该理论而不加证明：$\mathbb{P}^n$中一般次数为$d$的超曲面上直线的条数，等于点类的系数，
$$ \prod_{i = 0}^d \big( (d - i)\alpha + i\beta \big) , $$
其中，这个关于$\alpha$和$\beta$的对称多项式写成关于$s = \alpha + \beta$和$p = \alpha\beta$的多项式。

1. 证明该乘积所含因子的个数等于$\mathrm{Gr}(2, n + 1)$的维数。
2. 证明乘以$p$的意思是“位于一个超平面内”。也就是说，当$f$的次数适当的时候，点类在$p \cdot f(s, p)$中$\mathbb{P}^n$里的系数，等于它在$f(s, p)$中$\mathbb{P}^{n - 1}$里的系数。
3. 求$\mathbb{P}^3$中一般三次曲面上的直线条数。
4. 求$\mathbb{P}^4$中一般次数为$5$的超曲面上的直线条数。
:::

::: exercise exr:grsm-random {level=2 compute=true}
1. 对$p = 2, 3, 11, 101$，在$\mathbb{F}_p$上多次随机选取$\mathbb{P}^3$中的四条直线。利用@alg:grsm-transversals求出没有、一条、两条和无穷多条公截线的情况各自所占的比例。“无穷多”指在$\mathbb{F}_p$的代数闭包上的情形。
2. 现在取四条直线@eq:grsm-model，其中矩阵$A$遍历$\mathbb{F}_p$上的所有$p^4$矩阵。通过手算求出每种情况的确切数量，并对较小的$p$用程序验证这些数。
:::

::: exercise exr:grsm-lean {level=1 lean=true}
在任意交换环$K$上，把$K^4$中的向量对$(u, v)$映到它的六个子式的映射，其像都落在克莱因二次曲面上。在Lean中证明这一点。子式用函数`m`表示。

```lean
import Mathlib.Tactic.Ring

example {K : Type*} [CommRing K] (u v : Fin 4 → K) :
    let m := fun i j => u i * v j - u j * v i
    m 0 1 * m 2 3 - m 0 2 * m 1 3 + m 0 3 * m 1 2 = 0 := by
  sorry
```
:::

## 讨论

- 向朋友解释：为什么空间中四条直线通常有两条公截线，尽管实图可能一条也看不到。
- 与小组讨论：空间中关于点和直线的哪些问题在克莱因二次曲面上变得更容易，哪些变得更难？
- 用自己的话讲出主要思想：一个含三条直线的三次曲面，如何能证明关于所有三次曲面的事情？
- 项目：取一个问题，比如$\mathbb{P}^4$中平面或$\mathbb{P}^4$中直线的“有多少条直线与给定的四条直线相交”。编写一个在较小域上求解的程序，并把结果与舒伯特演算作比较。
