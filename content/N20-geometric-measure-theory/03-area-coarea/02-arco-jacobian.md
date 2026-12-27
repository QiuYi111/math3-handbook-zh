---
title: 雅可比行列式
---

把$\mathbb{R}^n$映到自身的线性映射$L$，会把每个可测集的测度乘以$|\det L|$（@thm:cvar-linear）。如果定义域和目标空间的维数不同，$L$就没有行列式。但乘积$L^{\mathsf T} L$和$L L^{\mathsf T}$中有一个的阶数是对的。

::: definition def:arco-jacobian (雅可比式)
设$L \colon \mathbb{R}^m \to \mathbb{R}^N$是线性的。它的*雅可比*是
$$ J_L = \sqrt{\det L^{\mathsf T} L} \quad \text{if } m \le N , \qquad J_L = \sqrt{\det L L^{\mathsf T}} \quad \text{if } m \ge N . $$ {#eq:arco-jacobian}
设$f$是从$\mathbb{R}^m$的一个开子集到$\mathbb{R}^N$的利普希茨映射。利普希茨映射的**雅可比**是在$f$可微的点处定义的函数$Jf(x) = J_{Df(x)}$。在其他点处我们规定为$Jf(x) = 0$。
:::

两个矩阵都是对称的，特征值都$\ge 0$，所以平方根存在。当$m = N$时，两个公式都给出$|\det L|$；当$L = Df(x)$时，它就是雅可比行列式的绝对值。由拉德马赫定理（@thm:lipf-rademacher），被赋值为任意数$0$的点组成一个测度为$0$的集合。在定义域的任意子集上积分，都察觉不到这个赋值。由@lem:lipf-borel知，函数$Jf$是博雷尔函数。

设$p = \min(m, N)$。若$f$具有常数$L$，则$Df(x)$在@eq:arco-jacobian中对应矩阵的特征值都不超过$|Df(x)|^2 \le L^2$。所以
$$ 0 \le Jf \le L^p . $$ {#eq:arco-jacobian-bound}
另外，$J_L > 0$当且仅当线性映射$L$具有最大可能的秩$p$。

## 余子式的平方

设$m \le N$。柯西-比内公式（@cor:wedge-cauchy-binet）取$L^{\mathsf T}$和$L$时给出
$$ J_L^2 = \sum_S (\det L_S)^2 , $$ {#eq:arco-minors}
其中$S$遍历$N$行中所有$m$元子集，$L_S$是由这些行构成的方阵。当$m \ge N$时，结论同样成立，只是改为遍历列的所有$N$元子集，因为$J_L = J_{L^{\mathsf T}}$。

::: example ex:arco-parallelogram (一个平行四边形的三个影子)
设$L(s, t) = s(1, 0, 1) + t(0, 2, 1)$。单位正方形的像是边长分别为$(1, 0, 1)$和$(0, 2, 1)$的平行四边形，位于@fig:arco-jacobian中。它的矩阵和格拉姆矩阵是
$$ L = \begin{pmatrix} 1 & 0 \\ 0 & 2 \\ 1 & 1 \end{pmatrix} , \qquad L^{\mathsf T} L = \begin{pmatrix} 2 & 1 \\ 1 & 5 \end{pmatrix} , \qquad J_L = \sqrt{10 - 1} = 3 . $$
对行$\{1, 2\}$、$\{1, 3\}$和$\{2, 3\}$，余子式分别为$2$、$1$和$-2$，并且$4 + 1 + 4 = 9$。余子式（不计符号）等于平行四边形在坐标平面上投影的面积。所以@eq:arco-minors是面积版的勾股定理。
:::

::: figure fig:arco-jacobian {fig=n20-arco-jacobian width=0.95}
(a) 单位正方形。(b) 它在映射$L$下的像，映射由@ex:arco-parallelogram定义；这是一个面积为$J_L = 3$的平行四边形。地板上的灰色平行四边形，是它在前两个坐标平面上的投影，面积是$2$，是三个余子式之一。
:::

四种情况反复出现。

- *曲线*，$m = 1$：$Jf = |f'|$，即速率。
- 函数，$N = 1$：$Jf = |Df|$，梯度的长度。
- *图像*：对于$f(x) = (x, u(x))$和$u \colon \mathbb{R}^m \to \mathbb{R}$，余子式是$1$和带符号的偏导数$\partial_i u$。因此$Jf = \sqrt{1 + |Du|^2}$。
- *空间中的曲面*，$m = 2$和$N = 3$：$Jf = \sqrt{|a|^2 |b|^2 - (a \cdot b)^2}$，其中$a = \partial_s f$，$b = \partial_t f$。这是$a \times b$的长度。

::: example ex:arco-plane-maps (平面上的两个映射)
对于$f(r, \theta) = (r \cos \theta, r \sin \theta)$和$r > 0$，$Df$的列向量两两正交，长度分别为$1$和$r$。因此$Jf = r$。

对于$f(z) = z^2$，在$z$处的导数是乘以$2z$，即先作长度为$2|z|$的伸缩，再作旋转。所以$Jf(z) = 4|z|^2$。在单位圆盘上
$$ \int_D Jf = \int_0^{2\pi} \! \int_0^1 4 r^2 \cdot r \, dr \, d\theta = 2 \pi . $$
这是像的面积的两倍，正如我们在@sec:arco-opening中得到的。
:::

## 雅可比行列式衡量像。

::: proposition prop:arco-linear (线性映射下的像)
设$1 \le m \le N$，并设$L \colon \mathbb{R}^m \to \mathbb{R}^N$是线性的。设$S$是$L^{\mathsf T} L$的正平方根。则对所有$v$有$|Lv| = |Sv|$，且$J_L = \det S$。对每个集合$A \subset \mathbb{R}^m$
$$ \mathcal{H}^m(L(A)) = J_L \, |A| . $$ {#eq:arco-linear}
:::

::: proof
由@thm:spec-square-root知平方根存在，且$|Sv|^2 = \langle v, L^{\mathsf T} L v \rangle = |Lv|^2$。由于$\det S \ge 0$和$(\det S)^2 = \det L^{\mathsf T} L$，得$J_L = \det S$。

*映射 $L$ 是单射。* 于是 $S$ 可逆，且对一切 $w \in \mathbb{R}^m$ 有 $|L S^{-1} w| = |w|$。因此 $L S^{-1}$ 是 $\mathbb{R}^m$ 到 $L$ 的像上的线性等距映射，并把 $S(A)$ 映到 $L(A)$。等距映射不改变豪斯多夫测度（@prop:haus-lipschitz），所以由 @thm:hcov-lebesgue 得 $\mathcal{H}^m(L(A)) = \mathcal{H}^m(S(A)) = |S(A)|$。对可测集 $A$，由 @thm:cvar-linear 得 $\det S \, |A|$。对其他任意集合，外测度是 $|U|$ 对所有开集 $U \supset A$ 的下确界，而包含 $S(A)$ 的开集恰是集合 $S(U)$。所以公式对所有 $A$ 成立。

*映射 $L$ 不是单射的。* 那么 $J_L = 0$，且 $L(A)$ 位于一个维数为 $m - 1$ 的线性子空间中。这是一份等距复制品 $\mathbb{R}^{m-1}$，它是可数个测度有限的集合的并集 $\mathcal{H}^{m-1}$。由 @thm:haus-jump 可知其测度 $\mathcal{H}^m$ 为 $0$。
:::

平方根 $S$ 说明了 $J_L$ 这一名称的由来。它的特征值是椭球半轴的长度，该椭球是单位球在 $L$ 下的像。这些值就是 $L$ 的奇异值，而 $J_L$ 是它们的乘积。

当 $m \ge N$ 时，雅可比式衡量另一类体积。设 $\ker L$ 是线性映射 $L$: $\mathbb{R}^n$ → $\mathbb{R}^k$ 的核。在 $\ker L$ 的正交补上，映射 $L$ 双射到 $\mathbb{R}^k$，而 $J_L$ 是它把 $k$ 维体积放大的倍数。我们将在 @lem:arco-split 中证明这一点。

::: check chk:arco-jacobian
1. 对于秩为 $1$ 的线性映射 $L \colon \mathbb{R}^2 \to \mathbb{R}^3$，$J_L$ 是什么？$\mathcal{H}^2(L(\mathbb{R}^2))$ 是什么？
2. 设 $L \colon \mathbb{R}^3 \to \mathbb{R}$，$L(x) = a \cdot x$。分别用 @eq:arco-jacobian 和子式来计算 $J_L$。
3. 把 $L \colon \mathbb{R}^m \to \mathbb{R}^N$ 乘以数 $c > 0$ 时，$J_L$ 如何变化？
:::
