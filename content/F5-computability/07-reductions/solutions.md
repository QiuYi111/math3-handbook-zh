---
title: 答案与解法
---

## 自我检测

::: answer chk:rice-reductions
1. 可以：当$x$为偶数时，$f(x) = 0$；当$x$为奇数时，$f(x) = 1$。不可以：$0 \in \{ 0 \}$需要$f(0) \in \emptyset$。
2. 不可以。偶数是无限的，并且可归约到$\{ 0 \}$。
3. 它是单射，因为$\pi$是从$\mathbb{N}^2$到$\mathbb{N}$的双射。
:::

::: answer chk:rice-programs
1. $e \mapsto g(e)$本身：$\varphi_{g(e)}(7) = 0$当且仅当$e \in K$。
2. 是的。解码 $e$ 并统计指令条数。
3. 可以。若$e \in K$，则$W_{g(e)} = W_0 = \mathbb{N}$；否则$W_{g(e)} = \emptyset \ne W_0$。
:::

::: answer chk:rice-theorem
1. 第一个是非平凡的索引集，因此不可判定。第二个是可判定的：在$3$上运行$P_e$共$3$步。
2. 常值$0$，即函数$P_0$。
3. $W_u = \emptyset$是有限集，所以$u \in A$，于是适用第二种情况：$K \le_1 \mathbb{N} \setminus A$。
:::

::: answer chk:rice-pcp
1. $1, 2$是每一项的匹配：$ab \cdot b = a \cdot bb$和$a \cdot bb = ab \cdot b$。
2. 先$\frac{\# A 1}{\# B \sqcup 1}$，再$\frac{1}{1}$，最后$\frac{\#}{\#}$。
3. 构形右端的空白不改变运行结果：读写头在那里读到的本来就是空白。
:::

::: answer chk:rice-word
1. 可以：两者都约化为空词。这些类构成群$\mathbb{Z}$，其中$a$对应$1$，$b$对应$-1$。
2. 第$B, 1 \mapsto 1, \mathrm{R}, H$行，用作规则$B 1 \to 1 H$。
3. 是的，恰好一个：每块骨牌都满足$b = c = 0$，每一行读作$0000$。
:::

::: answer chk:rice-church
1. 没有它，这些数码可能全都有相同的值。在包含一个元素$0$和$S(0) = 0$的结构中，$S$是单射。
2. $\forall t \, \forall x \, \bigl( \mathsf{Q}_A(t, x) \wedge \mathsf{C}_{\sqcup}(t, x) \to \mathsf{Q}_B(S(t), S(x)) \wedge \mathsf{C}_1(S(t), x) \wedge F(t, x) \bigr)$.
3. 并非总是如此。以空白带上的忙碌自动机为例，取$\mathbb{N}$，其中$\mathsf{Q}_A$仅在$(0, 0)$处为真，$\mathsf{Q}_B$仅在$(1, 1)$处成立，其余$\mathsf{Q}_q$全为空，且$\mathsf{C}_a$仅在$\iota$和$\mathsf{C}_1(1, 0)$要求之处为真。此时，不依赖$F$的$\alpha$、$\iota$和$\rho$都成立，而$\eta$失效。是的：不终止的运行所对应的预期结构仍满足其余部分，但不满足$\eta$。
:::

::: answer chk:rice-mathematics
1. 否：$\det A = -1$，所以$A^k \ne 0$。否：因为$B^4 = -B$，$B$的幂是$\pm B$、$\pm B^2$和$\pm B^3$，都不等于$0$。
2. 判定$K$的程序必须是同一个程序，对所有$e$都适用。对每个$e$，知道两个程序中有一个正确，并不能得出一个统一的程序。
3. 是的。单个问题是可判定的：$x = 1, y = 0$是一个解，所以程序“回答是”就能判定它。
:::

## 练习题

::: solution exr:rice-index-sets
第一个和第三个是索引集，因为它们只依赖于$\varphi_e$。两者都非平凡，所以都不能由@thm:rice-rice判定。根据填充引理，第二个不是索引集，并且它是可判定的。
:::

::: solution exr:rice-pcp-small
匹配是$2, 1, 1, 3$：两个词都是$101111110$。对于第二个实例，以$\frac{ab}{aba}$开头的匹配使底端多出$a$。下一个多米诺骨牌比较$ab$与$aaba$，或$ba$与$ab$，两者都不行。以$\frac{ba}{b}$开头的匹配使顶端多出$a$。下一个多米诺骨牌比较$aab$与$aba$，或$aba$与$b$，两者都不行。
:::

::: solution exr:rice-decidable-reduces
取$b_1 \in B$和$b_0 \notin B$。令$f(x) = b_1$（若$x \in A$），否则令$f(x) = b_0$。由于$A$可判定，它是全函数且可计算。$K$既不是$\emptyset$也不是$\mathbb{N}$：$0 \in K$和$22 \notin K$。
:::

::: solution exr:rice-one-matrix
若$A^k = 0$，则$A$在$\mathbb{C}$上的每个特征值$\lambda$都满足$\lambda^k = 0$，因此特征多项式为$t^3$。由凯莱-哈密顿定理，$A^3 = 0$。所以计算$A^3$就能判定这个问题。
:::

::: solution exr:rice-constant
取$g$：若$e \in K$成立，$\varphi_{g(e)}$是常函数$0$；否则处处无定义。因此$g$把$K$归约到这个集合。由Rice定理：该集合是索引集，包含$0$而不含$22$，所以不可判定。
:::

::: solution exr:rice-pcp-bound
给定$b$，一个程序就能解决这个问题：枚举所有至多$b(n)$块的多米诺骨牌序列（只有有限多个），若有一个是匹配，就回答“是”。这与@thm:rice-pcp矛盾。
:::

::: solution exr:rice-semi-thue
使用@thm:rice-word-semigroups证明中的$T_{M_K}$。由于$T_{M_K}$在只有一个状态的词上是确定性的，从$[q_0 1^e]$出发的前向推导沿运行过程进行，所以$[q_0 1^e] \Rightarrow^* [h]$当且仅当$e \in K$。
:::

::: solution exr:rice-satisfiable
$\sigma$有模型，当且仅当$\neg \sigma$不有效。判定是否有模型的程序将能判定有效性，这与@thm:rice-church矛盾。若一个程序能列举有模型的句子，它就能列举不有效的句子$\sigma$：这些句子就是其否定$\neg \sigma$出现在列表中的句子。将它和@prop:henk-listable中的程序同时运行：每个$\sigma$总会在某个列表中出现，这就判定了有效性。
:::

::: solution exr:rice-k-complete
在输入$(x, y)$上，令$P_c$运行$\Phi(a, x)$并输出$0$。令$f(x) = s^1_1(c, x)$。那么$P_{f(x)}$对任意输入停机，当且仅当$x \in W_a$，因此$f(x) \in K \iff x \in A$。由@exr:halt-smn-length，$f$是单射。
:::

::: solution exr:rice-rice1953
$\{ e : W_e \in \mathcal{C} \}$只依赖于$\varphi_e$，因为$W_e$是它的定义域，所以它是索引集。对于$\mathcal{C} = \{ \emptyset \}$，空函数的索引$u = 22$在集合$E$中，且证明给出了$K \le_1 \mathbb{N} \setminus E$。
:::

::: solution exr:rice-post1946
令$\kappa$把每个$c_i$替换为$0 1^i$。每个编码词只能按一种方式分成块$0 1^i$，即在它的字母$0$处分开。因此$\kappa(x) = \kappa(y)$蕴含$x = y$。一个序列是编码实例的匹配，当且仅当其上词的$\kappa$等于下词的$\kappa$，也就是当且仅当它是原实例的匹配。该编码可计算，因此把原问题归约到两字母上的问题。
:::

::: solution exr:rice-compute
1. 匹配是$1, 2, 3, 1, 4$，对应词$abcaaabc$；对前三个实例，至多$30$块多米诺骨牌都不能匹配。
2. 这些块是$A \sqcup$、$1 B \sqcup$、$A 1 1$、$B \sqcup 1 1$、$A \sqcup 1 1 1$、$1 B 1 1 1$、$1 1 H 1 1$，然后是$1 1 H 1$、$1 1 H$、$1 H$和$H$。前七个是$6$步的运行，并补上了空格。
3. $36$个多米诺和$102$个字母：各带星号的$50$个字母，以及$\star \$$。搜索访问$14\,133$个状态。
4. $12$步，经过@fig:rice-thue的所有$13$个词。
:::

::: solution exr:rice-lean
```lean
open Nat.Partrec in
theorem out_zero_not_computable :
    ¬ComputablePred fun c : Code => (0 : ℕ) ∈ c.eval 0 := by
  have h := ComputablePred.rice₂ {c : Code | (0 : ℕ) ∈ c.eval 0}
    (fun cf cg e => by simp [e])
  intro hc
  rcases h.1 hc with h0 | h1
  · have : Code.zero ∈ {c : Code | (0 : ℕ) ∈ c.eval 0} := Part.mem_some 0
    rw [h0] at this
    simp at this
  · have : Code.succ ∈ {c : Code | (0 : ℕ) ∈ c.eval 0} := by
      rw [h1]; trivial
    simp [Code.eval] at this
```

编码的集合是索引集，所以`rice₂`说明它要么为空，要么为全集。`Code.zero`返回$0$且属于该集合，`Code.succ`返回$1$且不属于该集合。
:::
