---
title: 形式态射
---

“每个结合子和单位映射的图都交换。”这个说法本身成立吗？设$\mathcal{C}$是一个范畴，其中$(A \otimes A) \otimes A$和$A \otimes (A \otimes A)$恰好是同一个对象。那么$\alpha_{A, A, A}$和恒等态射都是从该对象到自身的映射，没有任何条件迫使它们相等。在@sec:mlch-limits中我们会看到一个使它们不同的范畴。因此，精确的表述必须针对表达式$(a \otimes a) \otimes a$和$a \otimes (a \otimes a)$，它们始终不同，而不是针对对象。

## 词

::: definition def:mlch-word (词、普通词、标准形)
设$S$为一个集合。以$S$为字母表的*词*，是由以下规则得到的表达式。每个$s \in S$都是词，符号$I$也是词。如果$v$和$w$是词，那么$(v \otimes w)$也是词。词$v$的*普通词*$\bar v$，是从$S$中取出它的字母组成的有限序列，从左到右排列。因此
$$ \bar s = s , \qquad \bar I = () , \qquad \overline{v \otimes w} = \bar v \, \bar w , $$
其中$()$是空序列，$\bar v \, \bar w$是序列$\bar v$后接$\bar w$。对于字母的有限序列$p$，其*标准形*$r(p)$是满足下列条件的词：
$$ r(()) = I , \qquad r(s) = s , \qquad r(s \, p) = s \otimes r(p) \quad \text{for } p \neq () . $$
:::

我们省略外层括号。序列$a, b, c, d$的标准形是$a \otimes (b \otimes (c \otimes d))$。一个字母可以在词中出现多次。@fig:mlch-words把一个词画成一棵树。普通词忽略了树和符号$I$，并保留了字母的顺序。

::: figure fig:mlch-words {fig=f14-mlch-words width=0.95}
一个词及其普通词。左图：词$((I \otimes a) \otimes (b \otimes I)) \otimes c$画成一棵树，每个$\otimes$对应一个节点。我们从左到右读取分支末端的字母，并省略两个单位。右图：同一普通词的标准形$a \otimes (b \otimes c)$。
:::

## 自由单子范畴

对于态射，我们取由映射$\alpha$、$\lambda$和$\rho$所能构成的所有表达式，并且仅当公理迫使我们时才把其中两个视为相等。

::: definition def:mlch-free (自由单子范畴)
设$S$为一个集合。关于$S$的*形式表达式*按如下方式构造，每个表达式都有一个源和一个目标，它们都是关于$S$的词。对所有词$u$、$v$和$w$，都有下列表达式：
$$ 1_v \colon v \to v , \quad \alpha_{u, v, w} \colon (u \otimes v) \otimes w \to u \otimes (v \otimes w) , \quad \lambda_v \colon I \otimes v \to v , \quad \rho_v \colon v \otimes I \to v , $$
以及$\alpha_{u, v, w}^{-1}$、$\lambda_v^{-1}$和$\rho_v^{-1}$的反方向。如果$f \colon u \to v$和$g \colon v \to w$是表达式，那么$g \circ f \colon u \to w$就是一个表达式。如果$f \colon v \to w$和$f' \colon v' \to w'$是表达式，那么$f \otimes f' \colon v \otimes v' \to w \otimes w'$就是一个表达式。

设$\sim$是源和目都相同的表达式上的最小等价关系，使得

1. 它与$\circ$和$\otimes$相容：由$f \sim g$和$f' \sim g'$可推出$f' \circ f \sim g' \circ g$和$f \otimes f' \sim g \otimes g'$，只要这些表达式有定义；
2. 它包含范畴的法则、使$\otimes$成为函子的两条规则，以及使$\alpha^{-1}$、$\lambda^{-1}$和$\rho^{-1}$互为逆的等式；
3. 它包含$\alpha$、$\lambda$和$\rho$的自然性，五边形@eq:mcc-pentagon和三角形@eq:mcc-triangle。

**自由单子范畴**$\mathcal{F}(S)$的对象是关于$S$的词，态射是表达式的类。我们称它的态射为*形式态射*。
:::

由规则1，运算$\circ$和$\otimes$在类上有定义；由规则2和3，单子范畴的所有公理都成立。因此$\mathcal{F}(S)$是一个单子范畴。每个形式态射都是同构，因为每个表达式只由可逆的部分组成。

这个定义类似于用生成元和关系定义群。我们可以描述所有从$\mathcal{F}(S)$出发的映射，但看不出哪些表达式相等。回想一下，如果$\varphi$和$\varphi_0$都是恒等，则称单子函子是严格的（@def:mcc-monoidal-functor）。

::: proposition prop:mlch-free (自由单子范畴的泛性质)
设$\mathcal{C}$为一个单子范畴，对每个$s \in S$选取$\mathcal{C}$中的一个对象$X_s$。则存在唯一的严格单子函子$\operatorname{ev}_X \colon \mathcal{F}(S) \to \mathcal{C}$，使得对所有$s \in S$都有$\operatorname{ev}_X(s) = X_s$。
:::

::: proof
一个严格的单子函子$E$满足$E(I) = I$和$E(v \otimes w) = E(v) \otimes E(w)$。对词的长度作归纳，值$X_s$决定了$E$在对象上的值。@def:mcc-monoidal-functor的等式在$\varphi$和$\varphi_0$取恒等时，给出$E(\alpha_{u, v, w}) = \alpha_{E(u), E(v), E(w)}$；对$\lambda$和$\rho$也同样。因此$E$在生成元上被确定，继而在所有表达式上被确定，因为$E(g \circ f) = E(g) \circ E(f)$和$E(f \otimes g) = E(f) \otimes E(g)$。这就证明了唯一性。

对于存在性，把这些等式作为$E$在词和表达式上的定义。如果$E$在两个表达式上的值相同，就称这两个表达式等价。这个关系与$\circ$和$\otimes$相容，并包含公理，因为公理在$\mathcal{C}$中成立。因此它包含这种类型的最小关系$\sim$，且$E$在类上有定义。它保持复合、恒等以及所有结构映射，因此是一个严格的单子函子。
:::

我们用$v(X)$表示对象$\operatorname{ev}_X(v)$，用$f(X)$表示态射$\operatorname{ev}_X(f)$。对于词$v = (a \otimes b) \otimes I$，这是$v(X) = (X_a \otimes X_b) \otimes I$。

现在我们可以说明这个定理涉及哪些图了。$\mathcal{C}$中的**形式图**，是某个$\mathcal{F}(S)$中的图在某个函子$\operatorname{ev}_X$下的像。用文字说：图中的每个对象都附带一个带括号的词。每条箭头由$\alpha$、$\lambda$、$\rho$、它们的逆以及关于$\circ$和$\otimes$的恒等组成。一条终点为某个词的箭头，后面只能接起点为同一个词的箭头。

::: example ex:mlch-two-formal-routes (两条形式路线)
设$v = ((I \otimes a) \otimes (b \otimes I)) \otimes c$，即@fig:mlch-words中的词。它的普通词是$a, b, c$，标准形是$a \otimes (b \otimes c)$。一条路线先去单位：
$$ ((I \otimes a) \otimes (b \otimes I)) \otimes c \xrightarrow{(\lambda_a \otimes \rho_b) \otimes 1} (a \otimes b) \otimes c \xrightarrow{\alpha_{a, b, c}} a \otimes (b \otimes c) . $$
另一条路线先移动括号，在中间与三块中的第二个单位相遇：
$$ \begin{aligned} v &\xrightarrow{\alpha} (I \otimes a) \otimes ((b \otimes I) \otimes c) \xrightarrow{\lambda_a \otimes 1} a \otimes ((b \otimes I) \otimes c) \\ &\xrightarrow{1 \otimes \alpha_{b, I, c}} a \otimes (b \otimes (I \otimes c)) \xrightarrow{1 \otimes (1 \otimes \lambda_c)} a \otimes (b \otimes c) . \end{aligned} $$
它们是同一个形式态射。由三角形公理，$(1_b \otimes \lambda_c) \circ \alpha_{b, I, c} = \rho_b \otimes 1_c$。因此第二条路线是$(\lambda_a \otimes (\rho_b \otimes 1_c)) \circ \alpha_{I \otimes a, b \otimes I, c}$。由$\alpha$的自然性，这等于$\alpha_{a, b, c} \circ ((\lambda_a \otimes \rho_b) \otimes 1_c)$，即第一条路线。
:::

## 严格单子范畴

::: definition def:mlch-strict (严格单子范畴)
**严格单子范畴**是一种单子范畴，其中每个$\alpha_{A, B, C}$、每个$\lambda_A$和每个$\rho_A$都是恒等态射。
:::

于是$(A \otimes B) \otimes C = A \otimes (B \otimes C)$和$I \otimes A = A = A \otimes I$对对象成立，由自然性，同样的等式对态射也成立。反之，设$\otimes \colon \mathcal{D} \times \mathcal{D} \to \mathcal{D}$是一个函子，$I$是一个对象，且这些等式对对象和态射都成立。那么$\mathcal{D}$以恒等为结构映射，构成一个严格单子范畴。带克罗内克积的矩阵，以及小范畴上以复合为运算的函子$\mathcal{C} \to \mathcal{C}$，都是例子。

在严格幺半范畴中，我们可以不加括号地书写$X_1 \otimes X_2 \otimes \dots \otimes X_n$。对象$v(X)$只依赖于$v$的普通词，并且每个$f(X)$都是恒等映射。因此，在该范畴中，每个形式图都因平凡的理由而交换。

::: check chk:mlch-formal
1. 求$(I \otimes I) \otimes (a \otimes (b \otimes a))$的普通词和标准形。
2. 设$S = \{a\}$。在$\mathcal{F}(S)$中，哪些词以$a$为普通词，并且至多含有一个符号$I$？
3. 是否存在从$a \otimes b$到$b \otimes a$的形式态射？
4. 在幺半范畴中，设$X \otimes X = X$。由两个箭头$\alpha_{X, X, X}$和$1_X$构成、从$X$到$X$的图是形式的吗？
:::
