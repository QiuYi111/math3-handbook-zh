---
title: DPLL算法
---

真值表要尝试所有$2^n$个赋值。一次只设定一个变量的搜索，一旦某个子句为假就可以停止，而且常常能直接推出某个变量的值，而不用猜。这就是 M. 戴维斯和 H. 普特南 1960 年的方法 [@davis1960]，它采用 M. 戴维斯、G. 洛格曼和 D. 洛夫兰 1962 年 [@davis1962] 的形式，称为**DPLL算法**，以这四位的名字命名。今天使用的求解器都源于它。

## 三条规则

对于子句集合$S$和文字$\ell$，设$S|_\ell$是把$\ell$取真后$S$的剩余部分：删去每个含有$\ell$的子句，并从其他每个子句中删去$\overline{\ell}$。$\ell$的变量不出现在$S|_\ell$中。满足$w(\ell) = 1$的赋值$w$满足$S$当且仅当它满足$S|_\ell$。

1. 如果$S$包含单位子句$\{\ell\}$，那么每个满足$S$的赋值都使$\ell$为真，因此$S$可满足当且仅当$S|_\ell$可满足。只要存在单位子句$\{\ell\}$，就把$S$替换为$S|_\ell$，这称为**单元传播**。
2. 如果$\overline{\ell}$不出现在任何子句中，则文字$\ell$在$S$中是纯的。此时$S|_\ell$是$S$的子集，满足$S|_\ell$的赋值在把$\ell$取真后仍然满足它，并且此时也满足$S$。因此$S$可满足当且仅当$S|_\ell$可满足。
3. 对每个文字$\ell$，$S$可满足当且仅当$S|_\ell$或$S|_{\overline{\ell}}$可满足。这称为分支。

前两条规则不丢失任何东西，也不花任何搜索。只有第三条规则需要猜。

::: algorithm alg:bool-dpll (DPLL算法)
1. 当$S$有一个单位子句$\{\ell\}$或一个纯文字$\ell$时：把$S$替换为$S|_\ell$，并把$\ell$设为真
2. 如果$S$为空：返回“可满足”
3. 如果$S$包含空子句：返回“不可满足”
4. 选取$S$的一个文字$\ell$；如果对$S|_\ell$运行 DPLL 返回“可满足”：返回“可满足”
5. 返回对$S|_{\overline{\ell}}$运行 DPLL 得到的答案
:::

::: proposition prop:bool-dpll-correct (DPLL 的正确性)
对于每一个有限的子句集合$S$，@alg:bool-dpll会停止，并且它返回“可满足”当且仅当$S$是可满足的。在走向“可满足”答案的过程中设定为真的文字，加上其他变量的任意取值，构成一个满足$S$的赋值。
:::

::: proof
对$S$的变量个数$n$作强归纳。每次把$S$替换为$S|_\ell$都会去掉一个变量，所以第一步至多$n$轮后结束，并且由规则1和2，答案不变。如果结果为空，则每个赋值都满足它；如果它包含空子句，则没有赋值满足它。否则步骤4和5对变量更少的集合调用 DPLL，由归纳假设它们给出正确答案，再由规则3可知对$S$的答案是正确。每一步中被取真的文字满足该步删去的子句，由此得到第二个结论。
:::

## 一次运行

取@fig:bool-opening中的六个命题：
$$ p \vee q, \quad \neg p \vee r, \quad \neg p \vee \neg r, \quad \neg q \vee s, \quad \neg q \vee \neg s \vee r, \quad q \vee \neg r \vee s. $$
没有单位子句，而且每个变量都同时以正、负形式出现，所以没有纯文字。对$p$分支。当$p$为真时，第一个子句消失，接下来的两个子句变为$r$和$\neg r$。单元传播把$r$设为真，于是$\neg r$成为空子句：这条分支失败。当$p$为假时，第一个子句成为单位子句$q$，接下来的两个子句消失。单元传播把$q$设为真，留下子句$s$和$\neg s \vee r$。它把$s$设为真，留下$r$，然后把$r$设为真，不再剩下子句。答案是“可满足”，其中$p = 0$、$q = r = s = 1$。这次运行猜了一次，调用了 DPLL 3 次。

程序 examples/F2/sat 实现了@alg:bool-dpll。它把子句存为整数字的下标切片，`v`记录到目前为止设定的值；`assign(c, l, v)`计算$S|_\ell$，并把$\ell$在`v`中设为真。

```go file=examples/F2/sat/dpll.go region=dpll
st.Calls++
for {
    if len(c) == 0 {
        return true // no clause is left: each clause is satisfied
    }
    l, ok := Lit(0), false
    for _, cl := range c {
        if len(cl) == 0 {
            return false // an empty clause: this branch fails
        }
        if len(cl) == 1 {
            l, ok = cl[0], true // a unit clause
        }
    }
    if !ok {
        l, ok = pure(c)
    }
    if !ok {
        break
    }
    c = assign(c, l, v) // unit propagation, or a pure literal
}
l := c[0][0] // split on a literal of the first clause
w := append([]int{}, v...)
if dpll(assign(c, l, w), w, st) {
    copy(v, w)
    return true
}
return dpll(assign(c, -l, v), v, st)
```

该包对DPLL算法进行了测试，验证其与示例/F2/公式中随机公式的真实表的匹配情况。测试在@alg:bool-cnf的CNF形式以及Tseitin变换形式上运行，并检查标记算法在Horn公式上的表现是否与DPLL算法一致。

## 困难输入

鸽巢原理指出，$n + 1$只鸽子放不进$n$个洞，且每个洞至多有一只鸽子（@cor:card-pigeonhole）。写成 CNF，用变量$x_{ij}$表示“鸽子$i$在洞$j$中”，它就是子句集合$P_n$：
$$ x_{i1} \vee \dots \vee x_{in} \quad (1 \leq i \leq n + 1), \qquad \neg x_{ij} \vee \neg x_{kj} \quad (1 \leq j \leq n, \ 1 \leq i < k \leq n + 1). $$
第一组子句把每只鸽子放进一个洞，第二组子句保证一个洞中没有两只鸽子。$P_n$不可满足，它有$n(n + 1)$个变量。在$P_n$上，上面的程序为$n \leq 8$调用$2 \cdot n! - 1$次，运行时间以同样方式增长（@fig:bool-pigeonhole）。当$n = 8$时，它调用 80639 次。

::: figure fig:bool-pigeonhole {fig=f2-bool-pigeonhole width=0.5}
用 examples/F2/sat 测得的 DPLL 在鸽巢公式$P_n$上（$n$从 1 到 8）的调用次数，采用对数尺度。这些次数是$2 \cdot n! - 1$：1, 3, 11, 47, 239, 1439, 10079 和 80639。时间从$n \leq 2$时的微秒增长到$n = 8$时的 7 秒。
:::

这不怪我们选择字母符号。A. 霍肯于1985年证明：用归结法（一种合并两个子句的规则）对$P_n$做每次反证，步数都随$n$呈指数增长[@haken1985]。一次不可满足的DPLL运行可转化为规模相近的归结反证，因此对$P_n$的每次DPLL运行都需要指数时间，无论怎样划分。

现代求解器在DPLL基础上增加了从每次失败分支中学习新子句的功能、选择下一个变量的规则以及重启机制。它们能够解决大量来自硬件和软件验证的实际输入，但对鸽巢公式而言仍十分困难。

::: check chk:bool-dpll
1. 计算$S = \{p \vee q, \ \neg p \vee r, \ \neg q \vee \neg r\}$的$S|_p$。
2. $\{p \vee \neg q, \ \neg q \vee r, \ q \vee \neg r\}$中哪些文字是纯文字？
3. $P_2$有多少个子句？
:::
