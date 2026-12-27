---
title: 商空间
---

$W$的陪集可以相加，并且可以乘以标量。本节说明这些运算不依赖于所选的代表元，因此陪集构成一个向量空间，并给出在该空间中进行运算的方法。

## 陪集上的运算

定义
$$ (u + W) + (v + W) = (u + v) + W , \qquad c(v + W) = cv + W . $$ {#eq:quo-operations}
右边使用代表元$u$和$v$。一个陪集有许多代表元，因此我们必须检查另一种选择是否得到相同结果。

::: proposition prop:quo-well-defined (这些运算是良定义的。)
若$u + W = u' + W$和$v + W = v' + W$，则$(u + v) + W = (u' + v') + W$和$cu + W = cu' + W$对每个标量$c$成立。
:::

::: proof
由@prop:quo-coset-equal，$u - u'$ 和 $v - v'$ 属于$W$。于是因$W$对加法封闭，$(u + v) - (u' + v') = (u - u') + (v - v')$ 属于$W$；又因$W$对数乘封闭，$cu - cu' = c(u - u')$ 属于$W$。再由@prop:quo-coset-equal，这两个陪集相等。
:::

::: lean prop:quo-well-defined
:::

@fig:quo-coset-sum展示了平面内一条直线$W$的证明。两种代表选择对应两个不同的向量$u + v$和$u' + v'$，但这两个向量都位于同一条平行线上。

::: figure fig:quo-coset-sum {fig=a2-quo-coset-sum width=0.8}
把由$(1, 1)$张成的直线$W$的两个陪集$u + W$和$v + W$相加。代表元$u$、$v$与$u'$、$v'$得到不同的和，但$u + v$和$u' + v'$位于同一个陪集$(u + v) + W$中。
:::

::: definition def:quo-quotient-space (商空间)
$W$在$V$中的陪集集合，配备运算@eq:quo-operations，构成**商空间**$V/W$，读作“$V$模$W$”。
:::

::: lean def:quo-quotient-space
:::

向量空间的八条规则（@def:vector-space）在$V/W$中成立，因为它们在$V$中成立：每个关于陪集的规则，对代表元而言也是相同的规则。$V/W$的零元是陪集$0 + W = W$，$v + W$的负元是$-v + W$。注意，$v + W$是$V/W$的零元，当且仅当$v$属于$W$。

::: definition def:quo-quotient-map (商映射)
**商映射** $q \colon V \to V/W$将 $v$映射到 $v + W$。
:::

::: lean def:quo-quotient-map
:::

由@eq:quo-operations、$q(u + v) = q(u) + q(v)$和$q(cv) = c\,q(v)$可知，$q$是线性的。它是满射的，因为每个陪集$v + W$都是$q(v)$，其核为$W$。它是F1（@def:quotient-set）在关系$u - v \in W$下的商映射，现为一个线性映射。

## 商空间的一个基

::: theorem thm:quo-dimension (商空间的维数)
设$(w_j)_{j \in J}$为$W$的一个基，将其扩充为$V$的一个基$(w_j)_{j \in J} \cup (v_k)_{k \in K}$。则陪集$(v_k + W)_{k \in K}$构成$V/W$的一个基。特别地，若$V$是有限维的，
$$ \dim V/W = \dim V - \dim W . $$ {#eq:quo-dimension}
:::

::: proof
该扩张由@thm:fld-basis-exists给出。陪集张成：每个$v$是$\sum a_j w_j + \sum b_k v_k$，且$q$是线性的，并在每个$w_j$上为零，因此$v + W = \sum b_k (v_k + W)$。它们是线性无关的：若$\sum b_k (v_k + W) = 0$，则$\sum b_k v_k$属于$W$，所以等于某个$\sum a_j w_j$。于是$\sum b_k v_k - \sum a_j w_j = 0$是$V$基的线性组合，所有$b_k$均为0。不同的$k$对应不同的陪集，因为$v_k - v_l$不在$W$中（对$k \neq l$成立）。
:::

::: lean thm:quo-dimension
:::

对于$\mathbb{R}^3$中的平面$W$，把$W$的基$w_1$、$w_2$扩充一个不在平面内的向量$v_1$。于是$\mathbb{R}^3/W$是一条直线，基为$v_1 + W$，而每个平行平面都形如$t v_1 + W$，其中$t$唯一。

## 在 Fⁿ / W 中的计算

要在$F^n/W$中计算，需要给每个陪集起一个名字。设$W$为矩阵的行空间，把矩阵化为简化行阶梯形（@alg:fld-rref）。其非零行$r_1, \dots, r_k$构成$W$的一个基；行$r_i$在其主元列$p_i$上是 1，其余各行在该列上都是 0。从$v$中减去$v_{p_i} r_i$后，$p_i$处的元素变为 0，其他主元元素保持不变。

::: algorithm alg:quo-normal-form (模一个子空间的正规形)
1. 把$W$的一个生成组化为简化行阶梯形，非零行为$r_1, \dots, r_k$，主元列为$p_1, \dots, p_k$
2. 置$u = v$
3. 对于$i = 1, \dots, k$
4. | 将$u$替换为$u - u_{p_i} r_i$
5. 返回$u$，即$v$的正规形
:::

```go file=examples/A2/quotient/quotient.go region=normal
for i, col := range w.Pivots {
    if f.IsZero(u[col]) {
        continue
    }
    c := f.Neg(u[col]) // subtract u[col] times basis row i
    for j := range u {
        u[j] = f.Add(u[j], f.Mul(c, w.Basis[i][j]))
    }
}
```

::: proposition prop:quo-normal-form (正规形) {lean="none: the normal form uses the pivot columns of a basis of W in reduced row echelon form, which Mathlib does not have"}
$v$的正规形属于$v + W$，且在每个主元列上都是 0。两个向量$u$和$v$属于同一陪集，当且仅当它们的正规形相等。
:::

::: proof
该算法减去的是$W$中的向量，因此结果属于$v + W$。若$u$和$v$属于同一陪集，则它们的正规形$n_u$和$n_v$也属于同一陪集，于是$n_u - n_v$是$W$中形如$\sum c_i r_i$的向量，它在每个主元列上都是 0。它在第$p_i$列的元素是$c_i$，所以所有$c_i$都为 0，从而$n_u = n_v$。反过来，正规形相等可推出$u + W = n_u + W = n_v + W = v + W$。
:::

正规形的非主元分量是$v + W$在陪集基$e_j + W$下的坐标，其中$j$不是主元列。这正是由$r_1, \dots, r_k$通过添加这些$e_j$扩张而得的@thm:quo-dimension的基。一旦已知阶梯形，每个向量只需$O(nk)$次运算。

::: example ex:quo-normal-form-f5 (五元域上一条直线的陪集)
在$\mathbb{F}_5^2$中，设$W$是$(1, 2)$的张成空间，其主元在第 1 列。$(x, y)$的正规形是$(x, y) - x(1, 2) = (0, y - 2x)$。向量$(1, 4)$和$(3, 3)$的正规形分别是$(0, 4 - 2) = (0, 2)$和$(0, 3 - 6) = (0, 2)$，因此它们属于同一个陪集。事实上，它们的差$(-2, 1) = (3, 1)$是$\mathbb{F}_5$中的$3 \cdot (1, 2)$。平面中的 25 个向量分成 5 个陪集，每个陪集有 5 个向量，分别对应$y - 2x$的一个取值，如@fig:quo-normal-form所示。商空间$\mathbb{F}_5^2 / W$有$5 = 5^{2 - 1}$个元素，这与@thm:quo-dimension的预测一致。
:::

::: figure fig:quo-normal-form {fig=a2-quo-normal-form width=0.7}
$\mathbb{F}_5^2$的 25 个向量，按模由$(1, 2)$张成的直线$W$的陪集着色。黑色点构成$W$。每个陪集与列$x = 0$恰好相交于一个向量，即它的正规形（用圆圈标出）。
:::

::: check chk:quo-quotient-space
1. 在$\mathbb{R}^3$中，设$W$是$(1, 1, 1)$的张成空间。求$(2, 3, 5)$的正规形以及$\mathbb{R}^3/W$的维数。
2. 为什么当$v$属于$W$时，陪集$v + W$是$V/W$的零元？
:::
