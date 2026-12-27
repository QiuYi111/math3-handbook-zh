---
title: 答案与解法
---

## 自我检查

::: answer chk:sqc-squares-guess
1. $P_{11} = 385 + 121 = 506$，以及$\frac{11 \cdot 12 \cdot 23}{6} = 506$。
2. $\frac{P_{12}}{T_{12}} = \frac{650}{78} = \frac{25}{3}$。是的，而且 $25 = 2 \cdot 12 + 1$。
3. $\frac{50 \cdot 51 \cdot 101}{6} = 42\,925$.
4. 是的：$P_{15} = \frac{15 \cdot 16 \cdot 31}{6} = 1240$。
:::

::: answer chk:sqc-squares-proof
1. $P_{30} = \frac{30 \cdot 31 \cdot 61}{6} = 9455$.
2. $P_{30} - P_{20} = 9455 - 2870 = 6585$.
3. $B(5, 2) = 5 - (5 - 2) = 2$.
4. $3 \cdot 91 = 273$和$13 \cdot 21 = 273$。
:::

::: answer chk:sqc-telescoping
1. $6^3 - 5^3 = 91$和$75 + 15 + 1 = 91$。
2. 对折可得$11^3 - 1 = 1330$。按规则得$3 \cdot 385 + 3 \cdot 55 + 10 = 1330$。
3. $\frac{1000}{3} < 385 < \frac{1331}{3}$，即 $333\frac13 < 385 < 443\frac23$。
4. 由@prop:sqc-bounds，该和小于$\frac{101^3}{3} < 343\,434$。所以$350\,000$更大。
:::

::: answer chk:sqc-cubes
1. $T_{20}^2 = 210^2 = 44\,100$.
2. $43, 45, 47, 49, 51, 53, 55$。它们的和是$7 \cdot 49 = 343 = 7^3$。
3. $C_{10} - C_5 = 3025 - 225 = 2800$.
4. 对每个 $n$，$C_n = T_n^2$都是完全平方数。$P_n$不是：$P_2 = 5$。
:::

::: answer chk:sqc-mixed
1. $\frac{10 \cdot 11 \cdot 12}{3} = 440$.
2. $\mathrm{Te}_{10} = 220$和$\mathrm{Te}_9 = 165$。它们的差是$55 = T_{10}$。
3. $385 - 2 \cdot 55 = 275$.
4. $P_9 = 285 = 165 + 120 = \mathrm{Te}_9 + \mathrm{Te}_8$.
:::

## 练习题

::: solution exr:sqc-compute
(a) $\frac{15 \cdot 16 \cdot 31}{6} = 1240$. (b) $T_{15}^2 = 120^2 = 14\,400$. (c) $P_{30} - P_{20} = 9455 - 2870 = 6585$.
:::

::: solution exr:sqc-oranges
(a) $P_{12} = 650$。(b) 最下面五层是第 8 到 12 层，所以共有 $P_{12} - P_7 = 650 - 140 = 510$个橘子。
:::

::: solution exr:sqc-rules
(a) $P_{20} - T_{20} = 2870 - 210 = 2660$。(b) $(2k + 1)^2 = 4k^2 + 4k + 1$，所以和是$4 \cdot 385 + 4 \cdot 55 + 10 = 1770$。(c) $C_6 - 6T_6 = 441 - 126 = 315$。
:::

::: solution exr:sqc-find-n
(a) $P_{11} = \frac{11 \cdot 12 \cdot 23}{6} = 506$，所以是 11 层。(b) $T_n^2 = 2025 = 45^2$，所以 $T_n = 45$，且 $n = 9$。
:::

::: solution exr:sqc-row-six
(a) 第 6 行从$36 - 6 + 1 = 31$开始：$31 + 33 + 35 + 37 + 39 + 41 = 216 = 6^3$。(b) 第 9 行到$81 + 9 - 1 = 89$结束，第 10 行有 91 到 109。所以 99 在第 10 行。
:::

::: solution exr:sqc-tetra-count
(a) $T_8 = 36$。(b) $\mathrm{Te}_8 = \frac{8 \cdot 9 \cdot 10}{6} = 120$。(c) $\mathrm{Te}_{10} = \frac{10 \cdot 11 \cdot 12}{6} = 220$，所以是 10 层。
:::

::: solution exr:sqc-even-squares
$\sum_{k=1}^{n} (2k)^2 = 4P_n = \frac{2n(n + 1)(2n + 1)}{3}$。对于$n = 3$：$4 + 16 + 36 = 56 = \frac{2 \cdot 3 \cdot 4 \cdot 7}{3}$。
:::

::: solution exr:sqc-odd-induction
基础情形：$1 = \frac{1 \cdot 1 \cdot 3}{3}$。归纳步骤：由归纳假设，加到$(2n + 1)^2$为止的和是
$$ \frac{n(2n - 1)(2n + 1)}{3} + (2n + 1)^2 = \frac{(2n + 1)(2n^2 + 5n + 3)}{3} = \frac{(n + 1)(2n + 1)(2n + 3)}{3}, $$
这就是$n + 1$的公式。
:::

::: solution exr:sqc-rect-pile
(a) 由@prop:sqc-neighbours得 $\sum_{k=1}^{n} k(k + 1) = \frac{n(n + 1)(n + 2)}{3}$。(b) $n = 5$：$\frac{5 \cdot 6 \cdot 7}{3} = 70$。
:::

::: solution exr:sqc-chessboard
边长为$k$的正方形，它的左下角在每个方向上都有 $n - k + 1$个位置可选，所以有 $(n - k + 1)^2$个这样的正方形。对于$k = 1, \dots, n$，这些是 $n^2, (n - 1)^2, \dots, 1^2$，所以总数是$P_n$。国际象棋盘共有 $P_8 = 204$个正方形。
:::

::: solution exr:sqc-odd-cubes
偶数立方是$(2k)^3 = 8k^3$。所以和是$C_{2n} - 8C_n = n^2(2n + 1)^2 - 2n^2(n + 1)^2 = n^2\left(4n^2 + 4n + 1 - 2n^2 - 4n - 2\right) = n^2(2n^2 - 1)$。
:::

::: solution exr:sqc-reverse-product
这一项是$k(n + 1 - k) = (n + 1)k - k^2$。和是$(n + 1)T_n - P_n = \frac{n(n + 1)}{6}\left(3(n + 1) - (2n + 1)\right) = \frac{n(n + 1)(n + 2)}{6}$。对于$n = 4$：$4 + 6 + 6 + 4 = 20$。
:::

::: solution exr:sqc-cubes-fold
对折得到$(n + 1)^4 - 1 = 4C_n + 6P_n + 4T_n + n$。所以$4C_n = (n + 1)^4 - (n + 1) - n(n + 1)(2n + 1) - 2n(n + 1)$。提出$n + 1$：括号内是$n^3 + 3n^2 + 3n - 2n^2 - n - 2n = n^3 + n^2$。所以$C_n = \frac{n^2(n + 1)^2}{4} = T_n^2$。
:::

::: solution exr:sqc-cube-bounds
和是 $\frac{n^2(n + 1)^2}{4}$。由于 $n^2 < (n + 1)^2$，它介于 $\frac{n^2 \cdot n^2}{4}$ 和 $\frac{(n + 1)^2(n + 1)^2}{4}$ 之间。
:::

::: solution exr:sqc-three-neighbours
$k(k + 1)(k + 2) = k^3 + 3k^2 + 2k$，所以和是 $C_n + 3P_n + 2T_n = \frac{n(n + 1)}{4}\left(n(n + 1) + 2(2n + 1) + 4\right)$。括号是 $n^2 + 5n + 6 = (n + 2)(n + 3)$。
:::

::: hint exr:sqc-fourth
对折得到$(n + 1)^5 - 1 = 5\sum k^4 + 10C_n + 10P_n + 5T_n + n$。解出$\sum k^4$，并检验你在$n = 1, 2, 3$时的结果：三个和分别是 1、17、98。
:::

::: hint exr:sqc-rectangles
矩形由向下 $n + 1$条线中的两条和横向 $n + 1$条线中的两条确定。数向下的线对：左线在$i$时，右线有$n - i$种选择。所以有$T_n$对，共有$T_n^2$个矩形。
:::

::: hint exr:sqc-spread
展开：$(k - m)^2 = k^2 - 2mk + m^2$。和是$P_n - (n + 1)T_n + n\,m^2$。提出因式$\frac{n(n + 1)}{12}$。
:::
