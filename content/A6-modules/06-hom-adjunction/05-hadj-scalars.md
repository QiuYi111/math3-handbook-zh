---
title: 标量的扩张与限制
---

## 改变环的两种方法

设$\varphi: R \to S$是一个环同态。每个左$S$-模$N$通过$r \cdot n = \varphi(r)n$成为左$R$-模。这就是标量限制，如同 A2 中域的情形。环$S$是$(S, R)$-双模，满足$s \cdot s' \cdot r = ss'\varphi(r)$。因此，对左$R$-模$M$，群$S \otimes_R M$是左$S$-模（@prop:tnsm-bimodule）。当环交换时，这就是标量扩张（@def:tnsm-extension-of-scalars）。映射$\iota: M \to S \otimes_R M$、$m \mapsto 1 \otimes m$是$R$-线性的。

::: theorem thm:hadj-scalars (标量的扩张与限制)
设$\varphi: R \to S$是一个环同态，$M$是左$R$-模，$N$是左$S$-模。映射
$$ \operatorname{Hom}_S(S \otimes_R M, N) \to \operatorname{Hom}_R(M, N), \qquad f \mapsto f\iota , $$
是阿贝尔群的同构。它的逆映射把$g$对应到满足$s \otimes m \mapsto s\, g(m)$的映射。因此，每个$R$-线性映射$M \to N$恰好扩张为一个$S$-线性映射$S \otimes_R M \to N$。
:::

::: proof
将@thm:hadj-adjunction应用于$(S, R)$-双模$S$：
$$ \operatorname{Hom}_S(S \otimes_R M, N) \cong \operatorname{Hom}_R(M, \operatorname{Hom}_S(S, N)) . $$
映射$\operatorname{Hom}_S(S, N) \to N$、$h \mapsto h(1)$是群的同构（@prop:modh-hom-from-r）。对@thm:hadj-adjunction第1部分的模结构，它是$R$-线性的，因为$(rh)(1) = h(\varphi(r)) = \varphi(r)h(1)$。这个复合映射把$f$送到$m \mapsto \Phi(f)(m)(1) = f(1 \otimes m)$，即送到$f\iota$。逆映射把$g$对应到满足$s \otimes m \mapsto h_m(s)$的映射，其中$h_m(1) = g(m)$，所以$h_m(s) = s\,g(m)$。
:::

::: lean thm:hadj-scalars
:::

::: example ex:hadj-scalars (基变换)
设$A$是一个阿贝尔群。

1. 沿$\mathbb{Z} \to \mathbb{Q}$：对$\mathbb{Q}$上的向量空间$V$，有$\operatorname{Hom}_{\mathbb{Q}}(\mathbb{Q} \otimes A, V) \cong \operatorname{Hom}_{\mathbb{Z}}(A, V)$。若$A$有限，则两边都是$0$：$\mathbb{Q} \otimes A = 0$（@prop:tnsm-q-torsion），且$V$除$0$外没有有限阶元素。
2. 沿$\mathbb{Z} \to \mathbb{F}_p$：$\mathbb{F}_p \otimes A \cong A/pA$（@thm:tnsm-quotient）。因此，对$\mathbb{F}_p$上的向量空间$V$，有$\operatorname{Hom}_{\mathbb{F}_p}(A/pA, V) \cong \operatorname{Hom}_{\mathbb{Z}}(A, V)$。每个加法映射$A \to V$在$pA$上都为$0$。
3. 沿$\mathbb{R} \to \mathbb{C}$：复线性映射$\mathbb{C}^n \to \mathbb{C}^m$是实线性映射$\mathbb{R}^n \to \mathbb{C}^m$。两者都有实维数$2mn$。
:::

## 诱导模

设$G$为有限群，$H$为其子群，$k$为一个域。则$k[H]$是$k[G]$（@def:lmod-group-algebra）的子环。一个$k[G]$-模是带有$G$（@prop:lmod-group-action）作用的向量空间。对于一个$k[G]$-模$W$，其作为$k[H]$-模的同一空间记为$\operatorname{Res} W$。

::: definition def:hadj-induced-module (诱导模)
设 $H$ 是有限群 $G$ 的一个子群，$k$ 是一个域，$V$ 是 $k[H]$ 模。**诱导模**是 $k[G]$ 模
$$ \operatorname{Ind}_H^G V = k[G] \otimes_{k[H]} V , \qquad g(x \otimes v) = gx \otimes v . $$
:::

::: lean def:hadj-induced-module
:::

选取左陪集的代表元 $g_1, \dots, g_t$，$G = g_1 H \cup \dots \cup g_t H$，$t = [G : H]$。作为右 $k[H]$-模，$k[G] = \bigoplus_i g_i k[H]$，且 $x \mapsto g_i x$是同构映射 $k[H] \to g_i k[H]$。由 @prop:tnsm-direct-sums 和 @prop:tnsm-unit，
$$ \operatorname{Ind}_H^G V = \bigoplus_{i=1}^t g_i \otimes V , \qquad \dim \operatorname{Ind}_H^G V = [G : H] \dim V . $$
对于$g \in G$，可唯一地写成$gg_i = g_j h$，其中$h \in H$。于是$g(g_i \otimes v) = g_j \otimes hv$。因此，$g$像置换陪集那样置换$t$个$V$的副本，并在每个副本内按$H$中的元素作用。

::: example ex:hadj-induced-s3 (从两个元素到 $S_3$)
设$G = S_3$、$H = \{e, (1\,2)\}$和$V = k$，每个$h \in H$作为单位元。两个元素$g$和$g'$属于$H$的同一个陪集，当且仅当$g(3) = g'(3)$，因此$e$、$(1\,3)$和$(2\,3)$是代表元。令$x_i = g \otimes 1$表示具有$g$的代表元$g(3) = i$。由于每个$h$固定$V$，故$g x_i = x_{g(i)}$。所以$\operatorname{Ind}_H^G k$是$k^3$，其中$S_3$置换坐标。@fig:hadj-induced显示了三个$V$的副本。
:::

::: figure fig:hadj-induced {fig=a6-hadj-induced width=0.85}
$G = S_3$、子群$H = \{e, (1\,2)\}$的诱导模$\operatorname{Ind}_H^G V$。三个陪集$H$、$(1\,3)H$和$(2\,3)H$各带有一个$V$的副本。箭头表示$(1\,3)$的作用：它交换$H$和$(1\,3)H$上的副本，并使$(2\,3)H$上的副本保持不变，在这里它按$(1\,2) \in H$作用，因为$(1\,3)(2\,3) = (2\,3)(1\,2)$。
:::

::: proposition prop:hadj-frobenius-reciprocity (弗罗贝尼乌斯互反律)
设$H$是有限群$G$的一个子群，$V$是$k[H]$-模，$W$是$k[G]$-模。则
$$ \operatorname{Hom}_{k[G]}(\operatorname{Ind}_H^G V, W) \cong \operatorname{Hom}_{k[H]}(V, \operatorname{Res} W), \qquad f \mapsto \bigl(v \mapsto f(1 \otimes v)\bigr) . $$
:::

::: proof
这是包含$k[H] \to k[G]$的@thm:hadj-scalars。
:::

::: lean prop:hadj-frobenius-reciprocity
:::

在@ex:hadj-induced-s3中，取$W = k$，每个$g$都按恒等作用。右边是$\operatorname{Hom}_{k[H]}(k, k) = k$，维数为$1$。左边，一个$S_3$-线性映射$f: k^3 \to k$对所有$g$都有$f(x_i) = f(x_{g(i)})$，所以它是$x_i \mapsto 1$的倍数。改取$W = k$，让$g$按其符号作用，并设$k$的特征不等于$2$。右边是$0$，因为$(1\,2)$在$V$上按$1$作用，在$W$上按$-1$作用。左边，$f(x_3) = f((1\,2)x_3) = -f(x_3)$，所以$f(x_3) = 0$，而$x_1 = (1\,3)x_3$和$x_2 = (2\,3)x_3$推出$f = 0$。A8用这个规则中的维数来计算特征。

::: check chk:hadj-scalars
1. 求$\operatorname{Hom}_{\mathbb{Q}}(\mathbb{Q} \otimes (\mathbb{Z}^2 \oplus \mathbb{Z}/3), \mathbb{Q})$的维度。
2. 设$G = \{e, g, g^2, g^3\}$是$4$阶循环群，$H = \{e, g^2\}$。设$H$在$k$上按恒等作用。用一组基描述$\operatorname{Ind}_H^G k$，并给出$g$的作用。
3. 利用@prop:hadj-frobenius-reciprocity求$\dim \operatorname{Hom}_{k[S_3]}(k^3, k^3)$，其中模$k^3$来自@ex:hadj-induced-s3。
:::
