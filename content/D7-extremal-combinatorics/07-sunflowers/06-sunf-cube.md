---
title: 立方体中的太阳花
---

## 一次考虑所有大小

现在成员可以有任意大小，但地面集合是$[n]$。我们可以选择多少个$[n]$的子集，使得其中没有具有$r$片花瓣的“向日葵”？当$n \ge r - 1$时，所有$2^n$个子集都太多，因为$\emptyset, \{1\}, \dots, \{r-1\}$构成一个向日葵。对于$r = 3$和$n = 1, 2, 3, 4$，最大家族的成员数分别为2、3、5和8，这是通过完全搜索得到的。

::: example ex:sunf-cube-lower (一个下界)
设$n = 3q$，将$[n]$分成$q$个三元点组。取所有包含每个组中恰好两个点的集合。在一个组中，这些是三个二元组，它们都不含三瓣菊花。由@prop:sunf-product知，$q$个这样的族的乘积也不含三瓣菊花。它有$3^q = 3^{n/3}$个成员，且$3^{1/3} = 1.442\ldots$。因此，对于这些$n$，最大的族至少有$1.442^n$个成员。
:::

P. 埃尔德什和 E. 塞梅雷迪猜想：对每个$r \ge 3$，存在常数$c_r < 2$，使得$[n]$的任一不含$r$瓣菊花的子集族，对所有充分大的$n$至多有$c_r^n$个成员@erdosszemeredi1978。他们证明，这一结论可由菊花猜想推出。下一条命题是这一步骤的一个带具体数值的版本。

::: proposition prop:sunf-cube (从均匀族到立方体)
设$r \ge 2$和$C \ge 1$满足：对每个$w \ge 1$，每个多于$C^w$个互不相同的$w$元子集的族都含有一个$r$瓣菊花。设$n \ge 1$，并设$\mathcal{F}$是$[n]$的一个不含$r$瓣菊花的子集族。则
$$ \lvert \mathcal{F} \rvert \le 4 \cdot 2^{(1-c)n} , \qquad c = \min \Big( \frac{1}{6C}, \; 0.08 \Big) . $$ {#eq:sunf-cube}
:::

::: proof
思路：对中间大小的$a$，计数由成员$A$和具有$a - w$个点的$A$子集组成的对。该子集的链接是不含菊花的$w$-均匀族，因而很小。其他大小总共给出很少的集合。

*第一步，中间部分。* 设$\frac n3 \le a \le \frac{2n}{3}$，并设$\mathcal{F}_a$是$\mathcal{F}$中具有$a$个点的成员组成的族。设$w = \lfloor \frac{n}{6C} \rfloor$。则$w \le \frac n6 \le a$。先设$w \ge 1$。我们计数满足$S \subseteq A \in \mathcal{F}_a$且$\lvert S \rvert = a - w$的对$(S, A)$。每个$A$属于$\binom aw$个对。对每个$S$，集合$A \setminus S$构成一个不含$r$瓣菊花的$w$-均匀族，所以至多有$C^w$个。因此
$$ \lvert \mathcal{F}_a \rvert \binom aw \le \binom{n}{a-w} \, C^w . $$
所有$a$-集在$[n]$中的计数得到$\binom na \binom aw = \binom{n}{a-w} \binom{n-a+w}{w}$，因为每个$S$属于$\binom{n-a+w}{w}$个包含$a$个点的集合。我们进行除法运算得到
$$ \lvert \mathcal{F}_a \rvert \le \binom na \, \frac{C^w}{\binom{n-a+w}{w}} . $$ {#eq:sunf-cube-level}
分母中的二项式系数是$i = 1, \dots, w$个数的乘积，这些数依次为$\frac{n-a+i}{i}$。最小的因子是最后一个，且$n - a \ge \frac n3 \ge 2Cw$。所以
$$ \binom{n-a+w}{w} \ge \Big( \frac{n-a+w}{w} \Big)^w \ge (2C)^w , $$
并且 $\lvert \mathcal{F}_a \rvert \le 2^{-w} \binom na$。对于 $w = 0$ 这也成立。中间对所有 $a$ 的求和至多为 $2^{n-w}$。由于 $w > \frac{n}{6C} - 1$，它至多为 $2 \cdot 2^{(1-c)n}$。

*第二步，外侧大小。* 当$a \le \frac n3$时，有$1 \le 2^{n/3 - a}$。所以
$$ \sum_{0 \le a \le n/3} \binom na \le \sum_{a=0}^{n} \binom na \, 2^{n/3 - a} = 2^{n/3} \Big( \frac 32 \Big)^n = 2^{\beta n} , \qquad \beta = \log_2 3 - \frac 23 = 0.9182\ldots $$
大小$a \ge \frac{2n}{3}$的情况相同，因为$\binom na = \binom{n}{n-a}$。由于$1 - c \ge 0.92 > \beta$，两者合起来至多有$2 \cdot 2^{\beta n} \le 2 \cdot 2^{(1-c)n}$个集合。两步之和为@eq:sunf-cube。
:::

证明仅对这一个$w$使用假设，而这个$w$至多为$n$。因此我们可以代入已有的界。

::: corollary cor:sunf-cube-log (一个无需猜想的界限)
设$r \ge 2$和$n \ge 1$。$[n]$的任一不含$r$瓣菊花的子集族至多有
$$ 4 \cdot 2^{\, n - n / (192 \, r (\lfloor \log_2 n \rfloor + 1))} $$
个成员。
:::

::: proof
设$C = 32 r (\lfloor \log_2 n \rfloor + 1)$。由@thm:sunf-log-bound，对$1 \le w \le n$，每个多于$C^w$个互不相同的$w$元集的族都含有一个$r$瓣菊花。@prop:sunf-cube的证明仅对$w = \lfloor \frac{n}{6C} \rfloor \le n$需要这一点。这里$\frac{1}{6C} \le \frac{1}{384} < 0.08$，所以$c = \frac{1}{6C}$。
:::

所选集合在所有$2^n$个子集中的比例，比$\frac 1n$的任一幂趋近于0更快，但这个界不是指数级小。对较小的$n$，它什么也说明不了：它仅当$n > 384 \, r \, (\lfloor \log_2 n \rfloor + 1)$时才小于$2^n$，而对$r = 3$，这对所有$n \le 16128$都不成立。

::: pitfall pit:sunf-cube-uniform (对均匀族的界本身并不够)
可以尝试对所有大小$a \le n$把界$f_r(a) \le C^a$加起来。这个和约为$C^n$，而对$C \ge 2$，它并不比$2^n$好。证明只在链接的小大小$w$处使用这个界，那里$C^w$与$\binom{n-a+w}{w}$相比很小。
:::

## 三瓣及更多

对三瓣，该猜想是一个定理。E. Naslund 和 W. Sawin 于2017年用多项式方法证明，这样的族至多有$3(n+1) \sum_{k \le n/3} \binom nk$个成员[@naslundsawin2017]。这至多为$(1.89 + o(1))^n$。第九章给出证明（@thm:capm-naslund-sawin）。它不使用本章的均匀族界，也不适用于$r \ge 4$。

M. Bucić、F. He 和 H. Lee 的一篇预印本，日期为2026年10月19日，声称对每个$r \ge 3$证明了 Erdős 和 Szemerédi 的猜想[@bucichelee2026]。写作时它尚未经同行评审，本章不使用它。

::: check chk:sunf-cube
1. 找出$[2]$的三个子集组成的一个不含三瓣菊花的族，并说明全部四个子集都不行。
2. 在@prop:sunf-cube中令$C = 10$。上界是什么？对于哪些$n$，它小于$2^n$？
3. 证明@prop:sunf-cube时，哪一步需要所讨论的集合族中的所有集合具有相同的大小？
:::
