---
title: 简单函数
---

兰兰的@fig:mfn-opening只取有限多个值。这类函数是积分的砖块：第五章为每一个赋予面积，然后取极限。

## 简单函数及其标准形式

::: definition def:mfn-simple (简单函数)
可测空间$(X, \mathcal{A})$上的**简单函数**是只取有限多个值的可测函数$\varphi : X \to \mathbb{R}$。若$a_1, \dots, a_k$是它不同的取值，且$A_i = \{\varphi = a_i\}$，则
$$ \varphi = \sum_{i=1}^k a_i \mathbf{1}_{A_i} , $$
其中集合$A_i$是可测的、互不相交且覆盖$X$。这个和称为**简单函数的标准形式**。
:::

同一个函数有多种表达形式。取$\varphi = \mathbf{1}_{[0, 2]} + 2 \cdot \mathbf{1}_{[1, 3]}$在$\mathbb{R}$上。它在$1$上取$[0, 1)$，在$3$上取$[1, 2]$，在$2$上取$(2, 3]$，其余各处取$0$。因此它的标准形式是
$$ \varphi = 0 \cdot \mathbf{1}_{(-\infty, 0) \cup (3, \infty)} + 1 \cdot \mathbf{1}_{[0, 1)} + 2 \cdot \mathbf{1}_{(2, 3]} + 3 \cdot \mathbf{1}_{[1, 2]} . $$
一般地，若$E_j$可测，则和$\sum_{j=1}^m c_j \mathbf{1}_{E_j}$是简单函数。它由@thm:mfn-operations可测，其取值是$2^m$个和$\sum_{j \in J} c_j$之一，其中$J \subseteq \{1, \dots, m\}$。反之，每个简单函数都有标准形式。简单函数的和、积、最大值和最小值都是简单函数。

简单函数不必是阶梯函数。有理数的指示函数$\mathbf{1}_{\mathbb{Q}}$是简单函数，其标准形式为$1 \cdot \mathbf{1}_{\mathbb{Q}} + 0 \cdot \mathbf{1}_{\mathbb{R} \setminus \mathbb{Q}}$，但区间上的任何阶梯函数都不等于它。

## 阶梯近似法

对$y \in [0, \infty]$和$n \ge 1$，设$s_n(y)$为不超过$y$的最大$2^{-n}$的倍数，并在$n$处截断：
$$ s_n(y) = \min\big(n, \ 2^{-n} \lfloor 2^n y \rfloor\big), \qquad s_n(\infty) = n . $$
对$y = 0.7$，得到$s_1 = 0.5$、$s_2 = 0.5$和$s_3 = 0.625$。对$y = 2.5$，得到$s_1 = 1$、$s_2 = 2$和$s_3 = 2.5$，其中在$n$处的截断对$n = 1, 2$起作用。

::: theorem thm:mfn-simple-approx (用简单函数逼近)
设$f : X \to [0, \infty]$可测，且设$\varphi_n = s_n \circ f$。则每个$\varphi_n$均为简单函数，且
$$ 0 \le \varphi_1 \le \varphi_2 \le \dots \le f , \qquad \varphi_n(x) \to f(x) \text{ for each } x . $$
在$f \le M$成立的每个集合上（其中$M$为实数），收敛是一致的。
:::

::: proof
函数$s_n$在$0 \le k \le n 2^n$处取值为$k 2^{-n}$。它递增，因此由@prop:mfn-continuous-borel可知它是博雷尔可测的；由@prop:mfn-composition可知$\varphi_n$是简单函数。具体地，
$$ \varphi_n = \sum_{k=0}^{n 2^n - 1} \frac{k}{2^n} \mathbf{1}_{\{k 2^{-n} \le f < (k + 1) 2^{-n}\}} + n \mathbf{1}_{\{f \ge n\}} . $$

这个数列是递增的。对于一个实数$a$，我们有$2 \lfloor a \rfloor \le \lfloor 2a \rfloor$，因为$2 \lfloor a \rfloor$是一个不超过$2a$的整数。由$a = 2^n y$可得$2^{-n} \lfloor 2^n y \rfloor \le 2^{-n-1} \lfloor 2^{n+1} y \rfloor$。另外$n \le n + 1$，所以$s_n(y) \le s_{n+1}(y)$。由其选取可知$s_n(y) \le y$。

在$f(x) < n$的点处，截断不起作用，有$0 \le f(x) - \varphi_n(x) < 2^{-n}$。若$f(x) < \infty$，则对所有$n > f(x)$都成立，因此$\varphi_n(x) \to f(x)$。若$f(x) = \infty$，则$\varphi_n(x) = n \to \infty$。在$f \le M$的集合上，对所有$n > M$，每一点的误差同时小于$2^{-n}$。
:::

@fig:mfn-staircase展示了证明对一个$n$的具体运行。值域被切成若干薄层，$\varphi_n$在每个薄层的前像上取常值。

::: figure fig:mfn-staircase {fig=n6-mfn-staircase width=0.95}
函数$f(x) = 1 + \sin(3x)/2 + x/4$在$[0, 3]$上，薄层为$[k/4, (k+1)/4)$，高度为$2^{-2}$。在轴下方，画出了$\varphi_2 = k/4$在$k = 3, 4, \dots, 8$上的集合。集合$\{\varphi_2 = 5/4\}$由三部分组成。
:::

对实值可测函数$f$，把定理用于$f^+$和$f^-$。差$\varphi_n^+ - \varphi_n^-$是简单函数，逐点收敛于$f$，且满足$|\varphi_n^+ - \varphi_n^-| \le |f|$。因此，每个可测函数都是简单函数的逐点极限，每个有界可测函数都是一致极限。

## 计算阶梯函数

`examples/N6/simple`包中的函数`Stair`计算$s_n(y)$。该包在$[0, 1]$的$M$个等分小区间的中点处对函数取样，并在这些点检验@thm:mfn-simple-approx的两个结论。

::: algorithm alg:mfn-staircase (网格上函数的阶梯函数)
1. 给定$f \ge 0$，取值于点$x_1, \dots, x_M$，以及最大步数$N$
2. 对于$n = 1, \dots, N$
3. | 在每一点取$\varphi_n(x_i) = \min(n, 2^{-n} \lfloor 2^n f(x_i) \rfloor)$
4. | 检查 $\varphi_{n-1}(x_i) \le \varphi_n(x_i) \le f(x_i)$，使用 $\varphi_0 = 0$
5. | 其中 $f(x_i) < n$，验证 $f(x_i) - \varphi_n(x_i) \le 2^{-n}$
:::

第三步是

```go file=examples/N6/simple/simple.go region=stair
if y >= float64(n) {
    return float64(n)
}
step := math.Ldexp(1, -n) // 2^-n
return step * math.Floor(y/step)
```

测试对$\sqrt{x}$、$1/x$、$1 + \sin(20 x)$和$\lfloor 3x \rfloor$运行这些检验，取$M = 1000$和$N = 12$。对$f(x) = 1/x$，测试还求出$f - \varphi_n > 2^{-n}$成立的集合的测度。该集合由$1/x > n + 2^{-n}$给出，测度为$1/(n + 2^{-n})$。它趋于$0$，但收敛不一致，因为$f$无界。

::: check chk:mfn-simple
1. 将$\varphi = 3 \cdot \mathbf{1}_{[0, 2]} - \mathbf{1}_{[1, 4]}$写成标准形式。
2. 对$[0, 3]$上的$f(x) = x$，画出$\varphi_1$和$\varphi_2$。
3. 为什么定理中需要$\varphi_n \le f$，而不仅仅需要$\varphi_n \to f$？
:::
