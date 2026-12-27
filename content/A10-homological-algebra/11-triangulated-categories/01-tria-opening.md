---
title: 核去哪儿了？
---

## 不再是单射的单射

同伦范畴$\mathsf{K}(\mathcal{A})$与$\mathsf{Ch}(\mathcal{A})$有相同的对象，但在其中同伦的态射被视为相等。核、余核与正合性这三个概念中，哪些能保留下来？

::: example ex:tria-opening (乘以2)
将$2\colon \mathbb{Z} \to \mathbb{Z}$视为次数$0$的复形间的态射。其锥$P$在次数$-1$和$0$上是$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$。投影$\pi\colon P \to \mathbb{Z}[1]$在次数$-1$上是恒等映射。

从$0$到态射$f\colon P \to \mathbb{Z}[1]$的同伦是一个整数$s\colon P^0 \to \mathbb{Z}$，它表示$f^{-1} = 2s$。因此$\pi$与$0$不同伦，因为$1 = 2s$无解。但$2\pi$与$0$同伦，取$s = 1$。在$\mathsf{K}(\mathsf{Ab})$中我们有
$$ \pi \neq 0, \qquad 2[1] \circ \pi = 0 . $$
所以$2[1]$在$\mathsf{K}(\mathsf{Ab})$中不是单射，$2\colon \mathbb{Z} \to \mathbb{Z}$也不是单射。
:::

@fig:tria-opening展示了两个态射和同伦。

同样地，$\mathbb{Z} \to \mathbb{Z}/2$在$\mathsf{K}(\mathsf{Ab})$中不是满态射。下一节说明，$\mathsf{K}(\mathcal{A})$中的每个单射都是直和项的包含。因此在那里态射只有在核分裂出来时才有核，而@exr:tria-semisimple表明$\mathsf{K}(\mathsf{Ab})$不是阿贝尔范畴。

## 还剩下什么

锥是余核的替代物。由@eq:lexh-hom-into可知，如果态射$g\colon B \to W$满足$gf = 0$，那么它在$\mathsf{K}(\mathcal{A})$中可延拓为到$\operatorname{cone}(f)$的态射。这种延拓不唯一，因为它依赖于从$gf$到$0$的同伦。经过一次移位，锥也是核的替代物：如果态射$e\colon W \to A$满足$fe = 0$，那么它可经由$\operatorname{cone}(f)[-1] \to A$分解。

所以我们不再有短正合序列，而是有三角形$A \to B \to \operatorname{cone}(f) \to A[1]$。它们可轮换（@thm:lexh-rotation），函子$\operatorname{Hom}(W, -)$从它们构造长正合序列（@cor:lexh-hom-sequence）。维尔迪耶把这类性质作为公理 [@verdier1996]。具有这些公理的范畴可以在许多证明中代替阿贝尔范畴。

::: check chk:tria-opening
1. 设$k$为一个域。将向量空间的单射$f\colon V \to W$视为在度$0$处的复形，它在$\mathsf{K}(\mathsf{Vect}_k)$中是否也是单射？
2. 证明$\mathbb{Z} \to \mathbb{Z}/2$在$\mathsf{K}(\mathsf{Ab})$中不是满态射。（提示：找出从$\mathbb{Z}/2$到一个有两项的复形的态射。）
3. 对于哪些整数$n$，$n\pi = 0$属于$\mathsf{K}(\mathsf{Ab})$？
:::
