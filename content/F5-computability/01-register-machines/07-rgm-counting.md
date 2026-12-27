---
title: 函数比程序多
---

一个程序是有限的指令列表，每条指令至多由两个数给出。因此，程序可以按自然数逐一列出，而从$\mathbb{N}$到$\mathbb{N}$的函数却不能这样列出。本节给程序编号并得出结论：大多数函数是不可计算的，而且对角线论证指出其中一个具体函数。

## 给程序编号

每个数对应唯一的指令编号：
$$ \#\mathrm{halt} = 0, \qquad \#\mathrm{inc}(r) = 2r + 1, \qquad \#\mathrm{dec}(r, k) = 2\pi(r, k) + 2. $$
每个数都恰好对应唯一一条指令：$0$是 halt 指令，奇数$2r + 1$对应$\mathrm{inc}(r)$，偶数$c \ge 2$对应$\mathrm{dec}(\pi_1(\tfrac{c - 2}{2}), \pi_2(\tfrac{c - 2}{2}))$，因为$\pi$是双射。程序$I_1, \dots, I_n$的编号是$\operatorname{code}(\# I_1, \dots, \# I_n)$，其中@thm:rgm-sequence-coding。

::: proposition prop:rgm-numbering (程序的编号) {lean="none: the proof needs the sequence coding, which this library has not stated yet"}
每个自然数$e$都恰好是一个程序的编号，该程序记作$P_e$。映射$e \mapsto P_e$和$P \mapsto$（取编号）都由算法给出。
:::

::: proof
从程序到数的映射是两个双射的复合：先由$\#$把指令列表映射为数列表，再由$\operatorname{code}$把数列表映射为数。两者都由@sec:rgm-coding中的算法计算，它们的逆映射也是如此。
:::

我们用$\varphi^{(k)}_e$表示由$P_e$计算的、具有$k$个参数的部分函数$\varphi^{(k)}_{P_e}$，并用$\varphi_e$表示$\varphi^{(1)}_e$。数字$e$是$\varphi_e$的一个*索引*。最初的程序都很短。$P_0$是空程序，$P_1$是$\mathrm{halt}$，而$P_2$是$\mathrm{inc}(0)$，它计算常数$1$。$P_{22}$是$\mathrm{dec}(0, 1)$，即循环程序，而$P_{24}$是$\mathrm{dec}(1, 0), \mathrm{inc}(0)$，它计算$x$的符号：当$x = 0$时为$0$，当$x > 0$时为$1$。包中的函数`ProgramOf`和`ProgramCode`计算这两个映射。

## 大多数函数都是不可计算的。

::: theorem thm:rgm-uncomputable-exists (存在不可计算的函数)
1. 可计算函数$\mathbb{N} \rightharpoonup \mathbb{N}$只有可数多个，而函数$\mathbb{N} \to \{ 0, 1 \}$有不可数多个。因此，有些函数$\mathbb{N} \to \{ 0, 1 \}$是不可计算的，$\mathbb{N}$的某些子集是不可判定的。
2. 函数$d \colon \mathbb{N} \to \{ 0, 1 \}$由下式给定：
$$ d(e) = \begin{cases} 1 & \text{if } \varphi_e(e) \downarrow \text{ and } \varphi_e(e) = 0, \\ 0 & \text{otherwise} \end{cases} $$
是全函数，且不可计算。因此，集合$D = \{ e : \varphi_e(e) \downarrow \text{ and } \varphi_e(e) = 0 \}$（满足$\chi_D = d$）是不可判定的。
:::

::: proof
1. 每个一元可计算函数都是某个$e$的$\varphi_e$，因此$e \mapsto \varphi_e$把$\mathbb{N}$映满可计算函数集合，所以可计算函数是可数的。函数$\mathbb{N} \to \{ 0, 1 \}$是$\mathbb{N}$的子集的指示函数，根据@thm:cantor-diagonal，这样的函数有不可数多个。可数集不能包含不可数集，所以这些函数中有些是不可计算的。
2. 函数$d$是全函数，因为每种情况都给出一个值。设$e$为任意一个数。若$\varphi_e(e)$有定义且等于$0$，则$d(e) = 1 \neq \varphi_e(e)$；否则$d(e) = 0$，而$\varphi_e(e)$未定义或与$0$不同。在两种情况下，$d$和$\varphi_e$在$e$处不同，因此$d \neq \varphi_e$。由于$e$是任意数，故$d$不可计算。
:::

::: lean thm:rgm-uncomputable-exists
:::

第2部分的证明是F1的康托尔对角线论证，作用于可计算函数的列表$\varphi_0, \varphi_1, \varphi_2, \dots$。@fig:rgm-counting显示了它的前几行。值$d(e)$取自第$e$行的对角单元并加以改变，使$d$在第$e$列上不同于第$e$行。

::: figure fig:rgm-counting {fig=f5-rgm-counting width=1.0}
程序$P_e$，其中$e = 0, \dots, 9$、$22$和$24$，在输入$0$到$3$以及输入$e$本身的输出；向上箭头表示运行永不终止。对角函数$d$在$\varphi_e(e) = 0$时取$1$，其余情况取$0$，因此$d$在输入$e$处与第$e$行的函数不同，该处为阴影单元。
:::

为什么程序不能通过在$e$上运行$P_e$来计算$d$？它可以开始运行；如果运行终止，就能读出答案。如果运行不终止，程序就永远等待，始终不给出答案$0$。要计算$d$，就必须事先知道运行是否终止。第6章证明没有程序能做到这一点：使$P_e$在$e$上终止的那些$e$构成的集合也不可判定。图中能确定全部十二行，是因为其中每个不终止的运行都会重复一个配置，而图中的程序能检测到这种重复。@sec:rgm-computable表明这一检验并非对每次运行都有效。

第1部分比第2部分说得更多：可计算函数是不可数集合中的可数部分，所以从基数看，几乎没有函数是可计算的。但第1部分没有指出任何函数，第2部分指出了。数学家遇到的函数，例如本章的和、积与素数，都是可计算的，因为它们由规则定义。第6章和第7章在自然问题中找出不可计算的函数，例如程序是否终止，或两个程序是否计算同一函数。

::: check chk:rgm-counting
1. 哪些指令带有数字$3$、$4$和$8$？
2. $P_3$和$P_4$分别是什么？它们各自计算什么一元函数？
3. 为何第2部分的证明并未说明函数$e \mapsto \varphi_e(e) + 1$是不可计算的？该函数在何处未定义？
:::
