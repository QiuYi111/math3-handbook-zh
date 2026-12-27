---
title: 练习
---

::: exercise exr:two-by-two {level=1}
用消元法和回代法解每个方程组，并将答案代入两个方程中进行检验。

(a) $x + 3y = 5$, $2x - y = 3$.

(b) $2x + 4y = 6$, $3x + 5y = 7$.

（c）对方程组 (a) 画出行图和列图，如@fig:row-picture-2d和@fig:column-picture-2d所示。
:::

::: exercise exr:three-by-three {level=1}
用消元法和回代求解：

$$ \begin{aligned} x + 2y + z &= 3 \\ 2x + 5y + 3z &= 8 \\ -x + y + 4z &= 9 \end{aligned} $$

写下你所使用的每一行运算。
:::

::: exercise exr:which-echelon {level=1}
对于每一矩阵，说明它是否处于阶梯形，是否处于简化阶梯形，或都不是。对于处于阶梯形的矩阵，给出主元列。

$$ \text{(a)} \begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & 3 \end{bmatrix} \quad \text{(b)} \begin{bmatrix} 1 & 4 & 2 \\ 0 & 2 & 1 \\ 0 & 0 & 0 \end{bmatrix} \quad \text{(c)} \begin{bmatrix} 0 & 1 & 2 \\ 1 & 0 & 3 \end{bmatrix} \quad \text{(d)} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix} \quad \text{(e)} \begin{bmatrix} 1 & 2 & 0 & 1 \\ 0 & 0 & 1 & 4 \\ 0 & 0 & 0 & 0 \end{bmatrix} \quad \text{(f)} \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix} $$
:::

::: exercise exr:reduce-and-solve {level=1}
将系统$x_1 + 2x_2 - x_3 = 1$、$2x_1 + 4x_2 + x_3 = 5$的增广矩阵化为简化行阶梯形。指出主元变量和自由变量，并写出所有解。
:::

::: exercise exr:read-solution-sets {level=1}
每个矩阵都是某个方程组增广矩阵的简化阶梯形。判断此方程组是无解、恰有一个解，还是有无穷多个解；若有解，写出通解。

$$ \begin{gathered} \text{(a)} \left[\begin{array}{rrr|r} 1 & 0 & 0 & 3 \\ 0 & 1 & 0 & -1 \\ 0 & 0 & 1 & 2 \end{array}\right] \quad \text{(b)} \left[\begin{array}{rrr|r} 1 & 0 & 2 & 1 \\ 0 & 1 & -1 & 4 \\ 0 & 0 & 0 & 1 \end{array}\right] \\[6pt] \text{(c)} \left[\begin{array}{rrrr|r} 1 & -3 & 0 & 0 & 2 \\ 0 & 0 & 1 & 0 & 5 \\ 0 & 0 & 0 & 1 & -1 \end{array}\right] \quad \text{(d)} \left[\begin{array}{rrr|r} 1 & 0 & -1 & 0 \\ 0 & 1 & 2 & 0 \\ 0 & 0 & 0 & 0 \end{array}\right] \end{gathered} $$
:::

::: exercise exr:special-solutions {level=1}
求以下矩阵的简化行阶梯形、秩和特解。

$$ A = \begin{bmatrix} 1 & 2 & 0 & -1 \\ 2 & 4 & 1 & 1 \end{bmatrix}. $$

检验每一个特解$\mathbf{s}$：计算$A\mathbf{s}$，看它是否是$A$的各列的线性组合。
:::

::: exercise exr:parameter-two {level=2}
对于哪些数值$h$和$k$，方程组$x + hy = 2$、$4x + 8y = k$无解、有唯一解，或有无穷多解？在行图中描述每种情况。
:::

::: exercise exr:parameter-three {level=2}
对于哪些数$a$，方程组

$$ \begin{aligned} x + y + az &= 1 \\ x + ay + z &= 1 \\ ax + y + z &= 1 \end{aligned} $$

无解、有唯一解，还是有无穷多解？如果有唯一解，求出它。
:::

::: exercise exr:balance {level=2}
通过建立齐次方程组并求解，用最小的正整数使每个化学方程式配平。

（a）$x_1\,\mathrm{Fe} + x_2\,\mathrm{O_2} \to x_3\,\mathrm{Fe_2O_3}$（铁会生锈）。

（b）$x_1\,\mathrm{C_2H_6} + x_2\,\mathrm{O_2} \to x_3\,\mathrm{CO_2} + x_4\,\mathrm{H_2O}$（乙烷燃烧）。
:::

::: exercise exr:interpolation {level=2 compute=true}
一条抛物线$y = a + bx + cx^2$经过点$(1, 2)$、$(2, 3)$和$(3, 6)$。

（a）把三个条件写成关于未知数$a$、$b$、$c$的线性方程组，并求解。

（b）设$x_1$、$x_2$、$x_3$为三个不同的数。证明：对于经过$(x_1, 0)$、$(x_2, 0)$和$(x_3, 0)$的抛物线，相应的齐次方程组只有零解。由此推出：过任意三个第一坐标各不相同的点，恰好有一条曲线$y = a + bx + cx^2$。

（c）用例子中的`RREFRat`检验 (a)，或用任何能对分数矩阵进行行化简的程序来检验。
:::

::: exercise exr:consistency-condition {level=2}
设$A = \begin{bmatrix} 1 & 2 \\ 2 & 5 \\ 3 & 7 \end{bmatrix}$。求使$A\mathbf{x} = \mathbf{b}$有解的$\mathbf{b} = (b_1, b_2, b_3)$应满足的条件。$\mathbf{b} = (1, 1, 2)$时有解吗？$\mathbf{b} = (1, 1, 1)$时呢？这个条件在列图里表示什么？
:::

::: exercise exr:roundabout {level=2}
三条单向街道围成一个三角形，路口为$A$、$B$、$C$。街道 1 从$A$到$B$，街道 2 从$B$到$C$，街道 3 从$C$到$A$。每小时有 300 辆车在$A$处进入这个三角形区域，有 100 辆车在$B$处离开，有 200 辆车在$C$处离开。为每个路口写出一个方程，求出流量$x_1$、$x_2$、$x_3$的通解，并求出每条街道流量的最小可能值。
:::

::: exercise exr:reversible {level=3}
（a）证明：如果一次行变换把矩阵$A$变成$B$，那么同一类型的行变换把$B$变成$A$。写出每一步变换前后各行的元素。

（b）证明$\sim$是同一尺寸矩阵上的等价关系。

（c）$R_i \to R_i + cR_j$的定义要求$i \ne j$。通过一个例子说明“$R_i \to R_i + cR_i$”可以改变方程组的解集。
:::

::: exercise exr:more-unknowns-induction {level=3 lean=true}
不借助简化行阶梯形，用对方程个数$m$的数学归纳法证明@cor:more-unknowns。如果没有方程含有$x_1$，就直接找出一个非零解。否则，用一个方程从其他方程中消去$x_1$。
:::

::: exercise exr:all-rref-2x3 {level=3}
列出所有$2 \times 3$的简化行阶梯形矩阵。按主元列排序，并用字母表示可以取任意数的元素。
:::

::: exercise exr:one-for-all {level=3}
设$A$是一个$n \times n$矩阵。证明：如果$A\mathbf{x} = \mathbf{b}$对某个右端$\mathbf{b}$恰有一个解，那么$A\mathbf{x} = \mathbf{c}$对每个右端$\mathbf{c}$都恰有一个解。对于$3 \times 2$矩阵，同样成立吗？
:::

::: exercise exr:lights-out {level=4 compute=true source=anderson1998}
游戏“熄灯”在一块$5 \times 5$的灯板上进行。按下一盏灯会将其自身及其上下左右相邻的灯切换（开变关，关变开），如@fig:lights-out所示。目标是将所有灯都关闭。

（a）证明按压顺序无关紧要，且两次按压同一盏灯没有效果。因此，一个解就是一组需要按压的灯，对应一个包含 25 个 0 或 1 的向量 $\mathbf{x}$。

（b）把该游戏写成一个含有 25 个方程的线性方程组$A\mathbf{x} = \mathbf{b}$，它在二元域上成立，其中$1 + 1 = 0$。这里$\mathbf{b}$是初始棋盘。

（c）用程序将$A$在模 2 下行化简，并求它的秩。哪些棋盘可以被全部熄灭？@fig:lights-out（a）中的棋盘是否在其中？最短解需要按几次？

（d）所有$2^{25}$个棋盘中，可以全部熄灭的占几分之几？

安德森和菲尔[@anderson1998]以这种方式求解该游戏。
:::

::: figure fig:lights-out {fig=a1-lights-out width=0.5}
在$5 \times 5$的棋盘上玩“熄灯”游戏。按下（a）中标记的方格，会切换它自身和上下左右四个相邻方格，得到棋盘（b）。
:::

::: exercise exr:gauss-jordan-count {level=4 compute=true source=trefethenbau1997}
@prop:elimination-count算的是先消元再回代所需的运算次数。对一个有非零主元且没有交换行的$n \times (n + 1)$增广矩阵，统计@alg:gauss-jordan的运算次数；假设它对已知将变成 0 或 1 的元素不进行运算。证明这个次数是$n^3$加上$n$的低次项，而先消元再回代是$\frac{2}{3}n^3$加上低次项，并说明多出来的那一半从何而来。然后用程序对随机方程组分别计时，并与你的统计结果比较。Trefethen 和 Bau [@trefethenbau1997，第 20 讲]讨论了这个次数。
:::

## 谈谈它

1. 向朋友解释：为什么未知数比方程多的方程组绝不会恰有一个解。然后一起找出一个方程比未知数多的方程组，使它恰有一个解；再找出一个，使它有无穷多解。
2. 对于两个未知数的两个方程，你觉得行图还是列图更有帮助？对于五个未知数的五个方程呢？和同伴讨论：每种图能显示哪些另一种图显示不了的东西。
3. 一台计算机程序求解了一个包含1000个未知数的方程组。你该如何检验这个解？如果$A\mathbf{x}$接近$\mathbf{b}$，它能告诉你什么？又不能告诉你什么？使用@fig:roundoff。
4. 向学过中学代数的人讲解@sec:elimination的主要思想：为什么用另一个方程的若干倍加到某个方程上，方程组的解集不变？只使用@fig:row-op-pencil中的两条直线，最多用一个公式。
5. 项目：用任意语言或电子表格编写一个简短的程序，对分数矩阵进行行化简。在本章开头的谷物问题和你自己设计的两个方程组上测试它。然后在模 2 下，用它求解朋友设置的“熄灯游戏”（Lights Out）棋盘。向朋友展示需要按哪些灯，以及程序是如何找到这些灯的。
