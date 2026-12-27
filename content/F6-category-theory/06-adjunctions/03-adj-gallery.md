---
title: 伴随一览
---

一旦知道该寻找什么，伴随就会出现在前面各卷的各个部分。本节收集来自群、环、空间、向量空间和集合的例子。对每个例子，我们给出同态集之间的双射，通常还给出单位和余单位。

## 阿贝尔化

设$G'$为群$G$的换位子群，$\pi_G \colon G \to G/G'$为商映射。阿贝尔化$G^{\mathrm{ab}} = G/G'$是阿贝尔群，由 A3 的@prop:hom-abelianization可知，从$G$到阿贝尔群的每个同态都恰好以一种方式通过$\pi_G$分解。同态$f \colon G \to H$把换位子映到换位子，因此诱导出$f^{\mathrm{ab}} \colon G^{\mathrm{ab}} \to H^{\mathrm{ab}}$，这使阿贝尔化成为函子（@prop:fnt-abelianization-natural）。

::: proposition prop:adj-abelianization (阿贝尔化是左伴随)
设$I \colon \mathsf{Ab} \to \mathsf{Grp}$为包含函子。则$(-)^{\mathrm{ab}} \dashv I$，其双射为
$$ \mathsf{Ab}(G^{\mathrm{ab}}, A) \to \mathsf{Grp}(G, I(A)), \qquad h \mapsto h \circ \pi_G . $$
单位是$\pi_G \colon G \to G^{\mathrm{ab}}$，余单位$\varepsilon_A \colon A^{\mathrm{ab}} \to A$是同构$A/\{0\} \cong A$。
:::

::: proof
由 A3 第3部分的@prop:hom-abelianization，商映射$\pi_G$是从$G$到$I$的万有箭头。因此@thm:adj-universal-arrows给出左伴随，其单位为$\pi$。定理构造的函子把$f$映到满足$h \circ \pi_G = \pi_H \circ f$的唯一同态$h$，这就是$f^{\mathrm{ab}}$。对于阿贝尔群$A$，其换位子群是平凡的。由@thm:adj-unit-counit，余单位$\varepsilon_A$是$1_A$的转置，即满足$A^{\mathrm{ab}} \to A$的同态$\varepsilon_A \circ \pi_A = 1_A$。由于$\pi_A$是同构$A \to A/\{0\}$，$\varepsilon_A$就是它的逆。
:::

::: lean prop:adj-abelianization
:::

例如，$S_3^{\mathrm{ab}} = S_3/A_3 \cong \mathbb{Z}/2$就是符号映射。于是从$S_3$到阿贝尔群$A$的同态，就是$A$中每个满足$2a = 0$的元素$a$所对应的同态$\mathbb{Z}/2 \to A$。在$S$上的自由群的阿贝尔化是$\mathbb{Z}^{(S)}$，如@sec:adj-preserves通过复合伴随所示。

## 群环与单位

对于一个环$R$，其单位构成一个群$R^{\times}$，称为单位群，环同态将单位映射为单位。因此$R \mapsto R^{\times}$是一个函子$\mathsf{Ring} \to \mathsf{Grp}$。它有一个左伴随函子。

设$G$为群。群环$\mathbb{Z}[G]$是自由阿贝尔群$\mathbb{Z}^{(G)}$，以$g \in G$中的$e_g$为基，并带有乘法运算。
$$ \Big(\sum_g a_g e_g\Big) \Big(\sum_h b_h e_h\Big) = \sum_{g, h} a_g b_h \, e_{gh} . $$
乘积是双线性的，结合性来自$G$的结合性；而$e_1$是$G$的单位$1$对应的元素，因而是这个环的单位元。所以$\mathbb{Z}[G]$是环，它交换当且仅当$G$是阿贝尔群。每个$e_g$都是可逆元，逆元为$e_{g^{-1}}$。由@exr:adj-group-ring可知，环同态$\mathbb{Z}[G] \to R$与群同态$G \to R^{\times}$是同一回事，因此$\mathbb{Z}[G] \dashv (-)^{\times}$。例如把群$\mathbb{Z}/n$记作加法群，于是$e_0$是$\mathbb{Z}[\mathbb{Z}/n]$的单位元。从$\mathbb{Z}[\mathbb{Z}/n]$到交换环$R$的同态，就是满足$u^n = 1$的元素$u \in R$，也就是$\mathbb{Z}/n$的生成元$1$的基元$e_1$的像。由 A4 的@prop:pring-universal，从$\mathbb{Z}[x]/(x^n - 1)$到$R$的同态也是同一回事。所以这两个环在$\mathsf{CRing}$上表示同一个函子，因而在反范畴中应用@cor:yon-iso即得$\mathbb{Z}[\mathbb{Z}/n] \cong \mathbb{Z}[x]/(x^n - 1)$。

## 离散、遗忘与密着

遗忘函子$U \colon \mathsf{Top} \to \mathsf{Set}$有左伴随和右伴随。对于集合$S$，令$D(S)$为$S$配有离散拓扑，其中每个子集都是开集；令$I(S)$为$S$配有不离散拓扑，其中只有$\varnothing$和$S$是开集。一个集合间的映射$S \to T$既作为$D(S) \to D(T)$连续，又作为$I(S) \to I(T)$连续，因此$D$和$I$是$\mathsf{Set} \to \mathsf{Top}$的函子。

::: proposition prop:adj-discrete-indiscrete (离散空间与不连续空间)
存在伴随$D \dashv U \dashv I$。对于集合$S$和空间$X$，
$$ \mathsf{Top}(D(S), X) = \mathsf{Set}(S, U(X)) , \qquad \mathsf{Set}(U(X), S) = \mathsf{Top}(X, I(S)) , $$
其中两个双射都把映射映到它自身。
:::

::: proof
每个映射$f \colon D(S) \to X$都是连续的，因为对每个$V$，$f^{-1}(V)$在$D(S)$中都是开集。每个映射$g \colon X \to I(S)$都是连续的，因为$g^{-1}(\varnothing) = \varnothing$和$g^{-1}(S) = X$都是开集。所以两个等式两边都是同一批映射。这些双射是恒等映射，所以自然性说的是：先与连续映射$u$复合，再忘掉拓扑，等同于先忘掉拓扑，再与$U(u)$复合。这成立是因为$U$不改变映射。
:::

::: lean prop:adj-discrete-indiscrete
:::

$D \dashv U$的单位是恒等映射$S \to U(D(S))$，余单位$D(U(X)) \to X$是点的恒等映射，它从离散拓扑连续地映入$X$的拓扑。对于$U \dashv I$，单位是恒等映射$X \to I(U(X))$，它连续地映入不离散拓扑。@fig:adj-gallery画出了三个函子，当上方函子是下方函子的左伴随时，在两个函子之间用符号$\bot$表示。

::: figure fig:adj-gallery {fig=f6-adj-gallery width=0.6}
集合与空间之间的三个函子$D \dashv U \dashv I$。离散函子$D$和不离散函子$I$从$\mathsf{Set}$到$\mathsf{Top}$，遗忘函子$U$则反向。 $D$是$U$的左伴随，$U$是$I$的左伴随。该程序列出了至多$3$个点的集合上的所有拓扑：共有$1$、$1$、$4$和$29$种。对于每个空间$X$和至多$3$个元素的集合$S$，它计算连续映射$D(S) \to X$和$X \to I(S)$，并检验它们恰好是集合间映射$S \to U(X)$和$U(X) \to S$。
:::

由@sec:adj-preserves可知，离散函子$D$在整个$\mathsf{Top}$上没有左伴随。在局部路径连通空间上它有左伴随。从这样的空间$X$到离散空间的连续映射，在每个路径分支上是常值的，因此是路径分支集合$\pi_0(X)$上的一个映射。反过来，这样的空间的路径分支是开集，所以每个在路径分支上为常值的映射都连续（@exr:adj-pi0）。

## 对角线、积与余积

设$\mathcal{C}$为范畴，$\Delta \colon \mathcal{C} \to \mathcal{C} \times \mathcal{C}$为对角函子，$\Delta(Z) = (Z, Z)$，$\Delta(f) = (f, f)$。范畴$\mathcal{C} \times \mathcal{C}$中的态射$\Delta(Z) \to (X, Y)$是一对态射$Z \to X$和$Z \to Y$。由@def:lim-product，这样的对通过$(f, g) \mapsto \langle f, g \rangle$对应于态射$Z \to X \times Y$。所以
$$ (\mathcal{C} \times \mathcal{C})(\Delta(Z), (X, Y)) \cong \mathcal{C}(Z, X \times Y) . $$
当$\mathcal{C}$有二元积时，为每一对选一个积，就是一个函子$\times \colon \mathcal{C} \times \mathcal{C} \to \mathcal{C}$。这是由@thm:adj-universal-arrows的对偶形式以及$\Delta \dashv \times$得到的。同样，当$\mathcal{C}$有二元余积时，$\sqcup \dashv \Delta$：
$$ \mathcal{C}(X \sqcup Y, Z) \cong (\mathcal{C} \times \mathcal{C})((X, Y), \Delta(Z)) , \qquad [f, g] \mapsto (f, g) . $$
$\Delta \dashv \times$在$(X, Y)$处的余单位是投影对$(p_X, p_Y) \colon \Delta(X \times Y) \to (X, Y)$，在$Z$处的单位是对角映射$\langle 1_Z, 1_Z \rangle \colon Z \to Z \times Z$。@fig:adj-diagonal画出了两个伴随。

::: figure fig:adj-diagonal {fig=f6-adj-diagonal width=0.85}
余积、对角和乘积：$\sqcup \dashv \Delta \dashv \times$。左：一对映射$X \to Z$和$Y \to Z$，一个$\mathsf{Set} \times \mathsf{Set}$的态射$(X, Y) \to \Delta(Z)$，对应一个映射$X \sqcup Y \to Z$。右：一对映射$Z \to X$和$Z \to Y$，一个态射$\Delta(Z) \to (X, Y)$，对应一个映射$Z \to X \times Y$。程序处理所有元素个数不超过$3$的集合$X$、$Y$、$Z$。它验证映射$X \sqcup Y \to Z$（其中$X \sqcup Y = (X \times \{1\}) \cup (Y \times \{2\})$）与通过限制得到的映射对$X \to Z$和$Y \to Z$一一对应。它也验证映射$Z \to X \times Y$与通过两个投影得到的映射对$Z \to X$和$Z \to Y$相对应。
:::

在$\mathsf{Set}$中，左伴随是不交并，右伴随是笛卡尔积。在$\mathsf{Ab}$中，两者都是直和$X \oplus Y$，但单位和余单位不同。在偏序集的范畴中，对角函子的左右伴随都存在，当且仅当该偏序集有所有二元交和并。

## 指数对象

在$\mathsf{Set}$中，两个变量的映射就是值也是映射的单变量映射。对于集合$X$、$Y$和$Z$，令$Z^Y$为所有映射$Y \to Z$的集合。映射$f \colon X \times Y \to Z$给出它的柯里化形式$\hat f \colon X \to Z^Y$，$\hat f(x)(y) = f(x, y)$。

::: proposition prop:adj-exponential (指数律作为伴随)
1. 对于每个集合$Y$，函子$- \times Y \colon \mathsf{Set} \to \mathsf{Set}$是$(-)^Y$的左伴随，双射$f \mapsto \hat f$从$\mathsf{Set}(X \times Y, Z)$到$\mathsf{Set}(X, Z^Y)$。
2. 设$Y$是局部紧豪斯多夫空间，$C(Y, Z)$是连续映射$Y \to Z$的空间，配以紧开拓扑。则$- \times Y \colon \mathsf{Top} \to \mathsf{Top}$是$C(Y, -)$的左伴随，由同一个双射$f \mapsto \hat f$给出。
:::

::: proof
1. $f \mapsto \hat f$的逆映射将$g \colon X \to Z^Y$映射到$(x, y) \mapsto g(x)(y)$。对于$u \colon X' \to X$和$k \colon Z \to Z'$，式@eq:adj-natural的两边都将$(x', y)$映射到$k(f(u(x'), y))$，因此该双射是自然的。
2. 由G1的第一部分@thm:fsp-exponential-law，若$f$连续，则每个$\hat f(x)$连续，且$\hat f \colon X \to C(Y, Z)$连续。由该定理的第二部分，当$Y$局部紧豪斯多夫时，连续的$g \colon X \to C(Y, Z)$是关于连续映射$f(x, y) = g(x)(y)$的$\hat f$。所以$f \mapsto \hat f$是连续映射之间的双射。自然性就是第一部分的计算，因为$C(Y, k)$是与$k$的复合，且$u \times 1_Y$连续。
:::

::: lean prop:adj-exponential
:::

在$Z$处的余单位是求值映射$\mathrm{ev} \colon Z^Y \times Y \to Z$，$(g, y) \mapsto g(y)$，它是$1_{Z^Y}$的转置。在$X$处的单位是$X \to (X \times Y)^Y$，$x \mapsto (y \mapsto (x, y))$。由@eq:adj-transpose，每个$f \colon X \times Y \to Z$都是$\mathrm{ev} \circ (\hat f \times 1_Y)$，而@fig:adj-exponential对三个小集合展示了这一点。命题给出了有限集合的计数$|Z|^{|X| |Y|} = (|Z|^{|Y|})^{|X|}$。

::: figure fig:adj-exponential {fig=f6-adj-exponential width=0.85}
有限集合上的映射$X \times Y \to Z$及其柯里化形式。左图：映射$f \colon X \times Y \to Z$分解为$\mathrm{ev} \circ (\hat f \times 1_Y)$，其中$\mathrm{ev} \colon Z^Y \times Y \to Z$是求值映射，$\hat f \colon X \to Z^Y$是柯里化形式。箭头$\hat f \times 1_Y$是虚线。右图：$X = \{0, 1, 2\}$、$Y = \{0, 1\}$和$Z = \{0, 1\}$，当$x + y$为奇数时，有$f(x, y) = 1$。网格显示$f$的值，实心点表示$1$，每一列是映射$\hat f(x) \colon Y \to Z$。程序检验柯里化是从$2^6 = 64$个映射$X \times Y \to Z$到$(2^2)^3 = 64$个映射$X \to Z^Y$的双射，并且对每个$f$，$\mathrm{ev} \circ (\hat f \times 1_Y) = f$。它还检验关于$X$的自然性：对$u \colon X' \to X$，$f \circ (u \times 1_Y)$的柯里化形式是$\hat f \circ u$。
:::

@prop:adj-exponential的第二部分，是用伴随的语言表述的G1中的指数律。对某些空间$Y$，例如$\mathbb{Q}$，函子$- \times Y$在$\mathsf{Top}$上没有右伴随。与$\mathbb{Q}$作乘积并不保持某些商映射，而@sec:adj-preserves表明左伴随保持余极限，例如商。

同样的模式也适用于向量空间。设$V$是域$K$上的向量空间，$\operatorname{Hom}(V, W)$是线性映射$V \to W$的空间。线性映射$U \otimes V \to W$是双线性映射$U \times V \to W$，这是张量积的定义（A2，@thm:tp-universal）。双线性映射$\beta$是从$U$到$\operatorname{Hom}(V, W)$的线性映射$u \mapsto \beta(u, -)$。所以
$$ \mathsf{Vect}_K(U \otimes V, W) \cong \mathsf{Vect}_K(U, \operatorname{Hom}(V, W)) , $$
关于$U$和$W$自然，并且$- \otimes V \dashv \operatorname{Hom}(V, -)$。

## 像与原像

偏序集是一个范畴，当$x \le y$时有一个态射$x \to y$；单调映射就是函子。在偏序集之间，每个态射方块都可交换，所以伴随的自然性自动成立。单调映射的伴随$F \dashv G$说的是
$$ F(x) \le y \iff x \le G(y) . $$

设$f \colon X \to Y$是集合间的映射，用包含关系给$X$的子集和$Y$的子集排序。像$f_\ast(A) = f(A)$和原像$f^\ast(B) = f^{-1}(B)$都是单调的，且
$$ f(A) \subseteq B \iff A \subseteq f^{-1}(B) , $$
因为两者都表示：对每个$a \in A$，$f(a) \in B$。所以$f_\ast \dashv f^\ast$。原像也有右伴随。令$\forall_f(A) = \{y \in Y : f^{-1}(\{y\}) \subseteq A\}$。则$f^{-1}(B) \subseteq A$成立当且仅当每个$y \in B$的纤维在$A$中，也就是当且仅当$B \subseteq \forall_f(A)$。所以$f_\ast \dashv f^\ast \dashv \forall_f$。

对于投影 $f \colon X \times Y \to Y$，$X \times Y$的子集 $A$ 是一个关系。则 $f_\ast(A)$ 是满足 $(x, y) \in A$ 对某个 $x$ 成立的 $y$ 的集合，而 $\forall_f(A)$ 是满足 $(x, y) \in A$ 对所有 $x$ 成立的 $y$ 的集合。逻辑中的两个量词是逆像的两个伴随，这是 Lawvere 的观察（@exr:adj-lawvere）。@sec:adj-galois 研究一般的偏序集之间的伴随。

::: check chk:adj-gallery
1. 计算四元数群$Q_8$的阿贝尔化，并计算从$Q_8$到$\mathbb{Z}/4$的同态个数。
2. 设 $f \colon \{1, 2, 3\} \to \{a, b\}$ 将 $1, 2$ 映到 $a$，将 $3$ 映到 $b$。计算 $f_\ast(\{1\})$、$f^\ast(\{a\})$、$\forall_f(\{1, 3\})$ 和 $\forall_f(\{1, 2\})$。
3. 设 $Y = \{0, 1\}$。描述单位 $X \to (X \times Y)^Y$ 在 $X = \{\ast\}$ 处的情况，并计算映射 $X \times Y \to Z$ 对于 $|X| = 2$ 和 $|Z| = 3$ 的个数。
:::
