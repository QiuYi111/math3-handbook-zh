---
title: 正则曲面是流形
---

G3 的读者已经见过光滑曲面，它们是 $\mathbb{R}^3$ 的子集。本节说明它们是维数为 $2$ 的光滑流形，并说明新定义增加了什么。

## 正则曲面是流形 {#sec:smf-link-g3-surfaces link=G3}

G3 用局部参数化定义了正则曲面 $S \subseteq \mathbb{R}^3$（@def:rsf-regular-surface）。每个点 $\mathbf{p} \in S$ 都落在某个光滑映射 $\mathbf{x} \colon U \to S$ 的像中，该映射定义在 $\mathbb{R}^2$ 的开集 $U$ 上，并且是到 $S$ 的开集 $\mathbf{x}(U)$ 上的同胚。 $\mathbf{x}$ 的微分在每一点都是一一的（@def:rsf-parametrization）。

::: proposition prop:smf-regular-surface (正则曲面是光滑流形。) {lean="none: this library has not stated it yet"}
设$S$为一个正则曲面。参数化$\mathbf{x} \colon U \to S$所对应的坐标对$\big( \mathbf{x}(U), \mathbf{x}^{-1} \big)$构成$S$的一个光滑坐标系。因此$S$是一个光滑的$2$维流形。
:::

::: proof
$S$ 取 $\mathbb{R}^3$ 的子空间拓扑，所以它是豪斯多夫且第二可数的。每个 $\mathbf{x}^{-1}$ 都是 $S$ 的开集 $\mathbf{x}(U)$ 到 $\mathbb{R}^2$ 的开集 $U$ 上的同胚，所以它是坐标卡，并且这些坐标卡覆盖 $S$。两个这种坐标卡的转移映射是 $\mathbf{x}^{-1} \circ \mathbf{y}$，即参数变换，由 @thm:rsf-change-of-parameters 可知它是微分同胚。所以这些坐标卡是光滑相容的。
:::

所以，G3中的每一个正则曲面都是一个光滑流形：球面、回转torus以及其它回转曲面@prop:rsf-revolution，还有正则值的水平集@thm:rsf-level-set。对于$S^2$，立体投影图@prop:rsf-stereographic就是图@sec:smf-charts。G3利用反函数定理证明了@thm:rsf-change-of-parameters，因为参数化作为映射到$\mathbb{R}^3$是光滑的，并且在$S$周围有空间可利用。光滑流形本身没有周围的空间，因此这种相容性成为其定义的一部分。

新定义增加了什么？第一，是$\mathbb{R}^3$中未给出的空间。射影平面$\mathbb{R}P^2$是紧致的$2$维光滑流形，依据@thm:smf-projective。它在任何位置都不是正则曲面：第9章表明每个紧致正则曲面都可定向，而$\mathbb{R}P^2$不可定向。第二，维数不再固定：$SO(3)$和$\mathbb{R}P^3$的维数为$3$，而格拉斯曼流形可取各种维数$k(n - k)$。第三，坐标图现在是主要对象，G3的参数化正是它们的逆。相应地，G4不能像G3那样使用曲面的法向量或继承自$\mathbb{R}^3$的第一基本形式。第7章引入流形上的黎曼度量，作为替代的附加结构。

::: check chk:smf-link-g3
1. $S^2$的哪张坐标图对应于G3中的参数化$\mathbf{x}(u, v) = (u, v, \sqrt{1 - u^2 - v^2})$？
2. 锥面$z^2 = x^2 + y^2$不是正则曲面。去掉顶点后的锥面是光滑流形吗？
:::
