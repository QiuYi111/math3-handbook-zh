---
title: 二重点
---

## 由幂级数给出的坐标

结点$y^2 = x^2 + x^3$与直线对$y^2 = x^2$在原点处应当具有相同的奇点。若$\operatorname{char} k \ne 2$，则$1 + x$在$k[[x]]$中有平方根。以$X = x\sqrt{1 + x}$表示结点的方程，它变为$y^2 = X^2$。因此我们允许以幂级数作坐标。

设$M = (x, y)$是$k[[x, y]]$的极大理想。单位就是常数项不同于$0$的幂级数。设$X, Y \in M$的线性部分线性无关。则代换$\varphi(g) = g(X, Y)$是环$k[[x, y]]$的自同构。事实上，由@prop:pcrv-invariant（其第三部分对幂级数有同样的证明），$\varphi$保持每个$g$的阶，因此它是单射。它是满射：给定阶至少为$j$的$h$，由$j$次单项式组成的线性组合$g$满足$h - \varphi(g) \in M^{j + 1}$，因为$X$与$Y$的线性部分无关。我们重复这一过程并把各项$g$加起来。逆映射也保持阶，所以它也是代换。我们称$\varphi$为*形式坐标变换*。

::: definition def:pcrv-equivalent (形式等价)
设$f$与$g$是非零多项式，满足$f(p) = 0$与$g(q) = 0$。把$p$与$q$移到原点。$f$的点$p$与$g$的点$q$是**形式等价奇点**，如果存在形式坐标变换$\varphi$和单位$u \in k[[x, y]]$满足$\varphi(f) = ug$。
:::

::: lean def:pcrv-equivalent
:::

这是一个等价关系，因为形式坐标变换可以复合和求逆。由@prop:pcrv-invariant可知，形式等价的点具有相同的重数，最低部分只相差一个线性变换和常数因子。所以它们的切线数目相同。

## 配方法

设$\operatorname{char} k \ne 2$，并设$f$在原点处的重数为$2$。在$y^2 + by + c$中，代换$y = u - b/2$消去线性项，而$-b/2$是导数的零点。我们对系数在$k[[x]]$中的情形做同样的事。

::: lemma lem:pcrv-square (配方）{lean=“none: the solution a of f_y(x, a(x)”) = 0 needs the implicit function theorem for formal power series, which Mathlib does not have"}
设$\operatorname{char} k \ne 2$，并设$f \in k[x, y]$在原点处的重数为$2$，带有项$cy^2$，$c \ne 0$。恰有一个$a \in k[[x]]$满足$a(0) = 0$与$f_y(x, a(x)) = 0$，其中$f_y = \partial f/\partial y$。用这个$a$，
$$ f(x, a(x) + u) = g(x) + e(x, u)\,u^2 , \qquad g(x) = f(x, a(x)) , $$ {#eq:pcrv-square}
其中$g \in k[[x]]$是$0$或阶至少为$2$，而$e$是$k[[x, u]]$的单位。
:::

::: proof
环$A = k[[x]]$是完备局部环，极大理想为$(x)$（@prop:acmp-power-series和@prop:acmp-local）。把$f_y$视为系数在$A$上的$y$的多项式。由于$f$的重数为$2$，其导数$f_y$没有常数项，因此$f_y(x, 0) \in (x)$。$f_y$关于$y$的导数在原点处的取值为$2c \ne 0$。所以@prop:acmp-hensel恰好给出一个$a \in A$，满足$f_y(x, a) = 0$和$a \in (x)$。

将多项式$f(x, a + u) \in A[u]$按$u$的幂展开。常数项是$g = f(x, a)$，$u$的系数是$f_y(x, a) = 0$。因此@eq:pcrv-square成立，且$e \in A[u]$成立。$f$的所有项的次数至少为$2$，且$a \in (x)$，所以$g \in (x^2)$。模$x$时有$a = 0$，因此$f(0, u) = g(0) + e(0, u)u^2$，而$u^2$的系数给出$e(0, 0) = c$。所以$e$是单位。
:::

::: theorem thm:pcrv-double-points (二重点) {lean="none: Mathlib has no formal implicit function theorem and no Weierstrass preparation in two variables, which the normal forms of double points need"}
设$\operatorname{char} k \ne 2$，设$f \in k[x, y]$非零，设$p$是满足$m_p(f) = 2$的点。

1. 若$f$的重复因子都不在$p$处消失，则存在唯一的$n \ge 1$，使得$p$与$y^2 = x^{n + 1}$上原点形式等价。
2. 若$f$的某个重复因子在$p$处消失，则$p$与$y^2 = 0$上原点形式等价，且不与任何满足$n \ge 1$的曲线$y^2 = x^{n + 1}$上的原点形式等价。
:::

::: definition def:pcrv-type (类型 $A_n$)
在定理的第一个情形中，$p$是**类型$A_n$的二重点**，即$f$的$A_n$点。类型$A_2$的点称为*尖点*，类型$A_3$的点称为*自切点*。
:::

::: lean def:pcrv-type
:::

@fig:pcrv-double展示了前四种类型。

::: figure fig:pcrv-double {fig=g7-pcrv-double width=0.95}
曲线$y^2 = x^{n + 1}$（$n = 1, 2, 3, 4$）。当$n$为奇数时，有两条分支$y = x^{(n + 1)/2}$和$y = -x^{(n + 1)/2}$。当$n$为偶数时，只有一条。
:::

::: proof
将$p$移至原点。最低部分$f_2$是一个非零的二次型。经过线性坐标变换后，其在$y^2$处的系数不是$0$。从@lem:pcrv-square中取出$a$、$g$和$e$。

*第 1 步：标准形。* 代换$x$和$a(x) + y$是形式坐标变换，它把$f$变为$g(x) + e(x, y)y^2$。若$g = 0$，则这是一个单位乘以$y^2$。若$g \ne 0$，令$n + 1 \ge 2$为其次数，并写成$g = -wx^{n + 1}$，其中$w \in k[[x]]$是单位。于是
$$ g + ey^2 = w\,(s^2y^2 - x^{n + 1}) , \qquad s^2 = \frac{e}{w} . $$ {#eq:pcrv-normal}
单位$e/w$在$k[[x, y]]$中有平方根$s$：它的常数项在$k$中有平方根，而@prop:acmp-hensel提升$T^2 - e/w$的这个单根，因为$2 \ne 0$。代换$x$和$sy$是形式坐标变换，把$y^2 - x^{n + 1}$变为$s^2y^2 - x^{n + 1}$。所以$p$在$y^2 = x^{n + 1}$上与原点形式等价。

*步骤2：$n$被确定。* 设 $q = y^2 - x^r$与$r \ge 2$。我们证明 $r$是最大的数 $j$使得
$$ q \in (v^2) + M^j \qquad \text{for some } v \in M \setminus M^2 . $$ {#eq:pcrv-invariant-n}
这个数对形式等价的点相同，因为单位和形式坐标变换保持集合$M^j$和$M \setminus M^2$。对$j = r$，取$v = y$。现在假设$q = cv^2 + h$，其中$h \in M^{r + 1}$为任意$c \in k[[x, y]]$。关于$y$的导数为
$$ 2y = v\,(2c\,v_y + c_y\,v) + h_y , \qquad h_y \in M^r . $$
所以 $y = bv + h'$加上 $h' \in M^r$和一些 $b$。由于 $r \ge 2$，左边的线性部分 $y$是 $b(0)$倍的 $v$的线性部分。因此 $b$是单位元且 $v = b^{-1}(y - h')$。然后 $v^2 - b^{-2}y^2 \in M^{r + 1}$，因为 $yh'$和 $h'^2$位于其中。由此可得 $y^2 - x^r - cb^{-2}y^2 \in M^{r + 1}$。但左边的项 $x^r$无法抵消。这是矛盾。

*步骤3：重因子。* 首先设$h$是$f$的重因子，且满足$h(p) = 0$，并假设$g \ne 0$。由步骤1可知，一个形式坐标变换和乘以一个单位可将$f$变为$q = y^2 - x^r$，且满足$r \geq 2$。它们将$h$变为某个$H \in M$，且满足$q = H^2t$。在$y$中的导数表明$H$整除$2y$。因此$2y = Hb$。$y$的阶为$1$，而$H$的阶至少为$1$，所以$b$是单位。因此$y^2$整除$q$，而$y = 0$推出$x^r = 0$，矛盾。故$g = 0$，且$p$在$y^2 = 0$上形式等价于原点。它在任何$y^2 = x^r$上都不等价于原点：因为对于$y^2$，条件@eq:pcrv-invariant-n对所有$j$成立。

现假设$f$的任一重复因子在$p$处均不消失。我们必须证明$g \ne 0$。令$f_0$为$f$在$p$处消失的不可约因子的乘积。于是$f = f_0f_1$，其中$f_1(p) \ne 0$，且$f_0$没有重复因子。由@prop:pcrv-finite-singular，多项式$f_0$、$\partial f_0/\partial x$、$\partial f_0/\partial y$只有有限多个公共零点。令$J$为它们生成的理想。选取多项式$c$，满足$c(p) \ne 0$，且它在异于$p$的公共零点处消失。于是$cx$和$cy$在$V(J)$上消失。由零点定理（@thm:nlst-strong），存在$N$，满足$(cx)^N, (cy)^N \in J$。由于$c$是$k[[x, y]]$的单位，$x^N$和$y^N$属于$J\,k[[x, y]]$。

假设$g = 0$。那么步骤 1 给出$f_0 = tv^2$，其中$t$是单位元，$v \in M \setminus M^2$是一个元素。于是$v$整除$f_0$及其两个导数，从而$x^N$及$y^N$。形式坐标变换将$y$化为$v$。因此$k[[x, y]]/(v)$同构于$k[[x, y]]/(y) \cong k[[x]]$，后者是一个整环。在这个整环中，$x^N$和$y^N$是$0$，所以$x$和$y$是$0$。这意味着$M = (v)$，但$M/M^2$的维数为$2$。这一矛盾证明了$g \neq 0$。
:::

我们需要一个平方根而不需要其他根。因此，当特征整除$n + 1$时，该定理也成立。

## 阅读类型

$A_1$型的点是一个节点，因为切线的条数是不变量。当$n \ge 2$时，只有一条切线，而$y^2 = x^{n + 1}$以$y = 0$为二重切线。

::: example ex:pcrv-tacnode (一种类型为$A_3$的点)
令$\operatorname{char} k \ne 2$和$f = y^2 - x^4 - x^5$。这里$f_y = 2y$，所以$a = 0$，且$g = -x^4(1 + x)$的次数为$4$。原点是$A_3$型的点，即双结点。在$k[[x, y]]$中，方程分解为$(y - x^2\sqrt{1 + x})(y + x^2\sqrt{1 + x})$。这是两条具有相同切线的光滑分支，尽管$f$在$k[x, y]$中不可约。

对于次数为@ex:pcrv-hidden的多项式$f = (y - x^2)^2 + y^3$，我们得到$f_y = 2(y - x^2) + 3y^2$。零点为$a = x^2 - \frac{3}{2}x^4 + \cdots$。于是$g = (a - x^2)^2 + a^3 = x^6 + \cdots$，类型为$A_5$。
:::

在$\mathbb{R}$上，单位$e/w$可以为负，此时它没有平方根。因此，奇数$n$有两种实形式：$y^2 = x^{n + 1}$和$y^2 = -x^{n + 1}$。第二种形式有一个孤立的实点，如@fig:pcrv-real-node所示。

::: figure fig:pcrv-real-node {fig=g7-pcrv-real-node width=0.8}
$y^2 = x^3 + x^2$和$y^2 = x^3 - x^2$的节点。第二个的切线为$y = \pm ix$，实际图像中仅显示一个孤立点。在$\mathbb{C}$上，两个点的类型均为$A_1$。
:::

## 一种类型的程序

这个引理也是一个算法，如果我们对$x^N$取模。让$\tilde{a} \in (x)$在$x^j$意义下与$a$一致。由于$f_y(x, y) - f_y(x, a)$是常数项为$2c$的幂级数的$y - a$倍，因此级数$\tilde{a} - f_y(x, \tilde{a})/(2c)$在$x^{j + 1}$意义下与$a$一致。

::: algorithm alg:pcrv-double-type (二重点的类型)
*输入：* $f \in k[x, y]$，在原点处重数为$2$，$\operatorname{char} k \ne 2$，以及一个数$N \geq 3$。*输出：* 若$n + 1 < N$，则输出数$n$。否则输出$0$，其含义是$n + 1 \ge N$或某个重因子在原点处为零。

1. 如果$y^2$的系数是$0$，就把$x$换成$x + ty$，其中$t \in k$使得它与$0$不同。设$c$为这个系数。
2. 从$a = 0$开始，在所有$N$次计算中，每一轮都把$a$换成模$x^N$的$a - f_y(x, a)/(2c)$。
3. 计算$g = f(x, a)$模$x^N$的余式。若$g \ne 0$，返回$\operatorname{ord}(g) - 1$，否则返回$0$。
:::

```go file=examples/G7/curves/curves.go region=type
half := inverse(2*f.at(0, 2), p) // f has a term c y^2 with c != 0
fy := f.derivativeY(p)
a := make([]int, prec) // the power series a(x) modulo x^prec
for range prec {
    for i, c := range fy.series(a, p) { // the coefficients of f_y(x, a(x))
        a[i] = mod(a[i]-half*c, p)
    }
}
for i, c := range f.series(a, p) { // the coefficients of f(x, a(x))
    if c != 0 {
        return i - 1
    }
}
return 0
```

对于$\mathbb{F}_7$上的$f = (y - x^2)^2 + y^3$，该程序给出$a = x^2 + 2x^4 + \cdots$和类型$A_5$。这与手算一致，因为在$\mathbb{F}_7$中$-\frac{3}{2} = 2$。

::: check chk:pcrv-double
1. 求$y^2 = x^2y + x^3$和$y^2 = 2x^3y$（其中$\operatorname{char} k \ne 2$）在原点处的类型。
2. 为什么单位$u$在@def:pcrv-equivalent中对定理的证明有用？
3. 设$\operatorname{char} k = 2$。证明$xy = 0$上的原点与任何满足$n \ge 1$的曲线$y^2 = x^{n + 1}$上的原点都不形式等价。定理的证明中哪一步失效？
:::
