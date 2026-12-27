---
title: 练习
---

::: exercise exr:rec-solve-distinct {level=1}
在给定初始值的条件下，对$n \ge 2$求解各个递推式，并用$a_2$和$a_3$验证你的公式。

1. $a_n = 5a_{n-1} - 6a_{n-2}$，其中$a_0 = 1$、$a_1 = 4$。
2. $a_n = a_{n-1} + 2a_{n-2}$，其中$a_0 = 2$、$a_1 = 1$。
3. $a_n = 9a_{n-2}$，其中$a_0 = 0$、$a_1 = 6$。
:::

::: exercise exr:rec-characteristic {level=1}
写出每个递推式的特征多项式，求出它的各个根及其重数，并写出@thm:repeated-roots-solution给出的所有解的形式。

1. $a_n = 2a_{n-1} + 3a_{n-2}$.
2. $a_n = 6a_{n-1} - 11a_{n-2} + 6a_{n-3}$. （提示：1 是一个根。）
3. $a_n = 2a_{n-1} - a_{n-2}$.
4. $a_n = a_{n-1} + a_{n-2} - a_{n-3}$.
:::

::: exercise exr:rec-first-order {level=1}
用@thm:inhomogeneous-solution对$n \ge 1$求解各个递推式，并验证前三项。

1. $a_n = 3a_{n-1} + 2$，其中$a_0 = 0$。
2. $a_n = a_{n-1} + 2n - 1$，其中$a_0 = 0$。
3. $a_n = -a_{n-1} + 4$，其中$a_0 = 1$。
:::

::: exercise exr:rec-hanoi-count {level=1}
把汉诺塔的圆盘从最小到最大依次编号为$1, \dots, n$，并按照@prop:hanoi-moves的解法操作。

1. 证明圆盘$n$移动1次，圆盘$n - 1$移动2次。圆盘$j$移动多少次？验证各圆盘移动的次数之和为$2^n - 1$。
2. 10个圆盘需要移动多少次？最小的圆盘移动多少次？
3. 最小的圆盘在第几次移动中移动？与@fig:rec-hanoi比较。
:::

::: exercise exr:rec-domino-strip {level=2}
设$d_n$是用多米诺骨牌铺满$2 \times n$格长条的方法数，如@fig:rec-dominoes所示，其中$d_0 = 1$。

1. 证明当$n \ge 2$时$d_n = d_{n-1} + d_{n-2}$成立，并推出$d_n = F_{n+1}$。（观察第一列的格子。）
2. 在$2 \times n$长条的多米诺骨牌铺法与$1 \times n$长条的方形和多米诺骨牌铺法（见@prop:rec-square-domino）之间找一个双射。
:::

::: exercise exr:rec-no-adjacent-ones {level=2}
设$w_n$是字母表$\{0, 1\}$上长度为$n$、且没有两个相邻的1的词的数量。例如$w_3 = 5$：000，001，010，100 和 101。

1. 证明当$n \ge 2$时$w_n = w_{n-1} + w_{n-2}$成立，并且$w_n = F_{n+2}$。
2. 推出$[n]$中不含两个连续数的子集的个数。$[10]$中有多少个这样的子集？
3. 建立并求解一个递推式，求出在字母表$\{0, 1, 2\}$上长度为$n$且没有两个相邻的非零字母的词的个数。
:::

::: exercise exr:rec-hanoi-adjacent {level=2}
在汉诺塔的一个变种中，柱子排成一行。一个圆盘只能在相邻柱子之间移动：从第1根柱子到第2根，从第2根到第3根，或返回。塔必须从第1根柱子移动到第3根柱子。

1. 证明最少移动次数$a_n$满足$a_n = 3a_{n-1} + 2$，其中$a_0 = 0$。
2. 解这个递推关系。
3. 证明这个解法会经过三根针杆上$n$个圆盘的所有排列，且没有圆盘压在小圆盘上。（这样的排列共有$3^n$种。）
:::

::: exercise exr:rec-inhomogeneous {level=2}
用@prop:rec-particular求一个特解，然后对$n \ge 1$求解各个递推式。

1. $a_n = 2a_{n-1} + n$，其中$a_0 = 0$。
2. $a_n = 2a_{n-1} + 2^n$，其中$a_0 = 1$。
3. $a_n = 4a_{n-1} - 4a_{n-2} + 2^n$，$n \ge 2$，其中$a_0 = a_1 = 0$。
:::

::: exercise exr:rec-divide-conquer {level=2}
有一种算法用三次$n/2$位数的乘法和若干次加法，算出两个$n$位数的乘积。设$K(n)$为步骤数，其中$n$是2的幂，且
$$ K(n) = 3K(n/2) + n , \qquad K(1) = 1 . $$
令$n = 2^j$，解关于$k_j = K(2^j)$的递推式。用$n$表示答案，其中$3^j = n^{\log_2 3}$，并与学校笔算乘法的$n^2$步比较。
:::

::: exercise exr:rec-fibonacci-compute {level=2 compute=true}
编写一个程序，用三种方法计算$F_n$：按@alg:fib-iter的循环方法用64位整数计算；按@alg:fast-doubling用大整数计算；按@prop:rec-fib-nearest用双精度浮点数计算。

1. 找出使浮点数值出错的最小$n$，以及使64位整数循环溢出的最小$n$。
2. 比较用大整数的循环和快速倍增法在$n = 10^4$、$10^5$和$10^6$时的运行时间。
3. 对$n \le 1000$，验证卡西尼恒等式$F_{n+1} F_{n-1} - F_n^2 = (-1)^n$。
:::

::: exercise exr:rec-binet-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，`Real.goldenRatio`就是$\phi$，`Real.goldenConj`就是$\psi$；符号`φ`和`ψ`在`open scoped goldenRatio`之后可用。定理`Real.goldenRatio_sq`说的是`φ ^ 2 = φ + 1`，而`Real.coe_fib_eq`说明对每个`n : ℕ`，都有`(Nat.fib n : ℝ) = (φ ^ n - ψ ^ n) / √5`。

1. 在 Lean 中陈述$n = 10$时的@thm:binet，并用`Real.coe_fib_eq`证明它。
2. 由`Real.goldenRatio_sq`出发，利用`ring`或`linear_combination`证明`φ ^ 3 = 2 * φ + 1`。
3. 用`Nat.fib_add_two`逐步证明`Nat.fib 12 = 144`，并与`decide`对比。
:::

::: lean exr:rec-binet-lean
:::

::: exercise exr:rec-repeated-root {level=3}
1. 在$a_0 = 1$和$a_1 = 4$的条件下解$a_n = 4a_{n-1} - 4a_{n-2}$。
2. 设 $s_n = 0^2 + 1^2 + \dots + n^2$。证明 $(s_n)$满足多项式 $(x - 1)^4$，意义如第3节所述。推知 $s_n$是关于 $n$的次数不超过3的多项式，并由 $s_0, s_1, s_2, s_3$求出它。
3. 一般地，当$j < m$时，$n^j r^n$满足$(x - r)^m$，而无需使用@thm:repeated-roots-solution：使用@lem:rec-peel和@lem:rec-step。
:::

::: exercise exr:rec-binet-identities {level=3}
使用@thm:binet和@eq:rec-phi-facts来证明，对每一个$n \ge 1$：

1. 卡西尼恒等式 $F_{n+1} F_{n-1} - F_n^2 = (-1)^n$。
2. $F_n^2 + F_{n+1}^2 = F_{2n+1}$.
3. 设 $L_n = \phi^n + \psi^n$。证明 $L_0 = 2$、$L_1 = 1$ 和 $L_n = L_{n-1} + L_{n-2}$，使得每一个 $L_n$ 都是整数。这些称为卢卡斯数。然后证明 $L_n = F_{n-1} + F_{n+1}$ 和 $F_{2n} = F_n L_n$。
:::

::: exercise exr:rec-fibonacci-gcd {level=3}
1. 证明对每个$n \ge 0$，都有$\gcd(F_n, F_{n+1}) = 1$。
2. 利用@prop:rec-doubling证明：对所有$k, m \ge 1$，$F_m$都整除$F_{km}$。
3. 证明 $\gcd(F_m, F_n) = F_{\gcd(m, n)}$。（提示：先证明 $\gcd(F_{m+n}, F_m) = \gcd(F_n, F_m)$，然后在 $m$ 和 $n$ 上应用欧几里得算法的步骤。）
:::

::: exercise exr:rec-regions-space {level=3}
1. 在平面上画$n$个圆，使每两个圆交于两点，且没有三个圆交于同一点。为区域数建立递推关系，并证明当$n \ge 1$时它等于$n^2 - n + 2$。
2. 空间中的平面处于一般位置，是指每三个平面交于一点，没有四个平面交于同一点，且没有两个平面平行。证明：$n$个这样的平面把空间分成$P_n = P_{n-1} + L_{n-1}$个区域，其中$L_{n-1}$是@prop:lines-regions的个数。由此推出$P_n = \frac{n^3 + 5n + 6}{6}$。
:::

::: exercise exr:rec-squaring-lucas {level=3}
设 $a_0 = 3$ 和 $a_{n+1} = a_n^2 - 2$。

1. 计算 $a_1$、$a_2$ 和 $a_3$。
2. 设 $x = \phi^2$。证明 $x + 1/x = 3$，并由数学归纳法证明 $a_n = x^{2^n} + x^{-2^n}$。
3. 利用@exr:rec-binet-identities中的卢卡斯数，推出$a_n = L_{2^{n+1}}$，并证明$a_n$是最接近$\phi^{2^{n+1}}$的整数。
:::

::: exercise exr:rec-pisano {level=4 source=wall1960}
设$m \ge 2$。本题研究斐波那契数除以$m$时的余数，正如 D. D. Wall 在1960年所做的那样 [@wall1960]。

1. 证明：当$n \ge 0$时，数对$(F_n \bmod m, F_{n+1} \bmod m)$至多取$m^2$个不同的值，所以其中有两个相等。倒着使用递推规则$F_{n-1} = F_{n+1} - F_n$，证明序列$(F_n \bmod m)$从开头起就是周期的：存在$p \ge 1$，使得对每个$n$，都有$F_{n+p} \equiv F_n \pmod m$。令$\pi(m)$为满足条件的最小$p$。
2. 证明 $\pi(2) = 3$ 和 $\pi(5) = 20$。
3. 证明$\pi(10)$是$\pi(2)$和$\pi(5)$的最小公倍数，并推导出$\pi(10) = 60$。因此，斐波那契数的末位数字以周期60重复。
4. 证明$F_{\pi(m)} \equiv 0$和$F_{\pi(m)+1} \equiv 1 \pmod m$，以及$\pi(m) \le m^2$。
:::

## 谈谈它

- 在第1节的每个问题中，我们都把一个大小为$n$的对象分成一个更小的对象和一小部分。请从第1章或第2章中选一个计数问题，与同伴一起找出这样的分法。
- 比内公式中含有5的平方根，而公式的值总是整数。讨论一下：为什么这并不矛盾？$\psi^n$在其中起了什么作用？
- 第2节和第3节的定理把关于无穷序列的问题化为关于一个次数为$k$的多项式的问题。讨论一下：在实践中，哪一部分工作仍然困难？
- 什么时候关于$F_n$的公式比快速程序更有用？什么时候反过来？请参考第5节中Go程序的结果。
- 从前几项得出的猜测可能是错的，例如@pit:rec-guess。讨论一下：什么让你相信一个猜测？什么让你去证明它？
