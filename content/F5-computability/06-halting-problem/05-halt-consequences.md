---
title: 推论
---

本节的每一个结论都说明，某些自然对象无法被计算，要么通过归约到@thm:halt-halting，要么通过对角论证。

## 运行时间无上界

在$e$上停机的程序，会在若干步后停机。如果这个步数能预先给出上界，通用程序只需等那么久即可。

::: proposition prop:halt-time-bound (无法计算的时间上限)
不存在全可计算函数$b$，使得对每个$e \in K$，$P_e$在$e$上的运行都在$b(e)$步内停机。
:::

::: proof
假设$b$是这样一个函数。要判断$e \in K$，先计算$b(e)$，让$P_e$在$e$上运行$b(e)$步；到那时若停机就回答$1$，否则回答$0$。$b(e)$步的运行是可计算的：从$\operatorname{init}_1(e, e)$开始，最多应用$b(e)$次$\operatorname{step}$，每次检验$\operatorname{Halt}$（@thm:murec-step-primitive）。如果$e \in K$，运行就在$b(e)$步内停机，答案是$1$；如果$e \notin K$，运行永不停机，答案是$0$。所以$\chi_K$可计算，这与@thm:halt-halting矛盾。
:::

::: lean prop:halt-time-bound
:::

$P_e$在$e$上的运行时间本身是部分可计算的，定义域为$K$；该命题排除的是全可计算的上界。

## 忙碌海狸

第二章定义了拉多函数$\Sigma(n)$：一台有$n$个状态的机器停机时，在空白带上留下的$1$的最大个数（@def:turm-busy-beaver）。第二章的搜索只给出下界，林证明了对$n = 3$这些下界是精确的。搜索不能再多做，因为它分不清一台很晚才停机的机器和一台永不停机的机器。下一个定理说明，没有任何方法能做到。

::: theorem thm:halt-busy-beaver (拉多) {lean="none: this library has no busy beaver function yet"}
对每个全可计算函数$f \colon \mathbb{N} \to \mathbb{N}$，都存在一个$n_0$，使得对所有$n \ge n_0$都有$\Sigma(n) > f(n)$。特别地，$\Sigma$不可计算，$S$也不可计算。
:::

::: proof
设$F(x) = x^2 + \sum_{i \le x} f(i)$。那么$F$是全函数且可计算的，方法是对$i \le x$循环。它满足$F(x) \ge f(x)$和$F(x) \ge x^2$，并且递增，因为$F(x + 1) - F(x) = 2x + 1 + f(x + 1) > 0$。

由@thm:turm-equivalence和@exr:turm-two-symbols-proof，某台带磁带字母表$\{ \sqcup, 1 \}$的机器$M_F$按@def:turm-computable的意义计算$F$。我们可以假设$M_F$只有在进入没有规则行的状态$h$时才停机：把每个缺失的行$q, a$替换成$q, a \mapsto a, \mathrm{R}, h'$，其中$h'$是带有行$h', b \mapsto b, \mathrm{L}, h$的新状态。设$C$是$M_F$中除$h$以外的状态数。

对$x \ge 1$，设$\mathrm{Wr}_x$是带有状态$A_1, \dots, A_x, B$的机器，其行$A_i, \sqcup \mapsto 1, \mathrm{L}, A_{i + 1}$对应$i < x$、$A_x, \sqcup \mapsto 1, \mathrm{L}, B$和$B, \sqcup \mapsto \sqcup, \mathrm{R}, h$。在空白带上，它从右到左写入$1^x$，$x + 1$步后停机，读写头停在第一个$1$上。对$x = 0$，$\mathrm{Wr}_0$只有一个状态$B$。把三台机器合并成一台机器$M$：先运行$\mathrm{Wr}_x$，再运行$M_F$的一个副本，从$\mathrm{Wr}_x$进入$h$的地方开始；然后运行$M_F$的第二个副本，从第一个副本进入$h$的地方开始。在空白带上，$M$先写入$1^x$，把它变成$1^{F(x)}$，再变成$1^{F(F(x))}$；每一步中，其余所有格子都是空白，正如@def:turm-computable所要求的。

以@def:turm-busy-beaver的形式表示，$M$的停机状态为$H$，每行缺失$M$所未使用的运行部分，其内容读取后写入、向右移动并转至$H$。因此$M$共有$n = x + 1 + 2C$个状态，
$$ \Sigma(x + 1 + 2C) \ge F(F(x)). $$ {#eq:halt-beaver-bound}
现在取$x$足够大，使得$x^2 > x + 1 + 2C$。由于$F$是递增的且$F(x) \ge x^2$，
$$ F(F(x)) \ge F(x^2) > F(x + 1 + 2C) \ge f(x + 1 + 2C). $$
由@eq:halt-beaver-bound可知，得$\Sigma(n) > f(n)$关于$n = x + 1 + 2C$的表达式，对每一个这样的$x$成立，因此对每一个$n$，从某个$n_0$之后都成立。

如果$\Sigma$是可计算的，那么带有$f = \Sigma$的定理将推出$\Sigma(n) > \Sigma(n)$。由于$S(n) \ge \Sigma(n)$，函数$S$也超越了每一个总可计算函数，因此它不可计算。
:::

@fig:halt-busy-beaver将已知值与两个快速函数进行比较。在$n = 4$之前，数值较小：$\Sigma(4) = 13$小于$2^4 = 16$。在$n = 5$处，$\Sigma(5) = 4098$大于$34$乘以$5! = 120$，而$S(5)$约为$393\,000$乘以该值。

::: figure fig:halt-busy-beaver {fig=f5-halt-busy-beaver width=0.85}
兰兰和本的忙碌甲虫函数$\Sigma(n)$和$S(n)$对于$n \le 5$，除了$2^n$和$n!$之外，在对数尺度上表示。$\Sigma$和$S$的值见第二章表格中的数值。
:::

## 没有全定义扩展的函数

一个部分可计算函数可能以本质方式未定义。它可能根本没有总可计算扩展。

::: theorem thm:halt-no-extension (一个没有可计算扩展的函数)
偏函数$\psi(e) \simeq \varphi_e(e) + 1$是部分可计算的，其定义域是$K$，且不存在任何全可计算函数$g$，使得$g(e) = \psi(e)$对所有$e \in K$成立。
:::

::: proof
$\psi(e) \simeq \Phi(e, e) + 1$由@thm:halt-universal部分可计算，且当$\varphi_e(e) \downarrow$成立时有定义。设$g$是全可计算的，且设$d$是$g$的一个索引。则$\varphi_d(d) = g(d)$有定义，因此$d \in K$成立。若$g$扩展了$\psi$，则$g(d) = \psi(d) = \varphi_d(d) + 1 = g(d) + 1$成立，这与事实不符。
:::

::: lean thm:halt-no-extension
:::

集合$\{ e : \varphi_e \text{ total} \}$同样不可判定（@exr:halt-total-set），第八章证明它甚至不可列。

::: check chk:halt-consequences
1. 将证明@thm:halt-busy-beaver中机器$\mathrm{Wr}_2$的各行写出来，并在空白带上运行该机器。
2. 把@thm:halt-no-extension的证明应用于$\psi$本身，它是偏可计算的。为什么这不会产生矛盾？
3. 在证明@thm:halt-busy-beaver时，为何需要$F$？$\Sigma(x + 1 + 2C) \ge f(f(x))$为何不能用于$f(x) = 0$？
:::
