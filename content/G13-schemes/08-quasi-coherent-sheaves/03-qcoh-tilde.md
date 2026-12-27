---
title: 从模到层
---

## 模的层

设$A$是环，$X = \operatorname{Spec} A$，而$M$是$A$-模。我们希望得到一个层，使其在$D(f)$上的截面是$M_f$的元素。困难的部分已在第2章完成，那里我们证明了：对每个模都有@thm:aff-exact。

::: theorem thm:qcoh-tilde (模的层)
设$M$是环$A$上的一个模，且$X = \operatorname{Spec} A$。

1. 存在一个$\mathcal{O}_X$-模$\widetilde{M}$，对每个$f \in A$满足$\widetilde{M}(D(f)) = M_f$。对于$D(g) \subseteq D(f)$，其限制是典范映射$M_f \to M_g$。
2. 它在$\mathcal{O}_X$-模意义下唯一到相差一个在集合$D(f)$上为恒等的同构。
3. $\Gamma(X, \widetilde{M}) = M$，且点$\mathfrak{p}$处的茎为$M_{\mathfrak{p}}$。
:::

::: proof
*基上的层。* 集合$D(f)$构成$X$的一个基，且对有限交封闭。若$D(g) \subseteq D(f)$，则$f$是$A_g$中的单位（@lem:aff-basic-inclusion），所以存在唯一一个典范的$A$-模映射$M_f \to M_g$。当$D(f) = D(g)$时它是同构，故可令$\widetilde{M}(D(f)) = M_f$。（用@eq:aff-values时，该值的定义不依赖于$f$的选取。）设$D(f)$是$D(f_1), \dots, D(f_n)$的并。这些$f_i$生成$A_f$的单位理想。于是对环$A_f$和模$M_f$，@thm:aff-exact就是这一覆盖的层条件。每个$D(f)$都是拟紧的。由@prop:lrs-finite-covers，有限覆盖足够，所以我们得到了基上的一个层。

*延拓。* 由@thm:lrs-basis，它延拓为$X$上的层，唯一到相差唯一同构，其在$U$中一点处的茎为$\varinjlim_{f \notin \mathfrak{p}} M_f = M_{\mathfrak{p}}$。在$U$上的截面是一族元素$m_f \in M_f$——对每个满足$D(f) \subseteq U$的指标取一个，并与限制相容。函数$a \in \mathcal{O}_X(U)$把它乘以$a|_{D(f)} \in A_f$。这使$\widetilde{M}$成为$\mathcal{O}_X$-模。第2部分中的同构是线性的，因为它在集合$D(f)$上是线性的。取$f = 1$，得到$\Gamma(X, \widetilde{M}) = M$。
:::

::: lean thm:qcoh-tilde
:::

我们称$\widetilde{M}$为**与模相关的层**$M$。对于$M = A$它就是$\mathcal{O}_X$。

@fig:qcoh-tilde展示了一个例子。

::: figure fig:qcoh-tilde {fig=g13-qcoh-tilde width=0.95}
模$M = k[t] \oplus k[t]/(t^2(t - 1))$在直线上的四个基本开集上的层。长线表示直和项$k[t]$。其上方的标记表示第二直和项，它在$t = 0$处的长度为$2$，在$t = 1$处的长度为$1$。空心圆表示不属于该开集的点。层的值标在右侧。
:::

::: example ex:qcoh-z12 ($\mathbb{Z}/12$的层)
设$\mathcal{F}$是$\operatorname{Spec}\mathbb{Z}$上与$\mathbb{Z}/12$相伴的层。则
$$ \mathcal{F}(D(2)) = (\mathbb{Z}/12)[1/2] = \mathbb{Z}/3, \qquad \mathcal{F}(D(3)) = \mathbb{Z}/4, \qquad \mathcal{F}(D(6)) = 0 . $$
茎在$(2)$处为$\mathbb{Z}/4$，在$(3)$处为$\mathbb{Z}/3$，在其余所有点处为$0$。与剩余域作张量积后得到$\mathbb{F}_2$和$\mathbb{F}_3$。所以纤维的维数在$(2)$和$(3)$处为$1$。它看不出$(2)$处的茎长度为$2$（@fig:qcoh-z12）。
:::

::: figure fig:qcoh-z12 {fig=g13-qcoh-z12 width=0.9}
$\mathbb{Z}/12$在$\operatorname{Spec}\mathbb{Z}$上的层。一个素数上方的方框个数就是该茎的长度。深色方框是纤维，是剩余域上的向量空间。下方一行给出其维数。空心圆是一般点。
:::

::: example ex:qcoh-skyscraper (摩天大楼层)
设$x$是$\operatorname{Spec} A$的闭点，其极大理想为$\mathfrak{m}$。$A/\mathfrak{m}$的层在$x$处的茎为$(A/\mathfrak{m})_{\mathfrak{m}} = \kappa(x)$。在另一点$\mathfrak{p}$处，有某个$f \in \mathfrak{m}$不属于$\mathfrak{p}$，所以茎为$0$。在$D(f)$上，若$x \in D(f)$，截面为$\kappa(x)$；否则为$0$。所以$\widetilde{A/\mathfrak{m}}$是位于$x$处、取值为$\kappa(x)$（@ex:lrs-skyscraper）的摩天大楼层。
:::

## 函子

::: proposition prop:qcoh-tilde-functor (来自模层的态射)
设 $X = \operatorname{Spec} A$，设 $M$是 $A$-模，$\mathcal{F}$是任意 $\mathcal{O}_X$-模。映射
$$ \operatorname{Hom}_{\mathcal{O}_X}(\widetilde{M}, \mathcal{F}) \to \operatorname{Hom}_A(M, \Gamma(X, \mathcal{F})), \qquad \varphi \mapsto \varphi_X , $$ {#eq:qcoh-tilde-hom}
是双射。特别地，对$A$-模$M$和$N$有$\operatorname{Hom}_{\mathcal{O}_X}(\widetilde{M}, \widetilde{N}) = \operatorname{Hom}_A(M, N)$。
:::

::: proof
设$u : M \to \Gamma(X, \mathcal{F})$是线性的。在$\mathcal{F}(D(f))$上，函数$f$的作用是双射。所以$u$恰好给出一个$A_f$-线性映射$M_f \to \mathcal{F}(D(f))$，满足$m/f^n \mapsto f^{-n}\, u(m)|_{D(f)}$。这些映射与限制相容。由@thm:lrs-basis的第3部分，它们来自唯一一个态射$\widetilde{M} \to \mathcal{F}$，且该态射是线性的，因为它在集合$D(f)$上是线性的。
:::

::: lean prop:qcoh-tilde-functor
:::

::: proposition prop:qcoh-tilde-rules (模所对应的层的规则) {lean="none: the proof is long and is left to a later pass"}
设$X = \operatorname{Spec} A$。

1. $A$-模序列$M \to N \to P$正合，当且仅当$\widetilde{M} \to \widetilde{N} \to \widetilde{P}$正合。
2. $\bigoplus_i M_i$的层是$\bigoplus_i \widetilde{M_i}$，$M \otimes_A N$的层是$\widetilde{M} \otimes_{\mathcal{O}_X} \widetilde{N}$。
3. 设$A \to B$是环同态，$f : \operatorname{Spec} B \to X$是对应的态射。对$B$-模$N$，层$f_\ast\widetilde{N}$是$N$作为$A$-模的层。对$A$-模$M$，层$f^\ast\widetilde{M}$是$B \otimes_A M$的层。
:::

::: proof
1. 层序列在所有序列$M_{\mathfrak{p}} \to N_{\mathfrak{p}} \to P_{\mathfrak{p}}$都精确时称为精确（@prop:qcoh-abelian）。若对所有极大理想都精确，则模序列也精确，于是它们全部都精确（@prop:lclz-exact-local，@prop:injf-localization-exact）。
2. 由@eq:qcoh-tilde-hom可知，从$\bigoplus_i M_i$到$\mathcal{F}$的层态射是一组态射$\widetilde{M_i} \to \mathcal{F}$。这是直和的普遍性质。对于张量积，$m \otimes n \mapsto m \otimes n$是从$M \otimes_A N$到$\Gamma(X, \widetilde{M} \otimes \widetilde{N})$的线性映射，因此给出一个层态射。在茎上，它是映射$(M \otimes_A N)_{\mathfrak{p}} \to M_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} N_{\mathfrak{p}}$。它是双射的：由@thm:injf-localization-tensor可知，两边都是$A_{\mathfrak{p}} \otimes_A M \otimes_A N$。
3. 设$a \in A$的像为$b \in B$。则$f^{-1}(D(a)) = D(b)$，且$\Gamma(D(b), \widetilde{N}) = N_b = N_a$。这是第一个结论。对$\operatorname{Spec} B$上的每一个$\mathcal{F}$，我们有
   $$ \operatorname{Hom}(f^\ast\widetilde{M}, \mathcal{F}) = \operatorname{Hom}(\widetilde{M}, f_\ast\mathcal{F}) = \operatorname{Hom}_A(M, \Gamma(\operatorname{Spec} B, \mathcal{F})) = \operatorname{Hom}_B(B \otimes_A M, \Gamma(\operatorname{Spec} B, \mathcal{F})) , $$
   由@eq:qcoh-adjunction和@eq:qcoh-tilde-hom可知。最后一组是$\operatorname{Hom}(\mathcal{F}', \mathcal{F})$对于层$\mathcal{F}'$的$B \otimes_A M$。该双射在$\mathcal{F}$中是自然的，因此$f^\ast\widetilde{M} \cong \mathcal{F}'$。
:::

第三部分限制在基本开集上：$\widetilde{M}|_{D(f)}$是$A_f$-模$M_f$的层。

::: proposition prop:qcoh-free-modules (局部自由模) {lean="none: the statement uses locally free sheaves, which this library has not stated yet"}
设$M$是一个$A$-模，且具有有限呈现。层$\widetilde{M}$局部自由，当且仅当$M$在A7意义下局部自由，即对每个素理想$\mathfrak{p}$，$M_{\mathfrak{p}}$是自由的$A_{\mathfrak{p}}$-模。
:::

::: proof
如果$\widetilde{M}$是局部自由的，则其茎都是自由模。反之，设$M_{\mathfrak{p}}$是自由的。它有有限生成，因此有有限基，我们可以从$M$的像中选取这个基。这得到$u : A^r \to M$，且$u_{\mathfrak{p}}$是双射。模$M$有有限个生成元和关系。因此$u_{\mathfrak{p}}$的逆只需要有限个分母，它来自一个线性映射$v : M_f \to A_f^r$，对应某个$f \notin \mathfrak{p}$。方程$u_f v = 1$和$v u_f = 1$在$A_{\mathfrak{p}}$上成立。它们是有限多个生成元的像之间的关系，因此在再对一个$g \notin \mathfrak{p}$取逆后仍然成立。所以$\widetilde{M}$在$D(fg)$上是自由的。
:::

::: check chk:qcoh-tilde
1. 设$M = k[t]/(t^3)$在直线上。求$\widetilde{M}$在$D(t)$上和$D(t - 1)$上的截面，以及所有茎。
2. 设$K$是域$A$的分式域。求$\widetilde{K}$在每个非空$D(f)$上的截面以及所有茎。$\widetilde{K}$是一个常值层吗？
3. 设$U$为$X = \mathbb{A}^2_k$中的去心平面，且$M = k[x, y]$。计算$\Gamma(U, \widetilde{M})$。为什么@thm:qcoh-tilde不能推出$\Gamma(U, \widetilde{M}) = M_f$对某个$f$成立？
4. 计算$\mathbb{Z}/6$层$f : \operatorname{Spec}\mathbb{Z}[1/2] \to \operatorname{Spec}\mathbb{Z}$的$f_\ast \mathcal{O}$和$f^\ast$。
:::
