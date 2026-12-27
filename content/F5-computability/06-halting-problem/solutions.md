---
title: 答案与解法
---

## 自我检测

::: answer chk:halt-indices
1. 二十个程序对所有输入都会终止。$P_2$、$P_5$、$P_{14}$和$P_{18}$计算常数$1$，$P_9$计算常数$2$，其余十五个程序计算常数$0$。
2. $P_{11} = \mathrm{dec}(1, 0)$在第一步后退出程序，无论$R_1$取何值，因此$W_{11} = \mathbb{N}$。$P_2 = \mathrm{inc}(0)$，以及$\operatorname{pad}(2) = 1 + \pi(1, \operatorname{code}(0)) = 1 + \pi(1, 1) = 5$，程序$\mathrm{inc}(0), \mathrm{halt}$。
3. 新程序对任何输入都会立即停止，并计算常数$0$，该常数一般不是$\varphi_e$。
:::

::: answer chk:halt-universal
1. $G = 2^2 \cdot 3^0 \cdot 5^1 = 20$. $90 = 2 \cdot 3^2 \cdot 5$码 $R_0 = 1$、$R_1 = 2$、$R_2 = 1$。
2. $24 = 2 \cdot 11 + 2$和$11 = \pi(3, 1)$，所以$c$是$\mathrm{dec}(3, 1)$。$R_3$与$p_4 = 7$对应，后者不能整除$10$，因此$R_3 = 0$，解释器跳转至$1$并带有$G = 10$。
3. $t + 1$：每一步一轮，最后一轮取出一个$\mathrm{halt}$，或者找到一个不在程序内的标签。
:::

::: answer chk:halt-smn
1. 加法使用$R_0, \dots, R_3$，所以$z = 4$，以及$h = 3$：$\mathrm{dec}(1, 4)$，$\mathrm{inc}(2)$，$\mathrm{dec}(4, 1)$，然后将跳跃移动$3$后进行加法：$\mathrm{dec}(1, 7)$，$\mathrm{inc}(0)$，$\mathrm{dec}(3, 4)$，$\mathrm{dec}(2, 10)$，$\mathrm{inc}(0)$，$\mathrm{dec}(3, 7)$，$\mathrm{halt}$。总共是$3 + 0 + 7 = 10$条指令。
2. $i$块将$R_i$加到$R_{i + m}$上，因此$R_{i + m}$必须为空。从$i = n$开始往下，$R_{i + m}$已移至输入之上或位于输入之上。按照$1, 2$对$m = 1$、$n = 2$和输入$y_1, y_2$的顺序，第一个块将$y_1$加到$R_2 = y_2$上，第二个块将$y_1 + y_2$移至$R_3$。每一个具有$y_1 > 0$的输入都会出错。
3. $y \mapsto 3y$，由@eq:halt-smn得出。
:::

::: answer chk:halt-halting
1. $P_0$是空程序，立即停机，因此$0 \in K$。$22 \notin K$，因为$P_{22}$对每个输入都循环。$P_{56}$在$0$上循环，因此$\pi(56, 0) \notin K_0$。
2. 然后$D$对每一个输入都会停止运行，而$d \in K$。其输出$1 - \chi_K(d) = 0$并不与任何内容矛盾：该证明需要$D$在$e \notin K$时恰好停止。
3. $e \mapsto \pi(e, 0)$是可计算的，且$P_e$在$0$上停止当且仅当$\pi(e, 0) \in K_0$。因此$\chi(e) = \chi_{K_0}(\pi(e, 0))$。
:::

::: answer chk:halt-consequences
1. $A_1, \sqcup \mapsto 1, \mathrm{L}, A_2$；$A_2, \sqcup \mapsto 1, \mathrm{L}, B$；$B, \sqcup \mapsto \sqcup, \mathrm{R}, h$。这次运行在单元格$0$和$-1$中写入$1$，移动到$-2$，退回$-1$，经过$3$步进入$h$，读写头位于$11$的第$1$位。
2. $\psi = \varphi_i$对某些$i$成立。两边都无定义时，$\psi(i) \simeq \varphi_i(i) + 1 = \psi(i) + 1$成立，但它只说明$i \notin K$。
3. $f$可能很小，或者不递增。当$f = 0$时，该界说$\Sigma(x + 1 + 2C) \ge 0$。$F$至少为$x^2$且递增，因此$F(F(x))$在用到的状态数上超过$f$。
:::

::: answer chk:halt-dovetail
1. 对$6 = 2 \cdot 3$的运行需要$10$步，因此$6$在第$16$阶段被列出。到第$3$阶段，输入$0$已被列出，而$x = 1, 2, 3$的预算$2, 1, 0$太小：什么都没列出。
2. $P_{56}$在$x \ge 1$上用$1$步停机，在$0$上循环。因此$1, 2, 3, \dots$分别在阶段$2, 3, 4, \dots$被列出。
3. 只含$\mathrm{halt}$指令的程序，即$P_1, P_3, P_{10}, \dots$，对每个输入都停机，因此对自身的编号也停机。
:::

::: answer chk:halt-practice
1. $6, 3, 10, 5, 16, 8, 4, 2, 1$：$8$步。
2. 是。这个量是$n$，每轮减少$1$，循环进行期间始终至少为$0$。
3. 把定义$f(n) = f(n) + 1$当作由用户自行声明的，就足以证明$0 = 1$。又由@thm:halt-halting，没有检查器能确认所有关于停机的真命题。
:::

## 练习题

::: solution exr:halt-index-short
$\#\mathrm{dec}(1, 3) = 2\pi(1, 3) + 2 = 2 \cdot 13 + 2 = 28$和$\operatorname{code}(1) = 1 + \pi(1, 0) = 2$，所以这个数是$1 + \pi(28, 2) = 1 + 465 + 2 = 468$。当$x > 0$时，程序取一个单位，把$1$加到$R_0$上；当$x = 0$时，它跳转到$3$并停机。它计算$1$当$x > 0$时，计算$0$当$x = 0$时。

$99 = \pi(5, 8)$，所以第一条指令是$5 = \#\mathrm{inc}(2)$，其余指令编号为$8$。然后$7 = \pi(2, 1)$产生$2 = \#\mathrm{dec}(0, 0)$，而$1 = \operatorname{code}(0)$产生$\mathrm{halt}$。$P_{100} = \mathrm{inc}(2), \mathrm{dec}(0, 0), \mathrm{halt}$在第二步跳转到$0$，并计算常数$0$。
:::

::: solution exr:halt-first-partial
每个满足$e < 20$的$P_e$由$\mathrm{halt}$、$\mathrm{inc}$、$\mathrm{dec}(0, 0)$和$\mathrm{dec}(1, 0)$组成。两条$\mathrm{dec}$指令要么退出程序，要么跳到下一行，所以每次运行都向前推进并结束。$P_{20}$和$P_{21}$对每个输入也都停机，$P_{22} = \mathrm{dec}(0, 1)$对每个输入都循环。因此$22$是最小的，且$W_{22} = \emptyset$。
:::

::: solution exr:halt-universal-loop
$\#\mathrm{dec}(0, 1) = 2\pi(0, 1) + 2 = 6$，且所有寄存器都是$0$，因此$G = 1$。每一轮取出$\ell = 1$和$c = 6$，发现$p_1 = 2$不能整除$G = 1$，于是跳转到$1$。各轮依次为$(1, 6, 1)$，$(1, 6, 1)$，$(1, 6, 1)$，依此类推。每一轮后解释器的状态都回到原样，因此它永不停止。
:::

::: solution exr:halt-zero-input
由@thm:halt-universal，$(e, y) \mapsto \Phi(e, e)$是可计算的；设$q$是它的一个索引。令$g(e) = s^1_1(q, e)$。于是对每个$y$都有$\varphi_{g(e)}(y) \simeq \Phi(e, e)$，因此$\varphi_{g(e)}(0) \downarrow$当且仅当$e \in K$。若该集合可判定，则$\chi_K(e)$将是它在$g(e)$处的特征函数，$K$也就是可判定的。
:::

::: solution exr:halt-total-set
$P_{g(a)}$在$a$上运行$P_a$，并忽略自己的输入，因此当$a \in K$时$\varphi_{g(a)}$是全函数，当$a \notin K$时处处无定义。于是$a \in K$当且仅当$g(a)$属于该集合，且$g$是原始递归的。若能判定该集合，也就能判定$K$。
:::

::: solution exr:halt-k-range
由@chk:halt-dovetail，$K$是无限的。设$f(n)$是@alg:halt-dovetail为$K$列出的第$(n + 1)$个数：一直运行各阶段，直到列出$n + 1$个数。由于$K$是无限的，对每个$n$这个过程都会结束，因此$f$是全函数且可计算，其取值恰好是$K$中的元素，这由@prop:halt-dovetail的证明在$P_x$作用于$x$时得出。
:::

::: solution exr:halt-s-blank
1. 给定一台有$n$个状态的机器，让它在空白带上运行$S(n)$步。如果它会停机，就按$S$的定义在$S(n)$步内停机。因此它停机当且仅当到那时已经停机。
2. 设$g$如@exr:halt-zero-input中那样，于是$P_{g(e)}$在$0$上停机当且仅当$e \in K$。@thm:turm-equivalence和@thm:halt-busy-beaver的证明用算法把$P_{g(e)}$变成一台形式如@def:turm-busy-beaver的机器，它在空白带（即输入$0$）上停机当且仅当$e \in K$。若能判定空白带上的停机问题，也就能判定$K$。
:::

::: solution exr:halt-two-values
$\psi$的计算方法是：求出$\Phi(e, e)$，若值为$0$就返回$1$，否则返回$0$。设$g$是全可计算的扩展，索引为$d$。则$\varphi_d(d) = g(d)$有定义，因此$\psi(d)$有定义。若$g(d) = 0$，则$\psi(d) = 1 \ne g(d)$。若$g(d) \ne 0$，则$\psi(d) = 0 \ne g(d)$。两者都与$g(d) = \psi(d)$矛盾。
:::

::: solution exr:halt-smn-length
$s^m_n(e, a)$的程序有$3n$条移动指令，接着是对$j = 1, \dots, m$的$a_j$条$\mathrm{inc}(j)$，然后加上移位后的$P_e$。不同的$a$给出不同的程序：要么长度不同，要么在第一个满足$a_j \ne a'_j$的$j$所在的块中首次不同，因此编号也不同（@prop:rgm-numbering）。当长度相等且$a_j < a'_j$时，就有$\sum_{i > j} a_i > 0$，所以该处第一个程序是满足$j' > j$的$\mathrm{inc}(j')$，第二个程序则是$\mathrm{inc}(j)$。

平移跳转目标不会降低任何$\#\mathrm{dec}(r, k)$，因为$\pi$在每个参数上都递增；在前面加一条指令也会使编号增大，因为$1 + \pi(b, c) > c$。所以$s^m_n(e, a) > e$。若$f$的索引为$e$，$e'$是$(a, y) \mapsto f(y)$的索引，则各数$s^1_1(e', a)$是$f$互不相同的索引。
:::

::: solution exr:halt-turing1937
图灵机通过无限打印数字来计算实数，因此有用的是“不循环”的机器；停机的机器就算失败。他假设有一台机器$\mathcal{D}$能判定机器是否不循环，并构造出$\mathcal{H}$：它依次对$N = 1, 2, \dots$运行，打印第$R(N)$台不循环机器的小数点后第$R(N)$位。当它遇到自己的编号$\mathcal{H}$时，必须先算出自己这一位才能打印，却永远算不出来。和$D$一样，$\mathcal{H}$也是向判定器询问自身，只不过停机与永远运行互换了。
:::

::: solution exr:halt-rado1962
假设$\Sigma$是可计算的，则$g(x) = \Sigma(2x) + 1$也可计算。像@thm:halt-busy-beaver的证明那样，某台有$C$个状态的机器计算$g$，在它前面接上$\mathrm{Wr}_x$就得到一台有$x + 1 + C$个状态的机器，留下$\Sigma(2x) + 1$个 1。取$x = C + 1$。则$x + 1 + C = 2x$，且$\Sigma(2x) \ge \Sigma(2x) + 1$，这是错的。
:::

::: solution exr:halt-compute
1. 每种情况下输出都是$x y$。轮数比直接运行的步数多一，即$3x + 1 + 7xy$：当$x = y = 3$时，有$73$步和$74$轮。
2. 输入$1, 2, \dots, 19$在$1$步之后、分别在阶段$2, 3, \dots, 20$被列出。输入$0$从不被列出。
3. 数值为 $0, 3, 6, \dots, 30$。
:::

::: solution exr:halt-lean
```lean
example : ¬ComputablePred fun c => (Nat.Partrec.Code.eval c 0).Dom :=
  ComputablePred.halting_problem 0
```

`ComputablePred.halting_problem_re n`说的是同一个谓词是可计算可枚举的。交错执行正好说明了这一点：在$n$上运行代码$c$，代替在$x$上运行程序$P$，@prop:halt-dovetail的证明就列出了在$n$上停机的代码。`Nat.Partrec.Code.eval_part`说的是，代码在某个输入上的求值，是关于代码和输入两者的偏可计算函数。这正是@thm:halt-universal。
:::
