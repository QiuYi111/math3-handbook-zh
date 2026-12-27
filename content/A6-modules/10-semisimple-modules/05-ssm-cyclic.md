---
title: 循环群的群代数
---

## 群代数在什么情况下是半单的？

设$C_n = \langle g \rangle$是阶为$n$的循环群，$k$是一个域。由第一章$k[C_n] \cong k[x]/(x^n - 1)$，其中$g \mapsto x$（@def:lmod-group-algebra）。一个$k[C_n]$-模是向量空间$V$，带有算子$A$（即$g$的作用），使得$A^n = I$（@prop:lmod-group-action）。其子模就是$A$-不变子空间。因此关于算子的结果都适用。

::: theorem thm:ssm-cyclic-group (循环群的群代数) {lean="none: this library has only one direction of part 1, and not the splitting over the rational numbers"}
设$k$为一个域，$n \geq 1$。

1. $k[C_n]$是其自身上的半单模，当且仅当$\operatorname{char} k$不能整除$n$。
2. 若$\operatorname{char} k \nmid n$，则每个$k$上有限维的$k[C_n]$-模都是半单的。
3. 在$\mathbb{Q}$上，$\mathbb{Q}[C_n] \cong \prod_{d \mid n} \mathbb{Q}[x]/(\Phi_d)$。这些因子是维数为$\varphi(d)$的域，作为$\mathbb{Q}[C_n]$-模都是简单模，且彼此不同构。
:::

这里$\Phi_d$是分圆多项式，它是$x - \zeta$的乘积，其中$\zeta$取遍阶恰好为$d$的复单位根。证明回顾了我们需要的关于它的事实。

::: proof
1. 设 $f = x^n - 1$。在 $k[x]/(f)$ 上乘以 $x$ 是一个算子，其最小多项式为 $f$，因为 $(f)$ 是模 $k[x]/(f)$ 的消去式（@prop:canf-annihilator-minpoly）。它在 $k[x]$ 和 $k[C_n]$ 上的子模相同。因此由 @thm:ssm-operator，$k[C_n]$ 是半单的，当且仅当 $f$ 无平方因子。

若$\operatorname{char} k \nmid n$，则$n \neq 0$在$k$中，且$f' = n x^{n-1}$。由$x f' - n f = n$得$\gcd(f, f') = 1$。平方因子$q^2$整除$f$，则$q$整除$f'$（@lem:irrt-squarefree），所以$f$无此因子。若$\operatorname{char} k = p$整除$n = pm$，则$x^n - 1 = (x^m - 1)^p$，因为$p$次方在特征为$p$时是可加的。所以$x^m - 1$是$f$的平方因子。

2. 设$V$为这样的模，$A$是$g$的作用。由于$A^n = I$，最小多项式$m_A$整除$x^n - 1$。由第1部分可知其无平方因子，因此$V_A$是半单的（根据@thm:ssm-operator）。$k[C_n]$-子模都是$V$的$k[x]$-子模。

3. 每个复根$x^n - 1$的阶为$d$，且具有$d \mid n$。按阶对根进行分组得到$x^n - 1 = \prod_{d \mid n} \Phi_d$和$\deg \Phi_d = \varphi(d)$。$\Phi_d$具有有理系数，且在$\mathbb{Q}$（@thm:cycl-irreducible）上不可约。它们互不相同，因此两两互素。中国剩余定理（@thm:rcrt-crt）给出环的同构。每个因子$\mathbb{Q}[x]/(\Phi_d)$是一个域，且是简单的$\mathbb{Q}[x]$-模。其 annihilator 为$(\Phi_d)$，因此没有两个因子同构。
:::

第1部分的证明还说明：$k[x]/(q)$（其中$q$取遍$x^n - 1$的不可约因子）是$k[C_n]$的简单直和项。@fig:ssm-cyclic展示了$n = 6$（开头的例子）的这些直和项：
$$ x^6 - 1 = (x - 1)(x + 1)(x^2 + x + 1)(x^2 - x + 1) , $$ {#eq:ssm-x6}
所以$\mathbb{Q}[C_6] \cong \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(\omega) \times \mathbb{Q}(\omega)$，其中$\omega = e^{2\pi i/3}$。最后一个因子是$\mathbb{Q}[x]/(\Phi_6)$，而$\Phi_6$有根$-\omega$，它也能生成$\mathbb{Q}(\omega)$。这些域相等，但模不同构：$g$在第三个因子上的作用是$g^3 = 1$，在第四个因子上的作用是$g^3 = -1$。

::: figure fig:ssm-cyclic {fig=a6-ssm-cyclic width=0.75}
$x^6 - 1$的六个根在单位圆上，按阶数$d$分组。根$1$（属于$\Phi_1$）和根$-1$（属于$\Phi_2$）各自给出一个维数为$1$的直和项。根$\omega, \omega^2$（属于$\Phi_3$）和根$-\omega, -\omega^2$（属于$\Phi_6$）各自给出一个维数为$2$的直和项。
:::

在$\mathbb{C}$上，多项式$x^n - 1$有$n$个互异的根$\zeta^j$，其中$\zeta = e^{2\pi i/n}$。因此$\mathbb{C}[C_n] \cong \mathbb{C}^n$，而单模正是$g$以$\zeta^j$作用的那些直线。这些直线可以写出来。对$0 \leq j < n$，令
$$ e_j = \frac{1}{n} \sum_{t=0}^{n-1} \zeta^{-jt} g^t . $$ {#eq:ssm-fourier}
将指标$t$平移，得到$g e_j = \zeta^j e_j$。于是$g^t e_l = \zeta^{lt} e_l$，且$e_j e_l = \frac{1}{n} \sum_t \zeta^{(l - j)t} e_l = \delta_{jl} e_l$。和$\sum_j \zeta^{-jt}$在$t = 0$时等于$n$，其余情况等于$0$，所以$\sum_j e_j = 1$。因此$\mathbb{C}[C_n] = \bigoplus_j \mathbb{C} e_j$，而元素在基$e_j$下的坐标正是它的离散傅里叶变换。当$n = 2$时，两个幂等元是$(1 + g)/2$和$(1 - g)/2$。在$\mathbb{F}_p$上，若$p \nmid n$，A4 求出了因式分解：$\Phi_d$分解为$\varphi(d)/e$个不可约因子，每个的次数为$e$，即$p$模$d$的阶（@prop:irrt-cyclotomic-mod-q）。例如，在$\mathbb{F}_2$上$x^7 - 1 = (x + 1)(x^3 + x + 1)(x^3 + x^2 + 1)$，所以$\mathbb{F}_2[C_7] \cong \mathbb{F}_2 \times \mathbb{F}_8 \times \mathbb{F}_8$。

::: algorithm alg:ssm-cyclic (循环群代数的简单分量) {lean="none: the proof that the method is correct needs the factors of x^n - 1 by cyclotomic polynomials over the rationals and over finite fields, a long argument that is not in Lean yet"}
输入：$n \geq 1$，以及域$\mathbb{Q}$对应的$p = 0$或$\mathbb{F}_p$对应的素数$p$。输出：$k[C_n]$的简单分量的维数，或“非半单”。

1. 若$p > 0$且$p \mid n$：返回“非半单”
2. 如果 $p = 0$：返回 $d \mid n$ 的 $\varphi(d) = \deg \Phi_d$ 列表
3. 在$\mathbb{F}_p$上分解$x^n - 1$，并返回各因式的次数
:::

`examples/A6/semisimple`中的函数`Dims`按此算法运行。它用 A4 的除法（`irreducible.Cyclotomic`）求出$\Phi_d$，并用 A4 的搜索（`irreducible.FactorFp`）在$\mathbb{F}_p$上分解：

```go file=examples/A6/semisimple/semisimple.go region=cyclic
if p > 0 && n%p == 0 {
    return nil, false // x^n - 1 = (x^(n/p) - 1)^p has a square factor
}
if p == 0 {
    for d := 1; d <= n; d++ {
        if n%d == 0 {
            dims = append(dims, irreducible.Cyclotomic(d).Deg()) // phi(d)
        }
    }
    return dims, true
}
f := fpoly.Monomial(p, 1, n).Sub(fpoly.New(p, 1))
for _, g := range irreducible.FactorFp(f) {
    dims = append(dims, g.Deg())
}
return dims, true
```

测试检查$n \leq 30$时$\mathbb{Q}$上的维数，以及$\mathbb{F}_2$、$\mathbb{F}_3$和$\mathbb{F}_5$上的次数是否等于$p$的阶。

## 失败的最小情形

::: proposition prop:ssm-f2-c2 ($C_2$在$\mathbb{F}_2$上的群代数) {lean="none: the list of all submodules needs the group algebra as a concrete type and a case check, a long computation that is not in Lean yet"}
环$\mathbb{F}_2[C_2] = \{0, 1, g, 1 + g\}$作为它自身的模，恰好有三个子模：$0$、$L = \{0, 1 + g\}$和整个环。因此$L$没有补模，且$\mathbb{F}_2[C_2]$不是半单的。
:::

::: proof
一个子模若包含$1$或$g$，则包含$g \cdot g = 1$，因此它是整个环。所以，任何真子模都包含于$\{0, 1 + g\}$，而$L$是子模，因为$g(1 + g) = g + 1$。$L$的一个补子模将是子模$N$，满足$N \cap L = 0$和$N \neq 0$，但这样的补子模不存在。
:::

用定理的语言说，$x^2 - 1 = (x + 1)^2$在$\mathbb{F}_2$上成立，且$\mathbb{F}_2[C_2] \cong \mathbb{F}_2[x]/((x + 1)^2)$。算子$g$在基$1, g$上的作用由矩阵$\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$给出，其唯一的不变直线由$1 + g$（@fig:ssm-not-semisimple）张成。它与乔丹块$\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$相似，因为$g$的作用满足$(g - 1)^2 = 0$和$g \neq 1$。

::: figure fig:ssm-not-semisimple {fig=a6-ssm-not-semisimple width=0.8}
左：$\mathbb{F}_2[C_2]$的四个元素。乘以$g$会交换$1$与$g$，并保持$0$和$1 + g$不变。右：三个子模，构成一条链。中间的$L = \{0, 1 + g\}$是简单的，它没有补。
:::

对任意有限群$G$，马施克定理说，当$\operatorname{char} k$不整除$|G|$时，$k[G]$是半单的@maschke1899。@thm:ssm-cyclic-group的第 1 部分讨论循环群的情形及其逆命题。A8 证明了一般有限群的定理，@exr:ssm-maschke1899给出主要步骤。

::: check chk:ssm-cyclic
1. 把$\mathbb{C}[C_3]$和$\mathbb{Q}[C_3]$写成域的乘积。
2. $\mathbb{F}_3[C_3]$是半单的吗？$\mathbb{F}_2[C_3]$是半单的吗？
3. 求$\mathbb{Q}[C_8]$的简单分量的维数。
:::
