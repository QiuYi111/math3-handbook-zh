---
title: 低次数情形
---

## 导子

在度$0$中，有$H^0(\mathfrak{g}, M) = M^{\mathfrak{g}}$。由@eq:lieh-low，次数为$1$的上循环是线性映射$f\colon \mathfrak{g} \to M$，满足
$$ f([x, y]) = x f(y) - y f(x) . $$ {#eq:lieh-derivation}
这是从$\mathfrak{g}$到$M$的*导子*。余边界是*内*导子$x \mapsto xm$。对$M = \mathfrak{g}$，条件是$f([x, y]) = [x, f(y)] + [f(x), y]$，即乘积的求导法则；而$m \in \mathfrak{g}$给出$x \mapsto [x, m]$。

::: proposition prop:lieh-h1 (一阶上同调) {lean="none: the statement uses Lie algebra cohomology as Ext over the enveloping algebra, which Mathlib does not have"}
$H^1(\mathfrak{g}, M)$是$\mathfrak{g}$到$M$的导出算子空间对内导出算子的商空间。设$[\mathfrak{g}, \mathfrak{g}]$是所有括号的张成空间，则$H^1(\mathfrak{g}, k) = \operatorname{Hom}_k(\mathfrak{g}/[\mathfrak{g}, \mathfrak{g}], k)$。
:::

::: proof
第一个断言是@eq:lieh-low。对于$M = k$，内导数是$0$，而@eq:lieh-derivation指出$f$在括号上是$0$。
:::

## 阿贝尔扩张

*扩张*：由阿贝尔李代数$M$对$\mathfrak{g}$的扩张，是指一个李代数$\mathfrak{e}$，带满同态$p\colon \mathfrak{e} \to \mathfrak{g}$，其核为$M$，且满足$[M, M] = 0$。于是$\mathfrak{g}$按如下方式作用在$M$上：
$$ x \cdot m = [\tilde x, m] \qquad (p(\tilde x) = x) , $$ {#eq:lieh-action}
因为不同的提升$\tilde x$相差一个$M$中的元素。$\mathfrak{e}$的雅可比恒等式使$M$成为$\mathfrak{g}$-模。若同态$\mathfrak{e} \to \mathfrak{e}'$在$M$和$\mathfrak{g}$上都是恒等映射，则两个扩张*等价*。此时它是同构。若存在同态$s\colon \mathfrak{g} \to \mathfrak{e}$使$ps = 1$，则称该扩张*分裂*。

选取满足$ps = 1$的线性映射$s\colon \mathfrak{g} \to \mathfrak{e}$，称为*截面*。它不必保持括号。其偏差是
$$ f(x, y) = [s(x), s(y)] - s([x, y]) \in M , $$ {#eq:lieh-factor}
如同@fig:lieh-extension所示。

::: figure fig:lieh-extension {fig=a10-lieh-extension width=0.9}
扩张可看作$\mathfrak{g}$上的“条带”。截面$s$在$\mathfrak{g}$的每一点上方各取一个点。$s(x)$和$s(y)$的括号位于$[x, y]$上方，而$f(x, y)$是它在$M$的方向上到$s([x, y])$的距离。
:::

::: theorem thm:lieh-extensions (阿贝尔扩张与 $H^2$) {lean="none: Mathlib has no bijection between the extensions of Lie algebras and the second cohomology"}
设$M$是$\mathfrak{g}$-模。映射$\mathfrak{e} \mapsto [f]$是从$\mathfrak{g}$对$M$的扩张（其作用@eq:lieh-action等于给定作用）的等价类到$H^2(\mathfrak{g}, M)$的双射。一个扩张分裂，当且仅当它的类是$0$。
:::

::: proof
给定交错映射$f \in C^2(\mathfrak{g}, M)$，在$M \oplus \mathfrak{g}$上定义括号：
$$ [(m, x), (n, y)] = (x n - y m + f(x, y), \, [x, y]) . $$ {#eq:lieh-bracket}
它是双线性的，且元素与自身的括号为$0$。对雅可比恒等式，取$(m, x)$、$(n, y)$、$(l, z)$。含$m, n, l$的部分给出$0$，因为$M$是模。在$M$中剩下的部分是
$$ \sum_{\text{cyclic}} \big(f([x, y], z) - z f(x, y)\big) = -(df)(x, y, z) , $$
其中求和遍历$x, y, z$的循环置换。因此，@eq:lieh-bracket是李代数$\mathfrak{e}_f$当且仅当$df = 0$，此时它是一个具有给定作用的扩张。

设$\mathfrak{e}$是带截面$s$的扩张。映射$(m, x) \mapsto m + s(x)$是线性双射$M \oplus \mathfrak{g} \to \mathfrak{e}$，且由@eq:lieh-action和@eq:lieh-factor可知，它把@eq:lieh-bracket变成$\mathfrak{e}$的括号。因此$df = 0$，且$\mathfrak{e}$等价于$\mathfrak{e}_f$。其他截面都是在$s' = s + h$上加线性映射$h\colon \mathfrak{g} \to M$得到，且
$$ f'(x, y) = f(x, y) + x h(y) - y h(x) - h([x, y]) = (f + dh)(x, y) . $$
所以类$[f]$不依赖于$s$。等价同态$\varphi\colon \mathfrak{e} \to \mathfrak{e}'$把截面$s$映到截面$\varphi s$，且两者的$f$相同，因此等价的扩张有相同的类。若$f' = f + dh$，则$\mathfrak{e}$的截面$s + h$和$\mathfrak{e}'$的截面$s'$有相同的上循环$f'$，因此$\mathfrak{e}$和$\mathfrak{e}'$都等价于$\mathfrak{e}_{f'}$。最后，$\mathfrak{e}$分裂，当且仅当某个截面的上循环为$0$。
:::

::: example ex:lieh-heisenberg (再看海森堡代数)
设$x^\ast, y^\ast, z^\ast$为海森堡代数$\mathfrak{h}$的对偶基，记$x^\ast y^\ast$为交替映射，在$(x, y)$与$0$处取值$1$，在$(x, z)$与$(y, z)$处取值。

*作为扩张。* 在阿贝尔代数$k^2$上，取基$x, y$和平凡模$k$，所有微分都是$0$。上循环$x^\ast y^\ast$给出$k \oplus k^2$上的括号$[x, y] = z$，其中$z = (1, 0)$。因此$\mathfrak{h}$是由$k$对$k^2$的扩张，类为该上循环的类。它不分裂。

*其自身的上同调。* 由@eq:lieh-low$dx^\ast = dy^\ast = 0$和$dz^\ast = -x^\ast y^\ast$。对$f \in C^2(\mathfrak{h}, k)$，有$(df)(x, y, z) = -f(z, z) = 0$。所以$H^0, \dots, H^3$的维数在每种特征下都是$1, 2, 2, 1$，其基由@fig:lieh-heisenberg中的类构成。
:::

::: figure fig:lieh-heisenberg {fig=a10-lieh-heisenberg width=0.9}
以$k$为值的Heisenberg代数的余链。唯一不为$0$的微分把$z^\ast$映到$-x^\ast y^\ast$。这两个余链可以去掉，彩色余链构成上同调的一组基。
:::

::: check chk:lieh-low
1. 找出一个从$\mathfrak{h}$到$\mathfrak{h}$的推导，它不是内导。
2. $\mathfrak{b}$被平凡模$k$的每个扩张都分裂吗？
3. 设$\mathfrak{g}$的维数为$1$。证明$\mathfrak{g}$的每个扩张都分裂。$H^1(\mathfrak{g}, M)$是什么？
:::
