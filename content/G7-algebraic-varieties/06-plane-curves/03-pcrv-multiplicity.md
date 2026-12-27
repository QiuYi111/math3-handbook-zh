---
title: 重数与切线
---

## 最低部分

曲线$y^2 = x^3 - 3x + 2$经过点$(1, 0)$。我们将该点移至原点。利用$f = y^2 - x^3 + 3x - 2$得到
$$ f(1 + x, y) = y^2 - (1 + x)^3 + 3(1 + x) - 2 = y^2 - 3x^2 - x^3 . $$
最低次项是$y^2 - 3x^2$。所以如果$\operatorname{char} k \ne 2, 3$，我们预计有两条切线，斜率为$\pm\sqrt{3}$。

::: definition def:pcrv-multiplicity (重数与切线)
设$f \in k[x, y]$非零且$p = (a, b) \in \mathbb{A}^2$。按次数对$f(a + x, b + y)$的项进行排序：
$$ f(a + x, b + y) = f_m(x, y) + f_{m + 1}(x, y) + \cdots , \qquad f_m \ne 0 , $$
其中$f_j$是$0$或次数为$j$的形式。数$m_p(f) = m$是曲线$f = 0$上点$p$的**乘数**，而$f_m$是$f$在$p$处的*最低部分*。若$m \ge 1$，则$f_m$是$m$个一次形式的乘积，即$\ell_1, \dots, \ell_m$。每条直线$\ell_i(x - a, y - b) = 0$都是曲线$f = 0$在$p$处的**切线**。定义这条直线的$\ell_i$的个数是该切线的*乘数*。

设$F$是$k[x, y, z]$和$p \in \mathbb{P}^2$中的一个非零形式。则$m_p(F)$以及$F$在$p$处的切线，是$F$在一个包含$p$的仿射部分的去齐次化后的结果。
:::

::: lean def:pcrv-multiplicity
:::

$f_m$的因式分解存在，因为@prop:pvar-line-hypersurface是代数闭域（$k$）。该定义对每一个非零$f$都成立，也包含重因式。我们有$m_p(f) = 0$当且仅当$f(p) \ne 0$。第二部分需要证明，因为$p$位于多个仿射部分之中（@prop:pcrv-invariant）。

具有一组$m_p(F) = 1$、$2$、$3$的点称为*单点*、*双点*、*三点*。单点有一条切线。

::: definition def:pcrv-ordinary (普通多重点)
设$m \ge 2$。若$F$在$p$处有$m$条不同的切线，则称满足$m_p(F) = m$的点$p$为$F$的**普通多重交点**。普通二重点也称为*结点*。
:::

::: lean def:pcrv-ordinary
:::

::: example ex:pcrv-lemniscate (双纽线)
设$\operatorname{char} k \ne 2$，且设$f = (x^2 + y^2)^2 - x^2 + y^2$。原点处的最低次部分是$y^2 - x^2 = (y - x)(y + x)$。因此原点是一个结点，其切线为$y = x$和$y = -x$。

在$F = (x^2 + y^2)^2 - x^2z^2 + y^2z^2$的直线$z = 0$上，有$x^2 + y^2 = 0$。在仿射部分$x = 1$中，令$y = i + u$，其中$i^2 = -1$。于是有$1 + y^2 = 2iu + u^2$，最低次部分是$-4u^2 - 2z^2$。因此$[1 : i : 0]$也是一个结点，同理$[1 : -i : 0]$也是。实图像显示了三个结点中的一个。
:::

::: example ex:pcrv-trefoil (三条切线)
设$\operatorname{char} k \ne 2, 3$，且设$f = (x^2 + y^2)^2 + 3x^2y - y^3$。原点处的最低次部分是
$$ 3x^2y - y^3 = y\,(\sqrt{3}\,x - y)(\sqrt{3}\,x + y) . $$
原点是一个普通三重点，其切线为$y = 0$、$y = \sqrt{3}\,x$和$y = -\sqrt{3}\,x$（@fig:pcrv-trefoil）。
:::

::: figure fig:pcrv-trefoil {fig=g7-pcrv-trefoil width=0.55}
曲线$(x^2 + y^2)^2 + 3x^2y = y^3$及其在三重点处的三条切线。
:::

## 与坐标的选取无关

::: proposition prop:pcrv-invariant (重数与坐标无关) {lean="none: the Lean files state the multiplicity in one affine piece, but the independence of the piece and of the coordinates needs the multiplicity under linear changes of variables, which Mathlib does not have"}
设$F \in S$为非零形式，且$p \in \mathbb{P}^2$。

1. $m_p(F)$的数值，以及$p$处的切线及其重数，都不依赖于所选的、用于计算它们的仿射部分。
2. 设$T$是$\mathbb{P}^2$的坐标变换，由矩阵$A$给出。则$m_p(F \circ A) = m_{T(p)}(F)$，且$T$把$F \circ A$在$p$处的切线映到$F$在$T(p)$处的切线，并保持重数。
3. 设$f \in k[x, y]$非零，其在原点处的最低部分为$f_m$。设$X, Y \in k[[x, y]]$是没有常数项的幂级数，其线性部分$X_1, Y_1$线性无关。则幂级数$f(X, Y)$的最低部分是$f_m(X_1, Y_1)$。特别地，$f(X, Y)$的阶为$m$。
:::

::: proof
我们在此证明前两部分，第三部分留待@exr:pcrv-invariant。

设$p = [a]$，其中$a \in k^3$。我们把过$0$、且满足$a \notin W$的平面$W \subset k^3$以及$W$的一个基一起用来描述一个仿射部分，这个仿射部分所采用的坐标以$p$为原点。向量$w \in W$表示点$[a + w]$。去齐次化是定义在$W$上的多项式函数$w \mapsto F(a + w)$。设$f_m$为其最低次部分。

$p$的另一个向量是$\mu a$，其中$\mu \ne 0$。设$d$为$F$的次数。则$F(\mu a + w) = \mu^d F(a + \mu^{-1}w)$，因此最低次部分$f_m$只乘以常数$\mu^{d - m}$。重数和切线都不变，所以我们可以对所有仿射部分都用同一个$a$。

取另一个过$a \notin W'$的平面$W'$。因为$k^3 = W \oplus ka$，所以每个$w' \in W'$都可以写成$w' = \varphi(w') + \lambda(w')a$，其中$\varphi : W' \to W$和$\lambda : W' \to k$是线性映射。映射$\varphi$是单射，因为$a \notin W'$，所以它是同构。于是有$F(a + w) = \sum_{j = m}^{d} f_j(w)$，并且
$$ F(a + w') = F\bigl((1 + \lambda(w'))a + \varphi(w')\bigr) = \sum_{j = m}^{d} (1 + \lambda(w'))^{d - j} f_j(\varphi(w')) . $$ {#eq:pcrv-two-charts}
最后一步用到$F(sa + w) = \sum_j s^{d - j} f_j(w)$，它成立，因为$F$是次数为$d$的形式。@eq:pcrv-two-charts右端最低次的项是$f_m(\varphi(w'))$，它不是$0$。所以两个仿射部分中重数都是$m$。$f_m \circ \varphi$的零点$w'$位于过$a$和$w'$的切线上。在$k^3$中，向量$a$和$\varphi(w')$张成与$a$和$w'$相同的平面。所以切线相同，且重数也相同。

对于第二部分，$w \mapsto F(Aa + Aw)$是$F$在平面$AW$上关于$T(p) = [Aa]$的函数。在$A$把$W$带到$AW$的坐标下，它与$F \circ A$在$W$上关于$p$的函数是同一个多项式。
:::

局部环给出了重数与坐标无关的第二种证明。

::: proposition prop:pcrv-local-ring (局部环的重数）{lean="none: Mathlib 没有局部环的希尔伯特-萨缪尔重数，因此环 A 的重数 e(A) has no statement there"}
设$f \in k[x, y]$非零，且$f(p) = 0$。则$m_p(f)$是局部环$A = \mathcal{O}_{\mathbb{A}^2, p}/(f)$的重数$e(A)$。若$f$没有重因式，则$A$是簇$V(f)$在$p$处的局部环。
:::

::: proof
把$p$移到原点。由@prop:mrat-local-ring，$\mathcal{O}_{\mathbb{A}^2, p}$就是$R = k[x, y]_{(x, y)}$，而第一个断言在二元情形下成立（@prop:hsam-plane-curve）。若$f$没有重因式，则$I(V(f)) = (f)$，从而$k[V(f)] = k[x, y]/(f)$，并且在点处局部化即得$R/(f)$。
:::

由@lem:hsam-lowest-form，$A$的关联分次环是$k[x, y]/(f_m)$。因此局部环也能确定切线。

::: proposition prop:pcrv-simple (简单点与光滑点) {lean="none: Mathlib has no local ring of a plane curve at a point and no components through a point, so the equivalence of the three conditions has no statement there"}
设$F$是次数为$d$的曲线，且$p \in V(F)$。下列条件等价。

1. $m_p(F) = 1$.
2. $\partial F/\partial x$、$\partial F/\partial y$、$\partial F/\partial z$不全在$p$处为零。
3. $p$只位于一个分支上，该分支不重复，并且$p$是簇$V(F)$的光滑点。
:::

::: proof
我们可以假设$p = [a : b : 1]$。设$f = F(x, y, 1)$。函数$f$在$p$处的线性部分，其系数是在$(a, b)$处取值的$\partial f/\partial x$和$\partial f/\partial y$。它们分别是$\partial F/\partial x$和$\partial F/\partial y$在$(a, b, 1)$处的值。若两者都为$0$，则由欧拉恒等式$x\,\partial F/\partial x + y\,\partial F/\partial y + z\,\partial F/\partial z = dF$和$F(p) = 0$可得$\partial F/\partial z = 0$在$p$处成立。所以 1 和 2 等价。

重数相加，$m_p(GH) = m_p(G) + m_p(H)$，因为最低次部分的乘积不为$0$（@exr:pcrv-product）。所以条件 1 成立，当且仅当只有一个不可约因子$F_i$在$p$处的重数为$1$，其指数为$1$，且没有其他因子在$p$处为零。这时，在$p$附近，簇$V(F)$就是$V(F_i)$，其理想由$F_i$生成。根据@def:tspc-smooth，因为$\dim V(F_i) = 1$，它在$p$处光滑，当且仅当$F_i$的线性部分不为$0$。
:::

若$m_p(F) = 1$，则称$p$是曲线$F$的*光滑点*；若$m_p(F) \ge 2$，则称为*奇点*。若曲线上所有点都是光滑点，则称这条曲线是*光滑的*。所以，重复分支上的所有点都是奇点。在光滑点处，切线就是$V(F)$的射影切空间（@def:tspc-projective）。

## 一个算法

::: algorithm alg:pcrv-multiplicity (重数与最低次部分)
*输入：* 非零$f \in k[x, y]$的系数和一点$(a, b)$。*输出：* 重数$m$和最低次部分$f_m$。

1. 计算$f(a + x, b + y)$的系数。
2. 对$m = 0, 1, 2, \dots$，看$x^iy^{m - i}$的系数，其中$0 \le i \le m$。找到第一个$m$，使得其中有一个系数不为$0$，然后停止。
:::

```go file=examples/G7/curves/curves.go region=multiplicity
g := f.Shift(a, b, p) // f(a + x, b + y)
for m := 0; ; m++ {
    low := make([]int, m+1) // low[i] is the coefficient of x^i y^(m-i)
    found := false
    for i := range low {
        low[i] = g.at(i, m-i)
        found = found || low[i] != 0
    }
    if found {
        return m, low
    }
}
```

该算法在$\mathbb{F}_p$上运行。对定义在$\mathbb{F}_{11}$上的曲线@ex:pcrv-trefoil，它返回$m = 3$以及$3x^2y - y^3$的系数。这里$5^2 = 3$，所以切线的斜率是$0$、$5$和$6$。

::: check chk:pcrv-multiplicity
1. 求$x^2y^2 + x^3 - xy^2$在原点处的重数和切线，其中$\operatorname{char} k \ne 2$。原点是普通三重点吗？
2. 直线$L$上$p$处的$m_p(L^3)$是多少？曲线$L^3$在$p$处有哪些切线？
3. 证明：次数为$d$的曲线在每一点处都有$m_p(F) \le d$。什么时候有$m_p(F) = d$？
:::
