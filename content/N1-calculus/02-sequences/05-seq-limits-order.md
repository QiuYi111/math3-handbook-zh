---
title: 极限与序
---

极限保持不等关系，但有一处变化：项之间的严格不等式，在极限之间变为非严格不等式。

::: proposition prop:limit-preserves-le (极限保持弱不等关系)
设 $a_n \to a$ 和 $b_n \to b$，且假设 $a_n \le b_n$ 对所有 $n$ 从某个下标 $K$ 起成立。则 $a \le b$。
:::

::: proof
假设$a > b$，并令$\varepsilon = (a - b)/2$。当$n$充分大时，$\lvert a_n - a \rvert < \varepsilon$和$\lvert b_n - b \rvert < \varepsilon$同时成立，于是
$$ a_n > a - \varepsilon = \frac{a + b}{2} = b + \varepsilon > b_n . $$
取这样的$n$，同时满足$n \ge K$。于是$a_n > b_n$，与假设矛盾。所以$a \le b$。
:::

::: lean prop:limit-preserves-le
:::

当一边是常数数列时：如果对充分大的$n$都有$a_n \le c$，且$a_n \to a$，那么$a \le c$。同样地，$a_n \ge c$可推出$a \ge c$。

::: pitfall pit:seq-strict-not-preserved
严格不等式不一定保持。$1/n$的每一项都是正数，极限却是0。$1 - 1/n$的每一项都小于1，极限却是1。由对一切$n$有$a_n < b_n$，只能推出$\lim a_n \le \lim b_n$。
:::

## 夹逼定理

::: theorem thm:squeeze (夹逼定理)
假设从某个下标$K$起，对一切$n$有$a_n \le b_n \le c_n$，且$a_n \to L$和$c_n \to L$都成立。则$b_n \to L$。
:::

::: proof
设 $\varepsilon > 0$。选取 $N \ge K$，使得 $L - \varepsilon < a_n$ 且 $c_n < L + \varepsilon$ 对所有 $n \ge N$ 成立。对于这些 $n$，
$$ L - \varepsilon < a_n \le b_n \le c_n < L + \varepsilon , $$
所以 $\lvert b_n - L \rvert < \varepsilon$。
:::

注意，该定理证明了$(b_n)$收敛。@prop:limit-preserves-le本身则要把这一收敛作为前提。@fig:seq-squeeze展示了该定理在$(\sin n)/n$上的应用。

::: figure fig:seq-squeeze {fig=n1-squeeze width=1}
数列$b_n = (\sin n)/n$的夹逼定理。由于$-1 \le \sin n \le 1$，每个点都落在$a_n = -1/n$和$c_n = 1/n$对应的点之间；这两条曲线用虚线画出。外侧的两个数列都趋于0，把$b_n$也夹向0。
:::

::: example ex:seq-squeeze-examples (夹逼法)
1. 对于中学里的正弦函数，对所有$x$有$\lvert \sin x \rvert \le 1$，所以$-1/n \le (\sin n)/n \le 1/n$和$(\sin n)/n \to 0$。@fig:seq-squeeze画出了它的图像。第16章定义正弦函数，并证明这个界。
2. $0 \le n/(n^2 + 1) \le n/n^2 = 1/n$，所以 $n/(n^2 + 1) \to 0$。
3. $\lvert a_n \rvert \to 0$蕴含$a_n \to 0$，因为$-\lvert a_n \rvert \le a_n \le \lvert a_n \rvert$。反之亦然，因为$\bigl\lvert \lvert a_n \rvert - 0 \bigr\rvert = \lvert a_n - 0 \rvert$。
:::

第三个例子可以推广。要证明$a_n \to L$，只需找一个数列$e_n \to 0$，使对充分大的$n$有$\lvert a_n - L \rvert \le e_n$。数列$e_n$是一个误差界，夹逼定理把这个界变成极限。下一节的大多数证明都是这种形式。

::: check chk:seq-limits-order
1. 设$a_n \to a$，且对所有$n$有$0 \le a_n \le 1/2$。关于$a$，你能得出什么结论？
2. 使用夹逼定理求$\lim (n + (-1)^n)/(n + 1)$。
3. 找出数列，使对一切$n$有$a_n < b_n$，且$\lim a_n = \lim b_n$。
:::
