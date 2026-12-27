---
title: 直积
---

用两个已有的群构造新群，最简单的办法是让它们并排独立运作。一个3小时时钟和一个4小时时钟组成的状态，是一个数对$(a, b)$，其中$a \in \mathbb{Z}/3$，$b \in \mathbb{Z}/4$。移动这个数对时，两个时钟各自按自己的规则转动。本节把这些数对构成一个群，求出各元素的阶，并判断两个循环群的积何时是循环群。

## 数对

::: definition def:sdp-direct-product (直积)
设$G$和$H$是群。**直积**$G \times H$是所有数对$(g, h)$的集合，其中$g \in G$，$h \in H$；其乘法定义为
$$ (g_1, h_1)(g_2, h_2) = (g_1 g_2, h_1 h_2) . $$ {#eq:sdp-direct-product}
更一般地，直积$G_1 \times \dots \times G_k$是所有$k$元组的集合，乘法在每个位置上分别进行。
:::

群公理在每个位置上分别成立。乘法满足结合律，因为每个位置上的乘法都满足结合律。单位元是$(e, e)$，$(g, h)$的逆元是$(g^{-1}, h^{-1})$。若$G$和$H$有限，则$|G \times H| = |G| \cdot |H|$。群$G \times H$是阿贝尔群，当且仅当$G$和$H$都是阿贝尔群。当群改用加法记号，写成$\mathbb{Z}/3$和$\mathbb{Z}/4$时，数对的乘法就是和：$(a_1, b_1) + (a_2, b_2) = (a_1 + a_2, b_1 + b_2)$。

@fig:sdp-torus-grid的左图将$\mathbb{Z}/3 \times \mathbb{Z}/4$画成一个有3列4行的网格。加上$(1, 0)$会向右移动一步，加上$(0, 1)$会向上移动一步。超出右边边缘会回到左边，超出上边会回到下边。因此，这个网格被包裹成一个环面，即环的表面。

::: figure fig:sdp-torus-grid {fig=a3-sdp-torus-grid width=0.95}
左：群 $\mathbb{Z}/3 \times \mathbb{Z}/4$ 以网格形式呈现。实线箭头添加 $(1, 0)$，虚线箭头添加 $(0, 1)$，边缘的短线会环绕连接。右：单元格 $(a, b)$ 存储了 $k$ 及其 $k \cdot (1, 1) = (a, b)$。从 0 到 11 的每一个 $k$ 均出现一次，因此 $(1, 1)$ 生成了该群。
:::

两个因子作为子群，位于乘积群之中：
$$ G \times \{e\} = \{(g, e) : g \in G\} \quad\text{and}\quad \{e\} \times H = \{(e, h) : h \in H\} . $$
映射$g \mapsto (g, e)$和$h \mapsto (e, h)$是单同态，所以这些子群分别是$G$和$H$的副本。投影$(g, h) \mapsto g$和$(g, h) \mapsto h$是满同态。第二个投影的核是$G \times \{e\}$，所以$G \times \{e\}$是正规子群，第一同构定理（@thm:hom-first-isomorphism）给出$(G \times H)/(G \times \{e\}) \cong H$。同样地，$\{e\} \times H$是正规子群，商群为$G$。$G \times \{e\}$中的每个元素与$\{e\} \times H$中的每个元素都可交换，因为$(g, e)(e, h) = (g, h) = (e, h)(g, e)$。

## 阶

数对的幂等于幂的数对：$(g, h)^m = (g^m, h^m)$。因此$(g, h)^m = (e, e)$当且仅当$g^m = e$且$h^m = e$。

::: proposition prop:sdp-order-lcm (数对的阶)
设$g \in G$的阶为$m$，$h \in H$的阶为$n$。那么在$G \times H$中，$(g, h)$的阶为$\operatorname{lcm}(m, n)$。
:::

::: proof
由@prop:grp-order-divides可知，$g^k = e$当且仅当$m \mid k$；$h^k = e$当且仅当$n \mid k$。因此$(g, h)^k = (e, e)$当且仅当$k$是$m$和$n$的公倍数。最小的这样的$k \geq 1$是$\operatorname{lcm}(m, n)$。
:::

在$\mathbb{Z}/3 \times \mathbb{Z}/4$中，元素$(1, 1)$的阶为$\operatorname{lcm}(3, 4) = 12$，正好是群的阶。所以$(1, 1)$生成该群，$\mathbb{Z}/3 \times \mathbb{Z}/4$是循环群。@fig:sdp-torus-grid的右图把每个倍数$k \cdot (1, 1) = (k \bmod 3, k \bmod 4)$写进它所到达的方格。在$\mathbb{Z}/2 \times \mathbb{Z}/4$中，每个元素的阶都是1、2或4，因为4的两个因数的最小公倍数仍整除4。所以这个8阶群不是循环群。@fig:sdp-crt-diagonal把这两种情况并排列出。

::: figure fig:sdp-crt-diagonal {fig=a3-sdp-crt-diagonal width=0.9}
$(1, 1)$的倍数：每次向右一步、向上一步。在$\mathbb{Z}/2 \times \mathbb{Z}/3$中，它们填满全部六个格子，所以这个群是6阶循环群。在$\mathbb{Z}/2 \times \mathbb{Z}/4$中，经过$\operatorname{lcm}(2, 4) = 4$步就回到起点，有一半的格子是空的。
:::

## 中国剩余定理

该图形的模式是群语言中F1的中国剩余定理（@thm:chinese-remainder）。

::: theorem thm:sdp-crt (循环群的乘积)
设$m, n \geq 1$。群$\mathbb{Z}/m \times \mathbb{Z}/n$是循环群，当且仅当$\gcd(m, n) = 1$。此时映射
$$ \mathbb{Z}/mn \to \mathbb{Z}/m \times \mathbb{Z}/n, \qquad k \mapsto (k \bmod m, \ k \bmod n) $$
是一个同构。
:::

::: proof
设$d = \gcd(m, n)$，并设$l = \operatorname{lcm}(m, n) = mn/d$。由@prop:sdp-order-lcm可知，每个元素$(a, b)$的阶都整除$l$，因为$a$的阶整除$m$，$b$的阶整除$n$。若$d > 1$，则$l < mn$，所以没有元素的阶是$mn$，该群不是循环群。

设$d = 1$。映射$f(k) = (k \bmod m, k \bmod n)$在$\mathbb{Z}/mn$上是良定义的，因为$m$和$n$都整除$mn$。它是同态，因为取余保持加法。它的核是能被$m$和$n$整除的那些$k$，也就是能被$mn$整除的，因为$\gcd(m, n) = 1$。所以核是$\{0\}$，$f$是单射。两个群都有$mn$个元素，所以$f$是双射。于是$\mathbb{Z}/m \times \mathbb{Z}/n$是循环群，由$f(1) = (1, 1)$生成。
:::

$f$的满射性是孙子定理的“存在性”部分：对每个$a$和$b$，存在一个$k$，使得$k \equiv a \pmod m$且$k \equiv b \pmod n$。上述证明通过计数，从单射性得到该结论。由归纳法可知，若$n_1, \dots, n_k$两两互素，则
$$ \mathbb{Z}/n_1 n_2 \cdots n_k \cong \mathbb{Z}/n_1 \times \mathbb{Z}/n_2 \times \dots \times \mathbb{Z}/n_k . $$
例如，$\mathbb{Z}/60 \cong \mathbb{Z}/4 \times \mathbb{Z}/3 \times \mathbb{Z}/5$，这是由$60 = 2^2 \cdot 3 \cdot 5$得到的。第八章会证明每一个有限阿贝尔群都是循环群的直积。本定理表明，这些因子可以取为素数幂阶的循环群。

## 单位

同一个映射也保持乘法，从而把@def:grp-units-mod-n的单位群$U(mn)$拆开。

::: corollary cor:sdp-units-crt (乘积的单位群)
设$m, n \geq 2$，且$\gcd(m, n) = 1$。则$U(mn) \cong U(m) \times U(n)$，由$k \mapsto (k \bmod m, k \bmod n)$。特别地，$\varphi(mn) = \varphi(m) \varphi(n)$。
:::

::: proof
@thm:sdp-crt的映射$f$是从$\mathbb{Z}/mn$到$\mathbb{Z}/m \times \mathbb{Z}/n$的双射，且$f(kl) = f(k) f(l)$，两边的乘积都在各自的地方取。整数$k$与$mn$互素，当且仅当它与$m$互素且与$n$互素。所以$f$把$U(mn)$映满$U(m) \times U(n)$，并且这是群同构。数元素得到欧拉函数的公式（@def:euler-phi）。
:::

::: example ex:sdp-units (单位群)
1. $U(15) \cong U(3) \times U(5)$。这里$U(3) = \{1, 2\} \cong \mathbb{Z}/2$，而$U(5)$是4阶循环群，由2生成。因此$U(15) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$。它有8个元素，不是循环群。事实上，$U(15)$中每个元素都满足$x^4 = 1$：例如$2^4 = 16 = 1$，以及$7^4 = 2401 = 1$（模15）。
2. $U(21) \cong U(3) \times U(7) \cong \mathbb{Z}/2 \times \mathbb{Z}/6$. 因为$\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$，这同样也是$\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/3$。
3. $U(8) = \{1, 3, 5, 7\}$，即$V_4 \cong \mathbb{Z}/2 \times \mathbb{Z}/2$，这是第一章已经得到的。该推论不适用，因为$8$是素数幂。
:::

::: check chk:sdp-external
1. 求 $(2, 3)$ 在 $\mathbb{Z}/4 \times \mathbb{Z}/6$ 中的阶，以及 $((1\ 2\ 3), (1\ 2))$ 在 $S_3 \times S_3$ 中的阶。
2. $\mathbb{Z}/6 \times \mathbb{Z}/35$是循环的吗？$\mathbb{Z}/6 \times \mathbb{Z}/15$是循环的吗？
3. 在$\mathbb{Z}/12$中求满足$k \mapsto (2, 3)$的$k$，映射由@thm:sdp-crt给出，取$m = 3$、$n = 4$。
:::
