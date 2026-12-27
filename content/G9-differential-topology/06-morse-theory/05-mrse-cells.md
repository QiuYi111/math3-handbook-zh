---
title: 经过临界值
---

在指标为$\lambda$的临界点处，子水平流形会发生变化。就同伦而言，这一变化是一个$\lambda$维胞腔。我们先证明附着映射的同伦不影响结果，再找出这个胞腔，然后依次经过所有临界值。

## 胞腔与同伦

设$D = D^\lambda$，$\varphi \colon S^{\lambda-1} \to X$连续。如同G5中，我们用$X \cup_\varphi D$表示在空间$X$上沿$\varphi$粘上一个胞得到的新空间。我们把$D$中的点写成$su$，其中$0 \leq s \leq 1$，$u \in S^{\lambda-1}$。当$\lambda = 0$时，球面是空的，新空间是$X$再加一个点。

::: lemma lem:mrse-attach (改变附着映射和空间) {lean="none: Mathlib has no homotopy theorem for a single attached cell with these maps"}
1. 如果$\varphi_0$和$\varphi_1 \colon S^{\lambda-1} \to X$同伦，则$X \cup_{\varphi_0} D$和$X \cup_{\varphi_1} D$同伦等价。如果$\varphi_t$是从前者到后者的同伦，那么一个等价映射是映射$k$：它在$X$上由$k(x) = x$给出，在圆盘内部另有定义。
$$ k(su) = \begin{cases} 2su & \text{for } s \leq \frac12 , \\ \varphi_{2-2s}(u) & \text{for } s \geq \frac12 . \end{cases} $$ {#eq:mrse-k}
2. 如果$h \colon X \to Y$是同伦等价，则映射$H \colon X \cup_\varphi D \to Y \cup_{h\varphi} D$在$X$上为$h$，在开胞上为恒等映射，是同伦等价。
:::

::: proof
当$\lambda = 0$时，新空间是$X$和$Y$，各多一个点，两部分都成立。设$\lambda \geq 1$。下面所有映射都由$X$上和$D$上的公式给出，并且它们在$S^{\lambda-1}$上一致，因此它们在商空间上连续。这些同伦由@cor:htpy-quotient-homotopy保证连续。

*第一部分.* 设$k'$为反向映射，由同伦$\varphi_{1-t}$构造而成。映射$k'k$在$X$上是恒等映射。在圆盘上，它表现为$4su$，对应于$s \leq \frac14$。对于$\frac14 \leq s \leq \frac12$，它沿路径$t \mapsto \varphi_t(u)$从$\varphi_0(u)$到$\varphi_1(u)$运行；对于$s \geq \frac12$，它沿同一路径返回。对于$\tau \in [0, 1]$，映射$j_\tau$仅运行到路径上的时间$1 - \tau$后即返回。这是一个在$X$上为恒等的同伦。它结束时得到一个映射，该映射对$s \leq \frac14$是$4su$，对$s \geq \frac14$是$\varphi_0(u)$。具有$1 \leq \rho \leq 4$的映射$su \mapsto \min(\rho s, 1)\, u$将其连接到恒等映射。因此$k'k \simeq \operatorname{id}$，且由对称性可知$kk' \simeq \operatorname{id}$。

*第二部分，左逆。* 设$g \colon Y \to X$是$h$的同伦逆，设$h_t \colon X \to X$是从$h_0 = gh$到$h_1 = \operatorname{id}$的同伦。设$G \colon Y \cup_{h\varphi} D \to X \cup_{gh\varphi} D$在$Y$上取$g$，在开胞上取恒等映射。设$k \colon X \cup_{gh\varphi} D \to X \cup_\varphi D$为第一部分中针对同伦$h_t\varphi$（从$gh\varphi$到$\varphi$）构造的映射。则$kGH$在$X$上取$gh$，在圆盘上由@eq:mrse-k给出，其中$\varphi_t = h_t\varphi$。对$\tau \in [0, 1]$，令$q_\tau(x) = h_\tau(x)$，并令
$$ q_\tau(su) = \begin{cases} \frac{2}{1+\tau} \, su & \text{for } s \leq \frac{1+\tau}{2} , \\ h_{2-2s+\tau}\varphi(u) & \text{for } s \geq \frac{1+\tau}{2} . \end{cases} $$
当$s = \frac{1+\tau}{2}$时，两条线都给出$\varphi(u)$；当$s = 1$时，第二条线给出$h_\tau\varphi(u) = q_\tau(\varphi(u))$。因此这是一个从$q_0 = kGH$到$q_1 = \operatorname{id}$的同伦，所以$kG$是$H$的左同伦逆。

*第二部分，结束。* 已证明的结论对每个同伦等价$h$和每个$\varphi$都成立。所以它对$g$和$h\varphi$也成立：$G$有左同伦逆。设$k'$是$k$的同伦逆。由$kGH \simeq \operatorname{id}$得到$GH \simeq k'$，从而得到$G(Hk) \simeq \operatorname{id}$。所以$G$也有右同伦逆，因此是同伦等价。于是$H \simeq G'k'$，其中$G'$是$G$的同伦逆，且$H$是同伦等价。
:::

## 一个临界水平

::: theorem thm:mrse-cell (一个临界点粘上一个胞腔) {lean="none: Mathlib has no Morse functions"}
设$f$、$\xi$和$a < c < b$如@def:mrse-discs中所述，$p_1, \dots, p_m$是水平$c$上的临界点，指标为$\lambda_1, \dots, \lambda_m$。则包含映射
$$ X_a \cup D_-(p_1) \cup \dots \cup D_-(p_m) \ \subseteq \ X_b $$ {#eq:mrse-union}
是同伦等价。因此$X_b$同伦等价于在$X_a$上对每个$i$粘上一个$\lambda_i$维胞腔所得的空间，沿球面$S_-(p_i) \subseteq f^{-1}(a)$粘合。
:::

::: proof
选择$\varepsilon > 0$与$a < c - \varepsilon$和$c + \varepsilon < b$，并在点$p_i$处选取互不相交的莫尔斯坐标图，这些坐标图包含球体$|\mathbf{x}|^2 + |\mathbf{y}|^2 \leq 2\varepsilon$，且满足$\xi = (-\mathbf{x}, \mathbf{y})$。设$e_i$为第$i$个坐标图中的圆盘$\{ \mathbf{y} = \mathbf{0}, |\mathbf{x}|^2 \leq \varepsilon \}$。这是$D_-(p_i)$中具有$f \geq c - \varepsilon$的部分。我们比较四个空间：
$$ X_a \cup \bigcup D_-(p_i) , \qquad X_{c-\varepsilon} \cup \bigcup e_i , \qquad X_{c+\varepsilon} , \qquad X_b . $$
每一项都包含在下一项中，我们证明每一项的包含关系都是同伦等价。

*从第二个到第三个：另一个函数。* 设$\mu \colon [0, \infty) \to \mathbb{R}$光滑，满足$\mu(0) > \varepsilon$，对$r \geq 2\varepsilon$有$\mu(r) = 0$，并且满足$-1 < \mu' \leq 0$。在坐标图外令$F = f$，在每个坐标图内令
$$ F = f - \mu\bigl( |\mathbf{x}|^2 + 2|\mathbf{y}|^2 \bigr) = c - |\mathbf{x}|^2 + |\mathbf{y}|^2 - \mu\bigl( |\mathbf{x}|^2 + 2|\mathbf{y}|^2 \bigr) . $$
$\mu \neq 0$位于半径为$\sqrt{2\varepsilon}$的球内，因此$F$在$X$上是光滑的。它具有以下性质，参见@fig:mrse-attach。

(i) $\{ F \leq c + \varepsilon \} = X_{c+\varepsilon}$。我们有$F \leq f$。在$F \neq f$的地方有$|\mathbf{x}|^2 + 2|\mathbf{y}|^2 < 2\varepsilon$，所以$f \leq c + |\mathbf{y}|^2 < c + \varepsilon$。

(ii) $F$ 和 $f$ 有相同的临界点。作为关于 $|\mathbf{x}|^2$ 和 $|\mathbf{y}|^2$ 的函数，$F$ 的偏导数为 $-1 - \mu' < 0$ 和 $1 - 2\mu' \geq 1$。因此，$dF = \mathbf{0}$ 在图表中仅在 $\mathbf{x} = \mathbf{0}$ 和 $\mathbf{y} = \mathbf{0}$ 成立时成立。

(iii) $F^{-1}([c - \varepsilon, c + \varepsilon])$是紧集且不含临界点。由（i）和$F \leq f$可知，它是$f^{-1}([c - \varepsilon, c + \varepsilon])$的一个闭子集。函数$F$在该集合上的唯一可能临界点是$p_i$，但$F(p_i) = c - \mu(0) < c - \varepsilon$。

由(i)、(iii)和@thm:mrse-regular-interval可知，集合$\{ F \leq c - \varepsilon \}$是$X_{c+\varepsilon}$的形变收缩核。

*坐标图内的形变。* 集合$\{ F \leq c - \varepsilon \}$是以下两者的并集：$X_{c-\varepsilon}$，以及所有由第$i$个球中满足$F \leq c - \varepsilon \leq f$的点组成的闭集$B_i$。在$B_i$上令
$$ r_t(\mathbf{x}, \mathbf{y}) = \begin{cases} (\mathbf{x}, t\mathbf{y}) & \text{if } |\mathbf{x}|^2 \leq \varepsilon , \\ (\mathbf{x}, s_t\mathbf{y}) & \text{if } \varepsilon \leq |\mathbf{x}|^2 , \end{cases} \qquad s_t = t + (1 - t) \sqrt{\frac{|\mathbf{x}|^2 - \varepsilon}{|\mathbf{y}|^2}} , $$
其中$t$从$1$变化到$0$。由$f \geq c - \varepsilon$得$|\mathbf{x}|^2 - \varepsilon \leq |\mathbf{y}|^2$，所以$s_t \in [0, 1]$。当$|\mathbf{x}|^2 = \varepsilon$时，两条线一致。当$\mathbf{y} = \mathbf{0}$且$|\mathbf{x}|^2 = \varepsilon$时，令$s_t\mathbf{y} = \mathbf{0}$；这是连续的，因为$|s_t\mathbf{y}| \leq |\mathbf{y}|$。由(ii)，$F$随$|\mathbf{y}|$变小而变小，所以$r_t$始终落在$\{ F \leq c - \varepsilon \}$中。

最后，当$t = 0$时，满足$|\mathbf{x}|^2 \leq \varepsilon$的点在$e_i$中。满足$|\mathbf{x}|^2 \geq \varepsilon$的点位于水平$f = c - \varepsilon$上，因为此时$|s_0\mathbf{y}|^2 = |\mathbf{x}|^2 - \varepsilon$。属于$e_i$的点不动；属于$B_i$且满足$f = c - \varepsilon$的点也不动，因为此时$s_t = 1$或$\mathbf{y} = \mathbf{0}$。因此$r_t$与$X_{c-\varepsilon}$上的恒等映射在两者都有定义的地方一致。两者合起来说明，$X_{c-\varepsilon} \cup \bigcup e_i$是$\{ F \leq c - \varepsilon \}$的形变收缩核，从而是$X_{c+\varepsilon}$的形变收缩核。

*从第三个到第四个。* 由@thm:mrse-regular-interval可知，$X_{c+\varepsilon}$是$X_b$的形变收缩核。

从第一个空间到第二个空间。设$\iota \colon X_a \to X_{c-\varepsilon}$为包含映射，由@thm:mrse-regular-interval可知它是同伦等价。设$j_i \colon S^{\lambda_i-1} \to X_a$为嵌入映射，来自@prop:mrse-discs，像为$S_-(p_i)$。逐个使用@lem:mrse-attach添加胞腔。由第2部分可知，$\iota$可以延拓为两个空间之间的同伦等价：一个是$X_a$附加了由$j_i$给出的附着映射的胞腔，另一个是$X_{c-\varepsilon}$附加了由$\iota j_i$给出的附着映射的胞腔。环形区域$D_-(p_i) \cap X_{c-\varepsilon}$给出了$X_{c-\varepsilon}$中的一个同伦，它把$\iota j_i$变为$e_i$的边界映射。因此，由该引理的第1部分可得到到$X_{c-\varepsilon} \cup \bigcup e_i$的同伦等价。由@eq:mrse-k可知，它把第$i$个胞腔的内半部分映到$e_i$，把外半部分映到环形区域。因此，该复合映射在每个胞腔上都是同胚$D^{\lambda_i} \to D_-(p_i)$，在$X_a$上都是包含映射。所以这个复合映射就是第一个空间到第二个空间的包含映射。第一个空间是$X_a$附加由$j_i$给出的附着映射的胞腔，因为$X_a$是闭的，且圆盘是紧致的。
:::

::: figure fig:mrse-attach {fig=g9-mrse-attach width=0.9}
@thm:mrse-cell在鞍点处的证明。(a) 集合$X_{c-\varepsilon}$和集合$\{ F \leq c - \varepsilon \}$，后者在两块之间添加了一条带状区域。它们合起来是$X_{c+\varepsilon}$的形变收缩核。(b) 这条带状区域沿竖直的线段收缩到$X_{c-\varepsilon}$和线段$e$。
:::

函数$f$本身不行。集合$X_{c+\varepsilon}$在远离$p$的地方也很大，而在那里，流必须把它降下来，降到$X_{c-\varepsilon}$。函数$F$同时做到了这两件事，因为它的临界值已经低于$c - \varepsilon$。

## 所有临界水平

::: theorem thm:mrse-cw (每个临界点对应一个胞腔) {lean="none: Mathlib has no Morse functions"}
设$M$为无边界的流形，设$f \colon M \to \mathbb{R}$为适当Morse函数，它有下界，并且只有有限个临界点。那么$M$同伦等价于一个有限CW复形，对每个$\lambda$，该复形中恰好有$c_\lambda$个维数为$\lambda$的胞腔，其中$c_\lambda$是指标为$\lambda$的临界点的个数。若$a$是正则值，则同样的结论对$M_a$成立，$M_a$中的临界点也同样适用。

特别地，每个闭流形都具有一个有限CW复形的同伦型，并且它的每个临界点对应一个胞腔，这里的临界点可以是它上面任意莫尔斯函数的临界点。
:::

::: proof
设$v_1 < \dots < v_m$为临界值。选取正则值$a_0 < v_1 < a_1 < v_2 < \dots < v_m < a_m$，其中$a_0$小于$f$的所有取值。集合$f^{-1}([a, b])$是紧致的，因为$f$是适当的。我们用归纳法证明，存在从到有限CW复形$K_j$的同伦等价$h \colon M_{a_j} \to K_j$，并且其胞腔个数正确。对于$j = 0$，两个空间都是空集。

由@thm:mrse-cell可知，$M_{a_{j+1}}$同伦等价于$M_{a_j}$附加了维数为$\lambda_i$的胞腔，其附着映射为$j_i$。由@lem:mrse-attach的第2部分可知，它同伦等价于$K_j$附加了附着映射为$h j_i \colon S^{\lambda_i-1} \to K_j$的胞腔。根据胞腔逼近定理（@thm:cell-approximation），$h j_i$同伦于一个映入$K_j$的$\lambda_i - 1$维骨架的映射。根据该引理的第1部分，我们可以改用这个映射。于是新空间$K_{j+1}$是一个CW复形：新胞腔的边界位于维数更低的胞腔中。

现在设$v_m < a \leq b$。那么$M_a$是$M_b$的形变收缩核，所以每个正则值$a > v_m$都有$K_m$。在两个临界值之间作同样的论证，即可证明关于$M_a$的结论。还需比较$M_a$与$M$，其中$a > v_m$。若$M$是紧致的，取$a$大于$f$的最大值。一般地，在开集$\{ f > v_m \}$上，令$\eta = \xi/(\xi f)$。沿着一条从水平集$a$上的点出发的$\eta$曲线，$f$以速度$1$增长。如果这条曲线在有限时间$T$后终止，它就会位于紧集$f^{-1}([a, a + T])$中，这与@prop:vff-escape矛盾。因此这条曲线对所有时间都存在；并且如同@eq:mrse-phi，我们得到一个从$f^{-1}(a) \times [a, \infty)$到$\{ f \geq a \}$的微分同胚，在这个微分同胚下，$f$是第二个坐标。因此，$M_a$是$M$的形变收缩核。
:::

这个复形不需要三角剖分，它的胞腔个数等于临界点的个数，而临界点的个数可以很少。环面的一个三角剖分至少有$42$个单形，而下面的复形有$4$个胞腔。

::: example ex:mrse-torus-cells (环的细胞)
对于直立的环，这个复形从一个点开始。两个指标为$1$的点各粘上一条线段。每条线段的两端都落在同一个连通空间中，因此我们得到一个由两个圆组成的花束。最后的胞腔是一个圆盘，它的边界沿着某个环路附着在这个花束上。环面的同调表明，这个环路在$H_1$中是$0$。该定理并没有说明它是哪一个环路；要找出它，我们必须沿最大值$S_-(p)$向下追踪到更低的水平。
:::

::: pitfall pit:mrse-homotopy (同伦等价)
$M$同伦等价于复形$K$，但并不与它同胚。函数$|\mathbf{x}|^2$在$\mathbb{R}^n$上有一个临界点，且$K$是一个点。即使对于闭流形$M$，当维数相同时，胞腔的个数也不能决定$M$。环面和克莱因瓶都有一个莫尔斯函数，它的临界点个数为$1, 2, 1$。
:::

关于无穷多个临界点的说明：一个从下方有界的适当Morse函数，在每个$M_a$中只有有限个临界点。该定理给出越来越大的复形$K_j$，它们的并是一个CW复形，与$M$同伦等价[@milnor1963, 第3节]。我们不使用这一结论。

对于带边界$\partial X = V \sqcup V'$的流形上的函数$f$，记作@cor:mrse-cobordism，也有类似的形式。归纳从$V \times [0, a]$开始，而不是从空集开始。因此$X$同伦等价于$V$，它的每个临界点都对应粘上的一个胞腔。

::: check chk:mrse-cells
1. 一个闭连通曲面上的莫尔斯函数恰好有一个指标为$0$的临界点、三个指标为$1$的临界点和 一个指标为$2$的临界点。当$a$大于所有指标为$1$的点的值、且小于最大值时，$M_a$的同伦型是什么空间？
2. 在@thm:mrse-cell的证明中，哪里用到了$\mu(0) > \varepsilon$，哪里用到了$\mu' > -1$？
3. 对于$f = x^2$，在$\mathbb{R}$和$c = 0$的情形，证明中的四个空间是什么？
:::
