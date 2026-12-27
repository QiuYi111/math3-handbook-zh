---
title: 计算
---

静止的曲面可以用计算机求出：从具有正确边界的任意曲面出发，移动它使面积下降。我们对线段网络和由三角形构成的曲面都这样做。在两种情况下，形状都由顶点$p_1, \dots, p_N \in \mathbb{R}^3$的列表和单元列表给出，单元是顶点对或三元组。某些顶点是固定的。

## 梯度

设$A(p_1, \dots, p_N)$为各单元长度或面积之和。它的梯度是：对在每个单元上为线性的场，形状的一阶变分。从$a$到$b$的线段贡献
$$ \frac{\partial |b - a|}{\partial a} = - \frac{b - a}{|b - a|} , \qquad \frac{\partial |b - a|}{\partial b} = \frac{b - a}{|b - a|} . $$ {#eq:vrfd-edge-gradient}
对顶点为$a, b, c$的三角形，设$N = \frac{(b - a) \times (c - a)}{|(b - a) \times (c - a)|}$。当$a$移动时，面积的变化相当于以$b$到$c$的边为底的高，所以
$$ \frac{\partial \operatorname{area}}{\partial a} = \tfrac12 N \times (c - b) . $$ {#eq:vrfd-triangle-gradient}
该向量位于三角形所在平面内，垂直于对边，并指向背离对边的一侧。对于网络中的一个节点，梯度为$- \sum_i u_i$。因此，梯度为$0$当且仅当每个自由节点都处于平衡状态。具有三条线段的自由节点，其夹角为$120°$。

::: algorithm alg:vrfd-gradient (长度或面积的下降法)
输入：角点$p$（其中一些是固定的）、单元列表，以及数$\varepsilon > 0$和$\sigma > 0$。输出：角点$p$满足$|\nabla A(p)| \le \varepsilon$，或报告某个单元变得过小。

1. 设$t = 1$。
2. 计算$A(p)$和$g = \nabla A(p)$，并在固定角点处设置$g = 0$。
3. 若一个单元格的长度或面积小于$\sigma$，报告此情况并停止。若$|g| \le \varepsilon$，返回$p$。
4. 设$q = p - t g$。当$A(q) > A(p) - \frac t2 |g|^2$成立时，将$t$替换为$\frac t2$，并重新计算$q$。
5. 设$p = q$和$t = 2t$。进入步骤2。
:::

当$t$较小时，我们有$A(p - tg) = A(p) - t|g|^2 + O(t^2)$，因此第4步的循环会结束。如果所有单元始终大于某个固定大小，那么在过程中$A$的二阶导数有界，且所有步长$t$始终保持大于某个正数。数$\frac t2 |g|^2$的总和至多是初始的长度或面积。因此$|g|$趋于$0$，算法结束。极限具有平衡性。它不一定是最短网络，而且单元列表始终不变。

```go file=examples/N20/varifolds/varifolds.go region=descend
// Descend moves the free corners against the gradient until its length is at
// most tol. It stops with done = false if a cell gets smaller than tiny, or
// after the given number of steps.
func (s *Shape) Descend(tol, tiny float64, steps int) (total float64, done bool) {
    total, grad, least := s.Measure(s.P)
    for t := 1.0; steps > 0 && least >= tiny; steps-- {
        g2 := 0.0
        for _, g := range grad {
            g2 += dot(g, g)
        }
        if g2 <= tol*tol {
            return total, true
        }
        for {
            q := make([]Vec, len(s.P))
            for i := range q {
                q[i] = add(s.P[i], grad[i], -t)
            }
            if m, g, l := s.Measure(q); m <= total-t*g2/2 {
                s.P, total, grad, least = q, m, g, l
                break
            }
            t /= 2
        }
        t *= 2
    }
    return total, false
}
```

接近$10^{-8}$的容差是该规则的极限。此时$\frac t2 |g|^2$小于$A$的舍入误差，第4步无法区分下降与噪声。

## 网络

::: example ex:vrfd-networks (四个固定点)
取一个宽为$w$、高为$1$的矩形的四个角点。两个自由节点彼此相连，第一个连接两个左角点，第二个连接两个右角点。

当$w = 1$时，程序以长度$2.7321$结束，该长度等于$1 + \sqrt3$，与@eq:vrfd-square-network中相同。角度为$120°$，余弦的误差小于$10^{-5}$。@fig:vrfd-network展示了开始和结束时的情形。

当$w = \frac12$时，这个形状没有平衡。两个三重点需要相距$w - \frac{1}{\sqrt3} < 0$。程序使它们相互靠近，并在距离小于$\sigma = 10^{-3}$时停止。此时网络几乎变成了两条对角线。由@ex:vrfd-junctions，它们处于平衡。但另一种单元列表（上侧一个节点、下侧一个节点）给出更短的长度$1 + \frac{\sqrt3}{2} = 1.8660$。两条对角线的总长度为$\sqrt5 = 2.2361$。程序不会做这种改变。必须由人或另一个程序来完成。
:::

::: figure fig:vrfd-network {fig=n20-vrfd-network width=0.95}
(a) 单位正方形中，开始时（虚线）和下降后的网络。(b) 宽度为$\frac12$的矩形。两个三重点相遇，程序停止。(c) 相同的四个点，采用另一种单元列表。该网络处于平衡，且更短。
:::

## 两个圆之间的曲面

取两个位于平行平面内的单位圆，两平面相距$h$，两圆心在同一条轴上。若$c \cosh \frac{h}{2c} = 1$，则悬链面$\{ |(x_1, x_2)| = c \cosh \frac{x_3}{c} \}$与这两个圆都相交。函数$c \mapsto c \cosh \frac{h}{2c}$是凸函数，因此该方程有两个、一个或零个解。当距离不超过$h = 1.3255$时有解。当$h$更大时，没有悬链面连接这两个圆。

::: example ex:vrfd-descent-catenoid (三角形与悬链面)
当$h = 1$时，较大的解是$c = 0.8483$。悬链面的面积为$\pi c (h + c \sinh \frac hc) = 5.9918$。两圆之间的圆柱面积为$2\pi = 6.2832$。程序从一个圆柱开始，该圆柱有$j + 1$个圆，每个圆有$k$个角点。下降过程给出

| $k$ | $j$ | 面积 | 与$5.9918$的差 |
| --- | --- | --- | --- |
| $12$ | $4$ | $5.9546$ | $0.0372$ |
| $24$ | $8$ | $5.9828$ | $0.0090$ |

三角形缩小一半时，差值约除以$4$。面积偏小，因为用多边形代替了圆。当$h = 1.4$时，颈部变细，直到某个三角形小于$\sigma$，程序停止。此时肥皂膜破裂，留下两个圆盘。
:::

更优的三角化曲面方法在每一步求解一个线性方程，其系数是各角的余切 [@pinkallpolthier1993]。

::: check chk:vrfd-computing
1. 将一个三角形三个角的梯度@eq:vrfd-triangle-gradient相加。为什么这个和必须是$0$？
2. 如果起点是一对对角线，且中心有一个自由节点，算法会怎样？
3. 对于$h = 1.4$，程序为什么找不到两个圆盘？
:::
