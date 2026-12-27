---
title: 交换情形
---

## 域的乘积

对于交换环，阿廷-韦德伯恩定理表述更简单，也更容易使用。矩阵环消失，除环变为域。

::: theorem thm:artw-commutative (可交换半单环)
1. 一个交换半单环是有限个域的乘积，其顺序和同构意义下唯一。
2. 一个可交换的阿廷环，如果除$0$外没有幂零元，那么它是有限个域的乘积。
3. 设$k$为一个域，$f \in k[x]$的次数至少为$1$。则$k[x]/(f)$是半单的，当且仅当$f$没有平方因子。若$f = c \, p_1 \cdots p_m$由互不相同的首一不可约多项式$p_i$和$c \in k^\times$构成，则$k[x]/(f) \cong \prod_{i=1}^{m} k[x]/(p_i)$。
:::

::: proof
1. 由@thm:artw-artin-wedderburn，$R \cong \prod M_{n_i}(D_i)$。每个因子都是可交换的。若$n_i \geq 2$，则$E_{12} E_{21} = E_{11}$与$E_{21} E_{12} = E_{22}$不同，因此$n_i = 1$。于是$D_i$是一个可交换除环，即一个域。唯一性属于@thm:artw-artin-wedderburn。

2. 满足$I^m = 0$的理想$I$由幂零元组成，因此$I = 0$。由@thm:artw-no-nilpotent，该环是半单环，且第1部分适用。

3. 设$f = c \, p_1 \cdots p_m$，其中$p_i$互不相同。理想$(p_i)$两两互素，因为$p_i$与$p_j$的公因式会是单位元。由@thm:rcrt-crt，有$k[x]/(f) \cong \prod k[x]/(p_i)$，这是域的一个乘积，由@prop:ssm-matrix-ring知它是半单的。若$p^2$整除$f$，其中$p$的次数至少为$1$，则令$g = f/p$。于是$g \notin (f)$且$g^2 = f \cdot (f/p^2) \in (f)$。因此$g$的类是非零幂零元，它生成的理想是幂零理想。由@thm:artw-no-nilpotent的逆命题，$k[x]/(f)$不是半单的。
:::

::: lean thm:artw-commutative
:::

第三部分给出了一些快速例子。在$\mathbb{Q}$上，$x^3 - x = x(x - 1)(x + 1)$，因此$\mathbb{Q}[x]/(x^3 - x) \cong \mathbb{Q}^3$。在$\mathbb{R}$上，$x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$，因此$\mathbb{R}[x]/(x^4 - 1) \cong \mathbb{R} \times \mathbb{R} \times \mathbb{C}$，即$\mathbb{R}[C_4]$。在$\mathbb{F}_2$上，$x^3 + 1 = (x + 1)(x^2 + x + 1)$，因此$\mathbb{F}_2[x]/(x^3 + 1) \cong \mathbb{F}_2 \times \mathbb{F}_4$。环$\mathbb{Z}/12$是阿廷环，且不是域的乘积，因为$6^2 = 36 \equiv 0$。与第三部分的证明相同，在$\mathbb{Z}$上也成立：因为$2^2$整除$12$，$12/2 = 6$的类是一个非零幂零元素。

在特征$p$下，多项式$x^p - 1 = (x - 1)^p$有平方因子。环$\mathbb{F}_p[C_p] \cong \mathbb{F}_p[x]/((x - 1)^p)$含有非零幂零元$x - 1$，所以它不是半单的。这正是@thm:ssm-cyclic-group中$\operatorname{char} k \mid n$的情形。

第3部分的条件是“无平方因子”，它比“无重根”弱。在$\mathbb{Q}$上，两者一致，而用@alg:ssm-test中的$\gcd(f, f')$可同时检验这两种情况。在$k = \mathbb{F}_p(t)$上，多项式$f = x^p - t$不可约，因此$k[x]/(f)$是域。然而$f' = 0$，并且$f$在分裂域（@ex:sepn-xp-t）中有一个重数为$p$的根。@pit:ssm-derivative-char-p中也出现了算子的同类例子。

域的乘积中的幂等元很容易列出。在$K_1 \times \dots \times K_m$中，满足$e^2 = e$的元素$e$，其每个坐标都是$0$或$1$，所以共有$2^m$个幂等元。对于$\mathbb{Q}[x]/(x^3 - x)$，三个本原幂等元是拉格朗日多项式
$$ e_0 = 1 - x^2 , \qquad e_1 = \tfrac{1}{2}(x^2 + x) , \qquad e_{-1} = \tfrac{1}{2}(x^2 - x) , $$
$e_a(b) = 1$，若$b = a$，而$0$，对其余的根$b$（$x^3 - x$的根）成立。它们之和为$1$。

::: check chk:artw-commutative
1. 写出$\mathbb{Q}[x]/(x^4 - 1)$和$\mathbb{C}[x]/(x^4 - 1)$作为域的乘积。
2. $\mathbb{F}_3[x]/(x^2 + 1)$是否是半单的？$\mathbb{F}_2[x]/(x^2 + 1)$是否是半单的？
3. 对于哪些$n$，$\mathbb{Z}/n$是一个半单环？
:::
