---
title: 布尔代数
---

F1中的逻辑定律和F1中的集合定律是同一组定律，只是符号不同：用$\wedge$对应$\cap$，用$\vee$对应$\cup$，用$\neg$表示补。G. 布尔在1854年把逻辑当作类的代数 [@boole1854]，如今这组共同的结构称为布尔代数。本节给出公理、四个例子以及由此推出的定律。

## 公理

::: definition def:bool-algebra (布尔代数)
一个**布尔代数**是一个集合$B$，带有运算$\vee$（并）、$\wedge$（交）和$a \mapsto a'$（补），以及两个元素$0 \neq 1$，且满足 0 ≠ 1，使得对所有$a, b, c \in B$：

1. $a \vee b = b \vee a$ 和 $a \wedge b = b \wedge a$；
2. $a \vee (b \wedge c) = (a \vee b) \wedge (a \vee c)$ 和 $a \wedge (b \vee c) = (a \wedge b) \vee (a \wedge c)$；
3. $a \vee 0 = a$ 和 $a \wedge 1 = a$；
4. $a \vee a' = 1$ 和 $a \wedge a' = 0$。
:::

::: lean def:bool-algebra
:::

这些公理接近E. V. 亨廷顿在1904年给出的公理 [@huntington1904]。结合律不在其中，因为它可由其他公理推出（@exr:bool-huntington）。每条公理都成对出现，每对中的第二条是把第一条中的$\vee$与$\wedge$互换、并把$0$与$1$互换得到的。因此，同样的互换会把每条由公理推出的定律变成另一条定律，证明也相应互换。这就是对偶原理。

## 例子

1. 非空集合$X$的幂集$\mathcal{P}(X)$，带有$\cup$、$\cap$、补集$A' = X \setminus A$、$0 = \varnothing$和$1 = X$。这些公理就是F1中的集合定律。
2. 集合$\mathbf{2} = \{0, 1\}$，带有$a \vee b = \max(a, b)$、$a \wedge b = \min(a, b)$和$a' = 1 - a$。在把$\varnothing$映射到0、$X$映射到1的双射下，它同构于只有一个元素的集合$X$的幂集$\mathcal{P}(X)$。
3. $\mathbb{N}$的子集$A$中，满足$A$或$\mathbb{N} \setminus A$为有限的那个集合，配备$\mathcal{P}(\mathbb{N})$中的运算。这类集合的并、交和补仍是这类集合（@exr:bool-finite-cofinite）。
4. 等价意义下的公式，也就是我们现在要建立的对象。

设$V$为一组变量，$F_V$为在$V$中变量的公式集合。逻辑等价是$F_V$上的一个等价关系；记$[\varphi]$为$\varphi$的类，$\mathcal{L}_V$为商集（@def:quotient-set）。

::: proposition prop:bool-lindenbaum (林德鲍姆代数)
运算$[\varphi] \vee [\psi] = [\varphi \vee \psi]$、$[\varphi] \wedge [\psi] = [\varphi \wedge \psi]$和$[\varphi]' = [\neg \varphi]$在$\mathcal{L}_V$上是良定义的。借助$0 = [\bot]$和$1 = [\neg \bot]$，它们使$\mathcal{L}_V$成为一个布尔代数。
:::

::: proof
若$\varphi \equiv \varphi_1$且$\psi \equiv \psi_1$，则$\varphi \vee \psi \equiv \varphi_1 \vee \psi_1$，因为析取式的值只取决于其各部分的值；对$\wedge$和$\neg$也一样。所以结果的类不依赖于所选的代表。每条公理都是公式间的等价关系，例如$\varphi \wedge \neg \varphi \equiv \bot$，并且每条都由真值表推出。最后是$\bot \not\equiv \neg \bot$。
:::

::: lean prop:bool-lindenbaum
:::

这是$V$的**林德鲍姆代数**。对于$V = \{p, q\}$，它有16个元素，对应两个变量的每一个布尔函数（@fig:bool-lindenbaum）。

::: figure fig:bool-lindenbaum {fig=f2-bool-lindenbaum width=0.8}
$\mathcal{L}_{\{p, q\}}$的16个元素，每类对应一个公式，按表格中值为1的行数分为五个等级。当$\varphi \models \psi$成立且$\psi$的表格比上方表格多一个1时，连接$[\varphi]$到$[\psi]$。底部是$[\bot]$，顶部是$[\neg \bot]$。
:::

## 顺序与法则

::: proposition prop:bool-laws (布尔代数的定律)
在每一个布尔代数中，对所有 $a, b, c$：

1. $a \vee a = a$ 和 $a \wedge a = a$；
2. $a \vee 1 = 1$ 和 $a \wedge 0 = 0$；
3. $a \vee (a \wedge b) = a$ 和 $a \wedge (a \vee b) = a$；
4. 若$a \vee b = 1$且$a \wedge b = 0$，则$b = a'$；所以$a'' = a$、$0' = 1$和$1' = 0$；
5. $(a \vee b) \vee c = a \vee (b \vee c)$ 和 $(a \wedge b) \wedge c = a \wedge (b \wedge c)$；
6. $(a \vee b)' = a' \wedge b'$ 和 $(a \wedge b)' = a' \vee b'$。
:::

::: proof
由对偶性，我们证明每一项的前半部分。(1) $a = a \vee 0 = a \vee (a \wedge a') = (a \vee a) \wedge (a \vee a') = (a \vee a) \wedge 1 = a \vee a$。(2) $a \vee 1 = (a \vee 1) \wedge (a \vee a') = a \vee (1 \wedge a') = a \vee a' = 1$。(3) $a \vee (a \wedge b) = (a \wedge 1) \vee (a \wedge b) = a \wedge (1 \vee b) = a \wedge 1 = a$，由 (2) 得出。(4) 我们有
$$ b = b \wedge (a \vee a') = (b \wedge a) \vee (b \wedge a') = (a \wedge a') \vee (b \wedge a') = (a \vee b) \wedge a' = 1 \wedge a' = a'. $$
元素$a'$和$a$满足$a' \vee a = 1$和$a' \wedge a = 0$，所以$a = a''$。又由$0 \vee 1 = 1$、$0 \wedge 1 = 0$可得$1 = 0'$。（5）就是@exr:bool-huntington。（6）由（4），只需证明$(a \vee b) \vee (a' \wedge b') = 1$和$(a \vee b) \wedge (a' \wedge b') = 0$。由（2）、（5）和分配律，第一个是$(a \vee b \vee a') \wedge (a \vee b \vee b') = 1 \wedge 1$，第二个是$(a \wedge a' \wedge b') \vee (b \wedge a' \wedge b') = 0 \vee 0$。
:::

::: lean prop:bool-laws
:::

当$a \wedge b = a$时，定义$a \leq b$。由（3），这当且仅当$a \vee b = b$时成立。这是一个偏序：$a \leq a$由（1）成立，反对称性和传递性由交换律和（5）推出。在此序中，$a \vee b$是$a$和$b$的最小上界，$a \wedge b$是最大下界，$0$是最小元，$1$是最大元。在$\mathcal{P}(X)$中，序关系是$\subseteq$。在$\mathcal{L}_V$中，当且仅当$\varphi \models \psi$时有$[\varphi] \leq [\psi]$，因为二者都表示$\varphi \wedge \psi \equiv \varphi$。所以，林德鲍姆代数的序关系就是语义蕴含。

## 布尔环

布尔代数也是一种环，其中每个元素都是自己的平方。加法对应于集合的对称差，也对应于 F1 中的连接词$\oplus$“异或”。

::: proposition prop:bool-ring (布尔代数是环。)
在布尔代数$B$中，令$a \oplus b = (a \wedge b') \vee (a' \wedge b)$，$ab = a \wedge b$。则$(B, \oplus, \cdot, 0, 1)$是交换环，且对每个$a$，有$aa = a$和$a \oplus a = 0$。反之，在环$R$中，若对每个$a$都有$aa = a$，那么当$0 \neq 1$时，运算$a \vee b = a + b + ab$、$a \wedge b = ab$和$a' = 1 + a$使$R$成为布尔代数。
:::

::: lean prop:bool-ring
:::

证明是一系列计算（@exr:bool-ring）。在$\mathcal{P}(X)$中，加法是对称差$(A \setminus C) \cup (C \setminus A)$；在$\mathbf{2}$中，是模 2 加法。

::: check chk:bool-algebras
1. 在$\mathcal{P}(\{1, 2, 3\})$中，计算$\{1, 2\} \wedge \{2, 3\}'$和$\{1\} \oplus \{1, 2\}$。
2. 在每一个布尔代数中证明$a \wedge (a' \vee b) = a \wedge b$。
3. 在$\mathcal{L}_{\{p, q\}}$中，$[p \wedge q] \leq [p \vee q]$吗？$[p] \leq [q]$吗？
:::
