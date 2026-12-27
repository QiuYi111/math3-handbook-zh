---
title: 误差估计与步长控制
---

当解的变化速度改变时，固定步长是不好的选择。对变化快的部分足够小的步长，在变化慢的部分会浪费计算。好的程序会边走边选步长，使每一步的误差接近用户给定的容差。为此，它需要一个计算代价很小的局部误差估计。

## 两个估计

第一种办法把一步重做一遍。从$(t_n, y_n)$出发，走一步长$h$的一步，得$y_h$；再走两步长$h/2$的一步，得$w$。若阶为$p$的方法对光滑的$C$，其局部误差为$C h^{p + 1}$，则
$$ y(t_n + h) - w \approx \frac{w - y_h}{2^{p} - 1} . $$ {#eq:osm-half-steps}
@exr:osm-half-steps推导了这一点。该估计可靠，但要多算一遍这一步。

第二种方法使用共享阶段的两个龙格-库塔方法。**嵌入对**是一对显式龙格-库塔方法，它们有相同的$c$和$A$，以及两个权重向量$b$和$\hat b$，阶分别为$p$和$q = p - 1$。两个结果
$$ y_{n + 1} = y_n + h \sum_i b_i k_i , \qquad \hat y_{n + 1} = y_n + h \sum_i \hat b_i k_i $$
使用相同的斜率，它们的差$h \sum_i (b_i - \hat b_i) k_i$不需要重新计算$f$。

::: theorem thm:osm-embedded-estimate (嵌入对的误差估计)
设$y_{n + 1}$和$\hat y_{n + 1}$分别来自阶为$p$和$q < p$的方法，都从$y_n = y(t_n)$出发，并设$\hat\tau_{n + 1} = y(t_{n + 1}) - \hat y_{n + 1}$是阶为$q$的方法的局部误差。则
$$ y_{n + 1} - \hat y_{n + 1} = \hat\tau_{n + 1} + O(h^{p + 1}) . $$
:::

::: proof
差为$(y(t_{n + 1}) - \hat y_{n + 1}) - (y(t_{n + 1}) - y_{n + 1}) = \hat\tau_{n + 1} - \tau_{n + 1}$，而由第一种方法的阶，$\tau_{n + 1} = O(h^{p + 1})$。
:::

::: lean thm:osm-embedded-estimate
:::

所以这个差估计的是低阶结果的误差，其大小为$h^{q + 1}$。但程序仍采用高阶结果$y_{n + 1}$继续，它的误差更小。这称为[局部外推]{.idx}。因此该估计对小$h$偏保守，这偏于安全。

## Dormand-Prince对

J. R. Dormand和P. J. Prince的组合[@dormand1980]有7个阶段，对$b$的阶为$p = 5$，对$\hat b$的阶为$q = 4$：
$$ \begin{array}{c|ccccccc} 0 & & & & & & & \\ \frac{1}{5} & \frac{1}{5} & & & & & & \\ \frac{3}{10} & \frac{3}{40} & \frac{9}{40} & & & & & \\ \frac{4}{5} & \frac{44}{45} & -\frac{56}{15} & \frac{32}{9} & & & & \\ \frac{8}{9} & \frac{19372}{6561} & -\frac{25360}{2187} & \frac{64448}{6561} & -\frac{212}{729} & & & \\ 1 & \frac{9017}{3168} & -\frac{355}{33} & \frac{46732}{5247} & \frac{49}{176} & -\frac{5103}{18656} & & \\ 1 & \frac{35}{384} & 0 & \frac{500}{1113} & \frac{125}{192} & -\frac{2187}{6784} & \frac{11}{84} & \\ \hline b & \frac{35}{384} & 0 & \frac{500}{1113} & \frac{125}{192} & -\frac{2187}{6784} & \frac{11}{84} & 0 \\ \hat b & \frac{5179}{57600} & 0 & \frac{7571}{16695} & \frac{393}{640} & -\frac{92097}{339200} & \frac{187}{2100} & \frac{1}{40} \end{array} $$ {#eq:osm-dopri}
$A$的最后一行等于$b$，所以最后一个阶段的值就是$y_{n + 1}$本身，而$k_7 = f(t_{n + 1}, y_{n + 1})$是下一步的第一个斜率。这个技巧[首同末]{.idx}使每个被接受的步只需6次计算，根据@prop:osm-butcher-barrier，这是阶5可能的最小值。Dormand和Prince选择自由系数，使阶5方法的误差常数很小，因为程序保留的是这个结果。

## 选择步长

设$\mathrm{tol}$为容差。程序把估计的每个分量除以尺度$\mathrm{sc}_i = \mathrm{tol} \, (1 + \max(\lvert y_{n, i} \rvert, \lvert y_{n + 1, i} \rvert))$，所以$\mathrm{tol}$对小分量起绝对容差的作用，对大分量起相对容差的作用。它用均方根范数衡量结果：
$$ \mathrm{err} = \Big( \frac{1}{n} \sum_{i = 1}^{n} \Big( \frac{y_{n + 1, i} - \hat y_{n + 1, i}}{\mathrm{sc}_i} \Big)^{2} \Big)^{1/2} . $$
若$\mathrm{err} \le 1$，接受这一步；否则拒绝它，并用更小的步长重做。两种情况下，下一步长都来自模型$\mathrm{err} \approx C h^{q + 1}$。满足$C h_{\mathrm{new}}^{q + 1} = 1$的$h_{\mathrm{new}}$是$h \, \mathrm{err}^{-1/(q + 1)}$，程序采用
$$ h_{\mathrm{new}} = h \cdot \min\big( 5, \; \max\big( 0.2, \; 0.9 \cdot \mathrm{err}^{-1/(q + 1)} \big) \big) . $$ {#eq:osm-step-formula}
因子$0.9$把目标定得略低于容差，这样$C$的小变化不会使下一步被拒绝。界限$0.2$和$5$防止步长变化过快，因为模型只对$h$的小变化成立。一步被拒绝后，步长不增大。这就是**步长控制**。下面是Go程序的核心，其中$q + 1 = 5$：

```go file=examples/C1/ode/ode.go region=dopri
err := 0.0
for m := 0; m < n; m++ {
    e := 0.0 // the difference of the values of order 5 and order 4
    for j := 0; j < 7; j++ {
        e += h * (dpB5[j] - dpB4[j]) * k[j][m]
    }
    sc := tol * (1 + math.Max(math.Abs(y[m]), math.Abs(z[m])))
    err += (e / sc) * (e / sc)
}
err = math.Sqrt(err / float64(n)) // the estimate divided by the tolerance
hnew := h * math.Min(facmax, math.Max(facmin, fac*math.Pow(1/err, 0.2)))
if err <= 1 { // accept the step
    t, y = t+h, z
    r.T, r.Y = append(r.T, t), append(r.Y, z)
    k[0] = k[6] // the first slope of the next step costs nothing
} else {
    r.Rejected++
    hnew = math.Min(hnew, h) // do not grow after a rejection
}
h = hnew
```

## Arenstorf轨道

质量可忽略的航天器在地球和月球所在的平面内运动。在随这两个天体转动的坐标系中，地球在$(-\mu, 0)$，月球在$(\nu, 0)$，$\nu = 1 - \mu$，其位置满足
$$ \begin{aligned} y_1'' &= y_1 + 2 y_2' - \nu \frac{y_1 + \mu}{D_1} - \mu \frac{y_1 - \nu}{D_2} , & D_1 &= ((y_1 + \mu)^{2} + y_2^{2})^{3/2} , \\ y_2'' &= y_2 - 2 y_1' - \nu \frac{y_2}{D_1} - \mu \frac{y_2}{D_2} , & D_2 &= ((y_1 - \nu)^{2} + y_2^{2})^{3/2} , \end{aligned} $$ {#eq:osm-arenstorf}
其中$\mu = 0.012277471$。R. Arenstorf发现了这个问题的周期轨道。取$y(0) = (0.994, 0)$和$y'(0) = (0, -2.00158510637908)$，轨道在周期$T = 17.0652165601580$后闭合[@hairer1993, Section II.0]。

@fig:osm-arenstorf展示了轨道，以及取$\mathrm{tol} = 10^{-6}$时Dormand-Prince对的步长。程序接受了134步，拒绝了40步，总共计算$f$1,045次。在134步中，有35步起始于离月球0.1以内，但它们只覆盖周期的1.7%。

::: figure fig:osm-arenstorf {fig=c1-osm-arenstorf width=0.9}
随地球（左点）和月球（右点）转动的坐标系中，一个周期内的Arenstorf轨道。曲线用取$\mathrm{tol} = 10^{-12}$的Dormand-Prince对算出。这些点是取$\mathrm{tol} = 10^{-6}$时该方法接受的135个点：月球附近密，大回路上疏。
:::

@fig:osm-step-sizes展示了步长随$t$的变化。取$\mathrm{tol} = 10^{-6}$时，在大回路上步长在$0.09$和$0.3$之间，每次经过地球附近时下降。在月球附近，即周期的开始和结束时，它降到约$10^{-3}$。最大步长是最小步长的200倍以上。取$\mathrm{tol} = 10^{-10}$时，曲线形状相同，整体下移约6倍，且没有拒绝的步。因子6接近$10^{4/5} = 6.3$，正如模型$\mathrm{err} \approx C h^{5}$所预测的。

::: figure fig:osm-step-sizes {fig=c1-osm-step-sizes width=0.8}
Dormand-Prince对在Arenstorf轨道上选取的步长随$t$的变化，对数坐标，$\mathrm{tol} = 10^{-6}$（黑色）和$\mathrm{tol} = 10^{-10}$（强调色）。空心点标出第一次运行中被拒绝的步。周期两端靠近月球处的步长小，经过地球附近时也下降。
:::

控制器方法更划算。@fig:osm-work比较了开普勒问题运行一个周期所需的计算量和产生的误差，其中离心率取$0.8$，此时行星会靠近太阳。欧拉法即使计算了一百万次，误差仍有$0.15$。固定步长的四阶龙格-库塔法（RK4）要达到误差$1.5 \cdot 10^{-6}$，需要计算16,384次。多尔曼-普林斯组合方法只计算883次就达到$3 \cdot 10^{-6}$，误差相近时计算次数约少18倍；计算3,511次可达到$1.5 \cdot 10^{-9}$。

::: figure fig:osm-work {fig=c1-osm-work width=0.8}
开普勒问题在偏心率$0.8$下，运行一个周期后的误差与$f$的计算次数关系图（双对数坐标）。欧拉法和RK4采用固定步长，多尔曼-普林斯组合方法的容差取$\mathrm{tol} = 10^{-3}, \dots, 10^{-12}$。要达到相同的误差，自适应组合方法所需的计算次数要少得多。
:::

::: pitfall pit:osm-tolerance
容差控制的是每一步的局部误差，而不是全局误差。局部误差会传递到下一步，并可能增长，如@thm:osm-convergence所示。在振荡器$y_1' = y_2$、$y_2' = -y_1$、$0 \le t \le 20$上，Go程序的测试发现全局误差最大可达$\mathrm{tol}$的11倍。要检验结果，可以换一个容差重新求解，将其缩小为原来的10倍或100倍，再比较两次结果。
:::

::: check chk:osm-step-control
1. RK4走两个半步得到$w$，走一个整步得到$y_h$，且$w - y_h = 3 \cdot 10^{-8}$。估计$w$的误差。
2. 多尔曼-普林斯组合方法的一步给出$\mathrm{err} = 32$。这一步会被接受吗？下一步的步长是多少？
3. 为什么多尔曼-普林斯组合方法每接受一步只需6次计算，而不是7次？
:::
