---
title: 机器是可递归计算的
---

@thm:murec-recursive-computable的逆命题需要一种办法，用递归函数来讨论寄存器程序的运行。办法用的是 F2 中的方法：在 F2 中，哥德尔给公式和证明编了号。这里给每个配置编一个号，再给每次运行编一个号。于是“$s$是$P_e$在$x$上的停机运行的编号”是一个关于$e$、$x$和$s$的原始递归谓词。运行的结果是关于$s$的原始递归函数。只要对$s$做一次搜索，就能找到这次运行。

## 用数表示配置

设$e$是程序$P_e$（@prop:rgm-numbering）的编号，$k \ge 1$是输入的个数。设$m(e, k)$是$k$和$P_e$中所涉及的寄存器编号的较大者。在$m = m(e, k)$的条件下，@def:rgm-configuration的一个配置$(\ell; r_0, \dots, r_m)$得到代码
$$ \ulcorner (\ell; r_0, \dots, r_m) \urcorner = \operatorname{code}(\ell, r_0, r_1, \dots, r_m) $$ {#eq:murec-config-code}
这些序列是第1章中的序列。所以$\ell$是代码的第$1$项，$r_j$是第$j + 2$项。@fig:murec-coding计算一个代码。

::: figure fig:murec-coding {fig=f5-murec-coding width=1.0}
第1章 Add 程序在输入$1, 0$上的第一个配置$(1; 0, 1, 0, 0)$及其代码。代码是从右往左构造的：$\operatorname{code}(0) = 1$、$\operatorname{code}(0, 0) = 1 + \pi(0, 1) = 3$、$\operatorname{code}(1, 0, 0) = 1 + \pi(1, 3) = 14$、$\operatorname{code}(0, 1, 0, 0) = 1 + \pi(0, 14) = 120$、$\operatorname{code}(1, 0, 1, 0, 0) = 1 + \pi(1, 120) = 7\,502$。
:::

一步只改动一两处：下一条指令的编号$\ell$，也许还有一个寄存器。改动编码序列中的一项是原始递归的。设$\operatorname{set}(z, i, a)$是序列$z$把第$i$项换成$a$后的代码，其中$1 \le i \le \operatorname{lh}(z)$。

::: lemma lem:murec-set (修改一个条目) {lean="none: the proof needs the prime power coding of configurations, which this library has not stated yet"}
函数$\operatorname{set}$是原始递归的。
:::

::: proof
对$n$作归纳，可以证明代码$\operatorname{code}(a_1, \dots, a_n) = 1 + \pi(a_1, \operatorname{code}(a_2, \dots, a_n))$对每一项都是递增的，因为$\pi$对每个参数都是递增的。$z$的每一项都不超过$z$，因为$\pi(a, w) \ge a$。所以$\operatorname{set}(z, i, a)$的每一项都不超过$v = \max(z, a)$，而$\operatorname{set}(z, i, a)$不超过$n = \operatorname{lh}(z)$个$v$的代码$\operatorname{rep}(v, n)$。函数$\operatorname{rep}$由原始递归$\operatorname{rep}(v, 0) = 0$，$\operatorname{rep}(v, n + 1) = \operatorname{cons}(v, \operatorname{rep}(v, n))$定义。于是
$$ \operatorname{set}(z, i, a) = \mu w \le \operatorname{rep}(v, n) \, [\, \operatorname{lh}(w) = n \wedge \operatorname{entry}(w, i) = a \wedge \forall j \le n \, (j \ne i \rightarrow \operatorname{entry}(w, j) = \operatorname{entry}(z, j)) \,], $$
这是对一个原始递归谓词的有界最小化（@thm:prec-closure，@prop:prec-coding）。这个搜索能找到该代码，因为恰好有一个序列具有这些项，而且它的代码在上界之内。
:::

::: theorem thm:murec-step-primitive (一个步骤是原始递归的。) {lean="none: the proof needs the prime power coding of configurations, which this library has not stated yet"}
对每个$k \ge 1$，都存在原始递归函数$\operatorname{init}_k(e, x)$和$\operatorname{step}(e, c)$，以及一个原始递归谓词$\operatorname{Halt}(e, c)$，使得对每个程序$P_e$和输入$x \in \mathbb{N}^k$都有：

1. $\operatorname{init}_k(e, x)$是$P_e$在$x$上的运行中第一个配置$(1; 0, x_1, \dots, x_k, 0, \dots, 0)$的代码；
2. 如果$c$是一个配置的代码，那么当且仅当该配置是停机配置时$\operatorname{Halt}(e, c)$成立；否则，$\operatorname{step}(e, c)$是下一个配置的代码。
:::

::: proof
指令的编号方法与@prop:rgm-numbering中相同：$\mathrm{halt}$是$0$，$\mathrm{inc}(r)$是$2r + 1$，$\mathrm{dec}(r, j)$是$2\pi(r, j) + 2$；$e$是指令编号列表的代码。所以第$\ell$条指令的编号是$a = \operatorname{entry}(e, \ell)$。当$a$为奇数时，它的寄存器是$\operatorname{reg}(a) = \operatorname{quot}(a \mathbin{\dot -} 1, 2)$；当$a \ge 2$为偶数时，它的寄存器是$\pi_1(\operatorname{quot}(a \mathbin{\dot -} 2, 2))$，其中$\operatorname{reg}(0) = 0$。而$\mathrm{dec}$的目标是$\pi_2(\operatorname{quot}(a \mathbin{\dot -} 2, 2))$。这些都是由原始递归函数按情况定义的。

1. $P_e$所涉及的最大寄存器编号，是$\operatorname{reg}(\operatorname{entry}(e, i))$在$1 \le i \le \operatorname{lh}(e)$上的有界最大值。这是对上界的原始递归。所以$m(e, k)$是原始递归的，并且
$$ \operatorname{init}_k(e, x) = \operatorname{cons}(1, \operatorname{cons}(0, \operatorname{cons}(x_1, \dots \operatorname{cons}(x_k, \operatorname{rep}(0, m(e, k) \mathbin{\dot -} k)) \dots))) $$
其中$\operatorname{rep}$来自@lem:murec-set的证明。
2. 设$\ell = \operatorname{entry}(c, 1)$，$a = \operatorname{entry}(e, \ell)$。当$\ell = 0$或$\ell > \operatorname{lh}(e)$或$a = 0$成立时，该配置是停机配置；这也就是$\operatorname{Halt}(e, c)$。设$r = \operatorname{reg}(a)$，并设$v = \operatorname{entry}(c, r + 2)$，它是$R_r$的内容。按情况定义$\operatorname{step}(e, c)$：
   - 若$\operatorname{Halt}(e, c)$：返回$c$；
   - 若$a$为奇数：$\operatorname{set}(\operatorname{set}(c, r + 2, v + 1), 1, \ell + 1)$；
   - 如果$a$是偶数且$v > 0$：$\operatorname{set}(\operatorname{set}(c, r + 2, v \mathbin{\dot -} 1), 1, \ell + 1)$；
   - 如果$a$是偶数且$v = 0$：$\operatorname{set}(c, 1, \pi_2(\operatorname{quot}(a \mathbin{\dot -} 2, 2)))$。

   这就是@def:rgm-program中的三种情况。寄存器$r$由$P_e$命名，所以$r \le m(e, k)$，并且$r + 2 \le \operatorname{lh}(c)$。这些函数是原始递归函数的复合，加上按情况定义，所以根据@thm:prec-closure和@lem:murec-set，它们是原始递归的。
:::

## 克莱尼谓词

停机运行$c_0, c_1, \dots, c_t$是配置的有限序列，所以它也有一个代码，就是它的各个配置的代码所组成序列的代码。

::: definition def:murec-t-predicate (Kleene 的 T 谓词) {lean="none: the definition uses the coding of runs of register machines, which this library has not stated yet"}
对$k \ge 1$，**Kleene 的 T 谓词**$T_k(e, x, s)$在$e, s \in \mathbb{N}$和$x \in \mathbb{N}^k$下成立，当且仅当
$$ s = \operatorname{code}(\ulcorner c_0 \urcorner, \ulcorner c_1 \urcorner, \dots, \ulcorner c_t \urcorner), $$
其中$c_0, c_1, \dots, c_t$是$P_e$在$x$上的运行，$c_t$是它第一个停机的配置。输出函数是$U(s) = \operatorname{entry}(\operatorname{entry}(s, \operatorname{lh}(s)), 2)$，即由$s$编码的最后一个配置中，$R_0$的内容。
:::

所以$T_k(e, x, s)$表示“$s$是$P_e$在$x$上的计算，且该计算会终止”。对于每一个$e$和$x$，至多存在一个这样的$s$，因为运行过程由程序和输入唯一确定。当运行终止时，恰好存在一个。我们用$T$表示$T_1$。

::: algorithm alg:murec-t-predicate (检查一个计算)
输入：$e$、$x \in \mathbb{N}^k$和$s$。输出：是否满足$T_k(e, x, s)$。

1. 将$s$解码为$z_1, \dots, z_n$；若$n = 0$，返回false
2. 如果$z_1 \ne \operatorname{init}_k(e, x)$，返回假
3. 对$i = 1, \dots, n$：如果$\operatorname{Halt}(e, z_i)$，返回$i = n$的结果；如果$i < n$且$z_{i + 1} \ne \operatorname{step}(e, z_i)$，返回假。
4. 返回假
:::

程序包中的函数`T`在大整数上完成这件事，它先把配置解码，再计算一步：

```go file=examples/F5/mu/kleene.go region=kleene
// History returns the code s of the computation of the program P_e on x:
// the code of the sequence of the codes of c_0, c_1, ..., c_t, where c_t is
// the first halting configuration. It returns false when the run does not
// halt within limit steps.
func History(e *big.Int, limit int, x ...int) (*big.Int, bool) {
    p := ProgramOf(e)
    tr := regm.Trace(p, limit, x...)
    if !p.Halted(tr[len(tr)-1]) {
        return nil, false
    }
    codes := make([]*big.Int, len(tr))
    for i, c := range tr {
        codes[i] = ConfigCode(c)
    }
    return SeqCode(codes...), true
}

// T is Kleene's predicate: s is the code of a halting computation of P_e
// on the input x. It checks the first configuration, each step, and that
// the last configuration halts and is the only one that does.
func T(e *big.Int, x []int, s *big.Int) bool {
    p := ProgramOf(e)
    cs := SeqDecode(s)
    if len(cs) == 0 {
        return false
    }
    want := ConfigCode(regm.Start(p, x...))
    for i, z := range cs {
        if z.Cmp(want) != 0 {
            return false
        }
        c, _ := ConfigOf(z)
        if p.Halted(c) {
            return i == len(cs)-1
        }
        p.Step(&c)
        want = ConfigCode(c)
    }
    return false
}

// U is the output of a computation: R0 in its last configuration.
func U(s *big.Int) int {
    cs := SeqDecode(s)
    c, _ := ConfigOf(cs[len(cs)-1])
    return c.Reg(0)
}
```

@fig:murec-t-predicate展示了 Add 在$1, 0$上的运行及其代码。各个配置的代码都有四位数，运行的代码$s$有$210$位数。每做一次配对，数的规模大约翻一番，所以$t$步的运行，其代码的位数大约是单个配置代码位数的$2^t$倍。测试`TestKleene`在满足$x + y \le 2$的 Add 运行（至多九个配置）上检验$T$，并检验$T$在$s \pm 1$、$s \pm 2$和$s \pm 3$处失败。

::: figure fig:murec-t-predicate {fig=f5-murec-t-predicate width=1.0}
在输入$1, 0$上的附加运行：六种配置，从$(1; 0, 1, 0, 0)$到终止$(7; 1, 0, 0, 0)$，对应的代码为$7\,502$、$2\,413$、$3\,318$、$3\,159$、$3\,399$和$3\,648$。该运行的代码$s$是这六个数字组成的数，具有$210$位数字。$T_2(e, (1, 0), s)$检查第一个代码是否与$\operatorname{init}_2$一致，每条箭头是否与$\operatorname{step}$一致，并且仅最后一个配置会终止。$U(s) = 1$读取最后一个代码中的$R_0$。
:::

::: theorem thm:murec-normal-form (Kleene 正常形式) {lean="none: the proof needs Kleene's T predicate, which this library has not stated yet"}
对于每一个$k \ge 1$，谓词$T_k$和函数$U$都是原始递归的，且对于每一个$e$和每一个$x \in \mathbb{N}^k$
$$ \varphi^{(k)}_e(x) \simeq U(\mu s \, [\, T_k(e, x, s) \,]). $$ {#eq:murec-normal-form}
特别地，每一个可计算函数都是部分递归的。
:::

::: proof
$T_k(e, x, s)$等价于
$$ \operatorname{lh}(s) \ge 1 \wedge \operatorname{entry}(s, 1) = \operatorname{init}_k(e, x) \wedge \operatorname{Halt}(e, \operatorname{entry}(s, \operatorname{lh}(s))) \wedge \forall i < \operatorname{lh}(s) \, \bigl( i \ge 1 \rightarrow \neg \operatorname{Halt}(e, \operatorname{entry}(s, i)) \wedge \operatorname{entry}(s, i + 1) = \operatorname{step}(e, \operatorname{entry}(s, i)) \bigr). $$
确实，条件说明$s$的元素是$c_0, c_1, \dots$在首次停机配置前的编码，通过关于$i$的归纳法结合@thm:murec-step-primitive。量词被$\operatorname{lh}(s)$所限制，因此$T_k$由@thm:prec-closure和@prop:prec-coding得出是原始递归的，而$U$是$\operatorname{entry}$与$\operatorname{lh}$的复合。

搜索内部的函数$\overline{\operatorname{sg}}(\chi_{T_k}(e, x, s))$是全函数。若$P_e$在$x$上的运行终止，则恰好有一个$s$满足$T_k(e, x, s)$，搜索会找到它，且$U(s)$是运行结束时$R_0$的内容，即$\varphi^{(k)}_e(x)$。若运行不终止，则没有$s$满足$T_k$，搜索永远不会停止，此时@eq:murec-normal-form的两边均未定义。

一个可计算的$f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$是$\varphi^{(k)}_e$对某个$e$而言。固定这个$e$。那么@eq:murec-normal-form右边是仅含一次最小化运算的原始递归函数的复合，因此$f$是部分递归的。
:::

@eq:murec-normal-form右边是$\varphi^{(k)}_e$的**Kleene 范式**。搜索正是原始递归函数与部分递归函数之间的关键区别。@fig:murec-normal-form画出了这一结构。用搜索来计算是不可行的：要找到 Add 在$1, 0$上的运行，就得测试小于一个具有$210$位数字的数的一切数。该定理讲的是能定义什么，而不是速度。

::: figure fig:murec-normal-form {fig=f5-murec-normal-form width=1.0}
范式$U(\mu s \, [\, T_k(e, x, s) \,])$可以看成一个流水线。搜索把$s = 0, 1, 2, \dots$连同固定的$e$和$x$送入原始递归检验$T_k$。它在第一个通过的$s$处停止，并把它交给原始递归的$U$，后者读出该值。除围绕$T_k$的循环外，其余全部都是原始递归的。
:::

::: proposition prop:murec-one-mu (一次搜索即可)
每一个部分递归函数$f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$都可由一个恰好含一个$\operatorname{Mu}$的项表示：存在原始递归函数$g$和$u$，使得$f(x) \simeq u(\mu s \, [\, g(x, s) = 0 \,])$。若$f$是全定义的，则对每个$x$，搜索都会停止。
:::

::: proof
由@thm:murec-recursive-computable，$f = \varphi^{(k)}_e$对某些$e$成立。由@thm:murec-normal-form，$f(x) \simeq U(\mu s \, [\, T_k(e, x, s) \,])$成立。取$g(x, s) = \overline{\operatorname{sg}}(\chi_{T_k}(e, x, s))$和$u = U$；两者均为原始递归函数，且它们的项不含$\operatorname{Mu}$。若$f$是全定义的，则程序对每一个$x$都会终止运行，搜索过程停止。
:::

::: lean prop:murec-one-mu
:::

一个项可能用到许多搜索，它们彼此嵌套，也嵌套在递归中。@prop:murec-one-mu说明，可以用一个最外层的搜索代替它们全部，代价是把项编译成程序，并搜索运行过程。

通用函数是一个进一步的推论。函数$(e, x) \mapsto \varphi^{(k)}_e(x)$是$U(\mu s \, [\, T_k(e, x, s) \,])$，其中$e$现在是变量，它是关于$k + 1$个参数的部分递归函数。因此它由某个程序计算。第六章把这个程序完整写出，称为通用程序。

::: check chk:murec-from-machines
1. 计算配置 $(2; 0, 0, 0, 0)$的码，并与 @fig:murec-t-predicate进行核对。
2. 在@fig:murec-t-predicate中，从第三个配置到第四个配置的一步执行了 Add 的哪条指令？它对应@thm:murec-step-primitive证明中的哪种情形？
3. 为何搜索@eq:murec-normal-form永远不会遇到未定义的值？
:::
