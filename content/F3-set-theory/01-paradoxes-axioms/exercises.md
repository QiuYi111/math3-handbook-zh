---
title: 练习
---

::: exercise exr:zfc-union-power {level=1}
设$A = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$和$B = \{\{\emptyset\}, \{\{\emptyset\}\}\}$。计算每个集合，并说出使其成为集合的公理。

1. $\bigcup A$，$\bigcup B$和$\bigcup \bigcup B$。
2. $A \cap B$，$A \cup B$和$A \setminus B$。
3. $\mathcal{P}(B)$ 和 $\mathcal{P}(\bigcup B)$。
:::

::: exercise exr:zfc-which-sets {level=1}
这些类中哪些是集合？对于每个集合，说出给出它的公理。对于每个真类，给出理由，用@thm:zfc-no-universal-set或其证明中的论证。

1. $\{x : x \subseteq \omega\}$.
2. $\{x : x = x\}$.
3. $\{x \in \omega : x \notin x\}$.
4. $\{x : \emptyset \in x\}$.
5. $\{x : x \in a \text{ or } x \in b\}$，对于集合$a$和$b$。
:::

::: exercise exr:zfc-formulas {level=1}
将每个陈述只写成用$\in$和$=$的公式，如@ex:zfc-abbreviations。

1. $x \subseteq y$.
2. $z = \{x, y\}$.
3. $z = \bigcup x$.
4. $z = \mathcal{P}(x)$.
:::

::: exercise exr:zfc-codes-small {level=1}
使用 @thm:zfc-ackermann。

1. 求$\{\{\emptyset\}, \{\{\emptyset\}\}\}$、$\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$和$\{\{\emptyset, \{\emptyset\}\}\}$的编码。
2. 把$d(20)$和$d(100)$写成集合，只用$\emptyset$和大括号。
3. 集合$d(0), \dots, d(15)$中哪些恰好有两个元素？
:::

::: exercise exr:zfc-no-universal {level=2}
设$A$为一个集合，且设$r_A = \{x \in A : x \notin x\}$。

1. 用罗素悖论的论证说明$r_A \notin A$。
2. 不借助康托尔定理，推出对每个集合$A$有$\mathcal{P}(A) \not\subseteq A$。
3. 再由第2部分推出@thm:zfc-no-universal-set。
:::

::: exercise exr:zfc-separation-replacement {level=2}
本题探讨@prop:zfc-replacement-separation的证明。

1. 设$A = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$并设$\varphi(x) = (x \ne \emptyset)$。选定$a$，写出证明所用的公式$\psi(x, y)$，并对每个$x \in A$及其像$F[A]$计算$F(x)$。
2. 证明选取一个满足$\varphi$的值$a$。为何不能为每个公式$\varphi$使用同一个固定集合，例如$\emptyset$？
3. 用同样的方法可证明当$A \setminus B \ne \emptyset$中采用替换而非分离时，$A \setminus B$构成一个集合。
:::

::: exercise exr:zfc-pairing-replacement {level=2}
本题延续@prop:zfc-pairing-from-replacement。

1. 证明$\mathcal{P}(\emptyset) = \{\emptyset\}$和$\mathcal{P}(\{\emptyset\}) = \{\emptyset, \{\emptyset\}\}$，在扩展性条件下成立。
2. 用$\{\emptyset\}$进行替换，可证明对每个集合$a$，$\{a\}$都是一个集合，且无需使用配对公理。
3. 在命题的证明中，当$a = b$时，像是什么？
4. 哪一个公理保证了这个证明中$\emptyset$的存在？你能说出另一个能完成同样作用的公理吗？
:::

::: exercise exr:zfc-no-loops {level=2}
使用基础公理。

1. 证明不存在满足$a, b, c$、$a \in b$、$b \in c$和$c \in a$的集合。
2. 证明不存在集合$a_1, \dots, a_n$满足$a_1 \in a_2 \in \dots \in a_n \in a_1$，对每个$n \ge 1$。
3. 证明对每个集合$x$，$x \ne \{x\}$和$x \ne \{\{x\}\}$成立。
:::

::: exercise exr:zfc-intersection {level=2}
本题延续@prop:zfc-intersection-set。

1. 证明 $\bigcap \{A, B\} = A \cap B$。
2. 证明对每个$\bigcap \mathcal{F} \subseteq X$，有$X \in \mathcal{F}$；并对每个非空的$\mathcal{F}$，有$\bigcap \mathcal{F} \subseteq \bigcup \mathcal{F}$。
3. $\bigcap \mathcal{F}$的定义公式是$\forall y \, (y \in \mathcal{F} \to x \in y)$。当$\mathcal{F} = \emptyset$时，它定义了哪个类？这个类是集合吗？
:::

::: exercise exr:zfc-hf-power-code {level=2}
设$x \in \mathrm{HF}$的码为$n = c(x)$。若$m$的每个1位在$n$中也是1位，则称$m$是$n$的一个*子掩码*。

1. 证明$y \subseteq x$当且仅当$c(y)$是$n$的子掩码。
2. 推导得 $c(\mathcal{P}(x)) = \sum 2^m$，其中求和范围为 $n$ 的子掩码 $m$。
3. 计算$\mathcal{P}(d(3))$和$\mathcal{P}(d(5))$的码值，并将第一个结果与@ex:zfc-codes对照。
:::

::: exercise exr:zfc-rank-codes {level=2 compute=true}
$H_5$的编码为$0$到$65535$，由@thm:zfc-ackermann得出。第10章表明，它们是秩至多为4的集合。集合$x$是*传递*的，如果$x$的每个元素都是$x$的子集。

1. 证明$d(n)$是传递的，当且仅当：对$n$中每个为1的位$i$，$n$中对应的位$i$也为1。
2. 使用`examples/F3/hfset`包，或使用自己的程序，列出传递集的前64个代码。
3. 数一数$H_4$和$H_5$中的传递集。
:::

::: exercise exr:zfc-singletons-proper {level=3}
设$\mathbf{S} = \{x : \exists y \; x = \{y\}\}$为所有单元素集构成的类。

1. 若$\mathbf{S}$是一个集合，则$\bigcup \mathbf{S}$将是一个包含每个集合的集合。
2. 由此推出$\mathbf{S}$是真类。
3. 同样地，证明所有恰好包含两个元素的集合构成一个真类。
:::

::: exercise exr:zfc-successors-differ {level=3}
设 $s_0 = \emptyset$ 和 $s_{n+1} = S(s_n) = s_n \cup \{s_n\}$。不使用基础公理。

1. 用强数学归纳法证明$n$，可得$s_n = \{s_0, \dots, s_{n-1}\}$，且$s_n$恰好有$n$个元素。
2. 推导出 $s_m \ne s_n$ 对于 $m \ne n$。
3. 推导出每一个归纳集都是无限的。
:::

::: exercise exr:zfc-hf-finite {level=3}
称集合 $x$ 为“第二种意义下的良有限集”，如果每个有限链 $x = y_0 \ni y_1 \ni \dots \ni y_k = y$ 上的集合 $y$ 都是有限的。你可以使用第二章中的一个事实：这样的链上的集合构成一个集合 $T(x)$，且 $T(x)$ 包含其每个元素的每个元素。

1. 证明每个$x \in \mathrm{HF}$在第二种意义下是有穷继承的。
2. 运用基础公理对集合$\{y \in T(x) : y \notin \mathrm{HF}\}$进行证明，以证得逆命题。
3. 第二部分何时使用基础公理？你能想到一个在没有基础公理的理论中的集合，其逆命题不成立吗？
:::

::: exercise exr:zfc-hf-arith {level=3}
设$x, y \in \mathrm{HF}$，其码分别为$m = c(x)$和$n = c(y)$。用$\mathbin{|}$和$\mathbin{\&}$分别表示按位或和按位与。

1. 证明 $c(x \cup y) = m \mathbin{|} n$ 和 $c(x \cap y) = m \mathbin{\&} n$。
2. 证明 $c(\{x, y\}) = 2^m \mathbin{|} 2^n$，且 $c(\bigcup x)$是$x$中各元素编码的按位或。
3. 证明 $c(S(x)) = m + 2^m$。这使用了关于 $x$ 的什么事实？
4. 计算$S(d(3))$和$\bigcup d(11)$的码。
:::

::: exercise exr:zfc-hf-foundation {level=3}
本题给出另一个证明：在$\mathrm{HF}$中，基础性成立，其中阶段$H_n$代替了编码。

1. 设$x \in \mathrm{HF}$非空，且设$n$是满足$x \cap H_n \ne \emptyset$的最小数。取$y \in x \cap H_n$。证明$y \cap x = \emptyset$。
2. 证明这个证明并没有对所有集合使用基础公理。因此，即使在一个有某个集合是自身元素的集合论中，$\mathrm{HF}$也满足基础公理。
3. 证明不存在无限序列 $x_0 \ni x_1 \ni x_2 \ni \dots$ 且满足 $x_0 \in \mathrm{HF}$。
:::

::: exercise exr:zfc-fraenkel {level=4 source=fraenkel1922}
兰兰观察到，策梅洛1908年的公理给出了各个集合$\omega, \mathcal{P}(\omega), \mathcal{P}(\mathcal{P}(\omega)), \dots$，但没有给出包含它们全体的集合。设$W_0 = \omega$、$W_{n+1} = W_n \cup \mathcal{P}(W_n)$，并令$\mathbf{M}$为某个$W_n$中的集合构成的类。在ZFC中工作。

1. 证明每一个$W_n$都是传递的：每一个$W_n$都是$W_n$的子集。
2. 证明$\mathbf{M}$包含$\omega$，且包含$\{a, b\}$、$\bigcup x$、$\mathcal{P}(x)$，以及当它包含$a$、$b$和$x$时，也包含$x$的每一个子集。因此，在$\mathbf{M}$中，分离性、配对性、并集、幂集和无穷性成立。延伸性、基础性和选择性也在其中成立，此点可予以信任。
3. 由数学归纳法证明 $\mathcal{P}^n(\omega) \notin W_n$。
4. 推得集合$\{\mathcal{P}^n(\omega) : n \in \omega\}$不在$\mathbf{M}$中，因此在$\mathbf{M}$中替换失败。
:::

::: exercise exr:zfc-mirimanoff {level=4 source=mirimanoff1917}
如果某集合的每个下降链$x = x_0 \ni x_1 \ni x_2 \ni \dots$都是有限的，米里曼诺夫就称它为*普通的*；如果存在某个这样的无限链，就称它为*非凡的*。

1. 证明：普通集合中的每一个元素都是普通的，且所有元素都为普通的集合本身也是普通的。
2. 假设普通集合构成一个集合$\Omega$。证明$\Omega$是普通集合，并从$\Omega \in \Omega$导出矛盾。这是米里曼诺夫悖论。
3. 证明在基础公理下每个集合都是普通的，因此$\Omega$就是类$\mathbf{V}$。那么本节中的哪个定理在第2部分得到了重新证明？
:::
