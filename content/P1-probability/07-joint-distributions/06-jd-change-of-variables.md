---
title: 二元函数与贝特朗悖论
---

飞镖落在点$(X, Y)$，其中$X$和$Y$是相互独立的标准正态变量，如@fig:jd-joint-density-surface所示。点的距离$R = \sqrt{X^2 + Y^2}$和角度$\Theta$是两个新的随机变量，是$(X, Y)$的函数。本节求它们的联合分布。对于单个变量，@thm:density-transform给出了$g(X)$在单调$g$下的密度，其中的因子为逆映射$h$的$|h'|$。在平面上，这个因子是一个行列式。然后我们回到伯特兰弦的问题。

## 平面中的变量替换 {#sec:jd-plane-link link=N2}

这部分使用N2第11章中二重积分的变量替换。后面在P1中，只有@sec:sim-normal的Box-Muller变换会用到它。

设$D$和$E$为平面上的开集，设$T : D \to E$为双射，其逆映射为$S : E \to D$。记$S(u, v) = (x(u, v), y(u, v))$，并假设$T$和$S$有连续的偏导数。$S$的雅可比式是行列式
$$ J_S(u, v) = \frac{\partial x}{\partial u} \frac{\partial y}{\partial v} - \frac{\partial x}{\partial v} \frac{\partial y}{\partial u} . $$
在一点附近，$S$近似于一个线性映射，它把边长分别为$du$和$dv$的小矩形映射为面积近似为$|J_S(u, v)| \, du \, dv$的平行四边形。

::: theorem thm:jd-change-of-variables (平面上的变量替换)
设$(X, Y)$有联合密度$f$，在$D$之外为0，并设$T$、$S$如上。则$(U, V) = T(X, Y)$有联合密度
$$ g(u, v) = f\big(S(u, v)\big) \, |J_S(u, v)| \quad \text{for } (u, v) \in E , \qquad g = 0 \text{ outside } E . $$
:::

::: proof
N2，第11章证明了区域上的变量替换公式 $\iint_{S(B)} f(x, y) \, dx \, dy = \iint_B f(S(u, v)) \, |J_S(u, v)| \, du \, dv$，其中 $B \subseteq E$。当 $B$ 为矩形时，$\{(U, V) \in B\} = \{(X, Y) \in S(B)\}$，所以
$$ \mathbb{P}\big((U, V) \in B\big) = \iint_{S(B)} f = \iint_B g , $$
这就是$g$的@def:joint-density。
:::

::: lean thm:jd-change-of-variables
:::

线性映射只需单变量微积分。考虑剪切$U = X + cY$、$V = Y$，其逆映射为$S(u, v) = (u - cv, v)$、$J_S = 1$。将$x = s - cy$代入内层积分，对固定的$y$：
$$ \mathbb{P}(U \le u, V \le v) = \int_{-\infty}^{v} \int_{-\infty}^{u - cy} f(x, y) \, dx \, dy = \int_{-\infty}^{v} \int_{-\infty}^{u} f(s - cy, y) \, ds \, dy . $$
所以$(U, V)$的联合密度为$f(u - cv, v)$，正如定理所述。尺度变换以及交换$X$和$Y$也以同样的方式进行。每个可逆$2 \times 2$矩阵都是这类初等变换（A1）的乘积，而因子$|J|$的乘积方式与行列式相同。

在极坐标中，设$D$为去掉半直线$\{(x, 0) : x \ge 0\}$的平面，并设$E = (0, \infty) \times (0, 2\pi)$，其中$S(r, \theta) = (r \cos\theta, r \sin\theta)$。则
$$ J_S(r, \theta) = \cos\theta \cdot r \cos\theta - (-r \sin\theta) \cdot \sin\theta = r . $$
这里，该因子可以用初等几何来检验。集合$\{r_1 < r \le r_2, \ \theta_1 < \theta \le \theta_2\}$是圆环的一部分，面积为$\frac12 (\theta_2 - \theta_1)(r_2^2 - r_1^2) = \int_{\theta_1}^{\theta_2} \int_{r_1}^{r_2} r \, dr \, d\theta$。被去掉的半直线是一条直线，因此其概率为0。

::: example ex:jd-polar-normal (一个实例：在极坐标中的飞镖问题)
设$X$和$Y$相互独立且服从标准正态分布，联合密度为$f(x, y) = \frac{1}{2\pi} e^{-(x^2 + y^2)/2}$。设$(R, \Theta)$为$(X, Y)$的极坐标。由@thm:jd-change-of-variables，
$$ g(r, \theta) = \frac{1}{2\pi} e^{-r^2/2} \cdot r = \frac{1}{2\pi} \cdot r e^{-r^2/2} , \qquad r > 0 , \ 0 < \theta < 2\pi . $$
密度可以分解，因此由@thm:independence-product-density可知，$R$和$\Theta$相互独立，$\Theta$在$(0, 2\pi)$上服从均匀分布，且$R$的密度为$r e^{-r^2/2}$。飞镖落在距离$r$以内的概率为
$$ \mathbb{P}(R \le r) = \int_0^r s e^{-s^2/2} \, ds = 1 - e^{-r^2/2} . $$
当$r = 1$时，这个概率是$0.39$；当$r = 2$时，是$0.86$。另外，$\mathbb{P}(R^2 > t) = e^{-t/2}$，所以$R^2 = X^2 + Y^2$具有速率为$\frac12$的指数分布。
:::

这个例子也可以反过来使用。1958年，乔治·博克斯和梅文·穆勒利用它从均匀分布的随机数生成正态分布的随机数@boxmuller1958。设$U_1$和$U_2$是相互独立且在$(0, 1)$上服从均匀分布的随机变量，定义$R = \sqrt{-2 \log U_1}$和$\Theta = 2\pi U_2$。则$\mathbb{P}(R > r) = \mathbb{P}(U_1 < e^{-r^2/2}) = e^{-r^2/2}$，因此$R$的密度为$r e^{-r^2/2}$，而$\Theta$在$(0, 2\pi)$上服从均匀分布。根据该例，$X = R \cos\Theta$和$Y = R \sin\Theta$是两个相互独立的标准正态随机变量。@fig:jd-polar-normal展示了这样的数对。第13章使用这种方法进行模拟。

::: figure fig:jd-polar-normal {fig=p1-polar-normal width=1}
两个相互独立的标准正态变量的极坐标形式。（a）用Box和Muller方法生成400个数对，其中画出了圆$r = 1$和$r = 2$，以及一个点的极坐标。角度服从均匀分布，所以数据云在各个方向上看起来都一样。（b）400个距离$R$的直方图，密度为$r e^{-r^2/2}$。
:::

## 伯特兰悖论

现在回到@fig:jd-bertrand-chords中的弦。设圆为单位圆。到圆心距离为$d \in [0, 1)$的弦，其长度为$2\sqrt{1 - d^2}$，因为弦的一半、距离$d$和一条半径构成直角三角形。内接等边三角形的边长为$\sqrt3$，且$2\sqrt{1 - d^2} > \sqrt3$当且仅当$d < \frac12$。因此，在每种模型中，都需要求弦到圆心的距离小于$\frac12$的概率。

1. 两个端点。设端点的角度为$A$和$B$，二者在$[0, 2\pi)$上独立且均匀分布。从$A$到$B$的角度$\Delta$，在$[0, 2\pi)$中按逆时针方向计量，也服从均匀分布：对每个固定的$A$值，它都服从均匀分布，并且$A$与$B$相互独立。弦的长度为$2 \sin(\Delta / 2)$。该长度大于$\sqrt3$当且仅当$\Delta / 2 \in (\frac{\pi}{3}, \frac{2\pi}{3})$，对$\Delta$来说，这是一个长度为$\frac{2\pi}{3}$的区间。概率为$\frac13$。
2. 一个半径上的距离。选定一个均匀方向，在该方向的半径上取一个在$[0, 1]$上均匀的长度$d$；作过该点且垂直于半径的弦。然后$\mathbb{P}(d < \frac12) = \frac12$。
3. 中点。在圆盘内均匀地选取一点$M$，并取以$M$为中点的弦。这条弦到圆心的距离是$|M|$，而$|M| < \frac12$意味着$M$位于半径为$\frac12$的圆盘内。概率是面积之比，即$\frac{\pi/4}{\pi} = \frac14$。

代码包`examples/P1/bertrand`用三种方法画弦。以下是第二种方法：

```go file=examples/P1/bertrand/bertrand.go region=radius
d := r.Float64() // the distance of the chord from the centre
return 2 * math.Sqrt(1-d*d)
```

每种模型有$10^6$条弦，长弦的比例及平均长度为：

| 模型 | 长弦比例 | 精确值 | 平均长度 | 精确值 |
|---|---|---|---|---|
| 两个端点 | 0.3336 | $\frac13$ | 1.2730 | $4/\pi \approx 1.2732$ |
| 半径上的距离 | 0.4991 | $\frac12$ | 1.5699 | $\pi/2 \approx 1.5708$ |
| 盘中点 | 0.2500 | $\frac14$ | 1.3333 | $\frac43$ |

每个比例与其精确值的差都在两个标准差以内，即不超过$\sqrt{p(1 - p)/10^6} \le 0.0005$；这与@ex:jd-sample-mean对独立指示变量均值所做的预测相符。精确的平均长度由@thm:lotus得到。

哪个模型是正确的？伯特兰认为，没有一个。1973年，埃德温·杰恩斯研究了把长稻草随机扔到地板上的圆圈上的实验@jaynes1973。当圆圈稍有移动或缩放时，答案不应改变。只有第二个模型具有这个性质，他的投掷结果约为$\frac12$。

::: pitfall pit:jd-uniform-depends-on-coordinates (坐标中均匀的含义是什么？)
“均匀”仅针对某一组坐标系才有意义。具有极坐标$R$在$(0, 1)$上均匀、且$\Theta$在$(0, 2\pi)$上均匀的点，并非在圆盘内均匀分布。这类点的一半位于半径为$\frac12$的圆盘内，而该圆盘仅占总面积的四分之一。伯特兰的第二和第三模型在此方面有所不同：第二模型中弦的距离是均匀的，第三模型中弦所占面积是均匀的。
:::

::: check chk:jd-change-of-variables
1. 一点$(X, Y)$在单位圆盘内是均匀分布的。求$\mathbb{P}(R \le r)$在$R = \sqrt{X^2 + Y^2}$下的值以及$R$的密度。
2. 对于正态飞镖问题，设$X$和$Y$相互独立且服从标准正态分布，求$\mathbb{P}(X^2 + Y^2 > 4)$和$\mathbb{P}(Y > 0, \ X^2 + Y^2 \le 1)$。
3. 在两个端点模型中，求弦长大于半径的概率。
:::
