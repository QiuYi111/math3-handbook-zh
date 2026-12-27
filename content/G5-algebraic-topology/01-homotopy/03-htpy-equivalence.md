---
title: 同伦等价
---

一个同胚有逆映射。一个同伦等价有“至多相差一个同伦”的逆映射，而固体环（三维实心圆环）和圆圈相似，就是在这个意义上说的。

## 同伦等价

::: definition def:htpy-equivalence (同伦等价)
一个映射$f \colon X \to Y$是**同伦等价**，当存在一个映射$g \colon Y \to X$，满足$g f \simeq \mathrm{id}_X$和$f g \simeq \mathrm{id}_Y$。那么$g$是$f$的同伦逆。两个空间具有相同的**同伦类型**，或称同伦等价，当存在一个从一个空间到另一个空间的同伦等价。我们记作$X \simeq Y$。
:::

同胚是同伦等价，其逆映射为其同伦逆。关系$X \simeq Y$是空间上的等价关系。它具有自反性和对称性，由定义可知。对于传递性，设$f \colon X \to Y$和$f' \colon Y \to Z$有同伦逆$g$和$g'$。则由@prop:htpy-composition
$$ (g g')(f' f) = g (g' f') f \simeq g \, \mathrm{id}_Y \, f = g f \simeq \mathrm{id}_X , $$
同样，$(f' f)(g g') \simeq \mathrm{id}_Z$。

若$X \simeq X'$且$Y \simeq Y'$，则由@prop:htpy-composition，与同伦等价作复合给出从$[X, Y]$到$[X', Y']$的双射。因此，每个由映射的同伦类构造的不变量，都是同伦类型的不变量。第二章的基本群就是这样构造的。

::: definition def:htpy-contractible (可缩空间)
一个空间$X$是**可缩空间**，当它同伦于一个点。
:::

设$X \simeq \{ * \}$为映射$f \colon X \to \{ * \}$和$g \colon \{ * \} \to X$，且设$x_0 = g(*)$。则$f g = \mathrm{id}$，且$g f$是常值映射$x_0$。所以$X$可缩，当且仅当$X$非空且其恒等映射零伦（@exr:htpy-contractible-id）。由@prop:htpy-convex可知，$\mathbb{R}^n$中非空的凸集是可缩的；以其中一点为中心的星形集也是可缩的，其同伦为$H(x, t) = (1 - t) x + t c$。特别地，$\mathbb{R}^n$和圆盘$D^n$都是可缩的。任何映入可缩空间@exr:htpy-into-contractible的映射都是零伦的，并且任意两个映入可缩空间的映射都是同伦的。

## 穿孔空间

::: proposition prop:htpy-punctured-space (穿孔空间)
对于$n \ge 1$，空间$\mathbb{R}^n \setminus \{ 0 \}$同伦等价于球面$S^{n-1}$。
:::

::: proof
设$i \colon S^{n-1} \to \mathbb{R}^n \setminus \{ 0 \}$为包含映射，并设$r(x) = x / |x|$。则$r i = \mathrm{id}$。同伦
$$ H(x, t) = (1 - t) x + t \frac{x}{|x|} = \Bigl( 1 - t + \frac{t}{|x|} \Bigr) x $$
从恒等式变为$i r$。它连续，并且永不取值$0$，因为$H(x, t)$是$x$的正倍数。所以$i r \simeq \mathrm{id}$。
:::

每个点沿从原点出发的射线移动，到达单位球面，如@fig:htpy-punctured-plane所示。球面上的点完全不动。@sec:htpy-retraction把这种同伦称为变形收缩。

::: figure fig:htpy-punctured-plane {fig=g5-htpy-punctured-plane width=0.7}
去掉原点的平面，收缩到单位圆上。每个点$x$沿着其射线移动到$x / |x|$：位于圆外的点向内移动，位于圆内的点向外移动。箭头显示了$24$点的运动情况，灰色曲线是$H_{1/2}$将半径为$2.2$的圆映射得到的，也就是半径为$1.6$的圆。
:::

对于$n = 1$，该命题说明$\mathbb{R} \setminus \{ 0 \}$同伦于$S^0 = \{ -1, 1 \}$，即两个点。对于$n = 2$，去掉一个点的平面同伦于圆周。

## 莫比乌斯带与实心环面

::: example ex:htpy-mobius (莫比乌斯带)
设莫比乌斯带$M$是正方形$[0, 1] \times [-1, 1]$，其中对每个$y$，把$(0, y)$与$(1, -y)$粘合起来。中段$y = 0$成为$M$的子空间$C$。映射$(s, y) \mapsto (\cos 2 \pi s, \sin 2 \pi s)$保持粘合关系，因此给出一个映射$M \to S^1$（@thm:spq-quotient-universal）。该映射在$C$上的限制是从紧致空间到豪斯多夫空间的连续双射，故由@thm:tcpt-homeomorphism可知$C \cong S^1$。在正方形上定义同伦如下：
$$ J((s, y), t) = (s, (1 - t) y) . $$
它保持粘合关系：$J((0, y), t) = (0, (1 - t) y)$被粘合到$(1, -(1 - t) y) = J((1, -y), t)$。因此由@cor:htpy-quotient-homotopy可知，它在$M$上给出一个同伦$H$。现在$H_0 = \mathrm{id}_M$，映射$H_1$把$M$映到$C$上，且每个$H_t$固定$C$中的点。借助包含映射$i \colon C \to M$和$r = H_1 \colon M \to C$，我们得到$r i = \mathrm{id}_C$和$i r = H_1 \simeq \mathrm{id}_M$。所以$M \simeq C \cong S^1$（@fig:htpy-mobius）。
:::

::: figure fig:htpy-mobius {fig=g5-htpy-mobius width=0.9}
莫比乌斯带收缩到其核心圆周上。（a）在$t = 0$时的带状区域，画在空间中，并画出其核心圆周。（b）在$t = 1/2$时的带状区域，宽度减半。（c）在$t = 1$时的核心圆周。横向穿过带状区域的每一条线段，都收缩为其在核心圆周上的中点。
:::

实心环面$S^1 \times D^2$以相同方式收缩到圆周$S^1 \times \{ 0 \}$上，收缩由$((z, w), t) \mapsto (z, (1 - t) w)$给出（@exr:htpy-solid-torus）。所以@fig:htpy-opening中的甜甜圈与圆周同伦等价，咖啡杯也是如此。

## 大写字母

::: example ex:htpy-letters (大写字母)
按@fig:htpy-letters把大写字母画出来，看作线段和弧的并。其中许多字母有一条“臂”，即一条自由端为$a$的笔画“a”，它与字母的其余部分$L'$只在一个端点$p$相接。把$a$中的每个点沿$a$移动到$p$，是一个保持$L'$不动的同伦。它给出一个映射$r \colon L \to L'$，满足$r i = \mathrm{id}$和$i r \simeq \mathrm{id}_L$，所以$L \simeq L'$。把“臂”一条一条去掉。

1. 字母 C、E、F、G、H、I、J、K、L、M、N、S、T、U、V、W、X、Y 和 Z 都变成一笔，没有环，最后变成一个点。它们都是可缩的。一共 19 个字母。
2. 字母 A、D、O、P、Q 和 R 都变成一个环，它与圆周同胚。一共 6 个字母。
3. 字母B变成两个相交于笔画中点的环，它同胚于$S^1 \vee S^1$。
:::

::: figure fig:htpy-letters {fig=g5-htpy-letters width=0.95}
无衬线字体的 26 个大写字母（灰色），按同伦类型分成三类。19 个字母可缩，6 个字母与圆周同伦等价，字母 B 与“8”字形同伦等价。每个字母上方用彩色画出去掉“臂”后剩下的部分：一个点、一个环或两个环。
:::

所以至多有三类。点、圆周和“8”字形是否具有不同的同伦类型？第二章表明圆周不可缩，第三章表明“8”字形与圆周不同伦等价。

## 梳子空间

梳子空间$P$按@prop:tcon-comb定义，它由底座$[0, 1] \times \{ 0 \}$和齿$\{ 0 \} \times [0, 1]$、$\{ 1/n \} \times [0, 1]$组成，其中$n \ge 1$；它也是可缩的。@sec:htpy-retraction给出了一个收缩，并表明并非$P$中的每个点都能在这个收缩过程中保持不动。

::: check chk:htpy-equivalence
1. 证明将$\{ 1 \}$包含到$\mathbb{R} \setminus \{ 0 \}$中不是同伦等价。（参考$[\{ * \}, \cdot\,]$。）
2. 用相同字体写出的数字 0、1、6、8、9 分别属于@ex:htpy-letters中的哪一类？
3. 证明环域$1 \le |x| \le 2$在$\mathbb{R}^2$中同伦于$S^1$。
:::
