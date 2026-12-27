---
title: 图的价值
---

在向量空间范畴中，乘积不是严格的。那么图示@fig:strd-value的值是什么，其中$g \colon () \to b$位于$f \colon a \, b \to c$上方，并且有一条弦$c$在右侧？第一步必须在$A \otimes C$中生成一个单位元，而这有两种方式。

::: figure fig:strd-value {fig=f14-strd-value width=0.95}
一张图和两种加括号方式。左：一个上方没有弦的方框$g$，方框$f$，以及一条弦$c$。右：这张图的两种复合。左路径把单位元放在$A$旁边，右路径把单位元放在$C$旁边。没有$X_f$或$X_g$的箭头是形式同构，所以两条路径给出相同的态射。
:::

设$\mathcal{C}$为单子范畴。本节中，$r(p)$是词$p$的标准形，所有括号都在右侧（@def:mlch-word）。对于对象$X_a$和带括号的词$v$，对象$v(X)$是各$X_a$连同$v$中的括号和单位元所得的乘积。此时，$\Sigma$在$\mathcal{C}$中的一个*赋值*$X$为每个字母指定一个对象$X_a$，为每个方框$f$指定一个态射$X_f \colon r(s(f))(X) \to r(t(f))(X)$。对$f \colon a \, b \to c$，它是$X_a \otimes X_b \to X_c$；对$g \colon () \to b$，它是$I \to X_b$。

一个层 $(u, f, v)$ 的*括号形式*是用 $S$ 的字母和一个新字母 $\bullet$ 构成的括号词 $z$，其普通词为 $u \bullet v$。对于一个括号词 $y$，令 $z[y]$ 为 $z$ 中将 $\bullet$ 替换为 $y$ 的结果。这种形式的*步*是形如 $z[X_f] \colon z[r(s(f))](X) \to z[r(t(f))](X)$ 的形变，它在 $\bullet$ 的位置上为 $X_f$，其余位置均为恒等变换。$z = (a \otimes \bullet) \otimes c$ 的步是 $(1 \otimes X_f) \otimes 1$。

::: definition def:strd-bracketed (括号复合函数)
设$d \colon p \to q$为一个具有层次$l_1, \dots, l_n$的图，设$v$和$w$为带括号的词，其普通词分别为$p$和$q$。从$v$到$w$的$d$的带括号复合是一个形如$v(X) \to w(X)$的态射。
$$ c_n \circ z_n[X_{f_n}] \circ c_{n-1} \circ \dots \circ c_1 \circ z_1[X_{f_1}] \circ c_0 , $$
其中$z_i$是层$l_i$的括号形式，每个$c_i$是前后文字之间的形式同构。对于$n = 0$而言，它是形式同构$c_0$。
:::

这样的复合确实存在：取任意形式$z_i$，以及从@thm:mlch-coherence出发的形式同构$c_i$。

::: theorem thm:strd-value (一个图有一个数值)
设$X$是单子范畴$\mathcal{C}$中$\Sigma$的赋值。设$d \colon p \to q$是一个图，设$v$和$w$是带括号的词，分别具有$\bar v = p$和$\bar w = q$。

1. 所有由$d$从$v$到$w$构成的括号复合都相等。我们称这种态射为 *值* $d_{v, w}(X) \colon v(X) \to w(X)$。
2. 如果 $d \sim d'$，那么 $d_{v, w}(X) = d'_{v, w}(X)$。
3. 对于$e \colon q \to q'$和$h \colon x \to y$，以及分别以$q'$、$x$和$y$为普通词的带括号词$w'$、$v_1$、$w_1$，
$$ (e \circ d)_{v, w'}(X) = e_{w, w'}(X) \circ d_{v, w}(X) , \qquad (d \otimes h)_{v \otimes v_1, \, w \otimes w_1}(X) = d_{v, w}(X) \otimes h_{v_1, w_1}(X) . $$
:::

::: proof
我们从对象$X_a$构建一个严格的单子范畴。@thm:strd-free在$d$处赋予其一个值，我们将每个括号内的复合结构与其进行比较。

一个严格范畴。设$\mathcal{C}_X$的对象为$p \in S^*$。$\mathcal{C}_X$中的态射$p \to q$是$\mathcal{C}$的态射$r(p)(X) \to r(q)(X)$，其合成运算为$\mathcal{C}$的合成。设$c_{p, q} \colon r(p) \otimes r(q) \to r(p \, q)$为形式同构，由@thm:mlch-coherence唯一确定。我们亦将其记为其在$\mathcal{C}$中的值。定义$p \otimes q = p \, q$，且对$\mathcal{C}_X$中的$h \colon p \to p'$与$k \colon q \to q'$，
$$ h \mathbin{\underline{\otimes}} k = c_{p', q'} \circ (h \otimes k) \circ c_{p, q}^{-1} . $$
该函子性由$\mathcal{C}$的交换律保证，因为在一个复合的中间有$c_{p', q'}^{-1} \circ c_{p', q'} = 1$。它严格满足结合律：对第三个态射$l$，两种乘积分别是$(h \otimes k) \otimes l$和$h \otimes (k \otimes l)$，且每个都是在两个形式同构之间进行的。由$\alpha$的自然性，这两个结果只差结合子，而相同词之间的形式同构由@thm:mlch-coherence知相等。同理，由$\rho$的自然性可得$h \mathbin{\underline{\otimes}} 1_{()} = h$，因为$c_{p, ()} = \rho$；由$\lambda$的自然性可得$1_{()} \mathbin{\underline{\otimes}} h = h$。所以$\mathcal{C}_X$是严格单态范畴。

*严格值。*$a$作为$\mathcal{C}_X$的对象，以及$X_f \colon s(f) \to t(f)$作为$\mathcal{C}_X$的态射，构成$\Sigma$在$\mathcal{C}_X$中的一个赋值。由@thm:strd-free，存在一个严格单态函子$D \colon \mathcal{D}(\Sigma) \to \mathcal{C}_X$，满足$D(p) = p$和$D(f) = X_f$。态射$D(d) \colon r(p)(X) \to r(q)(X)$只依赖于$d$的类。对一个层，有$D(u, f, v) = 1_u \mathbin{\underline{\otimes}} X_f \mathbin{\underline{\otimes}} 1_v$。按定义，它是在词$r(u) \otimes (\bullet \otimes r(v))$上的$1 \otimes (X_f \otimes 1)$，位于两个形式同构之间。

*单层比较。* 设$z$是$(u, f, v)$的括号形式。字母$S \cup \{\bullet\}$上的词$z$和$r(u) \otimes (\bullet \otimes r(v))$有相同的普通词$u \bullet v$。因此二者之间存在形式同构，并且它关于$\bullet$位置上的对象是自然的（@cor:mlch-diagrams）。关于态射$X_f$的自然性说明：$z[X_f]$是两个形式同构之间的$1 \otimes (X_f \otimes 1)$。把词$r(s(f))$或$r(t(f))$放在$\bullet$的位置上，形式同构仍是形式同构。因此有$z[X_f] = k' \circ D(u, f, v) \circ k$，其中$k$和$k'$是形式同构。

*结论。* 对每一层，将其插入@def:strd-bracketed的复合中。在相邻的两个态射$D(l_i)$和$D(l_{i+1})$之间，是形式同构的复合，从$r(p_i)$到$r(p_i)$，其中$p_i$是两层之间的词。由@thm:mlch-coherence，它是恒等。剩下的是
$$ c' \circ D(l_n) \circ \dots \circ D(l_1) \circ c = c' \circ D(d) \circ c , $$ {#eq:strd-value-formula}
其中$c \colon v \to r(p)$和$c' \colon r(q) \to w$是形式同构。它们同样唯一。所以@eq:strd-value-formula的右边只依赖于$v$、$w$以及$d$的类。这就证明了第1部分和第2部分。

第三部分中，由$d$从$v$到$w$构成的括号复合，再接上一个从$w$到$w'$的$e$，是$e \circ d$之一。映射$d_{v, w}(X) \otimes h_{v_1, w_1}(X)$是$(1 \otimes h_{v_1, w_1}(X)) \circ (d_{v, w}(X) \otimes 1)$。如果我们写出两个因子，每一步都会在右边多一个因子$v_1$，或在左边多一个因子$w$。因此，这是一次$d \otimes h$的括号复合。
:::

单位通过词语进入。如果一个盒子具有空源，则$r(s(f)) = I$，且与$\lambda^{-1}$或$\rho^{-1}$之间存在形式同构，从而产生这个单位。

::: example ex:strd-three-values (三类中的一个类别)
让$f \colon a \to ()$位于$g \colon () \to b$之上，如@ex:strd-cup所示。其值为$X_g \circ X_f \colon X_a \to I \to X_b$。

1. 在$(\mathsf{Vect}_K, \otimes, K)$中，盒子$f$是线性形式，$g$是向量$y = X_g(1)$。其值为$x \mapsto X_f(x) \, y$，是一个秩至多为1的线性映射。
2. 在$(\mathsf{Set}, \times, 1)$中有一个映射$X_a \to 1$，而$g$是$X_b$中的一个元素$y$。其值是常数映射$y$。
3. 在带不交并的$\mathsf{Set}$中，单位是$\emptyset$（@ex:mnct-union）。存在映射$X_a \to \emptyset$当且仅当$X_a = \emptyset$，此时其值为空映射。
:::

## 正确性与完备性

两个图称为平行的，当且仅当它们有相同的源点和相同的终点。

::: corollary cor:strd-sound (图片之间的等式为真)
设$X$是单态范畴$\mathcal{C}$中$\Sigma$的一个赋值。设$R$是一组平行图对$(d_i, e_i)$，它们在$X$下有相同的值。假设从图$d$经过有限步得到图$d'$，每一步要么是交换，要么把相邻的层$x \cdot d_i \cdot y$替换为$x \cdot e_i \cdot y$，或反向替换。那么对源图和目标图的所有带括号词$v$和$w$，都有$d_{v, w}(X) = d'_{v, w}(X)$。
:::

::: proof
由@eq:strd-value-formula，只需在@thm:strd-value的证明中的严格函子$D$上证明$D(d) = D(d')$。一次移动不改变$D(d)$。由假设$D(d_i) = D(e_i)$，得$D(x \cdot d_i \cdot y) = 1_x \mathbin{\underline{\otimes}} D(d_i) \mathbin{\underline{\otimes}} 1_y = D(x \cdot e_i \cdot y)$。上下的层在两边给出相同的因子。
:::

::: corollary cor:strd-complete (这个操作找出所有一般方程。)
设$d$和$e$是关于$\Sigma$的平行图。若在每个严格单态范畴中，对$\Sigma$的每个赋值它们都有相同的值，则$d \sim e$。
:::

::: proof
由@thm:strd-free，范畴$\mathcal{D}(\Sigma)$是严格的。在其中取赋值$X_a = a$和$X_f = f$。$\mathcal{D}(\Sigma)$的恒等函子是严格单态的，把$a$送到$X_a$，把$f$送到$X_f$。由@thm:strd-free中的唯一性，它给出这些值，所以$d$的值是$d$的类。值相等意味着类相等，这就是$d \sim e$。
:::

在这里，一个范畴可能不够。在带$\times$的$\mathsf{Set}$中，任意两个盒子$a \to ()$都有相同的值，但两个不同的盒子不等价。

::: check chk:strd-value
1. 为这幅图写一个带括号复合：$i \colon () \to a$在一条弦$a$的右侧，后面接着$m \colon a \, a \to a$。它包含哪个单位映射？
2. 设 $f \colon a \to a$。是否存在一种赋值，使得 $f \circ f$ 和 $f$ 的值相同？是否能推出 $f \circ f \sim f$？
3. 为什么@cor:strd-complete的假设中只需要单态张量范畴？
:::
