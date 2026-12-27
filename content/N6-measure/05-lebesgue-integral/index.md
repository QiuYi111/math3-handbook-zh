---
title: 勒贝格积分
---

简单函数只取几个值，每个值各在一个可测集上取得。它的面积很容易算：每个值乘以该值所在集合的测度。在@fig:lint-opening中，简单函数在$f$的图像下方取四个值，每一层有自己的颜色。最上层的高度为$2$，所在的集合测度约为$0.56$，所以它给面积增加约$1.11$。四层加起来约为$3.76$，而$f$下方的面积约为$4.44$。第四章说明了这样的阶梯函数如何上升趋于$f$。本章让它们继续上升，并把它们面积的极限称为$f$的积分。

::: figure fig:lint-opening {fig=n6-lint-opening width=0.9}
函数$f(x) = 1 + \sin(3x)/2 + x/4$在$[0, 3]$上的图像，以及它下方的简单函数$\varphi = \frac12 \lfloor 2f \rfloor$。$\varphi$的每个值都有自己的颜色，对应的集合是若干区间的并。函数$\varphi$下方的面积等于四个值分别乘以它们对应集合的测度之和，约为$0.5 \cdot 0.46 + 1 \cdot 1.11 + 1.5 \cdot 0.87 + 2 \cdot 0.56 \approx 3.76$。
:::

简单函数的积分是有限和，它与函数的写法无关（@sec:lint-simple）。可测函数$f \ge 0$的积分是位于$f$下方的简单函数的积分的上确界；任何递增趋于$f$的简单函数序列，其积分都趋于它（@sec:lint-nonnegative）。关于计数测度的积分是求和，关于点质量的积分是取一个值（@sec:lint-examples）。有正有负的函数等于其正部和负部之差；当$\int |f| < \infty$时它可积（@sec:lint-integrable）。新的积分与N1的黎曼积分、N3中的积分一致，但对反常积分的要求更严（@sec:lint-riemann）。最后，集合上的积分在平移和伸缩下表现良好，小集合只承担积分的一小部分（@sec:lint-functional）。联系一节说明了：P1的期望就是这个积分。

## 目标

学完本章后，你可以：

- 计算任一形式的简单函数的积分；
- 定义可测函数$f \ge 0$的积分，并由递增的简单函数序列计算它；
- 把级数的和与加权和写成关于计数测度和点质量的积分；
- 判断函数是否可积，并运用线性性、$|\int f| \le \int |f|$和马尔可夫不等式；
- 证明黎曼可积函数的勒贝格积分与之相同，并区分绝对收敛的反常积分与其他反常积分；
- 运用集合上的积分、它在平移和伸缩下的性质，以及它的绝对连续性。

## 先决条件

第二章需要测度及其连续性（@def:salg-measure，@thm:salg-continuity），以及计数测度和狄拉克测度（@ex:salg-measure-examples）。第三章需要勒贝格测度（@def:omeas-lebesgue-measure）及其在平移和伸缩下的性质（@prop:omeas-translate-line，@prop:omeas-dilation）。第四章需要可测函数（@def:mfn-measurable，@thm:mfn-operations）、简单函数（@def:mfn-simple）及其阶梯函数（@thm:mfn-simple-approx），以及零测集上的改变（@prop:mfn-ae-change）。N1需要黎曼积分（@def:riemann-integral）和反常积分（@def:improper-integral）。N3需要勒贝格准则（@thm:leb-criterion）。
