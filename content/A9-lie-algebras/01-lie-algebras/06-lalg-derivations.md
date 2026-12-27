---
title: 导子
---

1.2 节得出了映射$z \mapsto [x, z]$的乘积法则$(fg)' = f'g + fg'$。本节研究所有满足这一法则的线性映射。

## 导子和内导子

::: definition def:lalg-derivation (导子)
李代数$L$的**导子**是线性映射$D : L \to L$，对所有$x, y \in L$满足$D[x, y] = [Dx, y] + [x, Dy]$。用$\operatorname{Der} L$表示$L$的导子的集合。
:::

::: lean def:lalg-derivation
:::

$\operatorname{Der} L$是$\mathfrak{gl}(L)$的子空间。如$(fg)'' = f''g + 2f'g' + fg''$所示，它不满足复合运算的封闭性，但用括号可以消去多出的项。

::: proposition prop:lalg-der-subalgebra (导子构成一个李代数)
对每个李代数$L$，$\operatorname{Der} L$是$\mathfrak{gl}(L)$的子代数。
:::

::: proof
设$D, D' \in \operatorname{Der} L$。将法则应用两次：
$$ DD'[x, y] = D([D'x, y] + [x, D'y]) = [DD'x, y] + [D'x, Dy] + [Dx, D'y] + [x, DD'y] . $$
交换$D$和$D'$并相减。两个中间项在两个展开式中都出现，彼此抵消，剩下$(DD' - D'D)[x, y] = [(DD' - D'D)x, y] + [x, (DD' - D'D)y]$。所以$[D, D'] = DD' - D'D$是导子。
:::

::: lean prop:lalg-der-subalgebra
:::

对于$x \in L$，我们记$\operatorname{ad} x$为线性映射$L \to L$，$y \mapsto [x, y]$。雅可比恒等式的形式@eq:lalg-jacobi-leibniz表明$\operatorname{ad} x \, [y, z] = [\operatorname{ad} x \, y, z] + [y, \operatorname{ad} x \, z]$。因此$\operatorname{ad} x$是一个导子。

::: definition def:lalg-inner-derivation (内导子)
如果$L$的一个导子对某个$x \in L$等于$\operatorname{ad} x$，就称它为**内导子**。
:::

::: lean def:lalg-inner-derivation
:::

内导子构成$\operatorname{ad} : L \to \operatorname{Der} L$的像，其核是中心$Z(L)$。因此它们的维数为$\dim L - \dim Z(L)$。它们构成$\operatorname{Der} L$的一个理想。对于$D \in \operatorname{Der} L$和$x, y \in L$，$[D, \operatorname{ad} x](y) = D[x, y] - [x, Dy] = [Dx, y] = (\operatorname{ad} Dx)(y)$，所以$[D, \operatorname{ad} x] = \operatorname{ad}(Dx)$又是内导子。

::: example ex:lalg-outer-derivations (不是内导子的导子)
在海森堡代数中，设$D$是满足$Dx = x$、$Dy = 0$和$Dz = z$的线性映射。在数对$(x, y)$上，$D[x, y] = Dz = z$和$[Dx, y] + [x, Dy] = z$。在$(x, z)$和$(y, z)$两侧均为$0$。因此$D$是一个导子。它不是内导子，因为每个$\operatorname{ad} u$都消去中心元$z$，而$Dz = z$。

在特征不为$2$的域上的$\mathfrak{gl}_2$中，令$D(x) = (\operatorname{tr} x) I$。于是$D[x, y] = 0$，且$[Dx, y] + [x, Dy] = (\operatorname{tr} x)[I, y] + (\operatorname{tr} y)[x, I] = 0$。所以$D$是一个导子，并且不是内导子，因为每个$\operatorname{ad} u$都消去中心元$I$，而$D(I) = 2I$。
:::

## 用线性代数求导子

设$L$有一个基$x_1, \dots, x_n$及其结构常数$c_{ij}^{k}$。写出$D x_a = \sum_b d_{ab} x_b$。用结构常数展开$D[x_i, x_j] = [Dx_i, x_j] + [x_i, Dx_j]$，并比较$x_l$的系数：
$$ \sum_{k=1}^{n} c_{ij}^{k} d_{kl} - \sum_{a=1}^{n} c_{aj}^{l} d_{ia} - \sum_{a=1}^{n} c_{ia}^{l} d_{ja} = 0 \qquad (1 \le i, j, l \le n) . $$ {#eq:lalg-der-system}
这些是关于$n^2$个未知数$d_{ab}$的$n^3$个线性方程，而$\operatorname{Der} L$是它们的解空间。

::: algorithm alg:lalg-derivations (李代数的导子)
输入：以基$x_1, \dots, x_n$表示的李代数$L$的结构常数$c_{ij}^{k}$。输出：$\operatorname{Der} L$的一个基，表示为$n \times n$矩阵$(d_{ab})$。

1. 对于每一个三元组$(i, j, l)$，将方程@eq:lalg-der-system写成$n^2$个系数的一行，每个未知数$d_{ab}$对应一个系数。
2. 将这个$n^3$行的矩阵在$\mathbb{Q}$上化为简化行阶梯形。
3. 对每一个自由未知量，设其为$1$，其余自由未知量设为$0$，并求解主元未知量。返回解。
:::

第二步最多需要约$n^7$次运算，对于$n \le 8$而言，运行时间不到一秒。

```go file=examples/A9/brackets/brackets.go region=derivations
n := len(t)
var rows [][]*big.Rat // one equation for each i, j and each coordinate l
for i := range n {
    for j := range n {
        for l := range n {
            r := make([]*big.Rat, n*n)
            for k := range r {
                r[k] = new(big.Rat)
            }
            for k := range n { // D[x_i, x_j] = sum_k C[i][j][k] D x_k
                r[k*n+l].Add(r[k*n+l], t[i][j][k])
            }
            for a := range n { // minus [D x_i, x_j] and minus [x_i, D x_j]
                r[i*n+a].Sub(r[i*n+a], t[a][j][l])
                r[j*n+a].Sub(r[j*n+a], t[i][a][l])
            }
            rows = append(rows, r)
        }
    }
}
return kernel(rows, n)
```

该程序给出以下维数。它把中心计算为映射$\operatorname{ad} x_i$的公共核。

| 李代数 $L$ | $\dim L$ | $\dim Z(L)$ | 内积 | $\dim \operatorname{Der} L$ |
|---|---|---|---|---|
| $[x, y] = y$ | $2$ | $0$ | $2$ | $2$ |
| 海森堡 | $3$ | $1$ | $2$ | $6$ |
| $\mathfrak{b}_2$ | $3$ | $1$ | $2$ | $4$ |
| $\mathfrak{sl}_2$ | $3$ | $0$ | $3$ | $3$ |
| $\mathfrak{gl}_2$ | $4$ | $1$ | $3$ | $4$ |
| $\mathfrak{sl}_3$ | $8$ | $0$ | $8$ | $8$ |

在满足$[x, y] = y$的代数中、在$\mathfrak{sl}_2$中和在$\mathfrak{sl}_3$中，每个导子都是内导子，而@exr:lalg-der-two证明了第一种情形。海森堡代数有四个额外维数，@exr:lalg-heisenberg-der求出了它们。在$\mathfrak{gl}_2$中，额外维数是$x \mapsto (\operatorname{tr} x) I$。第四章解释了$\mathfrak{sl}_2$和$\mathfrak{sl}_3$这两行：$\mathbb{C}$上半单李代数的每个导子都是内导子。

::: check chk:lalg-derivations
1. 证明导子$D$将中心$Z(L)$映入自身。
2. 证明导子将导出代数$[L, L]$映入自身。
3. 在维数为$n$的阿贝尔李代数中，$\operatorname{Der} L$是什么？哪些导子是内导子？
:::
