---
title: 弗罗贝尼乌斯互易性
---

兰兰在第5.2节中诱导出的特征$\operatorname{Ind}_{C_2}^{S_3}\varepsilon = \operatorname{sgn} + \chi$是可约的，而$\operatorname{Ind}_{C_3}^{S_3}\lambda = \chi$是不可约的。一个恒等式同时预言了这两点：$G$的特征与诱导特征的内积，等于$H$上的内积。

## 互反公式

::: theorem thm:indr-frobenius-reciprocity (弗罗贝尼乌斯互易性)
设$\psi$是定义在$H$上的类函数，$\varphi$是定义在$G$上的类函数。则
$$ \langle \operatorname{Ind}_H^G\psi, \varphi \rangle_G = \langle \psi, \operatorname{Res}^G_H\varphi \rangle_H. $$
:::

::: lean thm:indr-frobenius-reciprocity
:::

我们称这个恒等式为**弗罗贝尼乌斯互反性**。它说明$\operatorname{Ind}$和$\operatorname{Res}$对于类函数的内积互为伴随。

::: proof
根据$\operatorname{Ind}$的定义，
$$ \langle \operatorname{Ind}\psi, \varphi \rangle_G = \frac{1}{|G|\,|H|}\sum_{x \in G}\sum_{g \in G}\psi^{\circ}(x^{-1}gx)\overline{\varphi(g)}. $$
令$y = x^{-1}gx$。由于$\varphi$是类函数，故$\varphi(g) = \varphi(y)$。对每个固定的$x$，映射$g \mapsto y$是$G$的一个双射。因此，对$x$的$|G|$个取值中的每一个，内层求和都等于$\sum_{y \in G}\psi^{\circ}(y)\overline{\varphi(y)}$，于是
$$ \langle \operatorname{Ind}\psi, \varphi \rangle_G = \frac{1}{|H|}\sum_{y \in G}\psi^{\circ}(y)\overline{\varphi(y)} = \frac{1}{|H|}\sum_{h \in H}\psi(h)\overline{\varphi(h)} = \langle \psi, \operatorname{Res}\varphi \rangle_H. $$
中间这一步用到了$\psi^{\circ}$在$H$外恒为$0$。
:::

另一个证明来自模论。设$\psi$为表示$W$的特征标$H$，设$\chi$为表示$V$的特征标$G$。由@prop:chor-hom-dim及A6，得@prop:hadj-frobenius-reciprocity。
$$ \langle \operatorname{Ind}\psi, \chi \rangle_G = \dim \operatorname{Hom}_G(\operatorname{Ind}W, V) = \dim \operatorname{Hom}_H(W, \operatorname{Res}V) = \langle \psi, \operatorname{Res}\chi \rangle_H. $$
定理的两边关于$\psi$是线性的，关于$\varphi$是共轭线性的。特征标张成$H$和$G$的类函数空间（@thm:chor-basis），因此只需考虑特征标的情形即可证明定理。第一个证明只用到了该公式，第二个证明则揭示了公式的来源：两个映射空间之间的同构。

## 把公式看成一张表

设$\chi \in \operatorname{Irr}(G)$，$\psi \in \operatorname{Irr}(H)$，并令$m(\chi, \psi) = \langle \operatorname{Ind}\psi, \chi \rangle_G$。由@cor:chor-multiplicity知，$m(\chi, \psi)$是$\chi$在$\operatorname{Ind}\psi$中的重数。由定理可知，它也是$\psi$在$\operatorname{Res}\chi$中的重数。因此一张整数表同时给出两个分解：
$$ \operatorname{Res}\chi = \sum_{\psi \in \operatorname{Irr}(H)} m(\chi, \psi)\,\psi, \qquad \operatorname{Ind}\psi = \sum_{\chi \in \operatorname{Irr}(G)} m(\chi, \psi)\,\chi. $$

对$S_3$中的$C_3$，限制分别为$\operatorname{Res}1 = 1$、$\operatorname{Res}\operatorname{sgn} = 1$和$\operatorname{Res}\chi = \lambda + \bar\lambda$（第5.1节）。@fig:indr-reciprocity把数$m(\chi, \psi)$画成连接$\operatorname{Irr}(S_3)$与$\operatorname{Irr}(C_3)$的边。从上往下读，这些边给出限制；从下往上读，这些边直接给出诱导特征，无需再计算。
$$ \operatorname{Ind}1 = 1 + \operatorname{sgn}, \qquad \operatorname{Ind}\lambda = \chi, \qquad \operatorname{Ind}\bar\lambda = \chi. $$
次数相符：每种情形中$\operatorname{Ind}\psi(1) = 2\psi(1)$都等于$2$。

::: figure fig:indr-reciprocity {fig=a8-indr-reciprocity width=0.9}
$S_3$的不可约特征（顶部）和$C_3$的不可约特征（底部）。当$m(\chi, \psi) = \langle \operatorname{Res}\chi, \psi \rangle = \langle \chi, \operatorname{Ind}\psi \rangle$不等于$0$时，连接$\chi$和$\psi$的一条边存在，且每个这样的数值为$1$。位于$S_3$的一个特征之下的边表示其限制。位于$C_3$的一个特征之上的边表示其诱导特征。
:::

::: corollary cor:indr-constituent (诱导特征的组成部分) {lean="none: Mathlib has induced representations but not the formula for their characters, and the proof is left to a later pass"}
设$\chi \in \operatorname{Irr}(G)$。

1. 存在$\psi \in \operatorname{Irr}(H)$使得$m(\chi, \psi) \ne 0$。每个这样的$\psi$都是$\operatorname{Res}\chi$的构成部分，于是$\chi$是$\operatorname{Ind}\psi$的构成部分。
2. 如果$\chi$是$\operatorname{Ind}\psi$的构成部分，则$\chi(1) \le [G : H]\psi(1)$。
3. 对每一个$\psi \in \operatorname{Irr}(H)$，$\sum_{\chi} m(\chi, \psi)\chi(1) = [G : H]\psi(1)$。
:::

::: proof
特征$\operatorname{Res}\chi$的次数为$\chi(1) \ge 1$，因此它有一个不可约构成部分$\psi$，且$m(\chi, \psi) \ne 0$。由定理可知，$\chi$是$\operatorname{Ind}\psi$的构成部分。这就证明了第一部分。第二部分即$\chi(1) \le \operatorname{Ind}\psi(1) = [G : H]\psi(1)$。第三部分由$\operatorname{Ind}\psi = \sum_\chi m(\chi, \psi)\chi$的次数得到。
:::

因此，每个不可约特征$G$都出现在由$H$的某个不可约特征诱导出的特征中。第5.5节利用这一点来构造特征表。

## 诱导乘积

::: proposition prop:indr-push-pull (诱导乘积)
设$\psi$是定义在$H$上的类函数，$\varphi$是定义在$G$上的类函数。则
$$ \operatorname{Ind}_H^G(\psi \cdot \operatorname{Res}^G_H\varphi) = (\operatorname{Ind}_H^G\psi) \cdot \varphi. $$
特别地，$\operatorname{Ind}\operatorname{Res}\varphi = \varphi \cdot \operatorname{Ind}_H^G 1$。
:::

::: proof
对$x, g \in G$，若$x^{-1}gx \in H$，则$\varphi(x^{-1}gx) = \varphi(g)$。因此对一切$x$都有$(\psi \cdot \operatorname{Res}\varphi)^{\circ}(x^{-1}gx) = \psi^{\circ}(x^{-1}gx)\varphi(g)$；当$x^{-1}gx \notin H$时它也成立，因为此时两边都是$0$。对$x$求和再除以$|H|$。第二个结论就是$\psi = 1$的情形。
:::

::: lean prop:indr-push-pull
:::

模的形式是$\operatorname{Ind}(W \otimes \operatorname{Res}V) \cong \operatorname{Ind}W \otimes V$（@exr:indr-push-pull-modules）。例如，取$H = C_2 = \{1, (1\ 2)\}$为$S_3$中的子群，于是$\operatorname{Ind}1 = 3, 1, 0$。则
$$ \operatorname{Ind}\operatorname{Res}\chi = \chi \cdot \operatorname{Ind}1 = (2, 0, -1) \cdot (3, 1, 0) = 6, 0, 0, $$
即正则特征$1 + \operatorname{sgn} + 2\chi$。我们可以用$S_3$和$C_2$的特征表来验证。由$\operatorname{Res}\chi = 1 + \varepsilon$，互反性给出$\operatorname{Ind}1 = 1 + \chi$和$\operatorname{Ind}\varepsilon = \operatorname{sgn} + \chi$，两者之和为$1 + \operatorname{sgn} + 2\chi$。

互反性还能给出诱导特征的范数，$\langle \operatorname{Ind}\psi, \operatorname{Ind}\psi \rangle_G = \langle \psi, \operatorname{Res}\operatorname{Ind}\psi \rangle_H$。要用它，需要先求出$\operatorname{Res}\operatorname{Ind}\psi$。第6章用双陪集$HxH$来计算它。下一节中$\psi = 1$，于是双陪集成为$H$的轨道。

::: check chk:indr-reciprocity
1. 借助@fig:indr-reciprocity求$\operatorname{Ind}_{C_3}^{S_3}\bar\lambda$，其中$\bar\lambda(r) = \omega^2$。再用类公式验证结果。
2. 证明：若$\operatorname{Ind}\psi$不可约，则$\psi$不可约。
3. 设$G$是阿贝尔群，$\lambda$是$H$的一个线性特征。证明：恰好有$[G : H]$个$G$的线性特征限制后等于$\lambda$。
:::
