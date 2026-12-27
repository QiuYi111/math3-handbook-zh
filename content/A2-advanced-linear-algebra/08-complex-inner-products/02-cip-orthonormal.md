---
title: 范数与正交基
---

勾股定理、柯西-施瓦茨不等式和标准正交基都能从A1沿用过来，只需少量修正，而这些修正来自同一个公式。对于向量$u$和$v$，@def:cip-hermitian-inner-product的规则给出
$$ \lVert u + v \rVert^2 = \langle u + v, u + v \rangle = \lVert u \rVert^2 + \langle u, v \rangle + \langle v, u \rangle + \lVert v \rVert^2 = \lVert u \rVert^2 + 2\operatorname{Re}\langle u, v \rangle + \lVert v \rVert^2 , $$ {#eq:cip-expand}
因为 $a + \overline{a} = 2\operatorname{Re} a$。只有 $\langle u, v \rangle$ 的实部出现，且这一变化贯穿整个部分。

## 长度与勾股定理

长度对每个复数$c$都满足$\lVert cv \rVert = |c|\,\lVert v \rVert$，因为$\langle cv, cv \rangle = \overline{c}c\langle v, v \rangle = |c|^2\lVert v \rVert^2$。特别地，由@fig:cip-c2-vector可知，$\lVert iv \rVert = \lVert v \rVert$。

若$u$与$v$正交，则由@eq:cip-expand得到$\lVert u + v \rVert^2 = \lVert u \rVert^2 + \lVert v \rVert^2$。在$\mathbb{R}$上逆命题也成立，但在$\mathbb{C}$上不成立。在$\mathbb{C}^1$中取$u = 1$和$v = i$。此时$\lVert u + v \rVert^2 = |1 + i|^2 = 2 = \lVert u \rVert^2 + \lVert v \rVert^2$，但$\langle u, v \rangle = \overline{1}\,i = i \neq 0$。勾股关系只看得到$\langle u, v \rangle$的实部。

A1中的正交分解仍然成立，只是系数要放在右边的槽里。设$e \neq 0$，并令$c = \langle e, v \rangle / \lVert e \rVert^2$。则
$$ \langle e, v - ce \rangle = \langle e, v \rangle - c\,\lVert e \rVert^2 = 0 , $$
于是$v = ce + w$，其中$w = v - ce$与$e$正交。需要投影的向量放在线性的槽里。

## 柯西–施瓦茨不等式

::: theorem thm:cip-cauchy-schwarz (柯西-施瓦茨不等式)
对于复内积空间中的任意向量$u$和$v$，
$$ |\langle u, v \rangle| \le \lVert u \rVert\,\lVert v \rVert . $$
等式成立当且仅当$u$和$v$中一个是另一个的倍数。
:::

::: proof
若$u = 0$，则两边都为0，且$u = 0 \cdot v$。设$u \neq 0$。像上面那样写出$v = cu + w$，其中$c = \langle u, v \rangle / \lVert u \rVert^2$、$w$都与$u$正交。向量$cu$和$w$正交，所以由勾股定理得
$$ \lVert v \rVert^2 = |c|^2\lVert u \rVert^2 + \lVert w \rVert^2 \ge |c|^2\lVert u \rVert^2 = \frac{|\langle u, v \rangle|^2}{\lVert u \rVert^2} . $$
两边乘以$\lVert u \rVert^2$再开平方。等式成立当且仅当$w = 0$，这表示$v = cu$是$u$的倍数。
:::

::: lean thm:cip-cauchy-schwarz
:::

这就是A1（@thm:orth-cauchy-schwarz）的证明，只是把$c^2$换成了$|c|^2$。由@eq:cip-expand和$\operatorname{Re} a \le |a|$，
$$ \lVert u + v \rVert^2 \le \lVert u \rVert^2 + 2|\langle u, v \rangle| + \lVert v \rVert^2 \le \lVert u \rVert^2 + 2\lVert u \rVert\,\lVert v \rVert + \lVert v \rVert^2 = (\lVert u \rVert + \lVert v \rVert)^2 , $$
这就是三角不等式。

## 极化

几个向量的长度可以还原内积。在$\mathbb{R}$上，两个长度就足够（@exr:cip-polarization-real）。在$\mathbb{C}$上需要四个，分别对应$i$的各次幂。

::: proposition prop:cip-polarization (极化恒等式)
对于复内积空间中的所有向量$u$和$v$，
$$ \langle u, v \rangle = \frac14 \sum_{k=0}^{3} i^k\,\lVert i^k u + v \rVert^2 = \frac14\left( \lVert u + v \rVert^2 - \lVert v - u \rVert^2 + i\lVert iu + v \rVert^2 - i\lVert v - iu \rVert^2 \right) . $$
:::

::: proof
令$a = \langle u, v \rangle$。由@eq:cip-expand和@eq:cip-first-slot得$\lVert i^k u + v \rVert^2 = \lVert u \rVert^2 + \lVert v \rVert^2 + i^{-k}a + i^k\overline{a}$。乘以$i^k$，并对$k = 0, 1, 2, 3$求和。由于$\sum_k i^k = 0$和$\sum_k i^{2k} = 0$，只剩下$\sum_k a = 4a$。
:::

::: lean prop:cip-polarization
:::

这个恒等式有一个@sec:cip-unitary需要的用途。设$T$是线性映射，且对每个$v$都有$\lVert Tv \rVert = \lVert v \rVert$。则$\lVert T(i^k u + v) \rVert = \lVert i^k u + v \rVert$，因此由极化恒等式得$\langle Tu, Tv \rangle = \langle u, v \rangle$。保持长度的线性映射也保持内积。

## 标准正交基与坐标

一个列表$e_1, \dots, e_m$是正交归一的，当且仅当$\langle e_j, e_k \rangle$在$j = k$上为1，在$j \neq k$上为0。如同A1所示，正交归一列表是线性无关的。如果$\sum_k c_ke_k = 0$，则对每个$j$都有$0 = \langle e_j, \sum_k c_ke_k \rangle = c_j$。

设$e_1, \dots, e_n$是$V$的一个标准正交基，并记$v = \sum_k c_ke_k$。与$e_j$作内积即可取出一个系数，即$\langle e_j, v \rangle = c_j$，所以
$$ v = \sum_{k=1}^{n} \langle e_k, v \rangle\,e_k . $$ {#eq:cip-coordinates}
$v$的坐标是$\langle e_k, v \rangle$，其中基向量位于内积的第一个位置。由这些坐标可以得出两个向量的内积以及向量的长度：
$$ \langle u, v \rangle = \sum_{k=1}^{n} \overline{\langle e_k, u \rangle}\,\langle e_k, v \rangle, \qquad \lVert v \rVert^2 = \sum_{k=1}^{n} |\langle e_k, v \rangle|^2 . $$ {#eq:cip-parseval}
第二个公式是帕塞瓦尔恒等式。第一个公式：用@eq:cip-coordinates展开两个向量即可。所以在标准正交坐标下，任何维数为$n$的复内积空间都形如$\mathbb{C}^n$，并具有@eq:cip-standard。

::: check chk:cip-coordinates
在$\mathbb{C}^2$中，向量$e_1 = (1, i)/\sqrt2$和$e_2 = (1, -i)/\sqrt2$是正交归一的。求向量$v = (1, 0)$在此基下的坐标。
:::

## 投影与贝塞尔不等式

设$U$是具有正交归一基$e_1, \dots, e_m$的子空间。$v$在$U$上的正交投影为
$$ P_Uv = \sum_{k=1}^{m} \langle e_k, v \rangle\,e_k . $$ {#eq:cip-projection}
每个$\langle e_j, v - P_Uv \rangle$都是0，所以$v - P_Uv$与$U$正交。如同A1（@thm:best-approximation），$P_Uv$是$U$上最接近$v$的点。

::: proposition prop:cip-bessel (贝塞尔不等式)
设$e_1, \dots, e_m$是复内积空间$V$中的一个标准正交列。对每个$v$属于$V$，
$$ \sum_{k=1}^{m} |\langle e_k, v \rangle|^2 \le \lVert v \rVert^2 , $$
当且仅当$v$位于$e_1, \dots, e_m$的线性张成中时，等号成立。
:::

::: proof
设$U$为该向量组的张成空间。由勾股定理，$\lVert v \rVert^2 = \lVert P_Uv \rVert^2 + \lVert v - P_Uv \rVert^2$；在$U$中由@eq:cip-parseval可得$\lVert P_Uv \rVert^2 = \sum_k |\langle e_k, v \rangle|^2$。当且仅当$v = P_Uv$时取等号。
:::

::: lean prop:cip-bessel
:::

贝塞尔不等式在函数空间中很重要。此时，无限向量组$e_k$的有限部分（见@ex:cip-functions）不是一组基。@sec:cip-fourier在那里用到了它。

## $\mathbb{C}$上的格拉姆-施密特方法

A1（@alg:gram-schmidt）中的格拉姆-施密特过程在$\mathbb{C}$上的步骤不变。如@eq:cip-projection所示，每个系数的内积中，新基向量都位于第一个位置。

::: algorithm alg:cip-gram-schmidt ($\mathbb{C}$上的格拉姆-施密特过程)
1. 输入：复内积空间中的线性无关向量$a_1, \dots, a_n$
2. 对于$j = 1, \dots, n$：
3. | $w_j \leftarrow a_j$
4. | 对于 $k = 1, \dots, j - 1$:
5. | | $r_{kj} \leftarrow \langle q_k, a_j \rangle$
6. | | $w_j \leftarrow w_j - r_{kj}q_k$
7. | $r_{jj} \leftarrow \lVert w_j \rVert$
8. | $q_j \leftarrow w_j / r_{jj}$
9. 返回 $q_1, \dots, q_n$ 和数字 $r_{kj}$
:::

第6步减去$a_j$在$q_1, \dots, q_{j-1}$张成空间上的投影。取$A$的列$a_j$、$Q$中的$q_j$以及上三角矩阵$R$中的$r_{kj}$，我们得到$A = QR$和$Q^*Q = I$，即复数QR分解。

::: example ex:cip-gram-schmidt ($\mathbb{C}^3$中的两个向量)
取$a_1 = (1, i, 0)$和$a_2 = (0, 1, 1)$。首先，$\lVert a_1 \rVert^2 = 1 + |i|^2 = 2$，所以$q_1 = (1, i, 0)/\sqrt2$。接着，
$$ r_{12} = \langle q_1, a_2 \rangle = \frac{1}{\sqrt2}\left(\overline{1} \cdot 0 + \overline{i} \cdot 1 + 0 \cdot 1\right) = \frac{-i}{\sqrt2} . $$
然后$w_2 = a_2 - r_{12}q_1 = (0, 1, 1) + \tfrac{i}{2}(1, i, 0) = (\tfrac{i}{2}, \tfrac12, 1)$。它的长度平方是$\tfrac14 + \tfrac14 + 1 = \tfrac32$，所以$r_{22} = \sqrt{3/2}$，且$q_2 = (i, 1, 2)/\sqrt6$。作为检验，$\langle q_1, q_2 \rangle$是$\overline{1} \cdot i + \overline{i} \cdot 1 = i - i = 0$的倍数。
:::

::: pitfall pit:cip-gram-schmidt-order (顺序写错的系数)
系数$\langle a_j, q_k \rangle$是正确数值的共轭。在@ex:cip-gram-schmidt中，它给出$w' = a_2 - \tfrac{i}{\sqrt2}q_1 = (-\tfrac{i}{2}, \tfrac32, 1)$和$\langle q_1, w' \rangle = -\sqrt2\,i \neq 0$。当系数为实数时，这个错误看不出来，所以要用复数据进行测试。
:::

Go 包`cqr`运行的是修改后的过程：一旦求出$q_j$，它就从所有后续列中减去沿$q_j$的分量。在浮点运算中，这样能减少正交性的损失。

```go file=examples/A2/cqr/cqr.go region=gram-schmidt
for j := 0; j < n; j++ {
    v := cols[j] // a_j less its parts along q_0, ..., q_{j-1}
    size := cmat.Norm(v)
    if size <= tol*colNorm(a, j) {
        return nil, nil, ErrDependent
    }
    r[j][j] = complex(size, 0)
    qs[j] = make([]complex128, m)
    for i := range v {
        qs[j][i] = v[i] / complex(size, 0)
    }
    for k := j + 1; k < n; k++ { // remove the part along q_j
        c := cmat.Inner(qs[j], cols[k]) // <q_j, a_k>: q_j in the first slot
        r[j][k] = c
        for i := range cols[k] {
            cols[k][i] -= c * qs[j][i]
        }
    }
}
```

测试在随机输入上检验@ex:cip-gram-schmidt、$A = QR$和$Q^*Q = I$，以及线性相关列的误差。
