---
title: 射影簇
---

## 形式与齐次理想

设$S = k[x_0, \dots, x_n]$。*次数为$d$的齐次式*是所有单项式次数均为$d$的多项式，并把$0$算作任意次数的齐次式。次数为$d$的齐次式构成向量空间$S_d$。$S_d$的一组基是次数为$d$的单项式组成的集合，所以
$$ \dim S_d = \binom{n + d}{n} . $$ {#eq:pvar-dim-forms}
每个多项式$f$都能唯一地写成和$f_0 + f_1 + \dots + f_d$，其中$f_i \in S_i$，而$f_i$是它的*齐次部分*。次数为$d$的齐次式满足
$$ F(\lambda a) = \lambda^d F(a) . $$ {#eq:pvar-scaling}
所以齐次式在$\mathbb{P}^n$的点$[a]$处没有值，但说它在那里为$0$是有意义的。

若理想$J$包含其每个元素的齐次部分，则称它在$S$中是*齐次理想*。理想$(x - 1)$不是齐次的，因为它不包含$1$。@exr:pvar-homogeneous-ideal证明：一个理想是齐次的，当且仅当它由齐次式生成。用这个判别法可见，齐次理想的和与积仍是齐次的，因为新理想的生成元仍是齐次式。按定义，齐次理想的交是齐次的。根式需要论证。

::: lemma lem:pvar-radical (根式是齐次的)
如果$J$是$S$的齐次理想，那么$\operatorname{rad}(J)$是齐次的。
:::

::: proof
设$f \in \operatorname{rad}(J)$非零，且满足$f^m \in J$，令$f_d$为其最高次齐次部分。$f^m$中次数为$dm$的部分是$f_d^m$，因此$f_d^m \in J$且$f_d \in \operatorname{rad}(J)$。则$f - f_d$属于$\operatorname{rad}(J)$，且其非零部分更少。重复此过程直至全部归零。
:::

::: lean lem:pvar-radical
:::

## 零点集

::: definition def:pvar-variety (射影簇)
设$T$是$S$中的一组齐次式，令
$$ V(T) = \{ p \in \mathbb{P}^n : F(p) = 0 \text{ for every } F \in T \} . $$
对理想$J$，设$V(J)$为$J$中所有齐次式的零点集。$\mathbb{P}^n$中的一个**射影簇**是形如$V(T)$的集合。**射影超曲面**是形如$V(F)$的集合，其中$F$是一个次数至少为$1$且不为$0$的齐次式。对集合$X \subseteq \mathbb{P}^n$，令
$$ I(X) = \{ f \in S : f(a) = 0 \text{ for every } a \ne 0 \text{ in } k^{n + 1} \text{ with } [a] \in X \} . $$
:::

::: lean def:pvar-variety
:::

若$J$是$T$生成的理想，则$V(T) = V(J)$，如 A4 所述。根据基定理（A4，@cor:noeth-polynomials），有限个形式就够了。对于$n = 2$和次数为$1$的一个形，$2$或$3$，超曲面$V(F)$是一条直线、一条*圆锥曲线*或一条*三次曲线*。次数为$2$的超曲面$V(Q)$是一条*二次曲面*。代数簇可以是可约的，如@def:avar-irreducible所示；需要时我们写“不可约”。

集合$I(X)$是一个齐次理想。这利用了$k$是无限的：@exr:pvar-ideal-homogeneous给出了证明，以及在$\mathbb{F}_2$上的反例。因此，$I(X)$由在$X$上取零的形生成。

::: example ex:pvar-point-ideal (点的理想)
设$p = [2 : 4 : 1]$在$\mathbb{P}^2$中。线性形式$x - 2z$和$y - 4z$在$p$处取零，且它们没有其他公共零点，因为$x = 2z$和$y = 4z$给出$[2z : 4z : z]$。次数为$d$的形$F$模这两个形式是$cz^d$，且$F(p) = c$。所以$I(p) = (x - 2z, \, y - 4z)$。
:::

## 仿射锥

一个齐次理想有两个零点集，一个在$\mathbb{P}^n$，一个在$\mathbb{A}^{n + 1}$。对于第二个零点集我们写作$V_{\mathrm{aff}}(J)$。它是经过$0$的若干条直线的并集，如@fig:pvar-cone所示。

::: definition def:pvar-cone (仿射锥)
设$X$是$\mathbb{P}^n$中的射影簇。**射影簇的仿射锥**$X$是集合
$$ C(X) = \{ 0 \} \cup \{ a \in \mathbb{A}^{n + 1} : a \ne 0 \text{ and } [a] \in X \} . $$
:::

::: lean def:pvar-cone
:::

::: figure fig:pvar-cone {fig=g7-pvar-cone width=0.72}
平面$z = 1$中的曲线$y^2 = x^3 - x$，以及连接其各点与$0$的直线。与无穷远点$x = z = 0$一起，它们构成仿射锥$y^2z = x^3 - xz^2$。图中只画到高度$z = 1$，并只画出一半的直线。
:::

锥把一个关于$\mathbb{P}^n$的问题变成关于$\mathbb{A}^{n + 1}$的问题，而@thm:avar-dictionary可以回答这个问题。

::: proposition prop:pvar-cone (理想与锥体）{lean="none：V(J)的锥体以及锥体的理想需要齐次理想中元素的齐次部分，而Mathlib并未将这些部分与k^(n+1)中的零点集联系起来。)"}
1. 如果$J \ne S$是齐次理想，则$V_{\mathrm{aff}}(J) = C(V(J))$。
2. 若$X$是非空的射影簇，则$I(X)$是仿射簇$C(X)$的理想。
:::

::: proof
1. $J$中的非零常数给出$J = S$。所以$J$的所有元素常数项都是$0$，因为$J$是齐次的，且$0 \in V_{\mathrm{aff}}(J)$。对于$a \ne 0$，$J$的所有元素在$a$处取零，当且仅当$J$中的所有形都取零，这说明了$[a] \in V(J)$。
2. 设$J$是定义$X$的一组形式所生成的理想。因为$X \ne \emptyset$，所以$J \ne S$，并且由第1部分，$C(X)$是仿射簇。$I(X)$中的多项式正是那些在$C(X)$上为零、且在$0$处不为零的多项式。我们必须看到它们也在$0$处为零。设$f \in I(X)$。由于$I(X)$是齐次的，它包含$f$的常数项。在$X$的某点处为零的常数是$0$，且$X$有点。因此$f(0) = 0$。
:::

## 拓扑

::: definition def:pvar-topology (射影空间上的Zariski拓扑)
$\mathbb{P}^n$的闭集是射影簇。射影簇带有作为$\mathbb{P}^n$子集的拓扑。
:::

::: lean def:pvar-topology
:::

这些集合满足闭集规则。我们有$V(1) = \emptyset$和$V(0) = \mathbb{P}^n$。$J_1$和$J_2$中形的公共零点是$J_1 + J_2$的零点，这对任意族理想成立。还有$V(J_1) \cup V(J_2) = V(J_1J_2)$，用 A4 的证明得到@prop:noeth-variety-operations。闭集的递减链给出理想$I(X)$的递增链，且$X = V(I(X))$，因为$X = V(T)$和$T \subseteq I(X)$。所以链停止。因此$\mathbb{P}^n$是诺特空间，每个射影簇是有限多个不可约分支的并（A7，@thm:prsp-components）。由@exr:pvar-irreducible-cone，非空$X$不可约当且仅当$C(X)$不可约，也当且仅当$I(X)$是素理想。

每个部分$U_i$现在有两种拓扑：作为$\mathbb{P}^n$的子集的拓扑，以及经由$\mathbb{A}^n$到$\varphi_i$的拓扑。它们是相同的。

::: proposition prop:pvar-pieces (这些部分是仿射空间) {lean="none: Mathlib has no proof that the standard affine pieces of P^n are open in the Zariski topology and homeomorphic to k^n"}
标准仿射部分$U_i$在$\mathbb{P}^n$中是开的，且$\varphi_i : U_i \to \mathbb{A}^n$是扎里斯基拓扑下的同胚。
:::

::: proof
$U_i$的补集是$V(x_i)$，所以$U_i$是开的。为简化记号，令$i = 0$，并用$u = (u_1, \dots, u_n)$表示$\mathbb{A}^n$的坐标。对于次数为$d$的形$F$，定义$f(u) = F(1, u_1, \dots, u_n)$。由@eq:pvar-scaling，当$a_0 \ne 0$时，$F(a) = a_0^d f(a_1/a_0, \dots, a_n/a_0)$。所以对于$p \in U_0$，$F(p) = 0$当且仅当$f(\varphi_0(p)) = 0$。$U_0$的一个闭集是$V(T) \cap U_0$，其中$T$是一组形，而$\varphi_0$把它映到多项式$F(1, u)$的公共零点，且$F \in T$。这在$\mathbb{A}^n$中是闭的。

反过来，设$Y \subseteq \mathbb{A}^n$是$u_1, \dots, u_n$中多项式$f$的零点集。若$f \ne 0$的次数为$d$，则$F = x_0^d f(x_1/x_0, \dots, x_n/x_0)$是次数为$d$的形，且$F(1, u) = f(u)$。根据第一部分，$\varphi_0^{-1}(Y)$是这些形$F$在$U_0$中的公共零点集，所以在$U_0$中是闭的。
:::

所以$\mathbb{P}^n$的子集$X$是闭的，当且仅当每个$X \cap U_i$在$U_i \cong \mathbb{A}^n$中是闭的，因为$U_i$是开覆盖。为了研究$X$在一点附近的情形，我们选一个包含该点的部分，并在仿射簇中研究。

::: check chk:pvar-varieties
1. $(x + y^2, \, y^2)$和$(x + y^2)$中，哪些是$k[x, y]$的齐次理想？
2. 描述$\mathbb{P}^1$中三个点的集合上方的仿射锥。
3. 三变量中次数为$3$的形的空间维数是多少？
:::
