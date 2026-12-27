---
title: 计算
---

型的签名、配边群的大小，以及射影空间乘积的类，如果用精确数计算，都很容易求出。由浮点特征值得出的签名，在特征值接近$0$时只是猜测。

## 整系数型的签名

一个型由对称整数矩阵$A$给出。基的变换把$A$换成$C^\top A C$，而由惯性定理（@thm:form-sylvester），对角线上的符号与把$A$对角化的方式无关。

::: algorithm alg:cobd-signature (用精确约化计算签名)
*输入。* 整数构成的对称矩阵$A$。

*步骤。* 用有理数运算。重复以下步骤，直到矩阵为空或满足$0$：

1. 如果对角项$a_{rr}$不等于$0$，则将其作为主元。如果对角项为$0$且为$a_{rc} \neq 0$，则将基向量$c$加到基向量$r$上。那么$a_{rr} = 2a_{rc} \neq 0$就是主元。
2. 数出主元的符号。
3. 对每个$i \neq r$，把$-a_{ir}/a_{rr}$倍的基向量$r$加到基向量$i$上。这时第$r$行和第$r$列在非对角处都是$0$。删去它们。

*输出。* 正主元和负主元的个数。
:::

*为何正确。* 每一步都是在行和列上对$\mathbb{Q}$作基变换。最后矩阵变成对角阵，对角线上是主元，其余元素为零。对于有$n$行的矩阵，行变换大约需要$n^3/3$次乘法。程序也做列变换，因此总共约需要$2n^3/3$次乘法。分子和分母受$A$的子式限制，所以大小保持适中。

```go file=examples/G9/cobordism/signature.go region=signature
// Signature returns the numbers of positive and of negative squares of the
// quadratic form with the symmetric matrix a. Their sum is the rank.
func Signature(a [][]int64) (pos, neg int, err error) {
    q, err := rational(a)
    if err != nil {
        return 0, 0, err
    }
    for len(q) > 0 {
        r, c := pivot(q)
        if r < 0 {
            return pos, neg, nil
        }
        if r != c {
            add(q, r, c, big.NewRat(1, 1))
        }
        p := q[r][r]
        if p.Sign() > 0 {
            pos++
        } else {
            neg++
        }
        for i := range q {
            if i != r {
                m := new(big.Rat).Quo(q[i][r], p)
                add(q, i, r, m.Neg(m))
            }
        }
        q = remove(q, r)
    }
    return pos, neg, nil
}

// pivot returns the place of a diagonal entry that is not 0. If there is
// none, it returns the place of another entry that is not 0, or -1, -1.
func pivot(q [][]*big.Rat) (r, c int) {
    r, c = -1, -1
    for i := range q {
        if q[i][i].Sign() != 0 {
            return i, i
        }
        for j := range i {
            if q[i][j].Sign() != 0 {
                r, c = i, j
            }
        }
    }
    return r, c
}

// add replaces the basis vector i by itself plus m times the basis vector j:
// first in the rows, then in the columns.
func add(q [][]*big.Rat, i, j int, m *big.Rat) {
    for k := range q {
        q[i][k] = new(big.Rat).Add(q[i][k], new(big.Rat).Mul(m, q[j][k]))
    }
    for k := range q {
        q[k][i] = new(big.Rat).Add(q[k][i], new(big.Rat).Mul(m, q[k][j]))
    }
}
```

::: example ex:cobd-signature (三个小图形)
对于$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$，对角线是$0$。第一步把第二个向量加到第一个向量上，得到$\begin{pmatrix} 2 & 1 \\ 1 & 0 \end{pmatrix}$。主元是$2$和$-\tfrac12$，所以符号差是$0$。对于
$$ A = \begin{pmatrix} 0 & 1 & 2 \\ 1 & 0 & 3 \\ 2 & 3 & 1 \end{pmatrix} $$
第一个主元是$1$，在左下角。其余部分是$\begin{pmatrix} -4 & -5 \\ -5 & -9 \end{pmatrix}$，其主元为$-4$和$-\tfrac{11}{4}$。符号差为$-1$。行列式是乘积$1 \cdot (-4) \cdot (-\tfrac{11}{4}) = 11$，可以作为验算。对于@ex:hndl-e8的矩阵$E_8$，八个主元都是正的，符号差为$8$。
:::

程序的测试用整数基变换改变300个随机形式的基，而符号差保持不变。它们还检查了100对形式的@thm:cobd-signature的乘积与和。

## 这些组有多少人？

由@thm:cobd-ring，$\mathfrak{N}_n$的一个基是$x_i$中次数为$n$的单项式集合。这样的单项式是$n$的一个分拆，各部分都不是$2^j - 1$的形式。$\Omega_{4k}$的秩是所有$k$的分拆个数$p(k)$。生成函数是
$$ \sum_n \dim \mathfrak{N}_n \, t^n = \prod_{i \neq 2^j - 1} \frac{1}{1 - t^i} , \qquad \sum_k \operatorname{rank} \Omega_{4k} \, t^k = \prod_{i \geq 1} \frac{1}{1 - t^i} . $$ {#eq:cobd-ranks}

::: algorithm alg:cobd-ranks (计数单项式)
*输入.* 一个数 $n$ 和生成元的次数列表。

*步骤。* 从长度为$n + 1$的列表$c = (1, 0, 0, \dots, 0)$开始。按此顺序，对每个次数$d$和$m = d, d + 1, \dots, n$，把$c_m$换成$c_m + c_{m-d}$。

$c_m$是次数为$m$的单项式个数，其中$m \leq n$。
:::

*为何正确。* 内层循环把幂级数$\sum c_m t^m$乘以$1/(1 - t^d)$：新的列表$c'$满足$c'_m - c'_{m-d} = c_m$。

```go file=examples/G9/cobordism/rings.go region=ranks
// Monomials returns, for n = 0, ..., top, the number of monomials of degree n
// in generators that have the degrees in the list, one for each degree.
func Monomials(top int, degrees []int) []*big.Int {
    count := make([]*big.Int, top+1)
    for n := range count {
        count[n] = new(big.Int)
    }
    count[0].SetInt64(1)
    for _, d := range degrees {
        for n := d; n <= top; n++ {
            count[n].Add(count[n], count[n-d])
        }
    }
    return count
}
```

下一张表给出结果，@fig:cobd-ranks把它画了出来。奇数群都很小，因为第一个奇数次数生成元是$x_5$。

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $\dim \mathfrak{N}_n$ | 1 | 0 | 1 | 0 | 2 | 1 | 3 | 1 | 5 | 3 | 8 | 5 | 12 |
| $\operatorname{rank} \Omega_n$ | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 3 |

::: figure fig:cobd-ranks {fig=g9-cobd-ranks width=0.9}
$\mathfrak{N}_n$在$\mathbb{F}_2$上的维数，其中$n \leq 12$。奇数$n$的柱用第二种颜色画出。
:::

对于$n = 6$，三个单项式是$x_6$、$x_4x_2$和$x_2^3$。在维度$100$时，它们的数量已达到2665125，而$\Omega_{100}$的秩为$p(25) = 1958$。

## 投影空间的组合

复射影空间的乘积是$\Omega_*$中的一个元素。如果其中一个因子是$\mathbb{C}P^m$，且$m$为奇数，则该因子的维数为$4j + 2$，因此它有有限阶，乘积在模挠后为$0$。其余的乘积是$\Omega_* \otimes \mathbb{Q}$的生成元$[\mathbb{C}P^{2k}]$的单项式。所以要比较两个和，我们对因子排序并合并系数。

```go file=examples/G9/cobordism/rings.go region=combination
// Term is an integer times a product of complex projective spaces. The list
// Factors has the complex dimensions of the factors.
type Term struct {
    Coeff   int64
    Factors []int
}

// Class returns the class of a sum of terms in the ring of Omega modulo
// torsion, as the coefficients of the monomials in the classes of CP^2, CP^4,
// and so on. The key of a monomial has one byte for each factor, in order.
func Class(sum []Term) map[string]int64 {
    class := map[string]int64{}
    for _, t := range sum {
        var key []byte
        torsion := false
        for _, m := range t.Factors {
            torsion = torsion || m%2 != 0
            if m > 0 {
                key = append(key, byte(m))
            }
        }
        if torsion {
            continue
        }
        sort.Slice(key, func(i, j int) bool { return key[i] < key[j] })
        class[string(key)] += t.Coeff
        if class[string(key)] == 0 {
            delete(class, string(key))
        }
    }
    return class
}
```

对于$\mathbb{C}P^2 \times \mathbb{C}P^2 - \mathbb{C}P^4$，答案有两个系数，$1$和$-1$。签名是$0$，但类不是。这基于@thm:cobd-ring，我们未证明它，庞特里亚金数直接显示了这一点。

::: example ex:cobd-hp2 (四元数射影平面的类)
$\mathbb{C}P^m$的庞特里亚金类是$(1 + a^2)^{m+1}$的系数，其中$a$生成$H^2$[@milnorstasheff1974，第15节]。对于乘积，我们相乘。这给出了表的前两行。第三行是四元数射影平面$\mathbb{H}P^2$，对生成元$u \in H^4$有$p_1 = 2u$和$p_2 = 7u^2$[@milnorstasheff1974，第20节]。

| $M$ | $p_1^2$ | $p_2$ | $\frac{1}{45}(7p_2 - p_1^2)$ | $\sigma$ | $\chi$ |
|---|---|---|---|---|---|
| $\mathbb{C}P^2 \times \mathbb{C}P^2$ | 18 | 9 | 1 | 1 | 9 |
| $\mathbb{C}P^4$ | 25 | 10 | 1 | 1 | 5 |
| $\mathbb{H}P^2$ | 4 | 7 | 1 | 1 | 3 |

行列式 $18 \cdot 10 - 9 \cdot 25 = -45$不等于 $0$，因此前两个类是线性无关的。它们构成 $\Omega_8 \otimes \mathbb{Q}$的一个基，其维数为 $2$。现在求解 $18x + 25y = 4$ 和 $9x + 10y = 7$。解为 $x = 3$、$y = -2$，所以
$$ [\mathbb{H}P^2] = 3 [\mathbb{C}P^2 \times \mathbb{C}P^2] - 2 [\mathbb{C}P^4] \quad \text{in } \Omega_8 \otimes \mathbb{Q} . $$ {#eq:cobd-hp2}
符号差一致：$1 = 3 - 2$。所以8维流形$\mathbb{H}P^2 \sqcup 2\,\mathbb{C}P^4 \sqcup 3\,(-\mathbb{C}P^2 \times \mathbb{C}P^2)$的某个倍数是一个紧致定向9维流形的边界。不需要有人把它画出来。
:::

::: check chk:cobd-computing
1. 求$\begin{pmatrix} 0 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix}$在@alg:cobd-signature下的符号差。这个形式是非退化的吗？
2. 列出构成$\mathfrak{N}_8$的一个基的单项式。
3. $\mathbb{C}P^1 \times \mathbb{C}P^3$在$\Omega_8 \otimes \mathbb{Q}$中是否为零？给出一个直接理由，说明即使在$\Omega_8$中它也是零。
:::
