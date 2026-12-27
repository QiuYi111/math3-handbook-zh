---
title: 等价关系
---

从矩阵到有限维空间的函子$n \mapsto K^n$是等价的（@thm:eqv-mat-vect），且保持乘积。它的逆函子需要为每个空间选取一组基，它也会保持乘积吗？我们首先回答一个更一般的问题：关于伴随函子。

## 伴随对。

设$L \colon \mathcal{C} \to \mathcal{D}$是$R \colon \mathcal{D} \to \mathcal{C}$的左伴随，单位为$\eta \colon 1 \Rightarrow R \circ L$，余单位为$\varepsilon \colon L \circ R \Rightarrow 1$。态射$h \colon L(A) \to X$的转置是$R(h) \circ \eta_A \colon A \to R(X)$，态射$f \colon A \to R(X)$的转置是$\varepsilon_X \circ L(f) \colon L(A) \to X$。这些是互逆的双射（@thm:adj-unit-counit）。

::: theorem thm:mnct-adjoint (伴随函子上的单子结构)
设$\mathcal{C}$和$\mathcal{D}$为单子范畴，$L \dashv R$如上所述。

1. 如果$(L, \psi, \psi_0)$是宽松单态的，则$R$是松弛单态的，且
$$ \varphi_{X, Y} = R\bigl( (\varepsilon_X \otimes \varepsilon_Y) \circ \psi_{R(X), R(Y)} \bigr) \circ \eta_{R(X) \otimes R(Y)} , \qquad \varphi_0 = R(\psi_0) \circ \eta_I . $$ {#eq:mnct-mate}
2. 如果$(R, \varphi, \varphi_0)$是松弛单子结构，则$L$是反松弛单子结构，且
$$ \psi_{A, B} = \varepsilon_{L(A) \otimes L(B)} \circ L\bigl( \varphi_{L(A), L(B)} \circ (\eta_A \otimes \eta_B) \bigr) , \qquad \psi_0 = \varepsilon_I \circ L(\varphi_0) . $$ {#eq:mnct-mate-back}
3. 这两个规则互为逆运算。它们在$L$上的松结构与$R$上的紧结构之间建立了一一对应关系。
4. 让$\psi$和$\varphi$相对应，让$\psi$和$\psi_0$是同构。那么$\eta$和$\varepsilon$是复合@prop:mnct-compose得到的$R \circ L$和$L \circ R$的单子自然变换。
:::

形态 $\psi$ 和 $\varphi$ 称为 *伴生*。@fig:mnct-mates 展示了如何由一个得到另一个。证明的思路是：我们将 @eq:mnct-mate 写成两个复合等式，即 @eq:mnct-mate-counit 和 @eq:mnct-mate-unit。然后通过将两边取转置，并将所有 $\varepsilon$ 移到左边，来证明 $\varphi$ 的每一个公理。

::: figure fig:mnct-mates {fig=f14-mnct-mates width=0.95}
一个左伴随$L$上的 oplax 结构变成右伴随$R$上的 lax 结构。顶部和右侧的三条箭头分别是单位$\eta$，然后是$R$作用于$\psi$，再是$R$作用于两个余单位。它们的复合是$\varphi$。底层的行是自由向量空间情形以及遗忘函子。
:::

::: proof
*两个关于伴侣的方程。* 第一个公式@eq:mnct-mate说明$\varphi_{X, Y}$是$(\varepsilon_X \otimes \varepsilon_Y) \circ \psi_{R(X), R(Y)}$的转置。等价地，
$$ \varepsilon_{X \otimes Y} \circ L(\varphi_{X, Y}) = (\varepsilon_X \otimes \varepsilon_Y) \circ \psi_{R(X), R(Y)} . $$ {#eq:mnct-mate-counit}
第一个公式@eq:mnct-mate-back说明$\psi_{A, B}$是$\varphi_{L(A), L(B)} \circ (\eta_A \otimes \eta_B)$的转置。换句话说，
$$ R(\psi_{A, B}) \circ \eta_{A \otimes B} = \varphi_{L(A), L(B)} \circ (\eta_A \otimes \eta_B) . $$ {#eq:mnct-mate-unit}
设$\varphi$和$\psi$为自然变换。我们断言：对所有$X, Y$，@eq:mnct-mate-counit成立，等价于对所有$A, B$，@eq:mnct-mate-unit成立。假设第一个命题成立。式@eq:mnct-mate-unit右边的转置为
$$ \begin{aligned} \varepsilon_{L(A) \otimes L(B)} \circ L(\varphi_{L(A), L(B)}) \circ L(\eta_A \otimes \eta_B) &= (\varepsilon_{L(A)} \otimes \varepsilon_{L(B)}) \circ \psi_{RL(A), RL(B)} \circ L(\eta_A \otimes \eta_B) \\ &= (\varepsilon_{L(A)} \otimes \varepsilon_{L(B)}) \circ (L(\eta_A) \otimes L(\eta_B)) \circ \psi_{A, B} = \psi_{A, B} , \end{aligned} $$
由$\psi$的自然性及三角恒等式（@def:adj-unit-counit），左边的转置也是$\psi_{A, B}$，因此@eq:mnct-mate-unit成立。另一方向是对其的对偶。这两个公式给出自然族，因为每个都是自然变换的复合。所以@eq:mnct-mate和@eq:mnct-mate-back在自然变换上互为逆变换。对于$\varphi_0$和$\psi_0$也是如此，因为它们互为转置。

*三因子。* 设$\psi$为 oplax 的，$\varphi$为其 mate。我们证明对$R$，@eq:mnct-lax-assoc成立。我们按需给$\varepsilon \otimes \varepsilon \otimes \varepsilon$加上括号，并省略$\varepsilon$的下标。$R(\alpha) \circ \varphi_{X \otimes Y, Z} \circ (\varphi_{X, Y} \otimes 1)$的转置为
$$ \begin{aligned} \alpha \circ \varepsilon \circ L(\varphi_{X \otimes Y, Z}) \circ L(\varphi_{X, Y} \otimes 1) &= \alpha \circ (\varepsilon \otimes \varepsilon) \circ \psi_{R(X \otimes Y), R(Z)} \circ L(\varphi_{X, Y} \otimes 1) \\ &= \alpha \circ \bigl( (\varepsilon \circ L(\varphi_{X, Y})) \otimes \varepsilon \bigr) \circ \psi_{R(X) \otimes R(Y), R(Z)} \\ &= \alpha \circ ((\varepsilon \otimes \varepsilon) \otimes \varepsilon) \circ (\psi_{R(X), R(Y)} \otimes 1) \circ \psi_{R(X) \otimes R(Y), R(Z)} \\ &= (\varepsilon \otimes (\varepsilon \otimes \varepsilon)) \circ \alpha \circ (\psi_{R(X), R(Y)} \otimes 1) \circ \psi_{R(X) \otimes R(Y), R(Z)} . \end{aligned} $$
步骤是@eq:mnct-mate-counit，$\psi$的自然性，再次是@eq:mnct-mate-counit，以及$\alpha$的自然性。同样地，$\varphi_{X, Y \otimes Z} \circ (1 \otimes \varphi_{Y, Z}) \circ \alpha$的转置是
$$ (\varepsilon \otimes (\varepsilon \otimes \varepsilon)) \circ (1 \otimes \psi_{R(Y), R(Z)}) \circ \psi_{R(X), R(Y) \otimes R(Z)} \circ L(\alpha) . $$
由@eq:mnct-oplax-assoc对对象$R(X)$、$R(Y)$和$R(Z)$成立，两者相等。因此，@eq:mnct-lax-assoc的两边相等。

*单位.* $R(\lambda_X) \circ \varphi_{I, X} \circ (\varphi_0 \otimes 1)$的转置是
$$ \lambda_X \circ (\varepsilon_I \otimes \varepsilon_X) \circ \psi_{R(I), R(X)} \circ L(\varphi_0 \otimes 1) = \lambda_X \circ (\psi_0 \otimes \varepsilon_X) \circ \psi_{I, R(X)} = \varepsilon_X \circ \lambda_{LR(X)} \circ (\psi_0 \otimes 1) \circ \psi_{I, R(X)} . $$
我们用到了$\psi$关于$\varepsilon_I \circ L(\varphi_0) = \psi_0$的自然性，然后用到了$\lambda$的自然性。由@eq:mnct-oplax-unit，最后的映射是$\varepsilon_X \circ L(\lambda_{R(X)})$，即$\lambda_{R(X)}$的转置。$\rho$的方程也用同样的方法证明。这就证明了第一部分。第二部分是相反范畴下的第一部分，其中$R^{\mathrm{op}}$是$L^{\mathrm{op}}$的左伴随，第三部分随之成立。

*第四部分。* 复合$R \circ L$具有结构$\chi = R(\psi^{-1}) \circ \varphi_{L(A), L(B)}$，而@eq:mnct-mate-unit说的是$\eta_{A \otimes B} = \chi_{A, B} \circ (\eta_A \otimes \eta_B)$。这是@eq:mnct-transformation对$\eta$成立的第一个方程。复合$L \circ R$具有结构$L(\varphi_{X, Y}) \circ \psi_{R(X), R(Y)}^{-1}$，而@eq:mnct-mate-counit是$\varepsilon$的方程。@eq:mnct-transformation的单位方程是$\eta_I = R(\psi_0^{-1}) \circ \varphi_0$和$\varepsilon_I \circ L(\varphi_0) \circ \psi_0^{-1} = 1_I$。它们可由@eq:mnct-mate中$\varphi_0$的公式以及@eq:mnct-mate-back中$\psi_0$的公式推出。
:::

对于自由向量空间函子，$\psi(e_{(x, y)}) = e_x \otimes e_y$。该定理给遗忘函子一个 lax 结构$(v, w) \mapsto e_{(v, w)} \mapsto e_v \otimes e_w \mapsto v \otimes w$。所以，一个强的左伴随给出的右伴随是 lax 的，而且常常不是强的。

## 幺半范畴的等价

::: definition def:mnct-monoidal-equivalence (幺半等价)
**幺半等价**是一个强幺半函子$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$，使得$F$是范畴的等价。如果存在这样的函子，则$\mathcal{C}$和$\mathcal{D}$是幺半等价的。
:::

定义并未对逆函子提出任何要求。由@thm:adj-adjoint-equivalence可知，每个等价关系都有一个伴随准逆：一个函子$G$，具有自然同构$\eta \colon 1 \Rightarrow G \circ F$和$\varepsilon \colon F \circ G \Rightarrow 1$，且满足三角恒等式。

::: theorem thm:mnct-equivalence (幺半等价的逆)
设$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$是一个幺半等价，$(G, \eta, \varepsilon)$是$F$的一个伴随准逆。那么在$G$上恰有一个强幺半结构$(\gamma, \gamma_0)$，使得$\eta$和$\varepsilon$都是幺半自然变换。
:::

::: proof
*存在性。* 函子$F$是$G$的左伴随，而$(F, \varphi^{-1}, \varphi_0^{-1})$是 oplax 的。由@thm:mnct-adjoint，$G$得到一个 lax 结构$(\gamma, \gamma_0)$，使得$\eta$和$\varepsilon$是幺半的。公式@eq:mnct-mate表明$\gamma$和$\gamma_0$都是同构的复合，所以这个结构是强的。

*唯一性。* 如果$\varepsilon$是幺半的，那么
$$ \varepsilon_{X \otimes Y} \circ F(\gamma_{X, Y}) \circ \varphi_{G(X), G(Y)} = \varepsilon_X \otimes \varepsilon_Y , \qquad \varepsilon_I \circ F(\gamma_0) \circ \varphi_0 = 1_I . $$
此处除$F(\gamma_{X, Y})$和$F(\gamma_0)$外的所有映射均为同构，因此这两个映射是确定的。由于$F$是忠实的（@thm:eqv-criterion），故$\gamma$和$\gamma_0$也被确定。
:::

对任意的准逆，这个命题不成立。设$K$有元素$c \neq 0, 1$。取$\mathsf{Vect}_K$上的$F = G = 1$，其中$F$的结构映射都是恒等映射，并取$\varepsilon = 1$和$\eta = c$。如果$\varepsilon$是幺半的，那么$\gamma = 1$，于是$\eta$只有在$c = c^2$时才是幺半的。但$c^2 \neq c$。

## 结构的转移

我们能把积搬到等价的范畴上吗？比如搬到一个骨架上？

::: proposition prop:mnct-transport (幺半结构的转移)
设$\mathcal{D}$是幺半范畴，$\mathcal{C}$是范畴，$F \colon \mathcal{C} \to \mathcal{D}$是全忠实函子。假设我们对每个

- $\mathcal{C}$中的对象$A$和$B$，选取$\mathcal{C}$中的一个对象$A \boxtimes B$和一个同构$\varphi_{A, B} \colon F(A) \otimes F(B) \to F(A \boxtimes B)$；
- $\mathcal{C}$中的一个对象$J$和一个同构$\varphi_0 \colon I \to F(J)$。

那么在$\mathcal{C}$上恰有一个幺半结构，对象上的积为$A \boxtimes B$，单位为$J$，使得$(F, \varphi, \varphi_0)$是强幺半函子。
:::

如果$F$是等价，准逆为$G$，这样的选择是存在的：$A \boxtimes B = G(F(A) \otimes F(B))$和$J = G(I)$，映射为$\varepsilon^{-1}$。

::: proof
对于$f \colon A \to A'$和$g \colon B \to B'$，$\varphi$的自然性要求
$$ F(f \boxtimes g) = \varphi_{A', B'} \circ (F(f) \otimes F(g)) \circ \varphi_{A, B}^{-1} . $$
由于$F$是全忠实的，恰有一个态射$f \boxtimes g$满足这一条件；而$\boxtimes$是函子，因为$\otimes$是函子。方程@eq:mnct-lax-assoc和@eq:mnct-lax-unit也具有$F(\alpha) = \dots$、$F(\lambda) = \dots$和$F(\rho) = \dots$的形式，右边都是同构。因此它们确定了$\alpha$、$\lambda$和$\rho$在$\mathcal{C}$上的取值。这些映射是自然的，因为右边所有映射都是自然的，且$F$是忠实的；它们也是同构，因为$F$是全忠实的（@lem:eqv-reflect）。

我们需要检查五边形和三角形。对$\mathcal{C}$中对象的每个加括号方式$P$，映射$\varphi$和$\varphi_0$构造出一个同构$\varphi_P$，从$\mathcal{D}$中同一加括号方式的像到$F(P)$。例如，对$P = (A \boxtimes B) \boxtimes C$，有$\varphi_P = \varphi_{A \boxtimes B, C} \circ (\varphi_{A, B} \otimes 1)$。设$e \colon P \to Q$是$\mathcal{C}$中五边形的一条边，$e'$是$\mathcal{D}$中对应的边。于是
$$ F(e) \circ \varphi_P = \varphi_Q \circ e' . $$
对于$e = \alpha_{A, B, C}$这是$\alpha$的定义。对于$e = \alpha_{A \boxtimes B, C, D}$我们也利用$\alpha$在$\mathcal{D}$中的自然性来处理映射$\varphi_{A, B}$，同样地，对其他两条以乘积为索引的边也如此处理。对于$e = \alpha_{A, B, C} \boxtimes 1$和$e = 1 \boxtimes \alpha_{B, C, D}$，我们使用$\varphi$的自然性。因此，五边形$\mathcal{C}$的两条路径$r$和$s$满足$F(r) \circ \varphi_P = \varphi_Q \circ r'$和$F(s) \circ \varphi_P = \varphi_Q \circ s'$。在$\mathcal{D}$中，有$r' = s'$。由于$\varphi_P$是同构且$F$是忠实的，故有$r = s$。三角形的情况类似推导。
:::

::: example ex:mnct-transport (两个骨架)
1. *由有序基得到的矩阵。* 设$F \colon \mathrm{Mat}_K \to \mathsf{Vect}_K$是函子$n \mapsto K^n$，其基为$e_0, \dots, e_{n-1}$。选择$m \boxtimes n = mn$和
$$ \varphi_{m, n} \colon K^m \otimes K^n \to K^{mn} , \qquad e_i \otimes e_k \mapsto e_{in + k} . $$
这就是克罗内克积的顺序。所以$A \boxtimes B$是矩阵的克罗内克积，结合子把$e_{(in + k)p + l}$映到$e_{i(np) + (kp + l)}$，二者是同一个向量。转移得到的结构就是@sec:mnct-examples表中那个严格结构。如果我们按列给数对排序，即$e_i \otimes e_k \mapsto e_{i + km}$，那么$A \boxtimes B$的位置上得到的是$B \boxtimes A$，它也是严格的。
2. *有限集。* 集合$[n] = \{0, \dots, n - 1\}$构成有限集范畴的一个骨架。借助$[m] \boxtimes [n] = [mn]$和双射$(i, k) \mapsto in + k$，我们在骨架上得到一个幺半结构，其中对$f \colon [m] \to [m']$和$g \colon [n] \to [n']$，$(f \boxtimes g)(in + k) = f(i) n' + g(k)$成立。结合子仍然是恒等映射。
:::

在这两个例子中，恰当地选择$\varphi$就能得到严格结构。但在骨架上这并不总是可行的：下一节有一个范畴，正如第2章所证明的，如果在$K$中有$1 \neq -1$，则任何选择都不是严格的。

::: check chk:mnct-equivalence
1. 在@thm:mnct-adjoint中，设$L$为强的。$R$是否必须也是强的？给出一个例子。
2. 设$F \colon \mathcal{C} \to \mathcal{D}$是幺半等价，其准逆为$G$。证明函子$G$也是幺半等价。
3. 在@ex:mnct-transport的第二部分中，对交换$0$与$1$的映射$f \colon [2] \to [2]$，计算$f \boxtimes 1_{[2]}$。
:::
