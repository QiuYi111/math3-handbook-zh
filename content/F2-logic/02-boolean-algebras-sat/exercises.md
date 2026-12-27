---
title: 练习
---

::: exercise exr:bool-normal-forms {level=1}
为每个公式找出一个析取范式（DNF）和一个合取范式（CNF），一次从表格中获取，一次通过@alg:bool-cnf求得。

1. $p \to (q \wedge r)$
2. $\neg (p \to q) \vee r$
3. $(p \leftrightarrow q) \wedge \neg r$
:::

::: exercise exr:bool-complete-sets {level=1}
1. 下列集合中哪些是函数完备的：$\{\neg, \to\}$、$\{\vee, \to\}$、$\{\wedge, \bot, \neg\}$、$\{\leftrightarrow, \bot\}$？最后一个用@exr:bool-iff-incomplete。
2. 设$f$是非恒定的单调布尔函数。证明：从@thm:bool-functional-completeness的公式中删去负文字，可得只含$\wedge$和$\vee$的公式，它表示函数$f$。
:::

::: exercise exr:bool-small-atoms {level=1}
1. 求$\mathcal{P}(\{1, 2, 3, 4\})$的原子，并把$\{1, 3, 4\}$写成原子的并。
2. 在$a \vee b = \operatorname{lcm}(a, b)$、$a \wedge b = \gcd(a, b)$、$a' = 30/a$、$0 = 1$和$1 = 30$下，30的约数构成一个布尔代数。求它的原子，并按@thm:bool-finite-representation求其同构。
3. 说明为什么12的约数在最大公约数（gcd）、最小公倍数（lcm）和$a' = 12/a$下不构成布尔代数。
:::

::: exercise exr:bool-cnf-blowup {level=2}
1. 证明`product`对$\varphi_n$中的@prop:bool-cnf-blowup恰好给出$2^n$个子句。
2. 设 $\psi_n = (p_1 \vee q_1) \wedge \dots \wedge (p_n \vee q_n)$。证明每一个与 $\psi_n$等价的析取范式至少包含 $2^n$个合取项。使用 @prop:bool-cnf-blowup的证明及对偶性。
:::

::: exercise exr:bool-iff-incomplete {level=2}
称布尔函数是仿射的，如果它模2的形式为$f(a) = c_0 + c_1 a_1 + \dots + c_n a_n$，其中常数$c_i \in \{0, 1\}$。

1. 证明函数$\neg p$、$p \leftrightarrow q$和$\bot$是仿射函数。
2. 用数学归纳法证明：$\neg$、$\leftrightarrow$、$\bot$中的每个公式都表示仿射函数。
3. 推得$\{\neg, \leftrightarrow, \bot\}$不是函数完备的，因为$p \wedge q$不是仿射的。
:::

::: exercise exr:bool-finite-cofinite {level=2}
设$B$为$\mathbb{N}$的子集的集合$A$，其中$A$或$\mathbb{N} \setminus A$是有限集。

1. 证明$B$对并、交和补运算封闭，因此构成一个布尔代数。
2. 证明$B$的原子是集合$\{n\}$，且每个非零元素都大于某个原子。
3. 证明$B$是可数的，因此它不同构于任何集合$X$的$\mathcal{P}(X)$。
:::

::: exercise exr:bool-ring {level=2}
证明@prop:bool-ring。首先证明$a \oplus 0 = a$、$a \oplus a = 0$和$a \oplus b = (a \vee b) \wedge (a \wedge b)'$。对$\oplus$的结合律，注意由八个交$a_1 \wedge b_1 \wedge c_1$构成的一切并（其中$a_1 \in \{a, a'\}$，等等）形成一个有限布尔代数，它包含$a$、$b$和$c$。由@thm:bool-finite-representation，可在幂集里计算。
:::

::: exercise exr:bool-dpll-hand {level=2}
手动对子句$p \vee q \vee r$、$\neg p \vee q$、$\neg q \vee r$、$\neg r \vee p$、$\neg p \vee \neg q \vee \neg r$运行@alg:bool-dpll。按第一个子句的第一个文字划分。画出搜索树，并给出答案。
:::

::: exercise exr:bool-ultrafilter-char {level=3}
1. 证明：对真滤子，@prop:bool-ultrafilter-char中的条件2和条件3等价。
2. 证明有限布尔代数的每个超滤子都是某个原子的主滤子。
3. 证明：若每个真滤子都包含于一个超滤子，则真滤子$F$是包含它的所有超滤子的交。
:::

::: exercise exr:bool-tseitin {level=3}
证明@prop:bool-tseitin。通过对子公式归纳，证明：对$\varphi$的变量上的赋值$v$，恰有一个扩展$w$满足各结点的子句，即$w(x_\psi) = \overline{v}(\psi)$。然后看单位子句$x_\varphi$。
:::

::: exercise exr:bool-atomless {level=3}
设$V = \{p_0, p_1, \dots\}$。证明$\mathcal{L}_V$没有原子。给定$[\varphi] \neq 0$，取一个不在$\varphi$中出现的变量$p$，比较$[\varphi \wedge p]$与$[\varphi]$，并与0比较。
:::

::: exercise exr:bool-2sat {level=3}
2-CNF是一种合取范式，其中每个子句最多含两个文字。构造一个有向图，顶点是文字；对每个子句$\ell_1 \vee \ell_2$，加边$\overline{\ell_1} \to \ell_2$和$\overline{\ell_2} \to \ell_1$。把子句$\ell$看作$\ell \vee \ell$。

1. 证明：若从$\ell$到$m$有路径，则每个满足该2-CNF且使$\ell$为真的赋值也使$m$为真。
2. 推出：若某个$p$从$p$到$\neg p$有路径，且从$\neg p$到$p$也有路径，则该2-CNF不可满足。
3. 证明逆命题。若不存在这样的$p$，就逐个设定变量：选一个从$\ell$到$\overline{\ell}$无路径的文字$\ell$，使从$\ell$可到达的每个文字都为真，然后重复。检验没有子句变为假。
4. 在$p \vee q$、$\neg p \vee q$、$p \vee \neg q$、$\neg p \vee \neg q$上运行该方法。
:::

::: exercise exr:bool-huntington {level=4 source=huntington1904}
E. V. 亨廷顿最初为逻辑代数提出的公理组与@def:bool-algebra接近，但不含结合律。本题由@def:bool-algebra的四对公理以及@prop:bool-laws中的法则1至4（其证明未用到结合律）来证明结合律。

1. 证明：如果$a \wedge x = a \wedge y$和$a' \wedge x = a' \wedge y$，则$x = y$。
2. 设 $x = a \vee (b \vee c)$ 和 $y = (a \vee b) \vee c$。证明 $a \wedge x = a = a \wedge y$。
3. 证明 $a' \wedge x = a' \wedge (b \vee c) = a' \wedge y$。得出 $x = y$，并由对偶性得到 $\wedge$的结合律。
:::

::: exercise exr:bool-stone-ideals {level=4 source=stone1936}
M. H. 斯通研究过布尔环及其理想。设$B$是把布尔代数看作环，如@prop:bool-ring。

1. 证明：子集$I$是环的理想（即在$\oplus$下是子群，且对$a \in I$和$b \in B$有$ab \in I$），当且仅当$0 \in I$，对$a, b \in I$有$a \vee b \in I$，且$b \leq a \in I$推出$b \in I$。
2. $I$是这样的理想当且仅当$\{a' : a \in I\}$是一个滤子，且除$B$之外的最大理想对应于超滤子。
3. 以极大理想的形式重述@thm:bool-stone。
:::

::: exercise exr:bool-shannon {level=4 source=shannon1938}
C. E. 香农用布尔代数描述开关电路。两个串联的开关都闭合时电流才通过；两个并联的开关有一个闭合时电流就通过。

1. 证明：令闭合为$= 1$、断开为$= 0$，则串联为$\wedge$，并联为$\vee$。
2. 证明香农展开式：对每个布尔函数$f$，$f(x, y) = (x \wedge f(1, y)) \vee (x' \wedge f(0, y))$，其中$y$代表其余变量。
3. 电路$(x \wedge y) \vee (x \wedge y') \vee (x' \wedge y)$。用@prop:bool-laws的法则求一个只有两个开关、功能相同的电路。
:::

::: exercise exr:bool-quine {level=4 source=quine1952}
W. V. Quine 研究过布尔函数的最短析取范式。$f$的蕴含项是文字的合取$\mu$，满足$\mu \models f$；若其文字的任何真子集的合取都不是蕴含项，则它称为素蕴含项。

1. 证明：一个包含最少析取项的最简析取范式（DNF）$f$，在所有析取项中总 Literal 数最少，是若干个素项的析取。
2. 求多数函数@fig:bool-dnf-from-table的素项，以及最简析取范式。
3. 求函数$(p \wedge q) \vee (\neg p \wedge r)$的素项。证明$q \wedge r$是其中之一，并说明最短析取范式无需它。
:::

::: exercise exr:bool-davis-putnam {level=4 source=davis1960}
M. 戴维斯与H. 普特南的程序不用划分就能消去一个变量。对子句集$S$和变量$p$，令$S_p$为含$p$的子句，$S_{\neg p}$为含$\neg p$的子句，$R$为其余子句。$C \in S_p$与$D \in S_{\neg p}$的归结式是$(C \setminus \{p\}) \cup (D \setminus \{\neg p\})$。

1. 证明$S$可满足，当且仅当$R$与所有归结式合在一起可满足。
2. 将规则应用于@fig:bool-opening的六个子句，先移除$p$。
3. 证明该规则可使子句数平方。M. 戴维斯、G. 洛格曼和D. 洛弗兰德用划分[@davis1962]代替了它；说明为什么划分需要更少的内存。
:::

::: exercise exr:bool-compute-dpll {level=2 compute=true}
使用例子/F2/sat，或编写自己的求解器。

1. 验证DPLL算法在最多包含12个变量的1000个随机公式上与真值表结果一致。
2. 统计DPLL在$P_n$上对$n \leq 8$的调用次数，并与@fig:bool-pigeonhole比较。
3. 改变划分文字的选择，测量它对$P_n$的影响，以及对每子句3个文字、50个变量、213个子句的随机CNF的影响。
:::
