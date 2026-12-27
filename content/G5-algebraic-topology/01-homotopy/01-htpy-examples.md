---
title: 变形下的空间
---

把无衬线体的大写字母画成平面中线段和弧的并。N3曾用割点（@ex:mcon-letters）区分其中一些字母，但这种区分只到同胚为止。现在允许笔画弯曲、拉伸和收缩，但不许剪开和粘合。那么 T 和 X 可以收缩成一个点，而 O 和 B 似乎不能。在这个意义下，哪些字母是相似的？1.3节给出答案：共有三个类别；第2章证明这三个类别互不相同。

要让“相似”有精确含义，我们需要能够变形的映射。这就是G1第12.4节中的同伦概念，本节会回顾它。首先回顾本书要对其作计算的那些空间。

## 六个空间

G5的每一个新不变量都先在六个空间上计算。每个空间都是多边形或把边粘合起来的圆盘，所以组成它的块很少。

1. 圆$S^1$；把区间$[0, 1]$的$0$与$1$粘合（@prop:spq-circle）。
2. 八字图 $S^1 \vee S^1$，两个圆在一点处相接（@def:spq-wedge）。
3. 球面 $S^n = \{ x \in \mathbb{R}^{n+1} : |x| = 1 \}$。对于 $n \ge 1$，$S^n$是 $\mathbb{R}^n$（@prop:tcpt-sphere）的一点紧化。每一个 $S^n$都是闭圆盘 $D^{n+1} = \{ x \in \mathbb{R}^{n+1} : |x| \le 1 \}$的边界。
4. 环面$T^2$，即字为$a b a^{-1} b^{-1}$的正方形。
5. 射影平面$\mathbb{R}P^2$，即字为$abab$的正方形。它也是边界上的字为$aa$的圆盘$D^2$：每个边界点$z$都与$-z$粘合。
6. 克莱因瓶$K$，即字为$a b a b^{-1}$的正方形。

这些字按@fig:spq-gluing-words读出。该图把克莱因瓶表示为$a b a^{-1} b$，从另一个角读取：从$a b a b^{-1}$的第二条边开始，交换$a$与$b$的名称，就得到$a b a^{-1} b$。所以这两个字给出同一个正方形。$\mathbb{R}P^2$的正方形有两类顶点，而$T^2$和$K$的正方形只有一类。这一差别在第三章中很重要；在哪里，带有字$aa$的圆盘是更好的模型。

## 同伦

本卷中，映射是指连续映射，且$I = [0, 1]$。从$f \colon X \to Y$到$g \colon X \to Y$的同伦是映射$H \colon X \times I \to Y$，满足$H(x, 0) = f(x)$和$H(x, 1) = g(x)$（@def:fsp-homotopy）。我们记作$H_t = H(\cdot, t)$，当$f$和$g$同伦时记作$f \simeq g$。将$t$视为时间：映射$H_t$构成一部影片，从$f$开始，到$g$结束。对于局部紧豪斯多夫空间$X$，同伦等价于在空间$C(X, Y)$中以紧开拓扑定义的从$f$到$g$的路径（@prop:fsp-homotopy-paths）。例如，任意两个映射$f, g \colon X \to \mathbb{R}^n$都是同伦的。
$$ H(x, t) = (1 - t) f(x) + t g(x) . $$
同样的公式也适用于映射到凸集的情况，@sec:htpy-classes常常用到它。

本章中的大多数空间都是商空间，例如上面列出的六个空间，商空间上的同伦$Y$是定义在$Y \times I$上的映射。要验证其连续性，我们需要$Y \times I$是$X \times I$的商空间。G1 并未证明这一点，因此我们在此用指数定律（@thm:fsp-exponential-law）加以证明。

::: lemma lem:htpy-quotient-product (商映射与区间的乘积)
设$q \colon X \to Y$为商映射。则$q \times \mathrm{id} \colon X \times I \to Y \times I$、$(x, t) \mapsto (q(x), t)$为商映射。
:::

::: proof
映射$p = q \times \mathrm{id}$是连续且满射的。设$W$为集合$Y \times I$在$p$下的商拓扑。$Y \times I$的每一个开集在$W$中都是开集，因为$p$是连续的。我们证明其逆命题：恒等映射$j \colon Y \times I \to W$是连续的。

映射$p \colon X \times I \to W$是连续的。由@thm:fsp-exponential-law的第一部分，以$I$为第二个因子，映射$\hat{p} \colon X \to C(I, W)$、$\hat{p}(x)(t) = (q(x), t)$是连续的。当$q(x) = q(x')$成立时，它在$x$和$x'$处取相同的值。因此由@thm:spq-quotient-universal可知，存在一个连续映射$h \colon Y \to C(I, W)$，满足$h(y)(t) = (y, t)$。区间$I$是一个局部紧致的豪斯多夫空间，所以由@thm:fsp-exponential-law的第二部分可知，映射$(y, t) \mapsto h(y)(t) = (y, t)$从$Y \times I$到$W$是连续的。这个映射是$j$的。
:::

::: corollary cor:htpy-quotient-homotopy (商空间上的同伦)
设$q \colon X \to Y$为商映射，设$J \colon X \times I \to Z$为映射，满足：只要$q(x) = q(x')$成立，就有$J(x, t) = J(x', t)$。则$H(q(x), t) = J(x, t)$定义了一个映射$H \colon Y \times I \to Z$。
:::

::: proof
$J$在每个集合$(q \times \mathrm{id})^{-1}(y, t)$上取常值，所以由@thm:spq-quotient-universal和@lem:htpy-quotient-product得到连续映射$H$。
:::

所以要变形环面，我们只需变形正方形，且在拼接的点上公式保持一致。这样就构建出了六个空间的所有同伦。

## 本卷的计划

同伦等价（@sec:htpy-equivalence）表明两个空间是同伦等价的。要表明两个空间不等价，就需要不变量，即在同伦等价下不变的对象。本卷第一部分在第2至第4章构建第一个不变量——基本群。第二部分在第5至第8章从胞腔和奇异单形构建同调。第三部分在第9至第12章构建上同调、其上积以及庞加莱对偶。每个不变量都能区分这六个空间中的一些空间。本章只对有限空间有这种证明：Stong 判别法可判定同伦型（@sec:htpy-finite）。

::: check chk:htpy-examples
1. 写出从$\mathbb{R}$上的映射$x \mapsto x^2$到常值映射$0$的一个同伦。
2. 环面中，正方形的哪个点被粘合到顶点$(0, 0)$？在射影平面中，字$abab$从$(0, 0)$开始逆时针读出时呢？
3. 设$q \colon [0, 1] \to S^1$把$0$粘合到$1$。$J(s, t) = (1 - t) s$是否按@cor:htpy-quotient-homotopy在$S^1$上定义了一个同伦？
:::
