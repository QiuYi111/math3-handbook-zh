---
title: 流形上的自由运动
---

## 哈密顿方程 {#sec:rgeo-c8-link link=C8}

在经典力学中，测地线方程描述的是只有动能、没有势能的粒子的运动。度量通过 $v \mapsto \xi = \langle v, \cdot \rangle$ 把 $TM$ 与 $T^*M$ 对应起来，在坐标中就是 $\xi_i = g_{ij} v^j$。能量 $\frac12 |v|^2$ 变成函数
$$ H(x, \xi) = \tfrac12 \, g^{ij}(x) \, \xi_i \xi_j . $$ {#eq:rgeo-hamiltonian}
使用$T^*M$的典范辛形式。由@eq:dfm-hamilton-equations可知，$X_H$的积分曲线满足
$$ \dot{x}^i = g^{ij} \xi_j , \qquad \dot{\xi}_k = -\tfrac12 \, \partial_k g^{ij} \, \xi_i \xi_j = \tfrac12 \, \partial_k g_{ij} \, \dot{x}^i \dot{x}^j . $$ {#eq:rgeo-hamilton}
这里我们用了 $\partial_k g^{ij} = -g^{ia} \, \partial_k g_{ab} \, g^{bj}$。第一个方程说明 $\xi$ 属于向量 $\dot{x}$。第二个方程是 $\frac{d}{dt}(g_{kj} \dot{x}^j) = \frac12 \partial_k g_{ij} \dot{x}^i \dot{x}^j$。由 @eq:lcc-christoffel，这变为 @eq:rgeo-geodesic。所以测地线流是 $H$ 的哈密顿流。

由@thm:dfm-hamiltonian-flow，它保持$H$，所以速度恒定。它还保持$T^*M$的体积形式$\omega^n$，以及$H$的每个水平集。二者一起在单位切丛$UM$上给出一个光滑测度，流保持这个测度。若$M$紧致，则其总质量有限。一个基灵场$X$给出函数$\xi(X)$，它对动量是线性的，并沿流不变。这就是@prop:rgeo-killing-clairaut，是诺特定理的一个情形：每个对称性给出一个守恒量。

流的动力学取决于曲率。在平坦环面上，两条邻近测地线的距离随时间最多线性增长。在曲率为 $-1$ 的紧致曲面上，它们呈指数分离，并且几乎所有测地线都是稠密的。N10研究这类流。
