---
title: 练习
---

::: exercise exr:quin-x5-6x-3-roots {level=1}
证明$x^5 - 6x + 3$有且仅有三个实根，并找出每个根附近的长度为1且端点为整数的区间。
:::

::: exercise exr:quin-x5-5x-12-irreducible {level=1}
$f = x^5 - 5x + 12$ 在 $\mathbb{Q}$ 上是否不可约？Eisenstein 判别法对 $f$ 在哪个素数处都不适用。计算 $f(x - 2)$，再在那里应用它。
:::

::: exercise exr:quin-which-transpositions {level=1}
1. 在 $S_5$ 的十个对换 $\tau$ 中，哪些使 $(1\ 2\ 3\ 4\ 5)$ 和 $\tau$ 生成 $S_5$？
2. 证明 $(1\ 2\ 3\ 4\ 5\ 6)$ 和 $(1\ 4)$ 不能生成 $S_6$。（找出三对点，使群中的每个元素把这三对点整体映到自身。）
:::

::: exercise exr:quin-conjugation-type {level=1}
设 $f \in \mathbb{Q}[x]$ 可分离，次数为 5，且有 $r$ 个实根。证明 $r$ 是 1、3 或 5，并分别给出每种情形下复共轭在根上的轮换类型。
:::

::: exercise exr:quin-x5-6x-3-group {level=2}
证明 $x^5 - 6x + 3$ 在 $\mathbb{Q}$ 上的伽罗瓦群是 $S_5$。它的分裂域的次数是多少？
:::

::: exercise exr:quin-s4-not-generated {level=2}
1. 证明 $(1\ 2\ 3\ 4)$ 和 $(1\ 3)$ 在 $S_4$ 中生成一个 8 阶群，它就是顶点依次为 $1, 2, 3, 4$ 的正方形的对称群。
2. 证明$(1\ 2\ 3\ 4)$和$(1\ 2)$生成$S_4$。
3. 证明 @prop:quin-cycle-transposition 时，第 1 部分中哪一步失效？
:::

::: exercise exr:quin-x5-x-1 {level=2}
设 $f = x^5 - x - 1$。

1. 证明$f$有且仅有一个实根。
2. 说明为什么 @thm:quin-example 的证明对 $f$ 得不到对换。
3. 模 2 检验 $f = (x^2 + x + 1)(x^3 + x^2 + 1)$。由于 $f$ 模 2 无平方因子，由 Dedekind 定理（@thm:cgal-dedekind）可知群中有一个轮换类型为 $(2, 3)$ 的元素。假设这一点成立，并假设 $f$ 不可约，证明 $f$ 的群是 $S_5$。
:::

::: exercise exr:quin-x5-2-two-roots {level=2}
设 $\alpha = \sqrt[5]{2}$ 和 $\zeta = e^{2\pi i/5}$。证明 $\mathbb{Q}(\alpha, \alpha\zeta)$ 是 $x^5 - 2$ 的分裂域，次数为 20。一个保持 $\alpha$ 和 $\alpha\zeta$ 不变的自同构固定哪些根？与 @thm:quin-galois-prime 比较。
:::

::: exercise exr:quin-cos11 {level=2}
设 $\zeta = e^{2\pi i/11}$ 和 $c = \zeta + \zeta^{-1}$。利用 $1 + \zeta + \dots + \zeta^{10} = 0$，证明 $c^5 + c^4 - 4c^3 - 3c^2 + 3c + 1 = 0$。由此推出这个五次多项式在 $\mathbb{Q}$ 上不可约，已知 $[\mathbb{Q}(\zeta) : \mathbb{Q}] = 10$。
:::

::: exercise exr:quin-septic {level=2}
设 $f = x^7 - 18x^5 + 24x^3 + 128x - 2$ 和 $g = f + 2$。验证 $g(\pm 1) = \pm 135$、$g(\pm 3) = \mp 1155$ 和 $g(\pm 5) = \pm 25515$。由此推出 $f$ 至少有五个实根，且 $f$ 不可约。已知 $f$ 恰好有五个实根，它的伽罗瓦群是什么？
:::

::: exercise exr:quin-compute-search {level=2 compute=true}
使用包`examples/A5/quintic`中的`RealRoots`、`Eisenstein`和`Search`。

1. 用 Sturm 序列计算 $x^5 - 4x + 2$、$x^5 - x - 1$ 和 @exr:quin-septic 中的七次方程的实根个数。
2. 运行 `Search(20)`。它列出形如 $x^5 + ax + b$、满足 $\lvert a\rvert, \lvert b\rvert \le 20$、在某个素数处满足 Eisenstein 判别法且恰有三个实根的多项式。共有多少个？为什么每个的伽罗瓦群都是 $S_5$？
3. 不加 Eisenstein 条件，这些三项式中有多少个恰有三个实根？它们各自是否不可约？
:::

::: exercise exr:quin-lean-s5 {level=2 lean=true}
Mathlib 在引理 `Equiv.Perm.not_isSolvable` 中证明了当 $n \ge 5$ 时 $S_n$ 不可解。该引理接受一个类型 $X$ 以及基数条件 $5 \le \#X$ 的证明。用它证明下列结论。

```lean
example (n : ℕ) (hn : 5 ≤ n) : ¬ Group.IsSolvable (Equiv.Perm (Fin n)) := by
  sorry
```
:::

::: lean exr:quin-lean-s5
:::

::: exercise exr:quin-transitive-transposition {level=3}
设 $p$ 为素数，$G \subseteq S_p$ 为包含一个对换的传递子群。证明 $G = S_p$。（当 $i = j$ 或 $(i\ j) \in G$ 时，定义 $i \sim j$。证明 $\sim$ 是等价关系，$G$ 置换其等价类，且各类大小相等。）
:::

::: exercise exr:quin-cycle-gcd {level=3}
设 $n \ge 2$、$\sigma = (1\ 2\ \dots\ n)$ 和 $1 \le a < b \le n$。证明 $\sigma$ 与 $(a\ b)$ 生成 $S_n$ 当且仅当 $\gcd(b - a, n) = 1$。
:::

::: exercise exr:quin-solvable-prime {level=3}
设$p$为素数，$G \subseteq S_p$为可解的传递子群。

1. 设$N$是$G$的一个最小正规子群。证明$N$是阿贝尔群，且$N$中除$e$外的每一个元素都有相同的素数阶$q$。（$N$的导出级数的最后一个非平凡项在$G$中是正规的。）
2. 证明$N$的轨道大小相等，因此$N$是传递的。推得$q = p$和$\lvert N\rvert = p$。
3. 推得$G$位于一个阶为$p$的子群的正规化子中，该子群是$\mathbb{Z}/p$上的映射群$k \mapsto ak + b$，且仅单位元$G$固定两个点。
:::

::: exercise exr:quin-general-discriminant {level=3}
设$t_1, \dots, t_n$为特征为0的$K$上的变量，且设$\delta = \prod_{i < j}(t_i - t_j)$。证明$\sigma(\delta) = \operatorname{sgn}(\sigma)\delta$对$\sigma \in S_n$成立。推得$A_n$在$K(t_1, \dots, t_n)$中的不动域是$E(\delta)$，其中含$E = K(e_1, \dots, e_n)$，且$\delta^2 \in E$。
:::

::: exercise exr:quin-abel1826b {level=4 source=abel1826b}
阿贝尔[@abel1826b]证明了：一般的五次方程不能由根式求解。接受他的引理：根的公式中，每个根式都是根$t_1, \dots, t_5$的有理函数。还假设$K$包含单位根，并记$E = K(e_1, \dots, e_5)$。

1. 设 $r \in K(t_1, \dots, t_5)$ 在 $r^p = u \in E$ 上对素数 $p$ 成立，且 $r \notin E$。证明每个 $\sigma \in S_5$ 将 $r$ 映射到 $\zeta^{k(\sigma)}r$，其中 $\zeta$ 是一个 $p$ 次单位根，且 $\sigma \mapsto k(\sigma)$ 是映射到 $\mathbb{Z}/p$ 的同态。
2. 由此推出$p = 2$，并且$r$是$\delta$乘以$E$中一个元素的倍式，其中$\delta$如@exr:quin-general-discriminant所示。
3. 在$E(\delta)$上重复论证，用$A_5$代替$S_5$。为什么这个塔停在$E(\delta)$？它并不包含$t_1$。与@fig:quin-tower-fails比较。
:::

::: exercise exr:quin-ruffini1799 {level=4 source=ruffini1799}
鲁菲尼[@ruffini1799]给出了第一个证明：一般的五次方程不能由根式求解。他未经证明就假定了：解中的每个根式都是根的有理函数。阿贝尔在1826年证明了这一步。

1. 证明该步骤对二次方程公式成立：对于$x^2 + bx + c$的根$t_1, t_2$，$\sqrt{b^2 - 4c}$等于$\pm(t_1 - t_2)$。
2. 对于$x^3 - 2$，根式$\sqrt[3]{2}$位于分裂域中。给出一个$\sqrt[3]{2}$关于$\mathbb{Q}$的根式塔，其顶层不在$x^3 - 2$的分裂域内。
3. 说明 @prop:kumm-radical-galois-closure 和伽罗瓦准则如何弥补鲁菲尼证明中的缺陷。
:::
