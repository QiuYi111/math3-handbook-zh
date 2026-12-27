---
title: 比较增长
---

算法的运行时间由几种函数构成：对数函数、幂函数、指数函数和阶乘函数。本节按增长速度排列它们。下表展示了在每秒执行$10^9$步的机器上，这些函数在实际情况中的含义。

| 步骤 | $n = 10$ | $n = 100$ | $n = 1000$ | $n = 10^6$ |
|:--|--:|--:|--:|--:|
| $\log_2 n$ | 3 纳秒 | 7 纳秒 | 10 纳秒 | 20 纳秒 |
| $n$ | 10 纳秒 | 100 纳秒 | 1 微秒 | 1 毫秒 |
| $n \log_2 n$ | 33 纳秒 | 664 纳秒 | 10 微秒 | 20 毫秒 |
| $n^2$ | 100 纳秒 | 10 微秒 | 1 毫秒 | 17 分钟 |
| $n^3$ | 1 微秒 | 1 毫秒 | 1 秒 | 32 年 |
| $2^n$ | 1 微秒 | $4 \cdot 10^{13}$ 年 | $3 \cdot 10^{284}$ 年 | 长得多 |

这里 ns 是纳秒，即$10^{-9}$秒；µs 是微秒，即$10^{-6}$秒。机器更快时，表中每个数值都除以一个常数。但情况不会改变：一个需要$2^n$步的算法，在任何机器上处理$n = 100$时都没有用。

## 慢与快

要说一个函数比另一个函数增长得快得多，我们使用极限的概念。如果对每个实数$\delta > 0$，都存在一个$n_0$，使得对所有$n \ge n_0$都有$|u(n)| < \delta$，就说序列$u(n)$*趋于0*，记为$u(n) \to 0$。当$f(n)/g(n) \to 0$成立，且对大的$n$有$g(n) \ne 0$时，我们说$g$比$f$增长得快。

若$g$的增长速度比$f$快，则$f(n) = O(g(n))$：取$\delta = 1$，因此对大的$n$有$|f(n)| < |g(n)|$。但$g(n)$并非$O(f(n))$。事实上，若$|g(n)| \le C |f(n)|$对$n \ge n_1$成立，则对那些$n$有$|f(n)/g(n)| \ge 1/C$，这与$f(n)/g(n) \to 0$中的$\delta = 1/C$相矛盾。

::: proposition prop:growth-hierarchy (增长的顺序)
设$k \ge 1$为整数，$c > 1$为实数。则

1. $n^k / c^n \to 0$: 每个指数函数的增长速度都快于每个幂函数；
2. $c^n / n! \to 0$ 和 $n! / n^n \to 0$；
3. $(\log_2 n)^k / n \to 0$：对数的任意次幂都比$n$增长得慢。

所以在这个列表中
$$ \log_2 n, \quad n, \quad n \log_2 n, \quad n^2, \quad n^3, \quad 2^n, \quad 3^n, \quad n!, \quad n^n $$
每个函数的增长速度都快于前一个函数。
:::

::: proof
证明留待@exr:asy-growth-proof。
:::

::: lean prop:growth-hierarchy
:::

@exr:asy-growth-proof的方法还表明，对每个实数$\varepsilon > 0$，$(\log_2 n)^k / n^{\varepsilon} \to 0$都成立：在第3部分中，把第1部分中的相应$c = 2^{\varepsilon}$用在这里。这里用到了实数幂，实数幂由N1定义。@fig:growth-curves的曲线展示了$n$较小时这一排序的结果。当$n$较小时，顺序可能不同，如$2^3 < 3^2$所示；而这个命题只讨论$n$较大的情形。

## 对数

不同底数的对数相差一个常数因子：$\log_a n = \log_b n / \log_b a$。因此，对于所有底数$a, b > 1$，有$\log_a n = \Theta(\log_b n)$，我们写作$O(\log n)$，无需注明底数。在指数中底数很重要：$2^{\log_2 n} = n$，而$2^{\log_4 n} = \sqrt{n}$。

自然对数 $\ln$是以 $e \approx 2.718$为底的对数。我们从微积分中使用两个关于它的事实：$\ln$是递增的，且
$$ 1 - \frac{1}{y} \le \ln y \le y - 1 \qquad \text{for all } y > 0 . $$ {#eq:asy-ln-bounds}

::: proposition prop:harmonic-log (调和数)
对于每一个$n \ge 1$，调和数$H_n = 1 + \frac{1}{2} + \dots + \frac{1}{n}$满足
$$ \ln(n + 1) \le H_n \le 1 + \ln n . $$
所以$H_n = \Theta(\log n)$，并且$H_n = \ln n + O(1)$。
:::

::: proof
设$k \ge 1$和$y = (k+1)/k$。则$y - 1 = 1/k$和$1 - 1/y = 1/(k+1)$，所以@eq:asy-ln-bounds给出
$$ \frac{1}{k+1} \le \ln(k+1) - \ln k \le \frac{1}{k} . $$
把$k = 1, \dots, n$的右端不等式相加。对数的差值逐项相消，得到$\ln(n+1) - \ln 1 = \ln(n+1)$，所以$\ln(n+1) \le H_n$。把$k = 1, \dots, n - 1$的左端不等式相加，得到$H_n - 1 \le \ln n$。
:::

::: lean prop:harmonic-log
:::

例如，$H_{10^6}$介于$\ln(10^6 + 1) \approx 13.82$与$1 + 13.82 = 14.82$之间；其值约为14.39。第15章发现，收集优惠券的人平均需要$n H_n$个盒子，所以这个数是$n \ln n + O(n)$。当算法在第$k$轮执行$n/k$步时，也会出现类似$\sum_{k=1}^n 1/k$的求和：总和为$n H_n = \Theta(n \log n)$。

## 阶乘

$n!$增长得有多快？@prop:growth-hierarchy的第2部分把它排在指数函数与$n^n$之间。对算法来说，它的对数更重要，因为第7节表明，排序大约需要$\log_2 n!$次比较。上界很容易得到：$n! \le n^n$，所以$\log_2 n! \le n \log_2 n$。同样增长速度的下界可以由最大的那些因子得出：$n!$中最大的$\lceil n/2 \rceil$个因子$n, n-1, \dots, n - \lceil n/2 \rceil + 1$都至少为$n/2$。所以对$n \ge 2$有$n! \ge (n/2)^{n/2}$，并且
$$ \tfrac{n}{2} \log_2 \tfrac{n}{2} \le \log_2 n! \le n \log_2 n . $$ {#eq:asy-log-factorial}
因为对$n \ge 4$有$\frac{n}{2} \log_2 \frac{n}{2} = \frac{n}{2} (\log_2 n - 1) \ge \frac{n}{4} \log_2 n$，所以得到$\log_2 n! = \Theta(n \log n)$。

微积分给出了精确得多的结果，即斯特林公式@stirling1730：$n! / \bigl( \sqrt{2 \pi n} \, (n/e)^n \bigr)$趋于1。所以$\log_2 n! = n \log_2 n - n \log_2 e + O(\log n)$。

::: check chk:asy-growth
1. 按增长速度排序：$n^2$, $\sqrt{n}$, $(1.01)^n$, $n^{100}$, $\log_2 n$, $n!$。
2. 根据表格，一个用时$n^2$步的算法要在一秒内完成，$n$最大可以是多少？如果用时$2^n$步呢？
3. 检查 @prop:harmonic-log 是否符合 $n = 1, 2, 3$。使用 $\ln 2 \approx 0.693$、$\ln 3 \approx 1.099$ 和 $\ln 4 \approx 1.386$。
:::
