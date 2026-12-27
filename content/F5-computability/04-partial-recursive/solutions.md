---
title: 答案与解法
---

## 自我检测

::: answer chk:murec-minimization
1. 在$x = 0$处值为$0$，在$x = 1$处值为$1$，在$x = 5$处值为$3$，在$x = 9$处值为$3$：满足$y^2 \ge x$的最小$y$是$\lceil \sqrt{x} \rceil$。
2. 无解。在$x = 0$处，第一个值$f(0, 0)$未定义。对于$x \ge 1$，值$f(x, 0), \dots, f(x, x - 1)$为$1$，搜索随后遇到未定义的$f(x, x)$。
3. 搜索在某个$y \le x$处停止，因为$(x + 1)^2 > x$。因此第三章中有界极小化$\mu y \le x \, [\, (y + 1)^2 > x \,]$给出相同的值，而且它是原始递归的。
:::

::: answer chk:murec-partial
1. $\operatorname{proj}^2_1(x, f(x))$处处无定义，因为它的第二个参数无定义。递归$h = \operatorname{Rec}(\operatorname{proj}^1_1, f')$满足$h(x, 0) = x$，而$h(x, 1) \simeq f'(x, 0, x) \simeq f(x)$无定义，所以$h$恰好在点$(x, 0)$处有定义。
2. $f(x) = x^2 + 1$严格递增，并且是原始递归的。搜索$g(50) = \mu x \, [\, x^2 + 1 \ge 50 \,]$在$7$处停止，并且$f(7) = 50$。因此$50$是一个值。
3. 求值在$b$次调用后还没结束，之后可能结束，也可能永不结束。如果有一个测试能对每个项区分这两种情况，它就能判定一次计算是否停机，而第六章证明了没有程序能做到这一点。
:::

::: answer chk:murec-compile
1. 取$k = 1$、$y = 2$和$v = 3$：（1）$R_3 \leftarrow P(R_1, R_2)$，其中$P$计算$\operatorname{proj}^2_2$；（2）$\mathrm{dec}(3, 5)$；（3）$\mathrm{inc}(2)$；（4）转到1；（5）$\mathrm{copy}(2, 0)$；（6）$\mathrm{halt}$。第一个值$\operatorname{proj}^2_2(x, 0) = 0$已经是$0$，因此它计算常数函数$0$，这是一个总函数。
2. $R_c = R_{k + 1}$在参数范围之外，因此运行开始时它保持为$0$。每次调用都在自己新建的寄存器中运行，并先清空这些寄存器，所以程序被调用时这一点同样成立。
3. 这次调用把$R_v$设为$F$的值，不管$R_v$原来是几。
:::

::: answer chk:murec-from-machines
1. 从右往左构建：$\operatorname{code}(0) = 1$，$\operatorname{code}(0, 0) = 3$，$\operatorname{code}(0, 0, 0) = 1 + \pi(0, 3) = 10$，$\operatorname{code}(0, 0, 0, 0) = 1 + \pi(0, 10) = 66$，$\operatorname{code}(2, 0, 0, 0, 0) = 1 + \pi(2, 66) = 1 + 2\,346 + 66 = 2\,413$，得到图中第二个编码。
2. 从$(3; 1, 0, 0, 0)$到$(1; 1, 0, 0, 0)$：执行 Add 的指令$3$，即$\mathrm{dec}(3, 1)$，此时$R_3 = 0$，因此跳转到$1$。这是证明的最后一种情况，此时$a$为偶数，且$v = 0$。
3. 搜索中的函数$\overline{\operatorname{sg}}(\chi_{T_k}(e, x, s))$是原始递归的，所以它对每个$s$都有定义。
:::

::: answer chk:murec-equivalence
1. $\zeta(-3) = 5$ 和 $\zeta(3) = 6$。数字 $8$ 是偶数，因此它是整数 $4$。
2. 字符串$121$的长度是$|z| = 3$。$S(z, 1)$是最后一个字母的码，即$\operatorname{code}(1) = 2$。$S(z, 2) = \operatorname{code}(2, 1) = 13$，以及$S(z, 3) = \operatorname{code}(1, 2, 1) = 119$，即整个字符串作为字母序列的码。
3. 两支箭头。阿克曼-佩特函数是全递归的（@sec:murec-minimization），因此由@thm:murec-recursive-computable可知它可由寄存器程序计算，由@thm:turm-simulates-regm可知它可图灵计算。
:::

::: answer chk:murec-church-turing
1. “可计算意味着能由算法计算”这一方向：寄存器程序就是一种算法。另一个方向是将定义与非正式概念作比较，因此无法证明。
2. 这一行变为$0\,0\,1\,1\,0\,0\,0$：位于$1$左边的单元格看到$001$，变为$1$，而$1$看到$010$，保持为$1$。它右边的单元格看到$100$，保持为$0$，其余所有单元格看到$000$。
3. 根据第1到第4章中关于宏、编码和搜索的描述，编写程序或项。
:::

::: answer chk:murec-mathlib
1. `Code.id = pair left right`返回`Nat.pair 5 2`本身，这是Mathlib配对中的数字$5^2 + 5 + 2 = 32$。
2. 规则`pair`：$g \circ (f_1, f_2)$是`comp g (pair f1 f2)`，其中$g$将两个参数视为一对的两半。
3. `evaln`的预算也限制了各次调用的输入：除非`n ≤ k`，否则`evaln (k + 1) c n`是`none`。这个步骤的每次调用，输入都大于$19$：第一次调用的输入是`Nat.pair 3 (Nat.pair 0 3)`=$84$，最后一次是`Nat.pair 3 (Nat.pair 3 6)`=$1\,524$。
:::

## 练习题

::: solution exr:murec-total
不对。对$x \le 3$，值为$3 - x$。对$x > 3$，每个测试$x + y = 3$都有定义且为假，所以搜索永远不停止：即@fig:murec-search的第一种情况。定义域是$\{0, 1, 2, 3\}$。
:::

::: solution exr:murec-sqrt-ten
测试$y^2 \ge 10$在$y = 0, 1, 2, 3$处失败，此时$y^2 = 0, 1, 4, 9$，而在$y = 4$处通过。因此值为$4 = \lceil \sqrt{10} \rceil$，而$\lfloor \sqrt{10} \rfloor = 3$。两个函数恰好相等，当且仅当$x$是平方数。
:::

::: solution exr:murec-half
$f^{-1}(y) = \mu x \, [\, 2x = y \,]$定义在偶数上，值为$y / 2$。第2部分的搜索是$g(y) = \mu x \, [\, 2x \ge y \,]$。对$y = 13$，它给出$7$和$2 \cdot 7 = 14 \ne 13$，所以$13$不在值域中。对$y = 14$，它给出$7$和$2 \cdot 7 = 14$，所以$14$在值域中。
:::

::: solution exr:murec-isqrt
1. 设 $r = \lfloor \sqrt{x} \rfloor$。则 $(r + 1)^2 > x$，且当 $y < r$ 时，有 $(y + 1)^2 \le r^2 \le x$。所以$r$是满足$(y + 1)^2 > x$的最小$y$。由于$(x + 1)^2 > x$，这样的最小$y$至多为$x$。
2. 由第1部分，$r(x) = \mu y \le x \, [\, (y + 1)^2 > x \,]$，它是对上界为$x$的原始递归谓词@def:prec-bounded-minimization作有界最小化。由于搜索在某个$y \le x$处停止，有界搜索找到相同的$y$，且由@thm:prec-closure的第5部分可知$r$是原始递归的。
3. $r = \operatorname{Mu}(\operatorname{sq})$与$\operatorname{sq}(x, y) = (x + 1) \mathbin{\dot -} (y + 1)^2$复合，它恰好当$(y + 1)^2 > x$时为$0$。在$x = 10$处，对$y = 0, 1, 2, 3$，$\operatorname{sq}$的值是$10$、$7$、$2$、$0$，因此$r(10) = 3$。求值器需要$604$次调用（@sec:murec-partial）。
:::

::: solution exr:murec-finite-domain
1. 对$x \le 2$，$\operatorname{sg}(x \mathbin{\dot -} 2) = 0$，所以测试在$y = 0$和$f(x) = 0$处为$0$。对$x \ge 3$，它对每个$y$都是$1 + y \ne 0$，搜索永远不停止。搜索中的函数是原始递归的，所以$f$是部分递归的。
2. 设定义域为$\{a_1, \dots, a_n\}$，取值为$b_1, \dots, b_n$。函数$g(x) = \sum_{i \le n} b_i \cdot \overline{\operatorname{sg}}(|x - a_i|)$是原始递归的，且在$a_i$处等于$b_i$。谓词$D(x)$：“$x$是$a_1, \dots, a_n$之一”是原始递归的，$d(x) = \mu y \, [\, \overline{\operatorname{sg}}(\chi_D(x)) + y = 0 \,]$在$D$上为$0$，其他地方无定义。则$f(x) \simeq g(x) + d(x)$。对于空定义域，取$\mu y \, [\, x + 1 = 0 \,]$。
:::

::: solution exr:murec-composition-domain
$h$在偶数上是$x / 2$，$q$在平方数上是$\sqrt{x}$。由@prop:murec-composition-partial的第1部分：

- $h \circ q$在$x$是平方数且其根为偶数时定义，即$x = 4m^2$，值为$m$；
- $q \circ h$在$x$为偶数且$x / 2$为平方数时有定义，即$x = 2m^2$，其值为$m$；
- $\operatorname{zero} \circ h$在偶数上是$0$，在奇数上未定义。因此它不是函数$\operatorname{zero}$，后者是全定义的。
:::

::: solution exr:murec-config-code
这段运行是 $(1; 0, 0, 1, 0)$, $(4; 0, 0, 1, 0)$, $(5; 0, 0, 0, 0)$, $(6; 1, 0, 0, 0)$, $(4; 1, 0, 0, 0)$, $(7; 1, 0, 0, 0)$, 共 $5 = 3 \cdot 0 + 3 \cdot 1 + 2$步，正如 @prop:rgm-add所说。第一个代码是 $\operatorname{code}(1, 0, 0, 1, 0) = 32\,639$，终止代码是 $\operatorname{code}(7, 1, 0, 0, 0) = 3\,648$。$U$在最后配置中读取了 $R_0 = 1$。最后两个配置，其代码分别为 $3\,399$和 $3\,648$，也是在 $1, 0$上的运行的最后两个配置。
:::

::: solution exr:murec-goldbach
1. $G(n)$等于$n \ge 2 \wedge \neg \exists p \le 2n \, \exists q \le 2n \, [\, p \text{ prime} \wedge q \text{ prime} \wedge p + q = 2n \,]$。素数是一个原始递归谓词（@prop:prec-nth-prime），且受限量词保持该类（@thm:prec-closure）。
2. $\gamma'$ 是通过在原始递归谓词上进行搜索 $\mu$ 定义的，因此它是部分递归的。$\gamma'(x)$ 正好在存在某个反例 $n \ge x$ 时定义。因此，当不存在反例时，其定义域为空；当最大的反例是 $n_{\max}$ 时，其定义域为 $\{0, 1, \dots, n_{\max}\}$；当存在无穷多个反例时，其定义域为 $\mathbb{N}$。
3. 运行搜索若存在反例，则会找到它，但若不存在反例，任何有限的运行过程都无法证明这一点：在搜索进行时，无法判断它是否会终止。将$\gamma'$作为项来书写，这个问题就转化为“该函数的定义域是否为空？”第7章通过理查德定理表明，没有任何程序能够对每一个部分递归函数回答这个问题。因此，这种定义无法提供一种方法。（这个猜想是一个具有固定答案的问题，因此在打印“是”和“否”的两个程序中必有一个是正确的；问题在于，没有人知道是哪一个。）
:::

::: solution exr:murec-integers
1. $\zeta(-2) = 3$、$\zeta(3) = 6$和$\zeta(-6) = 11$。代码$3$和$6$是整数$-2$和$3$，其乘积为$-6$，且具有代码$11$。
2. 设$a(z) = \operatorname{quot}(z + \operatorname{rem}(z, 2), 2)$为绝对值，$n(z) = \operatorname{rem}(z, 2)$为符号，$1$用于负整数。编码为$z$和$w$的两个整数的乘积，其绝对值为$p = a(z) \, a(w)$，当$n(z) \ne n(w)$且$p > 0$时为负数。因此，在该情况下其编码为$2p \mathbin{\dot -} 1$，否则为$2p$，这是由原始递归函数定义的分情况定义。
:::

::: solution exr:murec-rule110
1. 设$n = \operatorname{lh}(z)$，$w_i = \operatorname{entry}(z, i)$，它对$i = 0$和$i = n + 1$为$0$，所以两端已处理。单元格$i$的新值是$\operatorname{new}(z, i) = \rho(w_{i - 1}, w_i, w_{i + 1})$，其中$\rho$是规则110的表格，按八种情况定义。设$N(z, 0) = 0$，$N(z, j + 1) = \operatorname{cons}(\operatorname{new}(z, n \mathbin{\dot -} j), N(z, j))$；则$N(z, j)$是最后$j$个新单元格的编码，而该步为$N(z, \operatorname{lh}(z))$，由@prop:prec-coding可知它是原始递归的。
2. $R(z, 0) = z$和$R(z, t + 1) = \operatorname{step}(R(z, t))$，一个原始递归定义。
3. @thm:murec-step-primitive第2部分中的函数$\operatorname{step}(e, c)$。像这里第2部分那样迭代它，正是谓词$T$所检验的。
:::

::: solution exr:murec-compile-registers
1. $\operatorname{Mu}(f)$程序的各行只写入$R_{k + 1}$和$R_{k + 2}$（通过调用以及$\mathrm{dec}$和$\mathrm{inc}$），以及写入$R_0$（通过最后的复制）。调用只改变其目标，复制也只改变其目标，因为复制会恢复其源。$\operatorname{Rec}(f, g)$程序通过调用写入$R_{k + 2}$，通过$\mathrm{dec}(k, 6)$写入$R_k$，通过$\mathrm{inc}$写入$R_{k + 1}$，并写入$R_0$。
2. 在$R_2$之后分配新寄存器，再有$z = R_3$和$t = R_4$，第三个参数$9$就落在$z$中。@alg:rgm-expand的复制块清空$R_0$，并把$R_2$的一个单位移入$R_0$和$t$。它的回跳$\mathrm{dec}(z, \cdot)$本应总是跳转，但$R_3 = 9$，所以它只是减小$R_3$并顺序执行。程序在$8$步后停止，用$R_0 = 1$替换了$7$。在$R_3$之后分配新寄存器，$z = R_4$为空，程序在$52$步后返回$7$。`mu`包的测试`TestExpandK`运行了这两种情况。
:::

::: solution exr:murec-step-clear
指令的编号$a$通过分情况解码：$\mathrm{halt}$对应$a = 0$，$\mathrm{inc}(\operatorname{quot}(a \mathbin{\dot -} 1, 3))$对应$\operatorname{rem}(a, 3) = 1$，$\mathrm{zero}(\operatorname{quot}(a \mathbin{\dot -} 2, 3))$对应$\operatorname{rem}(a, 3) = 2$，$\mathrm{dec}$与$(r, j) = \pi^{-1}(\operatorname{quot}(a \mathbin{\dot -} 3, 3))$对应$\operatorname{rem}(a, 3) = 0$和$a \ge 3$。每一个编号恰好对应一条指令，因此程序仍由列表的代码来编号。寄存器和目标是$a$的原始递归函数，且$\operatorname{init}_k$、$\operatorname{Halt}$以及$\operatorname{step}$的分情况与@thm:murec-step-primitive的证明中的情况相同，多出一种情况：对于$\mathrm{zero}(r)$，$\operatorname{set}(\operatorname{set}(c, r + 2, 0), 1, \ell + 1)$。@thm:murec-normal-form的证明仅使用了@thm:murec-step-primitive，因此对新机器而言证明依然成立。
:::

::: solution exr:murec-graph
1. 根据$T$的定义，存在某个$s$满足$T(e, x, s)$，当且仅当$P_e$在$x$上的运行会终止，即当$\varphi_e(x)$有定义时。
2. 若$\varphi_e(x) = y$，则该运行的代码$s$满足$T(e, x, s)$，且$U(s)$是$R_0$末尾的内容，即为$y$。若$T(e, x, s)$且$U(s) = y$，则$s$编码了终止运行，且$\varphi_e(x) = U(s) = y$。
:::

::: solution exr:murec-pair-search
固定$e$，满足$f = \varphi^{(k)}_e$，并设
$$ g(x, z) = \overline{\operatorname{sg}}\bigl(\chi\bigl(T_k(e, x, \pi_2(z)) \wedge U(\pi_2(z)) = \pi_1(z)\bigr)\bigr), $$
一个原始递归函数。如果运行终止，代码为$s$，则恰好有一个$z$满足$g(x, z) = 0$，即$z = \pi(f(x), s)$，因为$s$是唯一的，且$U(s) = f(x)$。搜索会找到它，并且$\pi_1(z) = f(x)$。如果运行不终止，则没有$z$能通过检查，两边均无定义。
:::

::: solution exr:murec-kleene1936
1. 克莱尼证明，每个广义递归函数都可以写成$\psi(\varepsilon y \, [\, R(x, y) \,])$，其中$\psi$是原始递归的，$R$是原始递归关系，$\varepsilon y$是他用来表示最小的$y$的符号[@kleene1936]。他的关系是根据给定函数的方程组构造的。以索引为自变量的谓词，像$T_k$那样对函数一致，出现在他后来的工作中，其最终形式见[@kleene1952]。我们的$T_k$讲的是寄存器程序的运行，其索引$e$是程序的编号。
2. 由一组方程出发，通过赫尔布拉德与哥德尔[@godel1934]的代入与替换规则，经哥德尔数编码得到方程$f(\bar{x}) = \bar{y}$的推导过程。验证一个数是否编码这样的推导是原始递归的，如同此处验证一个运行过程一样，其值从最后一个方程中读出，正如$U$读取$R_0$。
:::

::: solution exr:murec-gandy1980
1. 简而言之，机器的状态是用有限个带标签的部分构成的有限结构，这些部分的嵌套深度有界。状态由大小有界的部件及其组合方式决定。每个大小有界的区域的下一个状态仅依赖于它在当前状态中的有界邻域 [@gandy1980]。在有限行上的细胞自动机具有这些性质。状态是一行有限个带标签的单元格，嵌套深度为一，且由三个单元格组成的窗口决定。某个单元格的新值仅取决于其周围的三个单元格。
2. 它破坏了局部因果性的原则，也破坏了步骤所依赖的部分数量的界限。甘迪的证明通过有限多个局部更新来计算下一个状态，每个更新由一个有限表格给出，因此它是一个可计算的码映射。如果没有这个界限，机器的一次步骤可能一次性依赖于一个无界状态的全部部分，而这种依赖方式无法被任何有限表格描述，此时该证明便失效。该定理也就无法说明该机器是否能计算出比图灵机更多的内容。
:::

::: solution exr:murec-compute
1. 测试`TestSizes`输出@sec:murec-to-machines的表格，`TestCompile`对小参数将编译后的程序与`Eval`进行比对。
2. 这些调用的次数分别是$21$、$21$和$604$，分别对应$\operatorname{mult}$、$\dot -$和$\lfloor \sqrt{\cdot} \rfloor$。步骤数与调用次数之比约为$116$、$76$和$210$，因此不是固定的。编译后的程序每次调用都会清除并复制项中每一层的寄存器，嵌套越深，每次调用的开销就越大。
3. $1\,490$调用：在$1\,489$处，求值器报告“目前未定义”。测试`TestSizes`发现这个数值。
:::

::: solution exr:murec-lean
```lean
example : Computable (fun n : ℕ => n * n + 1) :=
  (Primrec.succ.comp (Primrec.nat_mul.comp Primrec.id Primrec.id)).to_comp
```

`Primrec.nat_mul`就是`Primrec₂ (· * ·)`，与`comp`复合两次（使用`Primrec.id`）得到`Primrec (fun n => n * n)`。再与`Primrec.succ`复合得到`n * n + 1`，Lean 将其解读为`Nat.succ (n * n)`，而`Primrec.to_comp`把原始递归函数转化为可计算函数。`Nat.rfind_spec`和`Nat.rfind_min`是@def:murec-minimization的两个部分：该值通过测试，且没有更小的数能通过。`Nat.Partrec.Code.exists_code`说明偏递归函数就是由代码给出的函数，这与@def:murec-partial-recursive之后的陈述一致：一个函数是偏递归的，当且仅当有某个项表示它。
:::
