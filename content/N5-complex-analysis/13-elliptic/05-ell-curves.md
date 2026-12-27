---
title: 椭圆曲线与加法法则
---

微分方程@eq:ell-differential-equation表明，点$(\wp(z), \wp'(z))$位于曲线$y^2 = 4x^3 - g_2 x - g_3$上。本节说明：映射$z \mapsto (\wp(z), \wp'(z))$把环面$\mathbb{C}/\Lambda$与这条曲线等同起来。

## 格的椭圆曲线

::: definition def:ell-elliptic-curve (椭圆曲线)
设$g_2, g_3 \in \mathbb{C}$，满足$g_2^3 - 27 g_3^2 \ne 0$。具有这些不变量的**椭圆曲线**是集合
$$ E = \{ (x, y) \in \mathbb{C}^2 : y^2 = 4x^3 - g_2 x - g_3 \} \cup \{ O \} , $$
其中$O$是额外的一个点，即无穷远点。
:::

::: lean def:ell-elliptic-curve
:::

关于$g_2$和$g_3$的条件说明三次多项式$4x^3 - g_2 x - g_3$有三个不同的根。于是该曲线没有奇点：$y^2 - 4x^3 + g_2 x + g_3$的两个偏导数为$2y$和$-(12 x^2 - g_2)$，它们只会在三次多项式的重根处同时为零。@exr:ell-real-cubics考察了这一条件不成立的曲线。

当$g_2$和$g_3$为实数时，可以画出实点。@fig:ell-cubic展示了两种情况。如果三次多项式有三个实根$e_1 > e_2 > e_3$，则实点形成位于$[e_3, e_2]$上方的卵形和位于$[e_1, \infty)$上方的无界分支。如果只有一个实根，则实点构成一个整体。

::: figure fig:ell-cubic {fig=n5-ell-cubic width=1}
两个椭圆曲线的实点。左图：$y^2 = 4x^3 - 4x$的根为$-1, 0, 1$，其实点构成一个卵形和一支。右图：$y^2 = 4x^3 + 4x$只有一个实根，其实点构成一个整体。两种情况下，曲线都关于$y \mapsto -y$对称。
:::

::: proposition prop:ell-torus-curve (环面是一条曲线) {lean="none: rests on thm:ell-zeros-poles"}
设$E$为对应于$\Lambda$的不变量$g_2, g_3$的椭圆曲线。映射
$$ \Phi(z) = (\wp(z), \wp'(z)) \quad (z \notin \Lambda), \qquad \Phi(0) = O $$ {#eq:ell-phi}
在$\mathbb{C}/\Lambda$上是良定义的，并且是从$\mathbb{C}/\Lambda$到$E$的双射。
:::

::: proof
这个映射是良定义的，因为$\wp$和$\wp'$是椭圆函数；并且由@thm:ell-differential-equation可知，映射值落在$E$上。由@prop:ell-distinct-roots可知，判别式不为$0$。

满射性：设$(x, y) \in E$。函数$\wp - x$的阶为$2$，所以由@thm:ell-zeros-poles可知它有一个零点$z$。由于$\wp$是偶函数，$-z$也是零点。现在$\wp'(z)^2 = 4x^3 - g_2 x - g_3 = y^2$，所以$y = \wp'(z)$或$y = -\wp'(z) = \wp'(-z)$。因此$(x, y) = \Phi(z)$或$(x, y) = \Phi(-z)$。

单射性：只有格点映射到$O$。设$\Phi(z) = \Phi(w)$，其中$z, w \notin \Lambda$。则$z$和$w$是$\wp - \wp(z)$的零点。这个函数的阶为$2$，它的零点是$z$和$-z$，所以$w \equiv z$或$w \equiv -z$。在第二种情形下，$\wp'(z) = \wp'(w) = \wp'(-z) = -\wp'(z)$，所以$\wp'(z) = 0$，并且由@prop:ell-distinct-roots可知$z$是半周期。于是$-z \equiv z$，再次得到$w \equiv z$。
:::

对于满足$\omega_1 > 0$和$\omega_2 \in i\mathbb{R}$的矩形格，@fig:ell-wp-real展示了实点的来源。在实轴上，$\wp$取遍$[e_1, \infty)$中的值，而$\Phi$将圆$\mathbb{R}/\mathbb{Z}\omega_1$映到分支上。在直线$\frac{\omega_2}{2} + \mathbb{R}$上，$\wp$取遍$[e_3, e_2]$中的值，而$\Phi$将这个第二个圆映到卵形上。因此，曲线的两个实部分别是@fig:ell-torus中的两个圆。

## 加法定理

映射$\Phi$把环面上的加法转移到曲线上。下一个定理用$\Phi(z)$和$\Phi(w)$的坐标表示$\Phi(z + w)$的坐标。

::: theorem thm:ell-addition (加法定理) {lean="none: the addition theorem of the Weierstrass function is not in Mathlib; the proof is long"}
设$z, w \in \mathbb{C}$，满足$z, w, z + w \notin \Lambda$，且$\wp(z) \ne \wp(w)$，则
$$ \wp(z + w) = -\wp(z) - \wp(w) + \frac14 \left( \frac{\wp'(z) - \wp'(w)}{\wp(z) - \wp(w)} \right)^2 . $$ {#eq:ell-addition}
:::

::: proof
设$m = \frac{\wp'(z) - \wp'(w)}{\wp(z) - \wp(w)}$和$b = \wp'(z) - m \wp(z)$。直线$y = m x + b$经过$\Phi(z)$和$\Phi(w)$。函数
$$ f(u) = \wp'(u) - m \wp(u) - b $$
是阶为$3$的椭圆函数，在每个格点处有三重极点，没有其他极点。它在$z$和$w$处为零。由@thm:ell-zeros-poles可知，它在一个基本平行四边形内有第三个零点$u$（计重数）。由@thm:ell-abel可知，三个零点之和与三个极点之和同余，而极点之和为$0$。所以$u \equiv -(z + w)$，点$\Phi(-(z + w))$也在这条直线上。

现在对$f$的零点$u$取$x = \wp(u)$。则$(m x + b)^2 = \wp'(u)^2 = 4x^3 - g_2 x - g_3$，所以$x$是
$$ q(x) = 4x^3 - g_2 x - g_3 - (m x + b)^2 = 4x^3 - m^2 x^2 - (g_2 + 2mb) x - g_3 - b^2 . $$
所以$\wp(z)$、$\wp(w)$和$\wp(z + w)$是$q$的根。先假设这三个数互不相同。则它们是$q$的全部根，它们的和是$\frac{m^2}{4}$，即@eq:ell-addition。

为去除这一假设，固定$z$，让$w$变化。@eq:ell-addition的两边是$w$在$\mathbb{C}$上的亚纯函数。除非$w \equiv \pm z$、$w \equiv -2z$、$2w \equiv -z$或$w \equiv 0$，否则这三个数互不相同，因为$\wp(a) = \wp(c)$仅在$a \equiv \pm c$时成立。这些$w$构成一个离散集合。因此，两边在离散集合之外一致，由恒等定理（@thm:cif-identity）可知，它们在两者均有定义的地方都一致。
:::

$w \to z$在@eq:ell-addition中的极限给出了「倍角公式」。公式中的商趋向于$\wp''(z)/\wp'(z)$，所以
$$ \wp(2z) = -2 \wp(z) + \frac14 \left( \frac{\wp''(z)}{\wp'(z)} \right)^2 , $$ {#eq:ell-duplication}
并且以@eq:ell-wp-second为依据，这是关于$\wp(z)$的有理函数。@exr:ell-duplication将其展开写出。

## 曲线上的群律

@thm:ell-addition的证明包含一个几何规则。一条直线上的三个点$\Phi(z_1)$、$\Phi(z_2)$、$\Phi(z_3)$满足$z_1 + z_2 + z_3 \equiv 0$。点$\Phi(-z)$是点$\Phi(z)$关于$x$轴的反射，因为$\wp$是偶函数，而$\wp'$是奇函数。因此，我们通过*弦构造*在$E$上定义加法：要加$P$和$Q$，作过这两点的直线，取它与曲线的第三个交点$R$，再把$R$反射得到$P + Q$。@fig:ell-addition展示了这一构造。

::: figure fig:ell-addition {fig=n5-ell-addition width=0.6}
在曲线$y^2 = 4x^3 - 4x + 4$上的弦构造。过$P$和$Q$的直线与曲线交于第三个点$R$。$R$关于$x$轴的反射是$P + Q$。
:::

有些情况需要特别注意。如果$P = Q$，则这条直线是$P$处的切线。如果$Q$是$P$的反射，则这条直线是竖直的，它的第三个点是$O$，所以$P + Q = O$。点$O$是单位元，$(x, y)$的负点是$(x, -y)$。

由@prop:ell-torus-curve和@thm:ell-addition的证明可知，弦构造满足
$$ \Phi(z + w) = \Phi(z) + \Phi(w) . $$ {#eq:ell-group-law}
所以，弦构造使$E$成为阿贝尔群，而$\Phi$是群的同构。结合律是直接代数证明中的难点。在这里，它来自$\mathbb{C}$中的结合律。@exr:ell-group-law要求在一种情形下给出代数证明。

弦构造的公式只用到域的运算。所以，对于域$K$中的$g_2$和$g_3$，$E$中坐标在$K$内的点构成一个子群。满足$y = 0$的点是三个点$\Phi(\frac{\omega_1}{2})$、$\Phi(\frac{\omega_1 + \omega_2}{2})$、$\Phi(\frac{\omega_2}{2})$，它们在群中的阶为$2$。

::: check chk:ell-curves
在$y^2 = 4x^3 - 4x + 4$的曲线@fig:ell-addition上：(a) 验证$g_2^3 - 27 g_3^2 \ne 0$；(b) 用弦构造把$P = (0, 2)$和$Q = (1, 2)$相加；(c) 求出满足$P \ne O$且$P + P = O$的实坐标点。
:::
