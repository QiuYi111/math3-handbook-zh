---
title: 单射模
---

## 延拓映射

第六章将$\operatorname{Hom}_{\mathbb{Z}}(-, N)$应用于@ex:exsq-two的正合列$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$。对$N = \mathbb{Z}$，最后一个映射$2^*: \operatorname{Hom}(\mathbb{Z}, \mathbb{Z}) \to \operatorname{Hom}(\mathbb{Z}, \mathbb{Z})$是$\mathbb{Z}$上乘以$2$的映射，不是满射。对$N = \mathbb{Q}$，映射$2^*$是$\mathbb{Q}$上乘以$2$的映射，是满射。因此，$\operatorname{Hom}(-, \mathbb{Q})$保持正合，而$\operatorname{Hom}(-, \mathbb{Z})$不能保持正合。

看看这里的“满射”是什么意思。从第一个$\mathbb{Z}$出发的映射$f$，是第二个$\mathbb{Z}$的子群$2\mathbb{Z}$上的映射。当每个这样的$f$都是整个$\mathbb{Z}$上的映射$g$的限制时，映射$2^*$是满射。对于$\mathbb{Q}$，满足$f(2) = q$的映射$f$来自满足$g(1) = q/2$的$g$。对于$\mathbb{Z}$，满足$f(2) = 1$的映射$f$不来自任何$g$，如@fig:injf-opening所示。

::: definition def:injf-injective (单射模)
设$R$是一个环。若每个$R$-线性映射$f: A \to E$都能沿每个左$R$-模的单射$R$-线性映射$i: A \to B$延拓，则左$R$-模$E$称为**单射模**。也就是说，存在$R$-线性映射$g: B \to E$，满足$gi = f$。
:::

::: lean def:injf-injective
:::

映射$g$是$f$从$A$到更大的模$B$的延拓。它不必唯一。这也是投射模的定义（@def:proj-projective），只是箭头反向：投射模沿满射提升映射，单射模沿单射延拓映射。图@fig:injf-dual-triangles在@sec:injf-table中把二者并列展示。

::: proposition prop:injf-injective-forms (单射性的三种形式) {lean="none: this library has only one of the implications"}
对于一个左 $R$-模 $E$，下列条件等价。

1. $E$是单射的。
2. 对于每一个短正合序列$0 \to A \xrightarrow{i} B \xrightarrow{p} C \to 0$，序列$0 \to \operatorname{Hom}_R(C, E) \xrightarrow{p^*} \operatorname{Hom}_R(B, E) \xrightarrow{i^*} \operatorname{Hom}_R(A, E) \to 0$是正合的。
3. 每个单射$R$-线性映射$j: E \to B$都可分裂：存在$r: B \to E$，使得$rj = 1_E$。于是$B = j(E) \oplus \ker r$。
:::

::: proof
1 与 2 等价。由@thm:hadj-left-exact的第2部分，2 中的序列除可能在$\operatorname{Hom}_R(A, E)$处外都是正合的。该处的正合性就是说$i^*$是满射，即每个$f: A \to E$都等于某个$g$的$gi$。每个单射$i: A \to B$都是短正合列$0 \to A \to B \to B/i(A) \to 0$的第一个映射。因此，2 与定义等价。

1 推出 3。将定义应用于$j$和$f = 1_E$，得到$r: B \to E$，满足$rj = 1_E$。映射$jr: B \to j(E)$在$j(E)$上是恒等映射，因此由@prop:modh-summand得$B = j(E) \oplus \ker jr$。由于$j$是单射，所以$\ker jr = \ker r$。

3 推出 1。设$i: A \to B$是单射，且$f: A \to E$。设$P$是$E \oplus B$模去子模$K = \{(f(a), -i(a)) : a \in A\}$所得的商，用$[e, b]$表示$(e, b)$的类。令$j(e) = [e, 0]$和$k(b) = [0, b]$。于是$ki(a) = [0, i(a)] = [f(a), 0] = jf(a)$，因此$ki = jf$。映射$j$是单射：若$(e, 0) \in K$，则存在$a$使$(e, 0) = (f(a), -i(a))$，于是$i(a) = 0$，从而$a = 0$且$e = 0$。由 3 存在$r: P \to E$满足$rj = 1_E$。令$g = rk$。于是$gi = rki = rjf = f$。
:::

最后一步中的模 $P$是 $i$ 和 $f$ 的推出。它沿着 $A$ 将 $B$ 与 $E$ 粘合。

::: example ex:injf-first (最初的例子)
1. 由@fig:injf-opening可知，$\mathbb{Z}$不是单射$\mathbb{Z}$-模。图 3 也显示了这一点。设$h: \mathbb{Q} \to \mathbb{Z}$是可加的。对每个$n \geq 1$，$h(1) = n\,h(1/n)$是$n$的倍数，因此$h(1) = 0$。于是$b\,h(a/b) = a\,h(1) = 0$，所以$h = 0$。因此$\operatorname{Hom}(\mathbb{Q}, \mathbb{Z}) = 0$，且包含映射$\mathbb{Z} \subset \mathbb{Q}$不分裂。
2. $\mathbb{Z}/2$不是单射$\mathbb{Z}$-模。映射$\mathbb{Z}/2 \to \mathbb{Z}/4$、$1 \mapsto 2$是单射，而且不分裂，因为$\mathbb{Z}/4$有阶为$4$的元素，而$\mathbb{Z}/2 \oplus \mathbb{Z}/2$没有。
3. 在域$k$上，每个向量空间$E$都是单射模。若$j: E \to B$是单射，取$j(E)$的一组基，将其扩充为$B$的一组基（@thm:fld-basis-exists保证可以扩充）。令$r$把新基向量映到$0$，把$j(e)$映到$e$。
4. $\mathbb{Q}$和$\mathbb{Q}/\mathbb{Z}$都是单射$\mathbb{Z}$-模。@sec:injf-baer证明了这一点。
:::

单射模的直积是单射模，单射模的直和项也是单射模（@exr:injf-products）。

::: check chk:injf-injective
1. 用形式 3 证明 $\mathbb{Z}/3$不是一个注入 $\mathbb{Z}$-模。
2. 设$f: 3\mathbb{Z} \to \mathbb{Q}$是满足$f(3) = 1$的映射。求$f$到$\mathbb{Z}$的所有延拓。
3. 设$E$是单射，且设$E \subseteq B$。证明每个同态$E \to M$可延拓为一个同态$B \to M$。
:::
