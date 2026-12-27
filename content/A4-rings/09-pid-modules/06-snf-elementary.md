---
title: 结构定理，初等因子形式
---

不变因子可以进一步分解。第七章的中国剩余定理将循环模$R/(d)$分解为若干部分，对应$d$的每一个不可约因子。

::: proposition prop:snf-crt-split (分解循环模)
设$R$为主理想整环，$d = u p_1^{e_1} \cdots p_k^{e_k}$，其中$u$是单位，$p_1, \dots, p_k$是不可约元，两两互不相伴，且$e_i \geq 1$。则
$$ R/(d) \cong R/(p_1^{e_1}) \oplus \dots \oplus R/(p_k^{e_k}) $$
作为$R$-模，有$a + (d) \mapsto (a + (p_1^{e_1}), \dots, a + (p_k^{e_k}))$。
:::

::: proof
对于$i \neq j$，元素$p_i^{e_i}$和$p_j^{e_j}$没有共同的不可约因子，因此由唯一分解可知它们的最大公因式为$1$。由@prop:ufd-pid-bezout得$(p_i^{e_i}) + (p_j^{e_j}) = R$，所以这些理想两两互素。它们的乘积为$(p_1^{e_1} \cdots p_k^{e_k}) = (d)$。由@thm:rcrt-crt，命题中的映射是环同构$R/(d) \to R/(p_1^{e_1}) \times \dots \times R/(p_k^{e_k})$。它保持加法和用$R$中元素做数乘，因此是$R$-模同构；有限多个模的乘积就是它们的直和。
:::

::: lean prop:snf-crt-split
:::

::: definition def:snf-elementary-divisors (模的初等因子)
设$M$是有限生成$R$-模，不变因子为$d_1, \dots, d_t$。把每个$d_i$写成单位乘以不可约元的幂$p^e$（$e \geq 1$）的乘积，这些不可约元两两互不相伴。所有这些$i$合在一起并计重数，其中出现的幂$p^e$就是模$M$的**初等因子**。每个初等因子在相差单位的意义下确定。
:::

::: theorem thm:snf-elementary (初等因子形式)
设$M$是主理想整环$R$上的有限生成模，秩为$s$。

1. $M \cong R^s \oplus R/(q_1) \oplus \dots \oplus R/(q_l)$，其中$q_1, \dots, q_l$是$M$的初等因子。
2. 设$q_1, \dots, q_l$为不可约元的任意幂$p^e$（$e \geq 1$）。对每个不可约元$p$（相差相伴元视为同一个），把$q_j$中$p$的幂的指数列出为$a_1(p) \geq a_2(p) \geq \dots$，列表末尾以后的项取$a_i(p) = 0$。设$t$为这类列表的最大长度，并令
$$ d_{t + 1 - i} = \prod_p p^{a_i(p)} \qquad (1 \leq i \leq t) . $$
则$d_1 \mid d_2 \mid \dots \mid d_t$，没有$d_i$是单位，且$R/(q_1) \oplus \dots \oplus R/(q_l) \cong R/(d_1) \oplus \dots \oplus R/(d_t)$。
:::

::: proof
第一部分：由@thm:snf-structure，$M \cong R^s \oplus R/(d_1) \oplus \dots \oplus R/(d_t)$。用@prop:snf-crt-split分解每个$R/(d_i)$。

第二部分：对每个$p$，指数递减，因此$a_{i+1}(p) \leq a_i(p)$，且$d_{t - i}$整除$d_{t + 1 - i}$。某个$p$的列表长度为$t$，所以对一切$i \leq t$有$a_i(p) \geq 1$，且$p$整除每个$d_i$。因此没有$d_i$是单位。由@prop:snf-crt-split，$R/(d_{t + 1 - i})$是满足$a_i(p) \geq 1$的各$R/(p^{a_i(p)})$的直和。把所有$i$合在一起，每个$q_j$恰好出现一次。
:::

因此两种形式包含同样的信息。从不变因子转到初等因子时，把每个$d_i$分解因式。转回来时，把每个素数的幂排成一行，最长的幂放在右边，再把各列相乘。@fig:snf-two-forms-table以阶为$720$的群为例说明了这一点。

::: figure fig:snf-two-forms-table {fig=a4-snf-two-forms-table width=0.75}
从初等因子求不变因子，以初等因子为$2, 2, 4, 3, 3, 5$的阿贝尔群为例。每一行放一个素数的幂，最大的排在右边，空位视为$1$。三列的乘积就是不变因子$2$、$6$和$60$，且$2 \cdot 6 \cdot 60 = 720$。
:::

::: example ex:snf-order-720 (阶为720的阿贝尔群)
由于$720 = 2^4 \cdot 3^2 \cdot 5$，阶为$720$的阿贝尔群的初等因子中，$2$的幂的指数之和为$4$，$3$的幂的指数之和为$2$，还有一个幂$5$。把$4$分成若干部分的方法有$5$种，把$2$分成若干部分的方法有$2$种，所以这样的群有$10$个，这与A3中@prop:fab-count-p-power的计数一致。表中给出了每个群的两种形式。

| 初等因子 | 不变因子 |
| --- | --- |
| $16, 9, 5$ | $720$ |
| $16, 3, 3, 5$ | $3, 240$ |
| $2, 8, 9, 5$ | $2, 360$ |
| $2, 8, 3, 3, 5$ | $6, 120$ |
| $4, 4, 9, 5$ | $4, 180$ |
| $4, 4, 3, 3, 5$ | $12, 60$ |
| $2, 2, 4, 9, 5$ | $2, 2, 180$ |
| $2, 2, 4, 3, 3, 5$ | $2, 6, 60$ |
| $2, 2, 2, 2, 9, 5$ | $2, 2, 2, 90$ |
| $2, 2, 2, 2, 3, 3, 5$ | $2, 2, 6, 30$ |

只有第一行的群是循环群。@sec:snf-uniqueness表明这十个群两两不同构。
:::

在$F[x]$上，初等因子是不可约多项式的幂。在$\mathbb{C}$上，每一个不可约多项式都是$x - \lambda$，至多相差一个单位，因此$V_A$的初等因子是幂$(x - \lambda)^e$。每一个对应于特征值$\lambda$的一个若尔当块，大小为$e$，这就是第10章如何恢复若尔当标准形的方式。

## 计算结构

在$\mathbb{Z}$上，整个计算都是机械的。

::: algorithm alg:snf-structure (整数上的模的结构)
输入：一个$n \times k$整数矩阵$A$。输出：$\mathbb{Z}^n / A\mathbb{Z}^k$的秩、不变因子和初等因子。

1. 用@alg:snf-smith求$A$的Smith标准形$\operatorname{diag}(d_1, \dots, d_r, 0, \dots)$
2. 秩为$s = n - r$
3. 不变因子是满足$d_i > 1$的$d_i$
4. 把每个不变因子分解成素数幂；这些就是初等因子
:::

程序包中的函数`StructureOf`执行这一过程。它用试除法分解，适合不变因子较小的例子。

```go file=examples/A4/smith/structure.go region=structure
// StructureOf reads the structure of Z^n / A Z^k from the Smith form of A.
func StructureOf(a [][]int64) Structure {
    n := len(a)
    s := Smith[*big.Int](Int{}, Ints(a))
    st := Structure{Free: n - s.Rank}
    for _, d := range s.Diagonal() {
        if d.Cmp(big.NewInt(1)) == 0 {
            continue // Z/(1) = 0 adds nothing
        }
        st.Invariant = append(st.Invariant, d)
        for _, pe := range primePowers(d) {
            st.Elementary = append(st.Elementary, pe)
        }
    }
    sort.Slice(st.Elementary, func(i, j int) bool {
        x, y := st.Elementary[i], st.Elementary[j]
        if c := x[0].Cmp(y[0]); c != 0 {
            return c < 0
        }
        return x[1].Cmp(y[1]) < 0
    })
    return st
}

// primePowers splits d > 1 into the prime powers p^e of the Chinese
// remainder theorem, by trial division.
func primePowers(d *big.Int) [][2]*big.Int {
    var out [][2]*big.Int
    m := new(big.Int).Set(d)
    for p := big.NewInt(2); new(big.Int).Mul(p, p).Cmp(m) <= 0; p = new(big.Int).Add(p, big.NewInt(1)) {
        e := 0
        for new(big.Int).Mod(m, p).Sign() == 0 {
            m.Quo(m, p)
            e++
        }
        if e > 0 {
            out = append(out, [2]*big.Int{new(big.Int).Set(p), big.NewInt(int64(e))})
        }
    }
    if m.Cmp(big.NewInt(1)) > 0 {
        out = append(out, [2]*big.Int{m, big.NewInt(1)})
    }
    return out
}
```

对于$A = \operatorname{diag}(4, 6)$，它返回秩$0$、不变因子$2, 12$和初等因子$2, 4, 3$，后者以数对$(2, 1)$、$(2, 2)$和$(3, 1)$的形式列出。

::: check chk:snf-elementary
1. 求$\mathbb{Z}/12 \oplus \mathbb{Z}/18$的不变因子和初等因子。
2. 求初等因子为$2, 4, 8, 3, 9$的阿贝尔群的不变因子，并验证它的阶。
3. 求$\mathbb{Q}[x]$-模$\mathbb{Q}[x]/(x^3 - x)$的初等因子。
:::
