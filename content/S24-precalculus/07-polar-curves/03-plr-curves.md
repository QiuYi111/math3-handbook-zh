---
title: 圆、螺旋线和心形
---

函数图像$y = f(x)$为每一个$x$给出一个高度。极坐标方程$r = f(\theta)$为每一个方向给出一个距离，并画出难以用$x$和$y$描述的曲线。

## 极坐标曲线

::: definition def:plr-curve (极坐标曲线)
设$f$是定义在实数集$D$上的函数。**极坐标曲线**$r = f(\theta)$是满足$\big(f(\theta), \theta\big)$且$\theta$属于$D$的所有点组成的集合。
:::

所以，当点的某一个名称满足方程时，该点就在曲线上，如@sec:plr-negative-radius所述。根据@prop:plr-convert，名为$\big(f(\theta), \theta\big)$的点是
$$ x = f(\theta)\cos\theta, \qquad y = f(\theta)\sin\theta. $$
极坐标曲线在@def:pmc-curve的意义上也是一种参数曲线，其参数是角度$\theta$，并且具有方向：即$\theta$增大时的方向。

要绘制极坐标曲线，先列出$\theta$和$r$的表格，再沿每条射线标出对应的点。$r$为负的行，点在相反射线上。

::: example ex:plr-limacon (一条带有内环的曲线)
绘制$r = 1 + 2\cos\theta$的图像，其中$0 \le \theta \le 2\pi$。数据如下：
$$ \begin{array}{c|cccccccccc} \theta & 0 & \frac{\pi}{3} & \frac{\pi}{2} & \frac{2\pi}{3} & \frac{5\pi}{6} & \pi & \frac{7\pi}{6} & \frac{4\pi}{3} & \frac{3\pi}{2} & \frac{5\pi}{3} \\ \hline r & 3 & 2 & 1 & 0 & -0.73 & -1 & -0.73 & 0 & 1 & 2 \end{array} $$
当$\frac{2\pi}{3} < \theta < \frac{4\pi}{3}$时，半径为负，所以这些点在相反射线上，朝向右侧。当$\theta = \pi$时，名称$(-1, \pi)$对应的直角坐标点是$(1, 0)$。因此，当$\theta$经过左半部分的各个方向时，点在右侧画出一个位于外侧大环内部的小环。@fig:plr-limacon展示了这条曲线，它叫做蚶线（limaçon），这个名称来自法语中“蜗牛”一词。
:::

::: figure fig:plr-limacon {fig=s24-plr-limacon width=0.45}
蚶线$r = 1 + 2\cos\theta$。外环来自$r \ge 0$。内环（颜色较深）来自$\frac{2\pi}{3} < \theta < \frac{4\pi}{3}$，此时$r < 0$：表中的点$(-1, \pi)$位于$(1, 0)$，在极点右侧。
:::

::: pitfall pit:plr-skip-negative (不要丢弃负数行)
一个常见错误是把行$(-1, \pi)$画在$\pi$所对应的射线上距离 1 的位置，或者干脆不画它。无论哪种做法，@fig:plr-limacon的内环都会丢失，或者画在错误的一侧。$r$为负时，点总是穿过极点，到达相反的射线。
:::

## 圆与直线

最简单的极坐标曲线，是方程中含常数的曲线。曲线$r = a$是以$O$为圆心、半径为$|a|$的圆；曲线$\theta = \alpha$是经过$O$、与极轴成角$\alpha$的直线，如图@sec:plr-negative-radius所示。由@prop:plr-circle-pole可知，$r = 2a\cos\theta$和$r = 2b\sin\theta$都是经过极点的圆。不经过极点的直线也有方程。

::: proposition prop:plr-line (极坐标形式的直线)
设$\ell$是不经过$O$的直线，$N$是从$O$向$\ell$所作垂线的垂足，其极坐标为$(d, \alpha)$，$d > 0$。则$\ell$是曲线
$$ r\cos(\theta - \alpha) = d. $$
:::

::: proof
设$\mathbf{u} = (\cos\alpha, \sin\alpha)$，于是$N = d\,\mathbf{u}$。点$P$在$\ell$上，当且仅当$P = N$，或者向量$\overrightarrow{NP}$垂直于$\overrightarrow{ON}$。由@cor:dot-perpendicular可知，这意味着$(P - N) \cdot \mathbf{u} = 0$，即$P \cdot \mathbf{u} = N \cdot \mathbf{u} = d$。当$P = (x, y)$时，上式成为$x\cos\alpha + y\sin\alpha = d$。对$P$的任意名称$(r, \theta)$，
$$ x\cos\alpha + y\sin\alpha = r(\cos\theta\cos\alpha + \sin\theta\sin\alpha) = r\cos(\theta - \alpha), $$
由加法公式可知，$P$位于$\ell$当且仅当其名称满足$r\cos(\theta - \alpha) = d$。
:::

当$\alpha = 0$时，直线为$x = d$，其方程为$r\cos\theta = d$，或$r = \frac{d}{\cos\theta}$。当$\theta$接近$\frac{\pi}{2}$时，点沿直线越走越远，$r$无界增大。@fig:plr-circles-lines展示了这些圆和一条直线。

::: figure fig:plr-circles-lines {fig=s24-plr-circles-lines width=0.8}
(a) 以极点为圆心、方程为$r = 2$的圆，以及经过极点的圆$r = 2\cos\theta$和圆$r = 2\sin\theta$。 (b) 直线$r\cos\left(\theta - \frac{\pi}{3}\right) = 2$。从$O$向该直线所作垂线的垂足$N$的极坐标为$\left(2, \frac{\pi}{3}\right)$，直线上的每一点$P$都满足$r\cos\left(\theta - \frac{\pi}{3}\right) = ON = 2$。
:::

## 旋转曲线

把方程中的$\theta$换成$\theta - \beta$，就会使曲线旋转。

::: proposition prop:plr-turn (旋转极坐标曲线)
曲线$r = f(\theta - \beta)$是曲线$r = f(\theta)$绕极点旋转角度$\beta$所得的曲线。
:::

::: proof
绕$O$旋转$\beta$，到$O$的距离不变，方向角增加$\beta$，所以把名为$(s, \varphi)$的点变成名为$(s, \varphi + \beta)$的点。由@def:plr-negative可知，这对$s < 0$也成立。曲线$r = f(\theta)$由名为$\big(f(\varphi), \varphi\big)$的点的集合构成。这些点的像名为$\big(f(\varphi), \varphi + \beta\big)$。令$\theta = \varphi + \beta$：这些就是名为$\big(f(\theta - \beta), \theta\big)$的点，它们构成曲线$r = f(\theta - \beta)$。
:::

例如，$\sin\theta = \cos\left(\theta - \frac{\pi}{2}\right)$，所以圆$r = 2\sin\theta$是圆$r = 2\cos\theta$旋转四分之一圈得到的，如图@fig:plr-circles-lines所示。

## 阿基米德螺线

::: definition def:plr-spiral (阿基米德螺线)
设$a > 0$。**阿基米德螺线**是极坐标曲线$r = a\theta$，其中$\theta \ge 0$。
:::

当$\theta$增大时，点绕极点匀速转动，同时匀速远离极点。阿基米德用这种运动来定义这条曲线。每一圈都均匀分隔，如图@fig:plr-spiral所示。

::: proposition prop:plr-spiral-gaps (相等的间隔)
在从极点出发的每条射线上，阿基米德螺线$r = a\theta$上的点依次出现，相邻两点相距$2\pi a$。
:::

::: proof
取与$0 \le \alpha < 2\pi$成角$\alpha$的射线，并在其上取一点$P \neq O$。$P$的半径为正的名称是$(OP, \alpha + 2\pi k)$。名称$(a\theta, \theta)$的半径为$a\theta$，是正数（其中$\theta > 0$），所以它在这条射线上，当且仅当存在整数$k \ge 0$，使$\theta = \alpha + 2\pi k$。因此，螺线在这条射线上的点到极点的距离为
$$ a\alpha, \quad a\alpha + 2\pi a, \quad a\alpha + 4\pi a, \quad \dots $$
由$O$算起，相邻两点相距$2\pi a$。
:::

::: figure fig:plr-spiral {fig=s24-plr-spiral width=0.45}
阿基米德螺线$r = \frac{\theta}{2\pi}$，其中$0 \le \theta \le 6\pi$。在角度为$\frac{\pi}{4}$的射线上，螺线上的点到极点的距离分别为$\frac{1}{8}$、$1\frac{1}{8}$和$2\frac{1}{8}$，相邻两点相距 1。
:::

::: example ex:plr-record (黑胶唱片的沟槽)
现在可以回答开头提出的问题了。从上方看，极点位于中心，不计镜像，唱片沟槽是一段阿基米德螺线。唱片每分钟转$33\frac{1}{3}$圈，所以 20 分钟内大约转$666.7$圈。在这段时间里，沟槽从外圈 146 毫米移到内圈 60 毫米，所以由@prop:plr-spiral-gaps可知，相邻两圈之间的间距为
$$ 2\pi a = \frac{146 - 60}{666.7} \approx 0.129 \text{ mm}. $$
所以每弧度约$a \approx 0.0205$毫米。每一圈都接近圆，各圈半径从 60 毫米到 146 毫米均匀变化，平均为 103 毫米。因此，沟槽长约$666.7 \cdot 2\pi \cdot 103 \approx 431\,000$毫米，即约 431 米。N1 能精确计算这类长度。
:::

## 心形线

::: definition def:plr-cardioid (心形线)
设$a > 0$。**心形线**是极坐标曲线$r = a(1 + \cos\theta)$。
:::

半径从不为负：它从$2a$（当$\theta = 0$时）降到$a$（当$\theta = \frac{\pi}{2}$时），再降到 0（当$\theta = \pi$时），然后又开始增大。由于$\cos(-\theta) = \cos\theta$，只要$(r, \theta)$在曲线上，点$(r, -\theta)$（即$(r, \theta)$关于$x$轴的对称点）也在曲线上。因此，曲线关于$x$轴对称。它在极点处有一个尖点，形状像心，希腊语中称为 *kardia*，如图@fig:plr-cardioid所示。

你已在@exr:pmc-cardioid中见过这条曲线。半径为 1 的圆绕半径为 1 的固定圆滚动，其边缘上的点$P$从$Q = (1, 0)$出发。你已证明，转过$t$后，点$P$到$Q$的距离为$2(1 - \cos t)$，方向为$t$。因此，把极点移到$Q$后，点$P$的轨迹是极坐标曲线$r = 2(1 - \cos\theta)$。由于$1 - \cos\theta = 1 + \cos(\theta - \pi)$，由@prop:plr-turn可知，这就是心形线$r = 2(1 + \cos\theta)$旋转半圈所得的曲线。

::: figure fig:plr-cardioid {fig=s24-plr-cardioid width=0.85}
(a) 心形线 $r = 1 + \cos\theta$ 及 $\theta = 0, \frac{\pi}{4}, \frac{\pi}{2}, \dots$ 表格中的点。 (b) 半径为 1 的滚动圆绕固定圆滚动，绘制出以极点 $Q = (1, 0)$ 为中心的心形线 $r = 2(1 - \cos\theta)$。点 $P$ 距离 $Q$ 为 $2(1 - \cos t)$，方向为 $t$。
:::

::: check chk:plr-curves
1. 将$r = 4\cos\theta$化为直角坐标形式，并求出圆的中心和半径。
2. 对于螺旋线$r = 3\theta$、$\theta \ge 0$，求其相邻转圈之间的间距，以及它首次穿过正$y$轴的点。
3. 求$r = 2(1 + \cos\theta)$在$\theta = \frac{\pi}{3}$和$\theta = \frac{2\pi}{3}$处的直角坐标。
4. 直线$r\cos\left(\theta - \frac{\pi}{4}\right) = 2$上离极点最近的是哪一点？将该直线写成直角坐标形式。
:::
