---
title: 单连通区域
---

第三章用同伦定义单连通区域：每一条闭曲线都可以收缩为一点（@def:cint-simply-connected）。其他教材中还出现了其他条件：环绕数、原函数、对数。映射定理把这些推出关系连成一个圈，表明所有这些条件等价。

::: theorem thm:rmt-simply-connected (单连通区域) {lean="none: rests on thm:rmt-riemann-mapping"}
对于一个区域$U \subseteq \mathbb{C}$，下列条件等价。

1. $U$是单连通的：$U$中的每一条闭合曲线在$U$中都是零同伦的。
2. 对$U$中的每一条闭合分段光滑曲线$\gamma$和每一个$b \notin U$，都有$n(\gamma, b) = 0$。
3. 在$U$上的每一个全纯函数在$U$上都有原函数。
4. 在$U$上没有零点的全纯函数具有全纯对数。
5. 在$U$上没有零点的全纯函数具有全纯平方根。
6. $U = \mathbb{C}$，或$U$与$\mathbb{D}$共形等价。
7. $U$与$\mathbb{D}$是同胚的。
:::

::: proof
1 推出 2。对$b \notin U$，函数$\frac{1}{z - b}$在$U$上全纯。由单连通区域的柯西定理（@thm:cint-simply-connected），它沿$\gamma$的积分为$0$，所以$n(\gamma, b) = 0$。

2 推出 3。设$f$在$U$上全纯，$\gamma$是$U$中的闭合分段光滑曲线。由 2，闭链$\gamma$满足@thm:cif-general-formula的条件，所以$\oint_\gamma f \, dz = 0$。由@thm:cint-primitive-exists，$f$有原函数。

3 推出 4。设$f$无零点。则$f'/f$全纯，因此有原函数$L$。函数$f e^{-L}$的导数为$(f' - f L') e^{-L} = 0$，所以在区域$U$上它是常数$C \ne 0$。取$c$使$e^c = C$成立。则$e^{L + c} = f$。

4 推出 5。如果 $e^{L} = f$，那么 $h = e^{L/2}$满足 $h^2 = f$。

5 推出 6。假设$U \ne \mathbb{C}$。@sec:rmt-proof中黎曼映射定理的证明只在取无零点函数的平方根时用到单连通性，而 5 正好提供这样的平方根。所以$U$与$\mathbb{D}$共形等价。

6 推出 7。共形映射是同胚，而$z \mapsto \frac{z}{1 + |z|}$是$\mathbb{C}$到$\mathbb{D}$的同胚。

7 推出 1。设$\Phi \colon U \to \mathbb{D}$是同胚，$\gamma$是$U$中的闭曲线。凸集$\mathbb{D}$中的曲线$\Phi \circ \gamma$可经$H(s, t) = (1 - t) \, \Phi(\gamma(s))$零同伦。那么$\Phi^{-1} \circ H$是$U$中从$\gamma$到$\Phi^{-1}(0)$处常值曲线的同伦，如@def:cint-homotopy中的定义。
:::

这个定理有一个令人惊讶的特点：分析条件 3、4、5 蕴含拓扑条件 1 和 7。证明经过映射定理，因此也经过蒙特尔定理。也有只在拓扑范围内进行的证明，但它们更长。

条件 2 给出一个实用的判据：只要区域有一条闭曲线绕过区域外的某一点，它就不是单连通的。圆环$\{ 1 < |z| < 2 \}$就不满足：圆$|z| = 3/2$绕$0$转一圈。因此圆环与圆盘不共形等价，再由条件 5，函数$z$在圆环上没有平方根。

::: example ex:rmt-complement (连通集的补集)
设$E \subseteq \mathbb{C}$闭合且连通，$E$无界，$U = \mathbb{C} \setminus E$连通。则$U$单连通。确实，设$\gamma$为位于$U$中的闭合曲线且$b \in E$。索引$n(\gamma, \cdot)$在连通集$E$上恒定，该集合位于曲线$\gamma$（@thm:cint-index-integer）的补集中。由于$E$无界，它与该补集的无界连通分支相交，其中索引为$0$。所以$n(\gamma, b) = 0$，条件2成立。这涵盖了割平面$\mathbb{C} \setminus (-\infty, 0]$以及平面去掉任意射线或任意无环的无界曲线的情形。
:::

::: check chk:rmt-simply-connected
下列哪些区域是单连通的：(a) $\mathbb{C} \setminus [0, 1]$；(b) $\mathbb{C} \setminus [0, \infty)$；(c) $\mathbb{D} \setminus [0, 1)$；(d) $\mathbb{D} \setminus \{ 0 \}$？
:::

