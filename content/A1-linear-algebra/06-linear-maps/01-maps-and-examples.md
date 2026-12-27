---
title: 线性映射
---

矩阵$A$将每个向量$\mathbf{x}$变成向量$A\mathbf{x}$，并且根据@prop:mulvec-linear，线性映射保持向量的线性组合。在@rem:every-linear-map中，我们看到了反过来的结论：每个从$\mathbb{R}^n$到$\mathbb{R}^m$且保持线性组合的映射都来自一个矩阵。第4章介绍了许多其他向量空间，例如多项式、矩阵和函数。这些空间之间保持向量加法和数乘的映射，正是本章的主题。

::: definition def:linear-map (线性映射)
设$V$和$W$为向量空间。从$V$到$W$的映射$T$是**线性映射**，如果
$$ T(\mathbf{u} + \mathbf{v}) = T\mathbf{u} + T\mathbf{v} \qquad \text{and} \qquad T(c\mathbf{v}) = c\,T\mathbf{v} $$
对所有向量$\mathbf{u}$、$\mathbf{v}$∈$V$和每个数$c$，有
:::

我们记作$T \colon V \to W$。$V$是$T$的定义域，$W$是它的目标空间。我们将$T\mathbf{v}$或$T(\mathbf{v})$记为$T$在$\mathbf{v}$处的值，也称它为$\mathbf{v}$在$T$下的像。从空间$V$到自身的线性映射称为$V$上的线性算子，或简称算子。有些书用“线性变换”代替“线性映射”。这两个名称意思相同。

两条规则说明，我们是先合并再应用$T$，还是先应用$T$再合并，结果都一样。还有三条规则由此推导出来。

::: proposition prop:linear-map-rules (线性映射的规则)
设$T \colon V \to W$为线性映射。则对$V$中的每个$\mathbf{v}$，有$T\mathbf{0} = \mathbf{0}$和$T(-\mathbf{v}) = -T\mathbf{v}$。对$V$中的向量$\mathbf{v}_1, \dots, \mathbf{v}_n$和数$c_1, \dots, c_n$，有
$$ T(c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n) = c_1\,T\mathbf{v}_1 + \dots + c_n\,T\mathbf{v}_n . $$ {#eq:linear-combination-map}
:::

::: proof
由@prop:scalar-rules，在$V$中代入$\mathbf{0} = 0\mathbf{0}$，得$T\mathbf{0} = T(0\mathbf{0}) = 0\,T\mathbf{0} = \mathbf{0}$，这里再次用到@prop:scalar-rules，结果在$W$中。同样，由$-\mathbf{v} = (-1)\mathbf{v}$得$T(-\mathbf{v}) = (-1)T\mathbf{v} = -T\mathbf{v}$。对于@eq:linear-combination-map，我们对$n$进行归纳。对于$n = 1$，这对应线性的第二条规则。对于$n > 1$，第一条规则把最后一项单独分出，得$T(\sum_{i<n} c_i\mathbf{v}_i + c_n\mathbf{v}_n) = T(\sum_{i<n} c_i\mathbf{v}_i) + T(c_n\mathbf{v}_n)$。归纳法把第一部分化为$\sum_{i<n} c_i\,T\mathbf{v}_i$，第二条规则把第二部分化为$c_n\,T\mathbf{v}_n$。
:::

因此，线性映射把每个线性组合变为各像的相同线性组合。本章所有内容都用到这一性质。检验$T\mathbf{0} = \mathbf{0}$也是快速判断某个映射不是线性的方法。

## 例题

线性映射遍布整个数学领域。本章将再次使用以下几种线性映射。

::: example ex:linear-map-examples (线性映射)
1. 每一个$m \times n$矩阵$A$给出了从$\mathbb{R}^n$到$\mathbb{R}^m$的线性映射$\mathbf{x} \mapsto A\mathbf{x}$，由@prop:mulvec-linear确定。我们用同一个字母$A$表示这个矩阵和这个映射。
2. 零映射把每个向量映射为$\mathbf{0}$。恒等映射$I \colon V \to V$把每个向量映射为自身。对于数$c$，映射$\mathbf{v} \mapsto c\mathbf{v}$也是线性的。
3. 求导映射$D \colon \mathcal{P}_n \to \mathcal{P}_n$，$Dp = p'$，是线性的，因为$(p + q)' = p' + q'$和$(cp)' = cp'$。例如$D(1 + 4x - x^3) = 4 - 3x^2$。
4. 从 0 开始的积分是映射$J \colon \mathcal{P}_n \to \mathcal{P}_{n+1}$，其定义为$(Jp)(x) = \int_0^x p(t)\,dt$。它是线性的，因为积分保持向量加法和数乘。例如$J(1 + 2x) = x + x^2$。
5. 固定一个数 $a$。在 $a$ 处的取值是映射 $\mathcal{P}_n \to \mathbb{R}$，$p \mapsto p(a)$。它是线性的，因为 $(p + q)(a) = p(a) + q(a)$ 和 $(cp)(a) = c\,p(a)$。
6. 转置$A \mapsto A^{\mathsf T}$是$\mathbb{R}^{m \times n}$到$\mathbb{R}^{n \times m}$的线性映射，迹$A \mapsto \operatorname{tr} A$，即方阵对角线元素之和，是$\mathbb{R}^{n \times n}$到$\mathbb{R}$的线性映射。
7. 在数列空间$(a_1, a_2, a_3, \dots)$上，左移$L(a_1, a_2, a_3, \dots) = (a_2, a_3, a_4, \dots)$和右移$R(a_1, a_2, a_3, \dots) = (0, a_1, a_2, \dots)$是线性映射。
:::

在每种情形中，验证方法都相同：两个规则左边的运算都是逐项（分量）进行的，因此保持向量加法和数乘。对导数和积分来说，这些规则就是微积分中的求导和法则与常数倍法则。线性代数给这些旧规则起了一个统一的名称。

## 非线性映射

大多数映射不是线性的。@fig:not-linear展示了两个不满足线性条件的平面映射。平移映射$\mathbf{v} \mapsto \mathbf{v} + \mathbf{t}$在$\mathbf{t} \ne \mathbf{0}$时移动原点，因此破坏$T\mathbf{0} = \mathbf{0}$。映射$(x, y) \mapsto (x, y + x^2/4)$保持原点不变，但把直线弯成抛物线。线性映射把直线$\mathbf{p} + t\mathbf{d}$变为点集$T\mathbf{p} + t\,T\mathbf{d}$，该点集是一条直线，或者在$T\mathbf{d} = \mathbf{0}$时是一个点。

::: figure fig:not-linear {fig=a1-not-linear width=0.95}
两个平面的映射图，都不是线性映射，每个图都是由正方形网格的像绘制而成。（a）平移$(1, 0.5)$保持了网格正方形，但移动了原点，由一个点标记。（b）映射$(x, y) \mapsto (x, y + x^2/4)$保持了原点，但将水平网格线弯曲成抛物线。
:::

::: example ex:not-linear (三个非线性的映射)
映射$f(x) = x^2$从$\mathbb{R}$到$\mathbb{R}$，不是线性的：$f(1 + 1) = 4$，但$f(1) + f(1) = 2$。映射$T(x, y) = (xy, x)$从$\mathbb{R}^2$到自身，不是线性的：$T(2(1, 1)) = (4, 2)$，但$2T(1, 1) = (2, 2)$。映射$p \mapsto p + 1$从$\mathcal{P}_2$到自身，不是线性的，因为它把零多项式变成$1$。
:::

::: pitfall pit:affine-not-linear
在学校里，如果一个函数$f(x) = mx + b$的图像是一条直线，则称其为线性函数。在线性代数中，只有当$b = 0$时才称为线性，因为$f(0) = b$。对于$b \ne 0$，它是一个[仿射映射]{.idx}：一个线性映射后接一个平移。@sec:graphics说明了如何用矩阵处理仿射映射。
:::

::: pitfall pit:one-rule-not-enough
@def:linear-map的两条规则缺一不可。映射$T(x, y) = (x^3 + y^3)^{1/3}$从$\mathbb{R}^2$到$\mathbb{R}$，其中使用实立方根，对每个$c$都满足$T(c\mathbf{v}) = c\,T\mathbf{v}$。但$T(1, 0) + T(0, 1) = 2$，而$T(1, 1) = 2^{1/3}$。因此它不是线性的。
:::

## 复合

如果$T \colon V \to W$且$S \colon W \to U$，可以先作用$T$，再作用$S$。结果是[复合]{.idx}映射$S \circ T \colon V \to U$，即$(S \circ T)\mathbf{v} = S(T\mathbf{v})$。我们通常用$ST$表示$S \circ T$。与矩阵一样，$ST$表示：先作用$T$，再作用$S$。

::: proposition prop:composition-linear (复合)
如果$T \colon V \to W$和$S \colon W \to U$都是线性映射，那么$S \circ T$也是线性映射。
:::

::: proof
对于$V$中的$\mathbf{u}$和$\mathbf{v}$，$S(T(\mathbf{u} + \mathbf{v})) = S(T\mathbf{u} + T\mathbf{v}) = S(T\mathbf{u}) + S(T\mathbf{v})$，这先用$T$的线性性，再用$S$的线性性。同理，$S(T(c\mathbf{v})) = S(c\,T\mathbf{v}) = c\,S(T\mathbf{v})$。
:::

对于矩阵的映射，@thm:product-composition说明$A \circ B$是矩阵$AB$的映射。对于其他空间，复合运算得到新的映射。在$\mathcal{P}_n$上，复合$DJ$是恒等映射，因为$\int_0^x p$的导数是$p$。反过来则不是：复合$JD$把$p$送到$p - p(0)$，并且$JD(1 + x) = x$。线性映射的复合满足结合律，因为任意映射的复合都满足结合律，但它不满足交换律。

线性映射也可以相加，也可以乘以数。对于$S, T \colon V \to W$，和$S + T$是映射$\mathbf{v} \mapsto S\mathbf{v} + T\mathbf{v}$，而$cT$是映射$\mathbf{v} \mapsto c\,T\mathbf{v}$。两者都是线性的。有了这些运算，从$V$到$W$的线性映射构成一个向量空间，记作$\mathcal{L}(V, W)$。它的零向量是零映射。@exr:space-of-maps求出了它的维数。

## 线性映射由基决定

线性映射是一个很大的对象：它在$V$的无穷多个向量上都有值。但@eq:linear-combination-map表明，只要知道少数几个向量上的值，就能确定所有其他向量的值。如果$\mathbf{v}_1, \dots, \mathbf{v}_n$张成$V$，那么每个$\mathbf{v}$都能写成线性组合$\sum c_i\mathbf{v}_i$，且$T\mathbf{v} = \sum c_i\,T\mathbf{v}_i$。对于一组基，我们也可以自由选择这些值。

::: proposition prop:map-from-basis (映射由基决定)
设$\mathbf{v}_1, \dots, \mathbf{v}_n$为$V$的一组基，$\mathbf{w}_1, \dots, \mathbf{w}_n$为$W$中的任意向量。存在唯一的线性映射$T \colon V \to W$，使得$T\mathbf{v}_i = \mathbf{w}_i$对$i = 1, \dots, n$成立。
:::

::: proof
由@prop:unique-combination，$V$中的每个$\mathbf{v}$都能唯一地写成$c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$，对应唯一一组数$c_i$。定义$T\mathbf{v} = c_1\mathbf{w}_1 + \dots + c_n\mathbf{w}_n$。那么$T\mathbf{v}_i = \mathbf{w}_i$，因为$\mathbf{v}_i$在第$i$个位置上的系数是 1，其他位置都是 0。如果$\mathbf{u} = \sum a_i\mathbf{v}_i$且$\mathbf{v} = \sum c_i\mathbf{v}_i$，那么$\mathbf{u} + \mathbf{v} = \sum (a_i + c_i)\mathbf{v}_i$，所以$T(\mathbf{u} + \mathbf{v}) = \sum (a_i + c_i)\mathbf{w}_i = T\mathbf{u} + T\mathbf{v}$。同理，$T(c\mathbf{v}) = c\,T\mathbf{v}$，所以$T$是线性的。如果$S$是第二个满足$S\mathbf{v}_i = \mathbf{w}_i$的线性映射，那么由@eq:linear-combination-map，对每个$\mathbf{v}$都有$S\mathbf{v} = \sum c_i\,S\mathbf{v}_i = \sum c_i\mathbf{w}_i = T\mathbf{v}$，所以$S = T$。
:::

两部分都需要基。如果$\mathbf{v}_i$不能张成$V$，那么在这些向量上的值无法确定$T$。如果它们线性相关，值就不能自由选取：若$\mathbf{v}_2 = 2\mathbf{v}_1$，线性映射必须满足$T\mathbf{v}_2 = 2\,T\mathbf{v}_1$。

::: example ex:map-from-basis (用基定义的映射)
在$\mathcal{P}_2$上，取基$1, x, x^2$，求满足$T1 = (1, 0)$、$Tx = (1, 1)$和$Tx^2 = (0, 2)$的线性映射$T \colon \mathcal{P}_2 \to \mathbb{R}^2$。由@prop:map-from-basis可知，这样的映射恰好有一个，且$T(a + bx + cx^2) = a(1, 0) + b(1, 1) + c(0, 2) = (a + b,\ b + 2c)$。例如，$T(3 - x + x^2) = (2, 1)$。
:::

本书的 Lean 库把线性映射定义为具有@def:linear-map中两个性质之一的函数，并证明这就是 Mathlib 中的`IsLinearMap`。Mathlib 使用类型`V →ₗ[K] W`，即带有线性性证明的映射，定义在任意域`K`上；本书从@sec:kernel-and-image开始使用这个类型。

::: lean def:linear-map
:::

::: check chk:linear-maps
1. 下列从$\mathbb{R}^2$到$\mathbb{R}^2$的映射中，哪些是线性的：$(x, y) \mapsto (y, x)$、$(x, y) \mapsto (x + 1, y)$、$(x, y) \mapsto (|x|, y)$、$(x, y) \mapsto (2x - y, 0)$？
2. 一个从$\mathbb{R}^2$到$\mathbb{R}^2$的线性映射$T$满足$T(1, 1) = (3, 1)$和$T(1, -1) = (1, -1)$。求$T(2, 0)$和$T(0, 1)$。
3. 证明$p \mapsto xp$是从$\mathcal{P}_2$到$\mathcal{P}_3$的线性映射。
:::
