---
title: 阶段测验答案
---

这些是@sec:s20-milestone-check的答案。@sec:s20-are-you-ready的答案与它的题目在同一页面。每个答案后括号内注明了本书需重新阅读的章节和节次。

1. 差值为 4、6、8、10，二阶差值均为 2。第 $n$项是 $n(n + 1)$，第 20 项是 $20 \cdot 21 = 420$。（第一章，@sec:npt-differences。）
2. 公差是$\frac{39 - 11}{10 - 3} = 4$，且$a_1 = 11 - 2 \cdot 4 = 3$，所以$a_n = 3 + 4(n - 1) = 4n - 1$。再由$4n - 1 = 2026$得到$n = 506.75$，它不是整数，所以2026不是这个数列的项。100到1000之间的项从$a_{26} = 103$到$a_{250} = 999$，共有$250 - 26 + 1 = 225$项。（第2章，@sec:ari-nth-term。）
3. $\frac{200 \cdot 201}{2} = 20\,100$。第二个和中的项是$4k + 3$，其中$k = 1$到$99$，所以共有99项，其值为$\frac{99 \cdot (7 + 399)}{2} = 20\,097$。（第3章，@sec:gau-arith-series。）
4. 前$n$项的和是$\frac{n(n + 1)}{2}$。当项数为$n = 44$时，和为990；当项数为$n = 45$时，和为1035。因此需要45项。（第三章，@sec:gau-backwards。）
5. 公比是$-2$，所以$a_n = 3 \cdot (-2)^{n - 1}$，且$a_{10} = 3 \cdot (-2)^9 = -1536$。对于$4, b, 25$，需要$b^2 = 4 \cdot 25 = 100$，所以$b = 10$。（第4章，@sec:gsq-nth-term和@sec:gsq-middle。）
6. $\frac{3^{11} - 1}{3 - 1} = \frac{177\,147 - 1}{2} = 88\,573$. （第五章，@sec:gsm-formula。）
7. $\displaystyle\sum_{k=1}^{20} (3k - 1) = 3 \cdot \frac{20 \cdot 21}{2} - 20 = 610$。接下来，$\frac{1}{k(k + 1)} = \frac{1}{k} - \frac{1}{k + 1}$，所以和相消后得到$1 - \frac{1}{100} = \frac{99}{100}$。（第6章，@sec:sig-rules和@sec:sig-telescoping。）
8. 项为 1, 3, 7, 15, 31, 63，猜测是 $a_n = 2^n - 1$。斐波那契数列为 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144。（第七章，@sec:rcs-rules和@sec:rcs-rabbits。）
9. 基础情形：$a_1 = 1 = 2^1 - 1$。归纳步骤：假设对某个$n \ge 1$，$a_n = 2^n - 1$成立。则$a_{n+1} = 2(2^n - 1) + 1 = 2^{n+1} - 1$。（第8章，@sec:dmn-principle。）
10. 对于$n = 1$，两边都是2。若公式对$n$成立，则加上$(n + 1)(n + 2)$得到$\frac{n(n + 1)(n + 2)}{3} + (n + 1)(n + 2) = \frac{(n + 1)(n + 2)(n + 3)}{3}$。对于第二个命题，$5 - 1 = 4$，以及$5^{n+1} - 1 = 5(5^n - 1) + 4$，当$5^n - 1$是4的倍数时，它能被4整除。（第八章，@sec:dmn-sums和@sec:dmn-divisibility。）
11. $\frac{20 \cdot 21 \cdot 41}{6} = 2870$和$\left(\frac{10 \cdot 11}{2}\right)^2 = 55^2 = 3025$。（第九章，@sec:sqc-squares-proof和@sec:sqc-cubes。）
12. 把各项分组：$\frac13 + \frac14 > \frac12$，然后$\frac15 + \dots + \frac18 > \frac12$，依此类推。每一组的和都大于$\frac12$，所以部分和会超过任何数。$1 - 1 + 1 - 1 + \dots$的部分和是$1, 0, 1, 0, \dots$，它们不会稳定在一个数上，所以该级数没有和。（第10章，@sec:inf-without-bound和@sec:inf-no-sum。）
13. $200 \cdot \frac{1.005^{60} - 1}{0.005} \approx 13\,954.01$. （第五章，@sec:gsm-savings。）
14. 付款额$P$满足$10\,000 = P \cdot \frac{1 - 1.01^{-12}}{0.01}$，所以$P \approx 888.49$。总利息为$12 \cdot 888.49 - 10\,000 = 661.88$。（第5章，@sec:gsm-loans。）
15. $\frac{8}{1 - \frac12} = 16$，并且$0.\overline{45} = \frac{45}{99} = \frac{5}{11}$。球下落2米，然后上下运动$2 \cdot \left(1.5 + 1.5 \cdot \frac34 + \dots\right) = 2 \cdot \frac{1.5}{1 - \frac34} = 12$米，所以总共走了14米。（第11章，@sec:igs-formula，@sec:igs-decimals和@sec:igs-bounce。）
