---
title: 坐标下降法
---

C4 用近端梯度法（@alg:prox-ista）求解 lasso，并每次一个坐标地最小化二次型（@alg:gdes-coordinate）。对 lasso 来说，沿单个坐标的最小值有闭式解，即软阈值化。轮流更新各坐标是拟合 lasso 的标准方法 [@friedman2010]。

## 一个坐标

::: proposition prop:rgl-coordinate-update (坐标更新)
固定除$b_j$以外的所有系数，令$r_j = y - \sum_{k \ne j} x_k b_k$为去掉$b_j$一项后的残差。作为$b_j$的函数，目标@eq:rgl-lasso具有唯一的最小值点
$$ b_j = \frac{S_\lambda\big( x_j^{\mathsf T} r_j / n \big)}{\lVert x_j \rVert^2 / n} . $$ {#eq:rgl-cd-update}
对于标准化列，分母为1。
:::

::: proof
设$a = \lVert x_j \rVert^2 / n > 0$和$c = x_j^{\mathsf T} r_j / n$。由于$y - Xb = r_j - x_j b_j$，目标函数关于$s = b_j$是
$$ \frac{1}{2n} \lVert r_j - x_j s \rVert^2 + \lambda \lvert s \rvert + C = a \Big( \frac12 \big( s - \tfrac{c}{a} \big)^2 + \frac{\lambda}{a} \lvert s \rvert \Big) + C' , $$
其中$C$和$C'$与$s$无关。由@prop:prox-soft-thresholding可知，括号内的表达式有唯一最小值点$S_{\lambda/a}(c/a)$。由@eq:prox-soft得，对$a > 0$，有$S_{\lambda/a}(c/a) = S_\lambda(c)/a$。
:::

::: lean prop:rgl-coordinate-update
:::

更新需要$x_j^{\mathsf T} r_j$。要随时保持完整残差$r = y - Xb$的更新。于是有$x_j^{\mathsf T} r_j = x_j^{\mathsf T} r + \lVert x_j \rVert^2 b_j$；当$b_j$改变$\delta$时，$r$改变$-\delta x_j$。每次更新花费$O(n)$次运算，遍历所有坐标一次花费$O(np)$次运算，与一次梯度步相同。

::: algorithm alg:rgl-lasso-cd (lasso的坐标下降法)
输入$n \times p$矩阵$X$，响应$y$，权重$\lambda > 0$，起始值$b$和容差$\varepsilon$。
1. $r \leftarrow y - Xb$ 和 $a_j \leftarrow \lVert x_j \rVert^2 / n$ 对于每一个 $j$
2. 重复直到一次扫描以$m \le \varepsilon$结束：
3. | $m \leftarrow 0$
4. | 对于 $j = 1, \dots, p$:
5. | | $z \leftarrow x_j^{\mathsf T} r / n + a_j b_j$ 和 $\delta \leftarrow S_\lambda(z)/a_j - b_j$
6. | | $r \leftarrow r - \delta x_j$、$b_j \leftarrow b_j + \delta$和$m \leftarrow \max(m, \lvert \delta \rvert)$
7. 返回 $b$
:::

`CD` 方法的 `examples/C5/shrink/cd.go` 实现运行该算法。其内部步骤如下：

```go file=examples/C5/shrink/cd.go region=lasso-cd
old := b[j]
z := dot(x, r)/n + q.Sq[j]*old // x_j^T r_j / n, with r_j the residual without the term of b_j
b[j] = Soft(z, lam) / q.Sq[j]  // the minimum of the objective along the coordinate j
if d := b[j] - old; d != 0 {
    for i := range r {
        r[i] -= x[i] * d // keep r = y - X b
    }
}
```

每次更新只能降低 $F$。该方法收敛，因为非光滑部分 $\lambda \lVert b \rVert_1$是每个坐标单独函数的和。P. Tseng 证明，对于形式为光滑部分加上此类和的凸函数，循环坐标下降法的每一个极限点都是极小值点 [@tseng2001]。若 $X$的秩为 $p$，则极小值点唯一，迭代序列收敛到该点。对于耦合坐标的惩罚项，例如 $\lvert b_1 - b_2 \rvert$，坐标下降法可能停在不是极小值点的位置。

## 葡萄酒上的速度

@fig:rgl-coordinate比较了各方法在葡萄酒数据上的表现。经过$k$轮扫掠后，差距$F(b_k) - F^*$从初值$b_0 = 0$降到该值。近端梯度法使用的步长为$1/L$，其中$L = 3.09$是$X^{\mathsf T} X / n$的最大特征值。最小特征值为0.060。

::: figure fig:rgl-coordinate {fig=c5-rgl-coordinate width=0.85}
在训练葡萄酒数据上，lasso 的差距$F(b_k) - F^*$随$k$次扫掠的变化，初值为$b_0 = 0$，纵轴为对数尺度。坐标下降法使用$\lambda = 0.03$（实线）和$\lambda = 0.003$（虚线）；近端梯度法使用$\lambda = 0.003$和步长$1/L$（点线）。
:::

当$\lambda = 0.03$时，坐标下降法经过14轮迭代后差距低于$10^{-11}$。当$\lambda = 0.003$时，收敛更慢：非零系数更多，其中包括固定酸度和密度这一对相关变量，对其中一个变量做精确更新会部分抵消对另一个变量的更新。差距经过30轮迭代后为$1.2 \cdot 10^{-9}$，经过37轮后低于$10^{-11}$。在每步计算成本相同的情况下，近端梯度法经过40步后，差距仍高于$10^{-4}$。

## 热启动

我们很少只需要一个权重。路径是一系列权重，从$\lambda_{\max}$——使解为0的最小权重（@sec:rgl-path）——一直到$\lambda_{\max}/1000$，这100个权重在对数尺度上等距分布。每次求解都从前一个权重的解出发，如@alg:prox-lasso-path所示。相近的权重对应相近的解，因此每次求解只需少量迭代。方法`Path`位于`cd.go`中，它这样做，容差为$10^{-12}$；在这100个权重中的每一个上，其结果满足@eq:rgl-kkt，误差在$10^{-8}$以内。

::: check chk:rgl-coordinate
1. 当列已标准化时，$b = 0$且$\lambda = 0.1$，一个满足$x_j^{\mathsf T} y / n = 0.3$的列，其第一次更新是什么？
2. 为什么该更新会将$a_j b_j$加到$x_j^{\mathsf T} r / n$上？
3. 为什么暖启动对权重的细网格比对粗网格帮助更大？
:::
