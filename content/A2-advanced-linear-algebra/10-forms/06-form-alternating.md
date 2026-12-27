---
title: 交替形式
---

## 交替形式与反对称形式

平面的有符号面积$u_1v_2 - u_2v_1$在$u = v$时为0。具有这一性质的型没有正交基，但它们有自己的标准形，而且比西尔维斯特定律更简单。

::: definition def:form-alternating (交错形式)
在$V$上的双线性型$B$称为**交错型**，当且仅当对每一个$V$中的$v$都有$B(v, v) = 0$。
:::

::: lean def:form-alternating
:::

交错型是反对称的。要看到这一点，展开$0 = B(u + v, u + v) = B(u, u) + B(u, v) + B(v, u) + B(v, v) = B(u, v) + B(v, u)$。反之，反对称型满足$B(v, v) = -B(v, v)$，所以$2B(v, v) = 0$；当$1 + 1 \neq 0$时，它是交错的。在特征为2时，反对称就是对称，交错型就是对角元素为零的对称型。用矩阵表示，$B$是交错的，当且仅当$A^{\mathsf T} = -A$且每个对角元素均为0。

这里有三个例子。

- $F^2$上的有符号面积，其矩阵为$J_1 = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$。它是以$u$和$v$为列的矩阵的行列式。
- $F^{2m}$上的标准型$\omega(x, y) = \sum_{k=1}^{m} (x_ky_{m+k} - x_{m+k}y_k)$，其矩阵为$J_m = \begin{pmatrix} 0 & I_m \\ -I_m & 0 \end{pmatrix}$。在力学中，$x_k$是位置，$x_{m+k}$是与之配对的动量，而$\omega$把这些配对所对应的$m$个平面上各有符号面积加起来。
- 固定$\mathbb{R}^3$中的$a$，考虑型$B(u, v) = a \cdot (u \times v)$，即由$a$、$u$和$v$构成的平行六面体的有向体积。由于$B(u, v) = v \cdot (a \times u)$，向量$u$属于根空间，当且仅当$a \times u = 0$。所以当$a \neq 0$时，根空间是过$a$的直线。

## 辛基

::: definition def:form-symplectic-basis (辛基)
设$B$是$V$上的交错形式。$B$的一个**辛基**是$V$的一个基$e_1, \dots, e_m, f_1, \dots, f_m, z_1, \dots, z_r$，满足对每个$k$都有$B(e_k, f_k) = 1$，并且当$x$排在$y$前面时，对任意其他基向量对$x$和$y$都有$B(x, y) = 0$。
:::

::: lean def:form-symplectic-basis
:::

由于$B$是反对称的，因此$B(f_k, e_k) = -1$。在辛基下，$B$的矩阵为$J_m$再附加$r$个零行和零列，向量$z_j$张成根基。

::: theorem thm:form-symplectic-basis (辛基) {lean="none: Mathlib has the symplectic group, but not the symplectic basis of an alternating form"}
域上有限维空间$V$上的每个交错形式$B$都有辛基。因此$B$的秩是偶数$2m$，$V$上的两个交错形式矩阵合同，当且仅当它们有相同的秩。
:::

::: proof
我们对$\dim V$用归纳法。若$B = 0$，则每个基都是辛基，且$m = 0$。否则取$u$和$w$使$B(u, w) \neq 0$，并令$e_1 = u$、$f_1 = w/B(u, w)$。于是$B(e_1, f_1) = 1$，且$e_1$与$f_1$线性无关，因为对每个$c$都有$B(e_1, ce_1) = 0$。令$W$是满足$B(e_1, v) = 0$和$B(f_1, v) = 0$的向量$v$的集合。对$V$中的每个$v$，向量
$$ v' = v - B(v, f_1)e_1 + B(v, e_1)f_1 $$ {#eq:form-symplectic-step}
属于$W$。事实上，由反对称性，$B(e_1, v') = B(e_1, v) + B(v, e_1) = 0$且$B(f_1, v') = B(f_1, v) + B(v, f_1) = 0$。因此$V = \operatorname{span}(e_1, f_1) + W$。和是直和的，因为$B(e_1, ae_1 + bf_1) = b$且$B(f_1, ae_1 + bf_1) = -a$。由归纳假设，$W$在$B$限制于$W$上有辛基；再加上$e_1$和$f_1$，就得到$V$的辛基。秩等于矩阵$J_m$的秩，该矩阵有零行和零列，其秩为$2m$。相同秩的两个形式在适当的基下都有这个矩阵，因此它们的矩阵合同。
:::

因此交错形式只有一个不变量，即它的秩，域本身不起作用。特别地，非退化交错形式只存在于偶数维空间上。在满足$1 + 1 \neq 0$的域上，这给出一个关于矩阵的简短事实：奇数阶反对称矩阵是奇异的（@exr:form-odd-skew）。

证明同样是一个算法。每一步在剩余的向量中找出一对满足$B(u, w) \neq 0$的向量，再通过@eq:form-symplectic-step把其他向量移入$W$。

::: algorithm alg:form-symplectic-basis (求辛基)
1. 输入：$F^n$上交错形式的矩阵$A$
2. $R \leftarrow (e_1, \dots, e_n)$，即标准基
3. 当$R$中存在$u$、$w$使$B(u, w) \neq 0$时：
4. | $e \leftarrow u$，$f \leftarrow w/B(u, w)$，并从$R$中移除$u$和$w$
5. | 对每个 $v$ 在 $R$ 中：$v \leftarrow v - B(v, f)e + B(v, e)f$
6. | 把$e$加到$e$的列表中，把$f$加到$f$的列表中
7. 返回$e$、$f$以及$R$，它覆盖了根号。
:::

按字面写法，第 3 行的搜索要计算$B$共$O(n^2)$对，每对需$O(n^2)$次运算。若像消元法那样，保存$B$在$R$的向量上的矩阵，并在每轮之后更新它，总代价是$O(n^3)$次运算，属于$F$。Go 函数`SymplecticBasis`在包`field`的任意域上实现了该算法。

```go file=examples/A2/forms/forms.go region=symplectic
for {
    i, j := -1, -1 // find a pair with B(v_i, v_j) != 0
    for x := 0; x < len(rest) && i < 0; x++ {
        for y := x + 1; y < len(rest); y++ {
            if !f.IsZero(form(f, a, rest[x], rest[y])) {
                i, j = x, y
                break
            }
        }
    }
    if i < 0 {
        break // B is zero on the span of the rest: the radical
    }
    e := rest[i]
    c := f.Inv(form(f, a, e, rest[j]))
    g := make([]E, n) // g = v_j / B(e, v_j), so B(e, g) = 1
    for k := range g {
        g[k] = f.Mul(c, rest[j][k])
    }
    es, fs = append(es, e), append(fs, g)
    var next [][]E
    for k, v := range rest {
        if k == i || k == j {
            continue
        }
        s, t := f.Neg(form(f, a, v, g)), form(f, a, v, e)
        w := make([]E, n) // w = v - B(v, g) e + B(v, e) g
        for l := range w {
            w[l] = f.Add(v[l], f.Add(f.Mul(s, e[l]), f.Mul(t, g[l])))
        }
        next = append(next, w)
    }
    rest = next
}
```

::: example ex:form-symplectic ($\mathbb{Q}^4$的一个辛基)
设$B$的矩阵为
$$ A = \begin{pmatrix} 0 & 1 & 1 & 2 \\ -1 & 0 & 2 & 1 \\ -1 & -2 & 0 & 1 \\ -2 & -1 & -1 & 0 \end{pmatrix} . $$
由于$B(v_1, v_2) = 1$，第一对取$e_1 = v_1$和$f_1 = v_2$。第 5 步把$v_3$替换为$v_3 + 2e_1 - f_1 = (2, -1, 1, 0)$，把$v_4$替换为$v_4 + e_1 - 2f_1 = (1, -2, 0, 1)$。这两个向量给出$B = 4$，所以$e_2 = (2, -1, 1, 0)$和$f_2 = \frac14(1, -2, 0, 1)$。该形式的秩为 4，是非退化的。
:::

例子中的 4 不是偶然的。对$4 \times 4$交错矩阵，数$\operatorname{Pf}(A) = a_{12}a_{34} - a_{13}a_{24} + a_{14}a_{23}$是它的[Pfaffian]{.idx}，这里为$1 - 1 + 4 = 4$，并且$\det A = \operatorname{Pf}(A)^2 = 16$。每个偶数阶$2m$的交错矩阵都有 Pfaffian，它是关于矩阵元素的$m$次多项式，满足$\det A = \operatorname{Pf}(A)^2$和$\operatorname{Pf}(P^{\mathsf T}AP) = \det P \cdot \operatorname{Pf}(A)$。所以交错矩阵的行列式总是完全平方。这些事实我们这里不证明。

@fig:form-symplectic展示了$n = 2$的情形。

::: figure fig:form-symplectic {fig=a2-form-symplectic width=0.95}
$\mathbb{R}^2$上的有向面积。左图：$B(u, v)$是由$u$和$v$张成的平行四边形（着色部分）的面积，因为从$u$转到$v$是逆时针的，所以为正。向量对$v$、$u$给出相同的面积，但带符号$-$。右图：三组辛基$e$、$f$（着色、灰色和黑色）。它们的平行四边形形状不同，但面积都是 1，并且任何把一个辛基变为另一个的矩阵$P$都满足$\det P = 1$。
:::

在二维中，基变换$P$保持有向面积不变，当且仅当$\det P = 1$。在$2m$维中，满足$P^{\mathsf T}J_mP = J_m$的矩阵构成[辛群]{.idx}。当$m \ge 2$时，它们比行列式为 1 的矩阵少：它们保持$m$个面积的加权和$\omega$，无摩擦机械系统的流也保持它。

::: check chk:form-alternating
求$\mathbb{Q}^3$上的形式$B(x, y) = x_1y_3 - x_3y_1 + 2x_2y_3 - 2x_3y_2$的辛基和秩。
:::
