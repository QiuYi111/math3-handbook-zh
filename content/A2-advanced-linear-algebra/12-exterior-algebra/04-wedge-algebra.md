---
title: 外代数
---

到目前为止，我们已经讨论了向量的楔积。一个$k$-向量和一个$l$-向量也可以做楔积，结果是一个$(k + l)$-向量。有了这种乘积，所有次数的外幂就构成一个代数。

::: proposition prop:wedge-product-exists ($k$-向量和$l$-向量的楔积) {lean="none: Mathlib has the wedge map of exterior powers, but this library has not stated its uniqueness for the book's exterior power yet"}
设 $k, l \ge 0$。存在唯一一个双线性映射 $\Lambda^k V \times \Lambda^l V \to \Lambda^{k+l} V$，记为 $(\alpha, \beta) \mapsto \alpha \wedge \beta$，
$$ (v_1 \wedge \dots \wedge v_k) \wedge (w_1 \wedge \dots \wedge w_l) = v_1 \wedge \dots \wedge v_k \wedge w_1 \wedge \dots \wedge w_l $$
对所有$v_1, \dots, v_k, w_1, \dots, w_l \in V$成立。当$k = 0$或$l = 0$时，它就是乘以一个数。
:::

::: proof
固定$w_1, \dots, w_l$时，映射$(v_1, \dots, v_k) \mapsto v_1 \wedge \dots \wedge v_k \wedge w_1 \wedge \dots \wedge w_l$是$k$-线性的且是交错的，所以由@def:wedge-exterior-power得到$\Lambda^k V$上的线性映射$L_w$。固定$\alpha$时，映射$(w_1, \dots, w_l) \mapsto L_w(\alpha)$是$l$-线性的且是交错的，其普遍性质给出$\Lambda^l V$上的线性映射$M_\alpha$。令$\alpha \wedge \beta = M_\alpha(\beta)$。这个映射是唯一的，因为楔积张成$\Lambda^k V$和$\Lambda^l V$。
:::

::: definition def:wedge-exterior-product (外积) {lean="none: the definition is the map of the statement on the wedge of a k-vector and an l-vector, which this library has not stated yet"}
@prop:wedge-product-exists中的映射是$k$-向量与$l$-向量的**外积**，又称楔积。
:::

::: proposition prop:wedge-product-rules (楔积的法则) {lean="none: the statement uses the wedge of a k-vector and an l-vector, which this library has not stated yet"}
设 $\alpha \in \Lambda^k V$、$\beta \in \Lambda^l V$ 和 $\gamma \in \Lambda^m V$。

1. 乘积是结合的：$(\alpha \wedge \beta) \wedge \gamma = \alpha \wedge (\beta \wedge \gamma)$。
2. 乘积满足分次交换律：$\beta \wedge \alpha = (-1)^{kl} \, \alpha \wedge \beta$。
3. 如果$k$是奇数且$1 + 1 \ne 0$在$F$中，则$\alpha \wedge \alpha = 0$。
4. 对于$\{1, \dots, n\}$的子集$S$和$T$，若$S$与$T$相交，则$e_S \wedge e_T = 0$。否则有$e_S \wedge e_T = (-1)^m e_{S \cup T}$，其中$m$是满足$(s, t)$且$s \in S$、$t \in T$、$s > t$的数对个数。
:::

::: proof
第 1 和第 2 部分中的三个乘积都是双线性或三线性的，而且楔积张成每一个$\Lambda^j V$，所以只需考察$\alpha = v_1 \wedge \dots \wedge v_k$、$\beta = w_1 \wedge \dots \wedge w_l$和$\gamma = x_1 \wedge \dots \wedge x_m$这些楔积的情形。此时第 1 部分两边就是全部$k + l + m$个向量按原顺序的楔积。对于第 2 部分，用$k$次相邻交换把$w_1$移到$v_1 \wedge \dots \wedge v_k \wedge w_1 \wedge \dots \wedge w_l$的最前面，再用$k$次交换把$w_2$移到第二位，依此类推。每次交换都改变符号，共有$kl$次。第 3 部分由第 2 部分取$\beta = \alpha$得出：$\alpha \wedge \alpha = -\alpha \wedge \alpha$，所以$2\, \alpha \wedge \alpha = 0$。第 4 部分中，公共下标给出重复向量，楔积为 0。若$S$和$T$不相交，就把$e_{s_1} \wedge \dots \wedge e_{s_k} \wedge e_{t_1} \wedge \dots \wedge e_{t_l}$的下标排序，将每个$e_t$向左移动，越过那些满足$s > t$的$e_s$。每一对这样的下标只交换一次。
:::

第 4 部分对计算机来说已经足够。一个$k$-向量是一列$\binom{n}{k}$个数，函数`Wedge`作用于`examples/A2/exterior`，按第 4 部分的符号规则把两个列表相乘。它借助下面的函数`merge`求出$S \cup T$，该函数归并两个已排序的列表，并在归并过程中统计满足$s > t$的数对个数。

```go file=examples/A2/exterior/exterior.go region=merge
// merge sorts the concatenation of s and t. It returns the union, the
// sign of the sorting permutation, and false if s and t meet.
func merge(s, t []int) ([]int, float64, bool) {
    u := make([]int, 0, len(s)+len(t))
    sign := 1.0
    i, j := 0, 0
    for i < len(s) || j < len(t) {
        switch {
        case j == len(t) || (i < len(s) && s[i] < t[j]):
            u = append(u, s[i])
            i++
        case i == len(s) || t[j] < s[i]:
            // t[j] jumps over the len(s)-i elements of s still waiting.
            if (len(s)-i)%2 == 1 {
                sign = -sign
            }
            u = append(u, t[j])
            j++
        default:
            return nil, 0, false
        }
    }
    return u, sign, true
}
```

::: pitfall pit:wedge-square (2-向量乘自身)
@prop:wedge-product-rules的第 3 部分只对奇数$k$成立。单个楔积$u \wedge v$的平方为 0，但多个楔积之和的平方可以不为 0。对于$\Lambda^2 F^4$中的$\omega = e_1 \wedge e_2 + e_3 \wedge e_4$，有
$$ \omega \wedge \omega = e_1 \wedge e_2 \wedge e_3 \wedge e_4 + e_3 \wedge e_4 \wedge e_1 \wedge e_2 = 2\, e_1 \wedge e_2 \wedge e_3 \wedge e_4 , $$
由第二部分，@sec:wedge-plucker用这一点说明：$\omega$不是两个向量的楔积。
:::

## 一个适用于所有次数的代数

::: definition def:wedge-exterior-algebra (外代数)
设$V$是一个$n$维向量空间。$V$的**外代数**是直和
$$ \Lambda V = \Lambda^0 V \oplus \Lambda^1 V \oplus \dots \oplus \Lambda^n V $$
其乘法由@def:wedge-exterior-product的楔积经双线性延拓得到：$(\sum_k \alpha_k) \wedge (\sum_l \beta_l) = \sum_{k, l} \alpha_k \wedge \beta_l$，其中当$k + l > n$时$\alpha_k \wedge \beta_l = 0$。$\Lambda^k V$中的元素是次数为$k$的齐次元素。
:::

::: lean def:wedge-exterior-algebra
:::

由@prop:wedge-product-rules可知，$\Lambda V$上的乘法结合且双线性，且$1 \in \Lambda^0 V$是单位元。因此$\Lambda V$是有单位元的结合代数。它的维数是$2^n$，基为$e_S$，其中每个基对应$\{1, \dots, n\}$的一个子集（@fig:wedge-subsets）。由第二部分，偶次元素与所有元素都可交换。

## 一个检验判定线性无关

@prop:wedge-alternating-rules的第4部分指出，线性相关向量的楔积为0。反过来也成立，这把关于向量所有组合的问题变成了一个计算。

::: theorem thm:wedge-independence (用一个楔积判定线性无关) {lean="none: this library has only one direction, not that independent vectors have a nonzero wedge"}
设$V$是有限维的。向量$v_1, \dots, v_k \in V$线性无关，当且仅当$v_1 \wedge \dots \wedge v_k \ne 0$。
:::

::: proof
如果这些向量线性相关，由@prop:wedge-alternating-rules第4部分，它们的楔积为0。如果它们线性无关，将其扩充为$V$的一个基$v_1, \dots, v_n$。根据@thm:wedge-basis，对这一基，$v_1 \wedge \dots \wedge v_k = e_{\{1, \dots, k\}}$是$\Lambda^k V$的一个基元素，因此不为0。
:::

用坐标表示，$[v_1 \; \cdots \; v_k]$的秩为$k$，当且仅当它的某个$k \times k$阶子式不为0。

::: corollary cor:wedge-span (判断向量是否在张成空间中) {lean="none: the statement uses the wedge of a vector and a k-vector, which this library has not stated yet"}
设$v_1, \dots, v_k$线性无关，且$\omega = v_1 \wedge \dots \wedge v_k$。向量$v$在$v_1, \dots, v_k$的张成空间中，当且仅当$v \wedge \omega = 0$。
:::

::: proof
向量$v$在张成空间中，当且仅当$v, v_1, \dots, v_k$线性相关，因为$v_1, \dots, v_k$线性无关。由@thm:wedge-independence，这当且仅当$v \wedge v_1 \wedge \dots \wedge v_k = 0$。
:::

::: example ex:wedge-plane-equation (由楔积求平面的方程)
在@ex:wedge-r3中，$\omega = u \wedge v = e_1 \wedge e_2 + 3\, e_1 \wedge e_3 + 6\, e_2 \wedge e_3$对$u = (1, 2, 0)$和$v = (0, 1, 3)$成立。对$w = (x, y, z)$，@prop:wedge-product-rules第4部分给出$w \wedge e_1 \wedge e_2 = z\, e_{123}$、$w \wedge e_1 \wedge e_3 = -y\, e_{123}$和$w \wedge e_2 \wedge e_3 = x\, e_{123}$，其中$e_{123} = e_1 \wedge e_2 \wedge e_3$。所以
$$ w \wedge \omega = (6x - 3y + z)\, e_1 \wedge e_2 \wedge e_3 , $$
由@cor:wedge-span，由$u$和$v$张成的平面是$6x - 3y + z = 0$。向量$(6, -3, 1)$是叉积$u \times v$，@sec:wedge-volume对此作了解释。
:::

::: check chk:wedge-algebra
1. 在$\Lambda^3 F^4$的基$e_S$下写出$(e_1 + e_4) \wedge e_2 \wedge e_3$。
2. 求$\Lambda F^4$中的$e_{\{2, 4\}} \wedge e_{\{1, 3\}}$。
3. $(1, 1, 0)$、$(0, 1, 1)$和$(1, 0, -1)$线性无关吗？用一个楔积作答。
4. $\Lambda F^5$的维数是多少？偶次部分的维数呢？
:::
