---
title: 链接：有限群
---

本节把本章与A8《有限群的表示论》联系起来。本卷后面的内容都不依赖它。群$G$在$V$上的表示是从$G$到$\operatorname{GL}(V)$的同态。

## 对有限群进行平均 {#sec:ssla-link-a8-finite link=A8}

A8中的马施克定理与@thm:ssla-weyl形式相同。设$G$是有限群，$V$是$G$在$\mathbb{C}$上的有限维表示。那么每个不变子空间$W$都有不变补空间。证明从$V$到$W$的任一线性投影$\pi$出发，再取它的平均：
$$ \bar\pi = \frac{1}{\lvert G \rvert} \sum_{g \in G} g\pi g^{-1} . $$ {#eq:ssla-average}
每个$g\pi g^{-1}$将$V$映射到$W$，并在$W$上是恒等变换，因此$\bar\pi$也是投影到$W$的。对于$u \in G$，当$g$变化时，元素$ug$遍历$G$，所以$u\bar\pi u^{-1} = \bar\pi$。因此$\ker \bar\pi$是一个不变补空间。这是$V = W \oplus \ker \psi$步骤中的@thm:ssla-weyl，但不变投影来自群上的求和（@fig:ssla-averaging）。

::: figure fig:ssla-averaging {fig=a9-ssla-averaging width=0.95}
求$W$的不变补空间的两种方法。左边群在作用，投影$g\pi g^{-1}$的平均是不变投影。右边半单李代数在作用，用卡西米尔元建立的引理给出$\mathcal{V}$中的不变$\psi$。
:::

## 对紧群进行平均 {#sec:ssla-link-a8-compact link=A8}

李代数没有有限群可以平均。魏尔于1925年使用紧群进行证明 [@weyl1925]。我们为 $\mathfrak{sl}_2$ 描述该方法，并陈述相关事实而不给出证明。这些内容见于 [@hall2015]。

群$\operatorname{SU}(2)$由矩阵$\begin{bmatrix} a & -\bar b \\ b & \bar a \end{bmatrix}$构成，且满足$\lvert a \rvert^2 + \lvert b \rvert^2 = 1$。因此它是一个维度为$3$的球面，是紧致的，连续函数在其上的平均值由不变积分定义。公式@eq:ssla-average中，以该积分代替求和，给出$\operatorname{SU}(2)$的每一个连续表示的不变补。

我们如何从群过渡到李代数？$\operatorname{SU}(2)$的李代数是实代数$\mathfrak{su}_2$，由迹为$0$的反厄米矩阵构成。$\mathfrak{sl}_2(\mathbb{C})$中的每一个矩阵都是$x + iy$，且具有唯一的$x, y \in \mathfrak{su}_2$，即
$$ \mathfrak{sl}_2(\mathbb{C}) = \mathfrak{su}_2 \oplus i\,\mathfrak{su}_2 . $$ {#eq:ssla-su2}
在复模$V$上，一个复子空间在$\mathfrak{sl}_2(\mathbb{C})$下不变，当且仅当它在$\mathfrak{su}_2$下不变。由于$\operatorname{SU}(2)$是单连通的，$\mathfrak{su}_2$的每一个有限维模都来源于该群的表示，且具有相同的不变子空间。因此，紧群的定理给出了$\mathfrak{sl}_2(\mathbb{C})$的定理。

从$\mathfrak{sl}_2(\mathbb{C})$到紧群的这一转化就是韦伊的酉技巧。它对$\mathbb{C}$上每个半单代数都成立，因为每个这样的代数都有类似$\mathfrak{su}_2$的实形式，属于某个紧群。这个事实的证明要用到后面几章的结构理论。

## 两个证明并列呈现 {#sec:ssla-link-a8-compare link=A8}

| | 有限群或紧群 | 半单李代数 |
| --- | --- | --- |
| 不变算子 | $g\pi g^{-1}$的平均 | 卡西米尔元$\sum_i x_iy_i$ |
| 为何不变 | $ug$随$G$变化时，$g$随之变化 | 形式$\beta_V$是不变的 |
| 必须不为$0$的量 | 域中的$\lvert G \rvert$ | 域中的$\dim L$ |
| 失效之处 | 特征$p$整除$\lvert G \rvert$ | 特征$p$ |

代数证明只需用到迹和线性方程。在@exr:ssla-weyl-su2中你对$\mathfrak{sl}_2$进行平均。

::: check chk:ssla-link-a8
1. 让由两个元素构成的群作用于$\mathbb{C}^2$，交换$e_1$与$e_2$。把到$W = \mathbb{C}(e_1 + e_2)$的投影与核为$\mathbb{C}e_2$的投影取平均。
2. 把$e$写成$x + iy$，其中$x, y \in \mathfrak{su}_2$。
3. 对由$p$个元素构成的群，在特征为$p$时，@eq:ssla-average在哪里失效？
:::
