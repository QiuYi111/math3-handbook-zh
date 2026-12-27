---
title: 分类定理
---

还有两个问题。紧连通群是否由其根数据决定？每个根数据是否都对应某个群？对于环面，答案很简单：数据是一个不含根的格，格$X^\vee$给出环面$iV/2\pi iX^\vee$，其中$V = X^\vee \otimes \mathbb{R}$。现在加入根。

## 唯一性

::: theorem thm:ccls-uniqueness (根数据决定了该群) {lean="none: the proof is long and is left to a later pass"}
设$G$和$G_1$为紧连通李群，其极大环面分别为$T$和$T_1$，设$f \colon X_*(T) \to X_*(T_1)$为其根数据的同构。

1. 存在同构$\phi \colon G \to G_1$，满足$\phi(T) = T_1$，且它在$i\mathfrak{t}$上的导数为$f$。
2. 如果$\phi'$是另一个这样的同构，那么存在$t \in T$，使得对所有$x \in G$都有$\phi'(x) = \phi(txt^{-1})$。
:::

::: proof
计划如下。李代数同构定理给出复李代数的一个同构。我们选择根向量，使它把$\mathfrak{g}$映到$\mathfrak{g}_1$。然后由格可知，它可以从万有覆盖群下降到$G$和$G_1$。

*第一部分，李代数。* 我们将$f$延拓成一个线性同构$i\mathfrak{t} \to i\mathfrak{t}_1$。它把$G$的余根映到$G_1$的余根。它也把$i\mathfrak{z}$映到$i\mathfrak{z}_1$，因为这些集合正是所有根的公共零点集。设$\{\alpha_1, \dots, \alpha_\ell\}$是$\Phi$的一个基。元素$\beta_i = f_*\alpha_i$构成$G_1$的根的一个基，而$f_*$给出了根系的同构。由@thm:mtor-su2-root可知，存在$E_i \in \mathfrak{g}_{\alpha_i}$，使得$F_i = -\sigma E_i$满足$[E_i, F_i] = \alpha_i^\vee$。对$\beta_i$，用同样的方法选取$E'_i$和$F'_i = -\sigma_1E'_i$，其中$\sigma_1$是$(\mathfrak{g}_1)_{\mathbb{C}}$的共轭。由@thm:ccls-isomorphism可知，存在同构$g \colon \mathfrak{s}_{\mathbb{C}} \to (\mathfrak{s}_1)_{\mathbb{C}}$，满足$E_i \mapsto E'_i$和$F_i \mapsto F'_i$。当$\Phi = \varnothing$时，两个代数都是$0$。

映射$g\sigma$和$\sigma_1g$是共轭线性的，保持括号，并且在$E_i$和$F_i$上一致。这些元素生成$\mathfrak{s}_{\mathbb{C}}$，因此$g\sigma = \sigma_1g$成立，且$g(\mathfrak{s}) = \mathfrak{s}_1$成立。又有$g(\alpha_i^\vee) = \beta_i^\vee = f(\alpha_i^\vee)$，所以在$i\mathfrak{t}_{\mathfrak{s}}$上$g = f$成立。结合$i\mathfrak{z}$上的$f$，我们得到李代数的同构$\psi \colon \mathfrak{g} \to \mathfrak{g}_1$，其复线性扩张在$i\mathfrak{t}$上是$f$。

*第一部分，群。* 设$q \colon \widehat G \to G$和$q_1 \colon \widehat G_1 \to G_1$为万有覆盖。由@thm:lcor-integrate可知，$\psi$是某个同构$\Psi \colon \widehat G \to \widehat G_1$的导数。@thm:ccls-fundamental-group的证明表明
$$ \ker q = \{ \widehat{\exp}(2\pi iH) : H \in X_*(T) \} , $$ {#eq:ccls-kernel}
对$q_1$同样成立。由于$f$把$X_*(T)$映满$X_*(T_1)$，我们得到$\Psi(\ker q) = \ker q_1$。于是$\Psi$给出同构$\phi \colon G \to G_1$，其导数为$\psi$。并且$\phi(T) = \exp(\psi(\mathfrak{t})) = T_1$。

*第二部分。* $G$的自同构$\chi = \phi^{-1} \circ \phi'$在$T$上是恒等映射。因此$d\chi$把每个根空间映到自身，并且$d\chi(E_i) = c_iE_i$，其中$c_i \in \mathbb{C}$。由于$d\chi$与$\sigma$可交换，我们有$d\chi(F_i) = \bar c_iF_i$。括号$\alpha_i^\vee$保持不变，所以$|c_i| = 1$。各个$\alpha_i$在$i\mathfrak{t}$上线性无关，因此存在$H \in i\mathfrak{t}$，对所有$i$都有$e^{i\alpha_i(H)} = c_i$。对$t = \exp(iH)$，映射$\operatorname{Ad}(t)$和$d\chi$在$\mathfrak{t}$上、在$E_i$上以及在$F_i$上一致。这些生成$\mathfrak{g}_{\mathbb{C}}$，所以$\chi(x) = txt^{-1}$。
:::

::: corollary cor:ccls-isomorphic (同构群) {lean="none: the proof needs the uniqueness and existence theorems for root data, which this library has not stated yet"}
两个紧连通李群同构，当且仅当它们的根数据同构。
:::

::: proof
如果$\phi \colon G \to G_1$是同构，则$\phi(T)$是$G_1$的极大环面，且@prop:ccls-datum-of-group适用。逆命题是@thm:ccls-uniqueness。
:::

该定理也刻画了$G$的自同构。设$\operatorname{Inn}(G)$为内自同构$x \mapsto gxg^{-1}$构成的群，设$\operatorname{Aut}(R)$为$G$的根数据$R$的自同构群。它包含$W$。

::: corollary cor:ccls-automorphisms (外自同构) {lean="none: the proof needs the uniqueness theorem for root data, which this library has not stated yet"}
设$G$是紧连通李群，根数据为$R$，根的基为$B$。那么
$$ \operatorname{Aut}(G)/\operatorname{Inn}(G) \cong \operatorname{Aut}(R)/W \cong \{ f \in \operatorname{Aut}(R) : f_*(B) = B \} . $$ {#eq:ccls-outer}
:::

::: proof
对$f \in \operatorname{Aut}(R)$，设$\phi_f$是$G$的自同构，它在$i\mathfrak{t}$上的导数为$f$。它在相差一个内自同构的意义下是唯一的，因此$f \mapsto \phi_f$给出同态$\operatorname{Aut}(R) \to \operatorname{Aut}(G)/\operatorname{Inn}(G)$。它是满射：$G$的自同构把$T$映到某个与$T$共轭的元素，所以经过一个内自同构后，它把$T$映到$T$。如果$\phi_f$是与$g$共轭的映射，那么$g \in N(T)$，并且$f$是它在$W$中的类的作用。因此核是$W$。为得到第二个同构，我们用到：基与房的对应，以及对两个基，$W$中恰有一个元素把第一个基映到第二个基（@thm:mtor-weyl-roots）。因此$\operatorname{Aut}(R)$中$W$的每个陪集恰含一个保持$B$的$f$。
:::

## 存在性

第一步把一个半单复李代数对应到一个紧致群。

::: corollary cor:ccls-compact-group (每种代数对应一个紧致群。) {lean="none: the proof needs the compact real form of a complex Lie algebra, which this library has not stated yet"}
设$L$是半单复李代数，其中$H$、$\mathfrak{u}$和$\mathfrak{t}$如@thm:ccls-compact-form中所述。存在紧单连通李群$G$，其李代数为$\mathfrak{u}$，所以$\mathfrak{g}_{\mathbb{C}} \cong L$。关于李代数为$\mathfrak{t}$的环面，$G$的根就是$L$关于$H$的根。
:::

::: proof
由@thm:lhaa-compact-algebra可知，存在李代数为$\mathfrak{u}$的紧李群，其中心为$0$。它的单位分支有紧的万有覆盖群$G$（@thm:ccls-weyl-finite）。由@prop:mtor-roots-a9可知，两者的根一致。
:::

::: theorem thm:ccls-existence (每个根数据都对应一个群) {lean="none: the proof is long and is left to a later pass"}
每一个根数据$(X, \Phi, X^\vee, \Phi^\vee)$都对应一个紧致连通李群，其根数据与其同构。（如果$\Phi$包含类型$E_6$、$E_7$、$E_8$或$F_4$的部分，证明则使用塞尔定理，该定理在A9中未予证明。）
:::

::: proof
若$\Phi = \emptyset$，则$\Phi^\vee = \emptyset$，并且满足$V = X^\vee \otimes \mathbb{R}$的环面$iV/2\pi iX^\vee$具有这个根数据。设$\Phi \ne \emptyset$。

*李代数。* 由@lem:ccls-datum-space可知，$\Phi$是它的实张成空间$E$中的一个根系。它是若干不可约根系的正交并（@prop:rsys-decomposition），每个不可约根系具有@thm:dynk-root-systems中的一种类型。对于类型$A_n$到$D_n$，李代数$\mathfrak{sl}(n + 1, \mathbb{C})$、$\mathfrak{so}(2n + 1, \mathbb{C})$、$\mathfrak{sp}(2n, \mathbb{C})$和$\mathfrak{so}(2n, \mathbb{C})$具有这些根系。对于例外类型，我们使用塞尔定理，A9陈述了该定理但未给出证明（@thm:dynk-serre）。对于$G_2$，我们可以改用@thm:ccls-g2来代替，其证明不需要本节内容。这些代数的直和是半单李代数，其根系为$\Phi$。

*覆盖群。* 由@cor:ccls-compact-group可知，存在紧单连通群$\widetilde S$，其复化李代数就是该李代数。设$T_S$为其极大环面，根为$\Phi$。设$V = X^\vee \otimes \mathbb{R} = V_0 \oplus V_1$如@lem:ccls-datum-space中所述。空间$V_1$是$E$的对偶空间，因此我们可以把它与$i\mathfrak{t}_S$等同，使得元素$\alpha^\vee \in \Phi^\vee$就是余根。那么$\widehat G = iV_0 \times \widetilde S$是李群，其李代数为$iV_0 \oplus \mathfrak{s}$，且$iV$是它中极大的阿贝尔子代数。设$\Gamma = \{ \widehat{\exp}(2\pi iv) : v \in X^\vee \}$。

*$\Gamma$是中心的、离散的。* 对$v = v_0 + v_1 \in X^\vee$和$\alpha \in \Phi$，有$\alpha(v_1) = \alpha(v) \in \mathbb{Z}$，所以由@thm:ccls-center得$\exp(2\pi iv_1) \in Z(\widetilde S)$。因此$\Gamma$是中心的。从$V$到闭子群$iV_0 \times T_S$的映射$v \mapsto \widehat{\exp}(2\pi iv)$是覆盖，其核为$\{0\} \times X_*(T_S)$。由@lem:ccls-simply-connected-lattice可知，这是$\mathbb{Z}\Phi^\vee$。格$X^\vee$包含$\mathbb{Z}\Phi^\vee$，并且在$V$中是离散的。所以它的像$\Gamma$是离散的。

*群。* 设$G = \widehat G/\Gamma$。它是连通李群，李代数为$iV_0 \oplus \mathfrak{s}$。$iV$的像$T$同构于$iV/2\pi iX^\vee$，所以是环面。$G$是$T$与$\widetilde S$的像的乘积，二者都是紧的。所以$G$是紧的，且$T$是极大环面。对$H \in V$，在$G$中$\exp(2\pi iH) = e$成立，当且仅当$\widehat{\exp}(2\pi iH) \in \Gamma$。这意味着$H \in X^\vee + \mathbb{Z}\Phi^\vee = X^\vee$。所以$X_*(T) = X^\vee$，且$X^*(T) = X$。$G$的根就是$\widetilde S$的根，再在$V_0$上用$0$延拓。这些正是$\Phi$中的元素，而余根是$\Phi^\vee$中的那些。
:::

::: theorem thm:ccls-classification (紧连通李群的分类) {lean="none: the proof needs the uniqueness and existence theorems for root data, which this library has not stated yet"}
根数据给出了紧致连通李群同构类到根数据同构类之间的双射。设$G$的根数据为$(X, \Phi, X^\vee, \Phi^\vee)$。则：

1. $\dim G$是$X$的秩加上$|\Phi|$。
2. $G$是环面，当且仅当$\Phi$为空。它是半单的，当且仅当$\Phi$张成$X \otimes \mathbb{R}$。
3. $\pi_1(G) \cong X^\vee/\mathbb{Z}\Phi^\vee$且$Z(G) \cong \operatorname{Hom}(X/\mathbb{Z}\Phi, U(1))$。因此$G$单连通，当且仅当$X^\vee = \mathbb{Z}\Phi^\vee$；它的中心平凡，当且仅当$X = \mathbb{Z}\Phi$。
:::

::: proof
由@cor:ccls-isomorphic可知该映射是良定义的且为单射，由@thm:ccls-existence可知它是满射。陈述1是@prop:mtor-roots-a9的一部分，陈述2的前一半也是。根张成$i\mathfrak{t}^*$，当且仅当它们没有公共零点$\ne 0$，也就是当且仅当$\mathfrak{z} = 0$。陈述3汇集了@thm:ccls-fundamental-group和@thm:ccls-center。
:::

一步依赖于本手册未证明的一个定理。对于类型$E_6$、$E_7$、$E_8$和$F_4$，李代数的存在性来自塞尔定理。对于$G_2$，第10.8节给出了一个不需要该定理的构造方法。本节其余所有陈述均有完整证明。

## 只有一个根对的群

举例来说，我们找出所有李代数为$\mathfrak{s} \cong \mathfrak{su}(2)$的紧致连通群。因此$\Phi = \{\pm\alpha\}$。

::: proposition prop:ccls-one-root (一对根) {lean="none: the proof needs the classification by root data, which this library has not stated yet"}
设$k \ge 1$。李代数为$\mathfrak{su}(2) \oplus \mathbb{R}^k$的紧致连通群恰好同构于下列群之一：
$$ SU(2) \times U(1)^k , \qquad SO(3) \times U(1)^k , \qquad U(2) \times U(1)^{k - 1} . $$
:::

::: proof
我们分类满足$\langle\alpha, \alpha^\vee\rangle = 2$的配对$\alpha \in X$、$\alpha^\vee \in X^\vee$。写成$\alpha = a\alpha_0$和$\alpha^\vee = b\beta_0$，其中$a, b \ge 1$为整数，$\alpha_0$、$\beta_0$为元素，对任意整数$m \ge 2$，它们都不是$m$乘以各自格中的一个元素。则$ab\langle\alpha_0, \beta_0\rangle = 2$。因此$(a, b)$是$(2, 1)$、$(1, 2)$或$(1, 1)$。同构保持$a$和$b$，所以三种情形互不相容。

设$K \subset X^\vee$为$\alpha_0$的核，其秩为$k$。在前两种情形下$\alpha_0(\beta_0) = 1$，因此$X^\vee = \mathbb{Z}\beta_0 \oplus K$。在$\beta_0$的一个基和$K$的一个基下，有$\alpha = (2, 0)$和$\alpha^\vee = (1, 0)$，或$\alpha = (1, 0)$和$\alpha^\vee = (2, 0)$。这些就是$SU(2) \times U(1)^k$和$SO(3) \times U(1)^k$的数据。

在第三种情形中，存在$v \in X^\vee$，使$\alpha(v) = 1$，因为对任意$m \ge 2$，$\alpha = \alpha_0$都不是$m$乘以$X$中的一个元素。于是有$X^\vee = \mathbb{Z}v \oplus K$和$\alpha^\vee = 2v + u$，其中$u \in K$。由于$\alpha^\vee$不是某个元素的两倍，$u \notin 2K$。如果用$v + w$替换$v$，其中$w \in K$，那么$u$变为$u - 2w$。因此我们可以使$u$在$K$的一个基中只有坐标$0$和$1$，且不全为$0$。这样的$u$是$K$的一个基的一部分。因此第三种情形的所有数据都同构。群$U(2) \times U(1)^{k - 1}$属于这种情形，因为$U(2)$的$\alpha$和$\alpha^\vee$都是$(1, -1)$。
:::

当$k = 1$时，这些是李代数为$\mathfrak{u}(2)$的三个紧致连通群。当$k = 0$时，有两个群：$SU(2)$和$SO(3)$。

::: check chk:ccls-theorem
1. 维数为$2$的环面的每个自同构都是内自同构吗？这里的$\operatorname{Aut}(R)$是什么？
2. 在@thm:ccls-existence的证明中，为什么$X^\vee$包含$\mathbb{Z}\Phi^\vee$？
3. 哪个根系对应于$SO(3) \times SO(3)$？求出这个群的$\operatorname{Aut}(G)/\operatorname{Inn}(G)$。
4. 两个紧致连通群，如果格$X$同构、根系$\Phi$也同构，它们可以不同吗？
:::
