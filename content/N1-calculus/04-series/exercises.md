---
title: 练习
---

::: exercise exr:ser-first-partial-sums {level=1}
对于级数$\sum_{n=1}^\infty \frac{3}{4^n}$，把$s_1, s_2, s_3, s_4$算成小数，找出$s_n$的公式，并求出级数的和。要使$s_n$大于$0.999$，需要多少项？
:::

::: exercise exr:ser-decide-basic {level=1}
判断每个级数是否收敛，并说明所使用的测试方法。

1. $\sum \frac{n}{3n + 1}$.
2. $\sum \frac{1}{n^2 + n + 1}$.
3. $\sum \frac{5}{2^n}$.
4. $\sum \frac{1}{\sqrt[3]{n}}$.
5. $\sum \frac{n + 1}{n^3}$.
:::

::: exercise exr:ser-ratio-basic {level=1}
用比值法判断每个级数是否收敛：$\sum \frac{n^3}{3^n}$，$\sum \frac{4^n}{n!}$，$\sum \frac{n!}{10^n}$。在三个级数中，哪一个使得比值法无法得出结论？
:::

::: exercise exr:ser-alternating-basic {level=1}
证明$1 - \frac13 + \frac15 - \frac17 + \cdots$收敛。@thm:alternating-series-test要求多少项才能确保求和误差在$10^{-2}$以内？（在第16章中，该和为$\pi/4$。）
:::

::: exercise exr:ser-abs-cond {level=1}
对每个级数判断它是否绝对收敛、条件收敛或发散。

1. $\sum \frac{(-1)^n}{\sqrt{n}}$.
2. $\sum \frac{(-1)^n}{n^3}$.
3. $\sum (-1)^n \frac{n}{n^2 + 1}$.
4. $\sum (-1)^n \frac{2^n}{n^2}$.
:::

::: exercise exr:ser-telescoping-two {level=2}
将$\frac{1}{n(n + 2)}$写成$\frac{A}{n} + \frac{B}{n + 2}$。求$\sum_{n=1}^\infty \frac{1}{n(n + 2)}$的$s_n$，并求该级数的和。
:::

::: exercise exr:ser-nth-root-n {level=2}
证明 $\sqrt[n]{n} \to 1$。将 $\sqrt[n]{n} = 1 + h_n$ 用 $h_n \ge 0$ 表示，并利用二项式定理证明 $n \ge \frac{n(n - 1)}{2} h_n^2$ 对于 $n \ge 2$ 成立。
:::

::: exercise exr:ser-limit-comparison {level=2}
判断这些级数是否收敛。

1. $\sum \bigl(\sqrt{n + 1} - \sqrt{n}\bigr)$.
2. $\sum \frac{\sqrt{n + 1} - \sqrt{n}}{n}$.
3. $\sum \frac{1}{n^{1 + 1/n}}$.
:::

::: exercise exr:ser-condensation-log {level=2}
本题使用$\ln$，该式由第16章定义；仅使用$\ln$是递增的、在$(1, \infty)$上为正，以及$\ln 2^k = k \ln 2$。用@prop:ser-condensation证明$\sum_{n \ge 2} \frac{1}{n \ln n}$发散，且$\sum_{n \ge 2} \frac{1}{n (\ln n)^2}$收敛。
:::

::: exercise exr:ser-brackets {level=2}
设$\sum a_n$收敛于$L$，且设$1 \le n_1 < n_2 < \cdots$。将项分组为$b_1 = a_1 + \dots + a_{n_1}$、$b_2 = a_{n_1 + 1} + \dots + a_{n_2}$，依此类推。证明$\sum b_k$收敛于$L$。通过一个例子说明其逆命题不成立。
:::

::: exercise exr:ser-error-compute {level=2 compute=true}
使用@sec:series-alternating中的函数`AlternatingSum`，或用自己编写的程序，对$1 - \frac13 + \frac15 - \cdots$进行计算（第16章已给出其和为$\pi/4$）。

1. 对于容差$10^{-2}$、$10^{-4}$和$10^{-6}$，分别增加了多少项？将实际误差与误差界限进行比较。
2. 把`RatioSum`用于$\sum_{n \ge 1} \frac{1}{n^2 2^n}$，取$q = \tfrac12$和$m = 1$。为什么$q$和$m$的这些取值是有效的？需要多少项才能使和落在$10^{-10}$以内？
:::

::: exercise exr:ser-mertens-check {level=2 compute=true}
设$a_n = \frac{(-1)^n}{n + 1}$且$b_n = \frac{1}{2^n}$，其中$n \ge 0$，于是$\sum a_n = \ln 2$（第16章）且$\sum b_n = 2$。用程序计算柯西乘积的项$c_n$，以及$N = 10, 100, 1000$时的部分和$C_N = c_0 + \dots + c_N$，并与$2 \ln 2 \approx 1.386294$比较。本章的哪个结果预测$C_N$收敛，而$\sum a_n$只是条件收敛？
:::

::: exercise exr:ser-root-stronger {level=3}
1. 设 $a_n = 2^{-n + (-1)^n}$。证明比值 $a_{n+1}/a_n$ 没有极限，但 $\sqrt[n]{a_n} \to \tfrac12$。$\sum a_n$ 收敛吗？
2. 设 $a_n > 0$与 $a_{n+1}/a_n \to q$，其中 $0 < q < \infty$。证明 $\sqrt[n]{a_n} \to q$。因此，每当比值判别法有结论时，根值判别法也作出相同的判断。
:::

::: exercise exr:ser-rearrange-infinity {level=3}
找出一个$1 - \frac12 + \frac13 - \frac14 + \cdots$的重排，使其部分和趋于$\infty$。证明每个项恰好出现一次，且部分和趋于$\infty$。
:::

::: exercise exr:ser-pos-neg-parts {level=3}
对实数$x$，令$x^+ = \max(x, 0)$和$x^- = \max(-x, 0)$，于是$x = x^+ - x^-$且$|x| = x^+ + x^-$。证明$\sum a_n$绝对收敛，当且仅当$\sum a_n^+$和$\sum a_n^-$都收敛，并且此时$\sum a_n = \sum a_n^+ - \sum a_n^-$。再证明：对于条件收敛级数，$\sum a_n^+$和$\sum a_n^-$都发散。
:::

::: exercise exr:ser-sqrt-terms {level=3}
设 $a_n \ge 0$，且 $\sum a_n$收敛。证明 $\sum \frac{\sqrt{a_n}}{n}$收敛。通过一个例子说明 $\sum \sqrt{a_n}$可能发散。
:::

::: exercise exr:ser-n-an {level=3}
设$(a_n)$随$a_n \ge 0$递减，且$\sum a_n$收敛。证明$n a_n \to 0$。通过一个例子说明“递减”这一条件是必要的。
:::

::: exercise exr:ser-primes {level=4 source=aigner2018}
设$p_1 = 2, p_2 = 3, p_3 = 5, \dots$为素数。通过埃爾多斯的如下计数论证，证明$\sum_i \frac{1}{p_i}$发散。假设该级数收敛，则存在一个$k$，使得$\sum_{i > k} \frac{1}{p_i} < \frac12$成立。将素数$p_1, \dots, p_k$称为小素数，其余称为大素数，并固定一个大的$N$。

1. 最多有$N/2$个数$1, \dots, N$具有大的质因数。
2. 把每个满足$n \le N$的数写成$n = m^2 r$，其中$r$是若干互不相同的质数的乘积。证明这样的数至多有$2^k \sqrt{N}$个。
3. 找出一个$N$，使得第1部分和第2部分相互矛盾。
:::

## 谈谈它

- 与同伴讨论，什么叫做相加无穷多个数。$0.999\ldots = 1$是关于数字的事实，还是定义的选择？
- 调和级数发散，但用浮点数累加各项的计算机在某一时刻就不再增长。讨论原因，以及这对“数值证据能否说明收敛”意味着什么。
- 讨论为何式子$1 - \frac12 + \frac13 - \cdots$中的项的顺序重要，而式子$1 - \frac14 + \frac19 - \cdots$中则不重要。使用@fig:ser-rearrangement。
- 用@fig:ser-harmonic-blocks向同伴解释：为什么尽管$1 + \frac12 + \frac13 + \cdots$的各项都趋于0，它的和却能超过任何界限。
- 一个小项目：编写一个程序，对用户选定的目标$c$，应用@thm:riemann-rearrangement中的贪心规则，并绘制部分和。需要多少项才能保持在$0.01$之内接近$c = 2$？与$c = -1$比较。
