---
title: 张量积
---

上一节的外积解决了$F^m$和$F^n$的问题，但它使用了坐标。我们现在陈述我们希望具有的性质，且不依赖基，然后构造一个具有该性质的空间。

::: definition def:tp-tensor-product (张量积)
设$V$和$W$是$F$上的向量空间。$V$与$W$的**张量积**是向量空间$V \otimes W$，配有一个双线性映射$V \times W \to V \otimes W$，记为$(v, w) \mapsto v \otimes w$，并满足以下性质：对任意向量空间$U$和任意双线性映射$\beta : V \times W \to U$，恰有一个线性映射$\tilde\beta : V \otimes W \to U$，使得
$$ \tilde\beta(v \otimes w) = \beta(v, w) \quad \text{for all } v \in V, \ w \in W. $$ {#eq:tp-universal}
$V \otimes W$的元素称为张量。
:::

::: lean def:tp-tensor-product
:::

这是一个普遍性质，和第二章中的商空间一样：该空间是由从它出发的映射来描述的。双线性映射$\otimes$是$V \times W$上最一般的双线性映射，意思是其他任何双线性映射都通过它分解。

::: theorem thm:tp-universal (张量积存在且唯一)
设$V$和$W$是$F$上的向量空间。

1. $V$与$W$的张量积存在。
2. 如果$(T, \otimes)$和$(T', \otimes')$是$V$与$W$的两个张量积，那么存在唯一的线性映射$\varphi : T \to T'$，使得对一切$v$和$w$都有$\varphi(v \otimes w) = v \otimes' w$，且$\varphi$是同构。
:::

::: proof
*唯一性。* 把$T$的普遍性质应用于双线性映射$\otimes'$，得到线性映射$\varphi : T \to T'$，满足$\varphi(v \otimes w) = v \otimes' w$；而$T'$的性质又给出反方向的线性映射$\psi$。复合映射$\psi \circ \varphi$与$T$的恒等映射都把$v \otimes w$映到$v \otimes w$，因此由$T$的普遍性质中的唯一性，它们相等。@exr:tp-unique要求你完成这个论证。

*存在性。* 设$E$是向量空间，对每一对$(v, w) \in V \times W$都有一个基向量$\delta_{(v, w)}$。它的元素是有限和$\sum_k c_k \delta_{(v_k, w_k)}$，两个这样的和相等当且仅当它们在每一对上的系数都相同。设$R$是$E$中由以下四种形式的向量张成的子空间
$$ \delta_{(v + v', w)} - \delta_{(v, w)} - \delta_{(v', w)}, \quad \delta_{(cv, w)} - c\,\delta_{(v, w)}, \quad \delta_{(v, w + w')} - \delta_{(v, w)} - \delta_{(v, w')}, \quad \delta_{(v, cw)} - c\,\delta_{(v, w)}. $$
令$T = E / R$（见@def:quo-quotient-space），设$v \otimes w$是$\delta_{(v, w)}$的等价类。映射$\otimes$是双线性的，因为$R$包含这四个差：例如$(v + v') \otimes w - v \otimes w - v' \otimes w$是$R$中某个元素的类，而这个元素为零。

设$\beta : V \times W \to U$是双线性的。由@thm:fld-free-on-basis可知，存在唯一的线性映射$L : E \to U$，满足$L(\delta_{(v, w)}) = \beta(v, w)$。由于$\beta$是双线性的，$L$把$R$的四类生成元都映为零，因此$L$在$R$上为零。由商空间的普遍性质（@thm:quo-universal）可知，存在线性映射$\tilde\beta : T \to U$，满足$\tilde\beta(v \otimes w) = L(\delta_{(v, w)}) = \beta(v, w)$。它是唯一的：向量$\delta_{(v, w)}$张成$E$，因此它们的类$v \otimes w$张成$T$，而线性映射由它在一组张成向量上的取值唯一确定。
:::

::: lean thm:tp-universal
:::

由唯一性部分可知，我们可以说“那个”张量积，并把任何具有该性质的空间记作$V \otimes W$。证明中构造的空间$E$极其庞大：当$V = W = \mathbb{R}^2$时，平面中每一对点都对应一个基向量。这个构造只用一次，用来确认该空间存在。此后只使用普遍性质和@thm:tp-basis的基。

当数域重要时，我们写作$V \otimes_F W$。这种情况出现在@sec:tp-extension中：那里$\mathbb{C}$既是$\mathbb{R}$上的向量空间，也是$\mathbb{C}$上的向量空间，而两个张量积不同。

## 纯张量

::: definition def:tp-pure-tensor (纯张量)
形如$v \otimes w$的张量（其中$v \in V$，$w \in W$）称为**纯张量**。其他书称它为简单张量或可分解张量。
:::

::: lean def:tp-pure-tensor
:::

由于$\otimes$是双线性的，纯张量满足以下规则
$$ (v + v') \otimes w = v \otimes w + v' \otimes w, \qquad v \otimes (w + w') = v \otimes w + v \otimes w', \qquad (cv) \otimes w = c\,(v \otimes w) = v \otimes (cw), $$
特别地，$0 \otimes w = v \otimes 0 = 0$。上面证明的最后一部分表明，纯张量张成$V \otimes W$。由于纯张量的倍数仍是纯张量，这意味着：

::: proposition prop:tp-sum-of-pure (每一个张量都是纯张量的和。)
$V \otimes W$的每个元素都是纯张量的有限和$v_1 \otimes w_1 + \dots + v_r \otimes w_r$。
:::

::: proof
纯张量张成$V \otimes W$，所以每个张量都是组合$\sum_k c_k (v_k \otimes w_k)$，而$c_k(v_k \otimes w_k) = (c_k v_k) \otimes w_k$是纯张量。
:::

::: lean prop:tp-sum-of-pure
:::

::: pitfall pit:tp-not-pure (并非每一个张量都是纯张量。)
纯张量的和一般不是纯张量。在$F^2 \otimes F^2$中，张量$e_1 \otimes e_1 + e_2 \otimes e_2$不是$v \otimes w$的形式；@sec:tp-bases用矩阵的秩证明了这一点。有些和会合并：$e_1 \otimes e_1 + e_1 \otimes e_2 = e_1 \otimes (e_1 + e_2)$。一个张量还可以用许多种方式写成纯张量的和，其中没有哪一种是首选的。
:::

::: pitfall pit:tp-well-defined (通过双线性映射构造映射)
“满足$v \otimes w \mapsto v$的线性映射”对$V \otimes W \to V$到$W \ne 0$并不存在：取$w \ne 0$，则$(2v) \otimes w = v \otimes (2w)$，但公式给出左边为$2v$，右边为$v$。稳妥的方法始终一样。先在数对$(v, w)$上定义一个映射$\beta$，检查$\beta$是双线性的，再由普遍性质得到线性映射$\tilde\beta$，满足$\tilde\beta(v \otimes w) = \beta(v, w)$。
:::

下面用最简单的例子演示这种稳妥的方法。

::: example ex:tp-f-tensor-v (与数域的张量积)
空间$F \otimes V$与$V$是同构的，依据$c \otimes v \mapsto cv$。从$F \times V$到$V$的映射$(c, v) \mapsto cv$是双线性的，因此存在一个线性映射$\mu : F \otimes V \to V$，满足$\mu(c \otimes v) = cv$。在另一方向上，$\nu(v) = 1 \otimes v$是线性的，因为$\otimes$在其第二个分量上是线性的。于是$\mu(\nu(v)) = \mu(1 \otimes v) = v$，且$\nu(\mu(c \otimes v)) = 1 \otimes cv = c \otimes v$。由于纯张量张成$F \otimes V$，故$\nu \circ \mu$是恒等映射，而$\mu$是同构映射，其逆为$\nu$。
:::

::: check chk:tp-construction
1. 将$(2e_1 + e_2) \otimes (e_1 - e_2)$表示为$F^2 \otimes F^2$中四个张量$e_i \otimes e_j$的组合。
2. $3e_1 \otimes e_2 + 6 e_2 \otimes e_2$是一个纯张量吗？如果是，将其写成$v \otimes w$。
3. 下列哪些定义了在$V \otimes V$上的线性映射：“$v \otimes w \mapsto v + w$”、“$v \otimes w \mapsto w \otimes v$”？
:::
