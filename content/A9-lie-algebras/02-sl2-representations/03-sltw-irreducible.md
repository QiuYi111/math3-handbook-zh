---
title: 不可约模块
---

## 模块 V(m)

::: definition def:sltw-irreducible-module (模块 $V(m)$) {lean="none: Mathlib 不存在显式的模块 V(m) of sl2 with its standard basis"}
对于整数$m \ge 0$，$V(m)$是$x$和$y$在$\mathbb{C}$上的次数为$m$的齐次多项式模，配备运算符@eq:sltw-operators。其标准基为
$$ v_i = \frac{1}{i!} f^i x^m = \binom{m}{i} x^{m-i} y^i, \qquad i = 0, 1, \dots, m . $$ {#eq:sltw-standard-basis}
:::

第二个等式成立是因为$f^i x^m = m(m - 1) \cdots (m - i + 1)\, x^{m-i}y^i$。二项式系数不是$0$，因此$v_i$构成一组基，且$\dim V(m) = m + 1$。@fig:sltw-ladder展示了该基在$m = 4$下的作用。

::: figure fig:sltw-ladder {fig=a9-sltw-ladder width=0.95}
模块$V(4)$以标准基表示，权重如下$4, 2, 0, -2, -4$。$f$在向右箭头上的系数是$1, 2, 3, 4$。$e$在向左箭头上的系数是$4, 3, 2, 1$。
:::

## 分类

::: theorem thm:sltw-classification (兰兰在复数域上$\mathfrak{sl}_2$的不可约模) {lean="none: this library has only that the weight is a natural number, not the classification of the irreducible modules"}
1. 设$V$是$\mathfrak{sl}_2(\mathbb{C})$上的一个模，具有权重为$\lambda$的原始向量$v_0$。令$v_{-1} = 0$和$v_i = f^iv_0/i!$表示$i \ge 0$。那么对所有$i \ge 0$成立。
$$ h v_i = (\lambda - 2i) v_i, \qquad f v_i = (i + 1) v_{i+1}, \qquad e v_i = (\lambda - i + 1) v_{i-1} . $$ {#eq:sltw-action}
2. 若此外$\dim V$为有限值，则$\lambda$为整数$m \ge 0$。向量$v_0, \dots, v_m$线性无关，$v_i = 0$对$i > m$，且$v_0, \dots, v_m$的张成空间是$V$的一个不可约子模。
3. 对于每一个$m \ge 0$，模$V(m)$是不可约的；并且，$\mathfrak{sl}_2$上每个维数为$m + 1$的不可约模都同构于$V(m)$。
:::

::: proof
第1部分中，@lem:sltw-commutation的第一条规则给出$hf^iv_0 = f^i(h - 2i)v_0 = (\lambda - 2i)f^iv_0$。$f$的公式就是其定义：$fv_i = f^{i+1}v_0/i! = (i + 1)v_{i+1}$。对于$i \ge 1$，@eq:sltw-ef-primitive给出$ev_i = i(\lambda - i + 1)f^{i-1}v_0/i! = (\lambda - i + 1)v_{i-1}$，并且$ev_0 = 0$。

第2部分中，不等于$0$的向量$v_i$具有互不相同的权$\lambda - 2i$，因此它们线性无关。所以只有有限多个向量不等于$0$。若$v_i = 0$，则由关于$f$的公式可知$v_{i+1} = 0$。因此存在$m \ge 0$，使得$v_0, \dots, v_m$全部非零，并且$v_i = 0$对所有$i > m$成立。关于$i = m + 1$的$e$的公式写作$0 = ev_{m+1} = (\lambda - m)v_m$，又由$v_m \ne 0$得$\lambda = m$。根据@eq:sltw-action，$v_0, \dots, v_m$张成的空间$U$是一个子模。

设$W \ne 0$是$U$的一个子模，取$w = a_0v_0 + \dots + a_Nv_N$属于$W$，满足$a_N \ne 0$和$N \le m$。对其应用$e$共$N$次。含$i < N$的项趋于$0$，
$$ e^Nw = a_N\, m(m - 1) \cdots (m - N + 1)\, v_0 . $$ {#eq:sltw-climb}
该系数不是$0$，因为$N \le m$。所以$v_0 \in W$。进而对一切$i$有$v_i = f^iv_0/i! \in W$，且$W = U$。因此$U$是不可约的。

第3部分中，$x^m$是$V(m)$中权重为$m$的一个本原向量，第1部分从它构造出的向量构成标准基@eq:sltw-standard-basis。这些向量张成$V(m)$，所以由第2部分知$V(m)$不可约。设$V$是任意一个维数为$m + 1$的不可约模。由@prop:sltw-primitive-exists，它有一个本原向量$v_0$；由第2部分，其权重是某个整数$n \ge 0$，并且$v_0, \dots, v_n$张成一个不可约子模。由于$V$不可约，这个子模就是$V$。所以$n = m$。把$v_i$映到第$i$个标准基向量的线性映射$V \to V(m)$是双射，并且与$e$、$h$和$f$都交换；这是因为由@eq:sltw-action，两边对$\lambda = m$的作用方式相同。所以它是同构。
:::

所以，任何有限维模中权重为$m$的本原向量都会生成一个$V(m)$的副本。该副本的权重是$m, m - 2, \dots, -m$，每个权重空间都是$1$维的。由$v_0$生成的子模称为$v_0$的[弦]{.idx}。

::: example ex:sltw-v2-v4 (V(2) 和 V(4) 的矩阵)
在$V(2)$中，标准基是$v_0 = x^2$、$v_1 = 2xy$、$v_2 = y^2$。由@eq:sltw-action可知，算子的矩阵为
$$ e = \begin{bmatrix} 0 & 2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}, \qquad h = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -2 \end{bmatrix}, \qquad f = \begin{bmatrix} 0 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & 2 & 0 \end{bmatrix} . $$
这里 $ef = \operatorname{diag}(2, 2, 0)$ 和 $fe = \operatorname{diag}(0, 2, 2)$，所以 $ef - fe = h$。

在$V(4)$中，@eq:sltw-action使$ef$在$v_i$上是标量$(i + 1)(4 - i)$，使$fe$是标量$i(5 - i)$。这些值是$4, 6, 6, 4, 0$和$0, 4, 6, 6, 4$。它们的差$4, 2, 0, -2, -4$就是权重。
:::

::: algorithm alg:sltw-matrices (e、h 和 f 在 V(m) 上的矩阵)
输入：一个整数$m \ge 0$。输出：在标准基$v_0, \dots, v_m$下，$e$、$h$、$f$作为$V(m)$上算子的矩阵，元素均为整数。

1. 从三个大小为$m + 1$的零矩阵开始，行和列的编号从$0$到$m$。
2. 对于$i = 0, \dots, m$，把$m - 2i$放在$h$的$(i, i)$位置。
3. 对于$i = 1, \dots, m$，把$m - i + 1$放在$e$的$(i - 1, i)$位置，把$i$放在$f$的$(i, i - 1)$位置。
:::

```go file=examples/A9/sl2/sl2.go region=matrices
for i := 0; i <= m; i++ {
    h[i][i].SetInt64(int64(m - 2*i))
    if i > 0 {
        e[i-1][i].SetInt64(int64(m - i + 1)) // e v_i = (m-i+1) v_(i-1)
        f[i][i-1].SetInt64(int64(i))         // f v_(i-1) = i v_i
    }
}
```

程序包的测试检验$[e, f] = h$、$[h, e] = 2e$和$[h, f] = -2f$在$V(m)$上对$m \le 10$成立。

$h$ 在不可约模上的特征值是整数，尽管模的定义中并没有要求这一点。维度决定了不可约模。$\mathfrak{sl}_2$ 的伴随模是不可约的，因为 $\mathfrak{sl}_2$ 是单的（@thm:lalg-sl2-simple），且其维度为 $3$，因此它是 $V(2)$。@exr:sltw-adjoint 在其中找到了标准基。

::: check chk:sltw-irreducible
1. 将$e$和$f$的矩阵写在$V(1)$上，并与@eq:lalg-efh进行比较。
2. 一个有限维不可约模能否同时具有权重$3$和$2$？
3. 一个有限维模有一个权重为$6$的本原向量。你能对它的维数作出什么结论？
:::
