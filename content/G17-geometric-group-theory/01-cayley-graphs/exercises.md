---
title: 练习
---

::: exercise exr:wmet-two-five {level=1}
在$\mathbb{Z}$中，列出以$0$为中心、半径为$2$的球，生成元是$2$和$5$。$1$在这个球里吗？
:::

::: exercise exr:wmet-plane-sphere {level=1}
证明$\mathbb{Z}^2$关于生成元$(1, 0)$和$(0, 1)$有$4n$个长度为$n \ge 1$的元素。如果再加上生成元$(1, 1)$，它有多少个这样的元素？画出两种情况下半径为$2$的球。
:::

::: exercise exr:wmet-six {level=1}
画出$\mathbb{Z}/2 \times \mathbb{Z}/3$的简单凯莱图：一组以$(1, 0), (0, 1)$为生成元，另一组以单个生成元$(1, 1)$为生成元。
:::

::: exercise exr:wmet-loop-eight {level=1}
在$x$和$y$中找出一个长度为$8$的约化词，它在$\mathbb{Z}^2$中等于$1$，在$\langle x, y \mid [x, y] \rangle$中的面积为$4$。
:::

::: exercise exr:wmet-triangle-tree {level=2}
设$G = \mathbb{Z}/2 * \mathbb{Z}/3$，其生成元为$c$，阶为$2$，以及$u$，阶为$3$。证明$S = \{ c, u \}$的简单凯莱图由若干个互不相交的三角形组成，每个对应一个陪集$g\langle u \rangle$，且这些三角形之间通过单条边相连。证明若将每个三角形收缩为一个点，则该图变为一棵树。
:::

::: exercise exr:wmet-more-isometries {level=2}
求$\mathbb{Z}$的一个等距变换，关于$\{ 1 \}$的词度量，它固定$0$且不是恒等变换。由此推出：并非每个关于词度量的等距变换都是左乘变换。$\mathbb{Z}$总共有哪些等距变换？
:::

::: exercise exr:wmet-heisenberg-plane {level=2}
在$H(\mathbb{Z})$中证明$\langle x \rangle$是无扭曲的，且$\langle x, z \rangle \cong \mathbb{Z}^2$是有扭曲的。
:::

::: exercise exr:wmet-rationals {level=2}
证明带加法的群$\mathbb{Q}$不是剩余有限的，但它是霍夫群。为什么这不违背@thm:wmet-malcev？
:::

::: exercise exr:wmet-finite-dehn {level=3}
设$G$是有限群。证明$G$的每个有限呈现的德恩函数都满足$\delta(n) \le Cn$，其中$C$是某个常数，对所有$n$成立。
:::

::: exercise exr:wmet-extension {level=3}
设$N$是$G$的正规子群，且$N$和$G/N$都是有限呈现的。证明$G$是有限呈现的。借助@thm:wmet-finite-index和@lem:wmet-finitely-many推出：若$G$的一个有限指数子群是有限呈现的，则$G$也是有限呈现的。
:::

::: exercise exr:wmet-simple-group {level=3}
证明有限呈现的单群有可解的单词问题。
:::

::: exercise exr:wmet-automorphisms {level=4 source=baumslag1963}
设$G$是有限生成且剩余有限的。证明它的自同构群$\operatorname{Aut}(G)$是剩余有限的。
:::

::: exercise exr:wmet-heisenberg-spheres {level=2 compute=true}
对生成元$x, y$和生成元$x, y, z$，分别计算$H(\mathbb{Z})$中长度为$0, 1, \dots, 9$的元素个数。这两份列表相比如何？
:::

::: exercise exr:wmet-lean-heisenberg {level=2 lean=true}
写出@sec:wmet-dehn中的矩阵$X$和$Y$在Lean中的代码，并证明对所有自然数$n$和$m$成立$X^nY^m = Z^{nm}Y^mX^n$。得出$X^nY^mX^{-n}Y^{-m} = Z^{nm}$。
:::

## 谈谈它

1. 一位朋友说：“克莱因图只是乘法表的图片。” 你能在图中看到，却很难在表中看到本章的哪些事实？
2. 一座城市的街道距离图在本质上是一个带词度量的度量空间。什么起到了生成元的作用？如果某些街道是单向的，会失去什么？
3. 要证明一个词是$1$，可以给出一个证明，或一组关系式。要证明它不是$1$，可以给出一个有限商群。对他人来说，哪一种更容易检验？
