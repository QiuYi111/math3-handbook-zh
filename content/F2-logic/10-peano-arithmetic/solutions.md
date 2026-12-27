---
title: 答案与解法
---

## 自我检测

::: answer chk:pa-two-kinds
1. 后继函数在$\mathbb{N}$上是单射，并把$\infty$映到自身，因此它是单射，且$0$不是它的值。归纳公理不成立：$\mathbb{N}$包含$0$，且对$s$封闭，但缺少$\infty$。
2. 这个句子是$\bigl( (0 = 0 \vee \exists y \, (0 = S(y))) \wedge \forall x \, (\varphi(x) \to \varphi(S(x))) \bigr) \to \forall x \, \varphi(x)$。它在$\mathfrak{N}$中成立，因为其结论为真：每一个$n$都是$0$或$m + 1$。
3. 在参数$\bar{b}$下，句子$\mathrm{I}_\varphi$以$\forall \bar{y}$开始，并在$\mathfrak{N}$中成立，因此在$\mathfrak{M}$中对$\bar{b}$的每种选择都成立。如果$\varphi(x, \bar{b})$定义了集合$A$，它将在$0$处成立，并从$x$传递到$S(x)$，因此$\mathrm{I}_\varphi$会使它在$c$处成立。
:::

::: answer chk:pa-axioms
1. $\bar{1} + \bar{1} = \bar{1} + S(0) = S(\bar{1} + 0)$由Q5得，且$S(\bar{1} + 0) = S(\bar{1}) = \bar{2}$由Q4得。
2. Q1 不成立，因为 $S(-1) = 0$。Q8 无法确定顺序：$x + S(z) = y$在$\mathbb{Z}$中对所有$x$和$y$都有解$z = y - x - 1$，因此 Q8 会使$x < y$对每一对都成立。
3. $\mathrm{I}_\varphi$是$\forall y \, \bigl( (y + 0 = 0 + y \wedge \forall x \, (y + x = x + y \to y + S(x) = S(x) + y)) \to \forall x \, (y + x = x + y) \bigr)$。对于模型中的一个固定$y$，它涉及与$y$交换的$x$的集合。
:::

::: answer chk:pa-proves
1. 公理$\mathrm{I}_\varphi$，其中$\varphi(x)$等于$0 + x = x$，无参数。
2. $x \neq 0 \wedge \forall d < S(x) \; \bigl( (\exists w < S(x) \; (d \cdot w = x) \wedge d \neq \bar{1}) \to \exists v < d \; (d = v + v) \bigr)$.
3. 它不受界限制，因为$\forall x$不受界限制。它在$\mathfrak{N}$中成立。$\mathsf{PA}$通过@prop:pa-division证明它，因为商$q$满足$q \leq x$。
:::

::: answer chk:pa-nonstandard
1. $c \neq 0$，所以$c = S(d)$由Q3得出，且$d = c - \bar{1}$。如果$d$是标准的，那么$c = S(d)$也必然是标准的。因此不存在最小的非标准元素。
2. 若$a = \bar{m}$和$b = \bar{n}$，则$a + b = \overline{m + n}$由@prop:pa-numerals得出。
3. 不能。$c \cdot c = c \cdot (c - \bar{1}) + c$由Q7得出，而$c \cdot (c - \bar{1}) \geq c - \bar{1}$不是标准的。因此$c \cdot c$在$c$上方非标准距离处，如在@thm:pa-order-type的证明中那样。
:::

::: answer chk:pa-overspill
1. 设$\varphi(x)$等于$x \cdot x < d$，参数为$d$。对于标准$n$，$\bar{n} \cdot \bar{n} = \overline{n^2}$是标准的，因此位于$d$之下。由溢出原理，$\varphi[c]$对某个非标准$c$成立。
2. 没有$y \neq 0$时，见证元$y = 0$对每个$x$都成立，因为每个$z$整除$0$。那样的话，$d = 0$就不是非标准的。
3. 偶数元素由$\exists y \, (x = y + y)$定义。标准偶数元素的集合是不可定义的：如果$\psi$能定义它，那么$\psi(x) \vee \exists y \, (x = S(y) \wedge \psi(y))$就能定义标准部分，这与@prop:pa-standard-not-definable矛盾。
:::

::: answer chk:pa-presburger
1. 是的：$\exists z \, (x = z + z + z + S(0))$。
2. 不。如果素数从$N$开始具有周期$p$，则取一个素数$q \geq N$。那么$q + p$、$q + 2p$、$\dots$都应是素数。但$q + qp = q(1 + p)$不是素数。
3. 要得到$n^2 + p < (n + 1)^2$，需要$p < 2n + 1$，当$n \geq p$成立时成立。
:::

::: answer chk:pa-independent
1. $35 = 2^5 + 2 + 1 = 2^{2^2 + 1} + 2 + 1$. 所以 $\beta_2(35) = 3^{3^3 + 1} + 3 + 1 = 3^{28} + 4 = 22\,876\,792\,454\,965$.
2. $2 = 2^1$变为$3$，因此$g_1 = 2$。在$3$进制中，$2$是一个数位，所以$g_2 = 1$且$g_3 = 0$。
3. 由@cor:henk-strong-completeness，$\mathsf{PA} \not\models$可知，该句子成立。因此，某个$\mathsf{PA}$的模型满足其否定。在该模型中，从某个元素出发的高德斯坦序列永远不会达到$0$。
:::

## 练习题

::: solution exr:pa-numerals
1. $\bar{2} + \bar{2} = S(\bar{2} + \bar{1})$由Q5得，$\bar{2} + \bar{1} = S(\bar{2} + 0)$由Q5得，$\bar{2} + 0 = \bar{2}$由Q4得。因此$\bar{2} + \bar{2} = S(S(\bar{2})) = \bar{4}$。接下来，$\bar{2} \cdot \bar{2} = \bar{2} \cdot \bar{1} + \bar{2}$由Q7得，$\bar{2} \cdot \bar{1} = \bar{2} \cdot 0 + \bar{2}$由Q7得，$\bar{2} \cdot 0 = 0$由Q6得，且$0 + \bar{2} = \bar{2}$由Q5和Q4各两次得。因此$\bar{2} \cdot \bar{2} = \bar{2} + \bar{2} = \bar{4}$。
2. 若$S(0) = S(\bar{2})$，则由Q2得$0 = \bar{2} = S(\bar{1})$，与Q1矛盾。
3. 取$z = \bar{1}$：由Q5和@chk:pa-axioms的计算得$\bar{1} + S(\bar{1}) = S(\bar{1} + \bar{1}) = S(\bar{2}) = \bar{3}$。由Q8得$\bar{1} < \bar{3}$。
:::

::: solution exr:pa-bounded
1. 第一个和第二个是有界的：第二个是$\forall y < x \; (y + y < x + x)$。第三个没有界，因为界$y$是束缚变量。第四个也没有界。
2. $\exists z < S(y) \; (x \cdot z = y)$；$\exists y < S(x) \; (y \cdot y = x)$。对于最大公约数：$z$ 整除 $x$ 和 $y$，且每个整除 $x$ 和 $y$ 的 $w < S(x + y)$ 也整除 $z$，其中“整除”指的是第一个公式。
3. 该句子在$\mathfrak{N}$中是有界且为真的，依据$y = 3$。由@prop:pa-delta-zero-absolute可知，$\mathsf{Q}$证明了它。
:::

::: solution exr:pa-periodic
1. 从$0$起是周期性的，周期为$3$；可由$\exists y \, (x = y + y + y)$定义。
2. 从$0$起是周期性的，周期为$10$；可定义。
3. 不是周期性的，由@chk:pa-presburger的答案可知；不可定义。
4. 从$10$起是周期性的，周期为$1$；可定义。
5. 不是周期性的：$2^k$与$2^{k + 1}$之间的间隔逐渐增大。由@prop:dfn-presburger-periodic可知是不可定义的。
:::

::: solution exr:pa-successor
1. 对于$x = 0$，由Q1得$S(0) \neq 0$。若$S(S(x)) = S(x)$，则由Q2得$S(x) = x$。因此这一步成立，由归纳法得到结论。
2. 若$x + y = x$且$y = S(z)$，则$x + S(z) = x$，于是由Q8得$x < x$，这与@prop:pa-order的第1部分矛盾。因此由Q3得$y = 0$。若$x + y = 0$且$y = S(z)$，则$S(x + z) = 0$，这与Q1矛盾。所以$y = 0$，并且$x = x + 0 = 0$。
3. 在@prop:pa-q-not-commutative的模型中，$a + \bar{1} = a$且$\bar{1} \neq 0$。
:::

::: solution exr:pa-q-model
1. 对于$x = a$，$y = 3$：$a \cdot 4 = a$，并且$a \cdot 3 + a = a + a = a$。对于$x = 2$，$y = b$：$2 \cdot S(b) = 2 \cdot b = b$，并且$2 \cdot b + 2 = b + 2 = b$。
2. $0 + a = a$和$0 + b = b$，所以是的。乘法不具备交换性：$a \cdot b = a$和$b \cdot a = b$。
3. 取$\varphi(x, y)$为$y + x = x + y$。令$y = a$，它在$0$处成立，因为$a + 0 = a = 0 + a$。若$a + n = n + a$对$n \in \mathbb{N}$成立，则两边在$n + 1$处也都等于$a$；而对于新的$x$，这一步也成立，因为$S(x) = x$。但它在$x = b$处不成立。所以$\mathrm{I}_\varphi$是假的。
:::

::: solution exr:pa-sigma-one
1. 目击者是$x = 4$：$16 = 8 + 8$。公式$\bar{4} \cdot \bar{4} = \bar{2} \cdot \bar{4} + \bar{8}$有界且成立，因此$\mathsf{Q}$能证明它，进而也能证明$\sigma$。
2. 在@prop:pa-q-not-commutative的模型中，$S(a) = a$。因此$\mathsf{Q}$的该模型满足这句话，而$\mathsf{Q}$不能证明它的否定。所以$\mathsf{Q}$能证明每个为真的$\Sigma_1$句子，但不能反驳每个为假的句子。
3. 是的，由@exr:pa-successor可知。
:::

::: solution exr:pa-no-sup
1. 每一个非标准$c$都是标准部分（@prop:pa-standard-initial）的上界，$c - \bar{1}$也是如此，它由@chk:pa-nonstandard可知是非标准的。因此不存在最小上界。一个标准元素不是上界，因为它的后继是标准的。
2. 如果$c$是最小的，那么$c - \bar{1}$会更小且是非标准的。
3. 最小数原理仅适用于由公式定义的集合。非标准元素的集合是不可定义的（@prop:pa-standard-not-definable）。
:::

::: solution exr:pa-descending
1. 设$c_{k + 1}$是@thm:pa-order-type的证明中针对$c = c_k$的$d$：$c_k = d + d$或$c_k = d + d + \bar{1}$。该证明表明$c_{k + 1}$是非标准的，并且位于较低的块中。
2. 设$c_{k + 1}' = c_k' + c_k'$，从$c_0' = c$开始。
3. 在$\mathbb{N}$中，数列的项的集合有一个最小元素，该元素终止了数列。在$\mathfrak{M}$中，集合$\{c_0, c_1, \dots\}$是不可定义的，因此最小数原理不适用于它。
:::

::: solution exr:pa-goodstein-hand
1. $35 = 2^{2^2 + 1} + 2 + 1$，且$100 = 2^6 + 2^5 + 2^2 = 2^{2^2 + 2} + 2^{2^2 + 1} + 2^2$。
2. 由$5 = 2^2 + 1$得$3^3 + 1 - 1 = 27$。在$3$进制中，由$27 = 3^3$得$4^4 - 1 = 255$。在$4$进制中，由$255 = 3 \cdot 4^3 + 3 \cdot 4^2 + 3 \cdot 4 + 3$得$3 \cdot 125 + 3 \cdot 25 + 3 \cdot 5 + 3 - 1 = 467$。因此该序列以$5, 27, 255, 467$开头。
3. 对于$m \geq 4$，$m$的最高次项是$2^e$，其中$e \geq 2$，它变为$3^{\beta_2(e)} \geq 3^e \geq 2^e + 2$。其他项不减少。因此$\beta_2(m) \geq m + 2$且$g_1 \geq m + 1$。
:::

::: solution exr:pa-compute
1. 这些序列是$1, 0$；$2, 2, 1, 0$；和$3, 3, 3, 2, 1, 0$。从$4$起，前几项是$4, 26, 41, 60, 83, 109, 139, 173, 211, 253, 299, 348, \dots$；例如在$4$进制中，$41 = 2 \cdot 4^2 + 2 \cdot 4 + 1$。
2. 大于$10^4$的第一个项是$g_{88} = 10\,085$，用$90$进制写出。大于$10^5$的第一个项是$g_{305} = 100\,465$，用$307$进制写出。
3. 列表是 $0$、$1$ 和小于 $100$ 的质数。对于 $x = 0$ 没有 $y < 0$，而对于 $x = 1$ 唯一的乘积是 $0 \cdot 0 = 0$。因此该公式在两者上都成立，而“质数”需要额外的条件 $\bar{1} < x$。
:::

::: solution exr:pa-arith-laws
1. 对$z$归纳：当$z = 0$时用Q4。若$x + S(z) = y + S(z)$，则由Q5得$S(x + z) = S(y + z)$，再由Q2得$x + z = y + z$。
2. 先对$z$归纳证分配律$x \cdot (y + z) = x \cdot y + x \cdot z$，用Q6、Q7以及$+$的结合律。再对$x$归纳证$0 \cdot x = 0$，再对$y$归纳证$S(x) \cdot y = x \cdot y + y$：这一步是$S(x) \cdot S(y) = S(x) \cdot y + S(x) = x \cdot y + y + S(x) = x \cdot y + x + S(y) = x \cdot S(y) + S(y)$，依据$+$的运算律。交换律由这两条性质对$y$归纳得到，如@prop:pa-add-commutative所示。结合律用分配律对$z$归纳得到。
3. 若$x + S(u) = y$，则$(x + z) + S(u) = y + z$由$+$的法则得出。对于乘积$y \cdot z = (x + S(u)) \cdot z = x \cdot z + S(u) \cdot z$，以及$S(u) \cdot z = u \cdot z + z$与$z = S(v)$相乘，因此得$S(u) \cdot z = S(u \cdot z + v)$和$x \cdot z < y \cdot z$。
:::

::: solution exr:pa-underspill
1. 若$\varphi$在超出各界的标准元素处不成立，令$\chi(x)$为$\exists y \, (x \leq y \wedge \neg \varphi(y, \bar{b}))$。则$\chi$在每个标准元素处成立。由溢出原理，$\chi$在某个非标准的$c$处成立，所以$\neg \varphi$在某个非标准的$y \geq c$处成立。这与假设矛盾。
2. 设$\chi(x)$为提示中的公式。由标准的$y \geq \bar{n}$，它对每个标准的$\bar{n}$成立。由溢出，它对某个非标准的$c$成立，于是$\varphi$对某个非标准的$y \geq c$成立。
:::

::: solution exr:pa-nonstandard-prime
1. 对每个$n$，在$\mathbb{N}$中存在一个素数$q > n$，因此$\Sigma_1$句在$\mathfrak{N}$中为真，且其矩阵是有界的。由@prop:pa-delta-zero-absolute可知，它在$\mathfrak{M}$中成立。
2. 设$\varphi(x)$为$\exists p \, (x < p \wedge \pi(p))$。由第1部分可知，它在每个标准元素处成立。由溢出原理，它在某个非标准$c$处成立，从而得到$\mathfrak{M}$的一个素因子$p > c$，且$p$是非标准的。
3. 若$d$满足$d \neq \bar{1}, p$，并且整除$p$，则$p = d \cdot w$，其中$d, w < p$，而$\pi(p)$排除了这种情况。满足$n \geq 2$的标准$\bar{n}$既不是$p$，也不是$\bar{1}$，因此它不整除$p$。
:::

::: solution exr:pa-divisible-induction
1. 对于$x = 0$取$y = \bar{1}$。如果$y$对$x$成立，那么$y \cdot S(x)$对$S(x)$也成立：每一个$z \leq x$整除$y$，且$S(x)$整除$y \cdot S(x)$。
2. 取非标准的$x$，以及一个见证$y$。每个满足$n \geq 1$的标准$\bar{n}$都不超过$x$，因此它整除$y$。如@prop:pa-divisible-element的证明中所做的那样，$y$是非标准的。
3. 若满足$n \geq 2$的$\bar{n}$整除$k d + \bar{1}$，那么由于它整除$k d$，它也将整除$\bar{1}$。
:::

::: solution exr:pa-order-only
1. 由@exr:dfn-ehrenfeucht可知，$\mathbb{N} + \mathbb{Z} \equiv (\mathbb{N}, <)$，因此它是$\operatorname{Th}(\mathbb{N}, <)$的模型。它的非标准元素正是$\mathbb{Z}$的那个副本的元素，这些元素构成一个块。
2. “没有最小的块”、“没有最大的块”和“稠密”这几个步骤用到$d$，其中$c = d + d$或$d + d + 1$，还用到元素$c + c$和$a + f$。它们都用到了加法。在$\mathbb{N} + \mathbb{Z}$中，唯一的块既是最小的也是最大的，因此前两个步骤不成立。
3. 是的。复制者在$\mathbb{N} + \mathbb{Z}$和$\mathbb{N} + \mathbb{Z} + \mathbb{Z}$上，用$\mathbb{N}$和$\mathbb{N} + \mathbb{Z}$的策略，能在$n$轮的游戏中获胜。不同块中的两个点，距离大于$2^n$，所以它们看起来就像同一块中两个相距很远的点。
:::

::: solution exr:pa-paris-harrington
设对$n$、$k$和$m$，每个$N$都有一个坏着色$C_N$：不存在集合$H \subseteq \{1, \dots, N\}$，满足$|H| \geq m$且$|H| \geq \min H$，其$n$元子集全为同一颜色。对$\{1, \dots, N\}$的子集的着色在限制下构成有限分支树，König引理给出$n$元子集$\mathbb{N}$的着色$C$，使它在每个$\{1, \dots, N\}$上的限制都是坏的。由无限Ramsey定理，$C$有一个单色的无限集$H$。取$H$的前$\max(m, \min H)$个元素，$N$其中最大的元素。这个集合对$C$在$\{1, \dots, N\}$上的限制是好的，矛盾。较难的一半是独立性，[@paris1977]用$\mathsf{PA}$的非标准模型证明了它。
:::

::: solution exr:pa-kirby-paris
将$4$写成$2$进制，$4 = 2^2$给出序数$\omega^{\omega}$。然后$26 = 2 \cdot 3^2 + 2 \cdot 3 + 2$给出$\omega^2 \cdot 2 + \omega \cdot 2 + 2$，$41$给出$\omega^2 \cdot 2 + \omega \cdot 2 + 1$，$60 = 2 \cdot 5^2 + 2 \cdot 5$给出$\omega^2 \cdot 2 + \omega \cdot 2$，$83 = 2 \cdot 6^2 + 6 + 5$给出$\omega^2 \cdot 2 + \omega + 5$。序数递减。@kirby1982用$\mathsf{PA}$的非标准模型证明了独立性。其中一个原因是：$m$到从$m$出发所用步数的函数，增长速度比每一个$\mathsf{PA}$能证明为全定义的函数都快。
:::

::: solution exr:pa-tennenbaum
设$p_n$是第$n$个素数。对每个$N$，句子“某个$c$满足：对$n \in A$、$n < N$和$p_n \nmid c$，有$p_n \mid c$；对$n \in B$，有$n < N$”在$\mathfrak{N}$和$\Sigma_1$中为真。用一个把$A$和$B$列举到某个上界的公式来表达，超溢原理就给出一个$c$，它对所有标准的$n$都成立。设$C$为所有满足$p_n \mid c$的$n$组成的集合。那么$A \subseteq C$且$C \cap B = \emptyset$。若$+^{\mathfrak{M}}$可计算，则通过搜索$q$和$r$，把$q \cdot p_n$算作$p_n$个$q$之和，就能找到满足$r < p_n$的$c = q \cdot p_n + r$。这样$C$就可判定，这与$A$和$B$的选取矛盾。@kaye1991给出了细节，包括列举$A$和$B$的公式。
:::
