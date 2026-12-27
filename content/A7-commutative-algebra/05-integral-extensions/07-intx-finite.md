---
title: 整闭包的有限性
---

由@prop:intx-quadratic知，$\mathbb{Z}$在$\mathbb{Q}(\sqrt d)$中的整闭包有一组含两个元素的$\mathbb{Z}$-基。本节证明每个数域都有这样的有限基，更一般地，整闭包是有限模（@thm:intx-finite-closure）。工具是A5（A5，@def:fext-norm-trace）中的域迹，它把域的一组基变成对偶基，从而限制整闭包。证明分三步，每步是一个引理。全文中，$K$是分式域，$L/K$是有限扩张，$n = [L : K]$，$\operatorname{Tr}$是从$L$到$K$的迹。

::: lemma lem:intx-denominators (去分母)
设$A$是整环，其分式域为$K$，且$L/K$是代数扩张。对每个$y \in L$，存在非零的$a \in A$，使$ay$在$A$上整。因此$L$有一组$K$-基，它位于$A$在$L$中的整闭包内。
:::

::: proof
设$y^m + c_1 y^{m-1} + \dots + c_m = 0$，其中$c_i \in K$，并设$a \ne 0$是公分母，于是所有$ac_i \in A$。乘以$a^m$得
$$ (ay)^m + (ac_1)(ay)^{m-1} + (a^2 c_2)(ay)^{m-2} + \dots + a^m c_m = 0 , $$
一个关于$A$的首一方程。对于基，将$L$的任意一个$K$-基中的每一个向量乘以这样的$a$。
:::

::: lean lem:intx-denominators
:::

::: lemma lem:intx-trace-integral (整元素的迹)
设$A$是整闭整环，其分式域为$K$，且$L/K$是有限扩张。若$y \in L$在$A$上整，则$\operatorname{Tr}(y) \in A$。
:::

::: proof
设$m_y$为$y$在$K$上的极小多项式，次数为$r$，且设$s = [L : K(y)]$。选取$L$的一组$K(y)$-基$e_1, \dots, e_s$。则$L$是子空间$K(y)e_j$的直和，且乘以$y$把每个子空间映到自身。在每个子空间上，它关于基$e_j, ye_j, \dots, y^{r-1}e_j$的矩阵是$m_y$的友矩阵，见由A5，@prop:fext-operator-minpoly。所以$\mu_y$在$L$上的特征多项式是$m_y^s$，且$\operatorname{Tr}(y) = -s u_1$，其中$u_1$是$x^{r-1}$在$m_y$中的系数。由@lem:intx-minpoly，$m_y \in A[x]$，所以$\operatorname{Tr}(y) \in A$。
:::

::: lean lem:intx-trace-integral
:::

对于$\mathbb{Q}(\sqrt{-3})$中的$y = \omega$，$m_\omega = x^2 - x + 1$给出$\operatorname{Tr}(\omega) = 1$。对于并非整的$y = 1/2$，$\operatorname{Tr}(1/2) = 1 \in \mathbb{Z}$也成立，所以该引理的逆命题不成立。

## 迹形式

$L/K$的*迹形式*是$L$上的$K$-双线性型$(x, y) \mapsto \operatorname{Tr}(xy)$。对$L$的一组$K$-基$w_1, \dots, w_n$，其矩阵为$G = (\operatorname{Tr}(w_i w_j))$，该基的*判别式*为
$$ \operatorname{disc}(w_1, \dots, w_n) = \det\bigl( \operatorname{Tr}(w_i w_j) \bigr)_{i, j} . $$ {#eq:intx-discriminant}
如果$w'_i = \sum_j p_{ij} w_j$是另一个基，该形式的矩阵变为$PGP^{\mathsf T}$，所以
$$ \operatorname{disc}(w'_1, \dots, w'_n) = \det(P)^2 \operatorname{disc}(w_1, \dots, w_n) . $$ {#eq:intx-disc-change}

::: lemma lem:intx-trace-form (迹形式是非退化的)
设$L/K$是有限可分的。则$L$的每一组$K$-基的判别式都非零。
:::

::: proof
由@eq:intx-disc-change，只需对一组基证明。由本原元定理（A5，@thm:sepn-primitive-element），对某个$\alpha$有$L = K(\alpha)$。取基$1, \alpha, \dots, \alpha^{n-1}$。设$\alpha_1, \dots, \alpha_n$是$m_\alpha$在分裂域$M$中的根。它们两两不同，因为$L/K$是可分的。由A5，@prop:fext-operator-minpoly，$\mu_\alpha$的特征多项式是$m_\alpha$。在$M$上，算子$\mu_\alpha$有$n$个互不相同的特征值$\alpha_i$，所以它可对角化，且$\mu_\alpha^h = \mu_{\alpha^h}$的特征值为$\alpha_i^h$。因此
$$ \operatorname{Tr}(\alpha^h) = \alpha_1^h + \dots + \alpha_n^h . $$
设$V$为范德蒙德矩阵，其元素为$V_{ij} = \alpha_i^{j}$（$1 \le i \le n$，$0 \le j \le n - 1$）。则$\operatorname{Tr}(\alpha^{j}\alpha^{l}) = \sum_i \alpha_i^{j}\alpha_i^{l}$是$V^{\mathsf T}V$的$(j, l)$元。因此判别式为$\det(V)^2 = \prod_{i < j} (\alpha_j - \alpha_i)^2$，且不为零。
:::

::: lean lem:intx-trace-form
:::

这里需要可分性。对于$K = \mathbb{F}_p(t)$和$L = K(t^{1/p})$，$L$中每个元素的迹都是$0$。$\alpha = t^{1/p}$的每个幂要么属于$K$，其迹为$p\,\alpha^h = 0$；要么极小多项式为$x^p - t^h$，其迹为$0$。

## 定理

::: theorem thm:intx-finite-closure (整闭包是有限的)
设$A$是整闭的诺特整环，其分式域为$K$，$L/K$是有限可分扩张。则$A$在$L$中的整闭包$B$是有限$A$-模。特别地，$B$是诺特环。
:::

::: proof
由@lem:intx-denominators可知，$L$在$B$中有一个$K$-基$w_1, \dots, w_n$。由@lem:intx-trace-form可知，把$y$映到$x \mapsto \operatorname{Tr}(xy)$的映射$L \to \operatorname{Hom}_K(L, K)$是单射。两个空间的维数都是$n$，所以它是双射。因此，$L$有对偶基$w_1^*, \dots, w_n^*$，满足$\operatorname{Tr}(w_i w_j^*) = 1$（当$i = j$时），否则为$0$。

设$b \in B$，并把$b = \sum_j c_j w_j^*$写成$c_j \in K$的形式。则$\operatorname{Tr}(b w_i) = c_i$。因为$b w_i \in B$在$A$上整，@lem:intx-trace-integral给出$c_i \in A$。所以
$$ B \subseteq A w_1^* + \dots + A w_n^* , $$
一个有限生成$A$-模。因为$A$是诺特环，它的子模$B$也有限生成（A4，@prop:noeth-fg-module）。$B$的每个理想都是$B$的$A$-子模，所以也有限生成，因此$B$是诺特环。
:::

::: lean thm:intx-finite-closure
:::

对于$A = \mathbb{Z}$和数域$L$，$B$是*整数环*$\mathcal{O}_L$。它是秩为$n$的自由$\mathbb{Z}$-模的子模，并且包含基$w_i$，所以它是秩为$n$的自由模（A4，@thm:snf-submodule-free）。第10章将表明$\mathcal{O}_L$是戴德金整环，而这个定理正是给出它有限基的一步。

## 二次环的判别式

对于环$R \subseteq L$的一个$\mathbb{Z}$-基，判别式与基的选择无关。两个基相差一个整数矩阵$P$，其逆也是整数矩阵，因此$\det P = \pm 1$，而@eq:intx-disc-change给出相同的值。我们记作$\operatorname{disc} R$。

::: proposition prop:intx-discriminant (二次环的判别式)
设$d \ne 0, 1$为一个无平方因子整数。

1. $\operatorname{disc}\mathbb{Z}[\sqrt d] = 4d$.
2. 对于$d \equiv 1 \pmod 4$，$\operatorname{disc}\mathbb{Z}\bigl[\tfrac{1 + \sqrt d}{2}\bigr] = d$。
3. 如果$R' \subseteq R$的$\mathbb{Z}$-基包含$n$个元素，且$R'$在$R$中的索引为$m$，则$\operatorname{disc} R' = m^2 \operatorname{disc} R$。
:::

::: proof
1. $\operatorname{Tr}(1) = 2$、$\operatorname{Tr}(\sqrt d) = 0$和$\operatorname{Tr}(d) = 2d$，因此该矩阵是$\begin{pmatrix} 2 & 0 \\ 0 & 2d \end{pmatrix}$，其行列式为$4d$。
2. 对于$\omega = (1 + \sqrt d)/2$、$\operatorname{Tr}(\omega) = 1$和$\omega^2 = (1 + d + 2\sqrt d)/4$，其迹为$(1 + d)/2$。矩阵$\begin{pmatrix} 2 & 1 \\ 1 & (1 + d)/2 \end{pmatrix}$的行列式是$1 + d - 1 = d$。
3. $R'$的一组基是$P$乘以$R$的一组基，其中$P$是整数矩阵，满足$|\det P| = m$。要说明这一点，把$P$化为 Smith 正规形（A4，@thm:snf-smith）：指数$m$是对角项的乘积。应用@eq:intx-disc-change。
:::

::: lean prop:intx-discriminant
:::

$\mathbb{Z}$在$\mathbb{Q}(\sqrt d)$中的整闭包的判别式，当$d \equiv 1 \pmod 4$时为$d$，否则为$4d$。环$\mathbb{Z}[\sqrt{-3}]$的判别式为$\operatorname{disc} = -12 = 2^2 \cdot (-3)$，第3部分证实它在$\mathbb{Z}[\omega]$中的指数为2。判别式提供一种检验方法：若$\operatorname{disc} R$无平方因子，则$R$就是整数环，因为指数为$m > 1$的更大环会带来因子$m^2$。反之不成立：$\mathbb{Z}[i]$是整闭的，且$\operatorname{disc}\mathbb{Z}[i] = -4$。

对偶基可以用格点图来看（@fig:intx-trace）。取$\mathbb{Z}[i]$和$x = a + bi$，则$y = c + ei$，迹形式为$\operatorname{Tr}(xy) = 2(ac - be)$。$1, i$的对偶基是$1/2, -i/2$，对偶格$\tfrac12\mathbb{Z}[i]$包含$\mathbb{Z}[i]$，指数为$4 = |\operatorname{disc}\mathbb{Z}[i]|$。一般情形也成立：因为$w_i = \sum_j \operatorname{Tr}(w_i w_j) w_j^*$，从对偶基到基的矩阵是$G$，指数为$|\det G|$。

::: figure fig:intx-trace {fig=a7-intx-trace width=0.6}
迹形式为$\mathbb{Z}[i]$。实心点为$\mathbb{Z}[i]$。实心点与空心点合起来构成$y$的对偶格$\tfrac12\mathbb{Z}[i]$，对所有$x \in \mathbb{Z}[i]$满足$\operatorname{Tr}(xy) \in \mathbb{Z}$。箭头表示对偶基$1/2$和$-i/2$。阴影的单位正方形（不含上边和右边）包含对偶格的4个点，每个点对应$\mathbb{Z}[i]$的一个陪集。
:::

下面的程序用精确有理数运算，从迹形式算出二次环一个基的判别式。测试检查：$-4$对应$\mathbb{Z}[i]$，$-20$对应$\mathbb{Z}[\sqrt{-5}]$，$-12$对应$\mathbb{Z}[\sqrt{-3}]$，$-3$对应$\mathbb{Z}[\omega]$，$8$对应$\mathbb{Z}[\sqrt 2]$，$5$对应$\mathbb{Z}[(1 + \sqrt 5)/2]$。

::: algorithm alg:intx-discriminant (二次环的判别式)
输入：属于$\mathbb{Q}(\sqrt d)$的两个数$w_0, w_1$，它们构成一个环的$\mathbb{Z}$-基。输出：$\det(\operatorname{Tr}(w_i w_j))$。

```go file=examples/A7/integral/integral.go region=discriminant
var m [2][2]*big.Rat
for i := range 2 {
    for j := range 2 {
        m[i][j] = Trace(Mul(w[i], w[j])) // the trace form on the basis
    }
}
det := new(big.Rat).Mul(m[0][0], m[1][1])
return det.Sub(det, new(big.Rat).Mul(m[0][1], m[1][0]))
```
:::

::: check chk:intx-finite
1. 求$\operatorname{disc}\mathbb{Z}[2i]$，并与$\operatorname{disc}\mathbb{Z}[i]$比较。
2. 在$\mathbb{Q}(\sqrt 2)$中，求$1, \sqrt 2$在迹形式下的对偶基。
3. 为什么@lem:intx-trace-integral需要$A$是整闭的？试一试$A = \mathbb{Z}[\sqrt{-3}]$、$L = \mathbb{Q}(\sqrt{-3})$和$y = \omega$。
:::
