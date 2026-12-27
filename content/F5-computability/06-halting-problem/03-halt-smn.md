---
title: 固定前几个输入
---

通用程序以一个程序为输入。**s-m-n定理**方向相反：它固定某个程序的输入，并从原程序计算出一个新的程序。两者共同使得程序可以通过对其编号的计算，由其他程序构建而成。这是全书其余部分所有归约的基础工具。

::: theorem thm:halt-smn (s-m-n 定理)
对任意$m, n \ge 1$，存在一个原始递归函数$s^m_n \colon \mathbb{N}^{m + 1} \to \mathbb{N}$，使得对任意$e$、任意$a \in \mathbb{N}^m$和任意$y \in \mathbb{N}^n$，
$$ \varphi^{(n)}_{s^m_n(e, a)}(y) \simeq \varphi^{(m + n)}_e(a, y). $$ {#eq:halt-smn}
:::

::: lean thm:halt-smn
:::

该程序$P_{s^m_n(e, a)}$在将其前$m$个输入固定为$a$的情况下，是$P_e$。它由三个部分构成。

::: algorithm alg:halt-smn (固定第一个输入)
1. 一个程序 $P$ 包含 $p$ 条指令，$n$，以及 $a_1, \dots, a_m$
2. $z \leftarrow$最大值加一，以及$m + n$所命名的寄存器；$P$的寄存器；$Q \leftarrow$空程序
3. 对于$i = n, n - 1, \dots, 1$：以$s$为长度的$Q$加上一，追加$\mathrm{dec}(i, s + 3)$，$\mathrm{inc}(i + m)$，$\mathrm{dec}(z, s)$
4. 对于$j = 1, \dots, m$：附加$a_j$个$\mathrm{inc}(j)$
5. $h \leftarrow$ 的长度为 $Q$；附加 $P$ 的指令，将每个 $\mathrm{dec}$ 的跳转目标 $k \ge 1$ 替换为 $k + h$
6. 返回 $Q$
:::

第三步的块将$R_i$移动到$R_{i + m}$：测试$\mathrm{dec}(i, s + 3)$取走一个单位或使该块离开，而$\mathrm{dec}(z, s)$是“跳转到$s$”，因为$R_z$没有增加。块从$i = n$开始向下运行，因此当$R_i$移入时，$R_{i + m}$是空的。第四步将$a$写入$R_1, \dots, R_m$，第五步运行$P$，其跳跃被前缀长度$h$所移动。跳转到$0$则停留在$0$，跳转越过$P$的末尾则仍越过$Q$的末尾，因此$Q$恰好在$P$处停止。Go函数`Smn`构建$Q$。

@fig:halt-smn展示了加法运算，其第一个输入固定为$2$。该包的测试会检查加法、乘法、减法和取余运算对@eq:halt-smn的处理，以及对每一个$e < 5000$在输入不超过$2$的情况下，以$(m, n) = (2, 1)$和$(1, 2)$为参数的运算结果。

::: figure fig:halt-smn {fig=f5-halt-smn width=1.0}
左边是程序 Add。右边是$s^1_1(e_{\mathrm{Add}}, 2)$：一个块把$R_1$移到$R_2$，把$R_4$当作空寄存器，包含两条指令$\mathrm{inc}(1)$，再加上一个 Add 程序，其中每个跳转都移动了$5$。箭头标出跳转。在输入$y$上，它计算出$2 + y$。
:::

::: proof (的 @thm:halt-smn)
由上面的论证，程序$Q$在输入$y$上运行@alg:halt-smn时，到达指令$h + 1$，此时$a$在$R_1, \dots, R_m$中，$y$在$R_{m + 1}, \dots, R_{m + n}$中，其余所有寄存器均为$0$。从那里起，它的运行方式和$P_e$在$(a, y)$上运行时一样，所以它计算出$\varphi^{(m + n)}_e(a, y)$。设$s^m_n(e, a)$是$P = P_e$的$Q$数量。

还需证明$s^m_n$是原始递归的。由@prop:prec-coding可知，$z$是$e$各项中的有界最大值，如@thm:murec-step-primitive所示。$Q$的第$\ell$条指令编号由$\ell$上的原始递归情形给出。它在第3步是$\ell$、$m$、$n$和$z$的原始递归函数，在第4步是$2j + 1$的原始递归函数，在第5步则将$\operatorname{entry}(e, \ell - h)$项及其跳转目标移动。随后，$Q$的数量通过从其最后一条$3n + \sum a_j + \operatorname{lh}(e)$指令递归回第一条指令（@thm:prec-closure）来构建。
:::

Mathlib 中有针对其编码的$m = n = 1$情形，用配对代替多个输入。`Nat.Partrec.Code.curry c n`是一个编码，它的函数把$x$映射为`c`在配对`Nat.pair n x`上的值；`Nat.Partrec.Code.smn`说明存在某个可计算的`f`，对所有编码都能做到这一点。

这个定理反复用于同一种模式。要证明函数$g(a)$到程序号的映射是可计算的，就写出一个以$m + n$为输入的程序：在输入$(a, y)$上，它做$P_{g(a)}$在$y$上应做的事；设它的编号为$e$，则$g(a) = s^m_n(e, a)$。例如，如果$P_e$在$(a, y)$上先运行$\Phi(a, a)$，再输出$0$，那么当且仅当$\varphi_a(a) \downarrow$时，$P_{g(a)}$用$g(a) = s^1_1(e, a)$在每个$y$上都停机；否则它在任何$y$上都不停机。第七章的归约就是这样构建的。

::: check chk:halt-smn
1. 编写程序$s^1_1(e_{\mathrm{Add}}, 0)$。它包含多少条指令？
2. 为什么第3步的块从$i = n$递减到$1$？对$m = 1$和$n = 2$，找出一个输入，使顺序$i = 1, \dots, n$出错。
3. 让$P_e$计算$x \cdot y$。$s^1_1(e, 3)$计算的是什么函数？
:::
