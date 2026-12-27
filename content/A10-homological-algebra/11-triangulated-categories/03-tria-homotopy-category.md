---
title: 同伦范畴是三角范畴
---

## 定理

设$\mathcal{A}$为加法范畴。在$\mathsf{K}(\mathcal{A})$中，若一个三角形在$\mathsf{K}(\mathcal{A})$中同构于锥三角形，则称它为区分三角形。
$$ A \xrightarrow{\ f\ } B \xrightarrow{\ \iota\ } \operatorname{cone}(f) \xrightarrow{\ \pi\ } A[1] $$
如@eq:lexh-triangle所示。

::: theorem thm:tria-homotopy-category (同伦范畴)
配上复形的移位和这些区分三角形，$\mathsf{K}(\mathcal{A})$是三角范畴。$\mathsf{K}^+(\mathcal{A})$、$\mathsf{K}^-(\mathcal{A})$和$\mathsf{K}^b(\mathcal{A})$也如此。
:::

::: proof
*TR1.* 这个类在同构下封闭，且每个态射都有锥三角形。由@ex:lexh-cones，$\operatorname{cone}(1_A)$是可缩的，所以$1_A$的锥三角形与$A \xrightarrow{1} A \to 0 \to A[1]$同构。

*TR2.* 若$(u, v, w)$同构于锥三角形，则$(v, w, -u[1])$同构于它的旋转，而旋转由@thm:lexh-rotation是区分的。反之，设$(v, w, -u[1])$是区分的。再转两次，$(-u[1], -v[1], -w[1])$是区分的。所以存在同构$(a, b, c)$，从这个三角形到锥三角形$(g, \iota, \pi)$。于是$(a, b, -c)$是从$(u[1], v[1], w[1])$到$(-g, \iota, \pi)$的同构。将其移位$-1$。由于$\operatorname{cone}(g)[-1] = \operatorname{cone}(-g[-1])$，且$\iota$和$\pi$相同，三角形$(u, v, w)$同构于$-g[-1]$的锥三角形。

*TR3.* 只需处理$f\colon A \to B$和$f'\colon A' \to B'$的两个锥三角形。设$bf - f'a = ds + sd$满足$s^i\colon A^i \to B'^{i-1}$。令
$$ c(x, y) = (ax,\ by + sx) . $$ {#eq:tria-fill}
于是$cd(x, y) - dc(x, y) = (0,\ bfx - sdx - f'ax - dsx) = 0$，所以$c$是复形的态射。又有$c\iota = \iota' b$和$\pi' c = a[1]\pi$。

*TR4.* 我们对@prop:tria-five只用了 TR1 到 TR3。由它的证明，@eq:tria-three中的三个三角形同构于锥三角形，且前两个对象上的同构是恒等。所以设$u\colon X \to Y$和$v\colon Y \to Z$是复形的态射，满足$P = \operatorname{cone}(u)$、$R = \operatorname{cone}(vu)$和$Q = \operatorname{cone}(v)$。令
$$ f(x, y) = (x,\ vy), \qquad g(x, z) = (ux,\ z) . $$ {#eq:tria-octahedron-maps}
两者都与微分交换。@eq:tria-octahedron中的四个方程对复形的态射成立。第三个映射是$h = i[1]q\colon Q \to P[1]$，其中$h(y, z) = (0, y)$。

我们比较$(f, g, h)$与$f$的锥三角形$(f, \iota, \pi)$。复形$\operatorname{cone}(f)$的元素是$(x', y', x, z)$，其中$(x', y')$来自$P[1]$，$(x, z)$来自$R$。它的微分是
$$ d(x', y', x, z) = \bigl(dx',\ -ux' - dy',\ x' - dx,\ vy' + vux + dz\bigr) . $$
令
$$ \psi(x', y', x, z) = (y' + ux,\ z), \qquad \sigma(y, z) = (0, y, 0, z) . $$ {#eq:tria-octahedron-inverse}
于是$\psi$和$\sigma$是从$\operatorname{cone}(f)$到$Q$的复形态射。对$\psi$，$\psi d$和$d\psi$都给出$(-dy' - udx,\ vy' + vux + dz)$。对$\sigma$，$\sigma d$和$d\sigma$都给出$(0, -dy, 0, vy + dz)$。有$\psi\sigma = 1$。取$H(x', y', x, z) = (x, 0, 0, 0)$得到
$$ \begin{aligned} (dH + Hd)(x', y', x, z) &= (dx,\ -ux,\ x,\ 0) + (x' - dx,\ 0,\ 0,\ 0) \\ &= (x', -ux, x, 0) = (1 - \sigma\psi)(x', y', x, z) . \end{aligned} $$
所以$\psi$是同伦等价。最后，$\psi\iota = g$和$\pi\sigma = h$。所以$(1, 1, \psi)$是从$f$的锥三角形到$(f, g, h)$的同构，在$\mathsf{K}(\mathcal{A})$中。

有界复形的锥在同一侧有界，所以该证明对三个子范畴都成立。
:::

::: lean thm:tria-homotopy-category
:::

八面体对满足严格等式的复形成立。只有最后一步需要同伦。

## 两个例子

::: example ex:tria-octahedron (乘以2和乘以3)
设$u = 2$和$v = 3$作用于$\mathbb{Z}$，次数为$0$。第三个对象是复形$P_n = (\mathbb{Z} \xrightarrow{n} \mathbb{Z})$，处在次数$-1$和$0$，分别对应$n = 2$、$3$和$6$。由@eq:tria-octahedron-maps，先取次数$-1$的分量，
$$ P_2 \xrightarrow{\ f = (1, 3)\ } P_6 \xrightarrow{\ g = (2, 1)\ } P_3 \xrightarrow{\ h\ } P_2[1] . $$
在$H^0$上这是$0 \to \mathbb{Z}/2 \xrightarrow{3} \mathbb{Z}/6 \to \mathbb{Z}/3 \to 0$。映射$h$是从$P_3^{-1} = \mathbb{Z}$到$P_2^0 = \mathbb{Z}$的$1$。从$0$到$h$的同伦是一对整数，满足$h = 3s^0 - 2s^{-1}$，且$s^0 = s^{-1} = 1$可行。所以$h = 0$在$\mathsf{K}(\mathsf{Ab})$中，且由@prop:tria-mono-splits得$P_6 \cong P_2 \oplus P_3$。这就是$\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$。

对于$u = v = 2$，条件是$1 = 2s^0 - 2s^{-1}$，它无解。所以$h \neq 0$，且$P_4$不是$P_2 \oplus P_2$。
:::

::: example ex:tria-vector-spaces (向量空间，移位为恒等)
设$k$为域，设$\mathcal{T} = \mathsf{Vect}_k$，且设$X[1] = X$。若$X \xrightarrow{u} Y \xrightarrow{v} Z \xrightarrow{w} X$在$Y$、$Z$和$X$处正合，则称它是区分的。这是一个三角范畴。

要看出这一点，取*周期复形*：空间$C$，带一个映射$d\colon C \to C$，且$d^2 = 0$。移位是$(C, -d)$，同伦是$ds + sd$。上面的证明中没有符号依赖于次数，所以周期复形也给出一个三角范畴。每个$C$都是$H(C) = \ker d/\operatorname{im} d$与一个可缩复形的直和。所以$H$是到$\mathsf{Vect}_k$的等价，且移位变成恒等。$u\colon X \to Y$的锥上同调是$\ker u \oplus \operatorname{coker} u$。$u$上的正合三角形正是同构于$X \to Y \to \operatorname{coker} u \oplus \ker u \to X$的那些。
:::

第二个例子的对象中没有复形。三角范畴是带有额外结构的范畴，这种结构并不记得它来自何处。@exr:tria-no-model的范畴根本不由任何复形得到。

## 三个圆锥

::: algorithm alg:tria-octahedron (第四个三角形)
输入：向量空间的有界复形$X$、$Y$、$Z$（定义在$\mathbb{F}_p$上），以及$u$和$v$的矩阵。输出：三角形$(f, g, h)$，以及将它与$f$的锥三角进行比较的态射。

1. 用@alg:lexh-cone做出$P$、$R$和$Q$。
2. 根据@eq:tria-octahedron-maps，将$f$、$g$和$h$写成块矩阵。
3. 做出$\operatorname{cone}(f)$，并将$\psi$、$\sigma$和$H$以块矩阵形式写出。
:::

```go file=examples/A10/tria/octahedron.go region=octahedron
    o.F = func(i int) Matrix { // (x, y) -> (x, vy)
        return blocks([]int{X(i + 1), Z(i)}, []int{X(i + 1), Y(i)},
            one(X(i+1)), nil,
            nil, v(i))
    }
    o.G = func(i int) Matrix { // (x, z) -> (ux, z)
        return blocks([]int{Y(i + 1), Z(i)}, []int{X(i + 1), Z(i)},
            u(i+1), nil,
            nil, one(Z(i)))
    }
    o.H = func(i int) Matrix { // (y, z) -> (0, y)
        return blocks([]int{X(i + 2), Y(i + 1)}, []int{Y(i + 1), Z(i)},
            nil, nil,
            one(Y(i+1)), nil)
    }
    o.C = lexh.Cone(o.P, o.R, o.F)
    o.Psi = func(i int) Matrix { // (x', y', x, z) -> (y' + ux, z)
        return blocks([]int{Y(i + 1), Z(i)}, []int{X(i + 2), Y(i + 1), X(i + 1), Z(i)},
            nil, one(Y(i+1)), u(i+1), nil,
            nil, nil, nil, one(Z(i)))
    }
```

测验随机选取$500$个随机对$(u, v)$。它检查所有映射是否都是复形的态射，以及等式@eq:tria-octahedron和$1 - \sigma\psi = dH + Hd$是否成立。

::: check chk:tria-homotopy-category
1. 在 TR3 中，把$bf = f'a$看作复形的态射。证明对$s = 0$给出了哪个$c$？其他$s$的选取会如何改变它？
2. 对$u = 1$和任意的$v$，求$f$、$g$和$h$。
3. 在什么情况下，将$m$和$n$代入$2$和$3$的位置，能使$h = 0$成立于@ex:tria-octahedron中？
:::
