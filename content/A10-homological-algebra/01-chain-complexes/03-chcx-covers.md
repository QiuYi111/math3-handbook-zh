---
title: 用覆盖作追逐
---

## 没有元素的对象其元素

图解追逐沿着元素进行。阿贝尔范畴中的对象没有元素，但它有从每个对象$X$到它的态射$x\colon X \to A$。我们把这些态射当作元素使用。态射$f\colon A \to B$将$x$映射到$fx$，而$f$是单态射，当且仅当$fx = 0$蕴含$x = 0$。图解追逐的某一步会失效：如果$f\colon A \to B$是满态射，态射$x\colon X \to B$不一定具有形式$fy$（其中$y\colon X \to A$）。对于$\mathbb{Z}/4 \to \mathbb{Z}/2$和$x = 1_{\mathbb{Z}/2}$，不存在这样的$y$，因为每个同态$\mathbb{Z}/2 \to \mathbb{Z}/4$的终点都是$\{0, 2\}$。但我们可以把$X$替换成一个满射到它的对象。

::: proposition prop:chcx-covers (满射与覆盖)
阿贝尔范畴中的态射$f\colon A \to B$是满态射，当且仅当对每一个$x\colon X \to B$，存在满态射$p\colon Y \to X$和态射$y\colon Y \to A$，使得$fy = xp$。
:::

::: proof
设$f$是满射且$x\colon X \to B$。令$r = (x, -f)\colon X \oplus A \to B$，并设$(p, y)\colon Y \to X \oplus A$是$r$的核。则$xp = fy$，下面我们证明$p$是满射。设$h\colon X \to T$满足$hp = 0$。则$(h, 0)\colon X \oplus A \to T$在$r$的核上为$0$。由于$f$是满射，$r$是满射，因此$r$是其核的余核，且$(h, 0) = vr$对某个$v\colon B \to T$成立。所以$vf = 0$，且$v = 0$因为$f$是满射。所以$h = vx = 0$。

反之，取 $x = 1_B$。则 $fy = p$是满射，所以 $f$是满射。
:::

::: lean prop:chcx-covers
:::

我们称$p\colon Y \to X$为$X$的一个*覆盖*，并说$x$在$A$上*经过覆盖*后提升。@fig:chcx-cover展示了证明的方块图和例子。

::: figure fig:chcx-cover {fig=a10-chcx-cover width=0.95}
一个覆盖之后的提升。左图：$f$是满射，且$x$在覆盖$p$之后提升到$A$。右图：$\mathbb{Z}/2$的恒等映射不能沿$\mathbb{Z}/4 \to \mathbb{Z}/2$提升，但在覆盖$\mathbb{Z}/4 \to \mathbb{Z}/2$之后可以提升，提升后的映射是$\mathbb{Z}/4$的恒等映射。
:::

::: proposition prop:chcx-exact-covers (精确性与覆盖)
设$A \xrightarrow{f} B \xrightarrow{g} C$满足$gf = 0$。该序列在$B$处精确，当且仅当：对每个满足$gx = 0$的$x\colon X \to B$，都存在一个覆盖$p\colon Y \to X$和$y\colon Y \to A$，使得$fy = xp$成立。
:::

::: proof
设$j\colon K \to B$是$g$的核，并写成$f = je$，其中$e\colon A \to K$。该序列精确，当且仅当$e$是满射。满足$gx = 0$的态射$x$就是满足$x'\colon X \to K$的$jx'$，且由$j$是单射可知，$fy = xp$与$ey = x'p$表示同一件事。因此，该命题对$e$成立，见@prop:chcx-covers。
:::

::: lean prop:chcx-exact-covers
:::

追击还必须定义态射。

::: lemma lem:chcx-descent (沿覆盖下降) {lean="none: the proof is long and is left to a later pass"}
设$p\colon Y \to X$是覆盖，$y\colon Y \to T$是态射。存在$x\colon X \to T$使得$y = xp$成立，当且仅当对每个满足$pu = 0$的$u\colon U \to Y$，都有$yu = 0$。这样的$x$是唯一的。
:::

::: proof
若$y = xp$，则$yu = xpu = 0$。反之，设$u$是$p$的核。由于$p$是满射，它是$u$的余核，且$yu = 0$给出唯一的$x$。
:::

所以，包含元素的追击问题就变成了在$\mathcal{A}$中的证明，依据这些规则。

1. $A$的一个元素变成一个态射$x\colon X \to A$。和与差是$\operatorname{Hom}(X, A)$的和与差。
2. “选择一个原像”变为“经过一个覆盖后，存在一个$y$”。然后我们把此前选定的所有态射都与这个覆盖复合，并保持它们的名字不变。
3. 在覆盖之后成立的等式，在覆盖之前也成立，因为覆盖是满射。
4. “这不依赖于选择”变为@lem:chcx-descent。

两个覆盖$Y \to X$和$Y' \to X$有公共的覆盖，由@prop:chcx-covers可知，只需取$f$和$x$分别与之相等。所以，一次追击可以使用任意多个所需的覆盖。对于层，覆盖的作用相当于开覆盖：商层的截面只能在更小的开集上提升。

## 五引理

::: theorem thm:chcx-five (五引理)
设图示
$$ \begin{array}{ccccccccc} A_1 & \xrightarrow{f_1} & A_2 & \xrightarrow{f_2} & A_3 & \xrightarrow{f_3} & A_4 & \xrightarrow{f_4} & A_5 \\ \downarrow a_1 & & \downarrow a_2 & & \downarrow a_3 & & \downarrow a_4 & & \downarrow a_5 \\ B_1 & \xrightarrow{g_1} & B_2 & \xrightarrow{g_2} & B_3 & \xrightarrow{g_3} & B_4 & \xrightarrow{g_4} & B_5 \end{array} $$
在阿贝尔范畴中可交换，且各行正合。

1. 若$a_2$和$a_4$是单射，且$a_1$是满射，则$a_3$是单射。
2. 若$a_2$和$a_4$是满射，且$a_5$是单射，则$a_3$是满射。
3. 若$a_1$是满射，$a_2$和$a_4$是同构，且$a_5$是单射，则$a_3$是同构。
:::

::: proof
对第1部分，设$x\colon X \to A_3$满足$a_3 x = 0$。则$a_4 f_3 x = g_3 a_3 x = 0$，所以$f_3 x = 0$。经过一个覆盖后有$x = f_2 y$。然后$g_2 a_2 y = a_3 f_2 y = 0$，所以经过一个覆盖后有$a_2 y = g_1 z'$；再经过一个覆盖后有$z' = a_1 z$。现在$a_2 f_1 z = g_1 a_1 z = a_2 y$，所以$f_1 z = y$，且$x = f_2 f_1 z = 0$。这个等式在覆盖之前也成立。

第2部分是第1部分在$\mathcal{A}^{\mathrm{op}}$中的内容。对于第3部分，在阿贝尔范畴中，一个既是单射又是满射的态射是同构。
:::

::: lean thm:chcx-five
:::

F6 为模证明了这些引理，并通过嵌入定理（@thm:abc-freyd-mitchell）将其推广，但并未证明该定理。上述证明无需嵌入。

## 蛇引理

::: theorem thm:chcx-snake (蛇引理)
设图示
$$ \begin{array}{ccccccccc} & & A & \xrightarrow{f} & B & \xrightarrow{g} & C & \to & 0 \\ & & \downarrow a & & \downarrow b & & \downarrow c & & \\ 0 & \to & A' & \xrightarrow{f'} & B' & \xrightarrow{g'} & C' & & \end{array} $$ {#eq:chcx-snake-diagram}
在阿贝尔范畴中可交换，且各行正合。设$\kappa\colon \ker c \to C$和$\pi\colon A' \to \operatorname{coker} a$是标准态射。存在唯一的$\delta\colon \ker c \to \operatorname{coker} a$具有此性质：
$$ \text{if } p \text{ is a cover of } X \text{ and } gy = \kappa x p, \ f'w = by, \ \text{ then } \ \delta x p = \pi w $$ {#eq:chcx-snake-rule}
对所有$x\colon X \to \ker c$、$p\colon Y \to X$、$y\colon Y \to B$和$w\colon Y \to A'$。序列
$$ \ker a \to \ker b \to \ker c \xrightarrow{\ \delta\ } \operatorname{coker} a \to \operatorname{coker} b \to \operatorname{coker} c $$ {#eq:chcx-snake}
是正合的。若$f$是单射，则$\ker a \to \ker b$也是单射。若$g'$是满射，则$\operatorname{coker} b \to \operatorname{coker} c$也是满射。态射$\delta$是自然的：从一个图示到另一个图示的态射会给出两个连接态射的交换方形。
:::

::: proof
*构造。* 由@prop:chcx-covers应用于满射的$g$，存在覆盖$p\colon Y \to \ker c$和$y\colon Y \to B$，使得$gy = \kappa p$。于是$g'by = cgy = c\kappa p = 0$，所以由$by = f'w$得到唯一的$w\colon Y \to A'$。要沿$p$下降$\pi w$，设$u\colon U \to Y$满足$pu = 0$。则$gyu = 0$，所以经过一个覆盖后有$yu = fv$。于是$f'wu = bfv = f'av$，且$wu = av$，因为$f'$是单射。所以$\pi wu = 0$，而@lem:chcx-descent给出唯一的$\delta$，满足$\delta p = \pi w$。

*规则。* 设$x, p_1, y_1, w_1$如@eq:chcx-snake-rule。经过一个覆盖后，有$x p_1 = p t$，使得对某个$t$成立，因为$p$是满射。于是$g(y_1 - yt) = \kappa(xp_1 - pt) = 0$，所以经过一个覆盖后有$y_1 - yt = fv$。如前有$w_1 - wt = av$，所以$\pi w_1 = \pi wt = \delta pt = \delta x p_1$。带$x = 1$的规则确定了$\delta$。

*正合性。* 相邻两项的复合是$0$。对于带$\delta$的两个复合，这由规则推出。若$x$来自$\ker b$，取$w = 0$。而$\pi w$映到$\operatorname{coker} b$中$f'w = by$的类，这个类是$0$。现在我们使用@prop:chcx-exact-covers。

- 在$\ker b$处：设$x\colon X \to B$满足$bx = 0$和$gx = 0$。经过一个覆盖$x = fv$。然后$f'av = bfv = 0$，所以$av = 0$，且$v$通过$\ker a$分解。
- 在$\ker c$处：令$\delta x = 0$，并选择$y$和$w$，按照规则在覆盖后确定。然后$\pi w = 0$，因此在覆盖后有$w = av$。所以$b(y - fv) = f'w - f'av = 0$，且$y - fv$通过$\ker b$映射到$gy = \kappa x$。
- 在$\operatorname{coker} a$处：设$x\colon X \to \operatorname{coker} a$映到$\operatorname{coker} b$中的$0$。经过一个覆盖后有$x = \pi w$，再经过一个覆盖后有$f'w = by$。于是$cgy = g'f'w = 0$，所以对某个$z$有$gy = \kappa z$，规则给出$\delta z = \pi w = x$。
- 在$\operatorname{coker} b$处：$\mathcal{A}^{\mathrm{op}}$中的图示具有相同的形式，而在那里这就是$\ker b$的情形。

若$f$是单射，则它在$\ker a$上的限制也是单射，关于$g'$的陈述是对偶的。

*自然性。* 设$\varphi\colon \ker c \to \ker \tilde c$和$\psi\colon \operatorname{coker} a \to \operatorname{coker} \tilde a$来自一个到第二个图的态射，其连接态射为$\tilde\delta$。将构造中的$y$和$w$与这个态射复合。对$\tilde\delta$的规则结合$x = \varphi$，得到$\tilde\delta \varphi p = \psi \pi w = \psi \delta p$，因此$\tilde\delta\varphi = \psi\delta$。
:::

::: lean thm:chcx-snake
:::

规则@eq:chcx-snake-rule就是A6（@thm:exsq-snake）的配方：提升、应用$b$、拉回、取类。其中没有符号。

::: lemma lem:chcx-three-by-three (三乘三引理) {lean="none: the proof is long and is left to a later pass"}
设图示
$$ \begin{array}{ccccccccc} 0 & \to & A_1 & \xrightarrow{u_1} & A_2 & \xrightarrow{u_2} & A_3 & \to & 0 \\ & & \downarrow \alpha_1 & & \downarrow \alpha_2 & & \downarrow \alpha_3 & & \\ 0 & \to & B_1 & \xrightarrow{v_1} & B_2 & \xrightarrow{v_2} & B_3 & \to & 0 \\ & & \downarrow \gamma_1 & & \downarrow \gamma_2 & & \downarrow \gamma_3 & & \\ 0 & \to & C_1 & \xrightarrow{w_1} & C_2 & \xrightarrow{w_2} & C_3 & \to & 0 \end{array} $$
在阿贝尔范畴中可交换，且各列$0 \to A_j \to B_j \to C_j \to 0$正合。

1. 如果前两行是精确的，那么第三行也是精确的。
2. 如果后两行是精确的，那么第一行也是精确的。
3. 如果第一行和第三行精确且$v_2 v_1 = 0$，则第二行也精确。
:::

::: proof
对第1部分，将@thm:chcx-snake应用于前两行。$\alpha_j$的核是$0$，余核是$C_j$，所以@eq:chcx-snake是第三行。第2部分是对偶的。

第3部分，设$v_1 x = 0$。则$w_1\gamma_1 x = \gamma_2 v_1 x = 0$，所以$\gamma_1 x = 0$和$x = \alpha_1 s$。现在$\alpha_2 u_1 s = v_1\alpha_1 s = 0$给出$s = 0$，所以$v_1$是单射。对偶地，$v_2$是满射。在$B_2$处设$v_2 x = 0$。则$w_2 \gamma_2 x = 0$，所以经过一个覆盖$\gamma_2 x = w_1 \gamma_1 y$，其中$y$映入$B_1$。因此$\gamma_2(x - v_1 y) = 0$和$x - v_1 y = \alpha_2 s$。然后$\alpha_3 u_2 s = v_2 x - v_2 v_1 y = 0$，所以$u_2 s = 0$，并经过一个覆盖$s = u_1 t$。所以$x = v_1(y + \alpha_1 t)$。
:::

::: check chk:chcx-covers
1. 在$\mathsf{Mod}_R$中，为什么总可以把@prop:chcx-covers处的覆盖$Y$取为自由模？
2. 在构造$\delta$的过程中，哪一步使用了$f'$是单射的性质，哪一步使用了在$B$处的精确性？
3. 给出一个图示，满足$v_2v_1 \neq 0$以及@lem:chcx-three-by-three第3部分的所有其他假设。（提示：取$A_1 = 0$、$A_2 = A_3$和$C_3 = 0$。）
:::
