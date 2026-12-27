---
title: 幂与阶
---

将正方形旋转$90$度，重复四次，它就回到原来的位置。反射两次，它也会回到原来的位置。回到原位所需的步数称为该变换的阶。本节定义任意群中的幂，证明指数法则，并计算阶。

## 幂

设$g$是群$G$的元素。定义$g^0 = e$；对$n \geq 1$，定义$g^n = g\,g^{n-1}$；对$n \geq 1$，定义$g^{-n} = (g^{-1})^n$。因此，$g^n$是$n$个$g$的乘积，$g^{-n}$是$n$个$g^{-1}$的乘积。由@prop:grp-general-associativity可知，括号的位置无关紧要。在用$+$表示的群中，幂$g^n$写作倍数$ng$：所以$3g = g + g + g$、$(-2)g = -g - g$。在$\mathbb{Z}$中，倍数$ng$是整数$n$和$g$的乘积。

::: proposition prop:grp-exponent-laws (指数法则)
设$g$是群中的一个元素，$m$、$n$是整数。则
$$ g^m g^n = g^{m+n}, \qquad (g^m)^n = g^{mn}, \qquad (g^n)^{-1} = g^{-n} . $$
如果$gh = hg$，那么$(gh)^n = g^n h^n$。
:::

::: proof
首先，对每个整数$n$，$g\,g^n = g^{n+1}$成立。当$n \geq 0$时，这就是定义。若$n = -k$且$k \geq 1$，则$g^{-k} = g^{-1} (g^{-1})^{k-1} = g^{-1} g^{-k+1}$，在左边乘以$g$得$g\,g^{-k} = g^{-k+1}$。对每个$n$，将$g\,g^{n-1} = g^n$在左边乘以$g^{-1}$得$g^{-1} g^n = g^{n-1}$。

现在固定$n$，通过对$m$的归纳来证明$g^m g^n = g^{m+n}$，从$0$向上归纳，从$0$向下归纳。当$m = 0$时，两边都是$g^n$。若对$m$成立，则$g^{m+1} g^n = g\,g^m g^n = g\,g^{m+n} = g^{m+n+1}$，且$g^{m-1} g^n = g^{-1} g^m g^n = g^{-1} g^{m+n} = g^{m+n-1}$。这里$g^{m+1} = g\,g^m$和$g^{m-1} = g^{-1} g^m$是把第一步应用于$m$。

将第一条法则与$m = -n$结合，得到$g^n g^{-n} = g^0 = e$，这就是第三条法则。对于第二条法则，情形$n \geq 0$时，可由第一条法则对$n$作归纳得出：$(g^m)^{n+1} = g^m (g^m)^n = g^m g^{mn} = g^{m(n+1)}$。当$n = -k < 0$时，有$(g^m)^{-k} = ((g^m)^{-1})^k = (g^{-m})^k = g^{-mk}$。

若$gh = hg$，则$(gh)(gh) \cdots (gh)$中的各因子可以相互交换，乘积是$g^n h^n$（$n \geq 0$）。当$n < 0$时，将此应用于$g^{-1}$和$h^{-1}$，它们也满足交换律。
:::

::: pitfall pit:grp-power-of-product
在非交换群中，$(gh)^2 = ghgh$不一定等于$g^2 h^2 = gghh$。在$D_3$中，因为$rs$是反射，所以$(rs)^2 = e$，但$r^2 s^2 = r^2 \neq e$。@exr:grp-square-of-product表明，$(gh)^2 = g^2 h^2$对所有$g$和$h$成立，当且仅当该群是交换群。
:::

## 元素的阶

::: definition def:grp-order-of-element (元素的阶)
设$g$是群中的一个元素。若对某个整数$n \geq 1$，有$g^n = e$，则$g$的**阶**是最小的这样的$n$，记作$\operatorname{ord}(g)$。若不存在这样的$n$，则$g$的阶为无穷。
:::

有些书用$|g|$或$o(g)$表示元素的阶。单位元是唯一阶为$1$的元素。在$D_n$中，旋转$r$的阶为$n$，每个反射的阶为$2$。在$\mathbb{Z}$的加法群中，每个非零元素的阶都是无穷的，因为对$n \geq 1$，有$ng \neq 0$。在$\mathbb{Z}/12$中，元素$8$的阶为$3$，因为$8 + 8 = 4$且$8 + 8 + 8 = 0$。在$\mathbb{C}^\times$中，数$i$的阶为$4$，而$\zeta = \cos(2\pi/n) + i\sin(2\pi/n)$的阶为$n$。

::: proposition prop:grp-order-divides (等于单位元的幂)
设$g$的阶为$n$。则$g^k = e$当且仅当$n$整除$k$。更一般地，$g^a = g^b$当且仅当$a \equiv b \pmod{n}$，因此幂$e, g, \dots, g^{n-1}$互不相同，且$g$的每个幂都是其中之一。
:::

::: proof
用$n$除$k$（@thm:division-algorithm）：得$k = qn + t$，其中$0 \leq t < n$。于是由@prop:grp-exponent-laws，得$g^k = (g^n)^q g^t = g^t$。若$n \mid k$，则$t = 0$且$g^k = e$。若$g^k = e$，则$g^t = e$，其中$0 \leq t < n$；由于$n$是使$g^n = e$成立的最小正整数指数，所以$t = 0$。对于第二个结论，$g^a = g^b$当且仅当$g^{a-b} = e$，即当且仅当$n \mid a - b$。
:::

若$g$的阶为无穷，同样的论证表明所有幂$g^a$都互不相同：若$g^a = g^b$等于$a \neq b$，则得到$g^{a-b} = e$，于是$g$或$g^{-1}$的阶有限。

::: proposition prop:grp-finite-order (有限群中的元素)
在有限群中，每个元素的阶都是有限的，且阶至多为$|G|$。
:::

::: proof
这$|G| + 1$个幂$g^0, g^1, \dots, g^{|G|}$都在$G$中，所以其中两个相等：$g^a = g^b$，其中$0 \leq a < b \leq |G|$。于是$g^{b-a} = e$，其中$1 \leq b - a \leq |G|$。
:::

第二章证明了更多内容：元素的阶整除群的阶。

## 幂的阶

::: proposition prop:grp-order-of-power (幂的阶)
设$g$的阶为$n$，且$k$为整数。则
$$ \operatorname{ord}(g^k) = \frac{n}{\gcd(n, k)} . $$
特别地，$g^k$的阶为$n$当且仅当$\gcd(n, k) = 1$。
:::

::: proof
设$d = \gcd(n, k)$，并记$n = d n'$、$k = d k'$。则$\gcd(n', k') = 1$。由@prop:grp-order-divides，$(g^k)^m = g^{km} = e$当且仅当$n \mid km$，即当且仅当$d n' \mid d k' m$，也就是当且仅当$n' \mid k' m$。由于$n'$和$k'$互素，这当且仅当$n' \mid m$成立（@lem:div-coprime-divides）。所以使$(g^k)^m = e$成立的最小$m \geq 1$是$n' = n/d$。
:::

在$\mathbb{Z}/12$中，元素$1$的阶为$12$。因此，元素$k$（即$k$个$1$）的阶为$12/\gcd(12, k)$：

| $k$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 阶 | 1 | 12 | 6 | 4 | 3 | 12 | 2 | 12 | 3 | 4 | 6 | 12 |

阶为12的元素是$1, 5, 7, 11$，即模12的单位。出现的每个阶都整除12。在$U(15)$中，@fig:grp-units-table按每个元素的阶着色：$1$的阶为$1$，元素$4, 11, 14$的阶为$2$，$2, 7, 8, 13$的阶为$4$。例如$2^2 = 4$、$2^3 = 8$和$2^4 = 16 = 1$。

## 置换的阶

长度为$l$的循环的阶为$l$：循环中的每个数需要$l$步才能回来。两个不相交的循环$c$和$d$可交换。被$c$移动的数不被$d$移动，而$c$把它映到$d$也不移动的数。所以$cd$和$dc$都把它映到$c(x)$。交换$c$和$d$，结论也一样；两个乘积都不移动的数，也被两个乘积固定。

::: proposition prop:grp-permutation-order (置换的阶)
设$\sigma$是若干互不相交的循环的乘积，这些循环的长度为$l_1, \dots, l_m$。则$\operatorname{ord}(\sigma) = \operatorname{lcm}(l_1, \dots, l_m)$。
:::

::: proof
记$\sigma = c_1 c_2 \cdots c_m$。各循环可交换，所以由@prop:grp-exponent-laws，$\sigma^k = c_1^k c_2^k \cdots c_m^k$。幂$c_i^k$只移动循环$c_i$中的数，所以$\sigma^k$在这些数上与$c_i^k$相同。因此，$\sigma^k = e$当且仅当对每个$i$，$c_i^k = e$成立，即每个$l_i$整除$k$。满足条件的最小$k \geq 1$是最小公倍数（@prop:div-lcm-divides）。
:::

::: algorithm alg:grp-order (置换的阶)
1. 设$k = 1$，不把任何点标记为已访问
2. 对每个尚未访问的点$i$
3. | 沿$i, \sigma(i), \sigma^2(i), \dots$前进，直到回到$i$，并把每个点标记为已访问；令$l$为步数
4. | 把$k$替换为$\operatorname{lcm}(k, l) = k l / \gcd(k, l)$
5. 返回$k$
:::

```go file=examples/A3/perm/perm.go region=order
k := 1
for _, c := range p.Cycles() {
    l := len(c)
    k = k / gcd(k, l) * l // lcm(k, l)
}
return k
```

寻找循环需要$O(n)$步，每个循环再加一次最大公约数计算。若将$\sigma$不断自乘直到回到$e$，需要做$\operatorname{ord}(\sigma)$次乘积，每次乘积需要$n$步，而阶可能非常大。在$S_{30}$中，由长度分别为$2, 3, 5, 7$和$13$的不相交循环构成的置换用到了全部30个点，其阶为$2 \cdot 3 \cdot 5 \cdot 7 \cdot 13 = 2730$。

::: example ex:grp-order-of-permutation ($S_5$中的元素的阶)
$\sigma = (1\ 3\ 5)(2\ 4)$在@fig:grp-permutation-arrows中的置换的阶是$\operatorname{lcm}(3, 2) = 6$。它的平方$\sigma^2 = (1\ 5\ 3)$的阶是$3$，它的立方$\sigma^3 = (2\ 4)$的阶是$2$，正如@prop:grp-order-of-power所预言的：$6/\gcd(6, 2) = 3$和$6/\gcd(6, 3) = 2$。$S_5$中没有任何元素的阶大于$6$，因为互不相交的循环的长度之和至多为 5。
:::

::: check chk:grp-order
1. 求$3$和$4$在$\mathbb{Z}/10$中的阶。
2. 求$(1\ 2\ 3\ 4)(5\ 6)$在$S_6$中的阶。
3. 如果$g$的阶是 10，那么$g^4$的阶是多少？$g^5$的阶是多少？
:::
