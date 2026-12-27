---
title: 练习
---

::: exercise exr:pas-rows-eight {level=1}
从第 7 行出发，在@fig:pas-opening中写出帕斯卡三角形的第 8 行和第 9 行。只用加法。
:::

::: exercise exr:pas-read {level=1}
在三角形中读出：$\binom{7}{3}$，$\binom{8}{2}$，$\binom{9}{8}$和$\binom{6}{6}$。
:::

::: exercise exr:pas-rule-use {level=1}
已知$\binom{15}{6} = 5005$和$\binom{15}{7} = 6435$。求$\binom{16}{7}$和$\binom{16}{9}$。
:::

::: exercise exr:pas-small-grids {level=1}
有多少条格点路径从$(0, 0)$到$(6, 1)$？有多少条从$(0, 0)$到$(3, 4)$？
:::

::: exercise exr:pas-sum-rows {level=1}
求三角形中第10行的和与第12行的和。
:::

::: exercise exr:pas-hockey-check {level=1}
用三角形的数字验证$1 + 5 + 15 + 35 = \binom{8}{5}$。左边四个数分别是哪些二项式系数？
:::

::: exercise exr:pas-through-point {level=2}
有多少条格点路径从$(0, 0)$到$(6, 4)$？其中有多少条经过$(3, 2)$？
:::

::: exercise exr:pas-avoid {level=2}
从$(0, 0)$到$(4, 4)$有多少条格点路径不经过点$(2, 2)$？
:::

::: exercise exr:pas-find-n {level=2}
若$\binom{n}{2} = 45$，求$n$。若$\binom{n}{2} = 78$，求$n$。
:::

::: exercise exr:pas-twice {level=2}
应用两次帕斯卡法则来证明
$$ \binom{n}{k} = \binom{n - 2}{k - 2} + 2 \binom{n - 2}{k - 1} + \binom{n - 2}{k} $$
其中$2 \le k \le n - 2$。在$n = 6$和$k = 3$时检验它。
:::

::: exercise exr:pas-fifty {level=2}
利用曲棍球棒恒等式计算$1 + 2 + 3 + \dots + 50$和$\binom{3}{3} + \binom{4}{3} + \dots + \binom{10}{3}$。
:::

::: exercise exr:pas-space {level=2}
在空间中，一条路径从$(0, 0, 0)$到$(2, 2, 2)$。每一步使三个坐标中的一个加 1。这样的路径有多少条？
:::

::: exercise exr:pas-oranges {level=3}
一家商店将橙子堆成一个金字塔，底面为三角形，形状如@ex:pas-pyramid。这个金字塔有10层。它共有多少个橙子？
:::

::: exercise exr:pas-increase {level=3}
证明
$$ \frac{\binom{n}{k}}{\binom{n}{k - 1}} = \frac{n - k + 1}{k} $$
其中$1 \le k \le n$。由此推出第$n$行的数先增加到中间，然后减少。
:::

::: exercise exr:pas-squares {level=3}
（a）验证对每个整数$m \ge 2$，$m^2 = 2 \binom{m}{2} + \binom{m}{1}$成立。

（b）使用冰球棒恒等式来证明
$$ 1^2 + 2^2 + \dots + n^2 = 2 \binom{n + 1}{3} + \binom{n + 1}{2} = \frac{n (n + 1) (2n + 1)}{6}. $$

(c) 计算 $1^2 + 2^2 + \dots + 10^2$。
:::

::: exercise exr:pas-fibonacci {level=3}
对于$n \ge 0$，设$f(n)$为满足$j \le n - j$时$\binom{n - j}{j}$的和，其中$j = 0, 1, 2, \dots$。例如$f(4) = \binom{4}{0} + \binom{3}{1} + \binom{2}{2} = 5$。这些数位于三角形中一条浅斜线上。

(a) 计算 $f(0), f(1), \dots, f(6)$。

（b）用帕斯卡法则证明：对于$n \ge 2$，$f(n) = f(n - 1) + f(n - 2)$。因此，这些数$f(n)$是斐波那契数。
:::

::: exercise exr:pas-squares-sum {level=4}
证明
$$ \binom{n}{0}^2 + \binom{n}{1}^2 + \dots + \binom{n}{n}^2 = \binom{2n}{n}. $$
计算从$(0, 0)$到$(n, n)$的格点路径数，并按它们穿过直线$x + y = n$的位置分类。
:::

## 谈谈它

1. 要找出$\binom{20}{10}$，你可以将前20行相加，或者使用公式@thm:cmb-formula。用手算哪种方法更快？对计算机程序来说哪种方法更简单？
2. 帕斯卡法则有基于计数的证明和基于代数的证明。哪一个证明让你获得更多理解？哪一个更容易验证？
3. 项目。在方格纸上写出三角形的第0行到第15行，或使用电子表格。将每个奇数染成颜色。描述你看到的规律，并预测第16行到第31行的规律。
