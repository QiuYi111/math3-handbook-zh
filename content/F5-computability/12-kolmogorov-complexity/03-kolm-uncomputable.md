---
title: 复杂度不可计算
---

贝里悖论问：“不能用少于十九个音节命名的最小整数。”这句话只有十八个音节，所以只用少于十九个音节就命名了这个整数。罗素于1908年发表了这一悖论，并把它归功于牛津博德利图书馆的G. G. 贝里@russell1908。“可命名”太模糊，不能用来证明；但“由长度为$\ell$的程序打印出”就不模糊了。于是，悖论变成了定理。

::: theorem thm:kolm-uncomputable ($C$不可计算) {lean="none: the proof needs a machine that searches for strings of high complexity, and it is long"}
设$g$是从字符串到$\mathbb{N}$的全计算函数，且对每一个$x$满足$g(x) \le C(x)$。则$g$是有界的。特别地，$C$是不可计算的。
:::

::: proof
假设$g$无界。定义机器$B$：输入为$p$时，设$L = \mathrm{num}(p)$，按顺序遍历字符串$x$，打印第一个满足$g(x) > L$的$x$。由于$g$是全函数且无界，所以$B$是全函数。令$x_L = B(\mathrm{str}(L))$。则
$$ L < g(x_L) \le C(x_L) \le C_B(x_L) + c_B \le |\mathrm{str}(L)| + c_B \le \log_2(L + 1) + c_B $$
由@thm:kolm-invariance。这对$L \ge \log_2(L + 1) + c_B$失效一次，后者对所有充分大的$L$成立。因此$g$是有界的。$C$本身由@thm:kolm-incompressible知是无界的，因此它是不可计算的。
:::

这台机器$B$是悖论：它打印出的字符串复杂度超过$L$，而其程序大约有$\log_2 L$位。@fig:kolm-berry绘制了不等式的两边。

::: figure fig:kolm-berry {fig=f5-kolm-berry width=0.9}
左：搜索第一个满足$g(x) > L$的字符串$x$的程序，由$B$的代码和二进制数$L$组成。右：固定一个$c_B$值，画出直线$L$和曲线$\log_2(L + 1) + c_B$。过了它们的交点$L_B$，找到的字符串就有$C(x) > L$，而且描述长度短于$L$。
:::

所以没有程序能计算$C$的一个增长下界。上界是另一回事。同时对运行所有短程序$U$；每当有一个以输出$x$停机，它的长度就是$C(x)$的一个上界。

::: proposition prop:kolm-from-above ($C$可以从上方计算得出) {lean="none: the proof is long and is left to a later pass"}
设$c$是@prop:kolm-upper中的常数。设$C_s(x)$是在$p$中，使得$|p| \le |x| + c$，并且$U$在$s$步内输出$x$的那些程序里，长度$|p|$的最小者；若没有这样的程序，设为$|x| + c$。那么$C_s(x)$在给定$s$和$x$时是可计算的，不随$s$增大而增大，且$C(x) = \lim_{s \to \infty} C_s(x)$。因此：

1. $C$作为$\mathrm{num}(x)$的函数是极限可计算的（@def:ahier-limit-computable）；
2. 集合$\{ (x, L) : C(x) \le L \}$是可枚举集，它可以看作由配对函数（@alg:rgm-pair）得到数对集合$(\mathrm{num}(x), L)$。字符串$x$满足$C(x) < |x|$的集合也是可枚举集。
:::

::: proof
满足$|p| \le |x| + c$的$p$只有有限个，运行$U$共$s$步就是一次计算。步数越多，停机的程序越多，所以$C_s(x)$不会增大。$x$的最短描述长度至多为$|x| + c$，它的运行会在某个步数$s_0$内停机，所以当$s \ge s_0$时，$C_s(x) = C(x)$。对第 2 部分：$C(x) \le L$当且仅当存在$s$使$C_s(x) \le L$，这正是@thm:cenum-equivalent-forms的第 4 种形式。满足$C(x) < |x|$的字符串$x \ne \varepsilon$就是使$(x, |x| - 1)$属于这个集合的字符串，而$\varepsilon$不在其中。
:::

每个猜测$C_s(x)$只会下降，但程序不知道它何时到达极限。由@exr:kolm-immune，满足$C(x) < |x|$的字符串$x$构成一个自然的简单集合（@def:tdeg-simple）。

::: check chk:kolm-uncomputable
1. 在@thm:kolm-uncomputable的证明中，哪里用到了$g$是全函数？
2. $x \mapsto \min(C(x), 5)$是否可计算？你的回答是否与@thm:kolm-uncomputable相矛盾？
3. $\{ x : C(x) \ge |x| \}$可判定吗？它是可枚举的吗？
:::
