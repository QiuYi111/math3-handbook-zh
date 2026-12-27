---
title: 单位的阶
---

欧拉定理给出一个指数，把每个单位都送到 1。对单个单位来说，往往有更小的指数也能做到。模 11 时，$3^5 \equiv 1$，尽管$\varphi(11) = 10$；而模 12 时，每个单位都满足$a^2 \equiv 1$。

::: definition def:ord-order (模 \(n\) 的阶)
设$n \geq 2$，$\gcd(a, n) = 1$。$a$模$n$的**乘法阶**是使$a^k \equiv 1 \pmod n$成立的最小整数$k \geq 1$。记作$\operatorname{ord}_n(a)$，也常说$a$的阶。
:::

阶是存在的，因为由@prop:euler-theorem得$a^{\varphi(n)} \equiv 1$，所以存在某个指数$k \geq 1$使结论成立。只有单位才有阶：若$a^k \equiv 1$且$k \geq 1$，那么$a \cdot a^{k-1} \equiv 1$，所以$a$是单位。模 11 的各阶如下：

$$
\begin{array}{c|cccccccccc} a & 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 \\ \hline \operatorname{ord}_{11}(a) & 1 & 10 & 5 & 5 & 5 & 10 & 10 & 10 & 5 & 2 \end{array}
$$

这里的每一个数都整除10。这并非偶然，下一个结果说明了原因。

::: proposition prop:ord-divides (使结果为 1 的指数)
设 $\gcd(a, n) = 1$ 和 $d = \operatorname{ord}_n(a)$。则 $a^m \equiv 1 \pmod n$ 当且仅当 $d \mid m$。更一般地，$a^i \equiv a^j$ 当且仅当 $i \equiv j \pmod d$。特别地，$d$ 整除 $\varphi(n)$。
:::

::: proof
将$m$除以$d$：得到$m = qd + r$与$0 \leq r < d$。然后$a^m = (a^d)^q a^r \equiv a^r$。若$a^m \equiv 1$，则$a^r \equiv 1$，且$r = 0$，因为$d$是使结果为1的最小正指数。所以$d \mid m$。反之，若$m = qd$，则$a^m = (a^d)^q \equiv 1$。对于第二个结论，设$i \geq j$，并将$a^i \equiv a^j$乘以$a^j$的逆元：它成立当且仅当$a^{i-j} \equiv 1$，即当且仅当$d \mid i - j$。欧拉定理与第一个结论得出$d \mid \varphi(n)$。
:::

所以，$1, a, a^2, \dots, a^{d-1}$的幂是$d$个不同的单位，之后列表以周期$d$重复。在单位制的钟面上，$a$的幂形成一个长度为$d$的闭环，如@fig:ord-opening所示。该命题也使大幂的计算变得简单。模11时，$3^{1000} \equiv 1$，因为$5 \mid 1000$。

@fig:ord-orders-table列出了所有不超过20的模数的阶。在某些行中会出现等于$\varphi(n)$的阶，而在8、12、15、16和20对应的行中则不会出现。@sec:ord-which-n解释了这一规律。

::: figure fig:ord-orders-table {fig=t1-ord-orders-table width=0.95}
模 $n$的阶为 $n = 2, \dots, 20$。第 $n$行与第 $a$列的格子包含 $\operatorname{ord}_n(a)$，当 $a$不是单位元时则为一个点。蓝色格子的阶为 $\varphi(n)$。8、12、15、16 和 20 行（橙色）中没有蓝色格子。
:::

对$a$取幂时，阶会怎样变化？阶为$d$的单位的幂，其阶整除$d$。确切的值取决于最大公约数。

::: proposition prop:ord-order-of-power (幂的阶)
设 $\gcd(a, n) = 1$、$d = \operatorname{ord}_n(a)$ 和 $k \geq 1$。则
$$
\operatorname{ord}_n(a^k) = \frac{d}{\gcd(k, d)}.
$$
特别地，$a^k$的阶为$d$当且仅当$\gcd(k, d) = 1$。
:::

::: proof
设$g = \gcd(k, d)$。由@prop:ord-divides，$(a^k)^m \equiv 1$当且仅当$d \mid km$。两边除以$g$，这当且仅当$d/g$整除$(k/g) m$。由于$\gcd(d/g, k/g) = 1$，由欧几里得引理，这当且仅当$d/g \mid m$。所以满足条件的最小$m \geq 1$是$d/g$。
:::

模 11 下，2 的阶是 10。所以$4 = 2^2$的阶是$10/2 = 5$，$10 \equiv 2^5$的阶是$10/5 = 2$，$8 = 2^3$的阶是 10，如表所示。在幂$a, a^2, \dots, a^d$中，恰有$\varphi(d)$个具有满阶$d$，对应每一个与$d$互素的$k \leq d$。

下面两个关于阶与中国剩余定理的事实会很有用。设$\gcd(m, n) = 1$。则$a^e \equiv 1 \pmod{mn}$当且仅当$a^e \equiv 1$对模$m$和对模$n$都成立。因此由@prop:ord-divides，
$$
\operatorname{ord}_{mn}(a) = \operatorname{lcm}\bigl(\operatorname{ord}_m(a), \operatorname{ord}_n(a)\bigr).
$$
例如 $\operatorname{ord}_{77}(2) = \operatorname{lcm}(3, 10) = 30$，因为 2 对模 7 的阶是 3，对模 11 的阶是 10。

::: check chk:ord-order
1. 求 $\operatorname{ord}_{13}(3)$ 和 $\operatorname{ord}_{13}(2)$。
2. 2 模 7 的阶是 3。对哪些$m$有$2^m \equiv 1 \pmod 7$？求$2^{100} \bmod 7$。
3. 若$\operatorname{ord}_n(a) = 12$，$a^8$的阶是多少？$a^5$的阶是多少？
:::
