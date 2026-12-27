---
title: 练习
---

::: exercise exr:ieq-bounds {level=1}
设 $1 < x < 4$ 和 $-2 < y < 3$。求 $x + y$、$x - y$ 和 $3x - 2y$ 的最佳界。
:::

::: exercise exr:ieq-compare-roots {level=1}
哪一个更大，$\sqrt{6} + \sqrt{8}$还是$\sqrt{3} + \sqrt{12}$？请不用计算器证明你的答案。
:::

::: exercise exr:ieq-abs-solve {level=1}
解（a）$|x - 4| < 3$，（b）$|5 - 2x| \le 1$，（c）$|x + 2| \ge 4$，（d）$|3x| > 6$。在数轴上画出每个答案。
:::

::: exercise exr:ieq-intervals {level=1}
用形式 $|x - c| < r$ 表示每个区间：(a) $1 < x < 9$, (b) $-7 < x < -1$, (c) $0.98 < x < 1.02$。
:::

::: exercise exr:ieq-means-compute {level=1}
计算 2 和 8 的调和平均数、几何平均数、算术平均数和二次平均数。验证它们按顺序满足 @prop:ieq-four-means。
:::

::: exercise exr:ieq-fraction {level=2}
解 $\frac{x + 1}{x - 2} \le 2$。
:::

::: exercise exr:ieq-two-abs {level=2}
解 $|2x - 1| < |x + 4|$。
:::

::: exercise exr:ieq-sum-abs {level=2}
解 $|x| + |x - 4| \le 10$。然后解释为什么 $|x| + |x - 4| < 4$ 无解。
:::

::: exercise exr:ieq-triangle-three {level=2}
(a) 对哪些数 $a$、$b$ 和 $c$ 有 $|a + b + c| = |a| + |b| + |c|$？(b) 当 $|x| \le 3$ 时，求 $|2x^2 - 3x + 5|$ 的一个上界。
:::

::: exercise exr:ieq-close-cube {level=2}
设 $|x - 1| < 0.05$。证明 $|x^3 - 1| < 0.16$。使用 $x^3 - 1 = (x - 1)(x^2 + x + 1)$。
:::

::: exercise exr:ieq-min-sum {level=2}
(a) 求$9x + \frac{1}{x}$在$x > 0$时的最小值。(b) 求$x(8 - x)$在$0 \le x \le 8$时的最大值。每种情况都要说明这个值在哪里取到。
:::

::: exercise exr:ieq-fence-river {level=2}
一位农人有120 m长的围栏，要在一块沿笔直河岸的矩形田地上围出围栏。靠河的一边不需要围栏。他最多能围出多大面积？
:::

::: exercise exr:ieq-reciprocal-sum {level=3}
设$a$、$b$和$c$为正数。证明$(a + b)\left(\frac{1}{a} + \frac{1}{b}\right) \ge 4$和$(a + b + c)\left(\frac{1}{a} + \frac{1}{b} + \frac{1}{c}\right) \ge 9$。等号在什么情况下成立？
:::

::: exercise exr:ieq-delta {level=3}
找出一个数 $d > 0$，使得 $|x - 3| < d$ 推出 $|x^2 - 9| < 0.01$。说明如何为任意目标值（代替 0.01）找到这样的 $d$。
:::

::: exercise exr:ieq-least-box {level=3}
一个无盖的开口盒子，底面是正方形，容积为32 cm$^3$。求用料最少时底面的边长，以及所用纸板的面积。
:::

::: exercise exr:ieq-reciprocal-close {level=3}
设 $0 < |x - 2| < 1$。证明 $\left|\frac{1}{x} - \frac{1}{2}\right| < \frac{|x - 2|}{2}$。
:::

::: exercise exr:ieq-cauchy-five {level=4}
证明五个非负数的均值不等式。先用@prop:ieq-mean-four的方法证明八个数的情形，然后像证明@thm:ieq-mean-three时那样，再加上三个平均数。
:::

::: exercise exr:ieq-two-products {level=4}
证明对所有实数 $a$、$b$、$c$ 和 $d$，有 $(ac + bd)^2 \le (a^2 + b^2)(c^2 + d^2)$，且确定等号成立的条件。由此再次推导 @prop:ieq-four-means 的右边不等式。
:::

## 谈谈它

1. 一位朋友说：“我检验了$x + \frac{1}{x} \ge 2$在 100 个$x$值下的情况，所以它成立。”你会怎么回答？证明给出了 100 次检验所不能给出的什么？
2. 为什么往返行程的平均速度是两个速度的调和平均数，而不是它们的算术平均数？请再举一个调和平均数是合适平均值的情形。
3. 在@ex:ieq-box中，我们在使用均值不等式之前把一个因数乘以了 4。你会怎样向同学解释，是怎样找到这个因数的？

项目：在家中或商店收集五个食品或饮料罐，测量每个罐子的高度$h$和直径$2r$。计算高度与直径的比值$\frac{h}{2r}$，并与@ex:ieq-can中的比值 1 比较。哪些罐子最接近用金属最少的形状？探究其他罐子为什么是现在的形状：考虑手持时的感觉、货架、标签以及罐盖的厚度。
