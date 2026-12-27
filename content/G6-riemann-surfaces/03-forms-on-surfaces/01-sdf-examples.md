---
title: 四个微分
---

沿路径的积分$\int f(z) \, dz$在代换下会发生变化。如果$z = T(w)$，则$f(z) \, dz = f(T(w)) \, T'(w) \, dw$。因此，在曲面上需要积分的对象不是函数，而是在每张坐标图中表达为$f(z) \, dz$的表达式，并且在不同坐标图之间遵循这一代换规则。本节先给出四个这样的对象，然后再给出一般定义。

## 规则

本节中，黎曼面上的微分$X$是这样一个规则：在坐标图$z$的每一个坐标图中，它给出一个表达式$f(z) \, dz$，该表达式在$f$上是亚纯的。这些表达式必须在两个坐标图$z$和$w$的重叠区域上一致，且
$$ f(z) \, dz = g(w) \, dw \quad \text{means} \quad g(w) = f(z(w)) \, \frac{dz}{dw} . $$ {#eq:sdf-substitution}
第三节通过G4的形式使这一点变得精确。因子$dz/dw$是全纯的且没有零点，因为过渡映射的导数非零。因此$f$和$g$在每一点处具有相同的阶数，可以有意义地谈论微分的零点和极点。

## 环面与球面

设$\Lambda \subset \mathbb{C}$为一个晶格。$\mathbb{C}/\Lambda$的坐标图是商映射的局部逆，且在重叠区域的每个连通部分上，两个坐标图相差一个常数$\lambda \in \Lambda$（@ex:rsurf-torus）。由于$d(z + \lambda) = dz$，表达式$dz$在所有这些坐标图中相同。

::: proposition prop:sdf-torus-dz (在环面上的微分 $dz$) {lean="none: this library has only the lattice, not the torus as a complex manifold"}
微分$dz$从$\mathbb{C}$下降到$\mathbb{C}/\Lambda$上的微分，既无零点也无极点。$\mathbb{C}/\Lambda$上无极点的微分都是$c \, dz$，其中$c \in \mathbb{C}$为常数。
:::

::: proof
第一个结论是上面的注记。设$\omega$是一个无极点微分。在环面$\omega = f \, dz$的坐标图中，由$dz/dw = 1$和@eq:sdf-substitution可知，函数$f$在重叠区域上一致。因此$f$是$\mathbb{C}/\Lambda$上的全纯函数，由@thm:rsurf-compact-constant知它是常数。
:::

在球面上，相同的表达式以另一种方式表现。

::: proposition prop:sdf-sphere-dz (球面上的微分 $dz$)
微分$dz$从$\mathbb{C}$延拓为$\mathbb{P}^1$上的微分。在$\infty$处的坐标图$w = 1/z$中，它是
$$ dz = - \frac{dw}{w^2} , $$ {#eq:sdf-sphere-dz}
所以它没有零点，只有一个二阶极点位于$\infty$（@fig:sdf-sphere-pole）。在$\mathbb{P}^1$上唯一没有极点的微分是$0$。
:::

::: proof
由$z = 1/w$得$dz/dw = -1/w^2$，即@eq:sdf-sphere-dz。设$f(z) \, dz$在$\mathbb{P}^1$上无极点。则$f$是整函数，且$-f(1/w)/w^2$在$w = 0$附近解析。因此$|f(1/w)| \le C |w|^2$在$0$附近成立，即$|f(z)| \le C/|z|^2$对大的$|z|$成立。由利奥维尔定理（@thm:cif-liouville）知$f$为常数，该常数为$0$。
:::

::: lean prop:sdf-sphere-dz
:::

::: figure fig:sdf-sphere-pole {fig=g6-sdf-sphere-pole width=0.85}
微分$dz$在$\infty$附近。在每一点，箭头表示$v$的方向，沿此方向$dz$取正实数值。（a）在坐标图$z$中，所有箭头都平行。（b）在坐标图$w = 1/z$中，$w = r e^{i\theta}$处的箭头角度为$2\theta + \pi$，因此它绕$w = 0$转一圈时方向转了两次。
:::

## y² = x⁵ − 1 上的两个微分

设$X$为第1.7节中的紧致曲面$y^2 = x^5 - 1$，其上有一个点$\infty$对应于$x = \infty$。在$X$上，函数$x$和$y$是亚纯的，且$2 y \, dy = 5 x^4 \, dx$。

::: example ex:sdf-genus-two ($dx/y$ 和 $x \, dx/y$)
在满足 $y \neq 0$ 的点处，函数 $x$ 是一个坐标图，因此 $dx/y$ 在该点处既没有极点也没有零点。在 $x^5 - 1$ 的一个根 $a$ 处，由 @eq:rsurf-branch-chart 可知，函数 $y$ 在 $(a, 0)$ 附近是一个坐标图，并且 $dx/y = 2 \, dy/(5 x^4)$。这里 $x$ 在 $a \neq 0$ 附近，所以同样既没有极点也没有零点。$dx/y$ 的分母 $y$ 在 $(a, 0)$ 处为零，但 $dx$ 在该处也为零。

在$\infty$处，使用@eq:rsurf-second-chart中的坐标图$v$，其中$x = 1/u$，$y = v/u^3$，$v^2 = u - u^6$。于是$dx = -du/u^2$和$2 v \, dv = (1 - 6 u^5) \, du$，因此
$$ \frac{dx}{y} = - \frac{u \, du}{v} = - \frac{2 u \, dv}{1 - 6 u^5} , \qquad \frac{x \, dx}{y} = - \frac{du}{v} = - \frac{2 \, dv}{1 - 6 u^5} . $$ {#eq:sdf-genus-two-infinity}
由于$u = v^2 + \cdots$，第一个在$\infty$处有二重零点，第二个在那里既无零点也无极点。因此两个微分形式在$X$上均无极点。$dx/y$的唯一零点是位于$\infty$的二重零点。$x \, dx/y$的零点位于$x = 0$，即两点$(0, i)$和$(0, -i)$，均为单零点（@fig:sdf-zeros-poles）。
:::

::: figure fig:sdf-zeros-poles {fig=g6-sdf-zeros-poles width=0.9}
画成平面展开图的$y^2 = x^5 - 1$曲面，右侧为$\infty$；坐标轴为$x$。叉号是$x^5 - 1$的五个根，两片在那里相接。（a）$dx/y$有一个二重零点，位于$\infty$上方的唯一点。（b）$x \, dx/y$有两个单零点，即$x = 0$上方的两点$(0, \pm i)$。两者都没有极点。
:::

若$c_0 \, dx/y + c_1 x \, dx/y = 0$，则$c_0 + c_1 x = 0$在无穷多个点处成立，因此$c_0 = c_1 = 0$。所以我们找到了$0$、$1$和$2$三个在亏格为$0$、$1$和$2$的曲面上无极点的独立微分。

::: check chk:sdf-examples
1. 在坐标图$w = 1/z$中写出$\mathbb{P}^1$上的$z \, dz$和$dz/z$，并求它们的零点和极点。
2. 求$x^2 \, dx/y$在$y^2 = x^5 - 1$上的零点和极点。
3. 设 $\Lambda' = 2 \Lambda$。映射 $F \colon \mathbb{C}/\Lambda \to \mathbb{C}/\Lambda'$、$[z] \mapsto [2z]$ 是双全纯的。代换 $z' = 2z$ 将 $dz'$ 上的微分变换为 $\mathbb{C}/\Lambda$ 上的何种微分？
:::
