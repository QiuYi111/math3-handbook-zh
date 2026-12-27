---
title: 计算
---

计算机可以在网格上寻找最小质量。余维为$1$时，这是一个线性规划问题，且至少有一个解的重数为整数。它的对偶问题是校准。

取$\mathbb{R}^{m+1}$中的一个盒子，把它分成单位立方体$s$，其面记为$e$。链就是给每个面分配一个数。设$D$是一个矩阵，每行对应一个面，每列对应一个立方体。若$e$是$s$边界的面（带方向的符号），则令$D_{es} = \pm 1$；否则令$0$。设$c$为各分量都是整数的链。与它边界相同的链在盒内可写成$c + Dy$，其中$y$是立方体上的一个向量。

::: proposition prop:fefl-grid (网格上的最小质量) {lean="none: a statement about our grid chains, and the Go tests check it"}
1. 若$w$是链，且$|w_e| \le 1$、$D^{\mathsf T} w = 0$，则对每个实数$y$有$\sum_e |(c + Dy)_e| \ge \sum_e w_e c_e$。
2. $\sum_e |(c + Dy)_e|$在实数$y$上的最小值，由某个各项均为整数的$y$取到。
:::

::: proof
1. 左边至少为$\sum_e w_e (c + Dy)_e = \sum_e w_e c_e + \sum_s (D^{\mathsf T} w)_s \, y_s$，而最后的和等于$0$。

2. 这个函数是分段线性的且有下界，因此在某个实数$y$处取得最小值。对$t \in [0, 1)$，令$y^t_s$为不超过$y_s + t$的最大整数。每个面至多属于两个立方体；若属于两个，则符号相反。因此$(c + Dy)_e = \pm (a - b)$，其中$a = y_s \pm c_e$和$b = y_{s'}$，或$b = 0$。因为$c_e$是整数，所以$(c + Dy^t)_e = \pm (a^t - b^t)$。对每个$t$，这个差要么同号，要么为$0$，且它对$t$的平均值为$\pm (a - b)$。因此$c + Dy^t$的质量对$t$的平均值，等于$c + Dy$的质量。故某个$y^t$和$y$一样好。
:::

形式$w$是网格上的校准。条件$D^{\mathsf T} w = 0$说明它是闭的，而$|w_e| \le 1$是它的余质量。在第2部分中，$D$的每一行至多有一个$1$和一个$-1$。这样的矩阵称为*全幺模*：每个方块的行列式为$0$或$\pm 1$（@exr:fefl-unimodular）。

::: algorithm alg:fefl-lp (用线性规划求最小质量)
输入：$D$和整系数链$c$。输出：质量最小的链$c + Dy$，以及证明它的形式$w$。

1. 把$c + Dy = p - q$写成向量$p, q \ge 0$。目标是使$\sum_e (p_e + q_e)$最小。
2. 从$y = 0$开始，其中$p$和$q$分别是$c$的正部和负部。这是该规划问题的一个顶点。
3. 当某个变量在$0$处的价格为负时，让它增大，直到另一个变量变为$0$，然后交换两者。在所有候选中选第一个。
4. 返回 $p - q$ 和形式 $w_e = 1 - \text{price of } p_e$。
:::

最后，$p_e$的价格$1 - w_e$和$q_e$的价格$1 + w_e$都非负，且$y_s$的价格$(D^{\mathsf T} w)_s$为$0$。所以$w$满足第1部分且取等号。步骤3中的规则源于Bland，它可以防止无限循环。程序用精确分数计算：

```go file=examples/N20/plateau/plateau.go region=simplex
// Simplex improves a corner of the program until no price is negative. The
// table t has one row for each equation and a last row for the prices. Its
// last column holds the values of the variables in base.
func Simplex(t [][]*big.Rat, base []int) {
    prices, last := t[len(base)], len(t[0])-1
    for {
        in := 0
        for in < last && prices[in].Sign() >= 0 {
            in++
        }
        if in == last {
            return
        }
        out := -1
        best := new(big.Rat)
        for i := range base {
            if t[i][in].Sign() <= 0 {
                continue
            }
            q := new(big.Rat).Quo(t[i][last], t[i][in])
            if out < 0 || q.Cmp(best) < 0 || q.Cmp(best) == 0 && base[i] < base[out] {
                out, best = i, q
            }
        }
        pivot(t, out, in)
        base[out] = in
    }
}
```

::: example ex:fefl-grid-values (网格上的值)
取一个无盖的立方体，边长为$2$，其表面积为$20$。程序返回盖子，面积为$4$。对两个平行的正方形，边长为$3$，相距$h$，管道表面积为$12h$，两个正方形的面积之和为$18$。对$h = 1, 2, 3$，程序求得$12, 18, 18$。对平面内从$(0, 0)$到$(3, 4)$的$c$，程序求得$7$。
:::

::: pitfall pit:fefl-grid (网格自身的质量)
从$(0, 0)$到$(3, 4)$的线段长为$5$，网格值$7$不会因网格变细而改进。程序在另一种面积下求解普拉托问题，其中倾斜的部分代价更高。网格上的值只是最小质量的上界。
:::

若一个面属于两个符号相同的胞，整数解就可能失效。考虑角的坐标为$i, i+1, i+2$（模$5$）的五个三角形，它们构成莫比乌斯带。设$c$是经过五条边、从$i$到$i + 1$的闭路径，并设每条边的代价为$1$。则对三角形取$y_s = -\frac12$，得到该带的边界，重数为$\frac12$，质量为$\frac52$。最好的整数链质量为$3$。五条内边对应的$D$的块的行列式为$2$。余维为$2$或更大时，一个面可以属于多个胞，第2部分的证明也同样失效。

::: check chk:fefl-computing
1. 给出一个形式$w$，证明两个边长为$3$、距离为$h = 3$、方向相反的正方形的值为$18$。它的取值可以是分数。
2. 若$c \ge 0$，$p$、$q$以及步骤2中的和分别是什么？
3. 在五个三角形组成的带中，找一条由三条边构成、对某个$y$使$c + Dy$成立的闭路径。
:::
