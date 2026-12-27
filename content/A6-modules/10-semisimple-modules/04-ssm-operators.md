---
title: 半单算子
---

## 算子的模

设$V$是域$k$上的有限维向量空间，$A$是$V$上的一个算子。$V_A$是$k[x]$上的模，其中$x \cdot v = Av$（@def:canf-module-of-operator）。它的子模就是$A$-不变子空间（@prop:canf-submodules-invariant）。所以由@thm:ssm-equivalent，$V_A$是半单的当且仅当每个不变子空间都有不变补空间。A2称这样的算子为半单，并用最小多项式（@def:minp-semisimple）来定义它。这两个定义是一致的。

::: theorem thm:ssm-operator (半单算子)
设$A$是有限维空间$V \neq 0$上的算子，该空间定义在域$k$上，其最小多项式为$m_A$。则$V_A$是半单$k[x]$-模，当且仅当$m_A$是若干互异的首一不可约多项式的乘积。
:::

::: proof
由@thm:snf-elementary，$V_A \cong \bigoplus_{j} k[x]/(p_j^{e_j})$，其中每个$p_j$是首一不可约多项式，且$e_j \geq 1$。多项式$m_A$生成$V_A$（@prop:canf-annihilator-minpoly）的零化子，因此它是最后一个不变因子。由@thm:snf-elementary的第2部分可知，$p$在其中的指数是使$p_j = p$成立的最大$e_j$。因此$m_A$是互异不可约多项式的乘积，当且仅当每个$e_j = 1$。

若每个$e_j = 1$，则$V_A$是简单模$k[x]/(p_j)$的直和，因此是半单的。设某个$e = e_j \geq 2$，满足$p = p_j$。子模$U = k[x]/(p^e)$是$V_A$的子模。由@thm:modh-isomorphism-theorems的对应关系，它的子模是$(p^i)/(p^e)$满足$0 \leq i \leq e$的那些子模，它们构成一条链。其中唯一的简单模是$(p^{e-1})/(p^e)$，但它不是整个$U$。所以由@prop:ssm-sub-quotient，$U$不是半单的，$V_A$也不是。
:::

::: lean thm:ssm-operator
:::

在$\mathbb{C}$上，每个不可约多项式的次数为$1$。因此，$V_A$是半单的，当且仅当$A$可对角化（@prop:canf-diagonalizable）。在$\mathbb{R}$上，旋转直角的变换有$m_A = x^2 + 1$，因此它是半单的，但它没有特征向量。

::: example ex:ssm-jordan (对角矩阵与若尔当块)
设$D = \operatorname{diag}(2, 3)$，$J = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}$，两者都在$\mathbb{Q}$上。$D$的不变子空间是$0$、两条坐标轴和$\mathbb{Q}^2$，两条坐标轴互为补子空间。因此$V_D \cong \mathbb{Q}[x]/(x - 2) \oplus \mathbb{Q}[x]/(x - 3)$是半单的。对于$J$，一条直线$\mathbb{Q}v$不变，当且仅当$v$是特征向量，而$J$的特征向量位于第一条坐标轴上。因此$J$的不变子空间是$0$、$\mathbb{Q}e_1$和$\mathbb{Q}^2$，且$\mathbb{Q}e_1$没有不变补子空间。这里$V_J \cong \mathbb{Q}[x]/((x - 2)^2)$，$m_J = (x - 2)^2$（@fig:ssm-operators）。
:::

::: figure fig:ssm-operators {fig=a6-ssm-operators width=0.95}
左图：$D = \operatorname{diag}(2, 3)$把单位正方形中的每个点映到矩形中的一个点，两条不变直线（即坐标轴）用强调色标出。它们互为补子空间。右图：乔丹块$J$把正方形剪切变形。它唯一的不变直线是第一条坐标轴；经过$0$的其他直线都会移动，所以第一条坐标轴没有不变补子空间。
:::

## 精确算术的测试

这个证明给出一个无需因式分解的判别法。我们在$\mathbb{Q}$上计算。非常数多项式$p$的导数$p' \neq 0$次数更低，所以不可约多项式$p$满足$\gcd(p, p') = 1$。把$m = p_1^{e_1} \cdots p_r^{e_r}$写成互异的首一不可约多项式$p_i$的乘积。由乘积法则可得
$$ m' = \sum_{i=1}^r e_i p_i' \, p_i^{e_i - 1} \prod_{j \neq i} p_j^{e_j} . $$ {#eq:ssm-derivative}
这里$p_i^{e_i - 1}$整除每一项。第$i$项不能被$p_i^{e_i}$整除，因为$e_i \neq 0$出现在$\mathbb{Q}$和$p_i \nmid p_i'$中，而其他各项均可被整除。所以$\gcd(m, m') = p_1^{e_1 - 1} \cdots p_r^{e_r - 1}$，且$m / \gcd(m, m') = p_1 \cdots p_r$是$m$的无平方因子部分。这是A2的@prop:minp-squarefree，额外提供了无平方因子部分。

::: algorithm alg:ssm-test (测试一个算子的半单性)
输入：$\mathbb{Q}$上的$n \times n$矩阵$A$，其中$n \geq 1$。输出：$m_A$、它的无平方因子部分$r$，以及$V_A$是否半单。

1. $m \gets$最后一个不变因子为 $A$，即 $m_A$
2. $g \gets \gcd(m, m')$，通过欧几里得算法化为首一多项式
3. $r \gets m / g$
4. 返回 $m$、$r$，以及是否 $g = 1$
:::

::: lean alg:ssm-test
:::

不变因子来自$xI - A$在$\mathbb{Q}[x]$上的史密斯标准形，该标准形给出$V_A$的表示（@thm:canf-presentation）。`examples/A6/semisimple`中的函数`Test`按此算法计算，用到了 A4 中软件包`canonical`的不变因子：

```go file=examples/A6/semisimple/semisimple.go region=test
m = Monic(ds[len(ds)-1]) // the minimal polynomial is the last invariant factor
g := GCD(m, Deriv(m))
r, _ = qx.DivMod(m, g)
return m, r, g.Deg() == 0
```

对于$J$中的@ex:ssm-jordan，它给出$m = (x - 2)^2$、$g = x - 2$和$r = x - 2$，因此$V_J$不是半单的。对于$A = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$，它给出$m = x^2 + 1$和$g = 1$。对于块矩阵$\operatorname{diag}(J, 5)$，它给出$m = (x - 2)^2 (x - 5)$和$r = (x - 2)(x - 5)$。该软件包的检验检查这些情况。

::: pitfall pit:ssm-derivative-char-p (该测试需要特征 $0$ 或有限域)
@eq:ssm-derivative之后的论证用到了$e_i \neq 0$和$p_i' \neq 0$，这两者在特征为$p$时都可能不成立。设$K = \mathbb{F}_p(t)$，$m = x^p - t$。这个多项式在$K$上不可约，因此$m$的伴随矩阵$A$给出一个简单模$V_A \cong K[x]/(m)$。但$m' = p x^{p-1} = 0$，所以$\gcd(m, m') = m$，而在$K$上运行@alg:ssm-test的判别法，会判定$V_A$不是半单的。在有限域上，每个不可约$p_i$都满足$p_i' \neq 0$。此时$g = 1$当且仅当$m$没有平方因子，因此判别法的结论是正确的。当$\operatorname{char} k$整除某个$e_i$时，$r$这一部分可能出错。
:::

在$\mathbb{R}$上，不可约多项式次数为$1$或$2$。一个次数为$2$的实系数多项式，其根为$a \pm bi$、$b \neq 0$，给出简单模$\mathbb{R}[x]/((x - a)^2 + b^2)$。在基$1, (x - a)/b$下，算子$x$的矩阵为$\begin{bmatrix} a & -b \\ b & a \end{bmatrix}$，是先旋转后缩放。因此，一个实算子是半单的，当且仅当它与一个块对角矩阵相似，该矩阵包含块$(c)$以及这种形式的块。

::: check chk:ssm-operators
1. $V_A$在$A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$上关于$\mathbb{Q}$是否是半单的？
2. 设$N \neq 0$为幂零元。证明$V_N$不是半单的。
3. 设$A$是实矩阵，且满足$A^2 = -I$。$V_A$在$\mathbb{R}$上是否为半单矩阵？
:::
