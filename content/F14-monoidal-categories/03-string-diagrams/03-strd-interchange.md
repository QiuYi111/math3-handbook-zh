---
title: 交换移动
---

两层何时可以交换？“方框不相接”这种说法在方框没有弦时并不精确，正如我们在@eq:strd-three-orders中所见。所以我们来看词语。

设$(u, f, y)$和$(x, g, w)$为两个相邻的层，它们之间的词是$u \, t(f) \, y = x \, s(g) \, w$。如果部分$s(g)$位于$y$内部，那么$g$就位于$f$右侧，并且不使用$f$形成的任何弦。在这种情况下，$y = v \, s(g) \, w$与$x = u \, t(f) \, v$构成一个词$v$。

::: definition def:strd-interchange (交换移动)
设$f$和$g$为盒子，设$u, v, w \in S^*$。**交换移动**替换两个相邻的层
$$ \bigl( u, f, v \, s(g) \, w \bigr) , \ \bigl( u \, t(f) \, v, g, w \bigr) \qquad \text{by} \qquad \bigl( u \, s(f) \, v, g, w \bigr) , \ \bigl( u, f, v \, t(g) \, w \bigr) $$ {#eq:strd-move}
或者用第一对替换第二对。其他各层保持不变。两个图示$d, e \colon p \to q$称为*等价*（记作$d \sim e$），如果存在有限步的移动序列把$d$变为$e$。
:::

两对都从$u \, s(f) \, v \, s(g) \, w$得到$u \, t(f) \, v \, t(g) \, w$，所以一次移动又得到一个图示，其源、目标与层数均不变。在两对中$f$都位于$g$左侧，并且在第一对中它位置更高。

::: example ex:strd-cup (下方没有弦的方框)
取$f \colon a \to ()$和$g \colon () \to b$，以及由层$((), f, ())$、$((), g, ())$构成的图示$a \to b$。两层之间的词为空。这一对属于@eq:strd-move中的第一种形式，取$u = v = w = ()$。该移动得到$(a, g, ())$、$((), f, b)$，其中$g$位于弦$a$的右侧。

同一对也属于第二种形式，左框为$g$，右框为$f$。这次移动得到$((), g, a)$、$(b, f, ())$，其中$g$位于$a$的左侧。没有其他可能的移动，所以这一类有三个图示。它们就是@eq:strd-three-orders的三个公式。
:::

## 两个图示的交换

并列放置的整个图示也可以互相交换。

::: lemma lem:strd-exchange (交换引理)
设$d \colon p \to p'$和$e \colon q \to q'$为图示。则
$$ (p' \cdot e) \circ (d \cdot q) \ \sim \ (d \cdot q') \circ (p \cdot e) . $$
:::

::: proof
设$d$的层为$l_1, \dots, l_m$，各边界上的词依次为$p = p_0, p_1, \dots, p_m = p'$。设$e$的层为$k_1, \dots, k_n$，各边界上的词依次为$q = q_0, \dots, q_n = q'$。

*每边各一层。* 设$m = n = 1$，其中$l_1 = (u, f, v')$、$k_1 = (v'', g, w)$。左侧的层是$(u, f, v' \, v'' \, s(g) \, w)$和$(u \, t(f) \, v' \, v'', g, w)$。这是@eq:strd-move的第一对，其中$v = v' \, v''$，第二对在右侧。因此一次移动就够了，即使某些词为空也一样。

*一般情形。* 把词$p_i \, q_j$放在点$(i, j)$处，其中$0 \le i \le m$、$0 \le j \le n$，如@fig:strd-tensor所示。层$l_i \cdot q_j$从$(i - 1, j)$到$(i, j)$，层$p_i \cdot k_j$从$(i, j - 1)$到$(i, j)$。因此，从$(0, 0)$到$(m, n)$的每条沿这些步骤的路径都是一个图示$p \, q \to p' \, q'$。由第一种情形，绕一个小方块的两条路径只差一次移动。命题的左侧是先走$m$步的$d$的那条路径，右侧是先走$n$步的$e$的那条路径。我们逐个经过$mn$个方块，从一条路径走到另一条。若$m = 0$或$n = 0$，则两边是同一个列表。
:::

::: figure fig:strd-tensor {fig=f14-strd-tensor width=0.95}
带有三层图示$d$和二层图示$e$的交换引理。每个点是一个词，每条箭头是一层。上方路径先作用$d$，下方路径先作用$e$。六个方块各对应一次交换移动。
:::

## 图的范畴

层的列表不构成单子范畴，因为把$d$和$e$并排放置时需要顺序。模去这一移动之后，它们才构成。

设$\mathcal{D}(\Sigma)$的对象是$S$上的词，态射是$\sim$下图示的等价类。对于图示$d \colon p \to p'$和$e \colon q \to q'$，我们定义
$$ p \otimes q = p \, q , \qquad d \otimes e = (p' \cdot e) \circ (d \cdot q) . $$ {#eq:strd-tensor}
所以$d$的层在前，然后是$e$的层。单位元是空词$()$。我们也用$f$表示只有单层$((), f, ())$的图示$s(f) \to t(f)$。

关于普遍性质，设$\mathcal{C}$为严格单子范畴。$\Sigma$在$\mathcal{C}$中的一个*赋值*$X$是指：对每个字母$a$给出一个对象$X_a$，对每个方框$f$给出一个态射$X_f \colon s(f)(X) \to t(f)(X)$。这里对每个词$p = a_1 \cdots a_n$有$p(X) = X_{a_1} \otimes \dots \otimes X_{a_n}$，并且$()(X) = I$。

::: theorem thm:strd-free (图示构成自由严格单子范畴)
设$\Sigma$为一个单子签名。

1. 以@eq:strd-tensor为条件，$\mathcal{D}(\Sigma)$是一个严格单子范畴。
2. 设$\mathcal{C}$是一个严格单子范畴，设$X$是将$\Sigma$分配到$\mathcal{C}$的映射。则存在唯一的严格单子函子$\mathcal{D}(\Sigma) \to \mathcal{C}$，它将每个字母$a$映射为$X_a$，并将每个框$f$映射为$X_f$。
:::

::: proof
我们验证所有运算都与该移动相容，然后验证公理。对于普遍性质，我们为每一层指定一个值，并使用$\mathcal{C}$中的交换律。

*运算定义在等价类上。* 在$d$或$e$内的移动也是在$e \circ d$内的移动。运算$x \cdot (-) \cdot y$把词$u, v, w$的@eq:strd-move中的两对送到词$x \, u, v, w \, y$的两对。所以它与$\sim$相容，对$\otimes$也是如此。

*范畴与函子。* 复合是列表的连接，所以具有结合性，而各列表$1_p$是恒等态射。乘积$1_p \otimes 1_q$没有层，所以它是$1_{pq}$。设$d \colon p \to p'$、$d' \colon p' \to p''$、$e \colon q \to q'$和$e' \colon q' \to q''$。则
$$ (d' \otimes e') \circ (d \otimes e) = (p'' \cdot e') \circ (d' \cdot q') \circ (p' \cdot e) \circ (d \cdot q) \sim (p'' \cdot e') \circ (p'' \cdot e) \circ (d' \cdot q) \circ (d \cdot q) , $$
由@lem:strd-exchange对$d'$和$e$成立。最后的图示是$(p'' \cdot (e' \circ e)) \circ ((d' \circ d) \cdot q) = (d' \circ d) \otimes (e' \circ e)$。所以$\otimes$是函子。

*严格性。* 在词$(p \, q) \, r = p \, (q \, r)$和$() \, p = p = p \, ()$上。设$h \colon r \to r'$为第三个图示。则$(d \otimes e) \otimes h$和$d \otimes (e \otimes h)$都是列表$(p' \, q' \cdot h) \circ (p' \cdot e \cdot r) \circ (d \cdot q \, r)$，并且作为列表有$1_{()} \otimes d = d = d \otimes 1_{()}$。所以恒等映射在$\alpha$、$\lambda$和$\rho$处是自然映射，五边形和三角形交换。这就证明了第1部分。

*存在性。* 把词$p$送到$p(X)$，把层$(u, f, v)$送到态射$1_{u(X)} \otimes X_f \otimes 1_{v(X)}$，把图示送到其各层值的复合，把$1_p$送到恒等态射。记$1_u$为$1_{u(X)}$。由$\mathcal{C}$中的交换律，@eq:strd-move中的两对取值相同。
$$ 1_u \otimes X_f \otimes 1_v \otimes X_g \otimes 1_w . $$ {#eq:strd-both}
这一规律对所有对象成立，所以包括源或目标为$I$的情形。因此等价的图示有相同的值，我们得到一个函子$D \colon \mathcal{D}(\Sigma) \to \mathcal{C}$。按定义有$D(p \otimes q) = D(p) \otimes D(q)$。因为$1_x \otimes (-) \otimes 1_y$是函子，所以$D(x \cdot d \cdot y) = 1_x \otimes D(d) \otimes 1_y$。于是
$$ D(d \otimes e) = \bigl( 1_{p'} \otimes D(e) \bigr) \circ \bigl( D(d) \otimes 1_q \bigr) = D(d) \otimes D(e) , $$
且$D$是严格单子的。

*唯一性。* 严格单子函子$D$满足$D(()) = I$和$D(p \otimes q) = D(p) \otimes D(q)$，所以对象$X_a$决定了它在词上的作用。由@eq:strd-tensor可知，层$(u, f, v)$是$\mathcal{D}(\Sigma)$中的态射$1_u \otimes f \otimes 1_v$。所以它的值必须是$1_u \otimes X_f \otimes 1_v$。每个图示都是若干层的复合，所以$D$在所有态射上都被确定。
:::

我们把图示的值$D(d)$记作$d(X)$，记号同第2章的$v(X)$。

这个定理正是选择这一移动的原因。若交换更少，例如不包括中间词为空的那些交换$v$，乘积$\otimes$就不是函子。若交换更多，则会有某个赋值对同一个等价类给出两个值。

::: check chk:strd-interchange
1. 取$f \colon a \to a$和$g \colon b \to b$。写出两个图示$a \, b \to a \, b$，其中每个方框各出现一次，并给出它们之间移动的词$u, v, w$。
2. @ex:strd-cup中的层$((), g, a)$和$(b, f, ())$能以两种方式交换吗？
3. $(p' \cdot e) \circ (d \cdot q)$的层是$d$的4层和$e$的5层。@lem:strd-exchange的证明用了几次移动？
:::
