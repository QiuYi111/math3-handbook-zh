---
title: 轨道上的时间
---

@thm:nwtn-kepler-orbit给出了轨道的形状，但没有给出时间。求给定时刻的位置还需要一个角度和一个方程，该方程用牛顿法求解[@goldsteinpoolesafko2002, 第3章]。

## 偏近点角

取椭圆轨道，满足$M > 0$，半长轴为$a$，偏心率为$0 \le e < 1$，且$b = a\sqrt{1 - e^2}$。旋转坐标轴，使$\mathbf{M}$沿$\mathbf{e}_3$方向，$\mathbf{A}$沿$\mathbf{e}_1$方向。设$t_0$是点到中心距离最近的时刻。若$e = 0$，则$\mathbf{A} = \mathbf{0}$；任取$t_0$，将$\mathbf{e}_1$沿$\mathbf{x}(t_0)$方向旋转。由@cor:nwtn-orbit-from-a，最近点为$(a(1 - e), 0)$，最远点为$(-a(1 + e), 0)$，所以轨道为
$$ \frac{(x + ae)^2}{a^2} + \frac{y^2}{b^2} = 1 . $$
其上每一点都可写成$x = a(\cos u - e)$，$y = b\sin u$。在运动过程中，恰有一个连续函数$u(t)$满足这一性质，且$u(t_0) = 0$。它就是偏近点角，$u$属于$C^1$类，如下面的证明所示。

::: proposition prop:nwtn-kepler-equation (开普勒方程)
设 $n = \sqrt{k/(ma^3)}$。则沿运动过程
$$ n(t - t_0) = u - e\sin u , $$ {#eq:nwtn-kepler-equation}
距离是 $r = a(1 - e\cos u)$。周期是 $T = 2\pi/n$。
:::

::: proof
在每个值附近，$u$是$C^1$关于$y = b\sin u$的函数，其中$\cos u \ne 0$，以及关于$x = a(\cos u - e)$的函数，其中$\sin u \ne 0$。因此，$u$是$C^1$关于$t$的函数。距离是
$$ r^2 = a^2(\cos u - e)^2 + a^2(1 - e^2)\sin^2 u = a^2(1 - 2e\cos u + e^2\cos^2 u) = a^2(1 - e\cos u)^2 . $$
$\mathbf{x} \times \mathbf{x}'$的第三个分量是$xy' - yx'$，且$\mathbf{M} = M\mathbf{e}_3$。利用$x' = -a\sin u \, u'$和$y' = b\cos u \, u'$，
$$ \frac{M}{m} = xy' - yx' = ab\bigl((\cos u - e)\cos u + \sin^2 u\bigr) u' = ab(1 - e\cos u) \, u' . $$
由@thm:nwtn-kepler-orbit，$M^2/(mk) = p = a(1 - e^2) = b^2/a$，所以$M/m = b\sqrt{k/(ma)}$，并且
$$ (1 - e\cos u) \, u' = \sqrt{\frac{k}{ma^3}} = n . $$
从$t_0$到$t$积分，利用$u(t_0) = 0$。由此得@eq:nwtn-kepler-equation。当$u$增加$2\pi$时，点沿椭圆绕行一周，$t$增加$2\pi/n$。
:::

::: lean prop:nwtn-kepler-equation
:::

公式$T = 2\pi/n = 2\pi\sqrt{ma^3/k}$是开普勒第三定律的第二个证明，见@prop:nwtn-third-law。数$n$是平均运动。角$\ell = n(t - t_0)$即平近点角，随时间均匀增长。**开普勒方程**$u - e\sin u = \ell$把时间转化为偏近点角，再由$u$得到点$(a(\cos u - e), b\sin u)$。

## 每个时刻一个解

::: proposition prop:nwtn-kepler-unique (开普勒方程有唯一解)
设 $0 \le e < 1$。对每个 $\ell \in \mathbb{R}$，方程 $u - e\sin u = \ell$ 恰好有一个解 $u(\ell)$。若 $0 \le \ell \le \pi$，则 $0 \le u(\ell) \le \pi$。此外 $u(-\ell) = -u(\ell)$ 和 $u(\ell + 2\pi) = u(\ell) + 2\pi$。
:::

::: proof
设$g(u) = u - e\sin u$。则$g'(u) = 1 - e\cos u \ge 1 - e > 0$，所以$g$严格递增，至多有一个点满足$g(u) = \ell$。又$g(u) \ge u - e$且$g(u) \le u + e$，所以当$u \to \pm\infty$时$g(u) \to \pm\infty$，由介值定理，$g$必取到值$\ell$。若$0 \le \ell \le \pi$，则$g(0) = 0 \le \ell$且$g(\pi) = \pi \ge \ell$，所以解在$[0, \pi]$中。最后$g(-u) = -g(u)$且$g(u + 2\pi) = g(u) + 2\pi$，由唯一性得最后两个结论。
:::

::: lean prop:nwtn-kepler-unique
:::

## 牛顿法

函数$f(u) = u - e\sin u - \ell$是递增的，并在$[0, \pi]$上具有$f'' = e\sin u \ge 0$，因此在此区间内是凸的。对于一个凸递增函数，若牛顿法从根的右侧开始迭代，则不会超过根。这提供了一个安全的算法。

::: algorithm alg:nwtn-kepler-equation (开普勒方程的牛顿法解法)
1. 输入：$0 \le e < 1$，$\ell \in \mathbb{R}$
2. 将$j$设为最接近$\ell/(2\pi)$的整数，并令$\ell \leftarrow \ell - 2\pi j$，使得$\lvert\ell\rvert \le \pi$
3. 设$s = 1$，若$\ell < 0$，则设$s = -1$和$\ell \leftarrow -\ell$
4. 设 $u = \pi$
5. 最多重复50次。
6. $\quad$计算$\delta = (u - e\sin u - \ell)/(1 - e\cos u)$，并令$u \leftarrow u - \delta$
7. $\quad$若 $\lvert\delta\rvert \le 10^{-15}(1 + u)$，终止循环
8. 返回 $2\pi j + s u$
:::

第2步和第3步用@prop:nwtn-kepler-unique把$\ell$移到$[0, \pi]$中。第6步的迭代值递减并趋向根$u^*$：对$[0, \pi]$中的$u_i \ge u^*$，有$f(u_i) \ge 0$和$u_{i+1} = u_i - f(u_i)/f'(u_i) \le u_i$。由在$[u^*, u_i]$上的凸性得$0 = f(u^*) \ge f(u_i) + f'(u_i)(u^* - u_i) = f'(u_i)(u^* - u_{i+1})$，所以$u_{i+1} \ge u^*$。有下界的递减数列收敛，其极限$L$满足$L = L - f(L)/f'(L)$，所以$f(L) = 0$且$L = u^*$。在根附近收敛是二次的，因为$f' \ge 1 - e > 0$。包`kepler`中的函数`SolveKepler`执行第2步至第8步。

```go file=examples/C8/kepler/kepler.go region=kepler
k := math.Round(l / (2 * math.Pi))
l -= 2 * math.Pi * k
sign := 1.0
if l < 0 {
    sign, l = -1, -l
}
u := math.Pi
for i := 0; i < 50; i++ {
    du := (u - e*math.Sin(u) - l) / (1 - e*math.Cos(u))
    u -= du
    if math.Abs(du) <= 1e-15*(1+u) {
        break
    }
}
return 2*math.Pi*k + sign*u
```

::: example ex:nwtn-kepler-quarter (运行轨道上的四分之一周期)
在运行轨道上，$e = 0.44$和$n = 2\pi/T = 0.419066$。在$t = T/4$时，平均异常是$\ell = \pi/2$。从$u_0 = \pi$出发的牛顿法给出迭代值
$$ 2.050762, \quad 1.976225, \quad 1.975289, \quad 1.975289 , $$
三步之后误差小于$2 \times 10^{-7}$。循环在第六次迭代时停止，此时$\delta = 0$。该点位于
$$ x = a(\cos u - e) = -1.488487 , \qquad y = b\sin u = 1.474163 , \qquad r = a(1 - e\cos u) = 2.094934 . $$
在周期的四分之一时间内，角度$\theta = 2.361029$已经过$3\pi/4$，因为点在中心附近移动得较快。
:::

由@exr:nwtn-kepler-contraction，不动点迭代$u \leftarrow \ell + e\sin u$是压缩映射，压缩因子为$e$，所以它收敛，但只是线性收敛。在同一例子中，从$u_0 = \ell$出发，依次得到$2.010796$、$1.968887$、$1.976390$、$1.975098$。

::: pitfall pit:nwtn-kepler-start (牛顿法的糟糕初值)
当$e$接近1时，从$u_0 = \ell$开始的牛顿法可能失效。取$e = 0.99$和$\ell = 0.1$，导数$1 - e\cos u_0$为$0.015$，第一步跳到$6.71$，第二步跳到$-55.3$。起点取$u_0 = \pi$时，由@alg:nwtn-kepler-equation经过五步到达根$0.8317$。
:::

::: check chk:nwtn-kepler-equation
1. 对$\ell = \pi$和任意$e$求解开普勒方程。该点在哪里？
2. 对于$e = 0.44$，在$\ell = -\pi/2$时$u$是多少？在$\ell = 5\pi/2$时呢？
3. 证明在时间$t_0 + T/2$时，该点位于轨道的最远位置。
:::
