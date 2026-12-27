---
title: 乘法群
---

## 一致化元的幂与单位

设$K$具有离散赋值，设$U_K = \mathcal{O}_K^\times$为单位群，即$x$中满足$\lvert x \rvert = 1$的元素。对$n \geq 1$，令
$$ U_K^{(n)} = 1 + \pi^n\mathcal{O}_K , \qquad U_K^{(0)} = U_K . $$ {#eq:lcmp-unit-groups}
这些集合是$U_K$的子群：如果$\lvert x - 1 \rvert \leq \lvert \pi \rvert^n$和$\lvert y - 1 \rvert \leq \lvert \pi \rvert^n$，则$xy - 1 = x(y - 1) + (x - 1)$和$x^{-1} - 1 = -x^{-1}(x - 1)$有相同的界。$K^\times$是一个拓扑群，因为
$$ \bigl\lvert x^{-1} - y^{-1} \bigr\rvert = \frac{\lvert x - y \rvert}{\lvert x \rvert \lvert y \rvert} $$ {#eq:lcmp-inverse-distance}
显示逆映射是连续的。圆盘 $U_K^{(n)}$ 是点 1 邻域的一个基。

::: proposition prop:lcmp-units ($K^\times$的结构) {lean="none: the proof is long and is left to a later pass"}
设$K$具有离散赋值，其一致化元为$\pi$。

1. 映射 $\mathbb{Z} \times U_K \to K^\times$、$(n, u) \mapsto \pi^nu$是拓扑群的同构，其中 $\mathbb{Z}$是离散的。
2. $U_K$在$K$中是开也是闭的，每个$U_K^{(n)}$也是如此。
3. 若$K$是局部域，则$U_K$及所有$U_K^{(n)}$均为紧致的，$U_K^{(n)}$在$U_K$中具有有限指数，且$K^\times$是局部紧致的。
:::

::: proof
1. 每个$x \in K^\times$都可写成$\pi^nu$，其中$n = v_K(x)$且$u = x\pi^{-n} \in U_K$；且$n$和$u$由$x$唯一确定。该映射是连续同态。逆映射是连续的，因为$v_K$在满足$\lvert y - x \rvert < \lvert x \rvert$的$y$的圆盘上为常数。

2. $U_K$是开类$a + \mathfrak{m}_K$（$a \notin \mathfrak{m}_K$）的并集，它也是集合$\lvert x \rvert = 1$，该集合是闭集。对于$n \geq 1$，集合$U_K^{(n)}$是一个圆盘。

3. 这些集合在紧空间$\mathcal{O}_K$中是闭集。$U_K^{(n)}$的陪集是$U_K$的一个由不相交集合构成的开覆盖，因此是有限个。集合$\pi^nU_K$是开且紧的，并且覆盖了$K^\times$。
:::

@fig:lcmp-units将$K^\times$画成一系列圆环。每个圆环都是$U_K$的一个副本，而$U_K$模$\pi$有$q - 1$个类。该同构依赖于$\pi$的选择，且没有哪种选择优于其他选择。

::: figure fig:lcmp-units {fig=t5-lcmp-units width=0.95}
(a) 群$K^\times$，其中$K = \mathbb{Q}_5$，是圆环$v_K(x) = n$（$n = -1, 0, 1, 2$）的并集。这些圆环向内、向外无限延伸。(b) 圆环$v_K(x) = 0$就是$U_K$。它模 5 有四个类 1, 2, 3, 4。1 所在的类就是$U_K^{(1)}$，它模 25 有五个类 1, 6, 11, 16, 21。
:::

::: example ex:lcmp-unit-index ($\mathbb{Q}_5$ 模 25 的单位)
数 50 是$5^2 \cdot 2$，且是$-\frac{3}{10} = 5^{-1} \cdot (-\frac32)$。模 25 的单位类是模 5 非零的整数的$25 - 5 = 20$个类。因此$U_K^{(2)}$在$U_K$中的指数为 20。单位$-\frac32$属于 11 的类，因为$2 \cdot 11 = 22 \equiv -3 \pmod{25}$。
:::

## 开子群与闭子群

类域论将需要$K^\times$的有限指数子群。拓扑学给出了它们的分类。

::: lemma lem:lcmp-open-subgroups (开子群和闭子群)
设$G$是一个拓扑群，$H$是其子群。

1. 若$H$是开集，则$H$是闭集。若此外$G$是紧集，则$H$有有限指数。
2. 若$H$是闭集且有有限指数，则$H$是开集。
:::

::: proof
陪集$gH$通过乘以$g$与$H$同胚。$H$的补集是其他陪集的并集。若$H$为开集，则该并集为开集，因此$H$为闭集。若$G$为紧集，由陪集构成的开覆盖只有有限多个成员。若$H$为闭集且指数有限，则其补集是有限个闭集的并，因此为闭集。
:::

::: lean lem:lcmp-open-subgroups
:::

因此，开子群$H$⊆$K^\times$包含某个$U_K^{(n)}$，并且模$\pi^n$的计算可以判断一个单位是否属于$H$。例如，$\mathbb{Q}_2^\times$中的平方数群指数为 8，并包含$U_K^{(3)}$，即模 8 余 1 的单位（@prop:padl-squares）。

::: example ex:lcmp-squares-char-two (特征 2 中的平方数)
设$K = \mathbb{F}_2((t))$。在特征 2 中，我们有$(\sum a_it^i)^2 = \sum a_it^{2i}$。因此，平方数是仅含$t$的偶次幂的级数。这些级数组成的集合是闭集。单位$1 + t^{2n + 1}$不是平方数，且当$n \to \infty$时它趋于 1。因此，$K^\times$中的平方数群不是开集。由引理可知，它的指数是无限的。在$\mathbb{Q}_2$中，指数为 8。
:::

::: pitfall pit:lcmp-finite-index (一个有限指数的子群，但不是开子群)
在@lem:lcmp-open-subgroups的第二部分中需要“闭合”这个词。设$K = \mathbb{F}_2((t))$，设$V$为具有有限项的级数集合，它是向量空间$K$的一个子空间，该空间在$\mathbb{F}_2$上定义。由于$V \neq K$，存在一个线性映射$\lambda \colon K \to \mathbb{F}_2$，它在$V$上为零，在$K$上不为零：将$V$的一个基扩充为$K$的一个基。映射$\lambda$的核是$K$的加法群的一个指数为2的子群。它包含稠密集$V$，因此不是闭集。
:::

::: check chk:lcmp-units
1. 在$\mathbb{Q}_3$中，对于$\pi = 3$和$\pi = -3$，分别把$\frac{18}{25}$写成$\pi^nu$。
2. 在具有$q$个元素的剩余域的局部域中，$U_K^{(1)}$在$U_K$中的指数是多少？
3. 子群$\{5^n : n \in \mathbb{Z}\}$是否是$\mathbb{Q}_5^\times$的闭子群？是否是开子群？
:::
