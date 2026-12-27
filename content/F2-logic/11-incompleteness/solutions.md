---
title: 答案与解法
---

## 自我检测

::: answer chk:inc-numbering
1. 字符串$\neg \neg \bot$产生$\langle 2, 2, 1 \rangle = 2^3 \cdot 3^3 \cdot 5^2$。字符串$< 0 \, 0$产生$\langle 16, 12, 12 \rangle = 2^{17} \cdot 3^{13} \cdot 5^{13}$。
2. 否：$7$能整除它，$5$不能。是：$2 \cdot 3 \cdot 5 = \langle 0, 0, 0 \rangle$。
3. 当未关闭的假设不在$T$中时，检查器也必须回答“否”。一个列出$T$的程序会在有限时间内打印出每条公理，但它从不说某个句子不是公理，所以检查器可能一直等下去。
:::

::: answer chk:inc-beta
1. 模是 $3, 5, 7, 9$，$100$的余数是 $1, 0, 2, 1$。
2. 证明表明，$m_i$与$m_j$的公共素因子$p$整除$j - i$，所以$p \leq k$，并且需要$p$整除$d = s!$。当$k \leq s$时，这一结论成立。而当$s < k$时，位于$s$与$k$之间的素数可以同时整除两个模数。
3. 公式是 $\exists c \, \exists d \; \bigl( B(c, d, 0, \bar{1}) \wedge \forall i < x \; \exists w < S(c) \; ( B(c, d, i, w) \wedge B(c, d, S(i), w \cdot S(i)) ) \wedge B(c, d, x, y) \bigr)$。
:::

::: answer chk:inc-representable
1. 由@prop:pa-numerals的第1部分，$\mathsf{Q} \vdash \bar{n} \cdot \bar{n} = \overline{n^2}$。根据等式规则，$\mathsf{Q} \vdash \bar{n} \cdot \bar{n} = y \leftrightarrow y = \overline{n^2}$，再由${\forall}\mathrm{I}$得到$y$中的全称闭合。
2. $\mathrm{num}(2) = \langle 13, 13, 12 \rangle = 2^{14} \cdot 3^{14} \cdot 5^{13}$. 这条字符串 $\neg = v_0 \, 0$ 给出 $m = \langle 2, 9, 17, 12 \rangle = 2^3 \cdot 3^{10} \cdot 5^{18} \cdot 7^{13}$。数字 $\mathrm{diag}(m)$ 属于句子 $\neg (\bar{m} = 0)$，该句子包含这个 $m$ 的数值。
3. 一般情况下不成立。表示法还要求对每个$\mathsf{Q} \vdash \neg \varphi(\bar{n})$提供$n \notin R$，且$\neg \varphi(\bar{n})$在$\mathfrak{N}$中的真实性并不能在$\mathsf{Q}$中给出证明。
:::

::: answer chk:inc-diagonal
1. 固定点$\sigma$具有$\mathsf{Q} \vdash \sigma \leftrightarrow \overline{\ulcorner \sigma \urcorner} = \overline{\ulcorner \sigma \urcorner}$，因此它说明其数值等于自身。$\mathsf{Q}$证明了这一点，且在$\mathfrak{N}$中成立。
2. 在反向方向上，它将数字$\overline{\ulcorner \sigma \urcorner}$代入$y$的位置到$\mathrm{Diag}(\bar{m}, y) \wedge \psi(y)$中。
3. 在“$\mathrm{Diag}(\bar{m}, y)$，所以$y = \overline{\ulcorner \sigma \urcorner}$”这一步中，它位于$\mathsf{Q}$内部，因此必须在$\mathsf{Q}$的每个模型中成立。如果$\mathrm{Diag}$只在$\mathfrak{N}$中定义了这个关系，那么论证只能得出$\mathfrak{N} \models \sigma \leftrightarrow \psi(\overline{\ulcorner \sigma \urcorner})$，而不是从$\mathsf{Q}$出发的推导。
:::

::: answer chk:inc-tarski
1. 从$\mathsf{Q} \vdash \lambda \leftrightarrow \neg \mathrm{True}(\overline{\ulcorner \lambda \urcorner})$到该双条件式在$\mathfrak{N}$中成立，这一步由可靠性得出。
2. 真正的有界句子构成$\mathrm{Tr}$的一个真子集。该定理说明整个集合$\mathrm{Tr}$是不可定义的，而它的一个子集可以是可定义的。
3. 不对。句子的哥德尔数的集合是可判定的，因此一个公式$\mathrm{Sent}(y)$定义了它。如果$\theta(y)$定义了$X$，那么$\mathrm{Sent}(y) \wedge \neg \theta(y)$就会定义$\mathrm{Tr}$。
:::

::: answer chk:inc-statements
1. $\mathsf{PA}$的每一条公理在$\mathfrak{N}$中都成立，因此$\mathsf{PA}$是$\omega$一致的，第二部分适用。
2. $T$在$\mathfrak{N}$中成立，因为$G_{\mathsf{Q}}$由第1部分对$\mathsf{Q}$的论述可知为真。所以$T$是$\omega$-一致的，并且它不决定自身的句子$G_T$，该句子由$\mathrm{Prf}_T$构建而成，且与$G_{\mathsf{Q}}$不同。
3. 一个不一致的理论能推出$\bot$；由$\bot$和规则${\bot}\mathrm{E}$，可推出每个句子。假设$T$一致，这两个定理都排除了这种情况。
:::

::: answer chk:inc-road
1. 它的语言中没有乘法，因此不包含$\mathsf{Q}$。
2. $\mathfrak{M} \models \neg G_{\mathsf{PA}}$，所以 $\mathfrak{M} \models \mathrm{Prov}_{\mathsf{PA}}(\overline{\ulcorner G_{\mathsf{PA}} \urcorner})$，存在一个 $c$。由 @thm:inc-first的第一部分可知 $\mathsf{PA} \nvdash G_{\mathsf{PA}}$，因此对每个 $n$都有 $\mathsf{Q} \vdash \neg \mathrm{Prf}_{\mathsf{PA}}(\bar{n}, \overline{\ulcorner G_{\mathsf{PA}} \urcorner})$。这些句子在 $\mathfrak{M}$中成立，所以对每个 $n$都有 $c \neq \bar{n}^{\mathfrak{M}}$。
3. @cor:inc-church的证明从一个判定$T \vdash \sigma$的程序出发，该程序直接表示定理的集合。@thm:inc-first的证明需要公式$\mathrm{Prf}_T$，该公式表示从$T$出发的推导过程，而推导检验器需要一个可判定的公理集合。
:::

## 练习题

::: solution exr:inc-code
1. $\forall v_0 = v_0 \, v_0$得到$\langle 7, 17, 9, 17, 17 \rangle = 2^8 \cdot 3^{18} \cdot 5^{10} \cdot 7^{18} \cdot 11^{18}$。$< 0 \, S \, 0$得到$\langle 16, 12, 13, 12 \rangle = 2^{17} \cdot 3^{13} \cdot 5^{14} \cdot 7^{13}$。$(\bot \to \bot)$得到$\langle 10, 1, 5, 1, 11 \rangle = 2^{11} \cdot 3^2 \cdot 5^6 \cdot 7^2 \cdot 11^{12}$。
2. 指数给出$\langle 2, 9, 12, 12 \rangle$，字符串$\neg = 0 \, 0$，即为$\neg (0 = 0)$。
:::

::: solution exr:inc-decode
1. $72 = \langle 2, 1 \rangle$，公式 $\neg \bot$。
2. $100$不是代码：$5$能整除它，而$3$不能。
3. $108 = \langle 1, 2 \rangle$是字符串$\bot \neg$，它不是一个公式。
4. $6 = \langle 0, 0 \rangle$是一个码，但没有符号的编号是$0$，因此它不是某个字符串的编号。
5. 这个数是$\langle 9, 17, 12 \rangle$，这个字符串是$= v_0 \, 0$，也就是公式$x = 0$。
:::

::: solution exr:inc-beta-values
1. 模是 $4, 7, 10, 13$，$1000$的余数是 $0, 6, 0, 12$。
2. $763\,101 = 7 \cdot 109\,014 + 3 = 13 \cdot 58\,700 + 1 = 19 \cdot 40\,163 + 4 = 25 \cdot 30\,524 + 1 = 31 \cdot 24\,616 + 5$.
3. 当$d = 0$时，每个模都是$1$，每个余数模$1$都是$0$。
:::

::: solution exr:inc-injective
1. 两者代码都是 $2^1 = 2^1 \cdot 3^0$。
2. 如果每一项都至少为$1$，那么$p_1, \dots, p_k$中的每个素数都整除该码，因此$k$是整除该码的最大素数的指标，各项就是指数。每个符号编号都至少为$1$。
3. 如果最后一个条目不是$0$，那么$p_k$整除该码，并且是其最大的素因数。因此$k$得以确定，各个条目就是指数。推导码的最后一个条目是某个公式或前提的编号，所以它至少为$2$。通过归纳法对树结构进行论证，这些码仍然能确定推导过程。
:::

::: solution exr:inc-find-beta
1. $s = 2$，$d = 2! = 2$，模为$3, 5, 7$。步骤$i = 0$：$t = 2$，所以$c = 2$，$M = 3$。步骤$i = 1$：$2 + 3t \equiv 0 \pmod 5$得到$t = 1$，所以$c = 5$，$M = 15$。步骤$i = 2$：$5 + 15 t \equiv 1 \pmod 7$，且$15 \equiv 1$，所以$t = 3$，$c = 50$，$M = 105$。
2. 是的，根据中国剩余定理，具有这三个余数的数在模 $105$下构成一个同余类，且 $50$是其中最小的一个。
:::

::: solution exr:inc-double
1. 由@prop:pa-numerals的第一部分可知，$\mathsf{Q} \vdash \bar{n} + \bar{n} = \overline{2n}$。根据等式规则，$\mathsf{Q} \vdash y = \bar{n} + \bar{n} \leftrightarrow y = \overline{2n}$对变量$y$成立，而${\forall}\mathrm{I}$得出该结论。
2. 这是@prop:pa-numerals的第四部分。
3. 使用一个序列 $a_0, \dots, a_{x + 1}$ 和 $a_i = F_i$：
$$ \begin{aligned} \exists c \, \exists d \; \Bigl( &B(c, d, 0, 0) \wedge B(c, d, \bar{1}, \bar{1}) \\ &\wedge \forall i < x \; \exists u < S(c) \; \exists w < S(c) \; \bigl( B(c, d, i, u) \wedge B(c, d, S(i), w) \wedge B(c, d, S(S(i)), u + w) \bigr) \\ &\wedge B(c, d, x, y) \Bigr) . \end{aligned} $$
:::

::: solution exr:inc-formula-codes
1. 运行@alg:inc-decode。第1步用@prop:inc-coding-injective的第2部分检验该数是不是码。每一步都会终止，因此该算法总能给出判定。
2. 解码这个数，然后通过对其构造的递归方式计算自由变量，并在没有自由变量时回答“是”。
3. 计算八条公理的哥德尔数，然后比较。根据@prop:inc-coding-injective的第3部分，一个数属于公理集合，当且仅当它是这八个数之一。
:::

::: solution exr:inc-con-pa
1. 若$T \vdash \bot$，则由${\neg}\mathrm{I}$得$\mathsf{PA} \vdash \neg \neg \mathrm{Con}_{\mathsf{PA}}$，因而$\mathsf{PA} \vdash \mathrm{Con}_{\mathsf{PA}}$。这与@thm:inc-second矛盾，因为$\mathsf{PA}$是自洽的。
2. 设$\varphi(x) = \mathrm{Prf}_{\mathsf{PA}}(x, \bar{4})$。由于$\neg \mathrm{Con}_{\mathsf{PA}}$是$\neg \neg \exists x \, \varphi(x)$，所以$T \vdash \exists x \, \varphi(x)$。没有一个$n$是$\bot$从$\mathsf{PA}$出发的推导的编码，因此对每个$n$，$\mathsf{Q} \vdash \neg \varphi(\bar{n})$。
3. 否：$\mathsf{PA}$是一致的，所以$\neg \mathrm{Con}_{\mathsf{PA}}$在$\mathfrak{N}$中为假。因此$T$是一致的，包含$\mathsf{Q}$，有可判定的公理集，但不是$\omega$一致的。一致性不能推出$\omega$一致性，@thm:inc-first的第2部分也不适用于$T$。
:::

::: solution exr:inc-compute
1. 官方字符串是$\forall v_0 \, \neg = S v_0 \, 0$，数字为$\langle 7, 17, 2, 9, 13, 17, 12 \rangle = 2^8 \cdot 3^{18} \cdot 5^3 \cdot 7^{10} \cdot 11^{14} \cdot 13^{18} \cdot 17^{13}$。它有$73$位数字，以$148\,124\,492\,391$开头。解码返回公理。
2. $\mathrm{num}(0) = 2^{13} = 8192$，$\mathrm{num}(1) = 2^{14} \cdot 3^{13}$。当$n = 0, \dots, 5$时，位数分别为$4, 11, 20, 32, 47, 62$。
3. 该算法返回$d = 120$和$c = 1\,041\,664\,367\,186$。这两组数据均表示该序列。证明使用了$d = s!$，其数值远大于此处所需。
:::

::: solution exr:inc-beta-lcm
1. 设$d$是$1, \dots, s$的最小公倍数。如果素数$p$整除$m_i$和$m_j$，且$i < j$，那么如前所述，$p$整除$j - i$，因此$p \leq s$，且$p$整除$d$。于是$p$整除$m_i - (i + 1) d = 1$，这是错误的。另外，$a_i \leq s \leq d < m_i$。证明的其余部分不变。
2. 模是$4, 7, 10, 13$。项$\beta(c, 3, 0) = 1$要求$c$为奇数，而$\beta(c, 3, 2) = 0$要求$10$整除$c$。没有$c$能同时满足这两个条件。
:::

::: solution exr:inc-diagonal-parameters
重命名变量，使得$x$与$y$不同于$z_1, \dots, z_j$，且$x$不出现在$\psi$中。对于一个自由变量属于$x, z_1, \dots, z_j$的公式$m$，令$\mathrm{diag}(m)$为将$\bar{m}$代入该公式中所有自由出现的$x$后的公式编号，否则令$\mathrm{diag}(m) = 0$。有一个程序可以计算它，因此公式$\mathrm{Diag}$表示该函数。设$\chi_0(x, z_1, \dots, z_j) = \exists y \, (\mathrm{Diag}(x, y) \wedge \psi(y, z_1, \dots, z_j))$、$m = \ulcorner \chi_0 \urcorner$和$\chi = \chi_0(\bar{m}, z_1, \dots, z_j)$。则$\mathrm{diag}(m) = \ulcorner \chi \urcorner$且$\mathsf{Q} \vdash \forall y \, (\mathrm{Diag}(\bar{m}, y) \leftrightarrow y = \overline{\ulcorner \chi \urcorner})$。@thm:inc-diagonal证明的两条推导在$z_1, \dots, z_j$作为自由变量的情况下依然成立，因为这些推导中的规则不会绑定这些变量。
:::

::: solution exr:inc-tarski-models
1. 设$\lambda$为$\neg \mathrm{True}(y)$的一个固定点。由于$\mathfrak{M} \models \mathsf{Q}$，正确性给出$\mathfrak{M} \models \lambda \leftrightarrow \neg \mathrm{True}(\overline{\ulcorner \lambda \urcorner})$。借助$\mathrm{True}$的性质，$\mathfrak{M} \models \lambda$当且仅当$\mathfrak{M} \not\models \lambda$。
2. 这样的公式具有$\mathfrak{N}$中第1部分的性质，这是$\mathsf{Q}$的一个模型。
:::

::: solution exr:inc-th-not-listable
1. 假设一个程序列出$\operatorname{Th}(\mathfrak{N})$。对于一个数$n$，解码它。如果它不是一句话，回答否。如果是句子$\sigma$，运行该列表直到出现$\sigma$或$\neg \sigma$，由于其中必有一个成立，若出现$\sigma$，则回答是。这决定了$\mathrm{Tr}$。根据@prop:inc-representability的第2部分，公式$\theta$在$\mathsf{Q}$中表示$\mathrm{Tr}$，且由于$\mathfrak{N} \models \mathsf{Q}$，$\theta$在$\mathfrak{N}$中定义了$\mathrm{Tr}$。这与@thm:inc-tarski相矛盾。
2. 按固定顺序遍历所有数对 $(n, k)$。对每一对数，解码 $n$，并检验它是否是一个有界 $\varphi$ 的句子 $\exists x \, \varphi(x)$。若是，则根据 $\mathfrak{N} \models \varphi(\bar{k})$ 和 @alg:pa-delta-zero 做出判断，当答案为“是”时，输出 $n$。一个真实的 $\Sigma_1$ 句子具有一个见证者 $k$，因此其编号会被打印，且不再打印其他编号。
:::

::: solution exr:inc-rosser
1. 第一个断言：对$n$进行归纳。设$v + z = 0$。若$z \neq 0$，则由 Q3 得$z = S(w)$，再由 Q5 和 Q1 得$v + S(w) = S(v + w) \neq 0$，矛盾。对于$n + 1$，设$v + z = S(\bar{n})$。若$z \neq 0$，则由 Q2 得$z = S(w)$、$S(v + w) = S(\bar{n})$和$v + w = \bar{n}$。由$n$的断言可知，$w$是$\bar{0}, \dots, \bar{n}$之一，因此$z$是$\bar{1}, \dots, \overline{n + 1}$之一。第二个断言：对于$n = 0$，由 Q4 得$x + 0 = x$，故$\bar{0} \leq x$。对于$n + 1$，若$x \neq 0$，则$x = S(y)$。由$n$的断言可知，$y$是$\bar{0}, \dots, \bar{n}$之一，或对某个$v$，有$v + \bar{n} = y$，于是由 Q5 得$x = S(v + \bar{n}) = v + S(\bar{n})$。
2. 因为$\mathrm{Neg}$表示否定，所以$\mathsf{Q} \vdash R_T \leftrightarrow \forall x \, (\mathrm{Prf}_T(x, \overline{\ulcorner R_T \urcorner}) \to \exists z \, (z \leq x \wedge \mathrm{Prf}_T(z, \overline{\ulcorner \neg R_T \urcorner})))$。假设$T \vdash R_T$，其推导代码为$n$。由于$T$是一致的，因此$T \nvdash \neg R_T$，于是对每个$k$都有$\mathsf{Q} \vdash \neg \mathrm{Prf}_T(\bar{k}, \overline{\ulcorner \neg R_T \urcorner})$。设$x = \bar{n}$：一个见证$z \leq \bar{n}$是根据第1部分之一的$\bar{0}, \dots, \bar{n}$，而每一个都被驳斥。因此$T \vdash \neg R_T$，且$T$不一致。假设$T \vdash \neg R_T$，其推导代码为$n$。那么$T \nvdash R_T$，所以对每个$k$都有$\mathsf{Q}$驳斥$\mathrm{Prf}_T(\bar{k}, \overline{\ulcorner R_T \urcorner})$，且$\mathsf{Q} \vdash \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner \neg R_T \urcorner})$。取$x$与$\mathrm{Prf}_T(x, \overline{\ulcorner R_T \urcorner})$。由第1部分可知，$x$是$\bar{0}, \dots, \bar{n}$之一，该选项被驳斥，或为$\bar{n} \leq x$，然后$z = \bar{n}$是一个见证。因此$\mathsf{Q} \vdash R_T$，且$T$不一致。
:::

::: solution exr:inc-godel-paper
这篇论文在建立在自然数上的类型系统中进行，而不是在$\mathcal{L}_A$中。它给基本符号赋予从$1$到$13$的奇数，给变量赋予大于$13$的质数的幂。序列$n_1, \dots, n_k$得到编号$2^{n_1} \cdot 3^{n_2} \cdots p_k^{n_k}$，其中指数为$n_i$：每个符号的编号至少为$1$，因此不会丢失信息。一个证明就是公式的有限序列，以这些公式的编码所组成的序列来编码。接着，由递归和有界量词，一层层定义下去，依次定义整除、质数以及序列上的运算。再接着定义变量、公式、代入、公理、直接推论，以及“$x$是$y$的证明”这一关系。最后一个定义是“$y$可证”，它加入了关于$x$的无界量词。
:::

::: solution exr:inc-smith
D1 是 @sec:inc-statements中的第一项。它仅使用 $\mathrm{Prf}_T$表示 $T$在 $\mathsf{Q}$中的导出，因此对每个包含 $\mathsf{Q}$的 $T$都成立。D3 是 D1 在 $T$内部的应用：它要求 $T$证明每一个真实的 $\Sigma_1$句子都是可证的。该事实的证明是关于公式构造的归纳，而在 $T$内则变为归纳公理的使用。$\mathsf{Q}$没有归纳公理，这就是为什么 @prop:inc-derivability-conditions要求 $T$包含 $\mathsf{PA}$的原因。
:::
