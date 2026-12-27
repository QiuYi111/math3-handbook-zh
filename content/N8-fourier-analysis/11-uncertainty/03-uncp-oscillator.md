---
title: 谐振子
---

海森堡不等式给出的是一个乘积的界。和$\lVert xf \rVert^2 + \lVert \xi \hat f \rVert^2$也有一个界，而且这个问题是一个特征值问题。对$f \in \mathcal{S}(\mathbb{R})$，令
$$ A f = -f'' + 4\pi^2 x^2 f . $$ {#eq:uncp-oscillator}
在量子力学中，这个算符（差一个单位因子）是弹簧上粒子的能量，称为*谐振子*。我们从两个一阶算符求出它的特征值，
$$ C f = xf - \frac{1}{2\pi} f' , \qquad D f = xf + \frac{1}{2\pi} f' . $$ {#eq:uncp-ladder}
它们分别称为*产生*算符和*湮灭*算符。第6.4节对埃尔米特函数使用了$C$，其中$C h_n = \frac{1}{\sqrt{2\pi}} h_{n+1}$，而@exr:plch-oscillator给出$D h_n = \frac{2n}{\sqrt{2\pi}} h_{n-1}$。

因为 $(xf)' = f + x f'$，
$$ C D f = x^2 f - \frac{1}{4\pi^2} f'' - \frac{1}{2\pi} f , \qquad D C f = x^2 f - \frac{1}{4\pi^2} f'' + \frac{1}{2\pi} f . $$ {#eq:uncp-commutator}
所以 $DC - CD = \frac1\pi I$ 和 $A = 4\pi^2 CD + 2\pi I = 4\pi^2 DC - 2\pi I$。

::: proposition prop:uncp-oscillator (振子) {lean="none: Mathlib has no harmonic oscillator and no Hermite functions"}
设$A$是$\mathcal{S}(\mathbb{R})$上的算符@eq:uncp-oscillator。

1. $A h_n = 2\pi (2n + 1) h_n$，其中$n \ge 0$。若$A f = \lambda f$，其中$f \in \mathcal{S}(\mathbb{R})$，且$f \ne 0$，则对某个$n$有$\lambda = 2\pi(2n + 1)$，并且$f$是$h_n$的倍数。
2. $\widehat{A f} = A \hat f$对$f \in \mathcal{S}(\mathbb{R})$成立。
3. 对于$f \in \mathcal{S}(\mathbb{R})$，
$$ \langle f, A f \rangle = 4\pi^2 \big( \lVert xf \rVert^2 + \lVert \xi \hat f \rVert^2 \big) \ge 2\pi \lVert f \rVert^2 , $$ {#eq:uncp-energy}
等号成立当且仅当是$h_0 = e^{-\pi x^2}$的倍数。
:::

::: proof
第一部分：因为$h_0' = -2\pi x h_0$，所以$D h_0 = 0$和$A h_0 = 2\pi h_0$。接着$A C = 4\pi^2 C D C + 2\pi C = C (4\pi^2 D C + 2\pi I) = C (A + 4\pi I)$。所以若$A h_n = \lambda_n h_n$，则$A C h_n = (\lambda_n + 4\pi) C h_n$。因为$C h_n$是$h_{n+1}$的倍数，由归纳法得$\lambda_n = 2\pi(2n + 1)$。

分部积分给出$\langle f, A g \rangle = \langle A f, g \rangle$在$\mathcal{S}(\mathbb{R})$上成立。由于$\langle f, Af \rangle \ge 0$，特征值$\lambda$是实数。若$A f = \lambda f$，则$\lambda \langle h_n, f \rangle = \langle h_n, A f \rangle = \langle A h_n, f \rangle = \lambda_n \langle h_n, f \rangle$。所以对每个满足$\lambda_n \ne \lambda$的$n$，都有$f \perp h_n$。埃尔米特函数是完备的（@thm:plch-hermite-basis），所以若$f \ne 0$且$\lambda = \lambda_n$对某个$n$成立，则$f$是$h_n$的倍数。

第二部分：由@prop:ftr-derivative可知，$-f''$的变换为$4\pi^2 \xi^2 \hat f$，$4\pi^2 x^2 f$的变换为$-\hat f''$。两项互换位置。

分部积分法得到 $\langle f, -f'' \rangle = \lVert f' \rVert^2 = 4\pi^2 \lVert \xi \hat f \rVert^2$。同样地，$\langle f, C g \rangle = \langle D f, g \rangle$，所以
$$ \langle f, A f \rangle = 4\pi^2 \langle f, C D f \rangle + 2\pi \lVert f \rVert^2 = 4\pi^2 \lVert D f \rVert^2 + 2\pi \lVert f \rVert^2 . $$
这得到不等式。等号成立当且仅当 $D f = 0$，即 $f' = -2\pi x f$，因此 $f = c \, e^{-\pi x^2}$。
:::

每次应用$C$使特征值增加$4\pi$，每次应用$D$使它减少$4\pi$，直到$D h_0 = 0$使下降停止。@fig:uncp-oscillator展示了前四个能级。第二部分说明了为什么$h_n$同时也是傅里叶变换的特征函数。傅里叶变换与$A$可交换，所以它把特征值$\lambda_n$的特征空间（一条直线）映入自身。

::: figure fig:uncp-oscillator {fig=n8-uncp-oscillator width=0.75}
抛物线$4\pi^2 x^2$和振子的能级$2\pi, 6\pi, 10\pi, 14\pi$。在能级$n$处画出归一化的埃尔米特函数$e_n$，以该能级为零线。
:::

## 最低的能级就是海森堡的界

两个不等式表达相同的意思。由$2st \le s^2 + t^2$可知，@eq:uncp-heisenberg得出$\lVert xf \rVert^2 + \lVert \xi \hat f \rVert^2 \ge \frac{1}{2\pi} \lVert f \rVert^2$，即@eq:uncp-energy。

反过来，设$f \in \mathcal{S}(\mathbb{R})$，$f \ne 0$，且对$t > 0$有$f_t(x) = f(tx)$。变量代换给出$\lVert f_t \rVert^2 = t^{-1} \lVert f \rVert^2$，$\lVert x f_t \rVert^2 = t^{-3} \lVert xf \rVert^2$和$\lVert \xi \hat f_t \rVert^2 = t \, \lVert \xi \hat f \rVert^2$。把@eq:uncp-energy应用于$f_t$，并乘以$t$：
$$ \frac{\lVert xf \rVert^2}{t^2} + t^2 \, \lVert \xi \hat f \rVert^2 \ge \frac{1}{2\pi} \lVert f \rVert^2 . $$ {#eq:uncp-dilated}
当$t^2 = \lVert xf \rVert / \lVert \xi \hat f \rVert$时，左边两项相等，它们的和为$2 \lVert xf \rVert \lVert \xi \hat f \rVert$。这就是海森堡不等式。所以其中的常数$4\pi$来自振子的最低特征值$2\pi$。

::: check chk:uncp-oscillator
1. 对$f = e_3$来说，$\langle f, A f \rangle$是什么？
2. 由@eq:uncp-commutator计算$D C h_0$，无需使用导数。
3. 对哪些$f \in \mathcal{S}(\mathbb{R})$，有$\lVert xf \rVert^2 + \lVert \xi \hat f \rVert^2 = \frac{1}{2\pi} \lVert f \rVert^2$？
:::
