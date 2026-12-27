---
title: 万有覆叠与分类
---

本节说明，每个 $\pi_1(X, x_0)$ 的子群都属于某个覆盖空间。主要步骤是子群 $1$，它是一个单连通覆盖空间，由满足 $X$ 上局部条件的路径类构造。

## 局部条件

::: definition def:covr-slsc (半局部单连通空间)
一个空间$X$是**半局部单连通**的，当且仅当每个点$x \in X$有一个邻域$U$，使得$U$中以$x$为基点的每一个闭合曲线在$X$中是平凡的。换句话说，由包含映射诱导的映射$\pi_1(U, x) \to \pi_1(X, x)$是平凡的。
:::

这些闭路在 $U$ 中不必是零伦的。单连通空间、流形和图都是半局部单连通的。

::: lemma lem:covr-slsc-necessary (单连通覆盖所需的条件) {lean="none: this library has not stated it yet"}
设 $X$ 连通。若 $X$ 有单连通覆盖空间，则 $X$ 是半局部单连通的。
:::

::: proof
设 $p \colon \tilde{X} \to X$ 是覆盖映射，其中 $\tilde{X}$ 是单连通的，并设 $x \in X$。设 $U$ 是 $x$ 的一个均匀覆盖邻域，设 $V$ 是 $U$ 上方的一个叶。由 @lem:covr-sheets-constant 知，$x$ 上的纤维非空，所以 $V$ 中有点 $\tilde{x}$ 位于 $x$ 上方。设 $f$ 是 $U$ 中基点 $x$ 处的回路。则 $(p|_V)^{-1} \circ f$ 是 $\tilde{X}$ 中基点 $\tilde{x}$ 处的回路。由于 $\tilde{X}$ 是单连通的，它通过一个相对于 $\partial I$ 的同伦 $F$ 零伦到常值回路。于是 $p \circ F$ 是一个相对于 $\partial I$ 的同伦，把 $f$ 变为 $x$ 处的常值回路。
:::

::: proposition prop:covr-hawaiian (夏威夷耳环) {lean="none: Mathlib has no Hawaiian earring"}
对 $n \ge 1$，设 $C_n \subseteq \mathbb{R}^2$ 是以 $(1/n, 0)$ 为中心、半径为 $1/n$ 的圆，并令 $W = \bigcup_{n \ge 1} C_n$，赋予 $\mathbb{R}^2$ 的子空间拓扑。则 $W$ 是路径连通的，也是局部路径连通的，但不是半局部单连通的。因此 $W$ 没有单连通的覆盖空间。
:::

::: proof
每个圆 $C_n$ 都经过 $0$，所以 $W$ 是路径连通的。$C_n$ 中除 $0$ 外的点，在 $W$ 中有一个由 $C_n$ 的小弧构成的邻域。以 $0$ 为中心的小开圆盘与 $W$ 的交集，是经过 $0$ 的弧与经过 $0$ 的整圆的并集，它是路径连通的。所以 $W$ 是局部路径连通的。

固定 $n$，令 $r_n \colon W \to C_n$ 在 $C_n$ 上是恒等映射，在由 $C_m$（其中 $m \ne n$）组成的并集 $E_n$ 上是常值映射 $0$。集合 $E_n$ 在 $\mathbb{R}^2$ 中是闭的，因为圆 $C_m$ 收缩到点 $0$，而该点在 $E_n$ 中。集合 $C_n$ 和 $E_n$ 是闭的，它们覆盖 $W$，且只在 $0$ 处相交。所以由 @thm:tmap-pasting 可知 $r_n$ 是连续的。于是 $r_n$ 是从 $W$ 到 $C_n$ 的收缩映射。设 $f_n$ 是基点 $0$ 处沿 $C_n$ 绕一圈的回路。若 $f_n$ 在 $W$ 中零伦，则 $r_n \circ f_n = f_n$ 在 $C_n$ 中零伦。这是不可能的，因为 $C_n$ 是圆，且 $f_n$ 的次数是 $\pm 1$（@thm:fgrp-circle）。

$0$ 的每个邻域 $U$ 都包含一个以 $0$ 为中心、半径 $\varepsilon > 0$ 的圆盘。圆 $C_n$ 位于以 $0$ 为中心、半径 $2/n$ 的圆盘内，所以当 $n > 2 / \varepsilon$ 时，$U$ 包含 $C_n$。于是 $f_n$ 是 $U$ 中基点 $0$ 处的一个回路，它在 $W$ 中不是零伦的。所以 $W$ 在 $0$ 处不是半局部单连通的，而 @lem:covr-slsc-necessary 表明它没有单连通覆盖空间。
:::

## 万有覆叠

::: theorem thm:covr-universal (万有覆叠) {lean="none: Mathlib has no universal cover"}
设 $X$ 是路径连通的、局部路径连通的、半局部单连通的，并设 $x_0 \in X$。则 $X$ 有单连通覆盖空间 $p \colon \tilde{X} \to X$。$X$ 的单连通覆盖空间在同构意义下唯一，并且它覆盖 $X$ 的每个路径连通的覆盖空间。
:::

::: proof
*集合。* 设 $\tilde{X}$ 是 $X$ 中从 $x_0$ 出发的路径 $\gamma$ 关于 $\partial I$ 的同伦类 $[\gamma]$ 的集合，并令 $p[\gamma] = \gamma(1)$。关于 $\partial I$ 的同伦不移动路径的终点，所以 $p$ 是良定义的。它是满射，因为 $X$ 是路径连通的。

*$X$的一个基。* 设$\mathcal{U}$是所有路径连通的开集$U \subseteq X$的集合，使得$U$中的每一个闭合曲线在$X$中可收缩为一点。$\mathcal{U}$中的任意一个路径连通的开子集仍属于$\mathcal{U}$。设$A$是开集且$x \in A$成立。设$U$是$x$的一个邻域，如@def:covr-slsc所述。由于$X$是局部路径连通的，存在一个路径连通的开集$V$，满足$x \in V \subseteq U \cap A$。$V$中以$x$为起点的每一个闭合曲线在$X$中可收缩为一点；由@thm:fgrp-basepoint及$V$中的一条路径可知，$V$中以$V$上任一点为起点的每一个闭合曲线也均可收缩为一点。因此$V \in \mathcal{U}$，而$\mathcal{U}$是$X$拓扑的一个基。

*$\tilde{X}$的一个基底。* 对于$U \in \mathcal{U}$及一条从$x_0$出发的路径$\gamma$，满足$\gamma(1) \in U$，令
$$ U_{[\gamma]} = \{ [\gamma \cdot \eta] : \eta \text{ is a path in } U \text{ with } \eta(0) = \gamma(1) \} . $$ {#eq:covr-basic-set}
由此可得三个事实。

1. 映射 $p$ 是从 $U_{[\gamma]}$ 到 $U$ 的双射。它是满射，因为 $U$ 是路径连通的。设 $\eta$ 和 $\eta'$ 是 $U$ 中从 $\gamma(1)$ 出发、终点相同的路径。回路 $\eta \cdot \bar{\eta}'$ 位于 $U$ 中，所以在 $X$ 中零伦，于是关于 $\partial I$ 有 $\eta \simeq \eta'$。因此 $[\gamma \cdot \eta] = [\gamma \cdot \eta']$。
2. 若 $[\gamma'] \in U_{[\gamma]}$，则 $U_{[\gamma']} = U_{[\gamma]}$。事实上，设 $U$ 中的 $\gamma' \simeq \gamma \cdot \eta$ 满足 $\eta$。则对 $U$ 中的路径 $\mu$ 和 $\nu$，有 $[\gamma' \cdot \mu] = [\gamma \cdot (\eta \cdot \mu)]$ 和 $[\gamma \cdot \nu] = [\gamma' \cdot (\bar{\eta} \cdot \nu)]$。
3. 设 $[\gamma''] \in U_{[\gamma]} \cap V_{[\gamma']}$。取 $O \in \mathcal{U}$，使得 $\gamma''(1) \in O \subseteq U \cap V$ 成立。由事实2，有 $O_{[\gamma'']} \subseteq U_{[\gamma'']} = U_{[\gamma]}$；同样地，有 $O_{[\gamma'']} \subseteq V_{[\gamma']}$。

由事实3可知，集合$U_{[\gamma]}$构成在$\tilde{X}$上的一个拓扑基，我们给$\tilde{X}$赋予这个拓扑。

*映射 $p$ 是覆盖映射。* 设 $U \in \mathcal{U}$。满足 $V \subseteq U$ 的集合 $V \in \mathcal{U}$ 构成 $U$ 的一个基。满足 $V$ 和 $[\gamma'] \in U_{[\gamma]}$ 的集合 $V_{[\gamma']}$ 位于 $U_{[\gamma]}$ 中（由事实2），且由事实3，它们构成 $U_{[\gamma]}$ 的一个基。事实1中的双射 $U_{[\gamma]} \to U$ 把 $V_{[\gamma']}$ 映到 $V$，而 $V$ 的原像是集合 $V_{[\gamma']}$（满足 $[\gamma'] \in U_{[\gamma]}$ 和 $\gamma'(1) \in V$）的并。所以该双射及其逆映射把开集映为开集，它是同胚。原像 $p^{-1}(U)$ 是集合 $U_{[\gamma]}$（满足 $\gamma(1) \in U$）的并。其中任意两个相等或不相交：若有公共点 $[\gamma'']$，则由事实2有 $U_{[\gamma]} = U_{[\gamma'']} = U_{[\gamma']}$。所以 $U$ 被均匀覆盖，且 $p$ 是覆盖映射，因为 $\mathcal{U}$ 覆盖 $X$。

*空间 $\tilde{X}$ 是单连通的。* 设 $\tilde{x}_0 = [c]$，即 $x_0$ 处常值路径的类。对从 $x_0$ 到 $t \in I$ 的路径 $\gamma$，令 $\gamma_t(s) = \gamma(t s)$。路径 $\tilde{\gamma}(t) = [\gamma_t]$ 在 $\tilde{X}$ 中是连续的：若 $\gamma$ 把 $t_0$ 附近的区间 $J$ 映入集合 $U \in \mathcal{U}$，则对 $t \in J$，$[\gamma_t]$ 属于 $U_{[\gamma_{t_0}]}$，且在那里有 $\tilde{\gamma} = (p|_{U_{[\gamma_{t_0}]}})^{-1} \circ \gamma$。所以 $\tilde{\gamma}$ 是 $\gamma$ 从 $\tilde{x}_0$ 出发的提升，且终点是 $[\gamma]$。这说明 $\tilde{X}$ 是路径连通的。若 $\gamma$ 是闭路，且它的提升 $\tilde{\gamma}$ 也是闭路，则 $[\gamma] = \tilde{\gamma}(1) = [c]$。由 @prop:covr-injective，$p_* \pi_1(\tilde{X}, \tilde{x}_0)$ 是平凡的，且由于 $p_*$ 是单射，$\tilde{X}$ 是单连通的。

*唯一性。* 两个单连通覆盖空间对应同一个子群$1$，所以它们由@prop:covr-isomorphic同构。设$p' \colon (\tilde{X}', \tilde{x}_0') \to (X, x_0)$是路径连通的覆盖映射。空间$\tilde{X}$单连通且局部路径连通，所以由@cor:covr-simply-connected-lift，$p$经由$p'$有提升$r \colon (\tilde{X}, \tilde{x}_0) \to (\tilde{X}', \tilde{x}_0')$。映射$r$是满射：对任意$x' \in \tilde{X}'$，取一条从$\tilde{x}_0'$到$x'$的路径$\gamma$，并令$\tilde{\gamma}$是$p' \circ \gamma$从$\tilde{x}_0$出发到$\tilde{X}$的提升。那么$r \circ \tilde{\gamma}$和$\gamma$都是$p' \circ \gamma$经由$p'$从$\tilde{x}_0'$出发的提升，所以它们相等（@prop:covr-unique-lift），从而$x' = r(\tilde{\gamma}(1))$。

映射$r$是覆盖映射。设$x' \in \tilde{X}'$。因为$X$局部路径连通，所以$p'(x')$有一个路径连通的开邻域$U$，它被$p$和$p'$均匀覆盖。设$V'$是$p'$在$U$上包含$x'$的那一份。设$V$是$p$在$U$上的一个份。它路径连通，所以$r(V)$落在$p'$在$U$上的某一份里。若这一份是$V'$，则$p' \circ r = p$给出$r|_V = (p'|_{V'})^{-1} \circ p|_V$，它是$V$到$V'$的同胚。所以$r^{-1}(V')$是这些份$V$的并，且$V'$被$r$均匀覆盖。
:::

该定理中的覆盖空间是$X$的**万有覆盖空间**。圆的万有覆盖空间是直线，环面的是平面，$\mathbb{R}P^n$（其中$n \ge 2$）的是球面$S^n$，八字形的是树$\Gamma$。由@thm:covr-deck-group，$\pi_1(X, x_0)$是万有覆盖空间的覆盖变换群，所以它作用在$\tilde{X}$上；由定理的证明，它以$\varphi_g [\gamma] = [g \cdot \gamma]$的方式作用。

## 分类

::: theorem thm:covr-classification (覆盖空间的分类) {lean="none: Mathlib has no classification of covering spaces"}
设$X$路径连通、局部路径连通且半局部单连通，设$x_0 \in X$。

1. 对$\pi_1(X, x_0)$的每个子群$H$，存在覆盖映射$p_H \colon (X_H, \tilde{x}_H) \to (X, x_0)$，使$X_H$路径连通，且$p_{H*} \pi_1(X_H, \tilde{x}_H) = H$。
2. 规则$p \mapsto p_* \pi_1(\tilde{X}, \tilde{x}_0)$是一个双射：它把路径连通覆盖空间$p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$（按保持基点的同构分类）的类，一一对应到$\pi_1(X, x_0)$的子群。
3. 不带基点时，它是一个双射：把路径连通覆盖空间（按同构分类）的类，一一对应到$\pi_1(X, x_0)$中子群的共轭类。

$X_H$的片数是$H$的指数。$X_H$是正规覆盖空间，当且仅当$H$是正规子群。
:::

::: proof
第2、3部分由第1部分和@prop:covr-isomorphic推出，最后的结论由@prop:covr-sheets和@thm:covr-deck-group推出。我们来证明第1部分。

设$p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$为万有覆盖空间。对$[g] \in \pi_1(X, x_0)$，按@thm:covr-deck-group所述，设$\varphi_g$为满足$\varphi_g(\tilde{x}_0) = \tilde{x}_0 \cdot [g]$的覆盖变换。集合$D_H = \{ \varphi_h : [h] \in H \}$是覆盖变换群。它作用在$\tilde{X}$上的方式是覆盖空间作用。为说明这一点，设$U$是路径连通、被均匀覆盖的开集，$V$是$U$上的一个份。$U$上的各个份是$p^{-1}(U)$的路径分支。一个覆盖变换$\varphi$把路径连通集$V$映到其中一份，记为$V'$。由$p \circ \varphi = p$，集合$\varphi(V)$满射到$U$，且$p$在$V'$上是单射，所以$\varphi(V) = V'$。若$\varphi(V) = V$，则对$v \in V$，点$\varphi(v)$和$v$都在$V$中且有相同的像，所以$\varphi(v) = v$，从而$\varphi = \mathrm{id}$。所以这些份$\varphi(V)$（$\varphi \in D_H$）两两不交。

设$X_H = \tilde{X} / D_H$，商映射为$q$，由@thm:covr-orbit它是覆盖映射。设$\tilde{x}_H = q(\tilde{x}_0)$。因为$p \circ \varphi = p$，映射$p$分解为$p = p_H \circ q$，其中$p_H \colon X_H \to X$是映射，由@thm:spq-quotient-universal它连续。它是覆盖映射：对上述的$U$和$V$，$p_H^{-1}(U)$是各集合$q(V')$的并，其中$V'$取遍$U$上的各个份。这些集合中任意两个相等或不相交，因为$q(V') = q(V'')$当且仅当对某个$\varphi \in D_H$有$V'' = \varphi(V')$。映射$q$在$V'$上是单射、连续且开的，且$p_H \circ q = p$把$V'$同胚地映满$U$，所以$p_H$把$q(V')$同胚地映满$U$。

设$f$是$x_0$处的闭路，$\tilde{f}$是它从$\tilde{x}_0$出发到$\tilde{X}$的提升。那么$q \circ \tilde{f}$是它从$\tilde{x}_H$出发到$X_H$的提升。它是闭路，当且仅当$\tilde{x}_0 \cdot [f] = \tilde{f}(1)$在$D_H$作用下位于$\tilde{x}_0$的轨道中，也就是对某个$[h] \in H$有$\tilde{x}_0 \cdot [f] = \tilde{x}_0 \cdot [h]$。由于$\tilde{X}$单连通，$\tilde{x}_0$的稳定子是平凡的，所以这意味着$[f] \in H$。由@prop:covr-injective，$p_{H*} \pi_1(X_H, \tilde{x}_H) = H$。
:::

这个对应关系会反转次序。若$H_1 \subseteq H_2$，则提升准则给出$X$上的映射$X_{H_1} \to X_{H_2}$，且较大的子群对应较小的覆盖空间。子群$1$对应万有覆盖空间，整个群对应$X$本身。这与域的伽罗瓦对应是同样的模式：在两种理论中，正规子群对应的对象对称性最多。@fig:covr-galois展示了圆上的这一模式。

::: figure fig:covr-galois {fig=g5-covr-galois width=0.9}
圆的分类。（a）$\pi_1(S^1) = \mathbb{Z}$的一些子群：$0$在顶部，$\mathbb{Z}$在底部；列表中没有子群介于两者之间时，用一条线连接包含关系。（b）对应的覆盖空间：$0$对应直线$\mathbb{R}$，$n \mathbb{Z}$对应带有映射$z \mapsto z^n$的圆，$\mathbb{Z}$对应$S^1$本身。由$n \mathbb{Z}$到$d \mathbb{Z}$的那条线，对应$d$（其中它整除$n$）的映射$z \mapsto z^{n/d}$。
:::

::: example ex:covr-classification-examples (常见空间的覆盖空间)
$\pi_1(S^1) = \mathbb{Z}$的子群是$0$和$n \mathbb{Z}$（$n \ge 1$）。所以圆的每个路径连通覆盖空间都同构于$\mathbb{R} \to S^1$或$z \mapsto z^n$。对$n \ge 2$，群$\pi_1(\mathbb{R}P^n) = \mathbb{Z}/2$只有两个子群，所以$\mathbb{R}P^n$有两个路径连通覆盖空间：它本身和$S^n$。指数为$k$的$\pi_1(T^2) = \mathbb{Z}^2$的子群就是指数为$k$的子格，每个这样的子格给出一个环面，并有到$T^2$的$k$覆盖映射。例如，由$(2, 0)$和$(0, 3)$张成的格给出平面上的映射$(x, y) \mapsto (2 x, 3 y)$，在$\mathbb{R}^2 / \mathbb{Z}^2$上理解时，它有$6$个片（@exr:covr-torus-six）。
:::

::: check chk:covr-classification
1. 平面中的子空间$\{ (x, \sin(1/x)) : 0 < x \le 1 \} \cup (\{ 0 \} \times [-1, 1])$是半局部单连通的吗？它是局部路径连通的吗？
2. 在同构意义下，透镜空间$L(6, 1)$有多少个路径连通的覆盖空间？每个有多少个片？
3. 在@fig:covr-galois中，哪个覆盖空间位于直线与映射$z \mapsto z^2$之间？它到圆的映射又是哪一个$z \mapsto z^2$？
:::
