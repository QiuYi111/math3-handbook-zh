---
title: 长正合序列
---

链复形的短正合列把三个复形的同调串联成一个长正合列。把它用于空间及其子空间，就得到这一对的同调。本节建立这个长正合列，并证明用于比较两个这样的正合列的五项引理。

## 连接同态

设$A_\bullet$、$B_\bullet$和$C_\bullet$是阿贝尔群的链复形（@def:shom-chain-complex），$i \colon A_\bullet \to B_\bullet$和$j \colon B_\bullet \to C_\bullet$是链映射（@def:shom-chain-map）。如果对每个$n$都有$0 \to A_n \to B_n \to C_n \to 0$正合，就称序列$0 \to A_\bullet \xrightarrow{i} B_\bullet \xrightarrow{j} C_\bullet \to 0$是*短正合*的。对空间$X$及其子空间$A$，$A$的奇异链构成$X$的奇异链的子复形，包含映射和商映射给出这样的一个短正合列。

设$c \in C_n$是闭链。我们用图中的追形（@fig:exc-zigzag）从它构造$A_{n-1}$的闭链。因为$j$是满射，存在某个$b \in B_n$使$c = j(b)$。于是$j(\partial b) = \partial j(b) = \partial c = 0$，所以对某个$a \in A_{n-1}$有$\partial b = i(a)$。现在$i(\partial a) = \partial i(a) = \partial \partial b = 0$，而$i$是单射，因此$\partial a = 0$。定义
$$ \partial [c] = [a] \in H_{n-1}(A_\bullet) , \quad \text{where } j(b) = c \text{ and } i(a) = \partial b . $$ {#eq:exc-connecting}

::: figure fig:exc-zigzag {fig=g5-exc-zigzag width=0.75}
连接同态。三列分别是复形$A_\bullet$、$B_\bullet$和$C_\bullet$，边界映射向下。路径从$C_n$中的闭链$c$出发，沿$j$回到$b$，沿$\partial$向下到$B_{n-1}$中的$\partial b$，再沿$i$回到$A_{n-1}$中的$a$。
:::

$[a]$这个类与选择无关。设$b'$是$c$的另一个原像，则$j(b' - b) = 0$，所以对某个$a' \in A_n$有$b' = b + i(a')$。于是$\partial b' = i(a + \partial a')$，这使$a$改变一个边缘。如果把$c$换成$c + \partial c''$，写作$c'' = j(b'')$。那么$b + \partial b''$是$c + \partial c''$的一个原像，且边界仍是$\partial b$。所以@eq:exc-connecting定义了一个映射$\partial \colon H_n(C_\bullet) \to H_{n-1}(A_\bullet)$。它是同态，因为两组选择之和就是和的一组选择。它就是该序列的*连接同态*。

::: theorem thm:exc-long-exact (同调中的长正合序列)
设$0 \to A_\bullet \xrightarrow{i} B_\bullet \xrightarrow{j} C_\bullet \to 0$是链复形的短正合序列。

1. 这个序列
$$ \cdots \to H_n(A_\bullet) \xrightarrow{i_*} H_n(B_\bullet) \xrightarrow{j_*} H_n(C_\bullet) \xrightarrow{\partial} H_{n-1}(A_\bullet) \xrightarrow{i_*} H_{n-1}(B_\bullet) \to \cdots $$
是精确的。
2. 这个序列具有自然性。设$0 \to A'_\bullet \to B'_\bullet \to C'_\bullet \to 0$为第二个短正合序列，并设$\alpha$、$\beta$和$\gamma$是从第一个序列到第二个序列的链映射，满足$\beta i = i' \alpha$和$\gamma j = j' \beta$。则$\beta_* i_* = i'_* \alpha_*$、$\gamma_* j_* = j'_* \beta_*$和$\alpha_* \partial = \partial' \gamma_*$。
:::

::: proof
我们证明第一部分。第二部分见@exr:exc-natural。在三个位置上，我们分别证明像包含于核，然后再证明其逆命题。

在$H_n(B_\bullet)$处：$j_* i_* = (j i)_* = 0$。设$b$是一个循环，满足$j_* [b] = 0$，因此$j(b) = \partial c'$对某个$c' \in C_{n+1}$成立。记$c' = j(b')$。则$j(b - \partial b') = 0$，所以$b - \partial b' = i(a)$对某个$a$成立。另外$i(\partial a) = \partial b = 0$，因此$a$是一个循环，且$i_* [a] = [b]$。

在$H_n(C_\bullet)$处：若$c = j(b)$，其中$b$是循环，则$\partial b = 0 = i(0)$，因此$\partial [c] = 0$。反之，设$\partial [c] = 0$，其中$b$和$a$如@eq:exc-connecting与$a = \partial a'$所述。则$b - i(a')$是一个循环，因为$\partial (b - i(a')) = i(a) - i(\partial a') = 0$。它映射到$c$，所以$[c] = j_* [b - i(a')]$。

在$H_{n-1}(A_\bullet)$处：$i_* \partial [c] = [i(a)] = [\partial b] = 0$。反之，设$a$是循环，满足$i(a) = \partial b$。则$c = j(b)$是一个循环，因为$\partial c = j(i(a)) = 0$，且$\partial [c] = [a]$由@eq:exc-connecting得出。
:::

第一部分的序列是短正合序列的**同调长正合序列**。第二部分说明，短正合序列之间的映射给出同调长正合序列之间的映射，其中每个方块都交换。

## 五项引理

五项引理用来比较由映射连接的两个长正合序列。设
$$ A_1 \xrightarrow{\alpha_1} A_2 \xrightarrow{\alpha_2} A_3 \xrightarrow{\alpha_3} A_4 \xrightarrow{\alpha_4} A_5 , \qquad B_1 \xrightarrow{\beta_1} B_2 \xrightarrow{\beta_2} B_3 \xrightarrow{\beta_3} B_4 \xrightarrow{\beta_4} B_5 $$ {#eq:exc-five-rows}
是阿贝尔群的精确序列，且设$f_k \colon A_k \to B_k$是同态，对$k = 1, \dots, 4$满足$f_{k+1} \alpha_k = \beta_k f_k$。

::: proposition prop:exc-five-lemma (五项引理)
在这种情况下，如果$f_1$是满射，$f_2$和$f_4$是同构，且$f_5$是单射，那么$f_3$是同构。
:::

::: proof
单射：设$x \in A_3$，满足$f_3(x) = 0$。则$f_4(\alpha_3 x) = \beta_3 f_3(x) = 0$，所以$\alpha_3 x = 0$，且$x = \alpha_2 y$对某个$y \in A_2$成立。现在$\beta_2 f_2(y) = f_3(x) = 0$，所以$f_2(y) = \beta_1 z$，其中$z \in B_1$，且$z = f_1(w)$，因为$f_1$是满射。则$f_2(\alpha_1 w) = \beta_1 f_1(w) = f_2(y)$，所以$y = \alpha_1 w$，因为$f_2$是单射。因此$x = \alpha_2 \alpha_1 w = 0$。

满射：设$z \in B_3$。由于$f_4$是满射，$\beta_3 z = f_4(y)$对某个$y \in A_4$成立。则$f_5(\alpha_4 y) = \beta_4 \beta_3 z = 0$，所以$\alpha_4 y = 0$，且$y = \alpha_3 x$对某个$x \in A_3$成立。现在$\beta_3 (z - f_3(x)) = f_4(y) - f_4(\alpha_3 x) = 0$。所以$z - f_3(x) = \beta_2 u$，其中$u \in B_2$，且$u = f_2(v)$，因为$f_2$是满射。则$f_3(x + \alpha_2 v) = f_3(x) + \beta_2 f_2(v) = z$。
:::

证明的前半部分只用到$f_1$是满射，以及$f_2$和$f_4$是单射。后半部分只用到$f_2$和$f_4$是满射，以及$f_5$是单射。在多数应用中，四个外层映射都是同构。

## 相对同调

设$A$是$X$的一个子空间。奇异链$A$的边界是$A$的一个链，因此$C_\bullet(A)$是$C_\bullet(X)$的一个子复形（@def:shom-singular）。

::: definition def:exc-relative (相对同调) {lean="none: Mathlib has singular homology, but not relative homology"}
对于子空间$A \subseteq X$，商群$C_n(X, A) = C_n(X) / C_n(A)$配备由$\partial$诱导的边界映射，构成一个链复形。其同调群$H_n(X, A)$是配对$(X, A)$的**相对同调群**。
:::

群 $C_n(X, A)$ 是以像不在 $A$ 内的奇异单形为基的自由阿贝尔群。一个类 $H_n(X, A)$ 由 $X$ 的一个链 $z$ 给出，满足 $\partial z$ 在 $A$ 中，称为*相对循环*。当 $z = \partial w + a$ 时（其中 $a$ 是 $A$ 的一个链），它的类是 $0$。*对映射* $f \colon (X, A) \to (Y, B)$ 是一个映射 $f \colon X \to Y$，满足 $f(A) \subseteq B$。它的链映射 $f_\#$ 把 $C_\bullet(A)$ 映入 $C_\bullet(B)$，因此诱导出 $f_* \colon H_n(X, A) \to H_n(Y, B)$。如果 $F \colon X \times I \to Y$ 是一个同伦且 $F(A \times I) \subseteq B$，那么 @prop:shom-prism 的棱柱算子把 $A$ 的链映到 $B$ 的链。因此 $F_0$ 和 $F_1$ 诱导出商复形上的链同伦映射，并且在 $H_n(X, A)$ 上的映射相同（由 @prop:shom-chain-homotopy）。

::: proposition prop:exc-pair-sequence (配对和三元组的序列) {lean="none: the statement uses relative homology, which Mathlib does not have"}
设$A \subseteq X$，包含映射为$i \colon A \to X$，商链映射为$j$。

1. 序列$\cdots \to H_n(A) \xrightarrow{i_*} H_n(X) \xrightarrow{j_*} H_n(X, A) \xrightarrow{\partial} H_{n-1}(A) \to \cdots \to H_0(X, A) \to 0$是正合的，且对相对循环$z$有$\partial [z] = [\partial z]$。
2. 如果$A$非空，则用$\tilde{H}_n(A)$和$\tilde{H}_n(X)$代替$H_n(A)$和$H_n(X)$时同样成立。
3. 对于子空间$B \subseteq A \subseteq X$，三元组的序列$\cdots \to H_n(A, B) \to H_n(X, B) \to H_n(X, A) \to H_{n-1}(A, B) \to \cdots$是正合的，其中映射由包含关系诱导。
4. 配对和三元组的映射给出这些序列之间的映射，其中每个方块都交换。
:::

::: proof
1. 将@thm:exc-long-exact应用于$0 \to C_\bullet(A) \to C_\bullet(X) \to C_\bullet(X, A) \to 0$。相对循环$z$是其自身所在的类的前像，且$\partial z$属于$C_{n-1}(A)$，因此由@eq:exc-connecting得$\partial [z] = [\partial z]$。该序列以$H_0(X, A) \to 0$结束，因为$C_{-1}(A) = 0$。
2. 使用@def:shom-reduced的增广复形，在次数$-1$处对$A$和$X$都取$\mathbb{Z}$。$X$的增广限制为$A$的增广，因此商复形仍是$C_\bullet(X, A)$，在次数$-1$处取$0$。
3. 由第三同构定理，序列$0 \to C_n(A) / C_n(B) \to C_n(X) / C_n(B) \to C_n(X) / C_n(A) \to 0$正合。
4. 这是@thm:exc-long-exact的第二部分。
:::

第一部分的连接映射把相对循环映为其边界，即$A$中的一个循环。第一部分和第二部分的序列是*配对的长正合序列*。以下三种情形说明它们如何起作用。

1. 对于点$x_0 \in X$，第二部分和$\tilde{H}_n(x_0) = 0$（@thm:shom-point）对所有$n$给出$H_n(X, x_0) \cong \tilde{H}_n(X)$。
2. 如果包含映射$A \to X$是同伦等价，那么由@thm:shom-homotopy-invariance，每个$i_*$都是同构。由于$i_*$是满射，$j_* = 0$，因此$\partial$是单射。由于$i_*$是单射，$\partial = 0$。所以对所有$n$都有$H_n(X, A) = 0$。
3. 设$I = [0, 1]$和$\partial I = \{ 0, 1 \}$。第二部分给出正合序列$0 = \tilde{H}_1(I) \to H_1(I, \partial I) \to \tilde{H}_0(\partial I) \to \tilde{H}_0(I) = 0$。群$\tilde{H}_0(\partial I) \cong \mathbb{Z}$由$[1] - [0]$生成。$I = \Delta^1$中的单位元是一个以该集合为边界的相对循环，所以它的类生成$H_1(I, \partial I) \cong \mathbb{Z}$。其他群$H_n(I, \partial I)$都是$0$。

这个序列还能区分圆柱带和莫比乌斯带。设$M$为莫比乌斯带，$\partial M$为其边界圆周。在@ex:htpy-mobius的正方形中，$\partial M$是边$y = \pm 1$的像。到核心圆周的收缩把这两条边映到核心圆周上，并绕核心圆周两周。所以$i_* \colon H_1(\partial M) \to H_1(M)$是$\mathbb{Z}$上乘以$2$的映射（@ex:htpy-mobius，@thm:shom-hurewicz）。两个空间都道路连通，因此约化序列为
$$ 0 \to H_2(M, \partial M) \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to H_1(M, \partial M) \to 0 , $$
且$H_2(M, \partial M) = 0$，$H_1(M, \partial M) \cong \mathbb{Z}/2$。对于有两个边界圆周的圆环$N = S^1 \times I$，每个圆周都映到$H_1(N)$的生成元上。这里$H_1(\partial N) \cong \mathbb{Z}^2$通过$(s, t) \mapsto s + t$满射到$\mathbb{Z}$，同一个序列给出$H_2(N, \partial N) \cong \mathbb{Z}$，它由一个类生成，这个类的边界是两个圆周之差。第11章把这一差解释为可定向性。

::: check chk:exc-long-exact
1. 设$0 \to A_\bullet \to B_\bullet \to C_\bullet \to 0$是短正合序列，对所有$n$都有$H_n(A_\bullet) = 0$。证明：对所有$n$，$j_* \colon H_n(B_\bullet) \to H_n(C_\bullet)$是同构。
2. 计算 $H_n(X, \varnothing)$。
3. 设$X$道路连通，且$A \subseteq X$非空。证明$H_0(X, A) = 0$。
:::
