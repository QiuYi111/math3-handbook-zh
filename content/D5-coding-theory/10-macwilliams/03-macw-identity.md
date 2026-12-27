---
title: 麦克威廉斯恒等式
---

长度为7的单纯码的权枚举式为$x^7 + 7x^3y^4$，其对偶码，即汉明码，具有$x^7 + 7x^4y^3 + 7x^3y^4 + y^7$。根据下一条定理，第一个多项式决定了第二个多项式。

::: theorem thm:macw-identity (麦克威廉斯恒等式)
设$C$是长度为$n$、定义在$\mathbb{F}_q$上的线性码。则
$$ W_{C^{\perp}}(x, y) = \frac{1}{|C|} \, W_C\bigl( x + (q - 1)y, \; x - y \bigr) . $$ {#eq:macw-identity}
这是**麦克威廉斯恒等式**。
:::

::: proof
设$\chi$为$\mathbb{F}_q$的一个非平凡加法特征，令$f(v) = x^{n - \operatorname{wt}(v)} y^{\operatorname{wt}(v)}$表示$v \in \mathbb{F}_q^n$。我们来计算
$$ S = \sum_{u \in C} \sum_{v \in \mathbb{F}_q^n} \chi(u \cdot v) \, f(v) $$ {#eq:macw-double-sum}
有二种方法。首先对$u$求和。由@prop:macw-code-sum可知，仅剩下词语$v \in C^{\perp}$，每个词的系数为$|C|$。所以$S = |C| \, W_{C^{\perp}}(x, y)$。

现在固定 $u$，并对 $v$求和。令 $g(0) = x$ 和 $g(b) = y$ 为 $b \ne 0$。然后 $f(v) = \prod_j g(v_j)$ 和 $\chi(u \cdot v) = \prod_j \chi(u_j v_j)$，所以
$$ \sum_{v \in \mathbb{F}_q^n} \chi(u \cdot v) f(v) = \prod_{j=1}^{n} \Bigl( \sum_{b \in \mathbb{F}_q} \chi(u_j b) \, g(b) \Bigr) = \bigl( x + (q - 1)y \bigr)^{n - \operatorname{wt}(u)} (x - y)^{\operatorname{wt}(u)} . $$ {#eq:macw-word-transform}
此处因子为$x + (q - 1)y$当$u_j = 0$成立时。若$u_j \ne 0$，则$u_j b$遍历$\mathbb{F}_q$，步长为$b$。由@prop:macw-character-sum可知，值$\chi(u_j b)$与$b \ne 0$之和为$-1$，因子为$x - y$。对$u \in C$的求和为$W_C(x + (q - 1)y, x - y)$。
:::

::: lean thm:macw-identity
:::

对于$C = \{0\}$，公式给出$(x + (q - 1)y)^n$，即整个空间的权重生成函数。对代入操作两次得到$(qx, qy)$和$W_C(qx, qy) = q^n W_C(x, y)$。这与$(C^{\perp})^{\perp} = C$和$|C| \, |C^{\perp}| = q^n$一致。

::: example ex:macw-hamming (汉明码)
每一个非零的单纯码$r$在$\mathbb{F}_q$上的维数为$q^{r-1}$（@thm:hgol-simplex-weights）。因此，$\operatorname{Ham}(r, q)$的权重生成函数是
$$ \frac{1}{q^r} \Bigl[ \bigl( x + (q-1)y \bigr)^n + (q^r - 1) \bigl( x + (q-1)y \bigr)^{n - q^{r-1}} (x - y)^{q^{r-1}} \Bigr] . $$ {#eq:macw-hamming}
对于$q = 2$和$r = 3$，填入$x = 1$。$y^3$在$(1 + y)^7$中的系数是35，在$(1 + y)^3 (1 - y)^4 = (1 - y^2)^3 (1 - y)$中是3。因此$A_3 = (35 + 7 \cdot 3)/8 = 7$。@fig:macw-dual-pair展示了情况$r = 4$。对于$r = 7$，我们无需列出$2^{120}$单词即可找到$A_3 = 2667$。
:::

::: figure fig:macw-dual-pair {fig=d5-macw-dual-pair width=1}
左：长度为15的单纯码有15个权值为8的码字和码字0。右：其对偶码，即汉明码$[15, 11, 3]$，共有2048个码字。
:::

## 戈利码的权重

对于自对偶码，恒等式是对$W_C$本身的限制。对于扩展的戈莱码，它仅留下一种可能，这一结果由第3.5节和第3.6节通过计算机求得。

::: proposition prop:macw-golay-weights (扩展古德代码的权重)
权重分布的非零数值如下。

1. 对于$\mathcal{G}_{24}$：$A_0 = A_{24} = 1$，$A_8 = A_{16} = 759$和$A_{12} = 2576$。
2. 对于$\mathcal{G}_{12}$：$A_0 = 1$，$A_6 = 264$，$A_9 = 440$和$A_{12} = 24$。
:::

::: proof
1. 由@thm:hgol-golay24可知，该码是自对偶的，其权重属于$0, 8, 12, 16, 24$。所有权重均为偶数，因此字$11\dots1$与所有码字正交，并位于$\mathcal{G}_{24}$中。将该字加上去，可将权重为$i$的字映射到权重为$24 - i$的字。所以$A_{24} = 1$，且结合$a = A_8 = A_{16}$得$A_{12} = 4094 - 2a$。将$x = 1$代入恒等式，并比较$y^2$的系数。在$(1 + y)^{24-i} (1 - y)^i$中，该系数为$\frac{1}{2}((24 - 2i)^2 - 24)$，即$276, 20, -12, 20, 276$对$i = 0, 8, 12, 16, 24$成立。该码没有权重为2的字。所以$0 = 2 \cdot 276 + 2 \cdot 20a - 12(4094 - 2a) = 64a - 48576$，且$a = 759$。

2. 由@prop:hgol-ternary-self-dual和@thm:hgol-ternary-perfect可知，该码是自对偶的，其权值属于$0, 6, 9, 12$。它有$3^6 = 729$个码字，且没有权值为1或2的码字。在$(1 + 2y)^{12-i} (1 - y)^i$中，$y$与$y^2$的系数分别为$24, 6, -3, -12$和$264, 3, -6, 66$，对应于$i = 0, 6, 9, 12$。所以
$$ \begin{aligned} A_6 + A_9 + A_{12} &= 728 , \\ 24 + 6A_6 - 3A_9 - 12A_{12} &= 0 , \\ 264 + 3A_6 - 6A_9 + 66A_{12} &= 0 . \end{aligned} $$ {#eq:macw-g12}
这个方程组的行列式是$-729$，因此它有唯一解，这些数值满足该解。
:::

::: lean prop:macw-golay-weights
:::

@exr:macw-golay-punctured以相同的方法求出$\mathcal{G}_{23}$和$\mathcal{G}_{11}$的权重。

::: check chk:macw-identity
1. 设$C$为长度为$n$的二进制重复码。恒等式说明了$C^{\perp}$的情况，并指出这是何种码？
2. 一个二元线性码$C$具有$W_C = x^4 + 2x^2y^2 + y^4$。计算$W_{C^{\perp}}$。必须$C$是自对偶的吗？
3. 兰兰在证明@thm:macw-identity时，为何使用了$C$的线性性质？
:::
