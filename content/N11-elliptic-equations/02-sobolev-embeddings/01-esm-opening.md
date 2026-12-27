---
title: 缩放能带来什么
---

## 检验每个不等式的一个方法

假设有人声称一个不等式
$$ \lVert u \rVert_{L^q(\mathbb{R}^n)} \le C \lVert \nabla u \rVert_{L^p(\mathbb{R}^n)} \qquad\text{for all } u \in C_c^\infty(\mathbb{R}^n) , $$ {#eq:esm-claim}
有一个常数$C$。在尝试证明它之前，我们先检验一下。设$u$是一个不为$0$的测试函数，并令$u_r(x) = u(rx)$，其中$r > 0$。当$r > 1$时，图像被压缩趋近于$0$。作变量替换$y = rx$，我们得到
$$ \lVert u_r \rVert_{L^q} = r^{-n/q} \lVert u \rVert_{L^q} , \qquad \lVert \nabla u_r \rVert_{L^p} = r^{1 - n/p} \lVert \nabla u \rVert_{L^p} , $$ {#eq:esm-scaling}
因为$\nabla u_r(x) = r (\nabla u)(rx)$。这个命题必须对所有具有相同$u_r$的$C$成立。

::: proposition prop:esm-scaling (缩放能确定指数。)
设$1 \le p, q < \infty$，且@eq:esm-claim以常数$C$成立。则$p < n$，且
$$ \frac1q = \frac1p - \frac1n . $$ {#eq:esm-exponent-relation}
:::

::: proof
取一个测试函数 $u \ne 0$。那么 $\nabla u \ne 0$ 也成立，因为 $u$ 不是常数。对 $u_r$ 和 @eq:esm-scaling 的断言得到 $\lVert u \rVert_{L^q} \le C \, r^{1 - n/p + n/q} \, \lVert \nabla u \rVert_{L^p}$ 对所有 $r > 0$ 成立。如果 $r$ 的指数为正，令 $r \to 0$；如果为负，令 $r \to \infty$。在两种情况下都有 $\lVert u \rVert_{L^q} = 0$，这不成立。所以 $1 - \frac np + \frac nq = 0$。这是 @eq:esm-exponent-relation，而 $\frac1q > 0$ 给出 $p < n$。
:::

::: definition def:esm-sobolev-exponent (索伯列夫指数)
设 $1 \le p < n$。在维度 $n$中，$p$的**索博列夫指数**是
$$ p^* = \frac{np}{n - p} , \qquad\text{so that}\qquad \frac{1}{p^*} = \frac1p - \frac1n . $$ {#eq:esm-pstar}
:::

$L^p$中的一个导数相当于数值尺度$\frac1q$上的$\frac1n$。当$p$接近$n$时，增益$p^* - p = \frac{p^2}{n - p}$很大；而在高维时则很小。@fig:esm-exponents显示，对于$n = 2$、$3$和$4$，$p^*$成立。

::: figure fig:esm-exponents {fig=n11-esm-exponents width=0.8}
对于$n = 2, 3, 4$，指数$p^* = \frac{np}{n-p}$作为$p$的函数。每条曲线从$(1, \frac{n}{n-1})$开始，并在$p = n$处趋向于$\infty$。标出的点满足$p = 2$：当$n = 3$时$2^* = 6$，当$n = 4$时$2^* = 4$。对于$n = 2$和$p = 2$，不存在$p^*$。虚线表示$q = p$。
:::

::: example ex:esm-three (空间中的有限能量)
设$n = 3$和$p = 2$。则$2^* = \frac{3 \cdot 2}{3 - 2} = 6$。所以，这种类型的能量不等式只有一个：
$$ \Big( \int_{\mathbb{R}^3} u^6 \, dx \Big)^{1/6} \le C \Big( \int_{\mathbb{R}^3} |\nabla u|^2 \, dx \Big)^{1/2} , $$
下一节将证明这一点。六次方使得方程$-\Delta u = u^5$在空间中具有特殊性：$u^5$是$\frac16 u^6$的导数。
:::

## 指数不能超过索伯列夫指数

缩放可以构造一列函数来违反一个错误的不等式。其实一个函数就能做到。

::: example ex:esm-power-sharp ($|x|$的幂)
设$1 \le p < n$和$q > p^*$。则$\frac nq < \frac{n}{p^*} = \frac np - 1$，因此可以选取$a$使$\frac nq < a < \frac np - 1$成立。由@prop:esb-powers，函数$u(x) = |x|^{-a}$属于$W^{1,p}(B_1)$，因为$(a + 1) p < n$。但$aq > n$，所以由@prop:cvar-power-integrable可知$u \notin L^q(B_1)$。对于$n = 3$，$p = 2$和$q = 7$，指数$a = 0.45$可行，因为$\frac37 < 0.45 < \frac12$。
:::

如果右端也允许出现$u$的范数，那么可以出现更多的指数。设对所有检验函数都有$\lVert u \rVert_{L^q} \le C ( \lVert u \rVert_{L^p} + \lVert \nabla u \rVert_{L^p} )$。对于$u_r$，这写成
$$ r^{-n/q} \lVert u \rVert_{L^q} \le C \big( r^{-n/p} \lVert u \rVert_{L^p} + r^{1 - n/p} \lVert \nabla u \rVert_{L^p} \big) . $$
当$r \to 0$时，右边第一项更大，我们需要$q \ge p$。当$r \to \infty$时，第二项更大，我们需要$\frac1q \ge \frac1p - \frac1n$。因此，候选值是$q$，从$p$取到$p^*$。条件$q \ge p$针对分布在大区域上的函数。在有界集合上，它会消失。条件$q \le p^*$针对细长的尖峰。它在任何集合上都保留。

::: check chk:esm-opening
对于哪些$q$，$\lVert u \rVert_{L^q} \le C \lVert \nabla u \rVert_{L^1}$能对$\mathbb{R}^2$上的所有检验函数成立？@eq:esm-scaling说明了$\lVert u \rVert_{L^2} \le C \lVert \nabla u \rVert_{L^2}$在$\mathbb{R}^n$上的什么性质？
:::
