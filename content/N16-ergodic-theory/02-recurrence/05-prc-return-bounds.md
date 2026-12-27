---
title: 一个集合何时与自身相交
---

$A$ 的第一个点何时返回？我们考察 $n$ 与 $\mu(A \cap T^{-n}A) > 0$：在这样的时刻，$A$ 中存在正测度的部分重新进入 $A$。设 $(X, \mathcal{B}, \mu, T)$ 为一个系统和 $\mu(A) > 0$。

::: proposition prop:prc-soon (很快就会回来)
有一个$n$，有$1 \le n \le \frac{1}{\mu(A)}$和$\mu(A \cap T^{-n}A) > 0$。
:::

::: proof
设 $N = \lfloor 1/\mu(A) \rfloor$。集合 $N + 1$、$A, T^{-1}A, \dots, T^{-N}A$的总测度为 $(N + 1)\mu(A) > 1$。因此其中两个集合，比如 $T^{-i}A$与 $T^{-j}A$，满足 $i < j$，其交集是一个正测度的集合。该集合是 $T^{-i}(A \cap T^{-(j-i)}A)$，所以它的测度为 $A \cap T^{-(j-i)}A$，且 $1 \le j - i \le N$。
:::

没有仅依赖于$\mu(A)$的更优界（@exr:prc-soon-sharp）。对于$A = [0, 0.1)$，该界为$10$，黄金旋转首次返回的时间为$5$。

集合$R_A = \{ n \ge 1 : \mu(A \cap T^{-n}A) > 0 \}$由@thm:prc-poincare可知是无限的。它的空隙也有界。

::: definition def:prc-syndetic (Syndetic 集合)
一个** syndetic 集**是正整数集合 $S$，对于某个 $L$，每个连续包含 $L$ 个正整数的区间都包含集合 $S$ 中的一个元素。
:::

$7$的倍数是一个 syndetic 集合，而平方数则不是。

::: theorem thm:prc-difference (一个集合的返回时间是 syndetic 的。)
设$(X, \mathcal{B}, \mu, T)$为一个系统且$\mu(A) > 0$。则$n \ge 1$的带有$\mu(A \cap T^{-n}A) > 0$的集合$R_A$是 syndetic 的。
:::

::: proof
观察那些$0 = n_1 < n_2 < \dots < n_k$的家族，其中集合$T^{-n_i}A$两两仅在零测集上相交。则$k \mu(A) \le 1$，因此我们可以取一个具有最大$k$的家族。设$m \ge 1$和$n = m + n_k$。由于$n > n_k$，再加入$n$的家族已不再被允许。所以$T^{-n}A$与某个$T^{-n_i}A$在正测度上相交，如上所述$n - n_i \in R_A$。这个数值介于$m$和$m + n_k$之间。因此$L = n_k + 1$对每个块都成立。
:::

对于黄金旋转和$A = [0, 0.1)$，集合$R_A$由满足$n\alpha$与某个整数的距离不超过$0.1$的$n$组成：$5, 8, 13, 21, 26, 29, 34, 42, 47, 50, 55, \dots$这里的间隔是$3$、$5$和$8$。数$L$依赖于$T$，而不只依赖于$\mu(A)$：对于小角度的旋转，它很大。

第3章的辛钦定理指出，对于一个 syndetic 集合的时间点，有 $\mu(A \cap T^{-n}A) > \mu(A)^2 - \varepsilon$。第11章研究 $A \cap T^{-n}A \cap \dots \cap T^{-kn}A$。下一节在不引入测度的情况下完成这一内容。

::: check chk:prc-return-bounds
1. 整数集合$n \ge 1$中具有偶数位十进制数字的元素是否是 syndetic 的？
2. 求二倍映射的$R_A$，以及$A = [0, \frac12)$，求$A = [0, \frac14) \cup [\frac12, \frac34)$和旋转角度为$\frac14$的对应值。
:::
