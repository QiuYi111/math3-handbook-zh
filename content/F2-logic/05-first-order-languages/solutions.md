---
title: 答案与解法
---

## 自我检测

::: answer chk:fol-terms
1. 波兰式是$\cdot S + x S S 0 + y 0$。每个项的权重是$-1 + 0 - 1 + 1 + 0 + 0 + 1 - 1 + 1 + 1 = 1$。
2. $+ + x y z$是$(x + y) + z$项。$+ x + y$的权重为$0$，不是一项：其内层$+$缺少第二个参数。$S S S 0$是$S(S(S(0)))$项。$\cdot 0$的权重为$0$，也不是一项。
3. 重量是$k \cdot (1 - 2) + V = 1$，其中$V$是变量出现的次数。因此$V = k + 1$。
:::

::: answer chk:fol-formulas
1. 正式形式是 $\forall x \, (R x c \to \exists y \, \neg R f y x)$。其子公式是该公式本身，$(R x c \to \exists y \, \neg R f y x)$、$R x c$、$\exists y \, \neg R f y x$、$\neg R f y x$和$R f y x$。
2. 在$\exists x \, (x < y)$中，$x$的两个出现都是被约束的，而$y$是自由的。在$\forall y \, (y < x)$中，$y$的两个出现都是被约束的，而$x$是自由的。所以$\operatorname{FV} = \{x, y\}$。
3. $\forall x \, (x = x)$、$\exists y \, \forall x \, (x = y)$和$0 < S(0)$是句子。$\forall x \, (x = y)$含有自由变量$y$。
:::

::: answer chk:fol-structures
1. $f^{\mathfrak{A}}(f^{\mathfrak{A}}(0)) = f^{\mathfrak{A}}(1) = 2$. 这些数对 $(1, 2)$ 和 $(2, 2)$ 属于 $R^{\mathfrak{A}}$，因此 $b = 1$ 和 $b = 2$。
2. 一个结构是定义在$\{0, 1, 2\}$上的关系，因此共有$2^9 = 512$个。严格的全序是它们中的$3! = 6$，每个对应三个元素的一种排列顺序。
3. 不行：一个结构的宇宙不为空，且需要一个元素。$c$需有一个元素。当只有一个元素$0$时，选择有$c = 0$、$f(0) = 0$和$R = \varnothing$，或$R = \{(0, 0)\}$：两种结构。
:::

::: answer chk:fol-satisfaction
1. $\exists x \, R(x, x)$成立，伴有$x = 2$。第二句话为真：$1$来自$0$，$2$来自$1$，且$3$来自$0$。
2. 两者都为真。没有两个顶点同时有双向边，且$d$没有入边。
3. $\exists y \, (x < y)[s]$成立，伴有$y = 2$；第7条取代了$s(y)$，因此值$0$从未被使用。$(x < y)[s]$指出$1 < 0$，这是错误的；此处使用了$s(y)$。
:::

::: answer chk:fol-models
1. 取全集 $\{0, 1\}$ 和 $R$，等价关系为 $\{(0, 0), (1, 1)\}$。每个 $x$ 都有 $y = x$，但没有 $y$ 同时具有 $R(0, y)$ 和 $R(1, y)$。
2. 成立。若某些$a$不满足$R$，取$x = a$：则$R(x)$为假，蕴含式为真。若没有元素不满足$R$，则$\forall y \, R(y)$为真，每个$x$均成立；存在这样的元素，因为全集非空。
3. $\forall x \, \forall y \, \forall z \, ((x = y \vee x = z) \vee y = z)$，在逻辑上等价于 $\neg \lambda_3$。
:::

::: answer chk:fol-substitution
1. 自由$y$出现在$R(x, y)$中，因此结果是$\forall x \, R(x, f(x)) \wedge \exists y \, R(y, x)$。项$f(x)$不可替换：自由$y$处于$\forall x$的辖域内，且$x$是$f(x)$的变量。结果与本意不符。
2. 不对。$x$在$R(z, x)$中的自由变量处于$\exists z$的范围内，$z$是$f(z)$的变量。
3. 取$\varphi = R(x)$和$t = c$。公式$\exists x \, R(x) \to R(c)$在结构$\{0, 1\}$中，当$R = \{1\}$和$c = 0$时失效。
:::

::: answer chk:fol-isomorphism
1. 只有恒等映射。同构保持公式“$x$是最小元素”及其在每个元素上的值，因此它将$0$映射到$0$。然后它将$\{1, 2\}$映射到自身并保持顺序，因此它固定了$1$和$2$。
2. $\forall x \, \exists y \, (x < y)$在$(\mathbb{N}, <)$中成立，在四个元素的序关系中不成立。$\exists x \, \forall y \, \neg (x < y)$，“存在最大元”，正好相反。
3. 将第二个$x$改名为$y$：$\exists x \, R(x) \to \exists y \, S(y)$。先提出$\exists x$得$\forall x \, \exists y \, (R(x) \to S(y))$。先提出$\exists y$得$\exists y \, \forall x \, (R(x) \to S(y))$。
:::

## 练习题

::: solution exr:fol-terms-formulas
1. 一个项：$S(x) + y \cdot 0$。
2. 不是。它的重量是$0 - 1 + 1 = 0$，所以它不是一项，且没有关系符号。
3. 一个公式：$S(0) < x + y$。
4. 既不：$=$需要两项，且仅有$x$紧随其后。
5. 一个公式：$\exists x \, (x < y \to \forall y \, (x = y))$。
6. 既非：$0$是常量符号，量化符需要变量。
7. 一个公式：$\neg (x \cdot x = S(0))$。
:::

::: solution exr:fol-free-variables
1. $\{y\}$：$y$在$R(x, y)$中是自由的，另一个$y$由$\exists y$所束缚。
2. $\{x\}$：$R(x, c)$ 中的 $x$ 超出了 $\exists x$ 的范围。
3. $\varnothing$，所以它是一个句子。
4. $\{x, z\}$：$x$在第一部分中是自由的，$z$在第二部分中是自由的。

第2部分的公式是一个例子：$x$在$R(x, c)$中是自由的，在$\exists x \, R(x, x)$中是约束的。
:::

::: solution exr:fol-evaluate-four
1. 正确：$f(c) = 1$，和$f(f(f(f(0)))) = f(f(f(1))) = f(f(2)) = f(3) = 1$。
2. 对，有$y = f(x)$：配对$(0, 1)$、$(1, 2)$、$(2, 3)$和$(3, 1)$在$R^{\mathfrak{A}}$中。
3. 错误：$(0, 1)$和$(1, 2)$在$R^{\mathfrak{A}}$中，而$(0, 2)$不在其中。
4. 错误：没有一对 $(b, 0)$ 在 $R^{\mathfrak{A}}$ 中。
5. 错误于$x = d$、$y = a$、$z = b$：边$(d, a)$和$(a, b)$存在，而$(b, d)$不存在。
6. 错误：边是$(a, b)$、$(b, c)$、$(c, a)$和$(d, a)$，且没有一条边与其反向边对应。
7. 正确：每个顶点都有一条出边。
:::

::: solution exr:fol-evaluate-z5
1. 两者皆真，且有$y = -x$。
2. $\mathbb{Z}_5$成立：$1 \cdot 1 = 2 \cdot 3 = 4 \cdot 4 = 1$。在$\mathbb{Z}_6$中不成立于$x = 2$，因为$2y$对$6$是偶数。
3. $\mathbb{Z}_5$成立，因为$5$是质数（F1，第9章）。$\mathbb{Z}_6$不成立：$2 \cdot 3 = 0$。
4. 两者皆真，且有$x = 2$：$2 \cdot 2 = 4$。
5. $\mathbb{Z}_5$为真。$\mathbb{Z}_6$在$x = 1$处为假。
6. 两者皆不成立。这些平方数分别模 $0, 1, 4$ 余 $5$，模 $0, 1, 3, 4$ 余 $6$，因此 $x = 2$ 没有平方根。
:::

::: solution exr:fol-count-structures
1. $2 \cdot 2^2 \cdot 2^4 = 128$：$c$ 有两个选择，$f$ 有四个函数，$R$ 有十六个关系。
2. 有$n$种常数选择和$n^{n^2}$个函数$A^2 \to A$，因此共有$n \cdot n^{n^2}$种结构；对于$n = 2$，这是$2 \cdot 2^4 = 32$。
3. 这些模型是对称关系。一个对称关系由其三个有序对$(a, a)$及其三个集合$\{a, b\}$与$a \neq b$确定，因此共有$2^6 = 64$个。
:::

::: solution exr:fol-write-sentences
1. $\exists x \, \exists y \, \exists z \, (((\neg (x = y) \wedge \neg (x = z)) \wedge \neg (y = z)) \wedge \forall w \, ((w = x \vee w = y) \vee w = z))$.
2. $\forall x \, \neg (x < x)$、$\forall x \, \forall y \, \forall z \, ((x < y \wedge y < z) \to x < z)$、$\forall x \, \forall y \, ((x < y \vee x = y) \vee y < x)$、$\exists x \, \forall y \, (x = y \vee x < y)$和$\forall x \, \exists y \, (x < y)$的合取。
3. $\forall x \, \exists y \, (y \cdot y = x)$；以及$\forall x \, (\neg (x = 0) \to \exists y \, \exists z \, (((\neg (y = z) \wedge y \cdot y = x) \wedge z \cdot z = x) \wedge \forall w \, (w \cdot w = x \to (w = y \vee w = z))))$。在$\mathbb{Z}_5$中两者皆为假，因为$2$在那里没有平方根。
4. $\exists x \, \exists y \, (E(x, y) \wedge \forall z \, (E(x, z) \to z = y))$.
5. $\forall x \, \exists y \, (f(y) = x) \wedge \forall x \, \forall y \, (f(x) = f(y) \to x = y)$.
:::

::: solution exr:fol-coincidence-terms
1. 如果$t$是变量$x$，则$x \in \operatorname{var}(t)$，因此$s_1(x) = s_2(x)$。如果$t$是常量符号，两个值都是$c^{\mathfrak{A}}$。如果$t = f(t_1, \dots, t_n)$，则$s_1$和$s_2$在每个$\operatorname{var}(t_i) \subseteq \operatorname{var}(t)$上一致，因此$t_i$的值由归纳假设一致，而$t$的值也由@prop:fol-term-value的第3条条款一致。
2. 在$(\mathbb{N}, <)$中取$\varphi = x < y$，结合$s_1(y) = s_2(y) = 3$，$s_1(x) = 0$和$s_2(x) = 5$，其余部分的两个赋值相等。
3. 定义说明，当每一个赋值满足它时，$\sigma$成立。由@thm:fol-coincidence可知，要么所有赋值都满足$\sigma$，要么一个都不满足，因此“假”意味着“没有赋值满足$\sigma$”，而$\mathfrak{A} \models \neg \sigma$成立当且仅当$\sigma$不成立。
:::

::: solution exr:fol-countermodel
1. 宇宙 $\{0, 1\}$，$R = \{0\}$，$S = \{1\}$。
2. 相同的结构。
3. 宇宙 $\{0, 1\}$，$R = \{(0, 1), (1, 0)\}$。
4. $(\mathbb{N}, <)$：每个 $n$ 都有 $n + 1$，顺序具有传递性，且不存在 $n < n$。

现在设$\mathfrak{A}$为有限且满足假设条件。选取$a_0 \in A$，然后对每个$k$，令$a_{k + 1}$等于$(a_k, a_{k + 1}) \in R^{\mathfrak{A}}$。由传递性可知，$(a_i, a_j) \in R^{\mathfrak{A}}$对所有$i < j$成立。由于$A$是有限的，存在某个$i < j$使得$a_i = a_j$成立，进而得到$(a_i, a_i) \in R^{\mathfrak{A}}$。
:::

::: solution exr:fol-z-q-addition
1. $\forall x \, \exists y \, (y + y = x)$成立于$\mathbb{Q}$中$y = x/2$，不成立于$\mathbb{Z}$中$x = 1$。由@thm:fol-isomorphism-invariance可知，这些结构不互为同构。
2. $\forall x \, ((((x + x) + x) + x) + x = 0)$.
3. 映射$n \mapsto 2n$是从$\mathbb{Z}$到$2\mathbb{Z}$的双射，它将$0$映射到$0$，并且$2(m + n) = 2m + 2n$。因此它是同构，而@thm:fol-isomorphism-invariance给出了该结论。
:::

::: solution exr:fol-valid-or-not
1. 成立：兰兰是$a$对于$R(x) \wedge S(x)$的见证人，即是$\exists x \, R(x)$和$\exists x \, S(x)$的见证人。
2. 成立：如果$a$是$R$的一个见证，它满足$R(a) \to S(a)$，因此$S(a)$。
3. 不成立。论域为$\{0, 1\}$，$R = \{0\}$，$S = \varnothing$。则$\forall x \, R(x)$为假，所以假设成立，而$R(0) \to S(0)$为假。
4. 成立。假设有某个$b$满足$\forall x \, (R(x, b) \leftrightarrow \neg R(x, x))$。取$x = b$：于是$R(b, b) \leftrightarrow \neg R(b, b)$，这在任何真值下都不成立。这是@thm:russell的论证，其中$R(x, y)$对应“$x \in y$”。
5. 成立：如果每个元素都等于$c^{\mathfrak{A}}$，那么论域是$\{c^{\mathfrak{A}}\}$，任意两个元素都相等。
6. 不成立：在每个只有一个元素的结构中，它都是假的。
:::

::: solution exr:fol-count-models
该程序给出了$n = 1, 2, 3, 4$时$1, 3, 19, 219$个偏序关系和$1, 2, 5, 15$个等价关系。由F1第6章可知，集合上的等价关系等同于把该集合划分为若干个类（@def:partition）。所以第二个列表统计的是$n$个元素集合的划分个数。当$n = 3$时，这些划分是：1个类，把1个元素分出有3种方式，以及3个类；共$1 + 3 + 1 = 5$种。

当$n = 4$时，程序测试$2^{16} = 65\,536$个关系，每个关系的传递性公理最多有$n^3 = 64$种情形；这只需几秒钟。当$n = 5$时，关系有$2^{25}$个，是前者的$512$倍，且每次测试的代价约为两倍。提前跳过不满足某条公理的关系（如自反性），可以缩小搜索范围。
:::

::: solution exr:fol-simultaneous-substitution
1. 对于项，$x_i[\bar t / \bar x] = t_i$；不是$x_i$中的变量时以及常数符号都保持不变；$f(u_1, \dots, u_k)[\bar t / \bar x] = f(u_1[\bar t / \bar x], \dots, u_k[\bar t / \bar x])$。对于公式，在原子公式的项中做替换，穿过逻辑连接词，并令$(Q y \, \psi)[\bar t / \bar x] = Q y \, \psi[\bar t' / \bar x']$，其中$\bar t' / \bar x'$是在$x_i = y$时从列表中删去对$t_i / x_i$后所得的结果。
2. $R(x, y)[y/x, x/y]$同时用$y$替换$x$、用$x$替换$y$，得到$R(y, x)$。若每次只换一个，先得$R(x, y)[y/x] = R(y, y)$，再得$R(y, y)[x/y] = R(x, x)$。
3. 称项 $\bar t$ 在 $\varphi$ 中可替换 $\bar x$，当对每个$i$，$\varphi$中含$x_i$的自由出现都不在任何约束$t_i$中变量的量词辖域内。其证明即@thm:fol-substitution的证明。对于项，对$(u[\bar t / \bar x])^{\mathfrak{A}}[s] = u^{\mathfrak{A}}[s']$用关于$u$的归纳法。在量词情形$Q y \, \psi$中，去掉含$x_i = y$或$x_i \notin \operatorname{FV}(Q y \, \psi)$的配对；由@thm:fol-coincidence可知这不会改变任何一侧。对于剩下的每一对，$y \notin \operatorname{var}(t_i)$，所以$t_i$在$s(y \mid a)$下与在$s$下取值相同，且$y \neq x_i$，因此$(s(y \mid a))' = s'(y \mid a)$。于是对$\psi$在$s(y \mid a)$下的归纳假设就给出对每个$a$的结论。
:::

::: solution exr:fol-homomorphism-positive
1. 首先，$h(t^{\mathfrak{A}}[s]) = t^{\mathfrak{B}}[h \circ s]$，如@thm:fol-isomorphism-invariance的证明中那样。对于$R(t_1, \dots, t_n)$，用第3条的一个方向。对于$t_1 = t_2$：若在$\mathfrak{A}$中取值相同，则它们在$h$下的像也相同。对于$\wedge$和$\vee$，用归纳假设。对于$\exists x \, \psi$：$\mathfrak{A}$中$a$的一个见证给出$\mathfrak{B}$中的见证$h(a)$，因为$h \circ (s(x \mid a)) = (h \circ s)(x \mid h(a))$。对于$\forall x \, \psi$：每个$b \in B$都是某个$a$的$h(a)$，且$\psi$在$\mathfrak{A}$中在$s(x \mid a)$下成立，因此在$\mathfrak{B}$中在$(h \circ s)(x \mid b)$下成立。
2. 设$A = B = \{0, 1\}$、$R^{\mathfrak{A}} = \varnothing$、$R^{\mathfrak{B}} = \{(0, 0)\}$和$h$为恒等式。则$\forall x \, \neg R(x, x)$在$\mathfrak{A}$中成立，在$\mathfrak{B}$中不成立。
3. 满射性只在$\forall$的情形用到。单射性没有用到：$=$的情形只需相等元素的像相等。
:::

::: solution exr:fol-prenex-forms
1. 改名为$(\forall x \, R(x) \wedge \exists y \, S(y)) \to \exists z \, (R(z) \wedge S(z))$。该假设等价于$\forall x \, \exists y \, (R(x) \wedge S(y))$。@lem:fol-prenex-rules的第3部分将量词移出并交换顺序，第4部分将$\exists z$移出：$\exists x \, \forall y \, \exists z \, ((R(x) \wedge S(y)) \to (R(z) \wedge S(z)))$。
2. $\neg \forall x \, \exists y \, (R(x) \to S(x, y))$，则$\exists x \, \forall y \, \neg (R(x) \to S(x, y))$。
3. 写成$(\exists x \, R(x) \to \exists y \, S(y)) \wedge (\exists y \, S(y) \to \exists x \, R(x))$，并将第二部分更名为$\exists u \, S(u) \to \exists w \, R(w)$。这两部分变为$\forall x \, \exists y \, (R(x) \to S(y))$和$\forall u \, \exists w \, (S(u) \to R(w))$，连接词是$\forall x \, \exists y \, \forall u \, \exists w \, ((R(x) \to S(y)) \wedge (S(u) \to R(w)))$，包含四个量词。原句中的两个量词变成了四个，因为$\leftrightarrow$将每部分使用了两次。
4. 宇宙 $\{0, 1\}$、$R = \{0\}$、$S = \{1\}$：$\forall x \, (R(x) \vee S(x))$为真，$\forall x \, R(x) \vee \forall x \, S(x)$为假。@thm:fol-prenex的证明首先将两部分的约束变量分开命名，得到$\forall x \, R(x) \vee \forall y \, S(y)$，等价于$\forall x \, \forall y \, (R(x) \vee S(y))$。
:::

::: solution exr:fol-relations-three
1. 若$\pi(E) = E$且$(a, b) \in E$，则$(\pi(a), \pi(b)) \in E$，并沿$(a, b)$的轨道依次类推。所以$E$是若干轨道的并，而任意若干轨道的并都可以。有$k$个轨道时，这样的关系有$2^k$个。恒等变换在$9$个序对上有$9$个轨道：$512$个关系。一个换位，例如交换$0$和$1$，其轨道为$\{(0, 0), (1, 1)\}$、$\{(0, 1), (1, 0)\}$、$\{(0, 2), (1, 2)\}$、$\{(2, 0), (2, 1)\}$和$\{(2, 2)\}$：$2^5 = 32$个。长度为$3$的循环有3个大小为$3$的轨道：共$2^3 = 8$个。
2. $(512 + 3 \cdot 32 + 2 \cdot 8)/6 = 624/6 = 104$.
3. 在$\{0, 1\}$上：恒等变换固定$16$个关系，换位固定$2^2 = 4$个，所以共有$(16 + 4)/2 = 10$类。按循环来看，这些类是：无自环时，无边、一条边或两条边连接$0$与$1$（3类）；有两个自环时同样如此（3类）；有一个自环时，无边、两条边、一条边从带自环的元素出发或一条边指向它（4类）。
:::

::: solution exr:fol-universal-substructure
1. 设$\sigma = \forall x_1 \cdots \forall x_n \, \theta$在$\mathfrak{B}$中为真，设$s$是$\mathfrak{A}$的一个赋值。则$s$也是$\mathfrak{B}$的一个赋值，所以$\mathfrak{B} \models \theta[s]$，从而由@prop:fol-substructure-qf得$\mathfrak{A} \models \theta[s]$。由于$s$是任意的，得到$\mathfrak{A} \models \sigma$。
2. $a_1, \dots, a_n \in A$中$\theta$在$\mathfrak{A}$里的见证是$B$的元素，并且由@prop:fol-substructure-qf可知它们在$\mathfrak{B}$里满足$\theta$。
3. 严格的全序的三个公理是普遍成立的。一个非空子集若将顺序限制在其上，则由@def:fol-substructure构成一个子结构，因此第1部分适用。
4. 假设$\delta$等价于一个全称句$\sigma$。则$(\mathbb{Q}, <) \models \sigma$，故由第1部分得$(\mathbb{Z}, <) \models \sigma$，于是$(\mathbb{Z}, <) \models \delta$。这是假的。
:::

::: solution exr:fol-tarski-sequences
1. 逆映射将一个序列$(a_0, a_1, \dots)$映射为一个赋值$v_i \mapsto a_i$。
2. 一个序列$\bar a$满足$\forall v_i \, \varphi$，当每个满足$b_j = a_j$（对所有$j \neq i$）的序列$\bar b$都满足$\varphi$；它满足$\exists v_i \, \varphi$，当存在这样的$\bar b$。在第1部分的双射下，这些$\bar b$就是赋值$s(v_i \mid b)$，所以这些条款分别对应第6条和第7条。
3. 这是@thm:fol-coincidence，由第一部分的双射得到。
4. 论$\forall x \, \varphi$的条款需要知道：对每个元素$a$，当$x$表示$a$时，$\varphi$是否成立。如果$\varphi$含有自由变量$x$，它就不是句子，没有自身的真值。所以递归必须对所有公式都定义出某种东西，而满足性就是这种东西；真值只是句子这一特殊情形。
:::

::: solution exr:fol-many-sorted
1. 在公式递归的每一步中应用翻译；原子公式保持不变。
2. 设$A^* = \bigcup_i A_i$且$S_i^{\mathfrak{A}^*} = A_i$。按$\mathfrak{A}$中的方式解释每个关系符号和常数符号。对函数符号$f$，若其定义域为类型$i_1, \dots, i_n$、值域为类型$j$，则当对每个$k$都有$b_k \in A_{i_k}$时令$f^{\mathfrak{A}^*}(\bar b) = f^{\mathfrak{A}}(\bar b)$，否则取$A_j$中一个固定元素。这一选择不影响翻译后的公式。
3. 由对$\varphi$的归纳法证明：对每种将$i$类变量映射到$A_i$的赋值$s$，$\mathfrak{A} \models \varphi[s]$当且仅当$\mathfrak{A}^* \models \varphi^*[s]$成立。原子情形成立，因为各项具有相同的值。在量词情形下，$\forall x \, (S_i(x) \to \psi^*)$在$\mathfrak{A}^*$中成立当且仅当对$x$在$A_i$中的每一个取值，$\psi^*$成立，且每个这样的赋值仍属于恰当类型。
4. 对每种类型$i$：$\exists x \, S_i(x)$。对两个不同类型$i \neq j$：$\forall x \, \neg (S_i(x) \wedge S_j(x))$。对有穷多种类型：$\forall x \, (S_1(x) \vee \dots \vee S_m(x))$。对每个类型为$i$的常数符号$c$：$S_i(c)$。对第2部分中的每个$f$：$\forall x_1 \cdots \forall x_n \, ((S_{i_1}(x_1) \wedge \dots \wedge S_{i_n}(x_n)) \to S_j(f(x_1, \dots, x_n)))$。这些句子的模型限制到集合$S_i$上，就是一个多类型结构$\mathfrak{A}$；该模型除$f$在其类型之外的取值外，与$\mathfrak{A}^*$一致。
:::
