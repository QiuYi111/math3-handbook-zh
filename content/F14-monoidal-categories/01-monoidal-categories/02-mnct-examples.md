---
title: 定义及例子
---

我们回顾F6中的定义，并依次列举十一个例子。其中三个概念反复出现于本卷：双模、表示和分次空间。

## 定义

一个幺半范畴（@def:mcc-monoidal）是一个范畴$\mathcal{C}$，带有一个函子$\otimes \colon \mathcal{C} \times \mathcal{C} \to \mathcal{C}$、一个单位对象$I$和自然同构
$$ \alpha_{A, B, C} \colon (A \otimes B) \otimes C \to A \otimes (B \otimes C) , \qquad \lambda_A \colon I \otimes A \to A , \qquad \rho_A \colon A \otimes I \to A . $$
结合子 $\alpha$ 与单位映射 $\lambda$ 和 $\rho$ 满足两个方程。五边形 @eq:mcc-pentagon 比较从 $((A \otimes B) \otimes C) \otimes D$ 到 $A \otimes (B \otimes (C \otimes D))$ 的两条路径。三角形 @eq:mcc-triangle 表示
$$ (1_A \otimes \lambda_B) \circ \alpha_{A, I, B} = \rho_A \otimes 1_B . $$

我们用$1_A$表示$A$的恒等式，用$1$表示当对象明确时的情况。我们常把$\mathcal{C}$用于表示整个列表$(\mathcal{C}, \otimes, I, \alpha, \lambda, \rho)$。那$\otimes$是函子意味着$1_A \otimes 1_B = 1_{A \otimes B}$和
$$ (f' \circ f) \otimes (g' \circ g) = (f' \otimes g') \circ (f \otimes g) . $$ {#eq:mnct-interchange}
这是*交换律*。在两个位置放恒等态射，就得到$f \otimes g = (f \otimes 1) \circ (1 \otimes g) = (1 \otimes g) \circ (f \otimes 1)$。

## 十一个例子

表格列出了前十个，其中包含生成空间或群的元素的映射。

| 范畴 | 乘积 | 单位 | $\alpha$ | $\lambda$ 和 $\rho$ |
| --- | --- | --- | --- | --- |
| 集合 | $X \times Y$ | $\{\ast\}$ | $((x, y), z) \mapsto (x, (y, z))$ | $(\ast, x) \mapsto x$, $(x, \ast) \mapsto x$ |
| 集合 | $X + Y$ | $\varnothing$ | 移动标签，参见 @ex:mnct-union | 删除标签 |
| $K$-空间 | $V \otimes W$ | $K$ | $(u \otimes v) \otimes w \mapsto u \otimes (v \otimes w)$ | $c \otimes v \mapsto cv$, $v \otimes c \mapsto cv$ |
| $R$-模，$R$可交换 | $M \otimes_R N$ | $R$ | 相同 | 相同 |
| $(R, R)$-双模 | $M \otimes_R N$ | $R$ | 相同 | $r \otimes m \mapsto rm$, $m \otimes r \mapsto mr$ |
| 函子 $\mathcal{C} \to \mathcal{C}$ | $F \circ G$ | $1_{\mathcal{C}}$ | 恒等函子 | 恒等态射 |
| $G$的表示 | $V \otimes W$ | $K$ | 与$K$-空间相同 | 与$K$-空间相同 |
| $G$-分次空间 | $V \otimes W$ | $K$，位于次数$1$ | 与$K$-空间相同 | 与$K$-空间相同 |
| 矩阵 | $m \cdot n$ | $1$ | 单位矩阵 | 恒等式 |
| 关系 | $X \times Y$ | $\{\ast\}$ | 集合情形的$\alpha$的图像 | 集合情形的$\lambda$、$\rho$的图像 |

第十一个是小例子。每个幺半群$M$都是一个幺半范畴，其对象是$M$的元素，乘积是$M$的乘积，态射只有恒等态射。若一个幺半范畴中$\alpha$、$\lambda$和$\rho$都是恒等态射，就称它为严格幺半范畴。

F6 检查了集合、空间、函子和矩阵这四行（@sec:mcc-monoidal）。我们来看其他几行。

::: example ex:mnct-union (不相交并的单位映射)
设$X + Y$是数对$(0, x)$与$y \in Y$组成的集合，其中$x \in X$，$(1, y)$。结合子$(X + Y) + Z \to X + (Y + Z)$是
$$ (0, (0, x)) \mapsto (0, x) , \qquad (0, (1, y)) \mapsto (1, (0, y)) , \qquad (1, z) \mapsto (1, (1, z)) . $$
单位是空集。集合$\varnothing + X$只有元素$(1, x)$，且$\lambda_X(1, x) = x$。集合$X + \varnothing$只有元素$(0, x)$，且$\rho_X(0, x) = x$。对于三角形，我们考察$(X + \varnothing) + Y$的元素。先经$\alpha$，再经$1_X + \lambda_Y$，
$$ (0, (0, x)) \mapsto (0, x) \mapsto (0, x) , \qquad (1, y) \mapsto (1, (1, y)) \mapsto (1, y) , $$
而$\rho_X + 1_Y$给出相同的值。在五边形中，两条路径都把四个集合中某一个的元素送到同一个元素，其标签为$X + (Y + (Z + T))$。
:::

*双模。* 设$R$是环。对$(R, R)$-双模$M$和$N$，群$M \otimes_R N$是一个双模，满足$r(m \otimes n)s = rm \otimes ns$（@prop:tnsm-bimodule）。为定义结合子，固定$p \in P$。映射$(m, n) \mapsto m \otimes (n \otimes p)$对$m$和$n$是可加的，并且它把$(mr, n)$和$(m, rn)$送到同一个元素。因此它给出同态$M \otimes_R N \to M \otimes_R (N \otimes_R P)$（@thm:tnsm-universal）。它对$p$是可加的，而且当$t = m \otimes n$时，它把$(t r, p)$和$(t, rp)$送到同一个元素，因为$nr \otimes p = n \otimes rp$。由同一定理，我们得到$(M \otimes_R N) \otimes_R P$上的$\alpha$。逆映射以同样方式构造。映射$\alpha$是一个双模范畴中的态射，因为$r$只作用于$m$，而$s$只作用于$p$。它是自然的：对于$M$、$N$和$P$上的态射$f$、$g$和$h$，沿方块两个方向都把$(m \otimes n) \otimes p$送到$f(m) \otimes (g(n) \otimes h(p))$。只需在$(m \otimes r) \otimes n$这样的元素上验证五边形和三角形，在那里三角形读作$m \otimes rn = mr \otimes n$。对交换环$R$，每个$R$-模都是双模，满足$mr = rm$，所以这也涵盖了$R$-模这一行。

*关系。* 范畴 $\mathsf{Rel}$ 的对象是集合，态射 $X \to Y$ 是一个子集 $S \subseteq X \times Y$。$S \subseteq X \times Y$ 与 $T \subseteq Y \times Z$ 的复合，是由这样的数对 $(x, z)$ 组成的集合：存在某个 $y$，使 $(x, y) \in S$ 和 $(y, z) \in T$ 都成立。映射通过它的图成为一个关系。对于 $S \subseteq X \times Y$ 和 $S' \subseteq X' \times Y'$，设 $S \otimes S'$ 是所有满足 $(x, y) \in S$ 和 $(x', y') \in S'$ 的数对 $((x, x'), (y, y'))$ 组成的集合。交换律成立，因为两个中间元素 $y$ 和 $y'$ 相当于一个中间元素 $(y, y')$。集合的$\alpha$、$\lambda$ 和 $\rho$ 的图对所有关系都是自然的，因为沿方形的两个方向走，比较的是相同的项。五边形和三角形是映射的图之间的等式，而在那里它们成立。

## 表示

我们回顾 A8 中的表示，但允许群是无限群。

::: definition def:mnct-rep (表示的范畴)
设$G$为一个群，$K$为一个域。范畴$\operatorname{Rep}_K(G)$的对象是$G$在$K$上的有限维表示。态射$f \colon V \to W$是满足对所有$g \in G$和$v \in V$都有$f(gv) = g f(v)$的线性映射。乘积$V \otimes W$是向量空间的张量积，且
$$ g(v \otimes w) = gv \otimes gw , $$
单位对象是$K$，对所有$g \in G$和$c \in K$有$gc = c$。映射$\alpha$、$\lambda$和$\rho$就是向量空间中的那些映射。
:::

如果$f$和$f'$是态射，那么$f \otimes f'$也是态射，因为$(f \otimes f')(gv \otimes gw) = g f(v) \otimes g f'(w)$。映射$\alpha$、$\lambda$和$\rho$必须与$G$相容。对于$\alpha$，两种路径都得到$gu \otimes (gv \otimes gw)$。对于$\lambda$，我们有$\lambda(gc \otimes gv) = c \cdot gv = g(cv)$。五边形和三角形成立，因为它们在向量空间中成立。每当我们给对象添加结构时，这个论证都适用：如果映射保持结构，那么这些等式自动成立。

## 分次空间

::: definition def:mnct-graded (分次向量空间)
设$G$是一个单位元为$1$的群。一个$G$-分次向量空间是向量空间$V$，带有一族子空间$V_a$，每个$a \in G$对应一个，使得$V = \bigoplus_{a \in G} V_a$成立。$V_a$中的元素具有次数$a$。态射$f \colon V \to W$是满足对所有$a$都有$f(V_a) \subseteq W_a$的线性映射。这个范畴是$\mathsf{Vect}_K(G)$。它是幺半范畴，并且
$$ (V \otimes W)_c = \bigoplus_{ab = c} V_a \otimes W_b , $$
对满足$ab = c$的所有数对$(a, b)$求和，单位对象$K$位于次数$1$，并且映射$\alpha$、$\lambda$和$\rho$就是向量空间的映射。
:::

对于次数分别为$a$、$b$和$c$的$u$、$v$和$w$，向量$(u \otimes v) \otimes w$和$u \otimes (v \otimes w)$的次数分别为$(ab)c$和$a(bc)$，它们相等。所以$\alpha$是态射，因为$G$的乘法是结合的。

设$K_a$为位于次数$a$的域$K$，在其他所有次数上为$0$。映射$c \otimes d \mapsto cd$是同构$K_a \otimes K_b \to K_{ab}$。因此，对象$K_a$的相乘方式和群的元素一样。每个分次空间都是这类对象的直和。

::: example ex:mnct-basis (作用在有两个项的向量上的结合子)
设$U$、$V$和$W$分别以$e_1, e_2$、$f_1, f_2$和$g_1, g_2$为基。结合子将基向量$(e_i \otimes f_j) \otimes g_k$映到$e_i \otimes (f_j \otimes g_k)$。由线性性
$$ (e_1 \otimes f_2 + 2 e_2 \otimes f_1) \otimes g_1 \mapsto e_1 \otimes (f_2 \otimes g_1) + 2 e_2 \otimes (f_1 \otimes g_1) . $$
左边的第一个因子不是$u \otimes v$的形式，所以我们先把向量写成和，再移动括号。现在设$x$是第四个空间中的一个向量。五边形的短路径将$((e_1 \otimes f_2) \otimes g_1) \otimes x$送到$(e_1 \otimes f_2) \otimes (g_1 \otimes x)$，再送到$e_1 \otimes (f_2 \otimes (g_1 \otimes x))$。长路径经过$(e_1 \otimes (f_2 \otimes g_1)) \otimes x$和$e_1 \otimes ((f_2 \otimes g_1) \otimes x)$，最终到达同一个向量。
:::

@fig:mnct-examples用一张图列出这些例子。函子在什么意义下保持乘积，这是@sec:mnct-functors的问题。

::: figure fig:mnct-examples {fig=f14-mnct-examples width=0.95}
八个例子以及它们之间的函子。实线箭头只保持乘积到同构。虚线箭头只有从$U(V) \times U(W)$到$U(V \otimes W)$的映射$(v, w) \mapsto v \otimes w$。从集合到空间的函子把一个集合送到以该集合为基的空间，从集合到关系的函子把映射送到它的图。双模$M$给出从左$R$-模到自身的函子$M \otimes_R -$。
:::

## 线性幺半范畴

在许多例子中，我们可以把态射相加，也可以用域中的数去乘态射。

::: definition def:mnct-linear (线性幺半范畴)
设$K$为一个域。如果每个集合$\operatorname{Hom}(A, B)$都是$K$上的向量空间，并且复合是双线性的，那么这个范畴称为$K$-线性范畴。**线性幺半范畴**（在$K$上）是一个幺半范畴$\mathcal{C}$，它是$K$-线性的，并且在态射上$\otimes$是双线性的：
$$ (cf + f') \otimes g = c (f \otimes g) + f' \otimes g , \qquad f \otimes (cg + g') = c (f \otimes g) + f \otimes g' $$
对所有$c \in K$以及所有态射$f, f' \colon A \to B$和$g, g' \colon C \to D$。
:::

向量空间、表示、分次空间和矩阵都是线性幺半范畴。一个$K$-线性范畴是预可加的（@def:abc-preadditive）。关于$\otimes$的条件是第二个条件：以$V \oplus W$为乘积的复向量空间构成一个幺半的$\mathbb{C}$-线性范畴，但对$g \neq 0$，有$2f \oplus g \neq 2 (f \oplus g)$。

::: check chk:mnct-examples
1. 在$\mathsf{Rel}$中，单位是$I = \{\ast\}$。列出态射$I \to I$，并把它们复合。
2. 设$G = \mathbb{Z}/2$，且设$V$在次数$0$处的维数为$2$，在次数$1$处的维数为$1$。求$V \otimes V$这两部分的维数。
3. 设$V$是$G$在$\operatorname{Rep}_K(G)$中维数为$1$的表示。那么，对某个同态$\chi \colon G \to K^\times$，有$gv = \chi(g) v$。如果$W$的维数为$1$，且同态是$\psi$，那么$V \otimes W$对应哪个同态？
:::
