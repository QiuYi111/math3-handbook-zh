---
title: 单摆、链条与一个分子
---

在四个系统中的每一个里，我们写出$T_0$和$U_0$，解$U_0s = \lambda T_0s$，再读出运动。

## 双摆

::: example ex:sosc-double-pendulum (双摆的两个模式)
在@ex:lagm-double-pendulum的单位制下，能量为
$$ T = \theta_1'^2 + \tfrac12\theta_2'^2 + \theta_1'\theta_2'\cos(\theta_1 - \theta_2) , \qquad U = -2\cos\theta_1 - \cos\theta_2 . $$
在$\theta_1 = \theta_2 = 0$处，我们把$\cos(\theta_1 - \theta_2) = 1$代入$T$，并对$U$求二阶导数：
$$ T_0 = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} , \qquad U_0 = \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix} . $$ {#eq:sosc-double-matrices}
方程@eq:sosc-secular变为$(2 - 2\lambda)(1 - \lambda) - \lambda^2 = \lambda^2 - 4\lambda + 2 = 0$。所以$\lambda = 2 \mp \sqrt2$，由此得到$\nu_1 = \sqrt{2 - \sqrt2} = 0.765367$和$\nu_2 = \sqrt{2 + \sqrt2} = 1.847759$。

对于$s = (u, w)$，$U_0s = \lambda T_0s$的第二行给出$w = \lambda(u + w)$。由此得$w/u = \lambda/(1 - \lambda)$，当$\lambda = 2 - \sqrt2$时为$\sqrt2$，当$\lambda = 2 + \sqrt2$时为$-\sqrt2$。这些就是@fig:sosc-opening中的形状。

频率之比为$\nu_2/\nu_1 = 1 + \sqrt2$，是一个无理数。因此，同时含有两个模式的线性运动永远不会重复。
:::

## 两个单摆和一个弱弹簧

各部分相互起作用的系统称为**耦合振子**。耦合表现为$T_0$或$U_0$对角线以外的元素。

::: example ex:sosc-beats (两个由弱弹簧连接的单摆)
两个等长的单摆，摆长$\ell$，质量$m$，并排悬挂在同一平面内。一根刚度$k$的弹簧连接两个摆球，当两摆都竖直下垂时，弹簧处于自然长度。对于小角度$q_1, q_2$，弹簧的一阶伸长量为$\ell(q_2 - q_1)$，所以$U_2 = \frac12mg\ell(q_1^2 + q_2^2) + \frac12k\ell^2(q_2 - q_1)^2$。除以$m\ell^2$，并记$\eta = k/m$。于是$T_0 = I$，且
$$ U_0 = \begin{pmatrix} g/\ell + \eta & -\eta \\ -\eta & g/\ell + \eta \end{pmatrix} , \qquad \nu_1 = \sqrt{g/\ell} , \qquad \nu_2 = \sqrt{g/\ell + 2\eta} , $$
其形状为$(1, 1)$和$(1, -1)$。

现在只把第一个单摆拉到角度$A$处，然后松手。于是$q = \frac{A}{2}(1, 1)\cos\nu_1t + \frac{A}{2}(1, -1)\cos\nu_2t$。余弦之和化为乘积：
$$ q_1 = A\cos\frac{(\nu_2 - \nu_1)t}{2}\cos\frac{(\nu_1 + \nu_2)t}{2} , \qquad q_2 = A\sin\frac{(\nu_2 - \nu_1)t}{2}\sin\frac{(\nu_1 + \nu_2)t}{2} . $$ {#eq:sosc-beats}
当弹簧较弱时，$\nu_2 - \nu_1$很小。因此每个单摆以频率$\frac12(\nu_1 + \nu_2)$摆动，其振幅缓慢变化。
:::

振幅的这种缓慢变化称为**拍**。在时刻$\pi/(\nu_2 - \nu_1)$，第一个单摆几乎静止，第二个单摆已接替它的运动。经过时间$2\pi/(\nu_2 - \nu_1)$，即拍的周期后，运动又回到第一个单摆。当$g/\ell = 1$、$\eta = 0.1$时，有$\nu_2 = \sqrt{1.2} = 1.095445$。一次摆动大约需要$6.00$个时间单位，一次拍需要$65.83$个时间单位。@fig:sosc-beats展示了能量如何转移。

::: figure fig:sosc-beats {fig=c8-sosc-beats width=0.95}
两个由弱弹簧连接的单摆，$g/\ell = 1$，$\eta = 0.1$。只有第一个单摆开始运动，初始条件$A = 1$。(a) 角度$q_1$及其缓慢变化的包络。(b) 两个单摆的能量$\frac12(q_i'^2 + q_i^2)$，不含弹簧的能量。拍的周期为$65.83$。
:::

能量在摆之间传递，但不会在模式之间传递。每个模式保持其能量，如第4.3节所示。

## 一条质量链

把$n$个质量均为$m$的质点放在两墙之间的直线上。刚度为$k$的弹簧连接相邻质点，并把第一个和最后一个质点分别连到墙上。设$q_j$是第$j$个质量的位移，并令$q_0 = q_{n+1} = 0$。于是
$$ U = \tfrac12k\sum_{j=0}^{n}(q_{j+1} - q_j)^2 , \qquad mq_j'' = k(q_{j-1} - 2q_j + q_{j+1}) . $$ {#eq:sosc-chain}

::: proposition prop:sosc-chain (两端固定的链)
这条链的简正频率为
$$ \nu_j = 2\sqrt{\frac{k}{m}}\,\sin\frac{j\pi}{2(n + 1)} , \qquad j = 1, \dots, n , $$ {#eq:sosc-chain-frequencies}
模式$j$的形状的各个分量为$\sin\frac{ij\pi}{n + 1}$，$i = 1, \dots, n$。
:::

::: lean prop:sosc-chain
:::

你将在@exr:sosc-chain中证明这一点。这些形状是正弦波，在质点处取样。所有频率都低于$2\sqrt{k/m}$。当$j$固定而$n$很大时，它们接近$\sqrt{k/m}\,j\pi/(n + 1)$，就像弦的情况。

::: example ex:sosc-chain-five (五个质量)
对于$n = 5$和$k/m = 1$，角度是$\pi/12$的倍数，并且$\nu_j = 2\sin(j\pi/12)$：

| $j$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| --- | --- | --- | --- | --- | --- |
| $\nu_j$ | $0.517638$ | $1$ | $1.414214$ | $1.732051$ | $1.931852$ |

在模式$2$中，各分量与$1, 1, 0, -1, -1$成正比，因此中间的质量静止。@fig:sosc-chain展示了$5$个质量和$20$个质量时的情况。
:::

::: figure fig:sosc-chain {fig=c8-sosc-chain width=0.85}
两端固定的链在$k/m = 1$时的简正频率，用@alg:sosc-normal-modes计算得到（点），图中横轴为$j/(n + 1)$。对于$n = 5$和$n = 20$，这些点落在曲线$2\sin(\pi x/2)$（线）上。
:::

## 一条直线上的分子

::: example ex:sosc-co2 (二氧化碳)
在二氧化碳分子中，三个原子排成一条直线，碳原子在中间。我们只考虑沿这条直线的运动。设氧原子的质量为$m$，碳原子的质量为$rm$，其中$r = \frac{12}{16}$由质量数确定。用两根劲度系数均为$k$的相同弹簧表示化学键。设位移为$q_1, q_2, q_3$和$k/m = 1$，
$$ T_0 = \begin{pmatrix} 1 & 0 & 0 \\ 0 & r & 0 \\ 0 & 0 & 1 \end{pmatrix} , \qquad U_0 = \begin{pmatrix} 1 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 1 \end{pmatrix} . $$ {#eq:sosc-co2}
方程$\det(U_0 - \lambda T_0) = 0$是$\lambda(1 - \lambda)(r\lambda - r - 2) = 0$。所以$\lambda_1 = 0$，$\lambda_2 = 1$，$\lambda_3 = 1 + \frac2r = \frac{11}{3}$。形状分别为$(1, 1, 1)$，$(1, 0, -1)$，$(1, -\frac2r, 1) = (1, -\frac83, 1)$。两个频率之比是$\nu_3/\nu_2 = \sqrt{1 + 2 \cdot 16/12} = 1.914854$。@fig:sosc-co2画出了这些模态。
:::

::: figure fig:sosc-co2 {fig=c8-sosc-co2 width=0.8}
图$\lambda$展示了一维模型中二氧化碳的三种模态，并标出$k/m = 1$时频率的平方。大圆盘是氧原子，小圆盘是碳原子。箭头表示各模态的形状，都用同一能量尺度$s \cdot T_0s = 1$。第一个是零模。
:::

图@fig:sosc-co2中的零模是整条分子沿直线的运动。由于$U$只依赖于$q_i$的差值，没有力把它拉回。另外两个模态中，质心保持静止：由$s \cdot T_0(1, 1, 1) = 0$得@eq:sosc-orthogonal，对$s = (u_1, u_2, u_3)$来说，这就是$u_1 + ru_2 + u_3 = 0$。第五章会把这类运动与守恒量联系起来。

::: check chk:sosc-examples
1. 在双摆的慢模中，下面的杆比上面的杆倾斜得更多。若$\ell = 1$ m 且$g = 9.81$ m/s$^2$，一个周期的时长是多少秒？
2. 在@ex:sosc-beats中，让两个摆都从同一角度$A$处由静止开始摆动。你看到拍现象了吗？
3. 为什么两端固定的链没有零模？
:::
