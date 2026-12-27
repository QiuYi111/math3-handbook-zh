---
title: G13 回顾的 A7、F6 和 G7 的内容
---

本书不再重复证明A7、F6、G7及其余闭包卷册已经证明过的结论。本页列出前四章回顾的内容，每组思想一段短文，按各章首次使用的顺序排列。每段都注明前面各卷的标签，你可以直接打开定义或定理本身。从第五章起，每章都在需要的地方回顾所需内容。在多个章节中反复出现的方案见@sec:g13-how-to-use。

## 自第一章起使用

**层。** 空间$X$上的预层为每个开集$F(U)$指定一个集合$U$，并为每个包含关系指定一个限制映射（@def:shv-presheaf）。当每一个相容的截面族都恰好粘合成一个截面时（@def:shv-sheaf），它就是一个层。这个条件说明某个图表是等化子（@thm:shv-equalizer）。第一章讨论环层和模层，并在开集的一个基上检验这个条件。

**茎。** 茎$F_x$是集合$F(U)$在包含$x$的开集$U$上取滤过余极限，一个截面在其中的像称为它的芽（@def:shv-stalk）。滤过余极限中的每个元素都来自某一阶段，两个元素在某个更晚阶段相等时，它们就相等（@prop:lim-filtered-set）。层的两个截面如果有相同的芽，就相等（@prop:shv-germs-equal）。层的态射是同构，当且仅当它在每个茎上都是双射（@thm:shv-stalks-iso）。

**预层的层。** 每个预层$F$都有一个层化$F^{\#}$，其茎（stalk）相同，且从$F$到任一层的每个态射都恰好通过它一次（@def:shv-sheafification，@thm:shv-sheafification）。常数层由此来自常数预层（@def:shv-constant，@prop:shv-constant）。在点$x$处的尖点层（skyscraper sheaf）在包含$x$的每一个开集上取相同的值（@def:shv-skyscraper）。

**层的正合序列。** 一个空间上的阿贝尔群层构成阿贝尔范畴。一个这样的层序列正合，当且仅当它在每个茎上都正合（@thm:shv-abelian）。满射到某个层的映射，在全局截面上不一定是满射（@prop:shv-exponential）。第一章和第八章都使用了这两个事实。

**直接像与逆像。** 对于连续映射$f : X \to Y$，层$f_\ast F$在$V$上的截面是$F(f^{-1}(V))$，而$f^{-1}G$是由$G$在像附近的截面构造的（@def:shv-images）。函子$f^{-1}$是$f_\ast$的左伴随（@thm:shv-image-adjunction）。第一章用它把环层的映射写成两种形式。

## 从第二章开始使用

**环的谱。** $\operatorname{Spec} A$是$A$的素理想集合（@def:prsp-spectrum）。其闭集是包含理想$I$的素理想集合$V(I)$（@def:prsp-zariski，@prop:prsp-closed-sets）。根理想与闭集一一对应（@thm:prsp-correspondence）。环映射$A \to B$给出连续映射$\operatorname{Spec} B \to \operatorname{Spec} A$（@prop:prsp-functorial）。$\operatorname{Spec} A$的每个开覆盖都有有限子覆盖（@prop:prsp-quasi-compact）。既开又闭的子集与$A$的幂等元一一对应（@prop:prsp-idempotents）。$\mathbb{Z}[x]$的素理想有四种：$(0)$、$(p)$、$(f)$和$(p, g)$（@exr:prsp-dim-zx）。其中$p$是素数，$f$是正次数的本原不可约多项式，$g$是模$p$不可约的首一多项式。

**一般点与分支。** 不可约闭集就是集合$V(\mathfrak{p})$，而$\mathfrak{p}$是$V(\mathfrak{p})$的唯一一般点（@def:prsp-generic-point，@thm:prsp-irreducible）。每个素理想都包含一个极小素理想（@prop:prsp-minimal-exist），极小素理想对应不可约分支（@cor:prsp-minimal-components）。诺特环的谱只有有限个分支（@prop:prsp-noetherian-space，@thm:prsp-components）。

**局部化。** $A_f$是分数$a/f^n$构成的环（@def:lclz-away），且同构于$A[x]/(fx - 1)$（@prop:lclz-away-quotient）。对于素理想$\mathfrak{p}$，$A_{\mathfrak{p}}$是满足$s \notin \mathfrak{p}$的分数$a/s$构成的局部环（@def:lclz-at-prime，@prop:lclz-local）。从$A$出发的映射只要把分母映成单位，就唯一地延拓到分数上（@thm:lclz-universal）。$S^{-1}A$的素理想是$A$中不与$S$相交的素理想（@thm:lclz-prime-correspondence）。第二章把$A_f$看作$D(f)$上的函数，把$A_{\mathfrak{p}}$看作一个茎。

**局部问题。** 局部化是正合的（@prop:injf-localization-exact）。它与商、两个子模的和及交相容（@prop:lclz-operations）。一个模是$0$，一个映射是单射或满射，一个序列正合，只要在每个极大理想处成立即可（@prop:lclz-exact-local）。一个环是约化的，当且仅当它的所有局部环都是约化的（@prop:lclz-reduced-local）。

**剩余域与纤维。** 素理想的剩余域是$k(\mathfrak{p}) = A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}}$（@def:lclz-residue-field）。对于环映射$A \to B$，$B$中在$\mathfrak{p}$之上的素理想是$B \otimes_A k(\mathfrak{p})$的素理想（@thm:lclz-fibre）。第二章称这个域为$\kappa(x)$，第四章把纤维做成概型。

**素理想很少的环。** 有限维域代数都是阿廷环（@prop:nart-finite-algebra），而阿廷环是有限个阿廷局部环的乘积（@thm:nart-structure）。对于两两互素的理想，中国剩余定理把一个商环写成乘积（@thm:rcrt-crt）。第二章用这些结果求有限环的谱。

**范畴等价与伴随函子。** 一个函子是范畴等价，当且仅当它是全忠实的，并且每个对象都同构于其像中的某个对象（@thm:eqv-criterion）。它保持同构、单态以及初始对象和终止对象（@prop:eqv-preserves）。对偶等价反转箭头方向（@def:eqv-dual）。一个函子的两个左伴随在保持单位的方式下唯一同构（@def:adj-adjunction，@thm:adj-unique）。对于阿贝尔范畴之间的加法函子，左伴随是右正合的，右伴随是左正合的（@prop:abc-adjoint-exact）。第二章证明环与仿射概型对偶等价。

**仿射簇的对照表。** 在代数闭域上，仿射簇$X$的点是$k[X]$的极大理想（@thm:avar-dictionary）。所以$X$是$\operatorname{Spec} k[X]$的闭点构成的空间（@prop:avar-closed-points）。多项式映射$X \to Y$与$k[Y] \to k[X]$的$k$-代数同态（@thm:avar-pullback）对应。对于拟射影簇$X$，$X$上的正则函数环取代$k[X]$（@prop:mrat-to-affine）。第二章对从任意局部环空间到仿射概型的映射证明了这一点。

## 自第三章起使用

**域上的射影空间。** $\mathbb{P}^n$的点是$k^{n + 1}$中过原点的直线（@def:pvar-space），并且$\mathbb{P}^n$由$n + 1$个标准仿射片覆盖（@def:pvar-piece）。在含$q$个元素的域上，它有$1 + q + \dots + q^n$个点（@prop:pvar-count-space）。第三章在任意环上粘合同样的片。

**作为粘合空间的簇。** 带函数的空间在每个开集上都有一个取值于$k$的函数环（@def:vspc-space）。仿射簇粘合成预簇（@def:vspc-prevariety，@thm:vspc-gluing）。簇是带有闭对角线的预簇（@def:vspc-variety）。第三章把簇变为概型，第六章再次讨论对角线条件。

**有限型代数的闭点。** 如果一个域作为$k$上的代数由有限多个元素生成，那么它是$k$的有限扩张（@thm:nlst-zariski）。所以$k$上仿射代数的每个极大理想，其剩余域都是$k$的有限扩张（@prop:nlst-residue-fields）。在这样的代数中，以及在$\mathbb{Z}$上的有限型代数中，每个素理想都是极大理想的交（@prop:nlst-jacobson）。在第二种情形下，极大理想的剩余域都是有限的（@prop:nlst-z-residue）。

## 从第四章开始使用

**拉回。** $X \to Z$和$Y \to Z$的拉回是一个对象$P$，它同时映射到两者，其他这样的对象都唯一地通过它分解（@def:lim-pullback）。两个并排的拉回方块构成一个拉回矩形（@prop:lim-pasting）。当$Z$是终止对象，即每个对象到它恰好有一个态射（@def:lim-terminal）时，拉回就是积。概型的纤维积是概型范畴中的拉回。

**代数的张量积。** 两个$R$-代数的张量积仍是$R$-代数。对于交换的$A$、$B$和$C$，$R$-代数的映射$A \to C$和$B \to C$恰好来自一个映射$A \otimes_R B \to C$（@thm:tnsm-algebra）。环$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$同构于$\mathbb{C} \times \mathbb{C}$（@prop:tnsm-cc），所以两个点的积可以有两个点。函子$M \otimes_R -$是右正合的（@thm:tnsm-right-exact）。

**可表函子。** 一个函子是可表的，当它同构于$\operatorname{Hom}(-, A)$或$\operatorname{Hom}(A, -)$，其中对象为$A$（@def:yon-representable）。由米田引理，从$\operatorname{Hom}(-, X)$到$F$的自然变换就是$F(X)$的元素（@thm:yon-lemma）。所以只要知道所有到某对象的映射，就知道这个对象（@cor:yon-iso）。一个表示等价于一个泛元素（@def:yon-universal-element，@prop:yon-universal）。第四章用它研究到纤维积的映射，第十二章在此基础上建立理论。

**射影空间的乘积。** 由塞格雷嵌入，$\mathbb{P}^n \times \mathbb{P}^m$成为射影簇（@prop:mrat-segre）。第7章在任意基域上证明了这一点。
