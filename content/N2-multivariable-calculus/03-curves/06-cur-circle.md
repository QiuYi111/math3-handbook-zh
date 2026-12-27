---
title: 圆的长度
---

N1 用幂级数定义了正弦和余弦（@def:sin，@def:cos），并用余弦的第一个正零点定义数 $\pi$（@def:pi）。中学里，$\pi$是圆的周长与直径之比，而用弧度表示的角是弧长。N1 曾承诺这两种说法一致。现在有了弧长，我们可以证明这一点。

::: proposition prop:circle-arc-length (单位圆上的弧长)
对于 $0 \le \theta \le 2\pi$，单位圆上从 $(1, 0)$ 到 $(\cos\theta, \sin\theta)$ 的弧 $\mathbf{c}(t) = (\cos t, \sin t)$、$0 \le t \le \theta$ 的长度为 $\theta$。特别地，单位圆的周长为 $2\pi$。
:::

::: proof
由@thm:sin-cos-derivatives知速度为$\mathbf{c}'(t) = (-\sin t, \cos t)$，由@prop:sin-sq-add-cos-sq知其模为$\sqrt{\sin^2 t + \cos^2 t} = 1$。该曲线属于$C^1$类，所以@thm:arc-length-integral给出长度$\int_0^\theta 1 \, dt = \theta$。由@prop:elem-circle知映射$t \mapsto \mathbf{c}(t)$在$[0, 2\pi)$上与单位圆的每个点恰好对应一次。因此当$\theta = 2\pi$时，曲线绕圆一周，其长度$2\pi$就是周长。
:::

::: lean prop:circle-arc-length
:::

所以曲线$(\cos t, \sin t)$已经是单位速度：参数$t$就是从$(1, 0)$量起的弧长。数$t$是@prop:elem-circle对应的弧度角，即中学意义下的角，也就是它在单位圆上所截弧的长度，如图@fig:cur-circle-arc(a)所示。半径为$r$的圆$(r\cos t, r\sin t)$速度为$r$，所以角度$\theta$所对的弧长为$r\theta$，其周长为$2\pi r$。每个圆的周长与直径之比都是$\pi$。

A1 中两个向量之间的夹角（@def:angle）也是一个长度。若$\mathbf{u}$和$\mathbf{v}$是平面中的单位向量，夹角为$\theta \in [0, \pi]$，则旋转把一个向量$\mathbf{u}$映到$(1, 0)$，把另一个$\mathbf{v}$映到$(\cos\theta, \pm\sin\theta)$。因此，单位圆上从$\mathbf{u}$到$\mathbf{v}$的较短弧长度为$\theta$。

::: figure fig:cur-circle-arc {fig=n2-circle-arc width=0.9}
(a) 单位圆上从$(1, 0)$到$(\cos 2, \sin 2)$的弧长为 2，即终点对应的参数，其中内接多边形有 4 条边。(b) 单位圆的内接正六边形和内接正十二边形，周长分别为 6 和约 6.21。内接正$n$边形的周长逐渐增大，趋于$2\pi \approx 6.28$。
:::

## 圆中的多边形

用多边形定义弧长，就得到了阿基米德的方法。内接于单位圆的正$n$边形顶点为$\mathbf{c}(2\pi k/n)$，$k = 0, \dots, n$。每条边所对的圆心角为$2\pi/n$，所以边长为
$$ \lVert \mathbf{c}(2\pi/n) - \mathbf{c}(0) \rVert = \sqrt{(1 - \cos(2\pi/n))^2 + \sin^2(2\pi/n)} = \sqrt{2 - 2\cos(2\pi/n)} = 2\sin(\pi/n) . $$
所以周长是 $p_n = 2n\sin(\pi/n)$。根据弧长的定义，$p_n \le 2\pi$；再由@thm:arc-length-integral的证明，当网格 $2\pi/n$趋于 0 时，$p_n$趋于 $2\pi$。N1 从$\sin x < x$和$\sin x / x \to 1$得到了同样的两个事实。

阿基米德还使用了外切圆的多边形，其周长为$2n\tan(\pi/n)$，N1 证明了$n\sin(\pi/n) < \pi < n\tan(\pi/n)$（@prop:elem-sin-x-tan）。下表给出阿基米德所用的$n$边形（从六边形到 96 边形）对$\pi$的两个界。

| $n$ | $n\sin(\pi/n)$ | $n\tan(\pi/n)$ |
| --- | --- | --- |
| 6 | 3.0000 | 3.4641 |
| 12 | 3.1058 | 3.2154 |
| 24 | 3.1326 | 3.1597 |
| 48 | 3.1394 | 3.1461 |
| 96 | 3.1410 | 3.1427 |

利用 96 边形，阿基米德得到 $3\tfrac{10}{71} < \pi < 3\tfrac{1}{7}$，即 $3.1408 < \pi < 3.1429$。$n$每加倍一次，误差约缩小到原来的 1/4，这和@alg:arc-length的多边形误差一样。

::: check chk:cur-circle
1. 从$(3, 0)$到$(0, 3)$，半径为3的圆上逆时针方向的弧长是多少？
2. 单位圆的内接正方形周长为$p_4$。计算$p_4$，并与$2\pi$比较。
:::
