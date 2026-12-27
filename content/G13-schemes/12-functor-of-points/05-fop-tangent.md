---
title: 切空间
---

## 双重数上的点

设$k$为域，$F$为从$k$-代数到集合的共变函子，例如$k$-概形$X$。在$k[\varepsilon]$中取值的点，是带有方向的点，见@ex:lrs-tangent。这对每个函子都成立。

::: definition def:fop-tangent (函子的切空间)
设$x \in F(k)$。函子$F$在$x$处的**切空间**，是集合
$$ T_xF = \{ v \in F(k[\varepsilon]) : v \mapsto x \text{ under } \varepsilon \mapsto 0 \} . $$ {#eq:fop-tangent}
:::

::: lean def:fop-tangent
:::

向量空间的结构从何而来？对$c \in k$，同态$\varepsilon \mapsto c\varepsilon$给出映射$T_xF \to T_xF$，即乘以$c$。要定义和，需要环$D = k[\varepsilon_1, \varepsilon_2]$，其中$\varepsilon_1^2 = \varepsilon_1\varepsilon_2 = \varepsilon_2^2 = 0$。假设任意两个向量$v, w \in T_xF$都来自$F(D)$中唯一的一个元素，使得在$\varepsilon_2 \mapsto 0$下它对应$v$，在$\varepsilon_1 \mapsto 0$下对应$w$。那么$v + w$就是这个元素在$\varepsilon_1, \varepsilon_2 \mapsto \varepsilon$下的像。对概形，这一条件成立。

::: proposition prop:fop-tangent (概形的切空间) {lean="none: the proof is long and is left to a later pass"}
设$X$是$k$-概形，$x \in X(k)$，$\mathfrak{m}$是$\mathcal{O}_{X,x}$的极大理想。则$T_xX$在上述运算下构成向量空间，并自然同构于$\operatorname{Hom}_k(\mathfrak{m}/\mathfrak{m}^2, k)$。
:::

::: proof
设$U = \operatorname{Spec} B$是包含$x$的像的仿射开集。$k[\varepsilon]$和$D$的谱都只有一个点，所以所有相关点都在$U$中取值。点$x$是$\chi : B \to k$，即$k$-代数的同态。在$\chi$上的映射$v : B \to k[\varepsilon]$具有形式$v(b) = \chi(b) + \lambda(b)\varepsilon$。它恰好是$k$-代数的同态，当且仅当$\lambda$是$k$-线性的，并且
$$ \lambda(bc) = \chi(b)\lambda(c) + \chi(c)\lambda(b) . $$ {#eq:fop-derivation}
设$\mathfrak{n} = \ker\chi$。这样的$\lambda$在$k$和$\mathfrak{n}^2$上为$0$，且$B = k \oplus \mathfrak{n}$。所以它由$\mathfrak{n}/\mathfrak{n}^2$上的一个线性形式给出。反过来，每个$\mathfrak{n}/\mathfrak{n}^2$上的线性形式都给出映射$\lambda(b) = \lambda(b - \chi(b))$，且满足@eq:fop-derivation，因为$(b - \chi(b))(c - \chi(c)) \in \mathfrak{n}^2$。理想$\mathfrak{n}$是极大的，所以$\mathfrak{n}/\mathfrak{n}^2 = \mathfrak{m}/\mathfrak{m}^2$。

映射$\varepsilon \mapsto c\varepsilon$把$\lambda$换成$c\lambda$。在$\chi$上的同态$B \to D$具有形式$\chi + \lambda_1\varepsilon_1 + \lambda_2\varepsilon_2$，条件是@eq:fop-derivation对$\lambda_1$和$\lambda_2$都成立。所以它等同于一对切向量，而$\varepsilon_1, \varepsilon_2 \mapsto \varepsilon$给出$\lambda_1 + \lambda_2$。
:::

这是 G7 的切空间（@thm:tspc-cotangent）。用方程来算，这就是一个计算。如果$X \subseteq \mathbb{A}^n$由$f_1, \dots, f_m$给出，那么$a + \varepsilon v$是$X$上的点，当且仅当对所有$i$都有$\sum_j (\partial f_i/\partial x_j)(a)\,v_j = 0$，见@eq:smo-tangent。

::: example ex:fop-tangent-groups (矩阵群与圆)
1. 对每个方阵$M$，矩阵$1 + \varepsilon M$可逆，其逆为$1 - \varepsilon M$。因此$\operatorname{GL}_n$在$1$处的切空间是全体$n \times n$矩阵构成的空间。在群中，有$(1 + \varepsilon M)(1 + \varepsilon N) = 1 + \varepsilon(M + N)$。
2. 两个元素的乘积含$\varepsilon$的项都为$0$，所以$\det(1 + \varepsilon M) = 1 + \varepsilon\operatorname{tr} M$。$\operatorname{SL}_n$在$1$处的切空间，是迹为$0$的矩阵构成的空间。
3. 点$(1 + \varepsilon a, \varepsilon b)$在圆上，当且仅当$2a = 0$。对$\operatorname{char} k \ne 2$，在$(1, 0)$处的切空间是直线$a = 0$。对$\operatorname{char} k = 2$，它是整个平面，因为此时圆是二重直线$(x + y + 1)^2 = 0$。
:::

::: pitfall pit:fop-residue (具有较大剩余域的点)
设$x \in X$是一个点，且$\kappa(x) \ne k$。那么$\mathfrak{m}_x/\mathfrak{m}_x^2$的对偶未必是$x$处的方向集合。例如$\mathbb{A}^1_k$的一般点，它满足$\mathfrak{m}_x = 0$和$K = \kappa(x) = k(t)$。满足$c \in K$的同态$k[t] \to K[\varepsilon]$、$t \mapsto t + c\varepsilon$，构成一个维数为$1$的空间。一般来说，这类同态就是$k$-导子$\mathcal{O}_{X,x} \to \kappa(x)$。它们是$\kappa(x)$-概形$X_{\kappa(x)}$在由$x$定义的点处的切空间。
:::

## 子空间的小运动

格拉斯曼流形的切向量是什么？它是一个稍有移动的子空间$W$。每个向量$w \in W$移到$w + \varepsilon v$，而$W$内部的移动不改变$W$。所以只有$v$模$W$才算数（@fig:fop-tangent）。

::: figure fig:fop-tangent {fig=g13-fop-tangent width=0.9}
空间中的平面$W$和它附近的一个平面。这个移动把每个$w \in W$送到$w + \varepsilon v$，而$w \mapsto v$模$W$是一个线性映射$\varphi : W \to V/W$。
:::

::: proposition prop:fop-tangent-grassmannian (格拉斯曼流形的切向量) {lean="none: the proof is long and is left to a later pass"}
设$V = k^n$，$W \in \operatorname{Gr}(r, n)(k)$。存在向量空间的自然同构
$$ T_W\operatorname{Gr}(r, n) \cong \operatorname{Hom}_k(W, V/W) . $$ {#eq:fop-tangent-grassmannian}
映射$\varphi : W \to V/W$属于$V \otimes_k k[\varepsilon]$的子模$\widetilde{W}_\varphi = \{ w + \varepsilon v : w \in W,\ v + W = \varphi(w) \}$。
:::

::: proof
记$V[\varepsilon] = V \oplus \varepsilon V$。设$\widetilde{W}$是$V[\varepsilon]$的直和因子，秩为$r$，在$V$中的像为$W$。若$\varepsilon y \in \widetilde{W}$，写$y = y_1 + y_2$，其中$y_1 \in \widetilde{W}$，$y_2$在补空间中。则$\varepsilon y_2 = 0$，所以$\varepsilon y = \varepsilon y_1 \in \varepsilon\widetilde{W} = \varepsilon W$。于是$\widetilde{W} \cap \varepsilon V = \varepsilon W$。对$w \in W$，选$w + \varepsilon v \in \widetilde{W}$。两种选择相差$\varepsilon W$中的一个元素，所以$\varphi(w) = v + W$定义良好，且是线性的。由构造，$\widetilde{W} = \widetilde{W}_\varphi$。

反过来，设$\varphi$是线性的。集合$\widetilde{W}_\varphi$对加法封闭，且其中含有$\varepsilon(w + \varepsilon v) = \varepsilon w$，因为$w + W = 0 = \varphi(0)$。取$V$的一组基$w_1, \dots, w_n$，以$W$的一组基开头，并令$v_i$满足$v_i + W = \varphi(w_i)$（$i \le r$）。则$w_1 + \varepsilon v_1, \dots, w_r + \varepsilon v_r, w_{r + 1}, \dots, w_n$是$V[\varepsilon]$的一组基，因为模$\varepsilon$后它的行列式不为$0$。前$r$个向量是$\widetilde{W}_\varphi$的一组基。所以$\widetilde{W}_\varphi$是秩为$r$的直和因子。

映射$\varepsilon \mapsto c\varepsilon$把$\widetilde{W}_\varphi$送到$\widetilde{W}_{c\varphi}$。对$\varphi$和$\psi$，取$u_i$满足$u_i + W = \psi(w_i)$。向量$w_i + \varepsilon_1v_i + \varepsilon_2u_i$在$D$上张成$\widetilde{W}_\varphi$和$\widetilde{W}_\psi$；对$\varepsilon_1, \varepsilon_2 \mapsto \varepsilon$，它们张成$\widetilde{W}_{\varphi + \psi}$。所以这个双射是线性的。
:::

维数是$r(n - r)$，即@thm:fop-grassmannian的相对维数。在坐标卡$U_I$中，点$W$是矩阵$X$的图像，而切向量是$X + \varepsilon X'$，其中矩阵$X'$任意。当$r = 1$时，我们得到射影空间在直线$\ell$处的切空间，即$\operatorname{Hom}_k(\ell, V/\ell)$。

::: check chk:fop-tangent
1. 求曲线$y^2 = x^3$在$(0, 0)$和$(1, 1)$处的切空间，对任意域而言。
2. 设$W \subseteq k^3$由$e_1$张成。哪条$k[\varepsilon]$上的直线属于$\varphi(e_1) = 2e_2 - e_3 + W$？
3. 设$F(A) = \{ a \in A : a^2 = 0 \}$。求$T_0F$，并与$F(k)$的点数比较。
:::
