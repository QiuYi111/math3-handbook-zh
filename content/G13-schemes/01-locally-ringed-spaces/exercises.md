---
title: 练习
---

环均交换且含$1$，$k$ 是一个域。

::: exercise exr:lrs-skyscraper {level=1}
设$X = \{s, \eta\}$为来自@ex:lrs-two-point的空间，设$A \ne 0$是一个阿贝尔群。求出摩天大楼层$s_\ast A$和$\eta_\ast A$的所有截面、限制映射和茎。其中哪一个是常值层？
:::

::: exercise exr:lrs-double-point {level=1}
设 $n \ge 1$。证明 $k[x]/(x^n)$ 恰有一个素理想，且恰有 $n + 1$ 个理想。环中哪些元素是可逆元？
:::

::: exercise exr:lrs-support {level=1}
设$X = \{s_1, s_2, \eta\}$是具有最小开集$U_{s_i} = \{s_i, \eta\}$和$\{\eta\}$的空间。由@prop:shv-finite可知，关于$k$在$X$上的向量空间层由其在这三个集合上的取值以及两个线性映射给出。

1. 设值为$k$、$k$和$0$。求$\Gamma(X, \mathcal{F})$以及截面$(1, 0)$的支撑。
2. 设$\mathcal{F}$为常值层$\underline{k}$。哪些$X$的子集是全局截面的支撑？
:::

::: exercise exr:lrs-one-point {level=1}
描述所有只有一个点的带环层空间及其间的所有态射。哪些是局部环空间，哪些态射是局部环空间的态射？给出一个在两个只有一个点的局部环空间之间、是带环层空间的态射但不局部环空间态射的例子。
:::

::: exercise exr:lrs-basis-morphisms {level=2}
设$\mathcal{B}$为$X$的拓扑的一个基，且不必对交封闭。设$\mathcal{F}$和$\mathcal{G}$为$X$上的阿贝尔群层，设$\varphi_U : \mathcal{F}(U) \to \mathcal{G}(U)$对$U \in \mathcal{B}$是同态，并且与$\mathcal{B}$中成员之间的限制映射可交换。

1. 证明存在且仅存在一个形如$\varphi : \mathcal{F} \to \mathcal{G}$的态射，其在$\mathcal{B}$的各个成员上的映射如上所述。
2. 证明：若所有$\varphi_U$（$U \in \mathcal{B}$）都是双射，则$\varphi$是同构。
3. 在由@exr:lrs-support给出的空间$X$上，设$\mathcal{G} = \underline{\mathbb{Z}}$。设$\mathcal{F}$在$U_{s_1}$和$U_{s_2}$上的值为$\mathbb{Z}$，在$\{\eta\}$上的值为$\mathbb{Z}^2$，限制映射为$m \mapsto (m, 0)$和$m \mapsto (0, m)$。求一个态射$\varphi : \mathcal{F} \to \mathcal{G}$，它在基$\{U_{s_1}, U_{s_2}, \{\eta\}\}$的每个成员上都是满射，但在$X$上不是满射。
:::

::: exercise exr:lrs-basis-stalks {level=2}
设$\mathcal{B}$是一个对有限交封闭的基。设$P$为$X$上的阿贝尔群预层，它在$\mathcal{B}$上的值构成$\mathcal{B}$上的一个层；设$\mathcal{F}'$为延拓这些值的层（@thm:lrs-basis）。

1. 构造一个预层态射$\theta : P \to \mathcal{F}'$，它在每个$U \in \mathcal{B}$以及每个茎上都是双射。
2. 证明$\mathcal{F}'$连同$\theta$是$P$的层化（@def:shv-sheafification）。
3. 将此应用于$\mathbb{R}$上的预层：设$P(\varnothing) = 0$，对所有其他$U$设$P(U) = A$，限制映射取恒等映射。
:::

::: exercise exr:lrs-direct-products {level=2}
对$X$上的阿贝尔群层$\mathcal{F}_i$，设$\prod_i \mathcal{F}_i$为取值$\prod_i \mathcal{F}_i(U)$的预层。

1. 证明它是一个层，并且对于每个连续映射$f : X \to Y$，有$f_\ast \prod_i \mathcal{F}_i = \prod_i f_\ast \mathcal{F}_i$。
2. 证明：对有限多个层，乘积的茎是各茎的乘积。
3. 设$X = \mathbb{R}$，并对所有$i = 1, 2, 3, \dots$设$\mathcal{F}_i$为连续函数层。求乘积的一个截面，它在$0$处的芽非零，但它的每一项在$0$处的芽都是$0$。
:::

::: exercise exr:lrs-smooth {level=2}
设$C^\infty$为$\mathbb{R}$上任意阶可导函数的层。

1. 证明$(\mathbb{R}, C^\infty)$是局部环空间，并求其剩余域。
2. 证明$\mathbb{R}$的恒等映射连同包含映射$C^\infty(V) \to \mathcal{C}(V)$构成局部环空间的态射$(\mathbb{R}, \mathcal{C}) \to (\mathbb{R}, C^\infty)$。
3. 证明$(\mathbb{R}, \mathcal{C})$和$(\mathbb{R}, C^\infty)$不能通过任何映射同构。哪些芽是立方？
:::

::: exercise exr:lrs-local-compose {level=2}
设$\varphi : A \to B$和$\psi : B \to C$为局部环的同态。

1. 证明$\psi \circ \varphi$是局部的，若$\varphi$和$\psi$都是局部的。
2. 证明：若$\psi \circ \varphi$是局部的，则$\varphi$是局部的。举例说明：当$\psi \circ \varphi$是局部的时候，$\psi$不是局部的。
3. 证明：若$\varphi$是满射，则它是局部的。
:::

::: exercise exr:lrs-functions {level=3}
证明@prop:lrs-functions。对$k$-线性态射$(f, f^\flat)$，设$h \in \mathcal{O}_Y(V)$和$x \in f^{-1}(V)$，并证明$f^\flat(h)(x) = h(f(x))$。在哪里用到了$f^\flat$关于$k$是线性的？又在哪里用到了@def:vspc-space的第三个条件？
:::

::: exercise exr:lrs-monodromy {level=3}
令$S^1$是把$[0, 1]$中的$0$和$1$粘成一点$o$后得到的圆，映射记为$p : [0, 1] \to S^1$。令$\mathcal{F}$是$S^1$上取值为$k$中向量的层，且局部常值、茎为有限维。

1. 证明$[0, 1]$上每个局部常值的向量空间层$\mathcal{G}$都同构于一个常值层，从而对每个$t$，$\Gamma([0, 1], \mathcal{G}) \to \mathcal{G}_t$都是双射。
2. 令$V = \mathcal{F}_o$，$\mathcal{G} = p^{-1}\mathcal{F}$。于是$\mathcal{G}_0 = \mathcal{G}_1 = V$。令$T : V \to V$把$\mathcal{G}$的全局截面在$0$处的芽映到它在$1$处的芽。证明$\mathcal{F}$同构于层$\mathcal{F}_T$：它在$W$上的截面是局部常值映射$v : p^{-1}(W) \to V$，且当$o \in W$时满足$v(0) = T v(1)$。
3. 证明可逆矩阵$T$和$T'$对应的$\mathcal{F}_T$和$\mathcal{F}_{T'}$同构，当且仅当存在可逆矩阵$A$，使$T' = A T A^{-1}$成立。
4. 求$\Gamma(S^1, \mathcal{F}_T)$，并与@ex:lrs-twisted比较。
:::

::: exercise exr:lrs-germs-square {level=3}
设$\mathfrak{m}$是环$\mathcal{C}_{\mathbb{R}, 0}$中在$0$处连续函数的芽的最大理想。

1. 证明 $\mathfrak{m} = \mathfrak{m}^2$。
2. 证明$\mathfrak{m}$不是有限生成的。
3. 设$\mathfrak{n}$是全体各阶导数都存在的函数在$0$处的芽所成的环的极大理想。证明$\mathfrak{n} = (x)$和$\mathfrak{n}^2 \ne \mathfrak{n}$。$\mathfrak{n}/\mathfrak{n}^2$在$\mathbb{R}$上的维数是多少？
:::

::: exercise exr:lrs-flasque {level=3}
称$X$上的阿贝尔群层$\mathcal{F}$为*软层*，如果对所有开集$V \subseteq U \subseteq X$，$\mathcal{F}(U) \to \mathcal{F}(V)$都是满射。

1. 证明若$\mathcal{F}$是软层，则$f_\ast\mathcal{F}$也是软层。
2. 设$0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}'' \to 0$正合，且$\mathcal{F}'$是软层。证明$0 \to \mathcal{F}'(X) \to \mathcal{F}(X) \to \mathcal{F}''(X) \to 0$正合。对满足$s \in \mathcal{F}(U)$的提升给定的$\mathcal{F}''(X)$在$U$上的截面的配对$(U, s)$，使用佐恩引理。
3. 证明若$\mathcal{F}'$和$\mathcal{F}$是软层，则$\mathcal{F}''$也是软层。
4. 第2部分对@ex:lrs-not-exact的层$\underline{2 \pi i \mathbb{Z}}$说了什么？给出一个不能延拓的截面。
:::

::: exercise exr:lrs-inverse-presheaf {level=3}
对于连续映射 $f : X \to Y$ 和在 $Y$ 上的阿贝尔群层 $\mathcal{G}$，定义 $P(U) = \operatorname{colim}_{V \supseteq f(U)} \mathcal{G}(V)$。预层 $P$ 的层化是 $f^{-1}\mathcal{G}$。

1. 设$X$由两个孤立点组成，$Y$由一个点组成，且设$\mathcal{G} = \underline{\mathbb{Z}}$。证明$P$不是层。
2. 设$Y = \{a, b, \eta\}$，其最小的开集为$\{a, \eta\}$、$\{b, \eta\}$和$\{\eta\}$，设$X = \{a, b\}$带有包含映射，且设$\mathcal{G} = \underline{\mathbb{Z}}$。证明$P$不是层，尽管$f$是单射且是某个闭集上的同胚。
3. 证明：若$f$是单射且将开集映射到开集，则$P$是一个层。
4. 证明$P(U) \to f^{-1}\mathcal{G}(U)$总是单射的。
:::

::: exercise exr:lrs-tensor {level=3}
设$\mathcal{A} \to \mathcal{B}$和$\mathcal{A} \to \mathcal{C}$是定义在$Y$上的层环的态射。设$\mathcal{B} \otimes_{\mathcal{A}} \mathcal{C}$是环预层$V \mapsto \mathcal{B}(V) \otimes_{\mathcal{A}(V)} \mathcal{C}(V)$的层化。

1. 证明对每个$y \in Y$，$(\mathcal{B} \otimes_{\mathcal{A}} \mathcal{C})_y \cong \mathcal{B}_y \otimes_{\mathcal{A}_y} \mathcal{C}_y$成立。比较这两个环到环$D$的同态。
2. 设$f : X \to Y$连续。构造从$f^{-1}\mathcal{B} \otimes_{f^{-1}\mathcal{A}} f^{-1}\mathcal{C}$到$f^{-1}(\mathcal{B} \otimes_{\mathcal{A}} \mathcal{C})$的层环同构。
:::

::: exercise exr:lrs-gelfand {level=4 source=gelfandkolmogorov1939}
设$C(X) = \Gamma(X, \mathcal{C}_X)$，对$x \in X$令$\mathfrak{n}_x$是$h \in C(X)$中满足$h(x) = 0$的那些元素构成的理想。设$X$和$Y$是紧豪斯多夫空间。

1. 证明$x \mapsto \mathfrak{n}_x$是从$X$到$C(X)$的所有极大理想集合的一个双射。
2. 证明对$h \in C(X)$，集合$X_h$构成$X$的拓扑的一个基。
3. 证明每个环同态$C(Y) \to C(X)$都恰好具有形式$h \mapsto h \circ f$，其中连续映射$f : X \to Y$是唯一的。由此推出：若环$C(X)$和$C(Y)$同构，则$X$和$Y$同胚。
4. 证明$C(\mathbb{R})$存在一个极大理想，且它不是$\mathfrak{n}_x$中的任何一个。
:::

::: exercise exr:lrs-five-points {level=2 compute=true}
设$X = \{a_1, a_2, a_3, d, e\}$，其最小的开集为$U_{a_i} = \{a_i, d, e\}$、$\{d\}$和$\{e\}$。设$\mathcal{F}$是$\mathbb{F}_5$上的向量空间层，它在这五个集合上的值都是$\mathbb{F}_5$。从$a_i$到$d$的限制映射是$1$，从$a_1$、$a_2$和$a_3$到$e$的限制映射分别是$1$、$2$和$2$。用@alg:lrs-sections求出每个开集$W$上$\mathcal{F}(W)$的维数。用任意的三个因子$q_1, q_2, q_3 \in \mathbb{F}_5^\times$代替$1$、$2$和$2$，手算解释结果。问：对哪些因子，$\mathcal{F}$同构于常值层？
:::

::: exercise exr:lrs-lean-field {level=2 lean=true}
证明从域到局部环的每个环同态都是局部同态。这说明从局部环空间到带域$K$的点$(\{\ast\}, K)$的环空间态射有什么性质？然后在 Lean 中证明第一个命题。

```lean
import Mathlib.RingTheory.LocalRing.RingHom.Basic

example {K R : Type*} [Field K] [CommRing R] [IsLocalRing R] (f : K →+* R) : IsLocalHom f := by
  sorry
```
:::

::: lean exr:lrs-lean-field
:::

## 谈谈它

- 向朋友解释：双点上的函数$\varepsilon$记住了曲线的什么信息。
- 与小组讨论：哪些层在覆盖的每一部分上是常值的，但整体上不是常值的？观察莫比乌斯带的截面。
- 用自己的话讲出主要想法：局部环空间上一个函数的值是什么？为什么态射必须尊重值$0$？
- 项目：画一个由六个点组成的有限空间，用来模仿球面，其中$0$、$1$和$2$每个维度各有两个点。在每个点上放一个一维空间，并在每条箭头上标一个符号。哪些符号选择能给出层？这些层中哪些是常值层？使用@sec:lrs-computing中的程序。
