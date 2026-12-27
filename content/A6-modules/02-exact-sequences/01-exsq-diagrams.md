---
title: 正合列与交换图
---

## 模的正合列

设$R$是一个环，不必是交换环。左$R$-模的同态序列
$$ \cdots \to M_{i-1} \xrightarrow{\ f_{i-1}\ } M_i \xrightarrow{\ f_i\ } M_{i+1} \to \cdots $$
在$M_i$处正合是指$\operatorname{im} f_{i-1} = \ker f_i$；若在每个内项处都正合，则称该序列正合。这是A2（@def:quo-exact-sequence）和第8章A4中的定义，它只用到核与像，因此对任意环都逐字成立。在$M_i$处正合包含两方面：$f_i f_{i-1} = 0$说明像包含于核，另一方面说明每一个被$f_i$消去的元素都来自$M_{i-1}$。

::: example ex:exsq-two (乘以二)
序列$0 \to \mathbb{Z} \xrightarrow{\ 2\ } \mathbb{Z} \xrightarrow{\ \pi\ } \mathbb{Z}/2 \to 0$，其中$\pi$是模$2$的约化映射，是正合的。在第一个$\mathbb{Z}$处：乘以$2$是单射。在第二个$\mathbb{Z}$处：第一个映射的像是$2\mathbb{Z}$，即偶数，这些数约化为$0$。在$\mathbb{Z}/2$处：$\pi$是满射。@fig:exsq-sequence随之映射。
:::

::: figure fig:exsq-sequence {fig=a6-exsq-sequence width=0.85}
整数上从$-2$到$2$以及从$-4$到$4$的序列$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$。每个$n$变为$2n$，每个$m$模$2$映射到$m$。彩色的偶数是第一个映射的像，也是第二个映射的核。
:::

## 核与余核

$f: M \to N$的核衡量$f$离单射有多远。余核衡量它离满射有多远：$\operatorname{coker} f = N / \operatorname{im} f$。两者都是左$R$-模，且序列
$$ 0 \to \ker f \to M \xrightarrow{\ f\ } N \to \operatorname{coker} f \to 0 $$ {#eq:exsq-four-term}
是精确的，左边是包含映射，右边是商映射。因此$f$是同构当且仅当它的核和余核都为零。

对于有限维向量空间上的线性映射$A: V \to V$，@eq:exsq-four-term给出$0 \to \ker A \to V \to V \to \operatorname{coker} A \to 0$。在像处截断：$0 \to \ker A \to V \to \operatorname{im} A \to 0$和$0 \to \operatorname{im} A \to V \to \operatorname{coker} A \to 0$是短正合列。由A2（@cor:quo-alternating-sum），得$\dim V = \dim \ker A + \dim \operatorname{im} A$和$\dim V = \dim \operatorname{im} A + \dim \operatorname{coker} A$。所以$\dim \ker A = \dim \operatorname{coker} A$。同样的截断对任意有限维空间的正合列$0 \to V_1 \to \cdots \to V_n \to 0$都适用，并给出$\sum_i (-1)^i \dim V_i = 0$（@exr:exsq-alternating）。

## 交换图

模的图在顶点处放置模，在箭头上放置同态。沿箭头依次走得到一条路径，每条路径给出一个复合映射。

::: definition def:exsq-commutative-diagram (交换图)
当任意两条起点相同、终点也相同的路径给出相同的复合映射时，由模和同态组成的图称为*交换图*。
:::

::: lean def:exsq-commutative-diagram
:::

对于顶边和底边分别为$f: A \to B$、$g: C \to D$、左右两边分别为$a: A \to C$、$b: B \to D$的正方形，条件是$bf = ga$。短正合列之间的映射是一个交换图
$$ \begin{array}{ccccccccc} 0 & \to & A & \xrightarrow{f} & B & \xrightarrow{g} & C & \to & 0 \\ & & \downarrow a & & \downarrow b & & \downarrow c & & \\ 0 & \to & A' & \xrightarrow{f'} & B' & \xrightarrow{g'} & C' & \to & 0 \end{array} $$ {#eq:exsq-ses-map}
且各行正合。它表示$bf = f'a$和$cg = g'b$。

::: example ex:exsq-multiplication (中心元素的乘法)
设$z$属于$R$（A4，@def:rng-center）的中心。对于左模$M$，乘以$z$是同态$\mu_z: M \to M$，因为$z(rm) = r(zm)$。对任意同态$f: M \to N$，有$f(zm) = zf(m)$，所以$f\mu_z = \mu_z f$。因此，乘以$z$在短正合列的每一项上给出短正合列之间的映射。对于$R = \mathbb{Z}$和序列$0 \to \mathbb{Z} \xrightarrow{m} \mathbb{Z} \to \mathbb{Z}/m \to 0$，乘以$n$得到图@sec:exsq-snake。在$M_2(k)$上，乘以一个非数量矩阵不是各列的同态，因为它不与所有$M_2(k)$交换。
:::

## 范畴中的图示 {#sec:exsq-diagrams-link link=F6}

F6 在任意范畴中定义了交换图（@def:cat-commutative-diagram），图的对象在顶点处，态射在箭头上。左$R$-模及其同态构成一个范畴，@def:exsq-commutative-diagram就是这个范畴的情形。本章其余部分只需要上述定义。

::: check chk:exsq-diagrams
1. $0 \to \mathbb{Z}/2 \xrightarrow{f} \mathbb{Z}/4 \xrightarrow{g} \mathbb{Z}/4$是否精确，包含$f(x) = 2x$和$g(x) = 2x$？
2. 求乘以$6$在$\mathbb{Z}/9$上的核与余核。
3. 一个正方形有$f = g = 2$在$\mathbb{Z}$和$a = 3$上。哪一个映射$b: \mathbb{Z} \to \mathbb{Z}$使其成立？
:::
