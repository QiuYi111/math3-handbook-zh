---
title: 辛积分器
---

哈密顿系统的流是一族标准映射。计算机方法用更简单的映射替换短时间$h$内的流。下面我们构造步本身是标准映射的方法。

## 两种方法

我们处理可分离的函数$H(q, p) = T(p) + U(q)$。那么哈密顿方程是$q' = \nabla T(p)$和$p' = -\nabla U(q)$。这两部分分别是@ex:cano-shears的漂移和脉冲，每一部分的流都有简单的公式。

::: definition def:cano-symplectic-euler (辛欧拉方法)
**辛欧拉方法**取步长$h > 0$时，一步为$(q, p) \mapsto (q_+, p_+)$，其中
$$ p_+ = p - h\nabla U(q) , \qquad q_+ = q + h\nabla T(p_+) . $$ {#eq:cano-symplectic-euler}
:::

::: lean def:cano-symplectic-euler
:::

与欧拉方法（@alg:euler-method）唯一的区别是，第二个公式用新的动量。还有第二个版本，先改变$q$，再在脉冲步骤中用新的位置。本章中的数值属于@eq:cano-symplectic-euler。

::: definition def:cano-stormer-verlet (施特默-韦尔莱方法)
**施特默-韦尔莱方法**取步长$h > 0$时，一步为
$$ p_{1/2} = p - \frac{h}{2}\nabla U(q) , \qquad q_+ = q + h\nabla T(p_{1/2}) , \qquad p_+ = p_{1/2} - \frac{h}{2}\nabla U(q_+) . $$ {#eq:cano-verlet}
:::

::: lean def:cano-stormer-verlet
:::

这个方法也叫蛙跳法。如果对哈密顿系统，每一步在步有定义的開集上都是标准映射，那么这种一步法就是**辛积分法**。

::: algorithm alg:cano-symplectic-euler (辛欧拉法的一步计算)
1. 输入：$\nabla T$，$\nabla U$，状态$(q, p)$，步长$h > 0$
2. 将$p$替换为$p - h\nabla U(q)$
3. 将$q$替换为$q + h\nabla T(p)$
4. 返回$(q, p)$
:::

```go file=examples/C8/symplectic/symplectic.go region=euler
n := len(z) / 2
w := append([]float64(nil), z...)
q, p := w[:n], w[n:]
for i, g := range gradU(q) {
    p[i] -= h * g
}
for i, v := range gradT(p) {
    q[i] += h * v
}
return w
```

::: algorithm alg:cano-stormer-verlet (施特默-韦尔莱方法的一步)
1. 输入：$\nabla T$，$\nabla U$，状态$(q, p)$，步长$h > 0$
2. 将$p$替换为$p - \frac{h}{2}\nabla U(q)$
3. 将$q$替换为$q + h\nabla T(p)$
4. 将$p$替换为$p - \frac{h}{2}\nabla U(q)$
5. 返回$(q, p)$
:::

```go file=examples/C8/symplectic/symplectic.go region=verlet
n := len(z) / 2
w := append([]float64(nil), z...)
q, p := w[:n], w[n:]
for i, g := range gradU(q) {
    p[i] -= h / 2 * g
}
for i, v := range gradT(p) {
    q[i] += h * v
}
for i, g := range gradU(q) {
    p[i] -= h / 2 * g
}
return w
```

最后一个算法里出现两次$U$的梯度，但第二个就是下一步的第一个。所以长时间运行每一步只需算一个新梯度。

::: proposition prop:cano-euler-canonical (辛欧拉法是标准的)
设$U$在开集$W \subseteq \mathbb{R}^n$上光滑，$T$在$\mathbb{R}^n$上光滑。对每个$h$，映射@eq:cano-symplectic-euler是从$W \times \mathbb{R}^n$到$\mathbb{R}^{2n}$的某个开子集上的标准微分同胚。
:::

::: lean prop:cano-euler-canonical
:::

你将在@exr:cano-euler-canonical中证明这一点。

::: proposition prop:cano-verlet-canonical (施特默-韦尔莱法是标准的)
设$U$和$T$同前，令$S_h$为一步@eq:cano-verlet，定义在所有满足$q_+ \in W$的$(q, p) \in W \times \mathbb{R}^n$构成的開集上。那么$S_h$是到其像上的标准微分同胚，其逆是$S_{-h}$，即用$-h$代替$h$的同一公式。
:::

::: lean prop:cano-verlet-canonical
:::

你将在@exr:cano-verlet-composition中证明这一点。比较$n = 1$时的显式欧拉一步$(q + hT'(p), p - hU'(q))$。它的导数的行列式是$1 + h^2T''(p)U''(q)$。对单摆，这是$1 + h^2\cos q$，不等于$1$。在稳定平衡点附近，每一步都使面积变大。

## 单摆的长时间行为

::: example ex:cano-pendulum-energy (单摆的四种方法)
设$H = \frac12p^2 - \cos q$，起点为$q(0) = 1$，$p(0) = 0$。表中给出到时刻$t$为止各步中$\lvert H(q_k, p_k) - H(q_0, p_0) \rvert$的最大值。RK4 是经典的龙格-库塔方法，见@alg:foe-rk4。

| 方法 | $h$ | 直到 $t = 10$ | 直到 $t = 10^4$ |
| --- | --- | --- | --- |
| 显式欧拉法 | $0.1$ | $0.540$ | 大于 $100$ |
| 显式欧拉法 | $0.2$ | $1.32$ | 大于 $100$ |
| 辛欧拉法 | $0.1$ | $0.0226$ | $0.0226$ |
| 辛欧拉法 | $0.2$ | $0.0473$ | $0.0473$ |
| 施特默-韦尔莱法 | $0.1$ | $0.00106$ | $0.00106$ |
| 施特默-韦尔莱法 | $0.2$ | $0.00424$ | $0.00425$ |
| RK4 | $0.1$ | $5.27 \cdot 10^{-7}$ | $4.58 \cdot 10^{-4}$ |
| RK4 | $0.2$ | $1.54 \cdot 10^{-5}$ | $1.44 \cdot 10^{-2}$ |
:::

@fig:cano-energy-error展示了误差的增长情况，它有三点启示。

- 显式欧拉法会增加能量。采用$h = 0.2$时，计算所得能量在$t = 14.6$之后大于$1$。从这时起，计算出的单摆会绕过头顶，而真实的单摆永远不会这样。
- 龙克4法在初期精度最高。但其能量误差随$t$成比例增长。到末尾时，$h = 0.2$的能量误差大于斯托默-弗雷特法。
- 对于两种辛方法，误差在$t = 10^4$处与几次摆动之后相同。步长减半时，辛欧拉法的误差约为一半，斯托默-弗莱特法的误差约为四分之一。

::: figure fig:cano-energy-error {fig=c8-cano-energy-error width=1.0}
从初始时刻到$t$期间，单摆初始条件为$q(0) = 1$、$p(0) = 0$、$h = 0.2$时的最大能量误差（对数坐标）。RK4法的误差沿斜率为$1$的直线增大。两种辛方法的误差在$t = 10^4$之前保持平稳。
:::

误差在$t = 10^4$之前保持平稳，这只是一个观察结果。仅凭辛性质本身并不能证明这一点。@sec:cano-link-c1说明了目前已知的内容。计算出的能量也并非恒定：它在每次摆动中会上下波动。“辛”指保持$\omega$，而不是保持$H$。

@fig:cano-verlet-phase比较整个轨道。斯托默-弗雷特法的点靠近闭合曲线。显式欧拉法的点向外移动并穿越分界线。

::: figure fig:cano-verlet-phase {fig=c8-cano-verlet-phase width=1.0}
具有$h = 0.2$的单摆。虚线为分界线。（a）斯托默-弗雷特法，从$q = 0.5, 1, 1.5, 2, 2.5$出发，进行200步，采用$p = 0$。点位于闭合曲线附近。（b）显式欧拉法，从$q = 1$出发，进行100步，采用$p = 0$。点向外螺旋扩散，计算出的单摆越过顶部。
:::

## 一颗行星历经千个周期

::: example ex:cano-kepler-verlet (运行的开普勒轨道)
我们取轨道@ex:nwtn-running-elements，并结合$m = k = 1$、$\mathbf{q}(0) = (1, 0)$和$\mathbf{p}(0) = (0, 1.2)$。它具有$E = -0.28$，偏心率$0.44$和周期$14.9933$。我们通过斯托默-弗雷特方法计算$1000$个周期。

| 一个周期内的步骤 | 最大能量误差 | 轴的转向 | 经过 $10$ 个周期后的距离 | 经过 $1000$ 个周期后的距离 |
| --- | --- | --- | --- | --- |
| $200$ | $4.45 \cdot 10^{-4}$ | $-3.09$ | $0.443$ | $1.59$ |
| $400$ | $1.11 \cdot 10^{-4}$ | $-0.774$ | $0.111$ | $3.20$ |

能量误差在第一个周期内达到最大，之后不再增长。除舍入误差外，角动量保持不变。原因很简单：一次“踢”使$\mathbf{p}$改变$\mathbf{q}$的某个倍数，一次“漂移”使$\mathbf{q}$改变$\mathbf{p}$的某个倍数。这两种变化都不影响$\mathbf{q} \times \mathbf{p}$。
:::

但计算出的行星并不在真实行星所在的位置。在这个例子中，椭圆的轴顺时针转过表中给出的角度（以弧度计）。龙格-楞次向量没有被保持。轨道上的位置也是错的：最后两列给出计算点与精确点之间的欧几里得距离。经过$1000$个周期后，对两种步长，这个距离都达到轨道的大小。所以辛方法能在长时间内保持运动的形状，却不能给出正确的位置。@fig:cano-kepler-verlet同时展示了这两点。

::: figure fig:cano-kepler-verlet {fig=c8-cano-kepler-verlet width=1.0}
用斯托默-弗雷特法计算开普勒轨道，每周期$200$步。(a) 精确椭圆（虚线）以及第$1$$250$和$500$个周期的计算结果。椭圆轴向顺时针转动。(b) $1000$个周期中每周期的最大能量误差。它始终低于$4.5 \cdot 10^{-4}$。
:::

::: pitfall pit:cano-variable-step (改变步长)
在中心附近用小步长、在远处用大步长，这很诱人。如果$h$依赖于状态，则步长映射为$z \mapsto S_{h(z)}(z)$。这个映射一般不是辛的，长时间的良好表现可能会丢失。正因如此，@alg:cano-stormer-verlet才要求$h$固定不变。
:::

::: check chk:cano-integrators
1. 把$H = \frac12(q^2 + p^2)$的辛欧拉法单步写成矩阵，并检验它的行列式。
2. 证明这一步恰好保持函数$p^2 - hqp + q^2$不变。
3. 当$h > 0$取何值时，该函数的等值线是椭圆？当$h$更大时，点会发生什么？
:::
