---
title: 一个方程，多个解
---

最简单的偏微分方程是$u_x = 0$，其中$u(x, y)$是平面上的函数。对每个固定的$y$，函数$x \mapsto u(x, y)$的导数为$0$，所以它是常数。这个常数可以依赖于$y$，所以
$$ u(x, y) = g(y) $$
对于任意函数$g$。普通方程$u' = 0$的解含有一个自由常数，而这里的解含有一个自由函数。要选定一个解，必须给出一条线上的函数值$u$，这条线要与每条水平线都相交，例如$y$轴。在$x$轴上取值没有用：这些值必须全相等，只能得到$g(0)$。这一论证要求定义域满足：每条水平线与它相交于一个区间。

::: example ex:pcl-free-functions (两个自由函数)
设$u$在平面上属于$C^2$类，且满足$u_{xx} = 0$。固定$y$后，函数$x \mapsto u(x, y)$是仿射的，因此$u(x, y) = x g(y) + h(y)$。在$y$轴上的值$h(y) = u(0, y)$和$g(y) = u_x(0, y)$确定了$u$。经验上，一个关于两个变量的$m$阶方程，其解中含有$m$个一元自由函数。
:::

这一规则不是定理。第1.5节说明，一条线上的$u$和$u_y$对拉普拉斯方程来说是不合适的数据。

## 阶与线性

对于多重指标$\alpha = (\alpha_1, \dots, \alpha_n)$，记$D^\alpha u = \partial_{x_1}^{\alpha_1} \cdots \partial_{x_n}^{\alpha_n} u$和$|\alpha| = \alpha_1 + \dots + \alpha_n$。用$D^k u$表示所有满足$|\alpha| = k$的导数$D^\alpha u$组成的集合。

::: definition def:pcl-order-linear (阶、线性、半线性、拟线性) {lean="none: this library has only the linear operator, not the semilinear and quasilinear equations"}
设$U \subseteq \mathbb{R}^n$为开集，且$m \ge 1$。在$U$上的偏微分方程是一个方程
$$ F(x, u, Du, \dots, D^m u) = 0 , \qquad x \in U , $$
其中未知函数$u$定义在$U$上，给定函数为$F$。**偏微分方程的阶**是方程中出现的$u$的导数的最高阶$m$，即最高的$m$。古典解是满足$u \in C^m(U)$且在$U$的每一点都使方程成立的函数。

1. 该方程若是形如$\sum_{|\alpha| \le m} a_\alpha(x) D^\alpha u = f(x)$，则为线性方程。若也满足$f = 0$，则为齐次方程。
2. 如果它具有形式$\sum_{|\alpha| = m} a_\alpha(x) D^\alpha u + H(x, u, \dots, D^{m-1} u) = 0$，则称为半线性的。
3. 如果方程在$m$阶导数上是线性的，就称它为**拟线性方程**：这些导数的系数为$a_\alpha(x, u, \dots, D^{m-1} u)$，其余各项只含阶数至多为$m - 1$的导数。
4. 如果它不是拟线性的，则称为完全非线性。
:::

线性方程是半线性的，半线性方程是拟线性的。

::: example ex:pcl-linearity (四个例子)
方程$x u_{xx} + y^2 u_y = u$是线性的、齐次的，阶为$2$。方程$u_t = u_{xx} + u^2$是半线性的，阶为$2$，因为平方项中不含$2$阶导数。方程$u_t + u u_x = 0$是拟线性的，阶为$1$，但不是半线性的，因为$u_x$项的系数中含有$u$。方程$u_x^2 + u_y^2 = 1$是完全非线性的，阶为$1$。
:::

把线性方程写成$Lu = f$。若$Lu = f$且$Lv = g$，则对所有常数$\alpha$和$\beta$，都有$L(\alpha u + \beta v) = \alpha f + \beta g$成立。因此，$Lu = 0$的解构成一个向量空间，而$Lu = f$的任意两个解之差是$Lu = 0$的一个解。因此，如果零数据只给出解$0$，那么这个线性问题至多有一个解。

::: check chk:pcl-opening
1. 找出所有满足$u_y = 2y$的$u \in C^1(\mathbb{R}^2)$。直线$y = x$上的哪些数据能确定其中一个解？
2. $u_t + u_{xxx} + u u_x = 0$的阶和类型是什么？
3. 函数$u$和$v$都是$u_t + u u_x = 0$的解。$u + v$也一定是它的解吗？
:::
