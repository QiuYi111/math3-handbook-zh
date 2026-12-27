---
title: 随机格
---

本章中 *格* 一词有两种含义。$\mathbb{R}^n$中的 *格* 是由$\mathbb{R}^n$的一组基的所有整数线性组合构成的集合$\Lambda = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_n$。李群中的 *格* 是一个离散子群，它具有第12.2节所定义的性质。$\mathbb{R}^n$中的格是第二种含义的第一个例子，其中的群是$\mathbb{R}^n$。

若矩阵$g$的列向量为$v_1, \dots, v_n$，则$\Lambda = g\mathbb{Z}^n$。方块$\{ \sum_i x_iv_i : 0 \le x_i < 1 \}$是$\Lambda$的一个*胞*，其体积为$|\det g|$。这个数与基无关。$\Lambda$的两个基相差一个整数矩阵，其逆也是整数矩阵，行列式为$\pm 1$。我们称$|\det g|$为$\Lambda$的*余体积*。从现在起，除非另有说明，余体积为$1$。

随机位置有一种简单情形。固定$\Lambda$，将它平移一个随机向量。

::: example ex:mahl-shift (一个随机平移)
设$\Lambda = g\mathbb{Z}^n$，且$\det g = 1$，设$C$为其胞，设$B$为体积为$A$的博雷尔集。在$C$中随机取一点$x$，服从均匀分布。$x + \Lambda$在$B$内的平均点数为
$$ \int_C \sum_{v \in \Lambda} \mathbf{1}_B(x + v) \, dx = \sum_{v \in \Lambda} \int_{C + v} \mathbf{1}_B(y) \, dy = \int_{\mathbb{R}^n} \mathbf{1}_B(y) \, dy = A , $$ {#eq:mahl-shift}
因为胞的平移$C + v$覆盖$\mathbb{R}^n$且互不重叠。对$\Lambda$的求和与对一个胞的积分合并成对$\mathbb{R}^n$的一个积分。这一步称为*展开*，全章都会用到。
:::

我们的问题更难。点$0$保持不动，而格的形状是随机的。所有余体积为$1$的格的集合有一个群作用在其上：$h \in SL(n, \mathbb{R})$把$\Lambda$映到$h\Lambda$。这个作用是传递的，因为$g\mathbb{Z}^n$是$\mathbb{Z}^n$的像。若基中的一个向量换成它的相反向量，行列式就变号，所以我们可以取$\det g = 1$。$\mathbb{Z}^n$的稳定子是$SL(n, \mathbb{Z})$。所以格的集合是商空间$SL(n, \mathbb{R})/SL(n, \mathbb{Z})$，而均匀分布应是它上面的一个概率测度，在$SL(n, \mathbb{R})$下不变。第5章说明了何时存在不变测度。新的问题是：它的总质量是否有限。

假设平面上存在这样的分布。对$\mathbb{R}^2$上的函数$f \ge 0$，令$E(f)$为$\sum_{v \in \Lambda,\, v \ne 0} f(v)$的平均值。该分布不变，所以对每个$h \in SL(2, \mathbb{R})$都有$E(f \circ h) = E(f)$。因此$E(f)$是$f$关于$\mathbb{R}^2 \setminus \{0\}$上一个测度的积分，而该测度在$SL(2, \mathbb{R})$下不变。面积就是这样一个测度，由@thm:lhaa-quotient-measure可知，除了它的倍数，没有别的。所以我们期望$E(f) = c\int f$。在大圆盘中，格点数接近面积，这暗示$c = 1$。

这个论证有一个漏洞：$E(f)$可能是无穷大。第12.6节给出了没有漏洞的证明。该节还计数$\Lambda$的*本原向量*，即不是$mw$的向量，其中$w \in \Lambda$且$m \ge 2$。在面积为$A$的区域中，它们的平均个数是$6A/\pi^2 \approx 0.6079A$。

::: check chk:mahl-opening
1. 证明$(2, 0)$，$(1, \frac12)$是一个余体积为$1$的格的基。这个格包含$(0, 1)$吗？它是本原向量吗？
2. 为什么$B$中的平均个数不包含关于$B$的形状的任何信息？
3. 在维数$1$中会出什么问题？
:::
