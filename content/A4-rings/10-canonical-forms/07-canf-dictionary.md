---
title: 两个定理，同一个证明
---

A3证明了有限生成阿贝尔群的结构定理（@thm:fab-structure），A2证明了有理标准形和若尔当标准形。第9章证明了一个在主理想整环上都成立的定理。在$\mathbb{Z}$上，它就是A3的定理；在$F[x]$上，把它用于$V_T$，就是A2的定理。因此，两边的每个概念都有一一对应的“伙伴”。

| 阿贝尔群，在$\mathbb{Z}$上 | 线性算子，在$F[x]$上 |
| --- | --- |
| 一个整数 $n > 0$ | 一个首一多项式 $f$ |
| 一个素数 $p$ | 一个首一不可约多项式 $q$ |
| 有限阿贝尔群 $G$ | 算子的模 $V_T$ |
| 循环群 $\mathbb{Z}/n$ | $F[x]/(f)$，其中 $x$ 通过伴随矩阵 $C(f)$ 作用 |
| 阶 $\lvert G \rvert$ | 特征多项式 $\chi_T$ |
| $G$的指数 | 极小多项式 $m_T$ |
| 元素的阶 | 向量的最小多项式 $m_{T,v}$ |
| $G$是循环群：指数等于阶 | $T$是循环群：$m_T = \chi_T$ |
| $G$的 $p$-部分 | 对大的 $k$，主分量 $\ker q(T)^k$ |
| $\mathbb{Z}/p^k$ | $C(q^k)$，或当 $q = x - \lambda$ 时的 $J_k(\lambda)$ |
| $G$的不变因子 | $T$的相似不变量 |
| $G$的初等因子 | $T$的初等因子 |
| 阶为$p^n$的群 | 幂零的 $n \times n$ 矩阵，其中 $q = x$ |

每一行各来自一个证明。$G = \bigoplus \mathbb{Z}/(d_i)$的阶是$d_1 \cdots d_t$，且$\chi_T = d_1 \cdots d_s$可由@thm:canf-cayley-hamilton得到。$G$的指数是$d_t$（@prop:fab-exponent-element），且$m_T = d_s$。这两个命题都是@prop:snf-annihilator。A2（@thm:minp-primary-decomposition）的主分量是各 $p$-部分，因为二者都是 @prop:snf-crt-split 中同一不可约元素的直和项。@fig:canf-dictionary把两栏并排放在一起。

::: figure fig:canf-dictionary {fig=a4-canf-dictionary width=0.95}
有限阿贝尔群与算子之间的对应关系。左：$\mathbb{Z}$中的概念。右：$F[x]$中的对应对象。中间列是第九章证明该行双侧结果的定理名称。
:::

最后一行给出一个计数。阶为$p^n$的阿贝尔群是群 $\mathbb{Z}/p^{e_i}$ 的直和，其中 $e_1 \geq e_2 \geq \dots$ 且 $\sum e_i = n$。一个幂零的 $n \times n$ 矩阵满足$\chi = x^n$，其初等因子是幂 $x^{e_i}$，其中 $\sum e_i = n$。两边的类都对应于 $n$ 的划分。

::: example ex:canf-dictionary (4阶的p，尺寸为4)
$4$的划分是$4$、$3 + 1$、$2 + 2$、$2 + 1 + 1$和$1 + 1 + 1 + 1$。因此，存在$5$个阶为$p^4$的阿贝尔群（至同构意义下）（@prop:fab-count-p-power）：
$$ \mathbb{Z}/p^4, \quad \mathbb{Z}/p^3 \oplus \mathbb{Z}/p, \quad \mathbb{Z}/p^2 \oplus \mathbb{Z}/p^2, \quad \mathbb{Z}/p^2 \oplus (\mathbb{Z}/p)^2, \quad (\mathbb{Z}/p)^4 . $$
每个域上，有 $5$ 个 $4 \times 4$ 幂零矩阵（至相似意义下）。
$$ J_4(0), \quad J_3(0) \oplus J_1(0), \quad J_2(0) \oplus J_2(0), \quad J_2(0) \oplus J_1(0)^{\oplus 2}, \quad 0 . $$
划分 $2 + 2$ 给出 $\mathbb{Z}/p^2 \oplus \mathbb{Z}/p^2$ 和矩阵 $N_1$ 的 @ex:canf-similar-pair。划分 $2 + 1 + 1$ 给出 $N_2$。群中满足 $p$ 的零化元素有 $p^{\,\text{number of parts}}$ 个，与矩阵核的维数一致，即部分的个数。
:::

字典有其局限。环$\mathbb{Z}/p$是一个含$p$个元素的域，但$F[x]/(q)$是$F$上的维数为$\deg q$的域，当$F$无限时，它也无限。群的阶是一个数，而它的对应物是一个多项式，其次数是一个维数。$\mathbb{Z}$的单位是$\pm 1$，而$F[x]$的单位是所有非零常数。每一种选择都有其原因：一边是正生成元，另一边是首一多项式。

::: pitfall
字典匹配的是模，而不是其元素一一对应。群 $\mathbb{Z}/4$ 有 $4$ 个元素，而它的对应物 $F[x]/(x^2)$ 对于 $F = \mathbb{Q}$ 则有无穷多个。对应的是子模的模式以及结构定理中的不变量。
:::

::: check chk:canf-dictionary
1. 群 $\mathbb{Z}/2 \oplus \mathbb{Z}/4$（其中 $p = 2$ 且 $q = x$）对应哪个算子？
2. 把“有限阿贝尔群中有一个元素的阶等于指数”这一事实翻译成算子的语言。
3. 有多少个阶为$p^3$的阿贝尔群？有多少个 $3 \times 3$ 幂零矩阵（至相似意义下）？
:::
