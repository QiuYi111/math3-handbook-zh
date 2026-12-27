---
title: 光滑三次曲线
---

在亏格$1$下，紧致曲面是环面、平面三次曲线，也是阿贝尔群。

::: proposition prop:acrv-cubic (亏格 1 与光滑三次曲线) {lean="none: the proof uses the theorem that a surface of genus 1 is a torus and the cubic model from the Riemann-Roch theorem, which Mathlib does not have"}
紧致黎曼面的亏格为$1$，当且仅当它与次数为$3$的光滑射影平面曲线双全纯等价。此时它与环面$\mathbb{C}/\Lambda$双全纯等价。
:::

::: proof
由@prop:rroc-genus-one-cubic，亏格为$1$的曲面是光滑平面三次曲线；由@thm:ajac-genus-one，它是环面。由@eq:acrv-plane-genus（取$d = 3$），光滑平面三次曲线的亏格为$1$。
:::

所以，光滑平面三次曲线$C$不能用有理函数作参数化。次数为$n \geq 1$的全纯映射$\mathbb{P}^1 \to C$会给出$-2 = n \cdot 0 + r$，其中$r \geq 0$在@eq:brc-riemann-hurwitz中。在@fig:acrv-projection处有节点的三次曲线有参数化$(s^2 - 1, s^3 - s)$，但它的亏格为$0$。

## 群运算法则

设$C$为光滑平面三次曲线。由@prop:acrv-plane-genus，$C$上一条直线的除子次数为$3$。若一条直线的除子是$P + Q + R$，就说它与$C$交于$P, Q, R$。若这条直线是切线，则这两个点重合。*拐点*是满足如下条件的点$O$：$3O$是一条直线的除子。

::: proposition prop:acrv-group-law (一条直线上的三个点) {lean="none: the proof uses the theorem of Abel and the theorem that a surface of genus 1 is a torus, which Mathlib does not have"}
设$C$为光滑平面三次曲线，设$O \in C$，并设$A \colon C \to \mathbb{C}/\Lambda$为@thm:ajac-genus-one到$O$的双全纯映射。存在一个$s \in \mathbb{C}/\Lambda$，使得对所有$P, Q, R \in C$成立。
$$ P + Q + R \text{ is the divisor of a line} \iff A(P) + A(Q) + A(R) = s . $$ {#eq:acrv-group-law}
$s = 0$成立，当且仅当$O$是拐点。三次曲线$C$恰好有$9$个拐点。
:::

::: proof
设$H = P_0 + Q_0 + R_0$为直线$L_0 = 0$的除子，并设$s = A(P_0) + A(Q_0) + A(R_0)$。若$D = P + Q + R$是$L = 0$的除子，则$D - H = \operatorname{div}(L/L_0)$，且由@thm:ajac-abel得到$A(P) + A(Q) + A(R) = s$。反之，设此等式成立。则由同一定理，$D - H = \operatorname{div} f$，且$f \in L(H)$。由@prop:rroc-large-degree，$l(H) = 3$。对线性形式$L$，函数$L/L_0$构成$L(H)$的一个子空间，维数为$3$，因为$C$不在任何一条直线上。所以，对某个$L$，有$f = L/L_0$，且$D$是直线$L = 0$的除子。

点$P$是拐点，当且仅当$3 A(P) = s$。对于$P = O$，这表示$s = 0$。方程$3a = s$在$\mathbb{C}/\Lambda$中有$9$个解$a$：从其中一个解出发，加上$\frac{1}{3} \Lambda$的类，就得到其余的解。
:::

选择一个拐点$O$，并通过$A$把$\mathbb{C}/\Lambda$中的加法搬到$C$上。此时$O$是零元素，并且

- $C$中三点的和为$O$，当且仅当它们是一条直线与$C$的三个交点；
- $-P$是经过$O$和$P$的直线上的第三个点；
- $P + Q = -R$，其中$R$是过$P$和$Q$的直线上的第三个点。

对于$P = O$或$P = Q$，这条直线是切线。这就是弦切线法则（@fig:acrv-chord）。该法则满足结合律，因为$\mathbb{C}/\Lambda$中的加法满足结合律。选择一个拐点作为原点很重要：若原点换成一个拐点，一条直线上三点的和就是常数$s$，法则也随之改变（@exr:acrv-origin）。在$Y^2 Z = 4 X^3 - g_2 X Z^2 - g_3 Z^3$上，点$(0 : 1 : 0)$是拐点，因为$Z = 0$给出$X^3 = 0$，于是得到@prop:divl-torus-cubic的法则。在坐标中，这条法则就是@thm:ell-addition。

::: figure fig:acrv-chord {fig=g6-acrv-chord width=0.95}
三次曲线与环面上的加法。(a) $y^2 = x^3 + 1$的实点，以及过$P$$Q$$R$的直线。虚线竖线经过无穷远点$O$，并把$R$映到$P + Q$。(b) 把环面视为对边粘合的平行四边形，并标出阶为$6$的元素$u$的倍点$0, u, \dots, 5u$。三个实心点分别属于$P$$Q$$R$，它们的和是$0$。空心点属于$P + Q$。
:::

::: example ex:acrv-chord (一个阶为6的子群)
在$y^2 = x^3 + 1$上取$O = (0 : 1 : 0)$，设$R = (2, 3)$。直线$y = x + 1$与曲线的交点处$x^3 + 1 = (x + 1)^2$，即$x (x + 1)(x - 2) = 0$。所以$(0, 1) + (-1, 0) + (2, 3) = O$。在$R$处的切线斜率为$3 \cdot 4/(2 \cdot 3) = 2$。直线$y = 2x - 1$给出$x^3 + 1 = (2x - 1)^2$，即$x (x - 2)^2 = 0$。第三个点是$(0, -1)$，所以$2R = (0, 1)$。在$(0, 1)$处的切线为$y = 1$，其中$x^3 = 0$。所以$(0, 1)$是拐点，且$3 (0, 1) = O$。点$(-1, 0)$的阶为$2$。因此$R$的阶为$6$，它的倍点为$(2, 3), (0, 1), (-1, 0), (0, -1), (2, -3), O$。
:::

::: check chk:acrv-cubics
1. 在$y^2 = x^3 + 1$上取$O = (0 : 1 : 0)$，求$(0, 1) + (-1, 0)$。
2. 设$h$的次数为$3$，且根互不相同。曲线$y^2 = h(x)$上哪些点$P$满足$2P = O$，其中$O = (0 : 1 : 0)$？
3. 证明$O = (1 : -1 : 0)$是$x^3 + y^3 + z^3 = 0$的拐点，并求出$-(x : y : z)$。
:::
