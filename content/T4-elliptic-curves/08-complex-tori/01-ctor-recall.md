---
title: 从N5到算术
---

本节回顾N5中关于格与$\wp$的内容，并说明第二章的弦法则在环面上就是加法。

## 格点及其曲线

格$\Lambda = \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$由两个在$\mathbb{R}$上线性无关的复数生成（@def:ell-lattice）。它的魏尔斯特拉斯函数$\wp(z) = \wp(z; \Lambda)$是@def:ell-wp的和。它是偶函数，以$\Lambda$为周期，并且只在$\Lambda$中的点处有二阶极点。

它的不变量是$g_2(\Lambda) = 60G_4$和$g_3(\Lambda) = 140G_6$，其中$G_k$取自@def:ell-eisenstein。由@eq:ell-differential-equation可得：
$$ \wp'(z)^2 = 4\wp(z)^3 - g_2\wp(z) - g_3 . $$
所以点$(\wp(z), \wp'(z))$位于曲线上
$$ E_\Lambda : \ Y^2 = 4X^3 - g_2X - g_3 , $$ {#eq:ctor-lattice-curve}
@def:ell-elliptic-curve的椭圆曲线，无穷远点为$O$。由@prop:ell-distinct-roots可知，它的判别式$g_2^3 - 27g_3^2$不为$0$。

令$Y = 2y$，就把$E_\Lambda$化为$y^2 = x^3 + ax + b$，其中$a = -g_2/4$、$b = -g_3/4$。它的判别式$-16(4a^3 + 27b^2)$（@def:glaw-discriminant）是$-16(-g_2^3/16 + 27g_3^2/16) = g_2^3 - 27g_3^2$。

映射$\Phi(z) = (\wp(z), \wp'(z))$（对$z \notin \Lambda$成立，且$\Phi(0) = O$）是从$\mathbb{C}/\Lambda$到$E_\Lambda$的双射（@prop:ell-torus-curve）。环面是把平行四边形对边粘合起来得到的（@def:ell-torus），而@fig:ctor-torus把它嵌入空间中。

::: figure fig:ctor-torus {fig=t4-ctor-torus width=0.95}
左：边为$\omega_1$和$\omega_2$的周期平行四边形。标有一个箭头的两条边互相粘合，标有两个箭头的两条边也互相粘合。中：粘合第一对边，得到一个圆柱。右：把圆柱的两端粘合，得到空间中的一个环面，其中标出的两个圆来自平行四边形的边。
:::

## 加法就是弦法则

由@eq:ell-group-law，弦切法则给出$\Phi(z + w) = \Phi(z) + \Phi(w)$。N5用加法公式证明了这一点（@thm:ell-addition）。这里是第二章语言中的解释。

取一条直线$Y = mX + c$。点$\Phi(z)$（$z \notin \Lambda$）恰好在直线上，当且仅当$h(z) = \wp'(z) - m\wp(z) - c$为零。函数$h$是椭圆函数，它只在$\Lambda$中的点处有三阶极点。所以它有3个零点，由@thm:ell-zeros-poles可知，它在一个周期平行四边形内有三个零点$z_1, z_2, z_3$（按重数计）。二重零点是直线与曲线相切的点。由阿贝尔关系（@thm:ell-abel），
$$ z_1 + z_2 + z_3 \in \Lambda . $$ {#eq:ctor-collinear}
一条竖直线经过$E_\Lambda$于$\Phi(z)$、$\Phi(-z)$和$O = \Phi(0)$，因此@eq:ctor-collinear对每条直线都成立。

现在与@def:glaw-group比较。对$P = \Phi(z)$和$Q = \Phi(w)$，它们连线上的第三个点$P * Q$是$\Phi(-z - w)$。经过$O$和$\Phi(u)$的直线上的第三个点是$\Phi(-u)$。因此
$$ P + Q = O * (P * Q) = \Phi(z + w) . $$
短形式下的变换$Y = 2y$，以及一般情形下的变换$Y = 2y + a_1x + a_3$，把直线映成直线，并固定$O$。因此，同样的结论对任意魏尔斯特拉斯形式都成立（@fig:ctor-addition）。

::: figure fig:ctor-addition {fig=t4-ctor-addition width=0.95}
两幅图中的加法，以$y^2 + y = x^3 - x$的格形式为例。左：周期平行四边形中的点$z_P$、$z_Q$和$z_P + z_Q$，以及表示相加的向量。右：实点$P$、$Q$和它们连线上的第三点$P * Q$，$P + Q$是$P * Q$的反射点。
:::

由于$\wp$是偶函数而$\wp'$是奇函数，$\Phi(-z) = (\wp(z), -\wp'(z))$就是$P = \Phi(z)$关于$-P$的反射点。

本章补充了从曲线回到格的途径（@sec:ctor-uniformization，@sec:ctor-periods），并介绍了它在挠点、实点和映射中的应用。

::: check chk:ctor-recall
1. $\mathbb{C}/\Lambda$中哪些点$z$满足$\Phi(z)$在$X$轴上？
2. $E_\Lambda$上一条直线上的三个点，对应的$z$值为$z_1$、$z_2$和$z_3$。如果$z_1 = z_2 = z$，那么$z_3$是什么？直线在$\Phi(z)$处有什么表现？
3. 验证$y^2 = x^3 - x$的判别式为$64$，且它的格形式$Y^2 = 4X^3 - 4X$满足$g_2^3 - 27g_3^2 = 64$。
:::
