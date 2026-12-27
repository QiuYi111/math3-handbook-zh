---
title: 互素理想
---

在F1中，两个整数$m$和$n$互素，当且仅当$\gcd(m, n) = 1$。贝祖恒等式给出整数$u$和$v$，满足$um + vn = 1$。用理想的语言说，$um$属于$m\mathbb{Z}$，$vn$属于$n\mathbb{Z}$，它们的和是$1$。所以$m\mathbb{Z} + n\mathbb{Z}$包含$1$，且等于整个$\mathbb{Z}$。这种形式在任意环中都有意义。

## 定义

::: definition def:rcrt-coprime (定义)
设$R$为一个交换环。理想$I$和$J$是$R$的**互素理想**，当且仅当$I + J = R$。理想$I_1, \dots, I_k$两两互素，当且仅当$I_i + I_j = R$对所有$i \neq j$成立。
:::

::: lean def:rcrt-coprime
:::

和$I + J$是一个理想（@prop:rng-ideal-operations），而包含$1$的理想就是整个环。所以$I$和$J$互素，当且仅当存在元素$a \in I$和$b \in J$，使得
$$ a + b = 1 . $$ {#eq:rcrt-one}
元素$a$和$b$是全章的工具。模$I$时，元素$b = 1 - a$是$1$，模$J$时是$0$。同样地，$a$模$I$是$0$，模$J$是$1$。

::: example ex:rcrt-coprime-z (整数环的互素理想)
在$\mathbb{Z}$中，和$m\mathbb{Z} + n\mathbb{Z}$等于$d\mathbb{Z}$，其中$d = \gcd(m, n)$（@prop:rng-ideal-operations）。所以$m\mathbb{Z}$和$n\mathbb{Z}$互素，当且仅当$\gcd(m, n) = 1$，这与F1的定义一致。对于$m = 6$和$n = 35$，可以取$a = 36$和$b = -35$，因为$36 - 35 = 1$。
:::

@fig:rcrt-coprime在数轴上画出这个例子中的两个理想及其和。

::: figure fig:rcrt-coprime {fig=a4-rcrt-coprime width=0.95}
顶部两行的理想$6\mathbb{Z}$和$35\mathbb{Z}$，以及它们在$-6$与$42$之间的和，位于底部一行。虚线从$36$处出发，在$6\mathbb{Z}$中开始，也在$35\mathbb{Z}$中的$35$处开始，它们相交于$36 - 35 = 1$。由于和包含$1$，它包含所有整数。
:::

::: example ex:rcrt-coprime-poly (多项式环中的互素理想)
1. 设$F$是一个域，且$a \neq b$属于$F$。理想$(x - a)$和$(x - b)$是$F[x]$中的互素理想，因为$(x - a) - (x - b) = b - a$是$F$中的单位。除以$b - a$，得到形式@eq:rcrt-one。
2. 更一般地，$F[x]$是主理想整环，并且由@prop:ufd-pid-bezout可得$(f) + (g) = (\gcd(f, g))$。因此，$(f)$和$(g)$互素，当且仅当$f$和$g$没有正次数的公因式。
3. 在$\mathbb{Z}[x]$中，理想$(x)$和$(x - 1)$互素，因为$x - (x - 1) = 1$。理想$(x)$和$(x - 2)$不互素。它们的和是$(x, 2)$，并且$(x, 2)$中的每个元素常数项都是偶数。
:::

第 3 部分展示了不同环之间的差异。多项式$x$和$x - 2$在$\mathbb{Z}[x]$中除$\pm 1$外没有公因式，但它们生成的理想不互素。

::: pitfall pit:rcrt-gcd (最大公因式为 1 并不够)
在主理想整环中，$(a) + (b) = (\gcd(a, b))$，所以互素的理想与最大公因式为$1$的元素是同一回事。在其他环中，这并不成立。在$\mathbb{Z}[x]$中，元素$2$和$x$的最大公因式为$1$，因为$\mathbb{Z}[x]$是唯一分解整环，且它们没有共同的不可约因式。但$(2) + (x) = (2, x)$并不是$\mathbb{Z}[x]$的全部。不存在多项式$u$和$v$使$2u + xv = 1$成立，因为左边的常数项是偶数。
:::

## 与乘积互素

极大理想能产生许多互素的数对。若两个理想彼此与$I$互素，则它们的乘积仍与$I$互素。

::: lemma lem:rcrt-coprime-product (互素理想的和与积)
设$I$、$J$、$J_1, \dots, J_k$是交换环$R$的理想。

1. 两个不同的极大理想互素。
2. 如果$I$与$J_1, \dots, J_k$互素，则$I$与积$J_1 J_2 \cdots J_k$以及交集$J_1 \cap \dots \cap J_k$互素。
3. 如果$I$和$J$互素，则对于所有$m, n \geq 1$，$I^m$和$J^n$互素。
:::

::: proof
1. 设$M \neq N$为极大理想。则$M \subseteq M + N$。若$M + N = M$，则$N \subseteq M$；因为$N$是极大理想，所以$N = M$。因此$M + N$是包含$M$且严格大于$M$的理想，由极大理想的定义（@def:rquo-maximal-ideal）可得$M + N = R$。
2. 对每个$i$，写成$1 = a_i + b_i$，其中$a_i \in I$，$b_i \in J_i$。将这$k$个等式相乘：
   $$ 1 = (a_1 + b_1)(a_2 + b_2) \cdots (a_k + b_k) . $$
   展开乘积。除$b_1 b_2 \cdots b_k$外，每一项都含有因子$a_i$，因此它位于$I$中。项$b_1 \cdots b_k$位于$J_1 \cdots J_k$中。所以$1 \in I + J_1 \cdots J_k$。该乘积位于交集（@prop:rng-ideal-operations）中，因此$1 \in I + (J_1 \cap \dots \cap J_k)$也成立。
3. 将第 2 部分应用于$I$和$n$个$J$：则$I$和$J^n$互素。再将第 2 部分应用于$J^n$和$m$个$I$。
:::

::: lean lem:rcrt-coprime-product
:::

## 积与交集

对任意理想，$IJ \subseteq I \cap J$（@prop:rng-ideal-operations）。这里的包含可以是严格的。在$\mathbb{Z}$中，$4\mathbb{Z} \cdot 6\mathbb{Z} = 24\mathbb{Z}$；而$4\mathbb{Z} \cap 6\mathbb{Z} = 12\mathbb{Z}$，即最小公倍数的倍数。对于互素的理想，两者相等。

::: proposition prop:rcrt-product-inter (互素理想的乘积与交集)
设$I$和$J$是交换环$R$中的互素理想，则$IJ = I \cap J$。更一般地，若$I_1, \dots, I_k$两两互素，则
$$ I_1 I_2 \cdots I_k = I_1 \cap I_2 \cap \dots \cap I_k . $$
:::

::: proof
我们已经知道$IJ \subseteq I \cap J$。设$c \in I \cap J$，并写成$1 = a + b$，其中$a \in I$，$b \in J$。于是
$$ c = c \cdot 1 = ca + cb . $$
项$ca = ac$属于$IJ$，因为$a \in I$和$c \in J$。项$cb$属于$IJ$，因为$c \in I$和$b \in J$。所以$c \in IJ$。

对于$k$理想，我们对$k$进行归纳。$k = 2$的情况已解决。设$k \geq 3$，并假设$I_1 \cdots I_{k-1} = I_1 \cap \dots \cap I_{k-1}$。由@lem:rcrt-coprime-product知，$I_k$与积$I_1 \cdots I_{k-1}$互素。$k = 2$的情况给出
$$ I_1 \cdots I_{k-1} I_k = (I_1 \cdots I_{k-1}) \cap I_k = I_1 \cap \dots \cap I_k . $$
:::

::: lean prop:rcrt-product-inter
:::

在$\mathbb{Z}$中，这个命题说明：当$\gcd(m, n) = 1$时，$\operatorname{lcm}(m, n) = mn$。在$F[x]$中，它说明：如果$f$和$g$没有公因式，那么$f$和$g$的任何公倍数都是$fg$的倍数。

::: check chk:rcrt-coprime
1. 求 $a \in 15\mathbb{Z}$ 和 $b \in 22\mathbb{Z}$，使用 $a + b = 1$。
2. $\mathbb{Q}[x]$中的理想$(x^2 + 1)$和$(x + 1)$互素吗？理想$(x^2 - 1)$和$(x + 1)$互素吗？
3. 在$\mathbb{Z}$中，分别对$I = 10\mathbb{Z}$和$J = 15\mathbb{Z}$，以及$I = 10\mathbb{Z}$和$J = 21\mathbb{Z}$，计算$IJ$和$I \cap J$。
:::
