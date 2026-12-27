---
title: 范畴的范畴
---

函子可以复合，每个范畴都有一个恒等函子。因此，范畴本身又成为一个范畴的对象。本节还讨论二元函子，例如$\operatorname{Hom}$，它在一个变量上是反变的，在另一个变量上是协变的。

## 猫

**小范畴的范畴** $\mathsf{Cat}$ 以小范畴为对象，以它们之间的函子为态射。函子的复合就是@sec:fnt-functors的复合，$\mathcal{C}$的恒等态射是恒等函子$1_{\mathcal{C}}$。复合满足结合律，因为$H(G(F(f)))$不依赖于如何加括号。范畴必须是小范畴，$\mathsf{Cat}$才是局部小的：两个小范畴之间的函子构成一个集合。

$\mathsf{Cat}$是大范畴，因此它不是自身的对象。其中，同构是一个函子$F$，它有一个函子$G$作为逆，使得$G \circ F$和$F \circ G$都是恒等函子。属于@prop:fnt-mat-vect的函子$\mathrm{Mat}_K \to \mathsf{Vect}_K$即使在限制到有限维空间时，也不是范畴的同构。第 3 章将方程$G \circ F = 1$和$F \circ G = 1$替换为自然同构。

第 1 章的一些构造是$\mathsf{Cat}$上的函子。取反范畴给出一个函子$\mathsf{Cat} \to \mathsf{Cat}$，因为函子$F \colon \mathcal{C} \to \mathcal{D}$也是函子$\mathcal{C}^{\mathrm{op}} \to \mathcal{D}^{\mathrm{op}}$。映射$\mathcal{C} \mapsto \operatorname{ob} \mathcal{C}$是一个遗忘函子$\mathsf{Cat} \to \mathsf{Set}$。映射$M \mapsto \mathsf{B}M$是一个函子$\mathsf{Mon} \to \mathsf{Cat}$，并且由@ex:fnt-functors的第 4 部分可知，它是满且忠实的。

## 二元函子

二元函子是从乘积范畴出发的一个函子$F \colon \mathcal{C} \times \mathcal{D} \to \mathcal{E}$。它把一对态射$(f, g)$送到$F(f, g)$。固定一个变量就得到另一个变量的函子：$F(X, -) \colon \mathcal{D} \to \mathcal{E}$把$g$送到$F(1_X, g)$。主要的例子是$\operatorname{Hom}$。

::: example ex:fnt-hom-bifunctor (同态双函子)
设$\mathcal{C}$是局部小的。映射
$$ (X, Y) \mapsto \operatorname{Hom}(X, Y) , \qquad (f, g) \mapsto \bigl(h \mapsto g \circ h \circ f\bigr) $$
是一个函子$\operatorname{Hom} \colon \mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathsf{Set}$。这里$f \colon X' \to X$，$g \colon Y \to Y'$，所以$g \circ h \circ f$是从$X'$到$Y'$的映射。固定$X$得到@def:fnt-hom-functors的同态函子$\operatorname{Hom}(X, -)$，固定$Y$得到$\operatorname{Hom}(-, Y)$。
:::

@fig:fnt-hom-bifunctor把$\operatorname{Hom}(f, g)$画成前后两次复合。

::: figure fig:fnt-hom-bifunctor {fig=f6-fnt-hom-bifunctor width=0.75}
映射$\operatorname{Hom}(f, g)$将$h \colon X \to Y$映射到$g \circ h \circ f \colon X' \to Y'$：$f$在$h$之前执行，$g$在其之后执行。该程序对所有元素个数不超过两个的集合之间的映射验证$\operatorname{Hom} \colon \mathsf{Set}^{\mathrm{op}} \times \mathsf{Set} \to \mathsf{Set}$的函子法则。
:::

二元函子由它的两个一元函子族决定。下一个定理说明哪些函子族来自一个二元函子。

::: theorem thm:fnt-bifunctor (二元函子)
设$\mathcal{C}$、$\mathcal{D}$和$\mathcal{E}$为范畴。假设对$\mathcal{C}$的每个对象$X$，有一个函子$L_X \colon \mathcal{D} \to \mathcal{E}$；对$\mathcal{D}$的每个对象$Y$，有一个函子$M_Y \colon \mathcal{C} \to \mathcal{E}$，满足$L_X(Y) = M_Y(X)$。再假设对所有$f \colon X \to X'$和$g \colon Y \to Y'$
$$ L_{X'}(g) \circ M_Y(f) = M_{Y'}(f) \circ L_X(g) . $$
那么恰好存在一个函子$F \colon \mathcal{C} \times \mathcal{D} \to \mathcal{E}$，使得对所有$X$和$Y$都有$F(X, -) = L_X$和$F(-, Y) = M_Y$。它由$F(f, g) = L_{X'}(g) \circ M_Y(f)$给出。
:::

::: proof
在$\mathcal{C} \times \mathcal{D}$中，$(f, g) = (f, 1_{Y'}) \circ (1_X, g) = (1_{X'}, g) \circ (f, 1_Y)$。所以满足给定限制的函子$F$必须满足$F(X, Y) = L_X(Y)$和$F(f, g) = L_{X'}(g) \circ M_Y(f)$，且$F$是唯一的。按此方式定义$F$。于是$F(1_X, g) = L_X(g) \circ M_Y(1_X) = L_X(g)$和$F(f, 1_Y) = L_{X'}(1_Y) \circ M_Y(f) = M_Y(f)$，所以$F$满足给定的限制，且$F(1_X, 1_Y) = 1$。对$(f_2, g_2) \circ (f_1, g_1)$，取$f_1 \colon X \to X'$，$f_2 \colon X' \to X''$，$g_1 \colon Y \to Y'$和$g_2 \colon Y' \to Y''$，
$$ F(f_2, g_2) \circ F(f_1, g_1) = L_{X''}(g_2) \circ M_{Y'}(f_2) \circ L_{X'}(g_1) \circ M_Y(f_1) . $$
关于$f_2$和$g_1$的假设把中间那对换成$L_{X''}(g_1) \circ M_Y(f_2)$。于是由$L_{X''}$和$M_Y$的法则得到$L_{X''}(g_2 \circ g_1) \circ M_Y(f_2 \circ f_1) = F(f_2 \circ f_1, g_2 \circ g_1)$。
:::

::: lean thm:fnt-bifunctor
:::

对于$\operatorname{Hom}$，假设是结合律：先与$g$复合，后与$f$复合，可以任意顺序进行。该定理有一个自然变换的伴随形式。设$F, G \colon \mathcal{C} \times \mathcal{D} \to \mathcal{E}$为函子，$\alpha_{X, Y} \colon F(X, Y) \to G(X, Y)$是一组态射。若$\alpha$对每个固定的$Y$在$X$上是自然的，且对每个固定的$X$在$Y$上是自然的，则它作为变换$F \Rightarrow G$是自然的。$(f, g)$的矩形可分解为$(f, 1)$的矩形与$(1, g)$的矩形并列，由证明中的分解可知。因此，“对每个变量自然”与“自然”意义相同。

::: check chk:fnt-cat
1. 从$\mathsf{2}$到$\mathsf{2}$有多少个函子？其中哪些是$\mathsf{Cat}$的同构？
2. 设$\mathcal{C} = \mathsf{Set}$。计算$\operatorname{Hom}(f, g)(h)$在$f \colon \{0\} \to \{0, 1\}$、$f(0) = 1$、$g = 1_{\mathbb{N}}$和$h \colon \{0, 1\} \to \mathbb{N}$、$h(x) = x + 5$处的值。
3. 积$(X, Y) \mapsto X \times Y$是一个函子$\mathsf{Set} \times \mathsf{Set} \to \mathsf{Set}$吗？它对一对映射做了什么？
:::
