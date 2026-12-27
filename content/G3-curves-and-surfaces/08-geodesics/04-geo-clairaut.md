---
title: 旋转曲面上的测地线
---

测地线方程很少能求出闭合解。在旋转曲面中，绕轴的旋转是等距变换，这种对称性给出一个沿每条测地线保持不变的量。它将二阶方程组简化为一个一阶方程，我们可以对其进行积分。

本节中$\mathbf{x}(u, v) = (\varphi(v)\cos u, \varphi(v)\sin u, \psi(v))$是一条旋转曲面，其中$\varphi > 0$，因此$r = \varphi(v)$是到轴线的距离。我们不假设轮廓曲线以单位速度参数化。于是$E = \varphi^2$、$F = 0$，以及$G = \varphi'^2 + \psi'^2$（$v$的函数），且@eq:egr-christoffel-orthogonal给出
$$ \Gamma^1_{12} = \frac{\varphi'}{\varphi} , \qquad \Gamma^2_{11} = -\frac{\varphi\varphi'}{G} , \qquad \Gamma^2_{22} = \frac{G'}{2G} , $$ {#eq:geo-revolution-symbols}
其余三个符号为零。当$G = 1$时，这些就是@ex:egr-revolution的符号。

## 克莱罗关系

设$\boldsymbol{\gamma}(t) = \mathbf{x}(u(t), v(t))$是一条单位速度曲线，设$\theta \in [0, \pi]$为$\boldsymbol{\gamma}'$与过$\boldsymbol{\gamma}(t)$的纬线之间的夹角，即$\boldsymbol{\gamma}'$与$\mathbf{x}_u$之间的夹角。由于$\langle \boldsymbol{\gamma}', \mathbf{x}_u \rangle = Eu' = \varphi^2 u'$和$\lVert \mathbf{x}_u \rVert = \varphi$，
$$ \cos\theta = \varphi\,u' , \qquad r\cos\theta = \varphi^2 u' . $$ {#eq:geo-clairaut-angle}

::: theorem thm:geo-clairaut (克莱罗关系)
设$\boldsymbol{\gamma}$是旋转曲面上的单位速度测地线。则
$$ r\cos\theta = \varphi^2 u' = c $$ {#eq:geo-clairaut-integral}
沿$\boldsymbol{\gamma}$保持不变。这就是**克莱罗关系**。反过来，一条单位速度曲线，若$\varphi^2 u'$保持不变，且在$t$的任何区间上都不是纬线，则它是测地线。
:::

::: proof
由@eq:geo-revolution-symbols，@eq:geo-equations的第一个方程是$u'' + 2(\varphi'/\varphi)\,u'v' = 0$。两边乘以$\varphi^2$。由于$(\varphi^2)' = 2\varphi\varphi' v'$，它变为$(\varphi^2 u')' = 0$。因此第一个方程成立当且仅当$\varphi^2 u'$为常数，而由@eq:geo-clairaut-angle可知这就是$r\cos\theta$。

对于逆命题，第一个方程成立，我们还需证明第二个方程。曲线具有单位速度，所以$\varphi^2 u'^2 + G\,v'^2 = 1$。这个方程的导数是
$$ 2\varphi\varphi' v'\,u'^2 + 2\varphi^2 u'u'' + G' v'^3 + 2G\,v'v'' = 0 . $$
由第一个方程得$\varphi^2 u'' = -2\varphi\varphi'\,u'v'$，因此第二项为$-4\varphi\varphi'\,u'^2 v'$，且
$$ 2G\,v' \Big( v'' - \frac{\varphi\varphi'}{G}\,u'^2 + \frac{G'}{2G}\,v'^2 \Big) = 0 . $$
括号内的式子就是第二个方程的左端。因此第二个方程在$v' \ne 0$处成立。若在某个区间上$v' = 0$，则曲线在该区间上是一条纬线。否则，满足$v' \ne 0$的点是稠密的，由连续性，第二个方程处处成立。
:::

::: lean thm:geo-clairaut
:::

经线有$u' = 0$，所以$c = 0$。单位速度的纬线$v = v_0$有$\theta = 0$和$c = \varphi(v_0)$（为常数），但它只有在$\varphi'(v_0) = 0$时才是测地线，正如@eq:geo-kg-lines所示。这就是逆命题排除纬线的原因。在圆柱面上$r = 1$，克莱罗关系说明$\theta$为常数：测地线就是@prop:geo-cylinder中的螺旋线。

@fig:geo-clairaut展示了中间变窄的曲面上的一条测地线。当它进入较窄的部分时，$r$变小，所以$\cos\theta$变大，测地线向纬线方向偏转。

::: figure fig:geo-clairaut {fig=g3-geo-clairaut width=1.0}
(a) 具有$\varphi(v) = 1 + 0.35\sin(1.5v)$和$\psi(v) = v$的旋转曲面的一条测地线，从$v = -2$到$v = 2$，并标出了测地线在某一点处与纬线之间的夹角$\theta$。(b) 沿测地线，作为弧长$s$的函数：半径$r$、角的余弦（该角为$\theta$），以及它们的乘积$r\cos\theta$，后者保持不变。计算机用@alg:geo-integrate的龙格-库塔法求解了@eq:geo-equations，并验证了速度保持为$1$、$r\cos\theta$保持为常数，精度达$10^{-9}$。
:::

## 由该常数确定的测地线

克莱罗关系告诉我们测地线能到达哪里。由于$\lvert \cos\theta \rvert \le 1$，常数为$c$的测地线停留在区域$r \ge \lvert c \rvert$内，而在$r = \lvert c \rvert$处它与纬线相切。由$\varphi^2 u' = c$和$\varphi^2 u'^2 + G\,v'^2 = 1$可得
$$ u' = \frac{c}{\varphi^2} , \qquad v'^2 = \frac{\varphi^2 - c^2}{G\,\varphi^2} . $$ {#eq:geo-clairaut-speeds}
所以$v$在每个满足$r > \lvert c \rvert$的区间上单调，且在这些区间上轨迹是函数$u(v)$的图像，其中
$$ \frac{du}{dv} = \pm \frac{c\,\sqrt{G}}{\varphi\,\sqrt{\varphi^2 - c^2}} . $$ {#eq:geo-clairaut-quadrature}
在满足$\varphi(v_1) = \lvert c \rvert \ne 0$和$\varphi'(v_1) \ne 0$的点处，有$v' = 0$，而@eq:geo-equations的第二个方程给出
$$ v'' = \frac{\varphi\varphi'}{G}\,u'^2 = \frac{c^2\,\varphi'}{\varphi^3\,G} \ne 0 . $$ {#eq:geo-turning}
所以$v$在该处有严格极小值或极大值，测地线在该处接触纬线$r = \lvert c \rvert$并折回。$v''$的符号与$\varphi'$的符号相同，所以测地线折回曲面较宽的部分。

## 环面

在由$\varphi(v) = A + R\cos v$和$\psi(v) = R\sin v$给出的环面上，其中$A > R > 0$，半径$r$从内赤道上的$A - R$到外赤道上的$A + R$。克莱罗关系按常数$c$给测地线分类。令$c \ge 0$，必要时利用反射来做到。

若$c = 0$，则测地线是子午圆。若$c < A - R$，则处处有$r > c$，由@eq:geo-clairaut-speeds得$v'^2 \ge ((A - R)^2 - c^2)/(R^2(A + R)^2) > 0$。所以$v$是单调的，且其速度有正的下界，测地线一次又一次地绕管面，穿过孔洞，绕过外侧。若$A - R < c < A + R$，则测地线停留在$r \ge c$的外侧部分，位于满足$\varphi(v) = c$的两条纬线之间。在这些纬线处$\varphi' = -R\sin v \ne 0$，所以由@eq:geo-turning，测地线在每条纬线处折返。它在两者之间来回摆动，永远到不了内赤道。若$c = A + R$，则测地线是外赤道。若$c = A - R$，则测地线是内赤道，或者永远到不了内赤道：如果一条测地线碰到了内赤道，它在那里与内赤道相切，由唯一性它就是内赤道。

本章开头的@fig:geo-opening展示了由$A = 2$和$R = 0.8$给出的环面上的两种测地线，它们从一个点沿十二个方向出发。起始方向接近纬线方向的测地线，其$c$接近$r$，在外侧部分摆动。起始方向接近经线方向的测地线，其$c$较小，并穿过孔洞。

::: check chk:geo-clairaut
1. 单位球面上的测地线具有克莱劳常数 $c = 1/2$。它达到的最高纬度是多少？它是哪条大圆？
2. 为什么克莱罗关系能立即给出圆柱面的测地线？
3. 在带有$A = 2$和$R = 0.8$的环面中，一条测地线从外赤道出发，与赤道成角度$\theta$。对于哪些$\theta$，它会到达内赤道？
:::
