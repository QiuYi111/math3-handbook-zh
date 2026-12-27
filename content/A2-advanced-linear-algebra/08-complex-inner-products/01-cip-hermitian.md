---
title: 埃尔米特内积
---

在$\mathbb{R}^n$中，向量的长度来自点积。在$\mathbb{C}^n$中，同样的公式立刻失效。向量$(1, i)$给出$1 \cdot 1 + i \cdot i = 0$，向量$(1, 2i)$给出$1 - 4 = -3$，因此“平方长度”可以为0或负数。对一个复数，到0的平方距离不是$z^2$，而是$|z|^2 = \overline{z} z$。因此，在$\mathbb{C}^n$中给出长度的乘积必须对两个向量中的一个取共轭。本节找出这个乘积的规则，并把它写成定义。

## $\mathbb{C}^n$的内积

对$\mathbb{C}^n$中的$z$和$w$，令
$$ \langle z, w \rangle = \overline{z_1} w_1 + \overline{z_2} w_2 + \dots + \overline{z_n} w_n . $$ {#eq:cip-standard}
然后 $\langle z, z \rangle = |z_1|^2 + \dots + |z_n|^2$，在 $z \neq 0$时为正。共轭作用于第一个向量，因此乘积在第二个位置上是线性的。交换两个向量会共轭每一项，所以 $\langle w, z \rangle = \overline{\langle z, w \rangle}$。

::: example ex:cip-c2 ($\mathbb{C}^2$的计算)
取$z = (1 + i, 1 + 2i)$和$w = (3, 1 - i)$。$z$中各项的共轭是$1 - i$和$1 - 2i$，所以
$$ \langle z, w \rangle = (1 - i) \cdot 3 + (1 - 2i)(1 - i) = (3 - 3i) + (-1 - 3i) = 2 - 6i . $$
另一种顺序是$\langle w, z \rangle = 3(1 + i) + (1 + i)(1 + 2i) = (3 + 3i) + (-1 + 3i) = 2 + 6i$，$\langle z, w \rangle$的共轭。$z$的长度来自$\langle z, z \rangle = |1 + i|^2 + |1 + 2i|^2 = 2 + 5 = 7$，所以$\lVert z \rVert = \sqrt 7$。
:::

@fig:cip-c2-vector把$z$画成两个箭头，分别位于每个输入的复平面内，并画出$iz$。在$\mathbb{R}^4$中看，向量$z$和$iz$互相垂直。但$\langle z, iz \rangle = i\langle z, z \rangle = 7i$：复内积把$iz$视为$z$的倍数。

::: figure fig:cip-c2-vector {fig=a2-cip-c2-vector width=0.9}
$\mathbb{C}^2$中的向量$z = (1 + i, 1 + 2i)$画成两个彩色箭头，分别位于每个输入的复平面内。虚线箭头表示$iz = (-1 + i, -2 + i)$：每个箭头转过四分之一圈，长度不变。在$\mathbb{R}^4$中看，$z$和$iz$互相垂直，但$\langle z, iz \rangle = 7i$。
:::

用矩阵表示，把第$(\overline{z_1}, \dots, \overline{z_n})$行的行向量记为$z^*$。于是$\langle z, w \rangle = z^* w$，即一行乘以一列。这取代了A1中的公式$\mathbf{u} \cdot \mathbf{v} = \mathbf{u}^{\mathsf T}\mathbf{v}$。

## 定义

我们把@eq:cip-standard的三个性质作为定义。

::: definition def:cip-hermitian-inner-product (埃尔米特内积)
设$V$是$\mathbb{C}$上的向量空间。**$V$上的埃尔米特内积**把$V$中的每一对向量$u$、$v$对应到复数$\langle u, v \rangle$，使得对$V$中的任意$u$、$v$、$w$和任意复数$c$，都有：

1. $\langle u, v + w \rangle = \langle u, v \rangle + \langle u, w \rangle$ 和 $\langle u, cv \rangle = c\langle u, v \rangle$（第二个槽的线性性）；
2. $\langle v, u \rangle = \overline{\langle u, v \rangle}$（共轭对称性）；
3. $\langle v, v \rangle \ge 0$，并且仅当$v = 0$时$\langle v, v \rangle = 0$（正定性）。

一个**复内积空间**是定义在$\mathbb{C}$上的向量空间，并配备一个埃尔米特内积。$v$的长度是$\lVert v \rVert = \sqrt{\langle v, v \rangle}$，当$\langle u, v \rangle = 0$成立时，$u$与$v$互相正交。
:::

::: lean def:cip-hermitian-inner-product
:::

规则2结合$u = v$得到$\langle v, v \rangle = \overline{\langle v, v \rangle}$，因此$\langle v, v \rangle$是实数，且规则3成立。规则1与规则2共同决定了第一个槽中的行为：
$$ \langle u + w, v \rangle = \langle u, v \rangle + \langle w, v \rangle, \qquad \langle cu, v \rangle = \overline{c}\,\langle u, v \rangle . $$ {#eq:cip-first-slot}
对于第二个公式，$\langle cu, v \rangle = \overline{\langle v, cu \rangle} = \overline{c}\,\overline{\langle v, u \rangle} = \overline{c}\langle u, v \rangle$。具有这两个性质的映射称为[共轭线性]{.idx}的。一个在两个向量中，对一个位置线性、对另一个位置共轭线性的函数，称为[半双线性]{.idx}的。

当每一个向量和每一个标量都是实数时，共轭不起作用。此时三条规则即为实内积的规则（@def:inner-product，A1）。因此，本章中不使用$i$的每一个证明也适用于$\mathbb{R}$。

::: check chk:cip-first-slot
设 $\langle u, v \rangle = 2 + i$。求 $\langle iu, v \rangle$、$\langle u, iv \rangle$ 和 $\langle v, u \rangle$。
:::

## 共轭转置

对于矩阵，共轭行$z^*$具有一般形式。

::: definition def:cip-conjugate-transpose (共轭转置)
$A$的**共轭转置**是一个$m \times n$复矩阵，它是$n \times m$矩阵$A^*$，其元素为$(A^*)_{jk} = \overline{a_{kj}}$。它是$A$的转置，再将每个元素取共轭。
:::

::: lean def:cip-conjugate-transpose
:::

例如，
$$ A = \begin{pmatrix} 1 & i \\ 2 - i & 3 \end{pmatrix}, \qquad A^* = \begin{pmatrix} 1 & 2 + i \\ -i & 3 \end{pmatrix} . $$
对于实矩阵，$A^* = A^{\mathsf T}$。转置的规则仍然成立，但标量会取共轭：
$$ (A + B)^* = A^* + B^*, \quad (cA)^* = \overline{c}A^*, \quad (AB)^* = B^*A^*, \quad (A^*)^* = A . $$
共轭转置把一个矩阵从内积的一个位置移到另一个位置。对于大小为$m \times n$的$A$，当$z$属于$\mathbb{C}^n$、$w$属于$\mathbb{C}^m$时，
$$ \langle Az, w \rangle = (Az)^* w = z^* A^* w = \langle z, A^*w \rangle . $$ {#eq:cip-move}
@sec:cip-adjoint将@eq:cip-move变为线性映射的伴随。

## 更多的内积

::: example ex:cip-weighted (加权内积)
设$p_1, \dots, p_n$为正实数。则$\langle z, w \rangle_p = p_1\overline{z_1}w_1 + \dots + p_n\overline{z_n}w_n$是$\mathbb{C}^n$上的埃尔米特内积。规则2要求每个$p_k$为实数，规则3要求每个$p_k$为正数。
:::

::: example ex:cip-functions (圆周上的复函数)
设$V$是所有满足$f(0) = f(2\pi)$的连续函数$f : [0, 2\pi] \to \mathbb{C}$组成的空间。这样的函数可以写成$f = g + ih$，其中$g$和$h$是实值连续函数，它的积分为$\int f = \int g + i\int h$。令
$$ \langle f, g \rangle = \frac{1}{2\pi}\int_0^{2\pi} \overline{f(x)}\,g(x)\,dx . $$ {#eq:cip-integral}
规则1和规则2由积分的规则推出。对于规则3，$\langle f, f \rangle = \frac{1}{2\pi}\int_0^{2\pi} |f(x)|^2\,dx$，而对连续函数类似A1的论证表明，当$f \neq 0$时这个值为正。对于整数$k$，函数$e_k(x) = e^{ikx}$属于$V$。当$j \neq k$时，
$$ \langle e_j, e_k \rangle = \frac{1}{2\pi}\int_0^{2\pi} e^{-ijx}e^{ikx}\,dx = \frac{1}{2\pi}\left[\frac{e^{i(k - j)x}}{i(k - j)}\right]_0^{2\pi} = 0, $$
因为$e^{2\pi i(k - j)} = 1$。当$j = k$时，被积函数为1，所以$\langle e_k, e_k \rangle = 1$。函数$e_k$是标准正交的，@sec:cip-fourier就建立在这一事实上。
:::

## 槽位的另一种顺序

许多书把共轭放在第二个向量上，Axler [@axler2024] 和 Halmos [@halmos1958] 就是其中的例子。它们的乘积$(u, v)$在第一个位置上是线性的，且$(u, v) = \langle v, u \rangle$。我们选择第二个位置共有三个原因。物理学沿用 Dirac [@dirac1939] 的写法，把共轭放在左边，写作$\langle u | v \rangle$。Lean 库 Mathlib 也采用相同的顺序。并且$\langle z, w \rangle = z^*w$可以从左到右读。

::: pitfall pit:cip-order (混合两种顺序)
在采用另一种顺序的书里，$(cu, v) = c\,(u, v)$。如果不加修改地照抄，就会写成$\langle cu, v \rangle = c\langle u, v \rangle$，而当$c = i$时这是错误的。抄写公式之前，先把每个$(x, y)$改写成$\langle y, x \rangle$。
:::

## 计算内积

本书的 Go 包`cmat`将复向量表示为`complex128`的切片。函数`Inner`计算@eq:cip-standard，其中第一个参数取共轭。

```go file=examples/A2/cmat/cmat.go region=inner
var s complex128
for k := range u {
    s += cmplx.Conj(u[k]) * v[k]
}
return s
```

包的测试检查@ex:cip-c2、线性规则和@eq:cip-move在随机输入上的表现。
