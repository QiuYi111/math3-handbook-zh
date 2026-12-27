---
title: 练习
---

::: exercise exr:rcp-compute {level=1}
利用二次互反律及其补充定理，计算$\left(\frac{17}{101}\right)$、$\left(\frac{71}{73}\right)$和$\left(\frac{-21}{31}\right)$。三个模数都是质数。
:::

::: exercise exr:rcp-minus-three {level=1}
证明：对每个素数$p > 3$，都有$\left(\frac{-3}{p}\right) = \left(\frac{p}{3}\right)$。列出50以下使$-3$为平方数的素数。
:::

::: exercise exr:rcp-gauss-five {level=1}
设 $\zeta = e^{2\pi i/5}$。证明 $g = \zeta - \zeta^2 - \zeta^3 + \zeta^4 = 2\cos 72^\circ - 2\cos 144^\circ$，并利用 $\cos 72^\circ = (\sqrt 5 - 1)/4$证明 $g = \sqrt 5$。
:::

::: exercise exr:rcp-eisenstein-compute {level=1}
用艾森斯坦引理计算$\left(\frac{5}{11}\right)$和$\left(\frac{3}{13}\right)$。用平方根验算每个答案。
:::

::: exercise exr:rcp-seven {level=2}
证明：对奇素数$p \neq 7$，$\left(\frac{7}{p}\right) = 1$当且仅当$p \equiv \pm 1, \pm 3, \pm 9 \pmod{28}$。
:::

::: exercise exr:rcp-ten {level=2}
求模 40 的哪些剩余类$p$使得 10 是模素数$p$的平方剩余。
:::

::: exercise exr:rcp-jacobi-compute {level=2}
10007 是质数。按 @alg:rcp-jacobi 计算$\left(\frac{2024}{10007}\right)$，并列出每轮的数对$(a, n)$。2024 是不是模 10007 的平方？
:::

::: exercise exr:rcp-jacobi-21 {level=2}
列出模21的单位$a$，满足$\left(\frac{a}{21}\right) = 1$；再列出模21中是平方数的单位。哪些单位在第一个列表中而不在第二个列表中？
:::

::: exercise exr:rcp-8k3 {level=2}
设$p_1, \dots, p_r$为满足$\equiv 3 \pmod 8$的素数，并设$N = (p_1 \cdots p_r)^2 + 2$。证明$N$的每个素因子$q$都满足$\left(\frac{-2}{q}\right) = 1$，因此$q \equiv 1$或$3 \pmod 8$。由此推出：满足$\equiv 3 \pmod 8$的素数有无穷多个。
:::

::: exercise exr:rcp-5k4 {level=2}
设$n \geq 2$且$N = 5 (n!)^2 - 1$。证明$N$的每个素因子$q$都满足$\left(\frac{5}{q}\right) = 1$，因此$q \equiv \pm 1 \pmod 5$。由此推出：$N$的某个素因子满足$\equiv 4 \pmod 5$且大于$n$，因此满足$\equiv 4 \pmod 5$的素数有无穷多个。
:::

::: exercise exr:rcp-test-pairs {level=2 compute=true}
编写一个程序，对所有小于1000的互异奇素数对，检查二次互反律，并对每个符号使用欧拉准则。有多少对满足$p \equiv q \equiv 3 \pmod 4$？将你的程序结果与`examples/T1/qres/jacobi_test.go`中的测试进行比较。
:::

::: exercise exr:rcp-gauss-square-direct {level=3}
本题用复数证明$g^2 = \left(\frac{-1}{p}\right) p$。设$g_b = \sum_a \left(\frac{a}{p}\right) \zeta^{ab}$，则$g_b = \left(\frac{b}{p}\right) g$由@prop:rcp-shift得。

1. 证明 $g_b g_{-b} = \left(\frac{-1}{p}\right) g^2$ 对于 $1 \leq b \leq p - 1$。
2. 将 $\sum_{b=1}^{p-1} g_b g_{-b}$ 按 $a$、$c$ 和 $b$ 展开，并先对 $b$ 求和。
3. 推导出 $(p - 1) \left(\frac{-1}{p}\right) g^2 = p (p - 1)$。
:::

::: exercise exr:rcp-squares-count {level=3}
设$p$和$q$是互异的奇素数，令$N$为$x_1^2 + \dots + x_q^2 \equiv 1 \pmod p$模$p$的解$(x_1, \dots, x_q)$的个数。已知$N = p^{q-1} + p^{(q-1)/2} \left(\frac{(-1)^{(q-1)/2}}{p}\right)$。

1. 坐标的一个循环移位将解变到解。证明 $N \equiv 1 + \left(\frac{q}{p}\right) \pmod q$。
2. 把$N$的公式模$q$化简，并利用欧拉准则，推出二次互反律。
:::

::: exercise exr:rcp-fermat-divisors {level=3}
设 $m \geq 2$，设 $q$是 $F_m = 2^{2^m} + 1$的一个质因数。证明 $q \equiv 1 \pmod{2^{m+2}}$。验证此结论对 $641 \mid F_5$成立，并说明小于 700 的试除数 $F_5$中哪些剩余。
:::

::: exercise exr:rcp-composite-test {level=3}
设$n > 1$为奇数且不是完全平方数。证明存在一个模$n$的单位$a$，使得$\left(\frac{a}{n}\right) = -1$成立。提示：素数$p$整除$n$的奇次幂。
:::

::: exercise exr:rcp-eisenstein-even {level=4 source=eisenstein1844}
艾森斯坦的笔记使用了偶数$u = 2, 4, \dots, p - 1$。设$p$为奇素数，$p \nmid a$，其中$a$可能是偶数。写出$au = p \lfloor au/p \rfloor + r_u$。

1. 证明数$(-1)^{r_u} r_u$按某种顺序与模$p$下的偶数$2, 4, \dots, p - 1$同余。
2. 推导出$\left(\frac{a}{p}\right) = (-1)^{\sum_u r_u}$，然后推导出$\left(\frac{a}{p}\right) = (-1)^{\sum_u \lfloor au/p \rfloor}$。
3. 检查公式$a = 2$和$p = 7$。
:::

::: exercise exr:rcp-rousseau {level=4 source=rousseau1991}
卢梭的证明比较两个模$pq$的单位集合。在每个集合中，对每个单位$x$，集合都包含$x$和$-x$中的一个。由中国剩余定理，模$pq$的一个单位就是模$p$和模$q$的一对单位。

1. 设$T$为满足$1 \leq a \leq p - 1$和$1 \leq b \leq (q - 1)/2$的数对$(a, b)$。证明$T$中所有元素的乘积为$\left((-1)^{(q-1)/2}, (-1)^{\frac{p-1}{2} \cdot \frac{q+1}{2}}\right)$。
2. 设$S$为满足$1 \leq x \leq (pq - 1)/2$的模$pq$的单位$x$的集合。证明$S$中所有元素的乘积满足$\equiv (-1)^{(q-1)/2} \left(\frac{q}{p}\right) \pmod p$和$\equiv (-1)^{(p-1)/2} \left(\frac{p}{q}\right) \pmod q$。
3. $S$与$T$中元素的乘积只差一个相同的符号。由此推导二次互反律。
:::

::: exercise exr:rcp-lemmermeyer {level=4 source=lemmermeyer2000}
莱默梅耶的书列出了二次互反律的已知证明。将高斯的八种证明按方法分类，并说明本章遵循其中哪一种。
:::
