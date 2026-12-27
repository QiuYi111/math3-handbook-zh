---
title: 提升
---

## 提升的个数

方程 $x^2 = 2$ 在模 $7$ 下有解 $3$，在模 $49$ 下有解 $10$，在模 $343$ 下有解 $108$。每一个解都可提升为前一个解。对于 @sec:fpr-opening 中的圆 $x^2 + y^2 = 1$，我们发现每个模奇素数 $p$ 的解都来自 $p$ 个模 $p^2$ 的解。现在我们来看数 $p$ 的来源。

设$A \to B$和$A \to R$为环同态，设$I \subseteq R$为理想且$I^2 = 0$，设$\varphi : B \to R/I$为$A$-代数同态。$\varphi$的一个*提升*是$A$-代数同态$\psi : B \to R$，它在模$I$下给出$\varphi$。理想$I$是$R/I$上的模，并通过$\varphi$成为$B$上的模。

::: lemma lem:smo-lifts (两个提升相差一个导子) {lean="none: the proof is long and is left to a later pass"}
如果$\psi$是$\varphi$的提升，则$\psi' \mapsto \psi' - \psi$是从$\varphi$的所有提升到$\operatorname{Der}_A(B, I) = \operatorname{Hom}_B(\Omega_{B/A}, I)$的双射。
:::

::: proof
设$\psi'$是映射$B \to R$，其中$D = \psi' - \psi$∈$I$。则
$$ \psi'(b)\psi'(b') - \psi(b)\psi(b') = \psi(b)D(b') + \psi(b')D(b) + D(b)D(b') = b\,D(b') + b'D(b) , $$
因为$I^2 = 0$。所以$\psi'$是乘法的，当且仅当$D$满足乘积法则。同样地，$\psi'$是加法的，当且仅当$D$是，且它是$A$-代数上的映射，当且仅当$D = 0$在$A$上也成立。
:::

对于圆上$A = \mathbb{Z}$取$R = \mathbb{Z}/p^2$和$I = (p) \cong \mathbb{F}_p$。对于奇数$p$，在一点处的模$\Omega_{B/A} \otimes \mathbb{F}_p$的维数为$1$。因此若有提升，则有$p$个提升，且由下述定理可知提升存在。对于$p = 2$，其维数为$2$，因为两个导数$2x$和$2y$均为$0$。因此一个点有$4$个提升或没有提升。其中，每个模$2$的两点各有$4$个提升，从而得到模$4$下的$8$个解。

## 准则

在概形的语言中，$T = \operatorname{Spec} R$是$T_0 = \operatorname{Spec} R/I$的一阶厚化。态射$f : X \to S$的一个*检验方块*由这样的一对$T_0 \subseteq T$以及映射$u : T_0 \to X$和$T \to S$组成，且它们在$T_0$上一致。一个*提升*是$S$-态射$T \to X$，它在$T_0$上的限制为$u$（@fig:smo-lifting）。下述定理就是**无穷小提升准则**。

::: figure fig:smo-lifting {fig=g13-smo-lifting width=0.75}
一个检验方块。点$T_0$映到$X$，其厚化$T$映到$S$。提升就是那条对角箭头：它告诉$T$上的小向量该去$X$的哪里。
:::

::: theorem thm:smo-lifting (无穷小提升准则) {lean="none: the proof is long and is left to a later pass"}
设$f : X \to S$为局部有限表示。

1. $f$光滑，当且仅当对每个检验方块，$T$的每一点都有一个开邻域$T'$⊆$T$，使得$u|_{T_0 \cap T'}$有提升$T' \to X$。
2. $f$无分支，当且仅当每个检验方块至多有一个提升。
3. $f$是 étale 的，当且仅当每个检验方块恰有一个提升。
:::

::: proof
证明分四步。在$R$上作线性代数，得到标准光滑代数的提升。然后我们进行粘合。在另一方向，我们使用特殊的检验方块：环$B \oplus \Omega_{B/A}$用于唯一性，环$P/J^2$用于存在性。

*第 1 步：标准光滑代数。* 设$B$如@eq:smo-standard中所述，并给定$\varphi : B \to R/I$。选取提升$(\varphi(x_1), \dots, \varphi(x_n))$的$c \in R^n$。则对所有$i$有$f_i(c) \in I$。我们寻找满足$f_i(c + h) = 0$的$h \in I^n$。由于$I^2 = 0$，泰勒公式给出
$$ f_i(c + h) = f_i(c) + \sum_{j = 1}^{n} \frac{\partial f_i}{\partial x_j}(c)\,h_j . $$ {#eq:smo-newton}
令$h_{r + 1} = \dots = h_n = 0$。我们得到关于$h_1, \dots, h_r$的$r$个线性方程。其行列式模$I$是单位，因此在$R$中也是单位，因为$I$是幂零的。所以$R^r$中有解，且该解位于$I^r$中，因为$f_i(c)$位于其中。所以$\varphi$有提升。若$r = n$，则$\Omega_{B/A} = 0$，且由@lem:smo-lifts可知提升唯一。

*第 2 步：从光滑、无分支和 étale 到提升。* 给定一个检验方块，并设$t \in T$。$T$与$T_0$的空间相同。选取仿射开集$U = \operatorname{Spec} B \ni u(t)$和$V = \operatorname{Spec} A$，满足$f(U) \subseteq V$，以及$T$中的$T' = D(g) \ni t$，它映入$U$和$V$。提升$u$的态射$T' \to X$的像落在$U$中。所以$T'$上的提升就是@lem:smo-lifts意义下$B \to R_g/IR_g$的提升。

若$f$光滑，我们可以取标准光滑的$B$，由第 1 步可知$T'$上有提升。若$f$无分支，则$\Omega_{B/A} = 0$，且在每个这样的$T'$上至多有一个提升。于是$T$上的两个提升在$T$的一个覆盖上一致，因此相等。若$f$是 étale 的，则在每个这样的$T'$上恰有一个提升。由唯一性，这些提升在交集上一致，并粘合成$T$上的一个提升（@prop:lrs-glue-morphisms）。

*步骤3. 唯一性意味着无分支。* 设$U = \operatorname{Spec} B \subseteq X$和$V = \operatorname{Spec} A \subseteq S$，满足$f(U) \subseteq V$。设$R = B \oplus \Omega_{B/A}$和$I = \Omega_{B/A}$，且有包含关系$u : \operatorname{Spec} B = U \to X$。映射$b \mapsto (b, 0)$和$b \mapsto (b, db)$给出两个提升。若仅有一个，则$d = 0$，且$\Omega_{B/A} = 0$。

*第4步. 存在性蕴含光滑性.* 设$x \in X$，取$U = \operatorname{Spec} B \ni x$和$V = \operatorname{Spec} A$使$f(U) \subseteq V$成立。将$B = P/J$写成$P = A[x_1, \dots, x_n]$，其中$J$是有限生成的（@prop:mph-presentation）。取$R = P/J^2$、$I = J/J^2$，以及包含映射$u : \operatorname{Spec} B \to X$。由假设，存在$g \in P$满足$g(x) \neq 0$，并且在$D(g) \subseteq \operatorname{Spec} P/J^2$上有提升。它是$A$-代数同态$B \to (P/J^2)_g$。$g \in B$的像与$g$相差一个平方为零的元素，因此是单位元。于是我们得到
$$ s : B_g \to P_g/J_g^2 $$
其与$P_g/J_g^2 \to B_g$的复合为恒等映射。由@thm:smo-sequences和@prop:smo-base-change可知该映射
$$ \beta : J_g/J_g^2 \to B_g \otimes_P \Omega_{P/A} = \bigoplus_{i = 1}^{n} B_g\,dx_i $$
存在一个线性映射 $\rho$，带有 $\rho\beta = 1$。在与 $\kappa(x)$作张量积后，这一性质仍然成立。因此 $J/J^2 \otimes \kappa(x) \to \kappa(x)^n$是单射的。这里需要分裂性质：没有分裂时，单射映射在张量积后可能失去这一性质。

选择$f_1, \dots, f_r \in J$，使它们的类构成$J/J^2 \otimes \kappa(x) = J \otimes_P \kappa(x)$的一组基。由@prop:qcoh-nakayama，将某些满足$h(x) \neq 0$的$h \in P$取逆后，它们生成$J$。因此$B_h = P_h/(f_1, \dots, f_r)$。$\kappa(x)^n$中的向量$(\partial f_i/\partial x_j)_j$线性无关，故某个$r \times r$阶子式在$x$处不为$0$。由@lem:smo-minor，$f$在$x$处光滑。

*结论.* 步骤1、2和4证明第一部分，步骤2和3证明第二部分。如果每个测试方块都恰有一个提升，则由步骤4，$f$是光滑的；由步骤3，它是无分支的。因此它的相对维数为$0$，并且$f$是平坦的。
:::

对于光滑态射，甚至连全局提升$T \to X$也存在，因为$T$是仿射的。证明需要准凝聚层的上同调，我们这里不用这一部分[@grothendieck1967]。

该准则仅涉及态射，而不涉及方程。因此它适用于形式论证，如@exr:smo-etale-maps。

## 亨泽尔引理

::: corollary cor:smo-hensel (光滑概形的亨泽尔引理) {lean="none: the proof is long and is left to a later pass"}
设$R$是完备局部环，极大理想为$\mathfrak{m}$，剩余域为$\kappa$（@def:acmp-complete-local）。设$X \to \operatorname{Spec} R$是光滑的。那么每个$R$-态射$x_0 : \operatorname{Spec}\kappa \to X$都能延拓为$R$-态射$\operatorname{Spec} R \to X$。若$X$在$R$上是平坦的，则延拓唯一。
:::

::: proof
选取$U = \operatorname{Spec} B$，使它包含$x_0$的像，并且在$\operatorname{Spec} R$的仿射开集$V$上是标准光滑的。由于$V$包含闭点，$V = \operatorname{Spec} R$。从$\operatorname{Spec} R$出发且把闭点送进$U$的态射，其像落在$U$中。因此我们要找同态$B \to R$。映射$R/\mathfrak{m}^{i + 1} \to R/\mathfrak{m}^i$的核$I$满足$I^2 = 0$（对所有$i \ge 1$成立）。按上面的第1步，我们可以把$B \to R/\mathfrak{m}$提升到$B \to R/\mathfrak{m}^2$，再提升到$B \to R/\mathfrak{m}^3$，依此类推。由于$R$是各$R/\mathfrak{m}^i$的极限，这些提升给出$B \to R$。在平坦情形下，每个提升都是唯一的。
:::

当$B = R[x]/(f)$时，这就是A7，@prop:acmp-hensel：条件$f'(a) \notin \mathfrak{m}$说的是$B$在闭纤维的点$x = a$处关于$R$是平坦的。

::: example ex:smo-root-two ($2$的平方根)
设$R = \mathbb{Z}_7$，$f = x^2 - 2$。在$\mathbb{F}_7$中的$x = 3$处，导数为$6 \neq 0$。所以$\operatorname{Spec} R[x]/(f)$在$R$上在该处是平坦的，并且$3$对每个模$7^n$恰有一个提升。由@eq:smo-newton，下一个解是$c + h$，满足$2ch = -(c^2 - 2)$。由$c = 3$得模$49$的$6h \equiv -7$，所以$h = 7$，解为$10$。同理，我们得到模$343$的$108$和模$2401$的$2166$。确实，$2166^2 - 2 = 1954 \cdot 2401$。
:::

::: check chk:smo-lifting
1. 方程$x^2 + y^2 = 1$模$27$有多少个解？利用模$3$的$4$个解。
2. 方程$x^2 = 5$在模$2$和模$4$下有解。它在模$8$下也有解吗？为何@cor:smo-hensel不适用？
3. 设$X \to S$为一个开浸入。验证定理的第3部分。
4. 找出一个测试方块，说明$\operatorname{Spec} k[x, y]/(xy)$在原点处关于$k$不是光滑的。试取$R = k[t]/(t^3)$。
:::
