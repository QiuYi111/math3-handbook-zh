---
title: 练习
---

::: exercise exr:seq-rational-limits {level=1}
用@thm:limit-algebra求各极限。先把分子和分母都除以$n$的最高次幂。

1. $\dfrac{3n^2 - n}{2n^2 + 5}$.
2. $\dfrac{n + 1}{n^2 + 1}$.
3. $\dfrac{2n - \sqrt{n}}{n + 3}$.
4. $\dfrac{(1 - 2n)^3}{n^3 + n}$.
:::

::: exercise exr:seq-epsilon-proofs {level=1}
根据@def:sequence-limit证明各极限。然后求出对$\varepsilon = 0.01$有效的最小$N$。

1. $\dfrac{2n + 3}{n} \to 2$.
2. $\dfrac{n^2 - 1}{n^2 + 1} \to 1$.
3. $\dfrac{1}{n + \sqrt{n}} \to 0$.
:::

::: exercise exr:seq-negation {level=1}
1. 用逻辑量词完整写出：$(a_n)$不收敛于$L$是什么意思。
2. 用你写出的陈述说明$1/n$不收敛于$0.1$。给出$\varepsilon$，并说明为什么没有$N$能成立。
3. 证明常数数列$5, 5, 5, \dots$不收敛于$5.01$。
:::

::: exercise exr:seq-standard-limits {level=1}
利用@sec:seq-standard-limits和@thm:limit-algebra的结果，求出每个极限。

1. $0.99^n \, n^5$.
2. $\sqrt[n]{5}$ 和$\sqrt[n]{n^2}$。
3. $\dfrac{n^3 + 2^n}{3^n}$.
4. $\dfrac{2^n + n}{2^n - n}$.
:::

::: exercise exr:seq-cesaro {level=2}
设$a_n \to L$，设$s_n = (a_1 + a_2 + \dots + a_n)/n$为前$n$项的平均值。

1. 证明$s_n \to L$。在某个下标$K$处把和分成两段，使得从这以后的项满足$\lvert a_k - L \rvert < \varepsilon/2$。
2. 用$a_n = (-1)^n$说明：即使$(a_n)$发散，$(s_n)$也可能收敛。
:::

::: exercise exr:seq-abs-limit {level=2}
1. 证明$a_n \to L$蕴含$\lvert a_n \rvert \to \lvert L \rvert$。使用$\big\lvert \lvert x \rvert - \lvert y \rvert \big\rvert \le \lvert x - y \rvert$。
2. 说明逆命题为假。
3. 证明$\lvert a_n \rvert \to 0$蕴含$a_n \to 0$。
:::

::: exercise exr:seq-root-limit {level=2}
设 $a_n \ge 0$ 对所有 $n$ 和 $a_n \to a$ 成立。证明 $\sqrt{a_n} \to \sqrt{a}$。分别处理 $a > 0$ 和 $a = 0$ 两种情形。在第一种情形下使用 $\sqrt{x} - \sqrt{y} = (x - y)/(\sqrt{x} + \sqrt{y})$。
:::

::: exercise exr:seq-sqrt-difference {level=2}
1. 证明 $\sqrt{n + 1} - \sqrt{n} \to 0$。
2. 求$\lim (\sqrt{n^2 + n} - n)$。先算$n = 100$时的这一项，再猜测极限。
3. 说明这两部分为什么并不矛盾，尽管它们都具有$\infty - \infty$的形式。
:::

::: exercise exr:seq-squeeze-roots {level=2}
1. 证明$\sqrt[n]{2^n + 3^n} \to 3$。找出形如$3 \le a_n \le 3 \sqrt[n]{c}$的上下界。
2. 证明 $\sqrt[n]{n^2 + 5} \to 1$。
3. 计算$\sqrt[n]{2^n + 3^n}$在$n = 1, 5, 20$时的值，保留四位小数。
:::

::: exercise exr:seq-index-compute {level=2 compute=true}
设 $d_n = 1 + (-1)^n \, 10/n^2$，因此 $d_n \to 1$。

1. 手动求出满足$\lvert d_n - 1 \rvert < \varepsilon$对所有$n \ge N$成立的最小$N$，分别取$\varepsilon = 1/10$、$1/100$和$1/1000$。
2. 把$d_n$写成类型为`Seq`的函数，并用@sec:seq-limit-definition中的`Index`检验答案，其中`max`取$100000$。
3. 当`max`等于 20 时，`Index`在$\varepsilon = 1/1000$情况下返回什么？为什么这不能说明$d_n$发散？
:::

::: exercise exr:seq-even-odd {level=2}
假设当$k \to \infty$时，$a_{2k} \to L$且$a_{2k+1} \to L$。证明$a_n \to L$。再举一个例子，其中$a_{2k}$和$a_{2k+1}$都收敛，但$(a_n)$发散。
:::

::: exercise exr:seq-infinity-rules {level=2}
1. 由@def:tends-to-infinity证明$(n^2 - 3n)/(n + 1) \to \infty$。
2. 利用@prop:seq-power-over-exp和@prop:seq-reciprocal-infinity证明$2^n/n^2 \to \infty$。
3. 给出数列$a_n \to \infty$和$b_n \to \infty$，使得$a_n / b_n$可以趋于 0、5 和$\infty$。
:::

::: exercise exr:seq-nth-root-amgm {level=3}
算术-几何平均不等式说明：对$x_1, \dots, x_n \ge 0$，有$\sqrt[n]{x_1 x_2 \cdots x_n} \le (x_1 + x_2 + \dots + x_n)/n$。把它用于$n$个数$\sqrt{n}, \sqrt{n}, 1, 1, \dots, 1$，可证明
$$ 1 \le \sqrt[n]{n} < 1 + \frac{2}{\sqrt{n}} \qquad (n \ge 2) . $$
再次推出@prop:seq-nth-root-n。把这个界与$n = 100$时的界$1 + \sqrt{2/(n - 1)}$作比较。
:::

::: exercise exr:seq-golden-ratio {level=3}
设$a_1 = 1$和$a_{n+1} = 1 + 1/a_n$，并设$\varphi = (1 + \sqrt{5})/2$，因此$\varphi = 1 + 1/\varphi$。

1. 计算$a_1$到$a_6$，并与$\varphi \approx 1.618034$比较。分数中出现了哪些数？
2. 证明对所有$n$，都有$a_n \ge 1$。
3. 证明$\lvert a_{n+1} - \varphi \rvert \le \lvert a_n - \varphi \rvert / \varphi$，并由此推出$\lvert a_n - \varphi \rvert \le \varphi^{-(n-1)}$。
4. 得出 $a_n \to \varphi$。
:::

::: exercise exr:seq-ratio-limit {level=3}
设对所有$n$和$a_{n+1}/a_n \to q$都有$a_n > 0$，且$q < 1$。证明$a_n \to 0$。利用这个结果求$n^5/2^n$和$10^n/n!$的极限。用$a_n = 1/n$和$a_n = n$说明当$q = 1$时什么也不能确定。
:::

::: exercise exr:seq-root-ratio {level=3}
设 $a_n > 0$ 对所有 $n$ 和 $a_{n+1}/a_n \to q$ 成立，且满足 $q > 0$。证明 $\sqrt[n]{a_n} \to q$。利用该结果再次求出 $\lim \sqrt[n]{n}$ 和 $\lim \sqrt[n]{\binom{2n}{n}}$。
:::

::: exercise exr:seq-sine-iteration {level=4 source=polya1972}
设$0 < a_1 < \pi$，$a_{n+1} = \sin a_n$。证明$a_n \to 0$和$\sqrt{n} \, a_n \to \sqrt{3}$。这道题收录在 Pólya 与 Szegő 的问题集中[@polya1972，第一部分]。你可以利用：当$x > 0$时$\sin x < x$，以及当$x > 0$时界$\lvert \sin x - x + x^3/6 \rvert \le x^5/120$。
:::

## 讨论

- 向朋友解释，为什么“对每个$\varepsilon$”和“存在一个$N$”的顺序很重要。找一个日常生活中交换这两者就会改变意思的说法。
- 和同伴玩@sec:seq-limit-definition中的游戏，所用的数列是$(3n + 1)/(n + 2)$。一个人选$\varepsilon$，另一个人必须给出一个$N$并说明理由。
- 讨论计算机能否证明一个数列收敛。`Index`证明了什么？又留下了什么没有解决？
- 比较证明$\sqrt[n]{n} \to 1$的两种方法：用二项式定理，和用均值不等式。哪个界更好？哪个证明更容易记住？
- 一个小项目：阅读 Grabiner 关于$\varepsilon$和$\delta$语言起源的文章[@grabiner1983]的前几页。写半页，说明柯西写了什么，魏尔斯特拉斯补充了什么。
