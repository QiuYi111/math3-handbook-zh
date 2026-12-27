---
title: 阿克曼-佩特函数
---

加法迭代地应用后继运算，乘法迭代地应用加法，幂运算迭代地应用乘法。每一步向上攀登都是一个新的原始递归。一个以梯级位置为参数的函数会同时遍历所有这些步骤，因而不再属于原始递归。这就是函数@fig:prec-opening。

::: definition def:prec-ackermann (阿克曼-佩特函数)
**阿克曼-佩特函数** $A \colon \mathbb{N}^2 \to \mathbb{N}$ 定义为
$$ A(0, n) = n + 1, \qquad A(m + 1, 0) = A(m, 1), \qquad A(m + 1, n + 1) = A(m, A(m + 1, n)). $$ {#eq:prec-ackermann}
:::

::: lean def:prec-ackermann
:::

这些方程定义了一个函数。按字典序排列这些数对：$(m', n') < (m, n)$时$m' < m$，或$m' = m$且$n' < n$。每个方程都由更小的数对处的值给出$A(m, n)$：$(m, 1)$和$(m, A(m + 1, n))$都小于$(m + 1, \cdot)$，$(m + 1, n)$小于$(m + 1, n + 1)$。$\mathbb{N}^2$上的字典序没有无穷下降链，所以沿着它归纳即可证明：恰有一个函数满足@eq:prec-ackermann。该递归是*嵌套*的：外层调用的第二个参数本身就是该函数的一个值。

## 行

固定$m$，把行$n \mapsto A(m, n)$记作$A_m$。由最后两个方程，
$$ A(m + 1, n) = A_m^{(n + 1)}(1), $$ {#eq:prec-ackermann-iterate}
由关于$n$的归纳可知，行$A_m$把$1$作用$n + 1$次。所以每一行都迭代前一行。由$A_0(n) = n + 1$得$A(1, n) = 1 + (n + 1) = n + 2$。于是$A(2, n)$就是把$2$加到$1$上$n + 1$次，所以$A(2, n) = 2n + 3$。同样有$A(3, n) = 2^{n + 3} - 3$，而$A(4, n)$是由$n + 3$个二组成的塔再减$3$（见@exr:prec-row-three，@exr:prec-ackermann-rows）。@fig:prec-growth以$\log_2$为刻度画出各行。

::: figure fig:prec-growth {fig=f5-prec-growth width=1.0}
在$\log_2 A(m, n)$的刻度下，画出$m = 0, 1, 2, 3$、$n \le 12$时的各行$n \mapsto A(m, n)$。前三行每一步至多增长$2$，并且始终低于$2^5$。行$m = 3$即$2^{n + 3} - 3$接近一条直线。行$m = 4$有空心点$A(4, 0) = 13$和$A(4, 1) = 65\,533$；箭头指向它的下一个值$2^{65\,536} - 3$，远在页面之外。
:::

## 一个带有栈的程序

方程@eq:prec-ackermann可以由递归函数运行，就像Go函数`Ack`所做的那样。要了解递归存储了什么，可将其替换为一个显式的数字栈。栈顶的一对$m, n$代表尚未计算的值$A(m, n)$。

::: algorithm alg:prec-ackermann (用栈实现阿克曼-佩特函数)
输入：$m, n \in \mathbb{N}$。输出：$A(m, n)$。

1. 让栈为$m, n$，$n$在栈顶
2. 当栈中至少有两个数时：弹出栈顶的两个数，记为$m'$和$n'$，并且
   - 若$m' = 0$，压入$n' + 1$；
   - 若$m' > 0$且$n' = 0$，则先$m' - 1$，再$1$；
   - 若$m' > 0$且$n' > 0$，则依次压入$m' - 1$、$m'$、$n' - 1$
3. 将栈上剩下的一个数返回
:::

这三种情况对应三个方程。最后一种情况先压入$m' - 1$，等待$A(m', n' - 1)$的值，而该值由它上面的数对$m', n' - 1$算出。包中的函数`AckStack`实现这一过程：

```go file=examples/F5/prec/ackermann.go region=stack
// AckStack computes A(m, n) with an explicit stack (alg:prec-ackermann).
// The stack starts as m, n. Each step pops the top two numbers m', n' and
// pushes n' + 1 when m' = 0, the pair m' - 1, 1 when n' = 0, and the triple
// m' - 1, m', n' - 1 otherwise. The run ends when one number is left. If
// show is not nil, it is called with the stack before each step and at the end.
func AckStack(m, n int, show func([]int)) (value, steps, height int) {
    s := []int{m, n}
    for len(s) > 1 {
        if show != nil {
            show(s)
        }
        height = max(height, len(s))
        a, b := s[len(s)-2], s[len(s)-1]
        s = s[:len(s)-2]
        switch {
        case a == 0:
            s = append(s, b+1)
        case b == 0:
            s = append(s, a-1, 1)
        default:
            s = append(s, a-1, a, b-1)
        }
        steps++
    }
    if show != nil {
        show(s)
    }
    return s[0], steps, height
}
```

@fig:prec-ackermann-stack展示输入$2, 1$时的运行过程。它需要$14$步，栈最多有$5$个数。

::: figure fig:prec-ackermann-stack {fig=f5-prec-ackermann-stack width=1.0}
输入$2, 1$时@alg:prec-ackermann的栈，每一步一列$t = 0, \dots, 14$，栈底在下方，下一步要弹出的两个数被着色。前几步得到$1, 2, 0$和$1, 1, 1$。栈在第$9$步和第$10$步最高，有$5$个数；到第$14$步时，栈中只剩下$A(2, 1) = 5$。
:::

::: proposition prop:prec-ackermann-computable (阿克曼-佩特函数是可计算的)
1. 对每个数列表$s$和所有$m, n$，@alg:prec-ackermann从栈$s, m, n$出发运行，最终到达栈$s, A(m, n)$，途中不改变$s$。特别地，输入$m, n$时它停机，并得到$A(m, n)$。
2. $A$是一个全可计算函数。
:::

::: proof
1. 对$(m, n)$按字典序归纳。若$m = 0$，一步得到$s, n + 1$。若$m > 0$且$n = 0$，一步得到$s, m - 1, 1$；由于$(m - 1, 1) < (m, 0)$，由归纳假设，运行随后到达$s, A(m - 1, 1) = s, A(m, 0)$。若$m, n > 0$，一步得到$s, m - 1, m, n - 1$。对$(m, n - 1)$及其下方的列表$s, m - 1$用归纳假设，运行到达$s, m - 1, A(m, n - 1)$。再对$(m - 1, A(m, n - 1))$用归纳假设，它小于$(m, n)$，于是运行到达$s, A(m - 1, A(m, n - 1)) = s, A(m, n)$。任何情况下，运行都不会触及$s$，因为它只会弹出自己压入的、位于$s$之上的数。
2. 由定义，$A$是全函数。寄存器程序可以把栈$a_1, \dots, a_k$（栈顶为$a_k$）存在一个寄存器里，存为@prop:prec-coding个数$\operatorname{code}(a_k, \dots, a_1)$，栈顶在前。于是弹出就是$\operatorname{hd}$和$\operatorname{tl}$，压入$a$就是$z \mapsto \operatorname{cons}(a, z)$，判断是否至少有两个数就是$\operatorname{lh}(z) \ge 2$。这些都可由@prop:prec-coding和@thm:prec-computable计算。所以@alg:prec-ackermann是一个带循环的宏程序，@prop:rgm-macro把它变成寄存器程序。由第1部分，它计算$A$。
:::

::: lean prop:prec-ackermann-computable
:::

这个程序的循环次数事先未知，而且随着$A$增大。每一步至多把栈中的最大数增加$1$，所以运行至少需要$A(m, n) - \max(m, n)$步（@exr:prec-compute）。设$N(m, n)$为步数。由第1部分的证明，
$$ N(0, n) = 1, \qquad N(m + 1, 0) = 1 + N(m, 1), \qquad N(m + 1, n + 1) = 1 + N(m + 1, n) + N(m, A(m + 1, n)). $$
所以$N(1, n) = 2n + 2$，而行$m = 2$和$m = 3$的开头为

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|---|
| $N(2, n)$ | $5$ | $14$ | $27$ | $44$ | $65$ | $90$ |
| $N(3, n)$ | $15$ | $106$ | $541$ | $2432$ | $10\,307$ | $42\,438$ |

在这些运行中，最高的栈含有$A(m, n)$个数，例如$A(2, 1)$时是$5$个，$A(3, 5)$时是$253$个。$A(4, 1) = 65\,533$的运行需要$2\,862\,984\,010$步。函数`AckSteps`按递归计算$N$，测试`TestAckermann`把它与`AckStack`的结果对照。

## 增长

证明$A$不是原始递归函数的办法是比较增长速度。这需要几个不等式，而每个不等式都可以用简短的归纳证明。

::: proposition prop:prec-ackermann-monotone (单调性)
对所有 $m, n$：

1. $A(m, n) > n$;
2. $A(m, n + 1) > A(m, n)$;
3. $A(m + 1, n) \ge A(m, n + 1)$;
4. $A(m + 1, n) > A(m, n)$，且$A(m, 0) \ge m + 1$；
5. 对所有$m_1, m_2$，有$A(m_1, A(m_2, n)) < A(K + 2, n)$，其中$K = \max(m_1, m_2)$。

由第2部分和第4部分，只要$m \le m'$且$n \le n'$，就有$A(m, n) \le A(m', n')$。
:::

::: proof
1. 对$m$归纳，而在每个$m$下对$n$归纳。$A(0, n) = n + 1 > n$。$A(m + 1, 0) = A(m, 1) > 1 > 0$。$A(m + 1, n + 1) = A(m, A(m + 1, n)) > A(m + 1, n) > n$，所以$A(m + 1, n + 1) \ge n + 2$。
2. $A(0, n + 1) = n + 2 > n + 1$。$A(m + 1, n + 1) = A(m, A(m + 1, n)) > A(m + 1, n)$，由第1部分。
3. 由$n$进行数学归纳法。对于$n = 0$，两边均为$A(m, 1)$。对于$n + 1$：由归纳法得$A(m + 1, n) \ge A(m, n + 1) > n + 1$，因此$A(m + 1, n) \ge n + 2$。然后$A(m + 1, n + 1) = A(m, A(m + 1, n)) \ge A(m, n + 2)$，由第2部分得出。
4. $A(m + 1, n) \ge A(m, n + 1) > A(m, n)$，由第3部分和第2部分。所以从$A(0, 0) = 1$起，$A(m, 0)$随$m$严格增大，且$A(m, 0) \ge m + 1$。
5. 由命题后的注记，$A(m_1, A(m_2, n)) \le A(K, A(K, n))$。由第4部分，$A(K, n) < A(K + 1, n)$，再由第2部分，$A(K, A(K, n)) < A(K, A(K + 1, n)) = A(K + 1, n + 1)$。由第3部分，$A(K + 1, n + 1) \le A(K + 2, n)$。
:::

::: lean prop:prec-ackermann-monotone
:::

::: theorem thm:prec-ackermann-dominates (阿克曼-彼得函数占优) {lean="none: Mathlib has the bound by the Ackermann-Péter function only for functions of one argument"}
对于每一个原始递归函数 $f \colon \mathbb{N}^k \to \mathbb{N}$，都存在一个数 $m$，使得 $f(x) < A(m, \max x)$ 对所有 $x \in \mathbb{N}^k$ 成立。
:::

::: proof
对项归纳。若对所有$x$都有$f(x) < A(m, \max x)$，就称$m$是$f$的一个*界*。如果$m$是一个界，那么由@prop:prec-ackermann-monotone的第4部分，每个$m' \ge m$也是界。下文所说的“部分”都指该命题，其中的行$A(1, n) = n + 2$和$A(2, n) = 2n + 3$是@eq:prec-ackermann-iterate中的行。

初始函数。$\operatorname{zero}(x) = 0 < A(0, x)$、$\operatorname{succ}(x) = x + 1 < x + 2 = A(1, x)$和$\operatorname{proj}^k_i(x) = x_i \le \max x < A(0, \max x)$。

*复合。* 设$h = g \circ (f_1, \dots, f_l)$，并设$K$至少是$g, f_1, \dots, f_l$中每个函数的界。设$y = (f_1(x), \dots, f_l(x))$。则$\max y < A(K, \max x)$，所以由第2部分，
$$ h(x) = g(y) < A(K, \max y) < A(K, A(K, \max x)) < A(K + 2, \max x), $$
最后一步用了第5部分。所以$K + 2$是$h$的一个界。

*递归。* 设$h = \operatorname{Rec}(f, g)$，并设$M$至少是$f$和$g$的界。记$s = \max x$。我们对$y$归纳，证明
$$ h(x, y) < A(M + 1, s + y). $$ {#eq:prec-dominate-step}
当$y = 0$时，$h(x, 0) = f(x) < A(M, s) \le A(M + 1, s)$。在归纳步中，$g$的参数$x$、$y$和$h(x, y)$都小于$A(M + 1, s + y)$：前两个至多为$s + y$，由第1部分知它更小；第三个由归纳假设知更小。所以由第2部分，
$$ h(x, y + 1) = g(x, y, h(x, y)) < A(M, \max(s, y, h(x, y))) < A(M, A(M + 1, s + y)) = A(M + 1, s + y + 1). $$
现在设$t = \max(x, y) = \max(s, y)$。则$s + y \le 2t < A(2, t)$。取$K = \max(M + 1, 2)$，由@eq:prec-dominate-step以及第2部分和第5部分得
$$ h(x, y) < A(M + 1, A(2, t)) \le A(K, A(K, t)) < A(K + 2, t). $$
所以$K + 2$是$h$的一个界。

设$h = \operatorname{Rec}(a, g)$。取$M$，使其至少是$g$的界，且至少为$a$。则对所有$y$，有$h(y) < A(M + 1, y)$：当$y = 0$时，由第4部分得$h(0) = a < a + 1 \le A(a, 0) \le A(M + 1, 0)$；其余情况由$h(y + 1) = g(y, h(y)) < A(M, \max(y, h(y))) < A(M, A(M + 1, y)) = A(M + 1, y + 1)$，因为由第1部分有$y < A(M + 1, y)$。所以$M + 1$是$h$的一个界。
:::

@fig:prec-domination展示了定理在阶乘上的应用。行$m = 3$只在$n = 5$以前高于$n!$，而行$m = 4$对所有$n$都高于它。

::: figure fig:prec-domination {fig=f5-prec-domination width=1.0}
在$\log_2$的刻度下，阶乘与$A$的两行对比。当$n \le 5$时，阶乘在行$A(3, n) = 2^{n + 3} - 3$下方；从$n = 6$起，阶乘在它上方，此时$6! = 720 > A(3, 6) = 509$。行$m = 4$从$A(4, 0) = 13$和$A(4, 1) = 65\,533$开始，而其值$A(4, 2) = 2^{65\,536} - 3$大于$12!$，且大得多。@thm:prec-ackermann-dominates断言存在一行，它对所有$n$都高于$n!$。
:::

::: theorem thm:prec-ackermann-not-pr (阿克曼-佩特函数不是原始递归的。)
函数$n \mapsto A(n, n)$不是原始递归函数，$A$也不是。两者都是全函数，且都是可计算的。
:::

::: proof
假设$d(n) = A(n, n)$是原始递归函数。由@thm:prec-ackermann-dominates，存在$m$，使得对所有$n$都有$d(n) < A(m, n)$。取$n = m$时，这变成$A(m, m) < A(m, m)$，矛盾。如果$A$是原始递归函数，那么$d = A \circ (\operatorname{proj}^1_1, \operatorname{proj}^1_1)$也是。两者都由@prop:prec-ackermann-computable可计算。
:::

::: lean thm:prec-ackermann-not-pr
:::

所以原始递归函数并非所有的全可计算函数。由@thm:prec-loop可知，无论LOOP程序的深度如何，没有任何LOOP程序能计算$A$：@alg:prec-ackermann的程序需要一个循环，其循环次数在开始时是未知的。

## 链接：D12中的并查集

D12用函数$A_0(j) = j + 1$和$A_k(j) = A_{k - 1}^{(j + 1)}(j)$（@def:dsu-ackermann）分析了并查集结构，并许诺F5将表明这样的函数是可计算的，但不是原始递归的。它的递归形式与@eq:prec-ackermann-iterate相同，但迭代从$j$开始，而不是从$1$开始。

这两个函数很接近。本段中D12的函数写作$A'_k$。我们断言$A(k, j) \le A'_k(j)$对所有$k$和所有$j \ge 1$成立。当$k = 0$时，两者都是$j + 1$。假设该断言对$k$成立。D12证明了$A'_k$是递增的（@prop:dsu-ackermann-values），而这里第$A_k$行也是递增的，依据是@prop:prec-ackermann-monotone。对于$j \ge 1$，
$$ A(k + 1, j) = A_k^{(j + 1)}(1) \le A_k^{(j + 1)}(j) \le {A'_k}^{(j + 1)}(j) = A'_{k + 1}(j). $$
第一步利用$A_k$是递增的。第二步逐次比较迭代项：如果$a \le b$且$a \ge 1$，则$A_k(a) \le A'_k(a) \le A'_k(b)$。

所以$A'_k(k) \ge A(k, k)$对$k \ge 1$成立，D12的对角线$k \mapsto A'_k(k)$也不是原始递归的。如果它是，那么由@thm:prec-ackermann-dominates可得某个$m \ge 1$满足$A'_n(n) < A(m, n)$对所有$n$成立，在$n = m$处则有$A(m, m) \le A'_m(m) < A(m, m)$。同样的对角线论证适用于任何增长速度至少与$A(n, n)$一样快的函数。它的反函数增长缓慢，原因与D12的反函数$\alpha$相同：由于$A(4, 4) \ge A(4, 2) = 2^{65\,536} - 3$，对每个$n \le 2^{65\,536} - 3$，满足$A(k, k) \ge n$的最小$k$至多为$4$。

::: check chk:prec-ackermann
1. 由@eq:prec-ackermann计算$A(1, 2)$和$A(2, 2)$，并将其与各行进行核对。
2. 在输入$1, 2$上写出@alg:prec-ackermann的栈。运行需要多少步？
3. 在@thm:prec-ackermann-dominates的证明中，定理对$\operatorname{add} = \operatorname{Rec}(\operatorname{proj}^1_1, \operatorname{succ} \circ \operatorname{proj}^3_3)$给出的是什么上界？更小的上界成立吗？
:::
