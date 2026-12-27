---
title: 练习
---

::: exercise exr:rice-index-sets {level=1}
下列哪些集合是索引集：$\{ e : \varphi_e(3) = 5 \}$、$\{ e : P_e \text{ has } 10 \text{ instructions} \}$、$\{ e : W_e \text{ is finite} \}$？其中哪些是可判定的？
:::

::: exercise exr:rice-pcp-small {level=1}
给出$\frac{1}{111}, \frac{10111}{10}, \frac{10}{0}$的一个匹配。证明$\frac{ab}{aba}, \frac{ba}{b}$没有匹配。
:::

::: exercise exr:rice-decidable-reduces {level=1}
设$A$可判定，且$\emptyset \ne B \ne \mathbb{N}$。证明$A \le_m B$。由此推出$A \le_m K$。
:::

::: exercise exr:rice-one-matrix {level=2}
证明单个$3 \times 3$矩阵$A$的死亡性是可判定的：存在某个$k$使$A^k = 0$，当且仅当$A^3 = 0$。
:::

::: exercise exr:rice-constant {level=2}
用两种方法证明$\{ e : \varphi_e \text{ is total and constant} \}$不可判定：一次使用@sec:rice-programs中的函数$g$，另一次使用@thm:rice-rice。
:::

::: exercise exr:rice-pcp-bound {level=2}
证明：不存在一个处处可计算的函数$b$，具有如下性质：对于后对应问题的每个有匹配的实例，若用$n$个字母表示，则该实例有一个至多含$b(n)$个骨牌的匹配。
:::

::: exercise exr:rice-semi-thue {level=2}
不借助波斯特的论证，证明半图厄系统的问题“$x \Rightarrow^* y$？”不可判定。
:::

::: exercise exr:rice-satisfiable {level=2}
证明没有任何程序能判定一阶句子是否有模型，也没有任何程序能列出有模型的句子。使用@thm:rice-church和@prop:henk-listable。
:::

::: exercise exr:rice-k-complete {level=3}
设对某个$a$有$A = W_a$。证明$A \le_1 K$。像@prop:rice-k-k0中那样使用 s-m-n 定理。
:::

::: exercise exr:rice-rice1953 {level=4 source=rice1953}
赖斯为集合的类$\mathcal{C}$陈述了他的定理：集合$\{ e : W_e \in \mathcal{C} \}$可判定，仅当它是$\emptyset$或$\mathbb{N}$。从@thm:rice-rice推出这一点。然后给出一个类$\mathcal{C}$，使该证明得到$K \le_1 \mathbb{N} \setminus \{ e : W_e \in \mathcal{C} \}$。
:::

::: exercise exr:rice-post1946 {level=4 source=post1946}
波斯特对由两个字母组成的骨牌证明了他的定理。从@thm:rice-pcp推出这一点：把字母$c_1, \dots, c_m$编码为单词$0 1^i$，并证明编码后的实例有匹配当且仅当原实例有匹配。
:::

::: exercise exr:rice-compute {level=2 compute=true}
使用包`examples/F5/reduce`。

1. 对@fig:rice-pcp的实例运行`Search`；再对其前三个骨牌、以$30$为界运行一次。
2. 为空白带上的二状态忙碌海狸构造`FromTM`。检查它包含$18$个骨牌，并检查在固定第一个骨牌时，`Search`能找到一个由$35$个骨牌组成的匹配。在字母$\#$处切开它的单词，再把各块与运行的轨迹作比较。
3. 应用`ToPCP`并再次搜索。这个匹配有多少个骨牌和字母？
4. 在`ThueFromTM`上运行`Derive`，输入取自$[A]$，并计数步骤。
:::

::: exercise exr:rice-lean {level=2 lean=true}
在 Lean 中证明性质“代码在输入$0$时返回$0$”是不可计算的：`¬ComputablePred fun c : Nat.Partrec.Code => (0 : ℕ) ∈ c.eval 0`。对代码`Code.zero`和`Code.succ`使用`ComputablePred.rice₂`。
:::

::: lean exr:rice-lean
:::
