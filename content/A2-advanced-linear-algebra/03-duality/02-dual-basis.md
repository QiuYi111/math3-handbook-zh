---
title: 对偶基
---

一个基$V$给出坐标，每个坐标是一个函数。当$V$是有限维时，这些坐标函数构成$V^{*}$的一个基。本节证明这一点，并计算$F^n$的一个基的对偶基。

## 坐标是泛函

设$b_1, \dots, b_n$是$V$的一组基。$V$中每个$v$都可唯一地写成$v = c_1 b_1 + \dots + c_n b_n$，其中系数的列表就是它的坐标。映射$v \mapsto c_i$是线性的，因为$u + v$的坐标等于对应坐标之和。它把$b_i$映为 1，把其他$b_j$映为 0。

::: definition def:dual-basis (对偶基)
设$b_1, \dots, b_n$是$V$的一组基。**对偶基**是线性泛函$\varphi_1, \dots, \varphi_n$构成的列表，它们满足
$$ \varphi_i(b_j) = \delta_{ij} = \begin{cases} 1 & \text{if } i = j , \\ 0 & \text{if } i \neq j . \end{cases} $$ {#eq:dual-delta}
:::

::: lean def:dual-basis
:::

由@thm:fld-free-on-basis可知，恰好存在一个线性映射$\varphi_i \colon V \to F$，它在基上的取值如上，因此这个定义是合理的。泛函$\varphi_i$是第$i$个坐标：$\varphi_i(v) = c_i$。符号$\delta_{ij}$是克罗内克δ。

::: theorem thm:dual-basis (对偶基是一个基)
设$b_1, \dots, b_n$为$V$的一个基，其对偶基为$\varphi_1, \dots, \varphi_n$。则$\varphi_1, \dots, \varphi_n$是$V^{*}$的一个基，对每个$\varphi$∈$V^{*}$及每个$v$∈$V$
$$ \varphi = \sum_{i=1}^{n} \varphi(b_i) \, \varphi_i , \qquad v = \sum_{i=1}^{n} \varphi_i(v) \, b_i . $$ {#eq:dual-expansions}
特别地，$\dim V^{*} = \dim V$。
:::

::: proof
第二个公式说明，$\varphi_i(v)$是$v$的第$i$个坐标，这一点我们在上面已经看到。对于第一个公式，两边都是线性映射$V \to F$，而在$b_j$上，右边给出$\sum_i \varphi(b_i) \delta_{ij} = \varphi(b_j)$。两个线性映射在基上取值相同，就彼此相等（@thm:fld-free-on-basis）。因此$\varphi_i$张成$V^{*}$。它们线性无关：若$\sum_i a_i \varphi_i = 0$，把两边都作用于$b_j$，得到$a_j = 0$。
:::

::: lean thm:dual-basis
:::

@eq:dual-expansions的第一个公式说明，对偶基中一个泛函的坐标就是它在基上的取值。两个公式互为镜像。

## F^n 的对偶基

设$b_1, \dots, b_n$是$F^n$的一组基，设$B$是以$b_1, \dots, b_n$为列的矩阵。它是可逆的。由@ex:dual-rows，每个泛函$\varphi_i$可写成一行的形式。条件@eq:dual-delta说明，第$i$行乘以$B$的第$j$列等于$\delta_{ij}$。把这些行$\varphi_1, \dots, \varphi_n$排成矩阵$\Phi$。于是这些条件就是$\Phi B = I$，即$\Phi = B^{-1}$。

::: algorithm alg:dual-basis (Fⁿ的一组基的对偶基)
1. 构成$n \times 2n$矩阵$[B \mid I]$，其中$B$的列是$b_1, \dots, b_n$
2. 用@alg:fld-rref把它化为简化行阶梯形
3. 如果左块不是$I$，停止：$b_j$不是一组基
4. 右块是 $B^{-1}$；返回其行 $\varphi_1, \dots, \varphi_n$
:::

```go file=examples/A2/dual/dual.go region=dualbasis
m := make([][]E, n) // the n by 2n matrix [B | I]
for i := 0; i < n; i++ {
    m[i] = make([]E, 2*n)
    for j := 0; j < n; j++ {
        m[i][j] = b[j][i] // column j of B is the vector b_j
        m[i][n+j] = f.Zero()
    }
    m[i][n+i] = f.One()
}
r, piv := field.RREF(f, m)
if len(piv) < n || piv[n-1] != n-1 {
    return nil, ErrNotBasis // B is singular
}
phi := make([][]E, n) // r is [I | B^-1]; row i of B^-1 is phi_i
for i := 0; i < n; i++ {
    phi[i] = r[i][n:]
}
```

该程序适用于第一章中的任意域。其测试对随机选取的$\mathbb{F}_7^4$和$\mathbb{Q}^3$的基进行$\varphi_i(b_j) = \delta_{ij}$检验。其代价相当于一次行简化，约需$n^3$次运算。

::: example ex:dual-skew (平面的一个斜基)
取$\mathbb{R}^2$中的$b_1 = (2, 1)$和$b_2 = (1, 1)$。然后
$$ B = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}, \qquad B^{-1} = \begin{pmatrix} 1 & -1 \\ -1 & 2 \end{pmatrix}, $$
所以 $\varphi_1(x, y) = x - y$ 和 $\varphi_2(x, y) = -x + 2y$。验证：$\varphi_1(b_1) = 1$、$\varphi_1(b_2) = 0$、$\varphi_2(b_1) = 0$、$\varphi_2(b_2) = 1$。向量 $v = (3, 1)$ 的坐标是 $\varphi_1(v) = 2$ 和 $\varphi_2(v) = -1$，确实满足 $2 b_1 - b_2 = (3, 1)$。
:::

@fig:dual-basis-skew画出了这个例子。等值线$\varphi_1 = 0$是过$b_2$的直线，直线$\varphi_1 = 1$经过$b_1$的端点。所以$\varphi_1$度量向量沿$b_1$方向延伸多远，并沿$b_2$的方向来计数。

::: figure fig:dual-basis-skew {fig=a2-dual-basis-skew width=1}
$b_1 = (2, 1)$, $b_2 = (1, 1)$的对偶基。(a) $\varphi_1 = x - y$的等值线与$b_2$平行；直线$\varphi_1 = 0$经过$b_2$，直线$\varphi_1 = 1$经过$b_1$的终点。(b) $\varphi_2 = -x + 2y$的等值线与$b_1$平行，两者的角色对调。
:::

::: pitfall pit:dual-depends-on-all (泛函$\varphi_1$依赖于整个基)
人们很自然地认为$\varphi_1$由$b_1$决定。其实不是。保持$b_1 = (2, 1)$与@ex:dual-skew不变，把$b_2$换成$(0, 1)$。新的逆矩阵给出的是$\varphi_1(x, y) = x/2$，而不是$x - y$。泛函$\varphi_1$的等值线平行于$b_2$，所以当$b_2$转动时，这些等值线也随之转动。没有基的其余部分，就谈不上“与向量$b_1$对偶的泛函”。
:::

## 矩阵与迹

空间$F^{n \times n}$以矩阵单位$E_{ij}$为基，其中位置$(i, j)$处为1，其余位置为0。由@thm:dual-basis，对偶基由取元素泛函$X \mapsto x_{ij}$组成。因此，$F^{n \times n}$上的每个泛函都是$f(X) = \sum_{i, j} f(E_{ij}) \, x_{ij}$。乘积法则$E_{ij} E_{kl} = \delta_{jk} E_{il}$就确定了迹。

::: proposition prop:dual-trace-unique (迹是唯一满足 f(XY) = f(YX) 的泛函) {lean="none: Mathlib has the trace, but not this property that fixes it up to a scalar; the proof is a computation with the matrix units"}
设$f$是$F^{n \times n}$上的泛函，对所有矩阵$X$和$Y$都有$f(XY) = f(YX)$。则对某个标量$c$，有$f = c \operatorname{tr}$。
:::

::: proof
设 $i \neq j$。则 $E_{ij} = E_{ii} E_{ij}$，而 $E_{ij} E_{ii} = 0$，因此 $f(E_{ij}) = f(E_{ij} E_{ii}) = f(0) = 0$。接下来，$E_{ij} E_{ji} = E_{ii}$ 和 $E_{ji} E_{ij} = E_{jj}$，所以 $f(E_{ii}) = f(E_{jj})$。称这个公共值为 $c$。则 $f(X) = \sum_{i, j} f(E_{ij}) x_{ij} = c \sum_i x_{ii} = c \operatorname{tr} X$。
:::

迹满足$\operatorname{tr}(XY) = \operatorname{tr}(YX)$，因此该命题说明，除相差一个倍数外，它是唯一满足这个法则的泛函。这是迹经常出现的原因之一：它只能是这样。

## 无限维

在@thm:dual-basis中，基是有限的，证明在@eq:dual-expansions的第一个公式里用到了这一点，因为那里是一个有限和。没有这个条件，定理就不成立。

::: example ex:dual-polys-not-basis (系数泛函不张成整个对偶空间)
设$V = F[x]$以$1, x, x^2, \dots$为基，设$\varphi_k$是读出$x^k$系数的泛函。这些$\varphi_k$满足@eq:dual-delta，并且线性无关。它们不张成$V^{*}$。泛函$\operatorname{ev}_1(p) = p(1)$是所有系数之和，它不是有限线性组合$\sum_{k \leq N} a_k \varphi_k$：这样的组合在$x^{N+1}$上取值为0，而$\operatorname{ev}_1(x^{N+1}) = 1$。
:::

所以在无限维情形下，坐标泛函线性无关，但$V^{*}$比它们的张成空间更大。作用在$F[x]$上的泛函在基$x^k$上的取值可以任意，因此它可以取任何值$\varphi(x^k)$，其中有无穷多个非零。一道难度4的练习说明，$V^{*}$的维数甚至大于$V$。

::: check chk:dual-basis
1. 求$b_1 = (1, 0)$、$b_2 = (1, 1)$在$\mathbb{R}^2$中的对偶基。
2. 用这个对偶基，求$v = (5, 3)$的坐标。
3. 设$\varphi_1, \varphi_2, \varphi_3$是$V$的一个基的对偶基。用$\varphi(b_1) = 2$、$\varphi(b_2) = 0$、$\varphi(b_3) = -1$在对偶基中表示函数$\varphi$。
:::
