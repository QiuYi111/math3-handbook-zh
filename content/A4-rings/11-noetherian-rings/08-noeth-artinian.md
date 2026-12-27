---
title: 下降链条件
---

## 阿廷环

将链条件倒过来。

::: definition def:noeth-artinian (Artin环)
环$R$称为**阿廷环**（Artinian ring），如果理想的每个降链$I_1 \supseteq I_2 \supseteq I_3 \supseteq \cdots$都终止：存在$n$，使得对所有$m \geq n$有$I_m = I_n$。模称为*阿廷模*，如果子模的每个降链都终止。
:::

::: lean def:noeth-artinian
:::

整数环是诺特环，但不是阿廷环。链
$$ 2\mathbb{Z} \supsetneq 4\mathbb{Z} \supsetneq 8\mathbb{Z} \supsetneq 16\mathbb{Z} \supsetneq \cdots $$
永不终止，如@fig:noeth-artinian所示。链中每个理想在前一个理想中的指数为$2$。任何素数$p$都能给出这样的链，取$p^k \mathbb{Z}$即可。

::: figure fig:noeth-artinian {fig=a4-noeth-artinian width=0.85}
$2\mathbb{Z} \supsetneq 4\mathbb{Z} \supsetneq 8\mathbb{Z} \supsetneq 16\mathbb{Z}$是$\mathbb{Z}$中的降链，每行标出从$0$到$32$的整数。第$k$行标出$2^k$的倍数，是上一行标记数的一半。链继续以$32\mathbb{Z}$、$64\mathbb{Z}$等延伸，永不终止。
:::

同样的论证对每个不是域的整环都成立。

::: proposition prop:noeth-artinian-domain (一个阿廷整域是一个域)
设$R$为一个阿廷整环。则$R$是一个域。
:::

::: proof
设$a \in R$非零。链$(a) \supseteq (a^2) \supseteq (a^3) \supseteq \cdots$终止，因此$(a^n) = (a^{n+1})$对某个$n$成立。则$a^n = r a^{n+1}$对某个$r \in R$成立，且$a^n (1 - ra) = 0$成立。由于$R$是整环且$a^n \neq 0$，得$ra = 1$。所以$a$是单位。
:::

::: lean prop:noeth-artinian-domain
:::

由@thm:rquo-correspondence中的对应关系，阿廷环的商环$R/I$是阿廷环，如@prop:noeth-quotient所述。若$P$是阿廷环$R$的素理想，则$R/P$是阿廷整环，从而是域。所以阿廷环中每个素理想都是极大理想。

## 例

::: proposition prop:noeth-artinian-examples (有限环与有限维环)
1. 每一个有限环都是阿廷环且是诺特环。
2. 设$F$是域，$R$是包含子环$F$的环，且作为$F$上的向量空间是有限维的。则$R$既是阿廷环又是诺特环。特别地，对每个非零的$f \in F[x]$，$F[x]/(f)$既是阿廷环又是诺特环。
:::

::: proof
1. 在有限环的理想严格链中，每一步元素的数量都会发生变化。因此，无论哪个方向的严格链，其步数都少于$|R|$步。
2. $R$的每个理想都是$F$上的子空间，因为它对乘以$F \subseteq R$中的元素封闭。子空间的严格包含会改变维数。所以，无论哪个方向的严格链，都至多有$\dim_F R$步。环$F[x]/(f)$作为$F$上的向量空间，维数是$\deg f$。
:::

::: lean prop:noeth-artinian-examples
:::

所以 $\mathbb{Z}/n$ 对于 $n \geq 1$，这些域 $F[x]/(x^2)$ 和 $\mathbb{C}[x, y]/(x^2, y^3)$ 是阿廷环。环 $F[x]$ 不是，因为 $(x) \supsetneq (x^2) \supsetneq \cdots$ 从未停止。

在以上每个例子中，阿廷环也是诺特环。这是一个定理：交换阿廷环（本章中取$1$）是诺特环。A7证明了这一点，还给出这些环的描述：它们是有限个各只有一个素理想的阿廷环的乘积。

::: pitfall pit:noeth-pruefer (阿廷模不必是诺特模。)
该定理针对环，对模不成立。设$p$是素数，$M$是$\mathbb{Z}$-模$\mathbb{Z}[\tfrac1p]/\mathbb{Z}$。其元素是分数$a/p^k$的类。设$M_k$是由$1/p^k$的倍数所代表的类构成的子模，它是一个阶为$p^k$的循环群。若子模$N$包含$a/p^k$的类且$p \nmid a$，取$u$满足$ua \equiv 1 \pmod{p^k}$。则$u \cdot a/p^k$是$1/p^k$加一个整数，所以$N \supseteq M_k$。若$N$中元素的指数$k$无界，则$N = M$。否则对最大的$k$有$N = M_k$。所以$M$的子模是$M$和$M_k$：
$$ 0 = M_0 \subsetneq M_1 \subsetneq M_2 \subsetneq \cdots \subsetneq M . $$
这些子模的降链必定终止，而$M_k$的升链不会。所以$M$是阿廷模但不是诺特模。
:::

::: check chk:noeth-artinian
1. 找出$\mathbb{Z}/12$的一个严格理想链，使其尽可能长。
2. $\mathbb{Q}$、$\mathbb{Z}[x]$、$\mathbb{Z}/8 \times \mathbb{Z}/9$、$\mathbb{Q}[x]/(x^3)$中哪些是阿廷环？
3. 求$\mathbb{Q}[x]/(x^2(x - 1))$的素理想，并验证它们都是极大理想。
:::
