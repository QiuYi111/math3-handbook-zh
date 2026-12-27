---
title: 练习
---

::: exercise exr:pnp-successor {level=1}
求 Succ 在长度为$n \ge 1$的$2^n$个词上的平均步数，并与$t_{\mathrm{Succ}}(n)$比较。
:::

::: exercise exr:pnp-polynomial {level=1}
证明当$t_1 = O(t_2)$时$\mathrm{TIME}(t_1) \subseteq \mathrm{TIME}(t_2)$成立，并证明 P 对并、交和补运算封闭。
:::

::: exercise exr:pnp-bh {level=1}
$\langle \mathrm{Pal} \rangle \# 0110 \# 1^{10}$属于$\mathrm{BH}$吗？把$1^{10}$换成$1^{16}$后，它属于$\mathrm{BH}$吗？
:::

::: exercise exr:pnp-pal-two-tapes {level=2}
写出与@sec:turm-variants中 Pal2 作用相同的双带机的转移表，并证明它在每个长度为$n$的词上需要$3n + 4$步。
:::

::: exercise exr:pnp-simulation {level=2}
计算帕尔2在$0^{64}$上的边界@eq:turm-square-bound，其中使用$t = 3n + 4$和$k = 2$，并与模拟的$26\,467$步进行比较。
:::

::: exercise exr:pnp-np-sigma {level=2}
证明 NP 对并和交运算封闭，并且当$A \le_p B$且$B \in \mathrm{NP}$时$A \in \mathrm{NP}$。
:::

::: exercise exr:pnp-two-step {level=2}
按@eq:pnp-tableau-count计算 Parity 的表格中当 $u = 1$、$m = 0$、$T = 2$ 时的子句数。该公式可满足吗？
:::

::: exercise exr:pnp-unit-add {level=2}
设$P$是一个不含$\mathrm{mul}$的寄存器程序，在二进制长度为$n$的输入上以单位代价$U$运行。证明它的对数代价至多为$U(1 + 3(n + U))$。
:::

::: exercise exr:pnp-bh-exp {level=2}
证明$\mathrm{BH}_2$可在时间$2^{O(m)}$内判定，其中$m$是输入长度。
:::

::: exercise exr:pnp-multitape-general {level=2}
证明@thm:turm-multitape中的单带机在$1 \le n \le t$时，清理前至多走$(4k + 23) t^2$步。当$t < n$时会怎样？
:::

::: exercise exr:pnp-register-div {level=3}
添加指令$\mathrm{div}(i, j, k)$，它在$R_k > 0$时把$R_i = \lfloor R_j / R_k \rfloor$。在第1部分@thm:pnp-register-cost中加入竖式除法。
:::

::: exercise exr:pnp-two-way-tableau {level=3}
直接写出双带机在有界区间$-T, \dots, T$个格子上的表格。它有多少个子句？
:::

::: exercise exr:pnp-conp {level=3}
证明：若某个NP完全集属于coNP，则$\mathrm{NP} = \mathrm{coNP}$。
:::

::: exercise exr:pnp-bh-np-complete {level=3}
设$\mathrm{BH}_N$是满足如下条件的词$\langle M \rangle \# x \# 1^t$的集合：存在$y$满足$|y| = t$，且$M$在$x \# y$上经过$t$步后停机。证明$\mathrm{BH}_N$是 NP 完全的。
:::

::: exercise exr:pnp-cook1971 {level=4 source=cook1971}
库克证明了在析取范式中判定重言式和可满足性问题一样难，那时 coNP 还没有被命名。由@thm:ckl-cook-levin证明这些重言式构成 coNP 完全集。
:::

::: exercise exr:pnp-baker1975 {level=4 source=baker1975}
在 @sec:pnp-relativize 中执行 $B$ 的构造。明确指出机器查询的词语，并证明 $L_B \notin \mathrm{P}^B$。
:::

::: exercise exr:pnp-compute {level=2 compute=true}
使用 Go 包 `examples/F5/time`。

1. 对每个长度为$4$的词，在$T = 5$下构建 Parity 的表格并求解。有多少个是可满足的？
2. 打印 Parity 的子句数，其中$m = 4$个自由格子，对$T = 5, \dots, 10$，并与@eq:pnp-tableau-count比较。$N / (T + 1)^2$趋向于什么？
:::

::: exercise exr:pnp-lean {level=2 lean=true}
在 Mathlib 中证明，`Bool`上的恒等映射用`Turing.idComputableInPolyTime`可在多项式时间内计算，且其时间界是常数多项式 $1$。
:::

::: lean exr:pnp-lean
:::
