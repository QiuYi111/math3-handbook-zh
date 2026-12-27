---
title: 可表函子
---

函子$H \colon \mathcal{C} \to \mathsf{Set}$可表，当且仅当存在对象$A$使$H \cong \mathcal{C}(A, -)$（@def:yon-representable）。第4章已证明，这当且仅当元素范畴$\operatorname{el}(H)$有初始对象（@thm:yon-elements）。结合@thm:aft-initial，这给出了与@thm:aft-general形式相同的可表性判据。

::: theorem thm:aft-representable (可表性定理) {lean="none: this library has only one direction, not the converse that gives a representable functor"}
设$\mathcal{C}$为一个完备范畴，设$H \colon \mathcal{C} \to \mathsf{Set}$为一个函子。则$H$是可表示的，当且仅当$H$保持极限，并且存在一组对$(A_i, x_i)$$i \in I$，满足$x_i \in H(A_i)$，具有如下性质：对每个对象$Y$和每个$y \in H(Y)$，存在$i \in I$和$h \colon A_i \to Y$，使得$H(h)(x_i) = y$成立。
:::

::: proof
若$H \cong \mathcal{C}(A, -)$，则由@thm:lim-hom-preserves，$H$保持极限。万有元素$x \in H(A)$给出集合$\{(A, x)\}$，由@def:yon-universal-element知它具有所需性质。

反之，设$\mathbf{1} = \{\ast\}$。元素$y \in H(Y)$是映射$\mathbf{1} \to H(Y)$，所以$\operatorname{el}(H)$是逗号范畴$(\mathbf{1} \downarrow H)$。由于$H$保持极限，由@lem:aft-comma-complete知该范畴是完备的。对$(A_i, x_i)$构成它的弱初始集。由@thm:aft-initial知，$\operatorname{el}(H)$有初始对象，由@thm:yon-elements知，该对象是$H$的万有元素。所以$H$可表。
:::

该定理只在单个对象$\mathbf{1}$处使用解集，而@thm:aft-general需要在每个集合$X$处都有解集。下面有四个例子。前三个中，表示对象可以手工构造，但定理无需构造就证明了其存在。第四个函子不可表。

1. 设$H \colon \mathsf{Grp} \to \mathsf{Set}$把$G$映到满足$a^2 = b^3$的对$(a, b) \in G \times G$构成的集合。群的积和等化子在底层集上计算（@prop:lim-grp-creates），而关系$a^2 = b^3$在积或子群中成立，当且仅当它在每个因子中或在整个群中成立。所以$H$保持积和等化子，从而保持所有极限。$G$中的对$(a, b)$位于可数子群$\langle a, b \rangle$中，这由@prop:aft-size-bound得到。所以由底层集是$\mathbb{N}$的子集的群$K$及对$(K, (a, b))$构成的集合就是定理中的集合。表示对象是群$\langle a, b \mid a^2 = b^3 \rangle$，它由生成元与关系给出（A3，第11章）。
2. 设$H \colon \mathsf{CRing} \to \mathsf{Set}$把交换环映到其单位集合$R^{\times}$。乘积的单位是单位族。若$u$是$R$的单位且属于$f, g \colon R \to R'$的等化子，则$u^{-1}$也是，因为$f(u^{-1}) = f(u)^{-1} = g(u)^{-1} = g(u^{-1})$。所以$H$保持极限。单位$u$属于由$u$和$u^{-1}$生成的可数子环。定理给出表示对象，由@prop:yon-ring-units知它就是$\mathbb{Z}[x, x^{-1}]$。
3. 设$R$为交换环，$M$和$N$为$R$-模。设$H \colon \mathsf{Mod}_R \to \mathsf{Set}$把$L$映到双线性映射$M \times N \to L$的集合。它保持极限，因为双线性可在乘积的每个坐标中检验，也可在子模所属的整个模中检验。双线性映射$b$的值落在由$b(M \times N)$生成的子模中，该子模至多有$\max(|M \times N|, |R|, \aleph_0)$个元素。表示对象是张量积$M \otimes_R N$，其万有双线性映射为$(m, n) \mapsto m \otimes n$。
4. 设$H \colon \mathsf{CBA} \to \mathsf{Set}$把$B$映到$B$中序列的集合$B^{\mathbb{N}}$。它是遗忘函子的若干副本的乘积，所以保持极限。它不可表：若可表，表示对象应是$\mathbb{N}$上的自由完备布尔代数，但由@sec:aft-question知它不存在。所以由该定理，不存在具有所需性质的对的集合。

在代数拓扑中，布朗表示定理判定一个定义在点标连通CW复形的同伦范畴上的反变函子何时可表示。同伦范畴只有很少极限，因此在@thm:aft-representable中，关于空间楔和Mayer-Vietoris方形的两个较弱条件充当极限的作用。

::: check chk:aft-representable
1. 哪个群表示函子$\mathsf{Grp} \to \mathsf{Set}$？该函子将$G$映到其满足$a^2 = 1$的元素$a$的集合。
2. 将$X$映到$X \times X$的函子$\mathsf{Set} \to \mathsf{Set}$是否保持极限？哪个集合表示它？
3. 把$G$映到其阶恰好为$2$的元素所成集合的函子$\mathsf{Grp} \to \mathsf{Set}$为什么不保持极限？
:::
