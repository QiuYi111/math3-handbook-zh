---
title: 帧
---

短时变换用比采样点更多的数值来描述一个记录。本节研究希尔伯特空间中这类向量系统。最简单的例子出现在平面中：三个单位向量
$$ \varphi_1 = (1, 0) , \qquad \varphi_2 = \Big( {-\tfrac12}, \tfrac{\sqrt3}{2} \Big) , \qquad \varphi_3 = \Big( {-\tfrac12}, -\tfrac{\sqrt3}{2} \Big) $$ {#eq:tfrq-mercedes}
在$120$度方向上。对$f = (x, y)$，三个内积分别是$x$和$-\frac x2 \pm \frac{\sqrt3}{2} y$，它们的平方和为$\frac32 (x^2 + y^2)$。所以三个系数承载了$f$的能量，除去因子$\frac32$。

::: definition def:tfrq-frame (框架)
设$\mathcal{H} \neq \{0\}$为希尔伯特空间，$I$为可数集。若存在数$0 < A \le B < \infty$使得下式成立，则$\mathcal{H}$中的族$(\varphi_n)_{n \in I}$称为**希尔伯特空间的框架**：
$$ A \lVert f \rVert^2 \le \sum_{n \in I} |\langle \varphi_n, f \rangle|^2 \le B \lVert f \rVert^2 \quad \text{for all } f \in \mathcal{H} . $$ {#eq:tfrq-frame}
数值$A$和$B$是框架界。若$A = B$成立，则该框架为**紧框架**。
:::

::: lean def:tfrq-frame
:::

正交归一基是满足$A = 1$的紧框架。上面三个向量是满足$A = \frac32$的紧框架。周期为$L$的记录@def:tfrq-discrete-stft的表，保存的是内积$\langle \varphi_{m, k}, x \rangle$，其中$\varphi_{m, k}[n] = \overline{w[n - mH]} \, e^{2\pi i k (n - mH)/N}$。用@sec:tfrq-discrete中的数$c[n]$，这些向量的界为$N \min c$和$N \max c$。族$e_1, \frac12 e_2, \frac13 e_3, \dots$在$\ell^2$中不是框架，尽管只有$0$与它全部正交：$e_n$的系数平方为$\frac{1}{n^2}$，所以没有$A > 0$能成立。

## 帧算子

设$(\varphi_n)$是界为$A$、$B$的框架。分析映射$\Phi f = (\langle \varphi_n, f \rangle)_{n \in I}$从$\mathcal{H}$到$\ell^2(I)$，且$\lVert \Phi f \rVert \le \sqrt B \lVert f \rVert$。若$c \in \ell^2(I)$只有有限个非零项，则$\langle \Phi^* c, f \rangle = \langle c, \Phi f \rangle = \sum_n \overline{c_n} \langle \varphi_n, f \rangle$，于是
$$ \Phi^* c = \sum_{n \in I} c_n \varphi_n , \qquad \Phi^* \Phi f = \sum_{n \in I} \langle \varphi_n, f \rangle \, \varphi_n . $$ {#eq:tfrq-frame-operator}
由于$\Phi^*$有界，第一个级数对所有$c \in \ell^2(I)$都收敛，无论顺序如何。算子$\Phi^* \Phi$称为*帧算子*。它为自伴算子，且@eq:tfrq-frame表明$A \lVert f \rVert^2 \le \langle f, \Phi^* \Phi f \rangle \le B \lVert f \rVert^2$。

框架算子是可逆的。由柯西-施瓦茨不等式$\lVert \Phi^* \Phi f \rVert \ge A \lVert f \rVert$，可知它是一一对应的，且其像空间是闭合的（@thm:bop-closed-range）。与像空间正交的向量在$(\Phi^* \Phi)^* = \Phi^* \Phi$的核中，因此它是$0$。故像空间是$\mathcal{H}$，其逆算子的范数至多为$\frac1A$。

::: theorem thm:tfrq-dual-frame (对偶框架) {lean="none: Mathlib has no frame operator with its inverse and the dual frame in a Hilbert space"}
设$(\varphi_n)$是一个框架，其界为$A$、$B$，且设$\tilde\varphi_n = (\Phi^* \Phi)^{-1} \varphi_n$。

1. $(\tilde\varphi_n)$是一个框架，其界为$\frac1B$、$\frac1A$，且对所有$f \in \mathcal{H}$
$$ f = \sum_{n \in I} \langle \tilde\varphi_n, f \rangle \, \varphi_n = \sum_{n \in I} \langle \varphi_n, f \rangle \, \tilde\varphi_n . $$ {#eq:tfrq-dual}
2. 若$f = \sum_n c_n \varphi_n$，其中$c \in \ell^2(I)$，则
$$ \sum_{n \in I} |c_n|^2 = \sum_{n \in I} |\langle \tilde\varphi_n, f \rangle|^2 + \sum_{n \in I} |c_n - \langle \tilde\varphi_n, f \rangle|^2 . $$ {#eq:tfrq-least}
:::

::: proof
设$T = \Phi^* \Phi$。它的逆是自伴的，所以$\langle \tilde\varphi_n, f \rangle = \langle \varphi_n, T^{-1} f \rangle$。因此系数$\tilde c = (\langle \tilde\varphi_n, f \rangle)_n$满足$\tilde c = \Phi T^{-1} f$，且$\Phi^* \tilde c = T T^{-1} f = f$，这是@eq:tfrq-dual中的第一个和。第二个是$T^{-1} \Phi^* \Phi f = f$，其中$T^{-1}$被移到求和中。

对于上界，$\lVert \tilde c \rVert^2 = \langle T^{-1} f, \Phi^* \Phi T^{-1} f \rangle = \langle T^{-1} f, f \rangle \le \frac1A \lVert f \rVert^2$。对于下界，取$h = T^{-1} f$。形式$\langle u, T v \rangle$是一个内积，所以由它的柯西-施瓦茨不等式可得
$$ \lVert f \rVert^4 = |\langle f, T h \rangle|^2 \le \langle f, T f \rangle \, \langle h, T h \rangle \le B \lVert f \rVert^2 \, \langle T^{-1} f, f \rangle . $$
因此 $\lVert \tilde c \rVert^2 \ge \frac1B \lVert f \rVert^2$。

在第二部分，$\Phi^*(c - \tilde c) = f - f = 0$。所以$\langle c - \tilde c, \Phi u \rangle = 0$对所有$u \in \mathcal{H}$成立，特别对$u = T^{-1} f$成立，其中$\Phi u = \tilde c$。所以$c - \tilde c$与$\tilde c$正交，而@eq:tfrq-least就是勾股定理。
:::

族$(\tilde\varphi_n)$称为**对偶框架**。在所有能够重构$f$的系数中，来自对偶框架的系数能量最小。对于紧框架，$\Phi^* \Phi = A$，所以$\tilde\varphi_n = \frac1A \varphi_n$，且
$$ f = \frac1A \sum_{n \in I} \langle \varphi_n, f \rangle \, \varphi_n . $$ {#eq:tfrq-tight}

::: example ex:tfrq-dual (三个向量的对偶)
设$\varphi_1 = (1, 0)$、$\varphi_2 = (0, 1)$和$\varphi_3 = (1, 1)$。$f = (x, y)$的系数的平方和为$x^2 + y^2 + (x + y)^2$，框架算子的矩阵为
$$ \Phi^* \Phi = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} , \qquad (\Phi^* \Phi)^{-1} = \frac13 \begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix} . $$
它的特征值$1$和$3$是最佳框架界。对偶框架是
$$ \tilde\varphi_1 = \Big( \frac23, -\frac13 \Big) , \qquad \tilde\varphi_2 = \Big( {-\frac13}, \frac23 \Big) , \qquad \tilde\varphi_3 = \Big( \frac13, \frac13 \Big) . $$
对于$f = (2, 1)$，对偶系数为$1, 0, 1$，且$1 \cdot \varphi_1 + 1 \cdot \varphi_3 = (2, 1)$。它们的能量是$2$。系数$2, 1, 0$也重构$f$，能量为$5 = 2 + 3$，如@eq:tfrq-least所示。对偶框架的最佳界为$\frac13$和$1$（@fig:tfrq-frames）。
:::

::: figure fig:tfrq-frames {fig=c6-tfrq-frames width=0.9}
左：三个单位向量构成的角度为$120$度的紧框架。右：框架$(1, 0)$、$(0, 1)$、$(1, 1)$（细箭头）及其对偶框架（粗箭头）。
:::

## 用框架算子求解

在高维空间中，我们不想求$\Phi^* \Phi$的逆。我们沿误差方向逐步修正。

::: algorithm alg:tfrq-frame (用框架算子求解)
1. 输入：框架$(\varphi_n)$，其界为$A$、$B$；向量$h$；数$K$
2. 令$u = 0$
3. 重复$K$次：将$u$替换为$u + \frac{2}{A + B} \big( h - \sum_n \langle \varphi_n, u \rangle \, \varphi_n \big)$
4. 返回$u$和数$\langle \varphi_n, u \rangle$
:::

```go file=examples/C6/timefreq/timefreq.go region=frame
for range K {
    r := append([]float64(nil), h...)
    for _, p := range phi {
        q := dot(p, u)
        for i := range r {
            r[i] -= q * p[i]
        }
    }
    for i := range u {
        u[i] += 2 / (a + b) * r[i]
    }
}
for n, p := range phi {
    c[n] = dot(p, u)
}
return u, c
```

::: proposition prop:tfrq-frame-algorithm (收敛速率) {lean="none: the rate of the frame algorithm needs the frame operator and the spectral bound of a self-adjoint operator between A and B, which Mathlib does not combine in this form"}
设$u_K$为@alg:tfrq-frame的结果，设$u$为$\Phi^* \Phi u = h$的解。则
$$ \lVert u - u_K \rVert \le \Big( \frac{B - A}{B + A} \Big)^K \lVert u \rVert . $$ {#eq:tfrq-frame-rate}
:::

每一步都将误差乘以$I - \frac{2}{A + B} \Phi^* \Phi$。对于单位向量$f$，数值$\langle f, (I - \frac{2}{A + B} \Phi^* \Phi) f \rangle$介于$-\frac{B - A}{B + A}$和$\frac{B - A}{B + A}$之间。@exr:tfrq-frame-algorithm完成证明。

该算法有两种用途。如果已知系数$\langle \varphi_n, f \rangle$，就取$h = \sum_n \langle \varphi_n, f \rangle \varphi_n = \Phi^* \Phi f$，则$u_K$趋于$f$。如果已知$f$，就取$h = f$。则$u_K$趋于$(\Phi^* \Phi)^{-1} f$，返回的数趋于对偶系数$\langle \tilde\varphi_n, f \rangle$。对于@ex:tfrq-dual，因子是$\frac{3 - 1}{3 + 1} = \frac12$。取$h = \Phi^* \Phi f = (5, 4)$时，程序给出$(2.5, 2)$、$(1.5, 0.75)$、$(2.125, 1.25)$，每个误差都是前一个的一半。

::: check chk:tfrq-frames
1. $(1, 0)$、$(1, 0)$、$(0, 1)$是$\mathbb{R}^2$的框架吗？它是紧框架吗？
2. 一个紧框架具有 $A = 2$。它的对偶框架是什么？
3. 对于界为$9$和$11$的框架，需要多少步@alg:tfrq-frame才能使误差缩小为原来的$10^{-6}$倍？
:::
