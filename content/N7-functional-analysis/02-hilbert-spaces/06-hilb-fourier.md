---
title: 傅里叶级数与哈亚系统
---

由贝塞尔不等式，A2得到$\sum_k 1/k^2 \le \pi^2/6$，并推测等号（@ex:cip-sawtooth）成立。本节用帕塞瓦尔恒等式证明这一点，然后构造阶跃函数的哈尔系统。

取$[-\pi, \pi]$上的$f(x) = x$，内积为$\langle f, g \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{f} g$。由$e_n(x) = e^{i n x}$，分部积分得$\langle e_0, f \rangle = 0$和
$$ c_n = \langle e_n, f \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} x e^{-i n x} \, dx = \frac{(-1)^n i}{n} \qquad (n \ne 0) . $$
$n$与$-n$两项合起来是一个正弦函数，次数为$N$的傅里叶和是
$$ S_N(x) = \sum_{0 < |n| \le N} c_n e^{i n x} = 2 \sum_{n = 1}^{N} \frac{(-1)^{n+1}}{n} \sin n x . $$
@fig:hilb-fourier的左图显示了$S_1$、$S_3$和$S_{10}$。由@thm:hilb-decomposition可知，平方误差为$\lVert x - S_N \rVert^2 = \lVert x \rVert^2 - \sum_{0 < |n| \le N} |c_n|^2 = \frac{\pi^2}{3} - 2 \sum_{n \le N} \frac{1}{n^2}$。它对$N = 1$是$1.290$，对$N = 3$是$0.568$，对$N = 10$是$0.190$。

::: figure fig:hilb-fourier {fig=n7-hilb-fourier width=0.95}
左图：函数$x$在$[-\pi, \pi]$上（黑色），及其傅里叶和$S_1$、$S_3$和$S_{10}$。每个和在$\pm \pi$处都等于$0$，在$\pm \pi$附近则会过冲。右图：函数$x^2$及其次数为$1$和$3$的傅里叶和，它们在整个区间上都很接近它。
:::

## 三角函数系是完备的

::: theorem thm:hilb-trig-complete (三角函数系)
函数$e_n(x) = e^{i n x}$、$n \in \mathbb{Z}$构成$L^2[-\pi, \pi]$在内积$\langle f, g \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{f} g$下的完备正交归一系。
:::

::: proof
正交归一性可直接积分验证。对完备性，在$L^2$中用紧支集的连续函数逼近$f$，截断使其在$\pm \pi$处为零，再用三角多项式一致逼近所得函数（@cor:sw-trigonometric）。详见@exr:hilb-trig-complete。
:::

::: lean thm:hilb-trig-complete
:::

由@thm:hilb-parseval，每个$f \in L^2[-\pi, \pi]$的傅里叶级数都在$L^2$的范数下收敛于该函数，且有$\lVert f \rVert^2 = \sum_{n \in \mathbb{Z}} |\langle e_n, f \rangle|^2$。

::: proposition prop:hilb-basel (平方倒数的和)
$$ \sum_{n = 1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6} . $$
:::

::: proof
对$f(x) = x$应用帕塞瓦尔恒等式。系数为$c_0 = 0$，以及$n \ne 0$的$|c_n|^2 = \frac{1}{n^2}$，还有$\lVert f \rVert^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} x^2 \, dx = \frac{\pi^2}{3}$。因此$\frac{\pi^2}{3} = \sum_{n \ne 0} \frac{1}{n^2} = 2 \sum_{n \ge 1} \frac{1}{n^2}$。
:::

::: lean prop:hilb-basel
:::

对$x^2$重复同样的步骤，其系数为$c_0 = \frac{\pi^2}{3}$和$c_n = \frac{2 (-1)^n}{n^2}$，可得@exr:hilb-basel-four中的$\sum 1/n^4 = \pi^4/90$。

## 在$L^2$处及各点上的收敛性

$L^2$的收敛性对单个点几乎不说明什么。在$x = \pi$处，每个$S_N$都是$0$，而$f(\pi) = \pi$。在$x = \frac{\pi}{2}$处，各项之和给出$2 (1 - \frac13 + \frac15 - \dots) = \frac{\pi}{2}$，即莱布尼茨级数，因此该级数收敛于$f$。N3 通过巴拿赫-塔斯基定理证明，某些连续函数的傅里叶级数在$0$处发散（@cor:baire-fourier-divergence）。后来关于傅里叶分析的著作研究了级数在点处的收敛性。

## 哈亚系统

傅里叶级数使用光滑波，$f$的一个跃变会扩散到所有系数上。哈尔系统改用阶跃函数。设$[0, 1]$上的$\psi = \mathbf{1}_{[0, 1/2)} - \mathbf{1}_{[1/2, 1)}$。对$j \ge 0$和$0 \le k < 2^j$，令
$$ \psi_{j,k}(x) = 2^{j/2} \, \psi(2^j x - k) . $$
所以$\psi_{j,k}$在区间$[k 2^{-j}, (k + 1) 2^{-j})$的左半部分取$2^{j/2}$，在右半部分取$-2^{j/2}$，其余处为$0$。哈尔系统由常数函数$1$和所有$\psi_{j,k}$组成。@fig:hilb-haar展示了它的前八个函数。

::: figure fig:hilb-haar {fig=n7-hilb-haar width=0.95}
哈亚尔系统在$[0, 1]$上的前八个函数：常数$1$以及在第$j = 0, 1, 2$层、高度为$\pm 1$、$\pm \sqrt 2$和$\pm 2$的函数$\psi_{j,k}$。它们张成具有$8$等分步长的阶梯函数。
:::

同一层的两个哈尔函数支集不交。对两个层$j < j'$，函数$\psi_{j,k}$在$\psi_{j',k'}$的支集上是常数，且$\psi_{j',k'}$的积分为$0$。因此哈尔系统正交，而$\int \psi_{j,k}^2 = 2^j \cdot 2^{-j} = 1$使它正交归一。

::: proposition prop:hilb-haar-complete (哈亚系统是完备的)
哈尔系统是$L^2[0, 1]$的完备正交归一系。对每个$n$，令$V_n$为在每个$[m 2^{-n}, (m + 1) 2^{-n})$上取常数的阶跃函数空间。它是$1$与$j < n$的$\psi_{j,k}$张成的空间；投影$P_{V_n} f$在每个这样的区间上取$f$的平均值。
:::

::: lean prop:hilb-haar-complete
:::

证明见@exr:hilb-haar-complete。当$j < n$时，函数$1$与$\psi_{j,k}$是$V_n$中的$2^n$个正交归一向量，且这些$V_n$的并集稠密。

::: example ex:hilb-haar-x ($x$ 的哈尔级数)
设 $f(x) = x$。则 $\langle 1, f \rangle = \frac12$ 和 $\langle \psi_{0,0}, f \rangle = \int_0^{1/2} x \, dx - \int_{1/2}^1 x \, dx = \frac18 - \frac38 = -\frac14$。所以 $P_{V_1} f = \frac12 - \frac14 \psi_{0,0}$，即 $\frac14$ 在 $[0, \frac12)$ 上，和 $\frac34$ 在 $[\frac12, 1)$ 上，是两个平均值。同样地，$\langle \psi_{j,k}, f \rangle = -\frac14 \, 2^{-3j/2}$，且帕塞瓦尔恒等式验证了这一点：
$$ \frac14 + \sum_{j \ge 0} 2^j \cdot \frac{1}{16} \, 2^{-3j} = \frac14 + \frac{1}{16} \cdot \frac43 = \frac13 = \int_0^1 x^2 \, dx . $$
在长度为$h$的步长上，$x$与其均值的均方误差为$\frac{h^2}{12}$，所以$\lVert f - P_{V_n} f \rVert^2 = \frac{4^{-n}}{12}$。
:::

::: check chk:hilb-fourier
1. 求$f = \mathbf{1}_{[0, \pi]}$在$[-\pi, \pi]$上的傅里叶系数，并利用帕塞瓦尔恒等式求$\sum_{n \text{ odd}, \, n > 0} \frac{1}{n^2}$。
2. 求$f = \mathbf{1}_{[0, 1/4)}$的哈尔系数，并验证帕塞瓦尔恒等式。
3. $x$的傅里叶级数在$x = \pi$处均为$0$。为何这不与$L^2$中的$S_N \to f$相矛盾？
:::
