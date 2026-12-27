---
title: 对偶曲线与一般光滑性
---

## 切线的曲线

当一个点沿$\mathbb{P}^2$中的曲线移动时，它的切线在对偶平面$\check{\mathbb{P}}^2$中沿着一条曲线移动。

::: definition def:tspc-dual (对偶簇)
设$X \subsetneq \mathbb{P}^n$是一个不可约射影簇。**对偶簇**$X^* \subseteq \check{\mathbb{P}}^n$是所有超平面所成集合的闭包，其中每个超平面都包含$X$的某个光滑点$p$处的切空间$\mathbb{T}_pX$。若$X$是$\mathbb{P}^2$中的一条曲线，则称$X^*$为**对偶曲线**。
:::

::: lean def:tspc-dual
:::

@thm:tspc-bertini证明中的坏超平面是$X^*$中的点。对于二次曲线，可以用矩阵求出$X^*$。在特征不等于$2$时，把二次型写成$v^{\mathsf{T}}Av$，其中$A$是对称矩阵。该形式在$v$处的导数是$2Av$的各项。若导数全为$0$，则$v^{\mathsf{T}}Av = 0$也成立。因此，该形式光滑当且仅当$A$可逆，此时二次曲线不可约（@thm:pvar-quadrics）。

::: proposition prop:tspc-dual-conic (二次曲线的对偶) {lean="none: the dual of a conic needs the tangent lines of a conic and the closure in the dual plane, a computation with Projectivization that Mathlib does not give as a short proof"}
设 $\operatorname{char} k \ne 2$，且设 $C = \{ [v] \in \mathbb{P}^2 : v^{\mathsf{T}}Av = 0 \}$，其中 $A$为可逆对称矩阵。则
$$ C^* = \{ [w] \in \check{\mathbb{P}}^2 : w^{\mathsf{T}}A^{-1}w = 0 \} , $$
和 $C^{**} = C$。
:::

::: proof
偏导数向量$2Av$在$v$处不是$0$。因此，$[v]$处的切线系数向量为$w = Av$。映射$[v] \mapsto [Av]$是同构$\mathbb{P}^2 \to \check{\mathbb{P}}^2$，且$w^{\mathsf{T}}A^{-1}w = v^{\mathsf{T}}Av$。所以，切线集合就是右侧的二次曲线，并且已经是闭集。$C^*$的矩阵是$A^{-1}$，所以$C^{**}$的矩阵是$A$。
:::

方程$C^{**} = C$有几何意义（@fig:tspc-dual）。$\mathbb{P}^2$中的点$q$对应对偶平面中的直线。这条直线与$C^*$相切，当且仅当$q$位于$C$上。所以二次曲线由它的切线确定。

::: figure fig:tspc-dual {fig=g7-tspc-dual width=0.95}
二次曲线$x^2 + 4y^2 = 1$及其对偶$u^2 + v^2/4 = 1$，其中$(u, v)$是直线$ux + vy = 1$。左侧的三条切线对应右侧的三个点。经过$q$的两条切线给出属于$q$的直线上两个点。
:::

在进行整数运算或在有限域中运算时，我们使用伴随矩阵$\operatorname{adj} A$代替$A^{-1} = \operatorname{adj} A/\det A$。它给出相同的二次曲线。

::: algorithm alg:tspc-dual (对偶二次曲线)
*输入：*定义在$\mathbb{F}_p$上的$3 \times 3$对称矩阵$A$，其中$p \ne 2$且$\det A \ne 0$。*输出：*对偶二次曲线的矩阵。

1. 计算$A$的九个代数余子式。第$i$行第$j$列的元素是$a_{ji}$的代数余子式。
:::

函数`mod`对模$p$取余数。

```go file=examples/G7/tangent/tangent.go region=dual
var b [3][3]int
for i := range 3 {
    for j := range 3 {
        i1, i2 := (i+1)%3, (i+2)%3 // the other two rows
        j1, j2 := (j+1)%3, (j+2)%3 // the other two columns
        b[j][i] = mod(a[i1][j1]*a[i2][j2]-a[i1][j2]*a[i2][j1], p)
    }
}
return b
```

下标按模$3$确定余子式的符号。如果这个程序执行两次，会得到$\operatorname{adj}(\operatorname{adj} A) = \det(A) \cdot A$，也就是原来的二次曲线$C$。

在特征$2$下，该命题不成立。设$F$是三个变量中的光滑二次型，且$C = V(F)$。二次型$F$在$v$处的导数构成向量$Bv$，其中$B$是对称矩阵，且对角线元素为零，因为$x^2$的导数是$0$。这样的$3$阶矩阵满足$\det B = 2b_{12}b_{13}b_{23} = 0$。因此存在向量$u \ne 0$，使$Bu = 0$成立。于是对所有$v$都有$u^{\mathsf{T}}(Bv) = (Bu)^{\mathsf{T}}v = 0$：所有切线都经过点$[u]$。所以$C^*$位于$\check{\mathbb{P}}^2$的一条直线上，无法由切线恢复$C$。对于$xz = y^2$，$[a : b : c]$处的切线是$cx + az = 0$，公共点是$[0 : 1 : 0]$（@fig:tspc-char2）。

::: figure fig:tspc-char2 {fig=g7-tspc-char2 width=0.62}
设$xz = y^2$为域$\mathbb{F}_4 = \{ 0, 1, \omega, \omega^2 \}$上的二次曲线，在坐标卡$z = 1$中，无穷远线画在上方。它有五个点。这五点的切线都经过同一个点，该点不在二次曲线上。
:::

在特征$0$下，对于每个不可约射影簇$X \subsetneq \mathbb{P}^n$，若$X \ne \emptyset$，则等式$X^{**} = X$成立。这就是对偶定理（@exr:tspc-biduality）。

## 一般纤维

设$\varphi : X \to Y$是一个具有光滑$X$的态射。一般纤维是光滑的吗？

::: example ex:tspc-cusp-family (一组尖点)
设$\varphi : \mathbb{A}^2 \to \mathbb{A}^1$，$\varphi(x, y) = y^2 - x^3$。$t$处的纤维是曲线$y^2 = x^3 + t$，其理想由$y^2 - x^3 - t$生成。偏导数为$-3x^2$和$2y$。

- 若$\operatorname{char} k \ne 2, 3$，奇点具有$x = y = 0$，然后$t = 0$。因此仅$0$处的纤维是奇点。
- 设 $\operatorname{char} k = 3$ 和 $\tau^3 = t$。则 $x^3 + t = (x + \tau)^3$。纤维是尖点 $y^2 = (x + \tau)^3$，其奇点为 $(-\tau, 0)$，对每一个 $t$ 均成立。
- 设 $\operatorname{char} k = 2$ 和 $\tau^2 = t$。则 $y^2 - t = (y - \tau)^2$。纤维是尖点 $(y - \tau)^2 = x^3$，其奇点为 $(0, \tau)$，对每一个 $t$ 均成立。

所以在特征$2$和$3$中，每条纤维都是奇异的，尽管平面是光滑的。
:::

::: lemma lem:tspc-generic-surjective (在一般点上是满射的) {lean="none: Mathlib has no separable function fields of varieties and no differentials of morphisms of varieties, so this lemma has no statement there"}
设$\operatorname{char} k = 0$，设$\varphi : X \to Y$是不可约拟射影流形间的主导态射。存在$X$中非空开集$p$上的光滑点，使得$\varphi(p)$是$Y$的光滑点，且$d_p\varphi$是满射。
:::

::: proof
设$r = \dim X$且$s = \dim Y$。我们可以把$Y$换成其光滑点构成的一个非空仿射开集，并把$X$换成它在该开集原像中的光滑点构成的一个非空仿射开集。通过$\varphi^*$，我们把$k(Y)$看作$k(X)$的子域。在$k[Y]$的生成元中，有$k(Y)$的一组超越基$t_1, \dots, t_s$。再加上$k[X]$中的某些元素$t_{s + 1}, \dots, t_r$，就得到$k(X)$的一组超越基。设$x_1, \dots, x_m$为$X$上的坐标。每个$x_j$在$k(t_1, \dots, t_r)$上都是代数的。设$P_j(T_1, \dots, T_r, U)$是一个多项式，满足$P_j(t_1, \dots, t_r, x_j) = 0$在$k(X)$中成立，并且它关于$U$的次数为正；再设这个次数尽可能小。因为$\operatorname{char} k = 0$，所以导数$\partial P_j/\partial U$不是零多项式。令$e_j = \partial P_j/\partial U(t_1, \dots, t_r, x_j)$。如果$\partial P_j/\partial U$关于$U$的次数为正，则$e_j \ne 0$在$k(X)$中成立，因为$P_j$的次数已取到最小。否则，它就是关于$T_1, \dots, T_r$的一个非零多项式。于是$e_j \ne 0$，因为$t_1, \dots, t_r$代数无关。

点 $p \in X$ 满足 $e_j(p) \ne 0$ 对所有 $j$ 构成一个非空开集。设 $p$ 是其中一点，且设 $v \in T_pX$ 为满足 $d_pt_i(v) = 0$ 对所有 $i$ 的向量。将 $d_p$ 应用于 $P_j(t_1, \dots, t_r, x_j) = 0$，得到 $e_j(p) \, d_px_j(v) = 0$。因此，$v$ 的所有坐标均为 $0$。故在 $r$ 维空间 $T_pX$ 上，$r$ 个线性形式 $d_pt_1, \dots, d_pt_r$ 除了 $0$ 外无公共零点，且它们线性无关。对于 $i \le s$，由链式法则有 $d_pt_i = d_{\varphi(p)}t_i \circ d_p\varphi$。所以 $d_p\varphi$ 的秩至少为 $s$。且 $s = \dim T_{\varphi(p)}Y$，因为 $\varphi(p)$ 是光滑的。
:::

特征标$0$出现在一处：导数$\partial P_j/\partial U$不是$0$。对于弗罗贝尼乌斯映射$x \mapsto t = x^p$，关系式为$P(T, U) = U^p - T$，且$\partial P/\partial U = 0$。

::: theorem thm:tspc-generic-smooth (一般光滑性) {lean="none: Mathlib has no morphisms of varieties with differentials and no theorem on the dimension of fibres, so generic smoothness has no statement there"}
设$\operatorname{char} k = 0$。设$\varphi : X \to Y$是不可约拟射影簇的支配态射，其中$X$光滑，$r = \dim X$，$s = \dim Y$。$Y$的光滑点中有一个非空开集$V \subseteq Y$，使得对每个$q \in V$，纤维$\varphi^{-1}(q)$非空且光滑，是纯维数$r - s$的。在这样的纤维的每个点$p$处，$d_p\varphi$是满射，其核为$T_p\varphi^{-1}(q)$。
:::

::: proof
我们可以把$Y$换成它的光滑点开集，把$X$换成其原像。设$W \subseteq X$是满足$d_p\varphi$的秩小于$s$的点$p$的集合。

$W$是闭合的。这可以在仿射开集上验证，其中$X \subseteq \mathbb{A}^m$和$\varphi$由多项式给出。设$J(p)$为@eq:tspc-kernel在$X$上的矩阵，设$M(p)$为$\varphi$的矩阵@eq:tspc-jacobian。$d_p\varphi$的核是$J(p)$和$M(p)$的公共核。因此，$d_p\varphi$的秩小于$s$当且仅当由$J(p)$和$M(p)$的行构成的矩阵的秩小于$m - r + s$。这是一个关于子式的条件。

$W$的任意一个分量都不支配$Y$。设$W'$是$W$的一个分量，且假设$\varphi(W')$在$Y$中稠密。由@lem:tspc-generic-surjective对$W' \to Y$可知，存在一点$p \in W'$，使得$T_pW' \to T_{\varphi(p)}Y$是满射的。这个映射是$d_p\varphi$在$T_pW' \subseteq T_pX$上的限制。因此$d_p\varphi$是满射的，其秩为$s$。这与$p \in W$矛盾。

*集合$V$。* 由@thm:vdim-fibres可知，存在一个非空开集，其上的纤维是非空且纯维数为$r - s$的。我们将$W$的有限多个连通分量的闭包从该开集中移除，剩下的部分称为$V$。设$q \in V$、$F = \varphi^{-1}(q)$和$p \in F$。则$p \notin W$成立，因此$d_p\varphi$是满射，其核的维数为$r - s$。由@eq:tspc-dim-bound和@prop:tspc-fibre，
$$ r - s = \dim_p F \le \dim T_pF \le \dim \ker d_p\varphi = r - s . $$
所以$F$在$p$处光滑，而$T_pF$是核。
:::

@fig:tspc-generic将特征$0$与@ex:tspc-cusp-family进行比较。

::: figure fig:tspc-generic {fig=g7-tspc-generic width=0.95}
左图：特征为$0$时的纤维$x^2 + y^2 = t$。仅在$0$处的纤维是奇点。右图：在$\overline{\mathbb{F}}_2$上，$y^2 - x^3$的所有纤维均为尖点，以示意图形式绘制。集合$W$是直线$x = 0$，它支配了底空间。
:::

在特征为$2$的例子中，$\varphi$的微分是$(x^2, 0)$。它在一般点上是满射的，因此勒姆的结论对平面成立。但$W$是直线$x = 0$，而$\varphi$是其弗罗贝尼乌斯映射$y \mapsto y^2$。所以勒姆对$W$不成立。

在特征$0$下，我们可以用@thm:tspc-generic-smooth把簇移到横截位置。设$X$和$Y$是$\mathbb{P}^n$的光滑子簇，$g$是$\mathrm{GL}_{n + 1}(k)$中的一般矩阵。则$gX$和$Y$横截相交。这个 Kleiman 定理是@exr:tspc-kleiman。

::: check chk:tspc-dual
1. 求特征为$\ne 2$的二次曲线$xz = y^2$的对偶曲线，并验证在$[1 : 1 : 1]$处的切线所对应的点位于该对偶曲线上。
2. 点$\mathbb{P}^n$的对偶变种是什么？线$\mathbb{P}^2$的对偶变种是什么？
3. 设 $\varphi : \mathbb{A}^2 \to \mathbb{A}^1$, $\varphi(x, y) = xy$。求证的集合 $W$及每种特征下的最大可能值 $V$。
:::
