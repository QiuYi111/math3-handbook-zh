---
title: 不等式
---

分析中的证明大多是不等式。这些证明的步骤大多是添加假设、乘以正数，或指出平方非负。本节给出用于线性不等式的`linarith`，并证明它背后的定理。然后给出用于非线性步骤的`nlinarith`、`positivity`和`gcongr`。

## 线性算术

策略`linarith`通过给假设加上非负系数并相加，来证明由这些假设推出的目标。下面是一个无解的不等式组：$x \ge 1$，$y \ge 1$和$x + y \le 1$。

```lean
example (x y : ℝ) (h1 : 1 ≤ x) (h2 : 1 ≤ y) (h3 : x + y ≤ 1) : False := by linarith
```

@fig:auto-linarith-certificate中的三个半平面没有公共点。把三个不等式相加，就能一行看出这一点。将它们写成$1 - x \le 0$、$1 - y \le 0$和$x + y - 1 \le 0$，然后相加：变量相互抵消，和为$1 \le 0$，这是假的。选项`trace.linarith`表明`linarith`找到的正是这个结论。以下是它冗长追踪记录的首尾两行：

```text
[linarith] after preprocessing, linarith has 3 facts:
  [1 - x ≤ 0, 1 - y ≤ 0, x + y - 1 ≤ 0]
...
    [linarith] found a contradiction: [(0, 1), (1, 1), (2, 1), (3, 1)]
  [linarith] ✅️  Building final expression
    [linarith]
          -1 + (1 - x) + (1 - y) + (x + y - 1)
        should be both 0 and negative
```

编号为 0 的事实是$-1 < 0$，`linarith`在每个问题中都会加上它。事实 1、2、3 是假设，每个的系数都是 1。和$-1 + (1 - x) + (1 - y) + (x + y - 1)$经`ring`可化为$0$，但它也是负数，因为它是一个负项与三个至多为$0$的项之和。由此得到`False`。

::: figure fig:auto-linarith-certificate {fig=f4-auto-linarith-certificate width=0.8}
半平面$x \ge 1$、$y \ge 1$和$x + y \le 1$。前两个交于阴影区域，该区域位于直线$x + y = 2$的上方，因此不与第三个半平面相交。把三个不等式分别乘以系数$1, 1, 1$后相加，得到假不等式$1 \le 0$。
:::

为了证明目标$t \le c$，`linarith`将它的否定$t > c$添加到前提中，并以相同方式寻找矛盾。系数是搜索的重要输出。

::: definition def:auto-certificate (证书) {lean="none: a notion about the output of a search, used in many forms"}
一个陈述的**证书**是程序能够找到的数据，从中可以快速验证该陈述的正确性，而无需重新搜索。对于无解的线性不等式组，其证书是一组非负系数，对应每一个不等式。这些系数乘以相应的不等式相加后，必须得到一个在数值上为假的不等式。
:::

寻找证书可能很漫长复杂，但检查只需调用一次`ring`并加上不等式。因此`linarith`不必是正确的；只有检查必须正确，而检查由内核完成。Mathlib 把这种搜索称为“预言机”。在当前版本中，默认预言机使用单纯形法，`linarith (oracle := .fourierMotzkin)`使用下面的方法。

## Farkas引理

为什么系统无解时证书必然存在？对于有序域上的线性不等式，例如`ℚ`或`ℝ`，这是一个定理。把每个不等式写成$a \cdot x \le b$或$a \cdot x < b$，其中$a \in K^n$，$b \in K$，而$a \cdot x$是$a_j x_j$的和。

::: theorem thm:auto-farkas (法尔卡斯)
设$K$是有序域。设对于$i \in I$中的$a_i \cdot x \le b_i$，以及对于$i \in J$中的$a_i \cdot x < b_i$，构成关于$x \in K^n$的有限个线性不等式。该不等式组无解，当且仅当存在$\lambda_i \ge 0$，$i \in I \cup J$，满足$\sum_i \lambda_i a_i = 0$，并且要么$\sum_i \lambda_i b_i < 0$，要么对某个$i \in J$有$\sum_i \lambda_i b_i = 0$且$\lambda_i > 0$。
:::

系数$\lambda_i$就是证书：该线性组合给出$0 \le c$（其中$c < 0$），或$0 < 0$。**Farkas 引理**的名字来自 Julius Farkas，他在 1902 年证明了它的一种形式[@farkas1902]。下面的证明每次消去一个变量，这种方法由 Fourier 于 1826 年描述[@fourier1826]，并于 1936 年由 Motzkin 再次研究[@motzkin1936]。

消去$x_n$的方法如下。每个$x_n$的系数为正的不等式给出$x_n$的上界，系数为负的给出下界。对每一对上界和下界，把两个不等式分别乘以正数，使$x_n$的系数互为相反数，然后相加。得到的新不等式不含$x_n$，它说明下界不超过上界。不含$x_n$的不等式也保留下来。@fig:auto-fourier-motzkin展示了$n = 2$时的这一步：新系统描述原集合在$x_1$轴上的影子。

::: figure fig:auto-fourier-motzkin {fig=f4-auto-fourier-motzkin width=1.0}
消去$y$得到四个不等式。左图：平面内的解集，其中$y$有两个上界（以颜色标出）和两个下界。右图：每一对上界与下界构成一个不含$y$的不等式，这四个不等式描述了解集在$x$轴上的投影。
:::

::: proof
若系数存在，则无解：对于解$x$，将每个不等式乘以$\lambda_i \ge 0$后相加。左边为$(\sum_i \lambda_i a_i) \cdot x = 0$，因此$0 \le \sum_i \lambda_i b_i$；若某个$\lambda_i > 0$对应严格不等式，则$0 < \sum_i \lambda_i b_i$。这两种情形都与$\lambda_i$的选取矛盾。

对于逆命题，我们对$n$进行归纳，并证明一个稍强的结论。下述系统中的每个不等式，都是第一个系统中各不等式以非负系数组合而成的。当其中某个严格不等式的系数为正时，该不等式是严格的。

若$n = 0$，则每个不等式为$0 \le b_i$或$0 < b_i$。该方程组无解，因此其中至少一个不成立：$b_i < 0$，或$i \in J$且$b_i \le 0$。取$\lambda_i = 1$，其余系数均取$0$。

设 $n \ge 1$。将系统分为三组：满足$a_{i,n} > 0$的不等式构成集合$P$，满足$a_{i,n} < 0$的不等式构成集合$N$，满足$a_{i,n} = 0$的不等式构成集合$Z$。对任意$p \in P$和$q \in N$，不等式$(-a_{q,n})$乘以$p$加$a_{p,n}$乘以$q$，在$x_n$处的系数为$0$；当$p$或$q$是严格不等式时，所得不等式也是严格的。设$S'$为由所有对构成的这些不等式再加上$Z$组成的系统。该系统只含变量$x_1, \dots, x_{n-1}$。

我们证明$S'$无解。假设$y = (x_1, \dots, x_{n-1})$满足$S'$。每个$p \in P$给出上界$x_n \le u_p$或$x_n < u_p$，其中$u_p$由$y$算出。每个$q \in N$给出下界$\ell_q \le x_n$或$\ell_q < x_n$。关于对$(p, q)$的$S'$不等式表明$\ell_q \le u_p$；当$p$或$q$是严格不等式时，有$\ell_q < u_p$。若$P$和$N$都非空，令$\ell$为最大的$\ell_q$，$u$为最小的$u_p$。则$\ell \le u$。若$\ell < u$，取$x_n = (\ell + u)/2$；它存在，因为$K$是域。若$\ell = u$，则取得该值的界都不是严格的，取$x_n = \ell$即可。若$N$为空，取$x_n = u - 1$；若$P$为空，取$x_n = \ell + 1$（若两者都为空，则取$0$）。无论哪种情形，$(y, x_n)$都满足第一个系统，矛盾。

由归纳法，$S'$的系数为$\mu_k \ge 0$，具有定理所述的性质。$S'$的每个不等式$k$都是第一个系统以系数$c_{k,i} \ge 0$的组合。令$\lambda_i = \sum_k \mu_k c_{k,i} \ge 0$。以$\lambda_i$作组合，等于以$\mu_k$组合$S'$。由$\mu_k$的选取，它在$x_1, \dots, x_{n-1}$处的系数为$0$；在$x_n$处，由于$S'$的每个不等式在该处的系数为$0$，组合后的系数也为0。右边相同。若它为$0$，则$S'$中某个严格不等式$k$满足$\mu_k > 0$，而该不等式在第一个系统的某个严格不等式$i$处系数为正，所以$\lambda_i > 0$。
:::

这一证明本身就是一个算法。它也说明了为什么`linarith`在有序域上是完备的：如果前提和否定后的目标没有公共解，就存在一个证书，预言机会找到它。在`ℤ`和`ℕ`上则不成立。系统$0 < 2x$和$2x < 2$有有理解$x = 1/2$，但没有整数解，所以`linarith`对它失效。第7.2节的`omega`证明了这一点。

::: algorithm alg:auto-fourier-motzkin (傅里叶-莫茨金消元法，附证书)
1. 给定$m$个关于$n$个变量的不等式；给出不等式$i$的系数向量$e_i$
2. 对于$j \leftarrow 1$到$n$
3. | 按$x_j$的系数的符号，把不等式分为$P$、$N$和$Z$
4. | 把该系统替换为$Z$，并对每个$p \in P$和$q \in N$，加入$(-a_{q,j})\,p + a_{p,j}\,q$，其系数向量也取相应的和
5. 对于形式为$0 \le b$且满足$b < 0$，或$0 < b$且满足$b \le 0$的不等式，
6. | 返回其系数向量：该系统无解
7. 返回“存在解”
:::

该程序`examples/F4/fm`在精确有理数`big.Rat`上实现此功能，并结合证明中的选择$x_n$，当存在解时会给出解。其函数`Check`用于检验一个证书，且不信任找到该证书的代码。

```go file=examples/F4/fm/fm.go region=check
// Check tests a certificate without trusting the code that found it: the
// multipliers are nonnegative, the combination of the left sides is zero,
// and the combination of the right sides is negative, or zero with a
// strict inequality in the combination.
func Check(sys []Ineq, n int, cert []*big.Rat) bool {
    if len(cert) != len(sys) {
        return false
    }
    sum := make([]*big.Rat, n)
    for k := range sum {
        sum[k] = rat(0)
    }
    b, strict := rat(0), false
    for i, q := range sys {
        if cert[i].Sign() < 0 {
            return false
        }
        for k := range n {
            sum[k].Add(sum[k], new(big.Rat).Mul(cert[i], q.A[k]))
        }
        b.Add(b, new(big.Rat).Mul(cert[i], q.B))
        strict = strict || q.Strict && cert[i].Sign() > 0
    }
    for k := range n {
        if sum[k].Sign() != 0 {
            return false
        }
    }
    return b.Sign() < 0 || b.Sign() == 0 && strict
}
```

在@fig:auto-linarith-certificate这个方程组中，程序返回系数$(1, 1, 1)$，正如`linarith`所做。代入$x + y \le 3$代替$x + y \le 1$后，它返回解$(5/4, 3/2)$。测试运行了2000个随机方程组，最多包含三个变量和五个不等式；其中510个无解，且每个答案均通过了`Check`。

消元有代价。设有$m/2$个上界和$m/2$个下界，一步得到$m^2/4$个不等式，下一步又平方一次。在三个变量的测试中，16个不等式变为64个，再变为477个，然后是40 901个。这种增长就是Mathlib默认采用单纯形法的原因，单纯形法是线性规划的方法。

## 非线性算术

许多不等式需要多个前提条件。由$0 \le a \le b$可得$a^2 \le b^2$，但`linarith`将$a^2$和$b^2$视为原子，因而失败：

```text
example (a b : ℝ) (ha : 0 ≤ a) (hab : a ≤ b) : a ^ 2 ≤ b ^ 2 := by linarith
error: linarith failed to find a contradiction
a b : ℝ
ha : 0 ≤ a
hab : a ≤ b
a✝ : b ^ 2 < a ^ 2
⊢ False
failed
```

策略`nlinarith`首先将假设按对相乘，并将乘积添加到列表中。这里$(b - a) \cdot a \ge 0$和$(b - a)(b - a) \ge 0$与否定目标结合，可得到关于原子$a^2$、$ab$和$b^2$的线性证明。通常你需要给出正确的乘积作为提示：

```lean
example (a b : ℝ) (ha : 0 ≤ a) (hab : a ≤ b) : a ^ 2 ≤ b ^ 2 := by nlinarith
example (a b : ℝ) : 2 * a * b ≤ a ^ 2 + b ^ 2 := by nlinarith [sq_nonneg (a - b)]
```

没有提示`sq_nonneg (a - b)`时，第二个目标无法达成，因为没有可相乘的前提假设。有了提示，目标在原子上是线性的：$(a - b)^2 \ge 0$等于$a^2 - 2ab + b^2 \ge 0$。

## 正性策略 `positivity`

策略`positivity`用于证明形式为`0 < e`、`0 ≤ e`和`e ≠ 0`的目标。它从$e$的语法树的叶节点向上遍历，如同@fig:auto-positivity-tree所示，并为每个节点赋予来自其子节点的符号。例如，一个平方是$\ge 0$，一个指数是$> 0$，一个正项与非负项的和是$> 0$，等等。

::: figure fig:auto-positivity-tree {fig=f4-auto-positivity-tree width=0.9}
$x^2 + |x| + e^y + 1$的树，每个节点带有`positivity`赋予的符号。叶子是变量（无符号）或常数$1 > 0$。平方、绝对值和指数运算根据其形式获得符号。当另一项为$\ge 0$时，每个和的符号取其各项中更强的符号。
:::

```lean
example (x y : ℝ) : 0 < x ^ 2 + |x| + Real.exp y + 1 := by positivity
example (x : ℝ) (hx : 0 < x) : 0 < x ^ 2 + x / 3 + Real.sqrt x := by positivity
```

变量只能从诸如`hx`的假设中获得符号。`positivity`不做算术运算：它在`0 < x - 1 + 2`上失败，因为`x - 1`没有符号。（这里目标对$x = -2$为假，但`positivity`也会在这一类真目标上失败，例如在假设`0 < x`下的`0 < x - 1 + 2`。）在`0 < x ^ 2`上它失败，并给出明确的提示信息`failed to prove strict positivity, but it would be possible to prove nonnegativity if desired`。有了假设`x ≠ 0`，它就成功。

## g同余

要比较两个形状相同的表达式，只需比较它们不同的部分。策略`gcongr`正是这样做的：它匹配两边，把不同部分的比较连同因子符号等附带条件留作目标。若能由假设推出这些目标，它就完成证明。

```lean
example (a b c : ℝ) (h : a ≤ b) (hc : 0 ≤ c) : a * c ≤ b * c := by gcongr
example (a b : ℝ) (h : a ≤ b) : Real.exp a + 1 ≤ Real.exp b + 1 := by gcongr
example (x : ℝ) (hx : 0 < x) (h1 : x < 1) : x ^ 2 < 1 := by
  calc x ^ 2 < 1 ^ 2 := by gcongr
    _ = 1 := one_pow 2
```

没有`hc`，第一个例子会留下目标`0 ≤ c`，`gcongr`无法证明它。这是正确的，因为$a \le b$对负的$c$并不给出$ac \le bc$。策略`bound`结合了`gcongr`、`positivity`和第7.5节中的`aesop`搜索；例如，它可由$0 \le x \le y$证明$x^n \le y^n$。

::: check chk:auto-inequalities
1. 手动为$x \le 2$、$y \le 3$、$x + y \ge 6$找出一个证明。
2. 在`ℝ`上，`linarith`由$x + 2y \le 4$和$3x - y \le 2$推出`x ≤ 8 / 7`，但推不出`x ≤ 1`。为什么`x ≤ 1`不可能有证书？请给出说明这一点的点。
3. 为什么`positivity`在`0 < x ^ 2`上失败，而在`0 < x ^ 2 + 1`上成功？
:::
