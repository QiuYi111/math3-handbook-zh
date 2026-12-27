---
title: 练习
---

::: exercise exr:sqc-compute {level=1}
计算（a）$1^2 + 2^2 + \dots + 15^2$，（b）$1^3 + 2^3 + \dots + 15^3$，（c）$21^2 + 22^2 + \dots + 30^2$。
:::

::: exercise exr:sqc-oranges {level=1}
敏（Minh）用橙子搭了一个12层的方形金字塔。（a）他需要多少个橙子？（b）最下面五层共有多少个橙子？
:::

::: exercise exr:sqc-rules {level=1}
运用求和法则和本章的公式，计算（a）$\sum_{k=1}^{20} (k^2 - k)$，（b）$\sum_{k=1}^{10} (2k + 1)^2$，（c）$\sum_{k=1}^{6} (k^3 - 6k)$。
:::

::: exercise exr:sqc-find-n {level=1}
（a）一个球堆成的方形金字塔共有506个球。它有多少层？（b）当$n$取什么值时，$1^3 + 2^3 + \dots + n^3 = 2025$成立？
:::

::: exercise exr:sqc-row-six {level=1}
（a）写出@fig:sqc-nicomachus的第6行，并验证这一行各数之和是$6^3$。（b）奇数99在哪一行？
:::

::: exercise exr:sqc-tetra-count {level=1}
健二（Kenji）把罐子堆成一个8层的三角形堆。（a）最底层有多少个罐子？（b）整个堆共有多少个罐子？（c）一个有220个罐子的三角形堆有多少层？
:::

::: exercise exr:sqc-even-squares {level=2}
求出$2^2 + 4^2 + 6^2 + \dots + (2n)^2$的公式，并验证它在$n = 3$时成立。
:::

::: exercise exr:sqc-odd-induction {level=2}
由数学归纳法证明：对每一个$n \ge 1$，都有$1^2 + 3^2 + \dots + (2n - 1)^2 = \frac{n(2n - 1)(2n + 1)}{3}$。
:::

::: exercise exr:sqc-rect-pile {level=2}
一箱箱箱子堆成堆，每一层都是矩形。顶层是1行2列，下一层是2行3列，依此类推。第$k$层是$k$行$k + 1$列。（a）$n$层的堆共有多少个箱子？（b）底层是5行6列的堆共有多少个箱子？
:::

::: exercise exr:sqc-chessboard {level=2}
在一块$n$行$n$列的单位正方形棋盘上，你能找到多少个所有大小的正方形？先数边长为$k$的正方形。一个8行8列的国际象棋棋盘上有多少个正方形？
:::

::: exercise exr:sqc-odd-cubes {level=2}
证明$1^3 + 3^3 + 5^3 + \dots + (2n - 1)^3 = n^2(2n^2 - 1)$。利用前$(2n)^3$个立方数的和，再去掉偶数的立方。
:::

::: exercise exr:sqc-reverse-product {level=2}
证明 $1 \cdot n + 2 \cdot (n - 1) + 3 \cdot (n - 2) + \dots + n \cdot 1 = \mathrm{Te}_n$。验证 $n = 4$。
:::

::: exercise exr:sqc-cubes-fold {level=2}
使用$(k + 1)^4 - k^4 = 4k^3 + 6k^2 + 4k + 1$和类似@sec:sqc-telescoping的裂项求和，求出$1^3 + 2^3 + \dots + n^3$的公式。将其与@thm:sqc-cubes进行比较。
:::

::: exercise exr:sqc-cube-bounds {level=2}
证明：对每一个$n \ge 1$，都有$\frac{n^4}{4} < 1^3 + 2^3 + \dots + n^3 < \frac{(n + 1)^4}{4}$。
:::

::: exercise exr:sqc-three-neighbours {level=2}
证明 $1 \cdot 2 \cdot 3 + 2 \cdot 3 \cdot 4 + \dots + n(n + 1)(n + 2) = \frac{n(n + 1)(n + 2)(n + 3)}{4}$。先展开该项。
:::

::: exercise exr:sqc-fourth {level=3}
使用$(k + 1)^5 - k^5$和@sec:sqc-telescoping的方法证明$\sum_{k=1}^{n} k^4 = \frac{n(n + 1)(2n + 1)(3n^2 + 3n - 1)}{30}$。
:::

::: exercise exr:sqc-rectangles {level=3}
一个$n$列$n$行的单位正方形网格，画$n + 1$条横线和$n + 1$条竖线。这个网格中共有多少个所有大小的矩形？证明答案是$1^3 + 2^3 + \dots + n^3$。
:::

::: exercise exr:sqc-spread {level=3}
设$m = \frac{n + 1}{2}$为$1, 2, \dots, n$的平均值。证明$\sum_{k=1}^{n} (k - m)^2 = \frac{(n - 1)n(n + 1)}{12}$。
:::

## 讨论

1. 本章提供了四种推导$\sum k^2$公式的途径：比例表、归纳法、三个三角形以及裂项求和。你会用哪一种方法向朋友解释这个公式？你会用哪一种方法来求出$\sum k^5$？
2. 为什么当$n$很大时，$P_n$接近$\frac{n^3}{3}$？请利用球堆成的金字塔和实心金字塔的图。
3. 前$n$个立方数的和，对每一个$n$都是平方数；但前$n$个平方数的和，只在$n = 1$和$n = 24$时才是平方数。这让你感到惊讶吗？
