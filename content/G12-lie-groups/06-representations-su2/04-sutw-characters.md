---
title: SU(2) 的特征
---

由@eq:sutw-torus-action，$V_m$在矩阵$d(t) = \operatorname{diag}(e^{it}, e^{-it})$上的特征$\chi_m$是一个等比和：
$$ \chi_m(d(t)) = \sum_{j=0}^m e^{i(m - 2j)t} = \frac{\sin((m + 1)t)}{\sin t} , $$ {#eq:sutw-character}
其中分数要求$\sin t \ne 0$。在$t = 0$处值为$m + 1$，在$t = \pi$处值为$(-1)^m(m + 1)$。矩阵$d(t)$对应转角$\theta = 2t$（@fig:sutw-characters）的旋转。所以$V_{2l}$在转角$\theta$的旋转处的特征是
$$ \chi_{2l} = \frac{\sin\big( (2l + 1)\theta/2 \big)}{\sin(\theta/2)} = 1 + 2\cos\theta + 2\cos 2\theta + \dots + 2\cos l\theta . $$ {#eq:sutw-character-so3}

::: figure fig:sutw-characters {fig=g12-sutw-characters width=0.95}
$\chi_0, \dots, \chi_5$在$d(t)$上，其中$0 \le t \le \pi$。在$t = 0$处值为维数$m + 1$，而$\chi_m$有$m$个零点。
:::

::: example ex:sutw-dimension-seven (转$90^\circ$的旋转)
在维数为$7$的空间$V_6$上，转$\theta = 90^\circ$的旋转参数为$t = 45^\circ$。它的特征是$1 + 2 \cdot 0 + 2 \cdot (-1) + 2 \cdot 0 = -1$。
:::

## 一个类函数的积分

::: theorem thm:sutw-integration (类函数的积分）{lean="none: 证明需要 SU(2) 的哈尔测度) in coordinates, which this library has not stated yet"}
$SU(2)$的每个元素都恰好对一个$t \in [0, \pi]$与$d(t)$共轭。设$F$是$SU(2)$上的连续类函数，令$f(t) = F(d(t))$。则
$$ \int_{SU(2)} F(g) \, dg = \frac2\pi \int_0^\pi f(t)\sin^2 t \, dt . $$ {#eq:sutw-integration}
:::

::: proof
作为单位四元数，$SU(2)$的元素是$q = \cos t + \sin t\,\mathbf{n}$，其中$t \in [0, \pi]$，$\mathbf{n}$是单位向量。由$SU(2)$共轭得到$\mathbf{n}$的所有旋转，所以$q$与$\cos t + \sin t\,i$共轭，而这就是$d(t)$。$d(t)$的迹是$2\cos t$。所以不同的$t \in [0, \pi]$给出不共轭的元素。

哈尔测度是$\sigma/(2\pi^2)$乘以$S^3$的表面测度$\sigma$（@ex:lhaa-three-groups）。参数为$t$的点构成半径为$\sin t$的球，面积为$4\pi\sin^2 t$。所以在$dg$下，参数$t$在$[0, \pi]$上（@ex:lhaa-angle）的密度为$4\pi\sin^2 t/(2\pi^2) = \frac2\pi\sin^2 t$。由于$F(g) = f(t)$只依赖于$t$，这就给出@eq:sutw-integration。
:::

对于定义在$SO(3)$上的类函数，参数$t = \theta/2$和$t = \pi - \theta/2$给出相同的角$\theta$。因此@eq:sutw-integration变为@eq:lhaa-angle的密度$(1 - \cos\theta)/\pi$。

## 正交且完备

::: theorem thm:sutw-complete ($SU(2)$的特征) {lean="none: the statement uses the characters of the representations V_m, which this library has not defined yet"}
1. 若$m = n$，则它是$\displaystyle\int_{SU(2)} \chi_m\chi_n \, dg = 1$；若$m \ne n$，则它是$0$。
2. 设$F$是定义在$SU(2)$上的连续类函数，且对所有$m \ge 0$有$\displaystyle\int_{SU(2)} F\chi_m \, dg = 0$。则$F = 0$。
:::

::: proof
由@eq:sutw-character和@eq:sutw-integration
$$ \int_{SU(2)} F\chi_m \, dg = \frac2\pi \int_0^\pi f(t)\sin t \, \sin((m + 1)t) \, dt . $$ {#eq:sutw-sine-coefficient}
对于$F = \chi_n$而言，这是$\frac2\pi\int_0^\pi \sin((n + 1)t)\sin((m + 1)t) \, dt$，即$1$适用于$m = n$，否则为$0$。这是第一部分。

第二部分定义$f(t) = F(d(t))$对所有实数$t$成立。它具有周期$2\pi$且连续。矩阵$d(t)$与$d(-t)$在$\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$作用下互为共轭，因此$f$是偶函数。则$h(t) = f(t)\sin t$是奇函数，其在周期内关于$\cos kt$的积分对所有$k \ge 0$均为$0$。关于$\sin kt$的积分是关于$[0, \pi]$积分的两倍。由@eq:sutw-sine-coefficient可知，这等于$0$对所有$k \ge 1$成立。因此，对每个三角多项式$q$有$\int_{-\pi}^\pi h\,q \, dt = 0$。由@cor:sw-trigonometric可知存在这样的$q$，它们在$\bar h$处一致收敛。故有$\int_{-\pi}^\pi |h|^2 dt = 0$和$h = 0$。所以当$\sin t \ne 0$时有$f(t) = 0$，且由连续性可知处处成立。每个元素都与某个$d(t)$共轭，因此有$F = 0$。
:::

::: corollary cor:sutw-multiplicity (特征决定表示) {lean="none: the statement uses the characters of the representations V_m, which this library has not defined yet"}
设$V \cong \bigoplus_m a_mV_m$是$SU(2)$的有限维表示。则
$$ a_m = \int_{SU(2)} \chi_V\chi_m \, dg , \qquad \int_{SU(2)} |\chi_V|^2 dg = \sum_m a_m^2 . $$ {#eq:sutw-multiplicity}
所以特征相同的两个表示同构，并且$V$是不可约的，当且仅当第二个积分是$1$。
:::

::: proof
$\chi_V = \sum_m a_m\chi_m$，且$\chi_m$为实数且正交归一。
:::

我们不需要用积分来求$a_m$。写成$\chi_V(d(t)) = \sum_k n_ke^{ikt}$，其中$n_k$是权$k$的线性无关权向量的个数。在$V_m$中，权$m, m - 2, \dots, -m$各出现一次，所以对$m \ge 0$有$n_m = a_m + a_{m+2} + \dots$，且
$$ a_m = n_m - n_{m+2} . $$ {#eq:sutw-count}
用群的语言，这就是@eq:sltw-multiplicity。

::: example ex:sutw-forms (二次与三次型)
$\mathbb{R}^3$上复系数的二次型空间是$\operatorname{Sym}^2 V_2$，因为$V_2$是线性函数空间。权为$2, 0, -2$的两个权向量的乘积，其权为$4, 2, 0, 0, -2, -4$。所以该空间是$V_4 \oplus V_0$，其中$6 = 5 + 1$如@prop:sutw-five。对三次型，权$6, 4, 2, 0$出现$1, 1, 2, 2$次。所以该空间是$V_6 \oplus V_2$，且$10 = 7 + 3$。
:::

::: check chk:sutw-characters
1. 在$90^\circ$、$120^\circ$和$180^\circ$处计算$\chi_4$。
2. $SU(2)$的一个表示在$d(t)$上的特征为$4\cos^2 t$。它是哪个表示？
3. 函数$F(g) = \operatorname{tr}(g^3)$是$SU(2)$的表示的特征吗？
:::
