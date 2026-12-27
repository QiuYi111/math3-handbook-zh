---
title: 答案与解法
---

## 自我检测

::: answer chk:tdeg-m-degrees
1. 是的，这两个集合都是可判定的，且都不是$\emptyset$或$\mathbb{N}$，因此@prop:tdeg-m-order的第3部分给出了双向归约。
2. 不。$\overline{K} \le_m K \oplus \overline{K}$，由$x \mapsto 2x + 1$给出，所以$\overline{K}$会由@prop:cenum-union成为可枚举集。
3. 归约需要$B$的一个成员$b$和一个非成员$c$。对于$B = \emptyset$，不存在$b$；对于$B = \mathbb{N}$，不存在$c$。
:::

::: answer chk:tdeg-creative
1. 两者都不是。生成集不是可枚举集，而这两个集合都是可枚举集。
2. 在$p(e) \in \mathrm{Thm}_T$的情况下：则$d \in B$，所以$T$也证明了$\neg \alpha(\bar{d})$以及$\alpha(\bar{d})$。
3. 每个$W_{g^k(e)}$位于$Y$内部，所以$p(g^k(e))$在$W_{g^k(e)}$外部，且该集合对每一个$j < k$都包含$p(g^j(e))$。
:::

::: answer chk:tdeg-myhill
1. $h(2n) = 2n + 1$，以及$h(2n + 1) = 2n$。
2. 证明链$x_0, x_1, \dots$没有重复要用到它。没有它，链可能在$h$的值域内循环，过程就永不结束。
3. 不，因为可计算同构是一种将$\{ 0 \}$映射到$\{ 0, 1 \}$的双射，而一个元素的集合无法与两个元素的集合建立双射。
:::

::: answer chk:tdeg-simple
1. 否：它的补集是有限的。
2. 标杆在$2e = 4$处，$e = 2$只能放弃大于$4$的数。大于$4$的最小偶数是$6$。
3. 是的。$S \cup F$是可枚举的，其补集$\overline{S} \setminus F$是无限的，且每一个无限的$W_e$都与$S$相交，因此它与$S \cup F$相交。
:::

::: answer chk:tdeg-degrees
1. 是：判断$K$的 oracle 程序向$\overline{K}$问同一个问题，再把答案反过来，反之亦然。否：$K$和$\overline{K}$由@sec:tdeg-m-degrees可知是 m-不可比较的。
2. 值$1 - y$只有在$y \le 1$时才是比特。第2步的规则给出一个比特，它在每个$y$处都与$y$不同。
3. 该证明并未说明这一点。每位都是在答案为$\emptyset'$时确定的，而可枚举构造不能询问$\emptyset'$。@sec:tdeg-friedberg-muchnik解决了这个问题。
:::

::: answer chk:tdeg-friedberg-muchnik
1. @alg:tdeg-friedberg-muchnik的第3步不查看较低要求的运行情况。$R_0$把$1$放在$R_1$的限制$4$之下，因此$R_1$的运行可能已经改变，而该规则在每种情况下都会初始化$R_1$。
2. 位于某个$R_j$的限制$r_j$之下、且读取$R_i$自身集合的见证，在进入时可能改变$R_j$的运行。新的见证位于所有限制之上，且没有其他要求占用它。
3. $R_0$。没有更高优先级的要求，所以没有要求会初始化它。
:::

::: answer chk:tdeg-structure
1. 是，由@thm:tdeg-sacks和$\mathbf{0} < \mathbf{a}$得出。
2. 不。若$\mathbf{a} = \mathbf{0}'$，则可枚举度$\mathbf{b} \le \mathbf{0}'$同时位于两者之下，且$\mathbf{b} > \mathbf{0}$。
3. 是，由分裂定理取$\mathbf{b} = \mathbf{0}'$得到。两部分都严格低于$\mathbf{0}'$：若一部分等于$\mathbf{0}'$，另一部分就在它之下，两者就可比较了。
:::

## 练习题

::: solution exr:tdeg-antisymmetric
不。设$f(0) = 1$、$f(1) = 0$，且当$x \ge 2$时$f(x) = x$。则$f$是一一的，它把$\{ 0 \}$归约到$\{ 1 \}$，把$\{ 1 \}$归约到$\{ 0 \}$。这两个集合不同。所以$\le_m$只是一个预序，而 m-度是等价类。
:::

::: solution exr:tdeg-k-join
$x \mapsto 2x$把$K$归约到$K \oplus K$。由@prop:tdeg-m-order的第2部分取$f = g$，得到$h(2x) = h(2x + 1) = x$，它把$K \oplus K$归约到$K$。接着，$x \mapsto 2x + 1$把$\overline{K}$归约到$K \oplus \overline{K}$，所以由@prop:cenum-union和@prop:cenum-k-ce，这个集合不是可枚举的。而$x \mapsto 2x$把$\overline{K}$归约到$K \oplus \overline{K}$的补集，所以补集也不是可枚举的。
:::

::: solution exr:tdeg-finite-simple
两种情况都不行。若$S$可判定，则$\overline{S}$是可枚举的（@thm:cenum-complement）。若$\overline{S}$也是无限的，它就是$\overline{S}$中的无限可枚举集。有限集是可判定的。
:::

::: solution exr:tdeg-zero-degree
可判定集的 oracle 程序可以忽略其 oracle，所以可判定集对每个集合都$\le_T$。这三个集合都可判定，所以每个都$\equiv_T \emptyset$，并属于$\mathbf{0}$。由@prop:tdeg-m-order的第3部分，它们的 m-度是$\{ \emptyset \}$、$\{ \mathbb{N} \}$和第三个。
:::

::: solution exr:tdeg-m-not-one
$f(0) = 0$ 和 $f(x) = 2$ 对于 $x \ne 0$ 能将 $\{ 0 \}$ 归约到 $\{ 0, 1 \}$。$g(0) = g(1) = 0$ 和 $g(x) = 1$ 对于 $x \ge 2$ 能将 $\{ 0, 1 \}$ 归约到 $\{ 0 \}$。一个一一对应的关系将 $\{ 0, 1 \}$ 归约到 $\{ 0 \}$ 会将 $0$ 和 $1$ 映射到 $\{ 0 \}$ 中两个不同的成员。
:::

::: solution exr:tdeg-diagonal-creative
设 $D = \{ e : \varphi_e(e) = 0 \}$。它是可计算的：运行 $P_e$在 $e$上，并等待输出 $0$。由 s-m-n 定理，存在一个全可计算的 $g$，使得 $P_{g(e)}$在任意输入下，运行 $P_e$在 $e$上，然后输出 $0$。因此 $\varphi_{g(e)}(g(e)) = 0 \iff e \in K$，故 $K \le_m D$。@prop:tdeg-k-creative的第二部分使 $D$具有创造性。
:::

::: solution exr:tdeg-productive
$\overline{K}$ 由 @prop:tdeg-k-creative 的第一部分产生。根据 s-m-n 定理，取 $g$ 使得 $P_{g(e)}$ 在任意输入下运行 $P_e$ 在 $e$ 上。然后 $W_{g(e)} = \mathbb{N}$ 若 $e \in K$ 成立，$W_{g(e)} = \emptyset$ 若不成立，因此 $g$ 将 $\overline{K}$ 归约到 $E$。取 $h$ 使得 $P_{h(e)}$ 在 $x$ 上运行 $P_e$ 在 $e$ 上持续 $x$ 步，若运行已终止则循环，否则终止。若 $e \notin K$，则 $\varphi_{h(e)}$ 是全定义的。若 $P_e$ 在 $e$ 上经过 $t$ 步后终止，则 $\varphi_{h(e)}(x)$ 在 $x \ge t$ 上未定义。因此 $h$ 将 $\overline{K}$ 归约到 $\mathrm{Tot}$。@prop:tdeg-k-creative 的第二部分完成证明。
:::

::: solution exr:tdeg-join-lub
$A \le_T A \oplus B$：要判定$x \in A$，就问$2x$。同样地，$B \le_T A \oplus B$可通过$2x + 1$。令$A, B \le_T C$。要用判据$C$判定$z \in A \oplus B$，把$z = 2x$或$z = 2x + 1$写出来，并对$x$中的$A$或$B$运行判据程序。于是$A \oplus B \le_T C$。这也表明$\deg(A) \vee \deg(B)$不依赖于在其度中选取哪个$A$和$B$。
:::

::: solution exr:tdeg-simple-intersection
$S_1 \cap S_2$是可枚举集：列出两个集合，并在每个数同时出现在两个列表中时取该数。其补集包含$\overline{S_1}$，因此是无限的。设$W_e$为无限集。若$W_e \cap S_1$是有限集$F$，则$W_e \setminus F$将是包含于$\overline{S_1}$中的无限可枚举集。所以$W_e \cap S_1$是无限可枚举集，且与$S_2$相交。因此$W_e$与$S_1 \cap S_2$相交。
:::

::: solution exr:tdeg-above-uncountable
设 $\mathbf{a} = \deg(A)$。对每个 $X \subseteq \mathbb{N}$，$A \le_T A \oplus X$，因此 $\deg(A \oplus X) \ge \mathbf{a}$。另外 $X \le_T A \oplus X$。所以由 @prop:tdeg-uncountable，每个度 $\mathbf{d}$ 只对可数多个 $X$ 是 $\deg(A \oplus X)$。若仅有可数多个度位于 $\mathbf{a}$ 之上，则所有 $X$ 的集合将是可数个可数集的并集，违背 @thm:cantor-power-set 和 @prop:card-countable-union。
:::

::: solution exr:tdeg-injury-bound
$R_i$最多与每位证人互动一次。它仅在初始化后获得新的证人，而初始化仅发生在某位$R_j$与$j < i$交互时。我们通过归纳法证明：对每一个$i$，$R_i$最多作用$2^i$次。设$i \ge 0$，并假设这对所有$j < i$成立。那么$R_i$至多有$1 + \sum_{j < i} 2^j = 2^i$个证人，因此它最多作用$2^i$次。对于$i = 0$，该和为空，因此$R_0$最多作用一次。在@sec:tdeg-friedberg-muchnik的运行过程中，$R_0, \dots, R_3$分别作用$1$、$2$、$3$和$2$次。
:::

::: solution exr:tdeg-independent
使用要求 $R_n$: $\chi_{A_i} \ne \varphi^{A_j}_e$，其中 $n$ 通过配对函数（@alg:rgm-pair）将三元组 $(i, j, e)$ 以 $i \ne j$ 编码。为每个 $k$ 保持一个字符串 $\sigma_k$；所有字符串初始为空，且在每一步中仅有有限个非空。在第 $n$ 步，令 $x = |\sigma_i|$，并询问 $\emptyset'$ 是否存在某个 $\tau'$ 扩展 $\sigma_j$ 且具有定义的 $\varphi^{\tau'}_e(x)$。然后按照 @alg:tdeg-kleene-post 的方式操作，以 $\sigma_i$ 作为自己的字符串，以 $\sigma_j$ 作为另一个字符串。每个 $i$ 是无穷多个要求的自身索引，因此 $\sigma_i$ 持续增长。@thm:tdeg-kleene-post 的证明表明 $R_n$ 得到满足，且每个 $A_i \le_T \emptyset'$ 均成立。
:::

::: solution exr:tdeg-relative
构建$A_0$和$B_0$如同@alg:tdeg-kleene-post所示，但让对手为$\varphi^{C \oplus \tau}_e$。在这种运行中，关于$2z$的问题得到答案$C$，关于$2z + 1$的问题得到答案$\tau(z)$。当前步骤1的问题形式为$\exists \tau' \, \exists t \, D$，其中$D$可在$C$内判定。因此，这些问题集合是$C$中的可枚举集，且$C'$通过@thm:ahier-jump的第3部分回答它。设$A = C \oplus A_0$和$B = C \oplus B_0$。则有$C \le_T A \le_T C'$和$C \le_T B \le_T C'$。若$A \le_T B$，则存在$e$使得$\chi_{A_0} = \varphi^{C \oplus B_0}_e$成立，这与$e$的要求相矛盾。情形$B \le_T A$也相同。
:::

::: solution exr:tdeg-effective-inseparable
根据s-m-n定理，存在一个总可计算的$q$，使得$P_{q(a, b)}$在$x$的列表上轮流处理$W_a$和$W_b$，并等待$x$。若$x$先出现在$W_a$中，则输出$1$；若先出现在$W_b$中，则输出$0$。令$d = q(a, b)$。若$d$先出现在$W_a$中，则$\varphi_d(d) = 1$，因此$d \in B \subseteq W_b$，与$W_a \cap W_b = \emptyset$矛盾。若$d$先出现在$W_b$中，则$\varphi_d(d) = 0$，因此$d \in A \subseteq W_a$，同样矛盾。所以$d \notin W_a \cup W_b$。若一个可判定的$D$具有$A \subseteq D$和$B \cap D = \emptyset$，取$W_a = D$和$W_b = \overline{D}$（@thm:cenum-complement）。则$q(a, b) \notin D \cup \overline{D} = \mathbb{N}$，这是错误的。
:::

::: solution exr:tdeg-post1944
设$S$为超简单集。假设一个无限的可枚举集$W_e$包含于$\overline{S}$中。设$D_n$持有$W_e$的第$n$个元素。这些单点互不相交，可从$n$计算得出，且均与$\overline{S}$相交，这是不可能的。因此$S$是简单的。Post证明了$K$不能通过真值表归约到一个超简单集，所以超简单集不是真值表完备的。图灵归约问题仍悬而未决。
:::

::: solution exr:tdeg-friedberg1957
兰兰也逐个给出每个要求的一个见证，并按索引对要求进行排序。当当前 oracle 的运行输出$0$时，该见证会被加入集合中。优先级较低的要求则会取到比该运行所查询数字更大的新见证，从而保持该运行有效。这就是@alg:tdeg-friedberg-muchnik，它遵循了@soare1987的现代形式。
:::

::: solution exr:tdeg-compute
1. 有$74$个动作，最后一个动作在第$100$阶段由$R_{99}$执行，证人是$107$，使用了$108$。没有要求被损害。$R_i$的每一个动作发生在第$i + 1$阶段，即$R_i$首次有证人的阶段，Go测试会验证这一点。因此，这些动作按优先级顺序进行，没有任何要求会在较低优先级的动作之后执行。
2. 有$78$个动作。`Wait`只有在它的预言机获得成员$y \ge x$后，才会产生输出$0$，因此$R_0$和$R_1$行动较晚。$R_1$受伤一次，$R_2$受伤两次，$R_3$受伤一次，如@sec:tdeg-friedberg-muchnik所示。
:::

::: solution exr:tdeg-lean
```lean
open Computability in
example (f g : ℕ →. ℕ) (hf : Partrec f) (hg : Partrec g) : f ≡ᵀ g :=
  ⟨partrec_iff_forall_turingReducible.mp hf g, partrec_iff_forall_turingReducible.mp hg f⟩
```

`partrec_iff_forall_turingReducible`指出，$f$是部分递归的，当且仅当$f \le_T g$对每一个$g$成立。`TuringEquivalent`是关系$f \le_T g$和$g \le_T f$，因此这两条归约共同证明了这一点。所以所有部分递归函数都有一个`TuringDegree`，即最小的一个，为$\mathbf{0}$。
:::
